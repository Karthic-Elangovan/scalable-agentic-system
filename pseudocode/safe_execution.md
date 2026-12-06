# Safe execution and failure recovery

Status: proposed pseudocode. The gateway is the only component allowed to invoke provider adapters. Model output is never an HTTP request, credential or authorization grant.

## Execution ledger and approval

Use a unique operation ID derived from tenant, request, stable logical step and immutable action digest. Persist tool version, canonical parameter digest, approval reference, attempt history, provider request ID, idempotency key (if supported), result reference and status. Do not log secrets or full sensitive payloads. Approval binds principal, tenant, request, step, tool/version, parameter digest and expiry; consume it atomically for the same logical operation, not a different action. Recheck policy on each dispatch.

```python
def safe_execute(state, step, tool, grounded, principal):
    require_current_active_version_and_permissions(tool, principal)
    validate_schema_and_business_rules(tool, grounded)
    verify_provenance(grounded, state)
    op = ledger.reserve_unique(stable_operation_identity(state, step, tool, grounded))
    if op.terminal: return op.recorded_result
    if op.dispatched_or_uncertain: return reconcile(op)
    with fenced_operation_claim(op):
        authorize_and_consume_bound_approval_if_required(op, principal)
        enforce_provider_quota_and_budget(state, tool)
        # Durable intent before network I/O; crash here is conservatively uncertain.
        ledger.mark_dispatching(op)
        try:
            raw = adapter.invoke(tool, grounded.values,
                idempotency_key=op.key_if_provider_supports_it)
            result = normalize_and_validate_response(raw, tool.output_schema)
        except TransportError as error:
            result = classify_transport_failure(error, tool)
        except InvalidProviderResponse:
            result = unknown_if_side_effect_possible(tool)
        ledger.persist_result(op, result)
    return result
```

A local transaction cannot atomically commit a third-party side effect. A crash between dispatch and result persistence is therefore uncertain. Fencing prevents competing local owners from committing stale state; it cannot retract an already sent network request. Reconcile before any new dispatch. Reuse the same provider idempotency key only within the documented provider guarantee and retention window. Never assume all endpoints support it.

## Recovery matrix

| Condition | Action |
|---|---|
| Missing/invalid input | Clarify or reject before dispatch |
| 401 | Refresh credentials only when supported; reauthorize and classify safety before retry |
| 403 | Block; no bypass or automatic retry |
| 429 | Respect Retry-After and provider contract; retry only if safe |
| Read timeout or transient 5xx | Bounded backoff with jitter, if operation is genuinely read-only |
| Write timeout, ambiguous 5xx, crash | Reconcile using provider status, operation reference or documented idempotency |
| Definitive business rejection | Record failure; do not blindly retry |
| Invalid response after possible write | Treat as uncertain and reconcile |
| Unresolved outcome | Suspend, escalate and report unknown; do not issue a replacement write |

```python
def reconcile(op):
    evidence = adapter.lookup_authorized_operation(op)
    if evidence.proves_success: return ledger.finalize_success(op, evidence)
    if evidence.proves_no_effect and policy_allows_retry(op):
        return ledger.mark_retry_eligible(op)  # next dispatch uses same identity
    if documented_idempotency_replay_safe(op) and policy_allows_retry(op):
        return ledger.mark_retry_eligible(op)
    return ledger.mark_unknown_and_escalate(op)
```

Retry eligibility is not success: scheduler rechecks approval, permissions, deadlines, attempt budget and tool retry configuration before dispatch. For Step 4 invoice writes, use the conservative reconcile-only policy and do not automatically retry beyond configured limits. Reconciliation reads are themselves authorized and bounded. Compensation is a separate business action requiring authorization and approval where applicable; never assume rollback is possible.

## Verification and observability

Validate output schema, then verify the intended business postcondition (e.g., invoice sent rather than draft created). Preserve evidence references, trace ID, tool version, attempt count, policy outcome and timings. Return only verified facts; partial or uncertain outcomes must be clearly labeled. Checkpoint recovery reads the ledger first and reconstructs results without redispatching completed operations.
