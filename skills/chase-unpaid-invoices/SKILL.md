---
name: chase-unpaid-invoices
description: Use when someone wants to see who owes them money on TaxStats or to chase overdue invoices.
---

# Chasing unpaid invoices

1. Read `list_unpaid_invoices` and list them oldest first: customer, invoice number, amount due and days overdue, as TaxStats returns them.
2. Ask which customers to chase. Do not choose for them.
3. For each one they pick, prepare `send_payment_reminder`, quoting their request. The reminder waits in TaxStats for an owner or admin to approve; nothing is sent until then. Give the approval link.
4. If a customer has paid already, suggest matching the payment instead: find the bank line (`find_transactions`) and prepare `match_bank_line`.
