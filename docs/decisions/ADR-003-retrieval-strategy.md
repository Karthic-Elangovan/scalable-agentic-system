# ADR-003: Hybrid retrieval and adaptive shortlisting

**Status:** Proposed for assignment; not production-validated  
**Scope:** Scalable agentic system design

## Context

Tool names, aliases and descriptions vary across providers. Exact matching alone misses paraphrases; dense similarity alone can confuse create, send, refund and retrieve operations.

## Decision drivers

High recall, precise ranking, bounded context, authorization-aware discovery and recovery from retrieval misses.

## Alternatives considered

| Alternative | Advantages | Trade-offs |
|---|---|---|
| Lexical only | Exact IDs and terminology | Weak paraphrase matching |
| Dense only | Semantic matching | May confuse near-identical operations |
| Fixed hybrid shortlist | Combines complementary signals | Cannot adapt to ambiguity or schema size |
| Adaptive hybrid with reranking | Better opportunity to recover missed tools | Additional latency and tuning complexity |

## Decision

Use PostgreSQL Full-Text Search (not native BM25), pgvector dense search and metadata ranking. Apply permission and lifecycle filters before retrieval, fuse ranks with RRF (initial k=60), then cross-encoder rerank. Expand per-channel depths 40/80/160 and shortlist caps 5/10/20 within three rounds and a 3,000-token tool-definition budget. Recheck live registry versions before dispatch. Do not truncate required schema fields; abstain if a usable contract cannot fit.

## Consequences

Bounds model tool context independently of catalog size, not total retrieval cost. Index freshness, embedding drift and approximate search can reduce recall. Scores are not calibrated probabilities.

## Mitigations and verification

Track Recall@10, MRR, selection accuracy, latency and token use. Test exact search fallback, near-neighbor distractors, index revision mismatch and permission filtering. Tune thresholds on development data only.

## Reconsideration criteria

Revisit if Recall@10 is below 98%, selection below 95%, or retrieval latency exceeds the eventual SLO. Compare exact versus approximate vector search at measured catalog sizes.

## Related specifications

- [Repository overview](../../README.md)
- [Evaluation plan](../../evaluation/evaluation_plan.md)
- [Acceptance criteria](../../evaluation/acceptance_criteria.md)

All thresholds are proposed, not measured. The original PayPal Postman collection is unavailable; provider contracts require sandbox verification.
