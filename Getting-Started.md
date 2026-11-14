# Getting started

This page gets TallyMed running on your own computer with fabricated data, so you can look around. For a real family install on a server, go to [Installation and self-hosting](Installation-and-Self-Hosting).

> Use made-up households, providers and amounts while TallyMed is pre-release. Do not enter real medical or financial records yet.

## What you need

- Docker Engine (or Docker Desktop) with Docker Compose v2.
- Git, to download the source.
- A browser.

For development with Node directly you also need Node.js 24 and npm; see [Contributing](Contributing).

## The quickest way: the dev-up launcher

The repository includes a launcher that starts the Compose stack (PostgreSQL and the web app) for you.

```sh
git clone https://github.com/Aulteran/tallymed.git
cd tallymed
./dev-up.sh          # macOS, Linux
dev-up.cmd           # Windows
```

The launcher shows a menu or accepts one of these actions: `start`, `stop`, `logs`, `update` and `wipe`. On first start it:

1. creates `.env` from `.env.example` if you do not have one (it never overwrites an existing `.env`);
2. builds and starts the stack and waits for it to be healthy;
3. if nobody has set up the household yet, generates a **one-time setup token**, hands it to the web container for that start only and shows it on screen once, with the setup address.

The token is not written to `.env`, a log or a temporary file. If you start again before finishing setup, you get a new token. If you set `TALLYMED_SETUP_TOKEN` yourself, the launcher uses it and does not display it.

The app listens on **http://127.0.0.1:3001** (loopback only).

## First-run setup

1. Open http://127.0.0.1:3001/setup (the sign-in page links there while no administrator exists).
2. Enter the setup token, a household name, your name, an email address and a password of 12 to 128 characters.
3. You are the first administrator. From then on `/setup` answers 404 for everyone and the token means nothing.

Then use **Operators** in the sidebar to invite other people with a one-time invitation link.

If setup stays locked after wrong guesses, restart the web container to reset the counters; see [Troubleshooting](Troubleshooting).

## Try the app

A good first tour with fabricated data:

1. **Family** and **Providers**: add a family member and two providers (for example a clinic and a lab).
2. **Visits**: record a visit.
3. **Bills**: add a bill from each provider for that visit.
4. **Payments**: record a payment and apply it to a bill.
5. **HSA**: record an eligibility decision on the payment, then a claim and a receipt.
6. **Documents**: upload a sample PDF or image and attach it to a bill.

The [Features guide](Features-Guide) explains each screen.

## Starting and stopping without the launcher

```sh
cp .env.example .env
docker compose config --quiet
docker compose up --build -d --wait
curl http://127.0.0.1:3001/healthz
docker compose down        # keeps your data volumes
```

The database migrations run through the web container's command (`docker compose run --rm web node apps/web/cli/migrate.ts`). The launcher handles that for you.

## What this setup is not

The development stack uses a sample database password and plain HTTP on loopback. It is for looking around only. A real install uses published images, a random password, HTTPS and a reverse proxy; see [Installation and self-hosting](Installation-and-Self-Hosting).

More detail lives in the repository's [development guide](https://github.com/Aulteran/tallymed/blob/dev/docs/development.md).
