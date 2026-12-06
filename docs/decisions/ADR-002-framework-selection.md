# ADR-002: LangGraph with deterministic components

**Status:** Proposed for assignment; not production-validated  
**Scope:** Scalable agentic system design

## Context

The system needs conditional transitions, durable pauses for clarification and approval, and recovery after interrupted API operations. Framework choice must not transfer security or business correctness to an LLM.

## Decision drivers

Explicit graph transitions, checkpoint integration, human interrupts, testability, model portability and manageable engineering effort.

## Alternatives considered

| Alternative | Advantages | Trade-offs |
|---|---|---|
| Custom state machine | Maximum control and minimal dependencies | Must build persistence, interrupts and recovery plumbing |
| LangChain chains alone | Convenient model and tool abstractions | Linear chains alone do not express all durable workflow needs |
| CrewAI-style collaboration | Role-based autonomous agents | Coordination overhead; less natural fit for tightly governed execution |
| LangGraph | Explicit state graph and checkpoint interfaces | Framework dependency and migration cost |

## Decision

Use LangGraph for orchestration and conditional edges; use Python typed adapters, Pydantic/JSON Schema validation and a separate policy engine. PostgreSQL persists checkpoints and operation records. OpenTelemetry is the primary tracing interface; LangSmith is optional subject to data policy. Keep business contracts framework-neutral.

## Consequences

Reduces custom workflow plumbing but introduces framework version compatibility concerns. Checkpoints do not make external API side effects atomic. Interrupts and replay require careful node design.

## Mitigations and verification

Pin dependencies, test resume semantics, isolate side effects behind the execution gateway, and keep an adapter interface around graph persistence. Evaluate a custom state machine if framework overhead becomes material.

## Reconsideration criteria

Revisit if upgrade incompatibilities, resume failures or measured orchestration overhead violate agreed service objectives. Verify framework behavior against the selected version before implementation.

## Related specifications

- [Repository overview](../../README.md)
- [Evaluation plan](../../evaluation/evaluation_plan.md)
- [Acceptance criteria](../../evaluation/acceptance_criteria.md)

All thresholds are proposed, not measured. The original PayPal Postman collection is unavailable; provider contracts require sandbox verification.
