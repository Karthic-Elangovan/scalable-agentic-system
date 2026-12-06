# Reporting capability card

Version: 1.0.0 | Status: illustrative discovery metadata

## Capability
Retrieve transaction pages for deterministic sales aggregation.

## Search aliases
sales volume, revenue, transaction history, last month, reporting

## Registry mapping
`paypal.reporting.transactions`

## Required context
Derived start_date, end_date and page; merchant timezone and agreed sales definition required.

## Policy
reporting.read; policy-controlled reads.

## Boundaries and disambiguation
Retrieve all required pages, deduplicate and aggregate with Decimal by currency. Do not sum unlike currencies or treat every transaction as a sale. Report incomplete results and clarify gross/net definition.

## Example requests
What was my total sales volume last month?

## Retrieval contract
Index capability, aliases and boundaries as searchable text; resolve tool IDs against the current registry and filter by tenant, permission, version and active status. Card text is not executable policy. All Step 4 examples are draft.
