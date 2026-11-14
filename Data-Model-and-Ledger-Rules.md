# Data model and ledger rules

How TallyMed counts money. The authoritative text is in the repository: [ledger rules](https://github.com/Aulteran/tallymed/blob/dev/docs/ledger.md), [architecture](https://github.com/Aulteran/tallymed/blob/dev/docs/architecture.md) and [contracts](https://github.com/Aulteran/tallymed/blob/dev/docs/contracts.md). This page is a friendly summary.

## Money

- Amounts are **integer US-dollar cents**, stored as PostgreSQL `bigint`. No floating point, no rounding.
- At interfaces, cents travel as decimal strings and are strictly validated. Fractional cents, overflow, impossible dates and negative inputs to positive-only operations are rejected.
- Dates for service and due dates are date-only; events are UTC timestamps.

## The main records

| Records | What to know |
| --- | --- |
| Household, user, session | One household per install. Accounts are different from family members. |
| Family member, provider, visit | A visit belongs to a member and a provider. Records in use are archived. |
| Bill, bill adjustment | A bill may link to a visit. Adjustments carry the signed effect, category, date and reason. |
| Payment, payment allocation | A positive cash event applied to one or more bills; unapplied cash is explicit. |
| Refund, refund allocation | Linked to original allocations; cumulative refunds are capped at what was paid. |
| Plan, installment, installment match | A schedule of obligations; matches reference existing allocations. |
| Eligibility decision | Per payment allocation, with amount, rationale, evidence. |
| Claim, claim line, receipt | Claims reserve; receipts record cash and map to lines or eligible allocations. |
| Document, version, attachment, proposal | Opaque ids, checksums, version-pinned links and assistant proposals. |
| Audit event, idempotency record | Who, what, when; replay protection. |

## Bills and cash

- **Responsibility** comes from the confirmed bill amount plus signed adjustments, and cannot go below zero. An insurer adjustment changes what you owe and creates no cash payment.
- **Open balance** = responsibility − net applied household payments. Net payments are allocations minus linked refunds and reversals. A negative balance is kept as a provider credit.
- **Unapplied cash** is shown separately.
- Posted events are **immutable**. Corrections are linked reversals plus a replacement, with a reason. A billing credit and a cash refund are different things; one is never inferred from the other.

## Plans

An installment is an obligation. A plan match points at an existing payment allocation; it creates no cash and no extra payment on the bill. Late status comes from the due date and unpaid amount. Schedule revisions keep earlier matched history.

## HSA

- Eligible amount per allocation is a **decision** with rationale and evidence; unknown or pending contributes **zero**.
- Ceiling per allocation = the lesser of the decided amount and net cash.
- **Pending** = reserved and not yet received or released. **Received** = receipts less reversals. **Available** = max(0, eligible − pending − received). **Needs review** = excess after a refund, reversal or reduced eligibility; it freezes new claims for that allocation and keeps history.

See [HSA reimbursements](HSA-Reimbursements) for the worked example.

## Safety under retries and races

One logical request has one financial effect. Replays return the original result. Money writes lock affected rows in a deterministic order, or retry serialization conflicts, and balance changes, validation and audit rows commit atomically. Exports read one consistent snapshot.

## How it is tested

The test suite covers cent arithmetic, combined allocations, duplicate submissions, simultaneous writers, stale approvals, negative balances, refunds before and after claims, partial receipts, reversals, rollback after an injected error, data from earlier migrations and export reconciliation, all with fabricated data against a disposable PostgreSQL.
