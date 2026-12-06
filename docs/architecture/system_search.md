# System Search Tool

Status: proposed design; registry version 1.0.0, draft. See `examples/tool_registry/system_search_tool.json` and `diagrams/system_search.svg`.

## Contract
`internal.system.search` accepts `{query, scope}` where scope is `capabilities` or `requests`; returns `{results: [...]}`. Requires `system.search` plus resource-level authorization. Trusted principal, tenant and request context are injected by the gateway. Results use allowlisted fields; no arbitrary SQL, raw log dumps or credentials.

## Capability search
Use the Step 5 hybrid retrieval pipeline over authorized registry records. Return tool ID, version, description and lifecycle status only where disclosure is permitted. Distinguish draft from executable active tools. Recheck live registry status after index lookup. Discovery does not grant execution authority.

## Request search
Use the durable execution ledger as authoritative status; telemetry is supplementary. Parse natural language into a constrained query specification (request ID or latest prior request, optional status/time filters). Validate fields and bind parameters in fixed query templates. Scope by tenant and ownership or explicit support entitlement. For 'last request', exclude the current search request, order by created_at and request_id descending, and use a stable snapshot. If identity is ambiguous, clarify before searching. Return redacted status, timestamp, verified outcome summary and permitted diagnostic code. A timeout is not proof of failure; preserve unknown and partial states.

```python
def system_search(query, scope, ctx):
    authorize(ctx, 'system.search')
    if scope == 'capabilities':
        hits = authorized_hybrid_registry_search(query, ctx)
        rows = recheck_registry_and_disclosure(hits, ctx)
    elif scope == 'requests':
        spec = validate_query_spec(parse_constrained_query(query))
        rows = ledger_query_fixed_template(spec, tenant=ctx.tenant,
                                          principal=ctx.principal,
                                          exclude_request=ctx.request_id)
        rows = attach_authorized_redacted_diagnostics(rows, ctx)
    else:
        raise InvalidInput()
    return {'results': project_allowlisted_fields(rows, ctx)}
```

## Operational safeguards
Use indexed `(tenant_id, principal_id, created_at, request_id)` and `(tenant_id, request_id)` lookup paths; enforce row-level policies and bounded query time/result count. Never expose another tenant's existence through errors or counts. No matches means no authorized matching records in the searched scope, not global absence. If coverage is incomplete or the ledger is unavailable, return an appropriate failure/unknown envelope instead of a misleading empty success. Raw logs remain restricted to separately authorized operational tooling; diagnostics must be sanitized at ingestion and projection.

## Observability and evaluation
Track query scope, latency, result count, ledger lag, denied requests and redaction failures. Test cross-tenant access, guessed IDs, stale indexes, current-request exclusion, partial workflows, malicious query strings and secret leakage. Evaluate capability recall, exact request-status correctness and p95 latency. No live results are claimed.
