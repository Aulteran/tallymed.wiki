# Administration

What an administrator does after installation. Operators (non-administrators) can use the ledger but do not see the Settings group.

## Operators

Open **Operators** (administrators only) to:

- **invite** a person as an operator or an administrator. The invitation is a one-time link shown once, valid for 72 hours by default and single-use;
- **revoke** an unused invitation, and re-issue it;
- change a person's role or disable an account. Sessions are revoked when a role or status changes, and the last active administrator cannot be demoted or disabled.

An invitation link is a credential. Send it privately.

## Assistant

**Assistant** (administrators only) manages credentials for the optional assistant: create (name, permissions, lifetime), see last use, and revoke with a reason. See [Optional AI assistant](Optional-AI-Assistant).

## Audit trail

The audit trail is recorded in the database (the `audit_events` table). There is no screen for browsing it yet, so reading it today means querying the database as the operator. Sensitive details are deliberately minimal.

## Upcoming: administrator settings

A dedicated administrator settings page is being built by another piece of work. It is expected to include **email (SMTP) settings** and a **trusted proxy** setting, so an administrator can enter the address of the reverse proxy whose forwarded headers should be trusted. A **password change and reset** system is being built alongside it.

None of that is shipped. Today:

- the reverse proxy is trusted through the shared `TALLYMED_PROXY_SECRET` environment variable ([Reverse proxy and TLS](Reverse-Proxy-and-TLS));
- there is no email sending, and no password change or reset.

This page will be updated when those features are merged to the release branch.

## Routine tasks

- Back up and rehearse a restore ([Backups and restore](Backups-and-Restore)).
- Upgrade deliberately ([Upgrades](Upgrades)).
- Run `documents verify` after restores and upgrades.
- Rotate assistant credentials when a client changes.
- Keep `deploy/.env` private, and remove `TALLYMED_SETUP_TOKEN` after setup.
