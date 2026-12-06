# Internal tool integration

Both tools are retrieved through the same permission-aware registry and invoked through the Step 6 execution gateway. They use separate adapters (`internal.knowledge`, `internal.system`), independent indexes and access policies. Neither tool may grant permissions, alter the registry or initiate financial operations.

| Request | Routing | Completion rule |
|---|---|---|
| How do I send an invoice? | RAG | Supported documentation with citations |
| What invoice tools are available? | System Search / capabilities | Authorized registry entries with lifecycle status |
| What happened to my last request? | System Search / requests | Verified ledger state |
| Explain invoicing and send an invoice | RAG then separately planned API workflow | Documentation answer plus independently approved and verified write |
| Why did my last invoice fail and how do I fix it? | System Search then RAG using redacted diagnostic context | Verified status and cited guidance; no automatic retry |

## Orchestration
Retrieve per subgoal; validate tool ID/version, input schema and provenance; enforce current authorization and lifecycle; execute adapter; validate output schema; persist output reference and result envelope; verify business outcome; generate grounded response. For mixed requests, use only authorized, minimized outputs across tools. RAG citations cannot authorize execution. System Search results cannot establish product guidance unless separately sourced.

## Contract compatibility
The Step 4 contracts are unchanged. System Search's generic result objects are intentionally refined by adapter-side allowlists; a future version should add discriminated typed results and explicit pagination/coverage metadata. Until then, do not claim exhaustive results when coverage is unknown. RAG's string citations require a trusted resolver. Step 6 tool-result envelope carries failures separately from successful output payloads.

## Design assumptions
PostgreSQL/pgvector and lexical search are reused; separate logical corpora prevent knowledge and operational records from being conflated. Initial retrieval depths and chunk sizes are tunable hypotheses. No actual documentation corpus, operational ledger, live model or provider credentials were supplied. These are design specifications, not runtime implementations.
