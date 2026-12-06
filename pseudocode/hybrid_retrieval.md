# Hybrid tool retrieval

Design specification (not executable code). Uses the Step 4 registry and the report's PostgreSQL FTS + pgvector + RRF + cross-encoder architecture.

## Contract
Input: authenticated principal, tenant, current subgoal, trusted workflow context, registry revision, retrieval budget. Output: ranked `(tool_id, version, evidence)` candidates or a typed discovery failure. No API calls occur here.

Index approved descriptions, aliases, provider, domain, operation semantics and parameter names. Never index credentials or customer data. Maintain one current active version per tool for new plans; pinned versions are revalidated on resume. Publish registry and index revisions atomically or reject stale hits. Draft examples are excluded from production discovery.

```python
# Pseudocode; constants are initial tuning hypotheses.
def retrieve(goal, principal, revision, depth=40):
    eligible = registry.authorized_active(principal, revision)
    # Apply eligibility within each search, not only after global top-K.
    query = build_query(goal, trusted_context_only=True)
    lexical = fts_rank(query, eligible, limit=depth)
    dense = vector_rank(embed(query), eligible, limit=depth)
    metadata = capability_rank(goal, eligible, limit=depth)
    scores = {}
    for ranking in [lexical, dense, metadata]:
        for rank, key in enumerate(unique(ranking), start=1):
            scores[key] = scores.get(key, 0) + 1 / (60 + rank)
    pool = sort_desc(scores)[:min(depth, len(scores))]
    cards = registry.fetch_verified_cards(pool, revision)
    ranked = cross_encoder.rank(goal, cards)
    return stable_sort(ranked, tie_break='tool_id_version')
```

RRF score = sum over rankings of 1/(60 + rank); absent items contribute zero. PostgreSQL FTS uses `tsvector`/`tsquery` ranking, not native BM25. Exact tool IDs and aliases can be matched separately and retained in the rerank pool when authorized. Domain is a soft signal unless the user explicitly requires a provider. Cross-encoder inputs are bounded, reviewed metadata; scores are not probabilities.

At 50–5,000 tools, benchmark exact vector search before adopting HNSW. Filtered ANN may under-return; use iterative scans or authorized exact search as fallback. A failed search channel is recorded; degraded routing may abstain, especially for writes. Cache keys include tenant, authorization fingerprint, registry revision and query; recheck eligibility on use. Never share user-specific results across tenants.

Complexity: RRF is O(C) for C returned hits, sorting O(C log C); reranking cost scales with bounded pool size, while index lookup and recall depend on corpus and filters. Measure rather than assume constant latency.
