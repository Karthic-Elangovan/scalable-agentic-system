# Disputes capability card

Version: 1.0.0 | Status: illustrative discovery metadata

## Capability
List disputes and retrieve known dispute details.

## Search aliases
dispute, claim, chargeback, open dispute, dispute status

## Registry mapping
`paypal.dispute.list`, `paypal.dispute.get`

## Required context
List uses configured page_size and optional prior next_page_token; get requires dispute_id. Customer mapping must be resolved through an authorized source.

## Policy
dispute.read; policy-controlled reads.

## Boundaries and disambiguation
Do not assume user_123 is a provider dispute ID or supported filter. Exhaust authorized pages before claiming no match; report incomplete coverage. No dispute resolution writes registered.

## Example requests
Is there an open dispute from user_123?

## Retrieval contract
Index capability, aliases and boundaries as searchable text; resolve tool IDs against the current registry and filter by tenant, permission, version and active status. Card text is not executable policy. All Step 4 examples are draft.
