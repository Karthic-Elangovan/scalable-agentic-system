# Scalable Agentic System

### A retrieval-driven, stateful and policy-governed architecture for large-scale tool ecosystems

**Project status:** Architecture and system design proposal — not an implemented or benchmarked application.

## 1. Overview

This repository presents a proposed architecture for an agentic system capable of discovering, selecting and executing tools across an ecosystem of hundreds to thousands of APIs through natural-language interactions.

The central challenge is that exposing every available tool to a large language model (LLM) increases context consumption and decision complexity, potentially leading to incorrect tool selection, hallucinated parameters and incomplete workflows.

The proposed solution decouples the total registered tool inventory from the number of tools exposed to the LLM at each decision step. It combines hybrid retrieval, constrained planning, deterministic validation, durable workflow state and governed execution.

The accompanying [six-page design report](docs/Scalable_Agentic_System_Proposal.pdf) provides the formal architectural proposal and decision rationale.

## 2. Design objectives

- Support an initial inventory of 50+ PayPal APIs and scale to 500, 1,000 and potentially 5,000+ heterogeneous tools.
- Discover relevant capabilities dynamically instead of attaching every tool to the model context.
- Support single-tool and multi-step workflows with explicit data dependencies.
- Ground execution parameters in user input, trusted configuration, verified lookups or previous tool results.
- Provide independent RAG and System Search capabilities.
- Enforce authorization, approval policies and execution safeguards outside the LLM.
- Recover safely from failures and preserve traceable workflow state.
- Enable measurable evaluation of accuracy, latency, cost and reliability.

## 3. Proposed architecture

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#ffffff','primaryTextColor':'#000000','primaryBorderColor':'#000000','lineColor':'#000000','secondaryColor':'#ffffff','tertiaryColor':'#ffffff','background':'#ffffff'}}}%%
flowchart TD
    U[User / Chat Interface] --> I[Intent and Context Understanding]
    I --> R[Permission-Aware Hybrid Retrieval]
    T[(Versioned Tool Registry)] --> R
    R --> K[Reranking and Adaptive Shortlisting]
    K --> P[Constrained Planner]
    P --> V[Parameter Grounding and Policy Validation]
    V -->|Approved| E[Execution Gateway]
    V -->|Missing information or approval| H[Clarify / Await Approval]
    H --> I
    E --> A[External API Tools]
    E --> B[RAG Pipeline Tool]
    E --> C[System Search Tool]
    A --> O[Outcome Verification]
    B --> O
    C --> O
    O -->|Next subgoal| R
    O -->|Completed or safely stopped| F[Grounded Response]
    S[(Durable Workflow State)] -.- P
    S -.- E
    S -.- O
    L[Observability and Audit] -.- E
    L -.- R
```

The architecture uses a bounded planner-executor loop rather than a collection of autonomous agents for every API or provider. Specialized components perform retrieval, planning, validation, execution and verification. The LLM proposes actions; deterministic application logic controls execution.

## 4. Tool discovery and routing

Tools are registered using a canonical contract containing a stable identifier, version, capability description, input/output schemas, permissions, risk classification and execution metadata.

For each user request or workflow subgoal:

1. Interpret the objective and identify relevant entities and constraints.
2. Filter tools by authorization, availability and applicable policy.
3. Retrieve candidates using lexical, semantic and structured metadata search.
4. Fuse rankings using Reciprocal Rank Fusion and rerank the strongest candidates.
5. Expose a small, token-budgeted shortlist to the planner.
6. Expand or reformulate retrieval when evidence is insufficient; clarify or abstain if ambiguity remains.
7. Validate the selected tool, parameter provenance and execution policy before invoking it.
8. Verify the outcome and repeat discovery for the next subgoal if required.

The correct tool may still be missed during retrieval. Adaptive expansion, cross-domain discovery and evaluation of retrieval recall are therefore essential; a fixed top-K alone is not a correctness guarantee.

### Illustrative context scaling

Assuming 300 tokens per tool definition and a shortlist of 10 tools:

| Registered tools | All tools exposed | Shortlisted tools exposed |
| ---: | ---: | ---: |
| 50 | 15,000 tokens | 3,000 tokens |
| 500 | 150,000 tokens | 3,000 tokens |
| 1,000 | 300,000 tokens | 3,000 tokens |
| 5,000 | 1,500,000 tokens | 3,000 tokens |

These figures are arithmetic illustrations, not measured performance. They exclude prompts, history, tool results, retrieval overhead and additional model calls. Actual shortlist size is adaptive. The design bounds tool-definition context per decision, not total workflow complexity or accuracy degradation.

## 5. PayPal case study

| Natural-language request | Proposed execution workflow |
| --- | --- |
| Send an invoice for $50 to a customer | Resolve recipient and required invoice details → validate and authorize → create draft invoice → capture returned invoice ID → send invoice → verify status. |
| What was my total sales volume last month? | Resolve calendar boundaries and sales definition → retrieve transaction-reporting pages → filter qualifying transactions → aggregate with decimal arithmetic by currency → return totals and coverage. |
| Is there a dispute open from user_123? | Resolve the user to an authorized provider identity or transaction reference → retrieve relevant disputes → inspect status and pagination → return matching open cases or an explicit uncertainty. |

Representative PayPal REST endpoints:

| Capability | Method and endpoint |
| --- | --- |
| Create invoice | `POST /v2/invoicing/invoices` |
| Send invoice | `POST /v2/invoicing/invoices/{invoice_id}/send` |
| Retrieve invoice | `GET /v2/invoicing/invoices/{invoice_id}` |
| Search transactions | `GET /v1/reporting/transactions` |
| List disputes | `GET /v1/customer/disputes` |
| Retrieve dispute | `GET /v1/customer/disputes/{dispute_id}` |

An application-level user identifier such as `user_123` is not assumed to be a valid PayPal dispute filter. Identity resolution and authorized transaction correlation are required. Missing invoice fields must be clarified or supplied by approved business configuration, not invented by the model.

The actual assignment Postman collection was not supplied. These workflows use representative public PayPal REST contracts and must be checked against the collection, account permissions and provider requirements before implementation.

## 6. Additional capabilities

| Tool | Responsibility | Trust boundary |
| --- | --- | --- |
| RAG Pipeline Tool | Retrieve product documentation, guides and policies; generate evidence-grounded answers with citations. | Document-level access controls; retrieved text is untrusted data, not executable instructions. |
| System Search Tool | Discover authorized system capabilities and retrieve the status of the user's previous requests. | Query approved registry and execution-ledger views; redact sensitive fields and enforce tenant/user isolation. |

Both are independently registered tools with typed inputs and outputs. They may participate in composite workflows, but neither can grant execution permissions or bypass policy checks.

## 7. Technology decisions

| Layer | Proposed technology | Rationale |
| --- | --- | --- |
| Orchestration | LangGraph | Explicit state transitions, conditional routing, checkpoints and human-in-the-loop workflows. |
| Application | Python | Mature API, validation and AI integration ecosystem. |
| Registry and persistence | PostgreSQL | Transactional metadata, workflow records and versioned contracts. |
| Semantic retrieval | pgvector | Vector search alongside relational metadata and permission filters. |
| Lexical retrieval | PostgreSQL full-text search | Exact terminology and identifier matching without a separate search service initially. |
| Ranking | Reciprocal Rank Fusion + cross-encoder | Combine complementary retrieval signals and improve candidate discrimination. |
| Validation | Pydantic / JSON Schema | Typed contracts and deterministic structural validation. |
| Execution | Custom typed API adapters | Explicit control over authentication, side effects, retries and reconciliation. |
| Observability | OpenTelemetry + LangSmith | Infrastructure telemetry and agent-level tracing/evaluation, with sensitive-data redaction. |
| Model integration | Provider-independent interface | Evaluate and replace models without redesigning the orchestration layer. |

LangGraph is preferred over role-oriented multi-agent frameworks such as CrewAI for explicit control of financial workflows. A custom state machine offers greater control but increases orchestration maintenance. LlamaIndex is a useful retrieval alternative, while DSPy can support optimization of model-driven components. Temporal may become appropriate when durable distributed execution requirements exceed the initial orchestration design.

These are proposed choices, not claims of installed dependencies or deployed infrastructure.

## 8. State, reliability and security

Workflow state records the request identity, objective, plan, verified parameters, tool versions, step outcomes, approvals and execution status. Durable checkpoints and an execution ledger support recovery independently of conversational history.

- Revalidate authorization and tool contracts at execution time.
- Bind approvals to the exact action and parameters; invalidate them when the action changes.
- Retry transient failures with bounded backoff where safe.
- Use provider-supported idempotency keys and reconcile ambiguous write outcomes before retrying.
- Preserve partial progress and escalate unresolved financial operations rather than repeating them blindly.
- Bound planning loops, execution steps, time and token budgets.
- Keep credentials outside model context and redact sensitive trace data.

Exactly-once side effects cannot be guaranteed across arbitrary third-party APIs. The design aims to reduce duplicate execution risk and explicitly represent uncertain outcomes.

## 9. Scalability strategy

| Scale | Architectural evolution |
| --- | --- |
| 50+ tools | Modular application, versioned registry, hybrid retrieval and stateful orchestration. |
| 500+ tools | Configuration-driven onboarding, provider adapters, stronger ranking and provider-specific rate limits. |
| 1,000–5,000+ tools | Independently scalable retrieval and execution workers, queues, caching, backpressure and workload isolation where justified by measurements. |

Tool count and concurrent user load are separate scaling dimensions. Infrastructure should evolve based on measured bottlenecks rather than tool count alone. New tools require validated contracts, appropriate authentication and business metadata, but should not normally require changes to the core planner.

## 10. Evaluation and observability

Compare all-tools-in-context, lexical retrieval, semantic retrieval, hierarchical routing and the proposed hybrid adaptive approach under equivalent models, tasks and tool inventories. Record context-limit failures for baselines that cannot fit the inventory.

| Metric | Initial proposed acceptance target |
| --- | --- |
| Retrieval Recall@10 | ≥ 98% |
| Tool selection accuracy | ≥ 95% |
| Parameter correctness | ≥ 98% |
| End-to-end task success | ≥ 90% |
| Task success degradation from 50 to 5,000 tools | ≤ 3 percentage points |
| Unauthorized executions | 0 in security test suite |
| Duplicate financial executions | 0 in failure-injection test suite |

These are unvalidated engineering targets, subject to calibration. No benchmark results are claimed. Also measure p50/p95/p99 latency, token usage, cost per successful task, clarification quality and recovery success. Include near-duplicate tools, missing parameters, multi-step workflows, unsupported requests, prompt injection and ambiguous API outcomes in the test suite.

Trace each request across retrieval, candidate ranking, planning, validation, execution and outcome verification using correlated identifiers and redacted structured events.

## 11. Repository organization

The following is the intended supporting artifact layout. Directories and files are added as the design package is assembled.

```text
scalable-agentic-system/
├── README.md
├── docs/                 # PDF report, architecture notes and decision records
├── diagrams/             # Architecture and workflow diagrams
├── schemas/              # Canonical machine-readable contracts
├── examples/             # Tool definitions, capability cards and workflows
├── pseudocode/           # Retrieval, planning and execution algorithms
├── prompts/              # Proposed model instructions
├── evaluation/           # Evaluation methodology and test cases
└── .gitignore
```

## 12. Scope and limitations

This is a design-only submission. It does not claim a working prototype, live PayPal integration, experimentally validated accuracy or production readiness. Retrieval misses, ambiguous intent, stale contracts, provider outages and uncertain external side effects remain residual risks. The proposed architecture addresses these through bounded recovery, explicit validation, observability and safe stopping conditions rather than assuming perfect model behavior.

## 13. References

- [PayPal Invoicing API](https://developer.paypal.com/docs/api/invoicing/v2/)
- [PayPal Transaction Search API](https://developer.paypal.com/docs/api/transaction-search/v1/)
- [PayPal Customer Disputes API](https://developer.paypal.com/docs/api/customer-disputes/v1/)
- [LangGraph documentation](https://docs.langchain.com/oss/python/langgraph/overview)
- [LangSmith documentation](https://docs.langchain.com/langsmith/home)
- [pgvector](https://github.com/pgvector/pgvector)
- [OpenTelemetry documentation](https://opentelemetry.io/docs/)
- [ToolLLM: Facilitating Large Language Models to Master 16000+ Real-world APIs](https://arxiv.org/abs/2307.16789)
- [Berkeley Function Calling Leaderboard](https://gorilla.cs.berkeley.edu/leaderboard.html)

## Conclusion

Scalable agentic systems should treat tools as discoverable, versioned and governed capabilities rather than static prompt attachments. Retrieval-driven selection limits the model's immediate decision space, while stateful orchestration and deterministic execution controls provide a foundation for reliable multi-tool workflows. The architecture's effectiveness must ultimately be established through controlled evaluation.
