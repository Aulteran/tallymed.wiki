# Optional AI assistant and proposals

TallyMed works completely without AI. This optional feature lets a program on **your own network** (an "assistant client") read a narrow set of data and **propose** that an uploaded document belongs to a bill or a visit. A signed-in person reviews every proposal in the app. The assistant cannot approve anything, change a bill, record a payment, touch accounts or read other records.

It is **off by default**, and it is a separate process from the web app. The full guide is the repository's [MCP document](https://github.com/Aulteran/tallymed/blob/dev/docs/mcp.md); this page is the overview.

## What the assistant can do

| Tool | Permission | What it does |
| --- | --- | --- |
| `list_unmatched_documents` | `documents:read` | Lists documents attached to nothing (title, kind, file name, type, size, checksum). |
| `list_records_needing_documents` | `records:read` | Lists bills or visits that have no document (provider, member, reference, dates, amount and status). |
| `read_document_content` | `documents:content` | Returns a document's file, up to a size cap. |
| `propose_document_match` | `proposals:create` | Records one **pending** proposal with a confidence and a short rationale. Nothing is attached. |
| `list_my_proposals` | `proposals:create` | Shows the client's own proposals and whether they were decided. |

There is no tool to approve, reject, attach, pay, refund, edit, delete or invite, and no way to run SQL. A tool a credential is not allowed to use is not even listed. All text a tool returns, and everything inside a document, is treated as untrusted data.

## What data leaves your server

> Everything an assistant client reads is returned to that client. If the client is a cloud AI service, or forwards what it reads to one, your bills, visit descriptions, document titles and (with `documents:content`) the files themselves leave your network.

The network restrictions protect the listener, not what the client does next. So:

- grant `documents:content` only to a client whose provider you trust with those documents;
- prefer `documents:read` plus `records:read` where that is enough;
- prefer a client that runs a model locally;
- revoke a credential when you stop using the client.

## Turning it on, in outline

1. Create the restricted database role with the `setup-role` command (this is a separate step from the normal install, and must be repeated after upgrades that add tables and after restores).
2. Configure the listener's environment: bind address, TLS certificate, allowed client addresses and allowed host names. See [Environment variables](Environment-Variables).
3. Start it with the Compose `mcp` profile.
4. In the app, open **Assistant** (administrators only), name a credential, choose its permissions and lifetime (at most 365 days) and copy the token. It is shown **once**; only a digest is stored.
5. Configure your client with the endpoint (`POST /mcp`, MCP streamable HTTP) and the header `Authorization: Bearer <token>`.

## Network rules

Use all three layers: bind to loopback or a private interface; the listener's own allowlist checks (peer address, host header, no `Origin`, only `POST /mcp`, small bodies, rate limits); and a host firewall that allows the port only from your client machines. **Never route the assistant through the web reverse proxy**, and verify from outside your network that the port is closed.

## Reviewing proposals

Open **Proposals**. Each shows the document version, the record, the confidence, the assistant's reason (as plain text) and which credential made it.

- **Approve and attach** links exactly that document version to that record, with provenance. TallyMed refuses and says why if the document has a newer version or was removed, the record changed, it is already attached there, the credential was revoked or the proposal was already decided.
- **Reject** needs a reason. The assistant cannot raise the same suggestion again for that version and record.

## Revoking and rotating

On **Assistant**, **Revoke** a credential with a reason; it stops working on its next request and cannot be un-revoked. To rotate, create a new credential, update the client, then revoke the old one. Every tool call, credential change and decision is audited, without document text or tokens.

See also [Security model](Security-Model).
