# Environment variables

TallyMed is configured through environment variables. For a source checkout they live in `.env` (copy `.env.example`); for published images they live in `deploy/.env` (copy `deploy/release.env.example`). Never commit either file.

This page is a summary. The example files in the repository are the source of truth, and the [development guide](https://github.com/Aulteran/tallymed/blob/dev/docs/development.md) and [operations guide](https://github.com/Aulteran/tallymed/blob/dev/docs/operations.md) explain how each is used.

> **Upcoming.** An administrator settings page (including email and a trusted-proxy setting) is being added by another piece of work. When it ships, some options here may move into the app. This page documents the environment variables that exist today.

## Core

| Variable | Required | Meaning |
| --- | --- | --- |
| `POSTGRES_PASSWORD` | Yes | Password for the database container. It goes into a database URL, so for a real install use hex (`openssl rand -hex 32`); base64 can contain `/` and breaks the URL. |
| `TALLYMED_WEB_IMAGE` | Release stack | The pinned web image: a `sha-` tag or an `@sha256:` digest reference. Never `latest`. |
| `TALLYMED_MCP_IMAGE` | Only with the assistant | The pinned assistant image, pinned the same way. |
| `TALLYMED_CANONICAL_ORIGIN` | Yes | The origin browsers use. Production must be `https://` at a dedicated host; plain `http` is allowed only for loopback. Redirects, cookies and origin checks come from this, never from the `Host` header. |
| `TALLYMED_PROXY_SECRET` | Yes in the release stack | 32 or more random characters, shared with the reverse proxy. Forwarded headers are trusted only when the proxy sends this secret. Leave empty only when there is no proxy (development). |
| `TALLYMED_SOURCE_URL` | Recommended | Link to the corresponding source for the commit you run (AGPL). Shown in the app. |
| `TALLYMED_SETUP_TOKEN` | Optional | One-time token for creating the first administrator at `/setup`: 32 to 128 printable characters (`openssl rand -base64 32`). Weak values are rejected and keep setup closed. Leave empty and the server generates one and prints it once to its console. Ignored once an administrator exists; remove it afterwards. |
| `TALLYMED_WEB_PORT` | Optional | Host port for the web container, published on loopback only. Default `3001`. |
| `DATABASE_URL` | Set by Compose | The web app's database connection. Compose builds it for you. |

## Documents

| Variable | Default | Meaning |
| --- | --- | --- |
| `TALLYMED_DOCUMENTS_DIR` | Set by Compose | Absolute path of the private document volume, outside the web root. Without it the app runs but the Documents screens say storage is not configured. |
| `TALLYMED_DOCUMENT_MAX_MB` | 10 | Maximum size of one file, 1 to 25. Set the proxy body limit a little above it. |
| `TALLYMED_DOCUMENT_QUOTA_MB` | 2048 | Total document storage for the household. |
| `TALLYMED_DOCUMENT_RETENTION_DAYS` | 30 | How long the bytes of a removed document are kept before `cleanup` purges them. |

## Sessions and invitations (optional tuning)

| Variable | Default | Meaning |
| --- | --- | --- |
| `TALLYMED_SESSION_ABSOLUTE_SECONDS` | 43200 (12 h) | Maximum session lifetime. |
| `TALLYMED_SESSION_IDLE_SECONDS` | 7200 (2 h) | Idle timeout. |
| `TALLYMED_INVITATION_SECONDS` | 259200 (72 h) | How long an invitation link works. |

## Optional assistant (MCP listener)

These are set on the **assistant process only**, never on the web service. See [Optional AI assistant](Optional-AI-Assistant) and the [MCP guide](https://github.com/Aulteran/tallymed/blob/dev/docs/mcp.md).

| Variable | Meaning |
| --- | --- |
| `TALLYMED_MCP_ENABLED` | Must be exactly `true`; anything else and the listener exits without listening. |
| `TALLYMED_MCP_DB_PASSWORD` | Password for the restricted `tallymed_mcp` database role (Compose uses it to build the listener's database URL). |
| `TALLYMED_MCP_DATABASE_URL` | Connection URL for the restricted role (when not using Compose). |
| `TALLYMED_MCP_BIND` | A loopback or private interface address. Wildcards, hostnames and public addresses are refused. |
| `TALLYMED_MCP_PORT` | Default `8765`. |
| `TALLYMED_MCP_TLS_CERT_FILE`, `TALLYMED_MCP_TLS_KEY_FILE` | Required unless the bind is loopback. |
| `TALLYMED_MCP_ALLOWED_CIDRS` | Required unless loopback: addresses or CIDR blocks allowed to connect. `0.0.0.0/0` is refused. |
| `TALLYMED_MCP_ALLOWED_HOSTS` | Required unless loopback: the `host:port` values clients use. |
| `TALLYMED_MCP_ALLOWED_ORIGINS` | Default none. Requests carrying an `Origin` are refused unless listed. |
| `TALLYMED_MCP_CONTENT_MAX_KB` | Cap on a document file the assistant may read, 1 to 8192 (default 2048). |
| `TALLYMED_MCP_CALLS_PER_MINUTE`, `TALLYMED_MCP_FAILED_AUTH_PER_MINUTE`, `TALLYMED_MCP_PENDING_PER_CLIENT`, `TALLYMED_MCP_PENDING_PER_HOUSEHOLD` | Limits; defaults 120, 20, 50 and 200. |
| `TALLYMED_MCP_ROLE` | Name of the restricted database role (default `tallymed_mcp`). |
| `TALLYMED_MCP_CONTAINER` | `true` only inside a container. |
| `TALLYMED_MCP_TLS_DIR`, `TALLYMED_MCP_PUBLISH` | Compose helpers: the folder holding `tls.crt` and `tls.key`, and the interface the port is published on. |

## Generating secrets

```sh
openssl rand -hex 32        # POSTGRES_PASSWORD, MCP database password
openssl rand -base64 36     # TALLYMED_PROXY_SECRET
openssl rand -base64 32     # TALLYMED_SETUP_TOKEN (if you choose your own)
```

Keep `deploy/.env` readable only by you (`chmod 600`), and never paste its contents into an issue or chat.
