# Backups and restore

TallyMed holds medical and financial information, so a backup is as sensitive as the live database. Automated backups are **not built yet**; this page describes the manual procedure from the repository's [operations guide](https://github.com/Aulteran/tallymed/blob/dev/docs/operations.md#encrypted-backup), where the full commands are kept.

## What a recovery set contains

Three parts that must stay together:

1. a **PostgreSQL dump**;
2. the **private document volume** (the uploaded files);
3. the **configuration**: `deploy/.env` (which holds secrets) and your reverse proxy configuration.

Encrypt the set before it leaves the host, and keep the decryption key somewhere else.

## Making a backup

In outline (use the exact commands from the operations guide):

1. Stop the web service briefly so nothing can write between the database dump and the volume copy.
2. Dump the database in PostgreSQL's custom format.
3. Copy the documents volume to a tar file.
4. Start the web service again.
5. Copy `deploy/.env` into the set and write a SHA-256 manifest of the three files.
6. Encrypt the bundle with [age](https://age-encryption.org) (or GnuPG), then delete the plaintext copy.

Tips:

- Run the commands on an encrypted disk or a tmpfs, because the plaintext set exists briefly.
- Keep the private key off the host and apart from the backups.
- Send the encrypted file to a destination you do not run the app on.
- Keep at least one recent backup that you have **actually restored**.
- Take the database dump and the document volume together. A volume that is newer than the database only adds unreferenced files (harmless; `cleanup` removes them). A volume that is older than the database leaves records without files, which `documents verify` reports as missing.

## Restoring, and practising a restore

Restore into an **isolated** Compose project with a different name and port, ideally on a separate machine, so a drill can never touch the running installation. The same procedure works for a real recovery by choosing the real project name.

In outline:

1. Decrypt and check the manifest.
2. Make a drill copy of the environment file with a loopback origin and throwaway secrets.
3. Start only the database, restore the dump into it, and restore the documents volume with the right ownership (the image's `node` user is uid 1000).
4. Run `migrate`, then `documents verify`, then start the web service.
5. Check the restored instance (below).
6. Remove the drill project and its volumes, and delete the plaintext files.

Check that:

- `migrate` says the database is up to date (or applies only newer migrations);
- `documents verify` exits 0;
- you can sign in and the Overview totals and a sample of bills, payments and HSA claims match what you recorded from the live system;
- a document downloads with its recorded checksum;
- a person without access to a record still cannot open it;
- if the assistant is used, you create its restricted database role again with `setup-role` (roles are not part of a database dump).

Record each drill: date, release tag, backup identifier, who ran it, the results and anything that failed. Never run a drill with real data on a machine you do not control, and never attach a backup, a log from one or a screenshot of real records to an issue or pull request.

## Integrity checks

Run these regularly (shorthand `dc` is defined in the operations guide):

- `dc run --rm web node apps/web/cli/documents.ts verify` after every restore and upgrade and after any storage event. Exit code 1 means a missing or changed file; restore the volume from a backup taken with the database.
- `dc run --rm web node apps/web/cli/documents.ts cleanup` is a dry run. Read its output, then use `cleanup --apply` only when it looks right. It removes only unreferenced objects and purged removed documents, and refuses to apply when the database does not appear to match the volume unless you force it.
- `curl --fail http://127.0.0.1:3001/healthz` checks the web process, and `psql ... 'SELECT 1;'` through the database container checks PostgreSQL. The first does not check the second.
- The audit log is append-only in the database: updates, deletes and truncation of `audit_events` are refused.

## Rolling back

Migrations only go forward. Pointing the image back at an older version is safe only if the release notes say the schema is compatible; otherwise restore the pre-upgrade backup into a fresh database. Anything entered after that backup is lost by a restore. See [Upgrades](Upgrades).
