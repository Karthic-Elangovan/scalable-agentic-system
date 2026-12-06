# Payments capability card

Version: 1.0.0 | Status: illustrative discovery metadata

## Capability
Discover payment capabilities such as capture, refund and payment status; not yet executable in the sample registry.

## Search aliases
payment, capture, refund, transaction, payment status

## Registry mapping
None in Step 4. Reporting transactions is a separate read capability.

## Required context
Provider-specific contracts and identity resolution required before activation.

## Policy
No execution permission inferred from this card. Future writes require risk review and appropriate approvals.

## Boundaries and disambiguation
Do not substitute invoice creation for payment capture or transaction search for refund. Use authorized capability discovery; abstain if unsupported.

## Example requests
Can I refund a payment? What payment tools are available?

## Retrieval contract
Index capability, aliases and boundaries as searchable text; resolve tool IDs against the current registry and filter by tenant, permission, version and active status. Card text is not executable policy. All Step 4 examples are draft.
