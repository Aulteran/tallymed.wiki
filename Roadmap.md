# Roadmap

TallyMed is built in stages. The public site shows the roadmap at https://aulteran.github.io/tallymed/roadmap/ with descriptive names; this page adds some detail. The site changes status only after the work is accepted and verified.

## Built in the repository

"Built and accepted" means the code is in the repository, was reviewed and was accepted by the owner. **None of it is a released product yet**, and the public site still labels these items as planned until a verified release exists.

| Area | What it delivers | State |
| --- | --- | --- |
| Marketing website | A public introduction and roadmap, with fictional previews | Live |
| Application foundation | Private household workspace: setup, sign-in, invitations, sessions, audit, migrations | Built and accepted |
| Medical expense management | Family members, providers, visits, bills and adjustments | Built and accepted |
| Payments and payment plans | Payments, refunds, reversals and installment plans | Built and accepted |
| HSA reimbursements | Eligibility, claims, receipts and reconciliation | Built and accepted |
| Document management | Private uploads, versions, attachments and an integrity command | Built and accepted |
| Optional AI assistance | LAN-only assistant that proposes document matches for human approval | Built and accepted |
| Self-hosted release | Published container images, operator guide and release tooling | Accepted by the owner; real-world drills and the first stable release are still to come |

## In progress (not shipped)

- An **administrator settings page**, including **email (SMTP) settings** and a **trusted proxy** setting.
- A **password change and reset** system.
- A refreshed **Ledger + Cross** visual design is merged for the next release, which reaches the release branch with the next release merge.

## Before a first stable release

- Record a fresh install, an upgrade and an isolated restore against the published images.
- Run behind a real reverse proxy and firewall, and test the assistant against a real client.
- Complete the dependency licence and secret-scan review, and write release notes.
- Close or accept the known gaps listed in [Installation and self-hosting](Installation-and-Self-Hosting#read-this-before-a-real-deployment).

## Not planned for the first release

Bank or insurer sync, claim submission, tax advice, clinical records, public registration, multi-tenant hosting and currencies other than USD.

Planned work is described as planned until it ships. Follow [Release process](Release-Process).
