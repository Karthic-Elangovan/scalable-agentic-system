# Parameter grounding and validation

Use Step 4 `input_schema`, `parameter_sources`, `permissions`, `risk`, and `approval`. A model proposes references to evidence; deterministic code resolves values. Never accept model-authored provenance as proof.

```python
def ground(tool, goal, state, principal):
    values, provenance, missing = {}, {}, []
    for field in declared_fields(tool.input_schema):
        allowed = tool.parameter_sources.get(field, [])
        evidence = resolve_authorized_evidence(field, goal, state, allowed)
        if evidence.conflicting: return CLARIFY(field)
        if evidence.absent:
            if required(field, tool.input_schema): missing.append(field)
            continue
        values[field] = evidence.value
        provenance[field] = evidence.verified_reference
    if missing: return NEED_INPUT_OR_LOOKUP(missing)
    validate_json_schema(values, tool.input_schema)
    validate_business_rules(values, tool, principal)
    validate_entity_ownership(values, principal)
    return GROUNDED(values, provenance)
```

Permitted sources: user, context, configuration, prior_output, lookup, derived. Resolve references against authenticated records and validated prior outputs. Derive dates with merchant timezone and money using decimal arithmetic. Do not invent recipient, item description, currency, invoice ID or user mapping. Reject unknown fields; validate nested constraints and cross-field rules. Optional absent fields are omitted, not guessed. Credentials are injected by the adapter, never the model. Recheck authorization and bind approval to exact tool version and canonical argument hash before execution. Grounding is not execution permission.

Example: invoice ID comes from a verified creation result or authorized lookup; a syntactically valid fabricated ID is rejected. A missing recipient in the assignment's truncated example requires clarification.
