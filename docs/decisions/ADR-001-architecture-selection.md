# ADR-001: Retrieval-driven planner–executor

**Status:** Proposed for assignment; not production-validated  
**Scope:** Scalable agentic system design

## Context

The catalog grows from 50 to 5,000 tools across providers. Exposing every schema increases context requirements and introduces competing operations. Workflows include financial writes, dependent reads and knowledge queries.

## Decision drivers

Bound tool context; preserve cross-domain discovery; validate parameters and authorization outside the model; support resumable multi-step execution.

## Alternatives considered

| Alternative | Advantages | Trade-offs |
|---|---|---|
| All tools in prompt | Simple at small scale | Context overflow and competing descriptions |
| Rigid domain router | Cheap first-stage filtering | Misclassification can exclude the correct domain |
| Autonomous collaborating agents | Flexible decomposition | Extra inference, coordination and unpredictable side effects |
| Retrieval-driven planner–executor | Bounded context and explicit execution controls | Retrieval misses and additional infrastructure |

## Decision

Use a single logical orchestrator with independently retrievable subgoals. Retrieve authorized candidates, constrain selection to registered IDs and versions, ground parameters, validate policy, execute through typed adapters and verify outcomes. Keep RAG and System Search as separate read-only capabilities. Do not treat model output as authorization.

## Consequences

Tool onboarding is largely metadata-driven; execution safeguards remain reusable across providers. Retrieval introduces an additional failure mode; provider adapters still require implementation. Multi-stage inference can increase latency.

## Mitigations and verification

Use bounded candidate expansion, abstention, version checks, explicit dependency validation and conditional prompt invocation. Measure against all-tools and hierarchical baselines.

## Reconsideration criteria

Revisit if held-out end-to-end completion falls below 90%, selection below 95%, or degradation from 50 to 5,000 tools exceeds 3 percentage points. Investigate retrieval versus planning errors separately.

## Related specifications

- [Repository overview](../../README.md)
- [Evaluation plan](../../evaluation/evaluation_plan.md)
- [Acceptance criteria](../../evaluation/acceptance_criteria.md)

All thresholds are proposed, not measured. The original PayPal Postman collection is unavailable; provider contracts require sandbox verification.
