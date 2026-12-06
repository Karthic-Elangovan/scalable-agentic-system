# Invoicing capability card

Version: 1.0.0 | Status: illustrative discovery metadata

## Capability
Create draft invoices, send existing invoices, check invoice status.

## Search aliases
invoice, bill customer, issue invoice, email invoice, draft, invoice status

## Registry mapping
`paypal.invoice.create`, `paypal.invoice.send`, `paypal.invoice.get`

## Required context
Create requires recipient_email, amount (decimal string), currency, item_description. Send requires invoice_id from prior output or authorized lookup. Get requires invoice_id.

## Policy
invoice.write for create/send; invoice.read for get. Writes require approval and reconciliation on uncertain outcome.

## Boundaries and disambiguation
Create is not send; send acceptance is not delivery. Existing invoice lookup may satisfy the prerequisite without creating another draft.

## Example requests
Send an invoice for USD 50; check whether an invoice was sent.

## Retrieval contract
Index capability, aliases and boundaries as searchable text; resolve tool IDs against the current registry and filter by tenant, permission, version and active status. Card text is not executable policy. All Step 4 examples are draft.
