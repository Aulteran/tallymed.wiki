# Upgrades

A summary of the upgrade procedure. The exact commands are in the [operations guide](https://github.com/Aulteran/tallymed/blob/dev/docs/operations.md#upgrade).

## Before you upgrade

1. Take a [backup](Backups-and-Restore) and confirm it decrypts and its manifest verifies.
2. Read the release notes for the target version: migrations and any operator step are listed there.
3. Note your Overview totals so you can compare after.
4. Pause data entry if you can. Anything entered after the backup is lost if you must restore.

## Steps in outline

1. Set `TALLYMED_WEB_IMAGE` (and `TALLYMED_MCP_IMAGE` if you use the assistant) in `deploy/.env` to the new pinned reference.
2. Pull the images and stop the web service.
3. Run the migration command from the new image.
4. Start everything and check `/healthz`.
5. Run `documents verify`.
6. If you use the assistant, run `setup-role` again from the assistant image (it is safe to repeat and picks up new tables), then restart the listener.
7. Sign in and compare the Overview totals with your notes.

## Rollback limits

There are no down migrations. Switching back to an older image is safe only when the release notes say the schema is compatible. Otherwise restore the pre-upgrade backup into a fresh database.

## Pinning

Pin images by `sha-<12 characters>` tag or by `@sha256:` digest, never `latest`. A `sha-` tag can be pushed again by a manual workflow re-run, so the digest is the only immutable reference. See [Installation and self-hosting](Installation-and-Self-Hosting#published-images).
