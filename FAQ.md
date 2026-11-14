# FAQ

## General

### Is TallyMed ready for real family data?
Not yet. It is pre-release; there is no stable release, and the install, upgrade and restore drills have not been recorded against published images. Use fabricated data until a release says otherwise. See [Release process](Release-Process).

### Do I need an AI service?
No. The assistant is optional, off by default and never required. Nothing in the ledger depends on it.

### Does it connect to my bank, insurer or HSA?
No. Entry is manual. TallyMed does not submit claims or give tax or eligibility advice.

### How many families can use one install?
One household per install. There is no public registration; other people are invited by an administrator.

### What currency?
US dollars in the first release.

### Is any of my data sent to the project or to third parties?
No. There is no analytics and the app makes no third-party requests. See [Security model](Security-Model#what-data-leaves-the-server).

## Security notes

### What is the shared-address lockout?
Sign-in is throttled to resist password guessing. **Five** failed attempts lock an account for 15 minutes, and **twenty** failed attempts from one client address block sign-in from that address, for everyone, for 15 minutes.

The "address" is the visitor address your reverse proxy reports. A household where everyone connects through one router shares one public address (this is called NAT). From the app's point of view they are one client, so one person repeatedly mistyping can lock out everyone else at home for 15 minutes. There is also a mirror problem: anyone who knows an account's email address can lock **that account** for 15 minutes with failed attempts.

Nothing is lost and the lock expires on its own. The project lists this as a known limitation and may revisit the throttle. Addresses only count when your trusted proxy supplied them, so misconfigured proxy trust can make this better or worse; see [Reverse proxy and TLS](Reverse-Proxy-and-TLS).

### What does "the PDF scan is best-effort" mean?
When you upload a PDF, TallyMed reads it as a PDF reader would and refuses files containing things that commonly cause harm, such as scripts, launch actions, embedded files, rich media or encryption, and files it cannot parse unambiguously. That is a useful filter, but it is **not an antivirus**: a determined attacker might craft a PDF that slips past it because different PDF readers can interpret the same odd file differently.

That is why the real protections are elsewhere: downloads are always **attachment-only** (the browser saves the file rather than opening it), served with `X-Content-Type-Options: nosniff` and a sandbox policy, and only signed-in household members can download. Open files from a family member's upload in a normal PDF reader as you would any attachment. If your threat model includes hostile uploads, scan files with your own tools too.

### What does "the upload rate limit is per process" mean?
Each person can attempt at most 30 uploads a minute, to stop floods. The count is kept in the memory of the running web process. If you ran several web containers, each would count separately, so the effective limit would be higher; and restarting the process resets the count. For a single-household install with one web container this is just "30 per minute per person". The same single-process note applies to the setup-token attempt counters, so run one web container.

### I forgot the administrator password. What now?
There is no supported recovery yet. A password change and reset system is being built (upcoming, not shipped). Until then: keep passwords in a password manager and keep restorable encrypted backups.

### Who can see my documents?
Only signed-in members of your household with access, through authenticated downloads. Another household's id is a 404. An assistant client can read document files only if you grant it the `documents:content` permission.

## Running it

### Can I run it behind Caddy, nginx or Traefik?
Yes, if the proxy can do the header handling described in [Reverse proxy and TLS](Reverse-Proxy-and-TLS). Only the nginx example comes from the repository.

### Which Docker image tag should I use?
A pinned `sha-` tag or, better, an `@sha256:` digest. Never `latest`.

### Can I run it without Docker?
The supported install is Docker Compose. Development without Docker is described in [Contributing](Contributing).

### Do I need to open the assistant port to the internet?
No, never. Keep it on loopback or a private network and out of the web proxy. See [Optional AI assistant](Optional-AI-Assistant).

### Where do I report a bug or a security issue?
Bugs: a GitHub issue with a synthetic reproduction. Security: private vulnerability reporting, never a public issue. Never include real records, backups or credentials. See [Contributing](Contributing).

See also [Troubleshooting](Troubleshooting).
