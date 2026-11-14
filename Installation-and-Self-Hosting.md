# Installation and self-hosting

This page is the overview for running TallyMed for one household on a server you control. The authoritative, step-by-step commands live in the repository's [self-hosted operations guide](https://github.com/Aulteran/tallymed/blob/dev/docs/operations.md); this page explains the shape of an install and links to the detailed wiki pages. Where the two differ, the repository guide wins.

> **Pre-release.** No stable release exists yet. The procedures follow the code and CI, but the fresh-install, upgrade and restore drills have not been recorded against published images, and nobody has recorded a run behind a real reverse proxy and firewall. Rehearse everything with fabricated data first.

## Read this before a real deployment

These known gaps are documented by the project. Decide whether you accept them.

- **No password change or reset yet.** A forgotten administrator password has no supported recovery short of editing the database. A password change and reset system is being added (upcoming, not shipped). Until it ships, keep the password in a password manager and keep encrypted backups.
- **Shared-address lockout.** See the [FAQ](FAQ#what-is-the-shared-address-lockout).
- **The optional assistant needs a separate database role** created by a command, and again after upgrades that add tables and after a restore. See [Optional AI assistant](Optional-AI-Assistant).
- **PDF scanning is best-effort** and the **upload rate limit is per process**. See the [FAQ](FAQ).
- **Not built yet:** automated backups, pruning of expired sessions, and a global cap on unauthenticated password-hashing work.

## What you need

- A Linux host with Docker Engine and Docker Compose v2.
- A dedicated DNS name, for example `tallymed.example`.
- A TLS-terminating reverse proxy on the same host or private network. See [Reverse proxy and TLS](Reverse-Proxy-and-TLS).
- Somewhere safe, away from the host, for encrypted backups and the key that decrypts them.

## The supported topology

```
Browser --HTTPS--> reverse proxy --http, private--> TallyMed web (127.0.0.1:3001) --> PostgreSQL (no published port)
                                                          |
                                                          +--> private documents volume
LAN assistant client --TLS--> optional MCP listener (never behind the web proxy) --> PostgreSQL
```

- One dedicated HTTPS origin.
- The web container is published only on `127.0.0.1` or a private interface.
- PostgreSQL has no published port.
- The optional assistant listener is a separate process and is **never** routed through the web proxy.

## Published images

A push to the release branch (`main`) builds and publishes two images to GitHub Container Registry:

| Image | Purpose |
| --- | --- |
| `ghcr.io/aulteran/tallymed-web` | The web application and the operator commands (`migrate`, `documents`) |
| `ghcr.io/aulteran/tallymed-mcp` | The optional assistant listener and its `setup-role` command |

Each image is tagged `sha-<first 12 characters of the commit>`, and `latest` moves with every push. **Never run `latest`.** Pin a `sha-` tag or, better, an immutable `@sha256:` digest (the publish job prints it), so you know which build you run and can roll back. Release notes name the supported commit. The packages are created private by the registry; the repository owner must make them public before others can pull them.

## First installation, in outline

1. Copy `deploy/compose.release.yaml` and `deploy/release.env.example` to the host; rename the second to `deploy/.env` and `chmod 600` it.
2. Fill in `deploy/.env`: a random database password (hex), the pinned image reference, your public `https://` origin, a random proxy secret and your source URL. See [Environment variables](Environment-Variables).
3. Start the database, run the migrations, then start everything and check `/healthz`.
4. Configure the reverse proxy and TLS.
5. Open `https://<your origin>/setup` and create the first administrator with the setup token. Do this **before** exposing the proxy to the internet, or over an SSH tunnel to the private port: whoever holds the token first owns the installation.
6. Remove `TALLYMED_SETUP_TOKEN` from `deploy/.env`, and invite other people from **Operators**.
7. Set up [backups](Backups-and-Restore) and rehearse a restore.

The exact commands are in the [operations guide](https://github.com/Aulteran/tallymed/blob/dev/docs/operations.md#first-installation).

## After installation

- [Upgrades](Upgrades) and rollback limits
- [Backups and restore](Backups-and-Restore)
- [Administration](Administration)
- Regular integrity checks: `documents verify`, the health endpoint and a database check (see [Backups and restore](Backups-and-Restore#integrity-checks))

## AGPL and your source link

TallyMed is AGPL-3.0-only. If you modify it and let other people use it over a network, you must offer them the corresponding source. Set `TALLYMED_SOURCE_URL` to the source of the exact commit you run; the app shows it in the shell. See [Licence](Licence).
