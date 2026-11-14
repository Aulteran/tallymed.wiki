# Features guide

TallyMed is organised around a simple flow: a **visit** produces one or more **bills**; you make **payments** against bills (sometimes through a **payment plan**); some of those payments are eligible for **HSA reimbursement**; **documents** back all of it up.

![Bills list with fabricated data](https://raw.githubusercontent.com/Aulteran/tallymed/dev/docs/design/screenshots/after-bills.jpg)

_Fabricated sample data._

## The sidebar

| Group | Screens |
| --- | --- |
| (top) | **Overview** |
| Ledger | **Visits**, **Bills**, **Payments**, **Payment Plans**, **HSA** |
| Records | **Documents**, **Proposals** (with a badge for pending items) |
| Household | **Family**, **Providers** |
| Settings (administrators) | **Operators**, **Assistant** |

On a phone the sidebar becomes a Menu button. There is a System / Light / Dark theme button; the choice is stored in a small first-party cookie and nothing else.

## Guides by area

- [Visits and bills](Visits-and-Bills)
- [Payments and payment plans](Payments-and-Payment-Plans)
- [HSA reimbursements](HSA-Reimbursements)
- [Documents](Documents)
- [Optional AI assistant and proposals](Optional-AI-Assistant)
- [Administration](Administration)

## Overview

The Overview shows actionable queues rather than vanity numbers: unmatched documents, overdue installments and reimbursements that are available to claim, plus balances and HSA totals. Each figure links to the filtered records behind it.

## Things that apply everywhere

- **Money is exact.** Amounts are whole cents; there is no rounding. See [Data model and ledger rules](Data-Model-and-Ledger-Rules).
- **History is kept.** Posted events are not edited. Mistakes are corrected with a linked reversal and a reason.
- **Everything is audited.** Who did what and when is recorded in the same transaction as the change.
- **Retries are safe.** Submitting a form twice does not double-count a payment.
- **Archive, do not delete.** Family members and providers in use are archived so history keeps its links.
- **Your input is kept on errors.** If validation fails, dates and amounts you typed stay in the form, and stale-record conflicts are explained.
