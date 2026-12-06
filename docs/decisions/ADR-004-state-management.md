# ADR-004: PostgreSQL checkpoints and execution ledger

**Status:** Proposed for assignment; not production-validated  
**Scope:** Scalable agentic system design

## Context

Financial workflows may pause, crash or time out after a provider commits an operation. Conversation history cannot reliably represent business state.

## Decision drivers

Durable state, transactional local updates, tenant isolation, auditable operations, stable identities and safe recovery.

## Alternatives considered

| Alternative | Advantages | Trade-offs |
|---|---|---|
| In-memory state | Low latency and simplicity | Lost on restart |
| Redis-only state | Fast access and coordination | Durability and audit require careful additional design |
| PostgreSQL | Transactions, constraints and durable records | Database contention and operational maintenance |
| Dedicated durable workflow platform | Rich execution semantics | Additional infrastructure and integration cost |

## Decision

Persist graph checkpoints, plan revisions, approvals and a separate execution ledger in PostgreSQL. Use tenant-scoped stable operation IDs, uniqueness constraints and optimistic concurrency or leases with fencing. Record intent before dispatch; persist provider IDs and verified outcomes. Bind approval to canonical parameters, principal, tool version and expiry. On uncertain writes reconcile provider state before retry; escalate if unresolved.

## Consequences

Local transactions protect local state but cannot atomically commit arbitrary remote API effects. Exactly-once external execution is not guaranteed. Durable records increase storage and privacy obligations.

## Mitigations and verification

Use provider idempotency where verified, bounded retries, reconciliation, encrypted sensitive fields, retention policies, backups and restore tests. Prevent concurrent dispatch of the same operation; expired leases alone do not justify retrying an uncertain write.

## Reconsideration criteria

Revisit when measured contention, retention volume, recovery time or cross-region requirements exceed agreed objectives. Any duplicate financial effect or unauthorized dispatch blocks release pending investigation.

## Related specifications

- [Repository overview](../../README.md)
- [Evaluation plan](../../evaluation/evaluation_plan.md)
- [Acceptance criteria](../../evaluation/acceptance_criteria.md)

All thresholds are proposed, not measured. The original PayPal Postman collection is unavailable; provider contracts require sandbox verification.
