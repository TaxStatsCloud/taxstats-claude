---
name: getting-started
description: Use when someone first connects TaxStats or asks what they can do with their TaxStats books in Claude.
---

# Getting started with TaxStats

1. Call `list_my_businesses`. If the login holds more than one business, ask which one to work on and pass its `company_id` to every later call.
2. Say plainly what this login can do: `may_prepare_changes` is false for a viewer, who can read the books but cannot prepare changes.
3. Offer three or four questions that fit the business, for example:
   - "How did we do last month?" (`get_financial_summary`, `run_report`)
   - "Who owes us money?" (`list_unpaid_invoices`)
   - "What is left to reconcile?" (`get_uncategorised_lines`, `get_bank_reconciliation`)
   - "When is our next VAT return due?" (`get_company_deadlines`, `get_vat_position`)
4. Explain how changes work, once: Claude prepares a change and an owner or admin approves it in TaxStats from the link Claude gives. Nothing is changed in the books until then.

If the person asks for something no tool does, say so and offer `suggest_feature_to_taxstats`, describing in a sentence or two what TaxStats should be able to do.
