# Documents

Documents are statements, EOBs, receipts and reimbursement evidence, kept privately on the server and linked to the records they support.

## What you can upload

- **PDF, PNG and JPEG only.** The type is decided from the file's bytes, not its name. The declared type and the extension must agree with the content or the upload is refused.
- **10 MB per file** by default (up to 25 MB by setting) and **2 GB per household** by default. See [Environment variables](Environment-Variables).

## Working with documents

- **Upload** a document, then **attach** it to a bill, visit, adjustment, HSA eligibility decision or HSA receipt. A document with no link appears in the **unmatched** queue on the Overview.
- **Versions.** A document can have several versions. Each version is immutable and has a SHA-256 checksum. An attachment is pinned to the exact version you saw, and its link history is kept.
- **Detach, update, remove.** Every change is audited. Removing a document is a **tombstone**, allowed only when it has no active links. The bytes are purged after the retention period (30 days by default); the row, checksum and link history stay.
- **Download.** Downloads check the stored size and checksum first. A file that does not match is never served.

## Where the files live

In a private directory volume, outside the web root, under server-generated random names. Original file names are display-only and never reach a path. The database stores the metadata, so a backup needs **both** the database and the volume. See [Backups and restore](Backups-and-Restore).

## Operator commands

| Command | What it does |
| --- | --- |
| `documents verify` | Compares every stored version with its recorded size and checksum and lists missing, changed and unreferenced files. Exit code 1 on a missing or changed file. |
| `documents cleanup` | Dry run. Shows what would be removed. |
| `documents cleanup --apply` | Removes quarantined and unreferenced objects older than 24 hours and purges expired bytes. Refuses to apply if the database does not appear to match the volume, unless forced. |

## Limits worth knowing

- The **PDF check is best-effort**, not a malware scanner. The real protections are that downloads are attachment-only with `nosniff` and a sandbox policy. See the [FAQ](FAQ#what-does-the-pdf-scan-is-best-effort-mean).
- The **upload rate limit** is 30 attempts per person per minute, counted per process. See the [FAQ](FAQ#what-does-the-upload-rate-limit-is-per-process-mean).
- Uploaded content is treated as untrusted data and is never executed.

Details: the [security spec](https://github.com/Aulteran/tallymed/blob/dev/docs/security.md#documents-and-proposals).
