# Payments and payment plans

## Payments

A payment is **real money you paid**: a date, an amount, a method or reference and one or more **allocations** to bills. A payment can be split across several bills, and anything not applied stays visible as **unapplied** cash.

Rules you will notice:

- Cash is applied only to **confirmed** bills and never above the bill's open balance.
- An allocation cannot be edited. Fixing a mistake means a **reversal** (a correction) with a reason.
- A **refund** is a separate, explicit cash event linked to the original allocation. A refund is not the same as a billing credit, and TallyMed never guesses one from a lower statement total.
- A billing **credit** only arises from a later adjustment.

## Payment plans

A plan tracks an agreement to pay over time: its total scope, cadence, due dates and the installment schedule.

- A plan covers the **confirmed bills of one provider**.
- An **installment** is a scheduled amount, an obligation. It is not cash.
- You **match** actual payment allocations to installments. A match is a reference to an existing payment; it creates no new cash and no extra payment on the bill. Matches can be partial.
- Status is shown as upcoming, partial, paid or overdue. Overdue is based on the due date and unpaid amount, using UTC dates.
- If a payment allocation later shrinks (for example after a refund), the matches are released automatically.
- **Revising** a schedule keeps earlier history and carries matches forward.
- Cancelling a plan is final.

![Payments with fabricated data](https://raw.githubusercontent.com/Aulteran/tallymed/dev/docs/design/screenshots/after-hsa-payment.jpg)

_Payment detail with fabricated data._

See [HSA reimbursements](HSA-Reimbursements) for what happens to paid cash next.
