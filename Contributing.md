# Contributing

Thanks for wanting to help. TallyMed handles sensitive subject matter, so a few rules are firm: **use fabricated data only**, and keep real records, backups and credentials out of issues, pull requests and CI.

## Ground rules

- Never connect development to real household records, real backups or a live assistant (MCP) deployment.
- Preserve **auditability, exact money arithmetic and access boundaries**.
- Keep public marketing content independent of internal plans. Roadmap entries use descriptive names; mark previews fictional and describe unreleased capabilities as planned.
- Keep pull requests focused.

## Branching

- **`dev`** is the default branch and the target for all work and pull requests. Branch from it with a descriptive name (for example `feature/payment-plan-revision-history`).
- **`main`** is the release branch. It changes only by a reviewed merge of `dev`. A push to `main` publishes the container images and deploys the public site. Do not open implementation PRs against `main`.

## Setting up

You need Node.js 24 (`.node-version` pins it), npm and Docker Compose v2.

```sh
git clone https://github.com/Aulteran/tallymed.git
cd tallymed
git checkout dev
npm ci
npm run dev:marketing    # public site on http://localhost:3000
npm run dev:web          # private shell on http://localhost:3001
```

For the full stack, use `./dev-up.sh` or Compose; see [Getting started](Getting-Started).

## Checks to run

In this order:

```sh
npm ci
npm run typecheck
npm test
npm run build
npm run test:export
```

Then, depending on what you touched:

| Command | What it covers |
| --- | --- |
| `npm run test:proxy` | The built app behind a test TLS proxy: HTTPS sign-in, canonical redirects, cookies, forged headers, body limits, the absence of an MCP route |
| `npm run test:app-browser` | The built app in Chromium with axe accessibility checks and a phone-width overflow check |
| `npm run test:browser` | The marketing site at phone, tablet and desktop widths, light and dark |
| `npm run test:performance` | Marketing byte budgets, layout shift and no third-party requests |

Private-app tests need a **disposable** PostgreSQL server: set `TALLYMED_TEST_DATABASE_URL` to a URL whose role can create databases. Each test file creates and drops its own database. Without it those tests are skipped locally and **fail in CI**. Install the browser once with `npx playwright install chromium`. Report any check you could not run.

Details: the [development guide](https://github.com/Aulteran/tallymed/blob/dev/docs/development.md).

## Pull requests

- Target `dev`. Describe what changed, which checks you ran and any you could not.
- CI runs on every PR and on pushes to `dev` and `main` (`verify`, which includes the browser, proxy and performance checks, and `compose-smoke`).
- Money, security-sensitive and document changes get independent review. Reviewers get the PR, its exact head commit and the specification, and report findings with evidence. A change to the head commit means affected checks are re-run and review is re-checked.
- The repository owner merges.

## Reporting problems

- **Bugs:** open a GitHub issue with a **synthetic** reproduction. Link the relevant document if there is one.
- **Security:** use GitHub private vulnerability reporting, never a public issue. See [Security model](Security-Model).

## Where things are

| Path | Purpose |
| --- | --- |
| `apps/marketing` | Public static site |
| `apps/web` | Private app, CLI commands, migrations, assistant listener |
| `packages/brand` | Logo, icons, bundled font |
| `infra`, `deploy` | Dockerfiles; Compose file and example env for published images |
| `docs` | Human guides and specifications |
| `.project` | Plans, decisions and handoff notes |

Design language: the [design system](https://github.com/Aulteran/tallymed/blob/dev/docs/design-system.md). How the system fits together: [Architecture overview](Architecture-Overview).
