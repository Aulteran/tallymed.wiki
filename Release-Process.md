# Release process

TallyMed has **not** published a stable release yet. This page describes how releases are intended to work, based on the repository's workflows and [operations guide](https://github.com/Aulteran/tallymed/blob/dev/docs/operations.md#what-a-release-must-record).

## Branches

- All work lands on **`dev`** and is verified there by CI.
- **`main`** is the release branch. It changes only when the owner merges `dev` into it (a pull request from `dev`, merged with a merge commit or fast-forward so history is not rewritten; not a squash).
- A push to `main` triggers two workflows:
  - **Publish images** builds the web and assistant images and pushes them to GitHub Container Registry, tagged `sha-<first 12 characters of the commit>` and `latest`. It uses only the built-in `GITHUB_TOKEN` and the Docker CLI. The run summary prints the immutable digests.
  - **Marketing Pages** deploys the public site.
- Public roadmap status and release copy change on `dev` and reach the site only with the next release merge.

## What a stable release must record

Before a stable tag, the maintainer records in the repository's status file and in the release notes:

- the exact commit and image tag, and supported upgrade paths;
- the CI run;
- the results of a **fresh install**, an **upgrade** and an **isolated restore** drill against the published images;
- the proxy and assistant negative tests (CI runs the proxy check and the assistant suite);
- the dependency licence review and the secret-scan review;
- the owner's release decision.

Public site copy changes (a version, an install call-to-action, real screenshots) only after that evidence exists.

## For operators

- Release notes name the supported commit and any migration or operator step.
- Pin the exact image digest or `sha-` tag; see [Upgrades](Upgrades).
- The container packages are created private; the owner makes them public before others can pull them.

## Still to do

The first release still needs the drills above, the licence and secret-scan review, release notes and the owner's decision. See [Roadmap](Roadmap).
