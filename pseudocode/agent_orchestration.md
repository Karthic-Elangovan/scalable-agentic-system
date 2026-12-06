# Agent orchestration — design specification

Status: proposed, non-executable pseudocode. LangGraph coordinates a typed state graph; PostgreSQL stores checkpoints and a separate execution ledger. Use Step 5 routing and grounding, and Step 4 versioned registry. No draft tool is executable.

## State graph

```mermaid
flowchart TD
 A[Authenticate and load state] --> B[Plan and validate DAG]
 B --> C[Choose ready subgoal]
 C --> D[Route and ground]
 D -->|Missing fact| E[Interrupt for input]
 E --> D
 D --> F[Policy check]
 F -->|Approval needed| G[Interrupt for approval]
 G --> F
 F -->|Allowed| H[Safe execution]
 F -->|Denied| K[Record blocked]
 H -->|Uncertain| I[Reconcile]
 I -->|Resolved| J[Verify outcome]
 I -->|Unresolved| K
 H -->|Known result| J
 J --> L{More feasible steps?}
 K --> L
 L -->|Yes| C
 L -->|No| M[Grounded final response]
```

## Orchestration algorithm

```python
def start(request, principal):
    authenticate(principal)
    state = create_request_once(request.client_request_id, principal)
    # Pin registry revision; retain identity and ownership outside model control.
    plan = planner.decompose(request.objective, trusted_context(state))
    validate_dag(plan, max_steps=12)  # unique IDs, no cycles, valid bindings
    persist_plan_and_checkpoint(state, plan)
    return run(state.request_id, principal)

def run(request_id, principal):
    state = load_owned_checkpoint(request_id, principal)
    with renewable_fenced_lease(request_id):
        while active_budget_remaining(state):
            # Recover any dispatched operation before planning new writes.
            if unresolved_dispatch(state):
                reconcile_or_suspend(state)
                if unresolved_dispatch(state): return unknown_response(state)
            step = next_ready_step(state)  # only verified dependencies
            if step is None: return summarize_verified_outcomes(state)
            decision = route(step.goal, principal, state.registry_revision, state.budget)
            if decision.is_clarify: return interrupt_for_input(state, step, decision.question)
            if not decision.is_selected:
                record_failure_and_skip_dependents(state, step, decision)
                continue
            tool = registry.get_pinned(decision.key)
            grounded = ground(step, tool, verified_evidence(state))
            if grounded.missing: return interrupt_for_input(state, step, grounded.question)
            if not grounded.valid:
                record_failure_and_skip_dependents(state, step, grounded.error)
                continue
            policy = authorize_now(principal, tool, grounded)
            if policy.denied:
                record_blocked_and_skip_dependents(state, step); continue
            if policy.needs_approval and not valid_bound_approval(state, step, tool, grounded):
                return interrupt_for_approval(state, step, tool, grounded)
            result = safe_execute(state, step, tool, grounded, principal)
            if result.status == 'unknown': return suspend_for_reconciliation(state)
            verified = verify_business_outcome(step, result)
            checkpoint_outcome(state, step, verified)
            if not verified.success:
                # Replan only if safe, within budget, and not repeating completed writes.
                bounded_replan_or_skip_dependents(state, step)
        return summarize_budget_exhaustion(state)
```

Each logical node persists state with optimistic version checks. LangGraph interrupts are placed before side effects; resumed nodes may replay, so all durable writes use stable operation identities. On resume, authenticate ownership, validate fresh input or approval, and recheck current policy. Never trust client-supplied checkpoint contents. An expired approval or changed parameters requires a new approval. A pinned version does not override emergency revocation.

## Dependency and completion semantics

A plan contains semantic subgoals and explicit dependency edges, not invented tool IDs. Resolve each subgoal independently with Step 5's 3 rounds, 5/10/20 candidates and 3,000 tool-token budget. Bind downstream parameters to verified upstream outputs using JSON Pointer; reject missing pointers, incompatible types or unauthorized provenance. The execution plan schema validates shape; DAG acyclicity, unique IDs, references and business constraints require runtime checks.

Initial scheduling is sequential; independent read-only steps may later run concurrently under provider quotas and atomic checkpoint merges. Writes remain serialized by default. A failed prerequisite blocks descendants; independent branches may continue if policy permits. Replanning preserves completed steps and operation identities; a new write intent needs explicit policy evaluation. Never replan around denial or uncertain writes.

Illustrative limits: 12 planned steps, 2 replans, 24 model calls, 20 dispatch attempts and 120 seconds active processing per request. Persist counters across resume; approval wait is excluded from active time but expires after a configurable deadline. These are untested defaults. Terminal outcomes distinguish completed, partial, failed, blocked and unknown; waiting states are not success. A successful HTTP response alone does not prove the objective was achieved.

## Example: create and send invoice

Create draft -> verify returned invoice ID -> send that exact invoice -> verify provider status. The send step depends on create; verification depends on send. If send is uncertain, reconcile the existing invoice rather than creating another. Approval applies to each write under the draft registry policy. No actual PayPal calls are made.

Reference: https://docs.langchain.com/oss/python/langgraph/persistence and https://docs.langchain.com/oss/python/langgraph/interrupts
