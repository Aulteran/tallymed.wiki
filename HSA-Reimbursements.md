# HSA reimbursements

TallyMed helps you keep track of reimbursements from a health savings account. It does **not** submit claims, talk to your HSA administrator or decide what is eligible. You decide; TallyMed does the bookkeeping.

## How it works

1. **Eligibility decision.** For a payment allocation you record an eligible amount with a rationale and evidence. A date, a category or an AI suggestion alone never makes something eligible. With no decision, the eligible amount is **zero**.
2. **Ceiling.** The most that can ever be claimed for an allocation is the lesser of the decided amount and the net cash actually paid.
3. **Claim.** When you submit a claim to your HSA administrator, record it in TallyMed. It **reserves** amounts on the allocations it covers. Claim references are unique.
4. **Receipt.** When money actually arrives, record a **receipt** and allocate it to the claim lines (or directly to eligible allocations for a reimbursement you initiated outside TallyMed, with an explicit source and evidence). Receipts are reversed whole, and a reversal makes the amount available again. Receiving reimbursement does **not** reduce what you owe a provider.
5. **Reconciliation.** Claims can be partly fulfilled, fulfilled, rejected or cancelled, with history kept.

## The four numbers

| Figure | Meaning |
| --- | --- |
| **Pending** | Reserved by claims and not yet received or released |
| **Received** | Reimbursement receipts, less reversals |
| **Available** | Eligible cents − pending − received, never below zero |
| **Needs review** | Pending or received amounts that now exceed what is eligible, for example after a refund |

When something **needs review**, new claims and external reimbursements for that allocation are frozen and the mismatch is shown until you resolve it. Real historical cash is never rewritten.

### Worked example

A $120 bill has a $75 applied payment, of which $60 is confirmed eligible. A $50 claim is submitted and a $20 receipt arrives. The provider balance is $45, $30 is pending, $20 is reimbursed and $10 is available. If a refund later reduces the cash paid, TallyMed recomputes eligibility from the remaining cash and flags any excess for review.

![An HSA-eligible payment, fabricated data](https://raw.githubusercontent.com/Aulteran/tallymed/dev/docs/design/screenshots/after-hsa-payment.jpg)

_Fabricated sample data._

## Evidence and exports

You can attach documents (for example EOBs and receipts) to eligibility decisions and to receipts. The HSA area also has a CSV export of the ledger figures, capped at 20,000 rows, produced from one consistent snapshot.

Full rules: [Data model and ledger rules](Data-Model-and-Ledger-Rules).
