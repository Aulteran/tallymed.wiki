# Security model

A plain-language summary of how TallyMed protects a household's records. The detailed, authoritative specification is the repository's [security document](https://github.com/Aulteran/tallymed/blob/dev/docs/security.md); the reporting policy is in [SECURITY.md](https://github.com/Aulteran/tallymed/blob/dev/SECURITY.md).

TallyMed is **pre-release**. These are the controls the code implements and tests, not a claim that a deployment is certified or audited.

## Reporting a vulnerability

Do not open a public issue. Use GitHub's private vulnerability reporting (**Security → Report a vulnerability**) with synthetic data and reproduction steps, and never include real records, credentials, backups or live MCP details.

## Accounts and access

- **One household per install.** There is no public registration. Accounts are created by the first-run setup and then by administrator-issued invitations.
- **Roles.** Administrators can manage operators and the assistant. Operators work with the ledger. Every action checks the role, the household and the record independently of what the screen shows.
- **Invitations** are single-use links valid for 72 hours by default; only a digest is stored. An unused invitation can be revoked and re-issued.
- The **last active administrator** cannot be demoted or disabled.

## First-run setup token

While no administrator exists, `/setup` accepts a one-time **setup token**: either one you define or a random 256-bit token the server generates and prints once to its console. It is compared in constant time, never stored in the database, audit log or structured logs, and limited to ten wrong guesses in 15 minutes (five per client address), after which even the right token is refused until the window passes or the server restarts. Once an administrator exists, `/setup` returns 404 and the token is meaningless.

## Passwords and sessions

- Passwords are hashed with **Argon2id**; 12 to 128 characters. Unknown accounts take comparable time and return the same generic error.
- Sessions use a 256-bit random token in a `__Host-` `Secure` `HttpOnly` `SameSite=Lax` cookie. Only a digest is stored. Sessions expire after 12 hours absolute or 2 hours idle, and are revoked at logout and on role or status changes.
- **Upcoming:** a password change and reset system is in progress and is not shipped.

## Sign-in lockout

Five failed sign-ins lock an account for 15 minutes, and twenty failures from one trusted client address block that address. Addresses count only when the trusted proxy supplied them. See [what the shared-address lockout means](FAQ#what-is-the-shared-address-lockout) for the consequences.

## Requests

- Every state-changing request needs the canonical `Origin` (or `Referer`), no cross-site `Sec-Fetch-Site`, and, once signed in, a per-session CSRF token.
- Bodies are limited (8 KiB for forms and JSON), strictly parsed, and reject unknown or duplicate fields.
- Errors use stable codes. Logs are passed through a redactor and never include bodies, cookies or driver messages.
- The app uses the configured canonical origin, never the `Host` header, for redirects and cookies. Forwarded headers are trusted only with the proxy secret. See [Reverse proxy and TLS](Reverse-Proxy-and-TLS).

## Uploads

Content-sniffed PDF, PNG and JPEG only; size and quota limits; server-generated storage keys; private file permissions; write, read back and compare checksums; downloads that verify the checksum and are attachment-only with `nosniff` and a sandbox policy. See [Documents](Documents) for details and honest limits.

## The assistant boundary

Off by default; a separate process with its own restricted database role that cannot change money, documents, accounts or credentials; scoped, expiring, revocable credentials; no approval tool; and approval only by a signed-in person who sees exactly what will be attached. See [Optional AI assistant](Optional-AI-Assistant).

## Audit

Sign-ins, setup, invitations, account changes, every financial and document mutation, assistant activity and approvals are written **in the same transaction** as the change. The audit table rejects update, delete and truncate. Audit detail avoids free text such as notes and file names.

## What data leaves the server

By default, **nothing is sent anywhere by the app.** Specifically:

- no analytics or tracking, and no third-party requests (fonts and icons are bundled; a test asserts it);
- no automatic bank, insurer or HSA connection;
- the only theme cookie is first-party and holds the word `light` or `dark`.

Data leaves only when **you** cause it: a backup you copy elsewhere, a screenshot you share, or an assistant client that forwards what it reads. See the [data boundary](Optional-AI-Assistant#what-data-leaves-your-server). Pulling images from the registry and fetching the source are the only outbound steps during installation.

## Known gaps

Documented, not hidden: no password change or reset yet, shared-address lockout, the MCP role setup step, best-effort PDF scanning, a per-process upload rate limit, and no expired-session pruning, global hashing cap or automated backups. See [Installation and self-hosting](Installation-and-Self-Hosting#read-this-before-a-real-deployment).
