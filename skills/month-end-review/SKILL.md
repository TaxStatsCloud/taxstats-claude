---
name: month-end-review
description: Use when someone wants a month-end or period-end look at their TaxStats books, what changed and what is still to do.
---

# Month-end review

Work from the business's own figures; quote them as TaxStats returns them and do not estimate figures it has not given.

1. Confirm the business (`list_my_businesses`) and the month. Default to the last complete calendar month.
2. Read the result: `run_report` for the profit and loss for the month and the same month last year, and `explain_profit_change` for what moved.
3. Read what is unfinished: `get_uncategorised_lines`, `get_bank_reconciliation`, and `get_books_state`.
4. Read what is owed: `list_unpaid_invoices` and `check_cash_cover` for the coming weeks.
5. Read `list_changes_waiting` so nothing already prepared is prepared twice.
6. Give a short summary: the result, the two or three biggest movements, what is still to reconcile, and who owes the most. Link each figure to the TaxStats screen returned with it.
7. Offer next steps as separate choices, not as a batch: categorise the lines TaxStats has suggestions for (`review_bank_lines`, then `categorise_bank_lines`), and chase the oldest unpaid invoices (see the `chase-unpaid-invoices` skill).

Any change is prepared for approval only; give the approval link and say nothing has changed yet.
