# Step 6 integration notes

Merge these files into the existing repository without replacing Step 5's README. The three JSON schemas use Draft 2020-12 and describe normalized internal contracts, not LangGraph-native or PayPal-native payloads. Evidence and output references point to access-controlled durable records. Runtime checks are needed for graph integrity, authorization, provenance, status transitions, concurrency and budget enforcement.

Suggested tests (not executed): cyclic plan rejection; missing dependency output; resume after clarification; approval replay with modified amount; revoked tool during resume; concurrent duplicate dispatch; crash after provider success; uncertain send; partial completion; exhausted budget; cross-tenant checkpoint access. Validate that no completed write is repeated and unknown outcomes never become success without evidence.

Framework choice: LangGraph supplies graph routing, checkpoints and interrupts; custom gateway and ledger enforce execution guarantees. A custom state machine could reduce dependencies for simple workflows; Temporal may be justified for long-running distributed workflows. No working prototype or live integration is claimed.
