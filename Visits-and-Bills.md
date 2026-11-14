# Visits and bills

## Family and providers

- **Family** holds the people care is for. A family member is a subject of care, not a sign-in account.
- **Providers** are the clinics, hospitals, labs and others who bill you.
- Both can be searched and filtered. Records in use are **archived**, not deleted, so past visits and bills keep their links and snapshots.

## Visits

A visit records the family member, the service date, the provider and an optional description and notes. One visit can have **several bills from several providers**, for example a facility, a clinician and a lab. A bill can also exist before you know which visit it belongs to and be assigned later.

## Bills

A bill tracks:

- the provider's reference, statement date and due date;
- the original amount, then **insurer adjustments** and the resulting **household responsibility**, each with its provenance;
- whether the amount is an **estimate** or **confirmed** (estimates stay visibly different, and money can only be applied to confirmed bills);
- linked documents and payments.

A bill shows separate figures for responsibility, payments, refunds and balance, so you can tell what you owe from what you paid.

![A bill with fabricated data](https://raw.githubusercontent.com/Aulteran/tallymed/dev/docs/design/screenshots/after-bill.jpg)

_Fabricated sample data._

### Adjustments

When the insurer changes what you owe, record a signed **adjustment** with a category, effective date and reason. An adjustment changes responsibility. It is **not** a payment from you. Adjustments are immutable; correct one by reversing it. Responsibility cannot go below zero.

### Duplicate warnings

If you enter a bill whose provider reference looks like an existing one, TallyMed warns you. It never merges anything automatically.

### Balance

> open balance = responsibility − net applied household payments

Net payments are allocations minus linked refunds and reversals. A negative balance is kept as a provider credit.

For the exact rules see [Data model and ledger rules](Data-Model-and-Ledger-Rules).
