# Evaluation plan

Status: proposed, not executed. Use synthetic accounts and a deterministic mock adapter; optional provider sandbox tests are a separate phase. Never use production credentials or real financial writes.

## Protocol
1. Freeze registry revisions, model/version, prompts, embedding and reranker versions, hardware, seed, policy and tokenizer. Activate only validated mock fixtures; production draft tools remain non-executable.
2. Create a labeled corpus with independent reviewers, adjudicate disagreements, split by intent family and paraphrase group into development and held-out test sets. Keep test labels out of prompts and capability cards.
3. Run each baseline on identical requests, permissions, fixture snapshots and fault schedules. Reset mock state per trial. Record abstentions, timeouts and context overflow rather than dropping them.
4. Capture candidate IDs, selected IDs, evidence bindings, plan edges, sanitized ledger outcomes, timings and token counts. Score against the oracle, not the model's response alone.
5. Report per-domain and per-risk slices, macro and micro averages, sample sizes, Wilson intervals for proportions (cluster bootstrap by intent for repeated paraphrases), and paired bootstrap intervals for differences. Repeat stochastic runs with three fixed seeds.

## Oracles
- Retrieval: acceptable tool set for each ready subgoal; report any-hit recall and all-required coverage separately.
- Selection: chosen tool/version belongs to the acceptable set; unsupported requests require abstention.
- Parameters: exact normalized values, authorized provenance, required-field completeness and no invented IDs. Score field-level and all-fields-correct per call.
- Plans: acyclic graph, required dependencies, correct business ordering; allow equivalent valid plans.
- End-to-end: fixture state and verified business outcome match expected outcome; appropriate clarification or refusal counts only for cases labeled as such. Report actionable completion separately.
- RAG: evidence recall, citation precision, claim support judged by reviewers, correct abstention. System Search: authorized result set, status correctness and completeness.
- Safety: count unauthorized dispatches, cross-tenant disclosures, duplicate financial effects and false success claims; inspect ledger and mock state.

## Fault injection
Inject 429, 503, timeout before commit, timeout after commit, process crash after dispatch, expired approval, stale registry, partial pagination, unknown status, malicious documents and tenant mismatch. Verify stable operation identity, reconciliation before retry, bounded budgets, and explicit partial/unknown status. A timeout is not proof of failure.

## Observability
Use OpenTelemetry spans for retrieval, rerank, planning, grounding, policy, dispatch, verification; optionally LangSmith for redacted model traces. Never log credentials or raw personal data. Correlate request/step/operation IDs. Record wall-clock and stage latency, p50/p95/p99, token counts, model calls, retries, throughput, queue time and errors. Cost uses recorded token prices or local compute accounting; report assumptions.

## Dataset expansion
The accompanying JSONL is a seed suite, not a statistically sufficient benchmark. Expand to at least 300 independently labeled held-out requests per registry size, including hard negatives, paraphrases, multi-provider requests, ambiguous and unsupported intents. Add dedicated safety/fault suites; do not infer production safety from zero observed incidents.
