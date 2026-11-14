# TallyMed wiki

**Medical expenses, accounted for.**

TallyMed is a self-hosted medical expense ledger for one family. It keeps visits, provider bills, payments, installment plans, supporting documents and HSA reimbursements in one place that you run yourself. You own the data, and nothing needs an AI service or a cloud account to work.

![The TallyMed overview screen, with fabricated sample data](https://raw.githubusercontent.com/Aulteran/tallymed/dev/docs/design/screenshots/after-overview.jpg)

_Screenshot of the Overview with fabricated sample data._

> **Status: pre-release.** The app, the optional assistant and the operator guide exist in the repository, but no stable release has been published yet, and the fresh-install, upgrade and restore drills have not been recorded against published images. Use fabricated data until a release says otherwise. See [Release process](Release-Process).

## Where to start

| I want to... | Go to |
| --- | --- |
| Try it on my own computer | [Getting started](Getting-Started) |
| Run it for my family on a server | [Installation and self-hosting](Installation-and-Self-Hosting) |
| Look up a setting | [Environment variables](Environment-Variables) |
| Put it behind HTTPS | [Reverse proxy and TLS](Reverse-Proxy-and-TLS) |
| Protect my data | [Backups and restore](Backups-and-Restore) |
| Learn what it can do | [Features guide](Features-Guide) |
| Understand how it protects me | [Security model](Security-Model) |
| Understand the money rules | [Data model and ledger rules](Data-Model-and-Ledger-Rules) |
| Fix a problem | [FAQ](FAQ) and [Troubleshooting](Troubleshooting) |
| Help build it | [Contributing](Contributing) |

## What TallyMed does

- **Visits and bills.** Record a visit and the several bills it can produce (facility, clinician, lab), with insurer adjustments tracked separately from your own payments.
- **Payments and payment plans.** Record what you actually paid, refunds and corrections, and track installment plans as schedules matched to real payments.
- **HSA reimbursements.** Decide which payments are eligible, submit claims, record receipts and see what is available, pending and reimbursed.
- **Documents.** Keep statements, EOBs and receipts privately, linked to the records they support.
- **Optional assistant.** A program on your own network can _propose_ that a document belongs to a bill. A person always approves. It is off unless you turn it on.
- **Private by design.** One household per install, no public sign-up, no tracking, and a documented list of what can leave your server (almost nothing; see [Security model](Security-Model)).

## What it is not

TallyMed does not sync with banks or insurers, does not submit claims for you, does not give tax or eligibility advice, and is not multi-tenant hosting. The first release uses USD and manual entry.

## Upcoming

Other work is in progress while this wiki is written. These are **not shipped** yet, and the pages mark them as upcoming: an administrator settings page (including email settings and a trusted-proxy setting), and password change and reset. See [Roadmap](Roadmap).

## Licence

TallyMed is free software under the GNU Affero General Public License v3 only. See [Licence](Licence).
