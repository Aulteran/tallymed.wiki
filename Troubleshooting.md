# Troubleshooting

Use fabricated data when asking for help, and never paste real records, logs containing them, backups or secrets into an issue.

## The app does not start

- Run `docker compose ps` and `docker compose logs web`. The web container waits for a healthy database.
- Compose refuses to start with a message like "Copy .env.example to .env" or "Set TALLYMED_WEB_IMAGE": a required variable is missing. See [Environment variables](Environment-Variables).
- `curl http://127.0.0.1:3001/healthz` checks the web process only. Check PostgreSQL separately with `psql ... 'SELECT 1;'` in the database container.
- If you started the web app with npm while Compose also runs, stop one: both want port 3001.
- Did you run the migration command after a fresh install or an upgrade?

## I cannot find the setup token

- With the dev-up launcher, it is printed once at start. Start again to get a new one.
- With Compose, it is printed in the web container's log (`docker compose logs web`). A generated token changes if the container restarts before setup is done.
- If you defined `TALLYMED_SETUP_TOKEN` yourself and setup stays closed, the value may have been rejected as weak (words, sequences, repeated blocks); the log says so. Use `openssl rand -base64 32` or empty it.
- Ten wrong tokens (five per address) lock setup for 15 minutes. Restart the web container to reset, and finish setup over the private port or an SSH tunnel.
- If `/setup` returns 404, an administrator already exists.

## Sign-in problems

- **Locked out.** Five failures lock the account for 15 minutes; twenty from one address lock that address. Wait 15 minutes. See the [FAQ](FAQ#what-is-the-shared-address-lockout).
- **Sign-in loops or silently fails behind a proxy.** The browser must use the exact `TALLYMED_CANONICAL_ORIGIN` over HTTPS, the proxy must send `X-Forwarded-Proto: https` and the shared secret, and the certificate must be trusted. Cookies use the `Secure` and `__Host-` prefix over HTTPS.
- **"csrf_failed" on a script.** A POST needs an `Origin` header equal to the canonical origin.
- **Forgot the password.** No supported recovery yet; see the [FAQ](FAQ#i-forgot-the-administrator-password-what-now).
- **Session ended.** Sessions end after 2 hours idle or 12 hours total by default.

## Uploads fail

- **Refused as the wrong type.** Only PDF, PNG and JPEG are accepted, decided from the file's bytes. A PDF with scripts, embedded files or encryption is refused. Re-export or "print to PDF".
- **Too large.** Default 10 MB per file; the household quota is 2 GB.
- **Fails at the proxy.** Raise the proxy's body limit above the document limit and lengthen timeouts.
- **"busy" or rate limited.** At most four uploads run at once, and 30 attempts a minute per person.
- **Documents screens say storage is not configured.** `TALLYMED_DOCUMENTS_DIR` is not set or the volume is missing.

## Documents report missing or changed

Run `documents verify`. Exit code 1 means a stored file is missing or changed. Restore the volume from a backup taken together with the database. See [Backups and restore](Backups-and-Restore).

## The assistant will not start or connect

- The listener exits immediately unless `TALLYMED_MCP_ENABLED` is exactly `true`.
- A non-loopback bind needs TLS files, allowed client addresses and allowed host names.
- It refuses to start as a database role that can do more than intended; run `setup-role` again (after upgrades and restores too).
- A client gets 401 for any bad, expired or revoked credential; create a new one.
- Requests carrying proxy headers are refused on purpose: do not route it through the web proxy.

## Still stuck?

Open an issue with a synthetic reproduction. For security problems, use private vulnerability reporting. See [Contributing](Contributing).
