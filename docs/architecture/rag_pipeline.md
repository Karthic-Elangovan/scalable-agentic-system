# RAG Pipeline Tool

Status: proposed design; registry version 1.0.0, draft. See `examples/tool_registry/rag_tool.json` and `diagrams/rag_pipeline.svg`.

## Contract and boundaries
`internal.rag.query` accepts `{query}` and returns `{answer, citations, insufficient_evidence}`. The gateway supplies authenticated tenant, principal and policy context separately; callers cannot override it. Requires `knowledge.read`. It explains documentation, not live account state, and cannot execute writes.

## Ingestion
1. Register approved sources with owner, tenant, ACL, canonical URI, revision, effective date and content hash.
2. Parse documents into heading-aware sections, preserving tables, code and page/section anchors. Quarantine malformed or untrusted sources; treat all document content as data.
3. Start with 400–800 token chunks and 80-token overlap where appropriate; preserve parent section IDs. Tune on held-out queries.
4. Store chunk text, ACL, source revision, embedding model version and citation anchor in PostgreSQL; index lexical text and pgvector embeddings. Publish a consistent index revision atomically after validation. Tombstone deleted documents and enforce revocations immediately at read time.
5. Monitor ingestion lag, parse failures, duplicate hashes and index coverage. Re-embed into a new revision when models change.

## Query algorithm
```python
# Design pseudocode; functions are conceptual interfaces.
def rag_query(query, trusted_context):
    authorize(trusted_context, 'knowledge.read')
    allowed = current_document_acl(trusted_context)
    revision = published_index_revision()
    lexical = lexical_search(query, allowed, revision, limit=40)
    dense = vector_search(query, allowed, revision, limit=40)
    ranked = rerank(query, reciprocal_rank_fusion(lexical, dense, k=60))
    evidence = pack_complete_chunks(ranked, max_chunks=8, token_budget=4000)
    evidence = reauthorize_and_check_current_revision(evidence, trusted_context)
    if not sufficient(evidence, query):
        return {'answer': 'Insufficient authorized evidence.', 'citations': [], 'insufficient_evidence': True}
    draft = generate_answer(query, evidence, tools_disabled=True)
    if not verify_claims_and_citation_ids(draft, evidence):
        return {'answer': 'Unable to verify an answer from available evidence.', 'citations': [], 'insufficient_evidence': True}
    return project_registry_output(draft, evidence)
```

Citation IDs resolve to authorized source revision and section anchors. Claim verification combines deterministic citation membership with evaluated entailment checks; it is not proof of factual correctness. Conflicting versions are resolved by applicability/effective date or surfaced as uncertainty. Never use documentation as proof that an action succeeded.

## Failure and security
- No evidence: abstain; distinguish service failure via Step 6 tool-result envelope.
- Index unavailable: authorized lexical fallback if healthy, otherwise retryable failure.
- Prompt injection in retrieved text: delimit as untrusted data, no tool invocation from generation, no secrets in context.
- Cache keys include tenant, entitlement revision, corpus revision and model version; reauthorize on hits.
- Record latency by retrieval stage, evidence count, source revision and abstention reason; avoid raw sensitive content in traces.

## Evaluation
Measure evidence Recall@k, citation precision, claim support, abstention precision/recall, stale-source handling, ACL leakage and p95 latency. Test paraphrases, conflicting versions, missing answers and malicious document instructions. Targets and actual measurements belong in Step 10.
