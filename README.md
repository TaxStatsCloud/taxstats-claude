# TaxStats for Claude

TaxStats is UK accounting software with an accounting practice behind it. This plugin connects Claude to your business's books on TaxStats, so you can ask about your profit, cash, VAT and unpaid invoices, and have Claude prepare the everyday bookkeeping for you to approve.

## Install

In Claude, add TaxStats from the directory under **Customize**. In Claude Code:

```
/plugin install taxstats --marketplace TaxStatsCloud/taxstats-claude
```

## What it does

- **Answers questions from your own books**: profit and loss, balance sheet, cash cover, VAT position, aged debtors, uncategorised bank lines, deadlines, and the documents you have sent us.
- **Prepares changes, never makes them**: Claude can prepare a sales invoice, a supplier bill, an expense, bank line categorisations and matches, a categorisation rule, a payment reminder or a journal request. Each one waits in TaxStats until an owner or admin of the business approves it. Claude returns a link to the approval page.
- **Passes on what it cannot do**: when you ask for something TaxStats does not do yet, Claude can send your request to the TaxStats team.

It never files anything with HMRC or Companies House, never moves money, and never approves its own changes.

## Skills

- `getting-started`: connect, choose your business, and see what you can ask.
- `month-end-review`: a month-end read of your books and what is still to do.
- `vat-return-prep`: get a VAT quarter ready for your review.
- `chase-unpaid-invoices`: find overdue invoices and prepare reminders.

## What it connects to and sends

The plugin connects to one server, `https://claude.taxstats.co.uk/mcp`, run by TaxStats Ltd. You sign in with your own TaxStats login and choose what Claude may do: read your books, and optionally prepare changes for approval. Claude sends that server the questions and figures you give it; the server reads and writes only the businesses your login can open, and records every call. Nothing else is fetched or run on your machine.

## Who can use it

Any owner, admin or viewer of a business on TaxStats, whether you use TaxStats yourself or through the TaxStats practice. Viewers can read but not prepare changes.

## Support

Help: https://portal.taxstats.co.uk/claude
Privacy: https://portal.taxstats.co.uk/legal/privacy-policy
Contact: info@taxstats.co.uk
