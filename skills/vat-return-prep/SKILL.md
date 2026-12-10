---
name: vat-return-prep
description: Use when someone asks to get a VAT return or VAT quarter ready on TaxStats.
---

# Getting a VAT quarter ready

TaxStats calculates the VAT return from the books. This skill gets the books ready and explains the figures; it does not calculate the return itself and does not file it.

1. Confirm the business and read `get_company_deadlines` for the quarter and its due date.
2. Read `get_vat_position` for the quarter and quote its figures as returned.
3. Read `get_uncategorised_lines` for the quarter. Every uncategorised bank line is VAT that is not yet in the return; say how many there are and their total.
4. For lines TaxStats has suggestions for, run `review_bank_lines` and show the person what would be categorised and with which VAT treatment. Prepare `categorise_bank_lines` only for the lines they agree to, quoting their request.
5. Remind them that filing happens in TaxStats: the return is reviewed and signed off there before anything goes to HMRC.
