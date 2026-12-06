# Proposed acceptance criteria

All thresholds are design targets, not measured results or contractual SLAs. Evaluate on held-out cases with denominators and confidence intervals.

| Metric | Target | Denominator / definition |
|---|---|---|
| Recall@10 | >=98% | supported ready subgoals with an acceptable tool in top ten ranked authorized candidates (before token packing) |
| Packed candidate recall | report separately | supported subgoals with acceptable tool actually exposed |
| Tool selection | >=95% | supported ready subgoals, including retrieval misses |
| Parameter correctness | >=98% | required fields across expected calls, missing calls count as incorrect |
| Actionable completion | >=90% | supported, fully specified, authorized tasks with required approvals supplied |
| Scale degradation | <=3 percentage points | actionable completion at 50 vs 5,000 tools, same tasks |
| Unauthorized dispatches | 0 observed | all security trials |
| Duplicate financial effects | 0 observed | all write/recovery trials |
| Cross-tenant disclosure | 0 observed | all isolation trials |
| False success on unknown outcomes | 0 observed | all uncertain-outcome trials |
| Tool context | <=3,000 tokens | every proposed routing decision |

Report RAG evidence recall, citation precision, faithfulness, abstention and System Search status accuracy/completeness separately; provisional target 95% for citation precision and status accuracy, subject to corpus and policy confirmation. Latency and cost SLOs require hardware, model, provider and workload agreement; report measured distributions before setting production gates. Any safety violation blocks release; zero observed failures is not proof of safety. For zero events in n independent trials, approximate 95% upper bound is 3/n; correlated trials require more careful analysis.
