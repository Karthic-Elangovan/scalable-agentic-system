# Adaptive routing and constrained selection

Input: one subgoal, authenticated context, pinned registry revision. Output: SELECTED(tool ID/version), CLARIFY, UNSUPPORTED, or DISCOVERY_INCONCLUSIVE. No execution authority is granted by selection.

```python
MAX_TOOL_TOKENS = 3000
MAX_ROUNDS = 3
DEPTHS = [40, 80, 160]
SHORTLISTS = [5, 10, 20]

def route(goal, principal, revision, budget):
    seen = set()
    for round in range(MAX_ROUNDS):
        if budget.expired(): break
        ranked = retrieve(reformulate(goal, round), principal,
                          revision, DEPTHS[round])
        # Rotate candidates across rounds to avoid repeating a full shortlist.
        cards = prioritize_unseen(ranked, seen)
        candidates = pack_complete_cards(cards, SHORTLISTS[round],
                                         MAX_TOOL_TOKENS)
        if not candidates: continue
        seen.update(c.key for c in candidates)
        # Count actual serialized tool schemas using the model tokenizer.
        # Never truncate required schema fields to fit.
        decision = planner.choose(goal, candidates,
            allowed_ids=[c.key for c in candidates],
            allow_abstain=True, budget=budget)
        if decision.kind == 'clarify' and missing_user_fact(decision, goal):
            return CLARIFY(decision.question)
        if decision.kind != 'select': continue
        if decision.key not in [c.key for c in candidates]: continue
        tool = registry.get(decision.key, revision)
        if not registry.authorized_active_now(tool, principal): continue
        if not capability_matches(goal, tool): continue
        if not calibrated_acceptance(goal, tool, ranked, decision): continue
        return SELECTED(tool.key)
    if registry.proves_capability_absent(goal, principal):
        return UNSUPPORTED()
    return DISCOVERY_INCONCLUSIVE()
```

Acceptance combines capability compatibility, reranker margin, ambiguity and held-out calibration; do not use self-reported LLM confidence as a probability. If calibration is unavailable, treat uncertain selections conservatively and require clarification/review. Missing required parameters do not necessarily imply the wrong tool; pass selected tools to grounding. If a full schema alone exceeds the token budget, use a reviewed compact adapter contract or abstain; never silently omit constraints. Count tool-definition tokens separately from total model context and enforce both. Budget also limits wall time and model calls. Retrieval exhaustion is not proof of absence.

For multi-step goals, route each subgoal independently using verified prior outputs. Do not force all tools into one prompt. General chat can bypass routing; RAG and System Search are independently registered candidates. Explicit system-capability questions route to System Search, not a write API.

## Example (illustrative, not measured)

Goal: send an existing invoice. `paypal.invoice.send` is relevant; `paypal.invoice.create` creates only a draft; `paypal.invoice.get` reads status. If send is initially ranked 11th, the next retrieval round can expose it through increased depth and rotation. If no existing invoice ID is grounded, resolve or ask before execution. A create-and-send goal is decomposed into separate steps.
