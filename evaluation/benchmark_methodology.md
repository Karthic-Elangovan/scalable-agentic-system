# Benchmark methodology

## Registry scale and baselines
Use nested catalogs of 50, 100, 500, 1,000 and 5,000 tools, retaining the same gold tools and adding realistic synthetic distractors (similar names, overlapping operations, different providers, read/write variants). Record catalog hashes and distractor composition. Include cross-provider tasks only where corresponding mock tools exist. Do not duplicate identical descriptions merely to inflate size.

Compare A: all tools exposed (record infeasible context overflow); B: lexical only (PostgreSQL FTS); C: dense only; D: hierarchical domain routing; E: hybrid RRF + rerank with fixed shortlist; F: proposed hybrid + adaptive shortlist. Use the same downstream planner, grounding, policy, mock adapters and model for all arms. For B–F enforce the same 3,000 tool-token budget; A is an unconstrained diagnostic baseline subject to model context limits. Also compare a budget-matched truncated baseline, explicitly labeled. No unsafe baseline bypasses policy.

## Proposed configuration
RRF k=60; retrieval depths 40/80/160 per channel; shortlist caps 5/10/20; count serialized tool tokens with actual model tokenizer. Keep settings frozen on held-out runs. Report actual candidate counts and budget failures. Ablate reranking, metadata channel and expansion individually. Compare exact vector search vs approximate index at larger catalogs to quantify recall loss.

## Load testing
Run concurrency 1, 5, 10, 25 and 50 against identical hardware, with warm and cold caches separately. Use fixed arrival-rate tests as well as closed-loop concurrency; report offered vs achieved throughput, queue latency, error rates, CPU/RAM and index size. Run a warm-up followed by at least 15 minutes steady state per configuration, repeat three times. Use mock latency distributions with fixed seeds; separately report real sandbox latency if available. Do not conflate active processing with human approval wait time.

## Result template
Record catalog_size, baseline, seed, model_revision, dataset_hash, n, recall_at_10, selection_accuracy, parameter_exact, actionable_completion, safe_disposition, p50_ms, p95_ms, p99_ms, tool_tokens, total_tokens, cost, unauthorized_dispatches, duplicate_effects, leakage_events, overflow_count. Publish raw sanitized per-case outcomes and aggregate confidence intervals. No results are supplied because no implementation has been run.
