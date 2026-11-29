# Scudo by solution (Hacksgiving PR sandbox: runs untrusted code in a throwaway Fly.io Sprite, watches syscalls, a decision model gives the verdict)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Hacksgiving 2026 GitHub App and coordinator that runs untrusted code (pull requests, dependency bumps, AI-agent changes) inside a disposable Fly.io Sprite with no credentials, records every syscall with strace, and sends the fingerprint to a typed decision model for a safety verdict with rollback. The verdict engine is TypeSafe's Jev when the TypeSafe connector is configured; otherwise it falls back to a self-hosted Ollama decision model (`tev1`), which the README lists as the default path.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/solutiono1/scudo) |
| Maintainer | [solution](https://github.com/solutiono1). Independently curated. |
| Format | Node.js coordinator + GitHub App |
| Requirements | A Fly.io account with Sprites, a GitHub App install and either a TypeSafe connector (Jev) or a local Ollama decision model. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`coordinator/index.js`](https://github.com/solutiono1/scudo/blob/712287cae60957f4525c22b3ba12de04acb56839/coordinator/index.js) at the pinned commit. |

## When to use

- Maintainers who want runtime evidence before merging untrusted PRs.
- Mismatch: static scanning only; it actually runs the code in a sandbox.

## How it works

`coordinator/index.js` posts the syscall fingerprint to `/v1/systemone` through the Sprites TypeSafe gateway (`jev-latest`) when `TYPESAFE_CONNECTION_ID` is set, and otherwise to the local Ollama model with the same question schema. Integration evidence: [`coordinator/index.js`](https://github.com/solutiono1/scudo/blob/712287cae60957f4525c22b3ba12de04acb56839/coordinator/index.js).

## Get started

Install the GitHub App or deploy the coordinator to your own Sprite (see DEPLOY.md).

```sh
git clone https://github.com/solutiono1/scudo && cd scudo
# see DEPLOY.md for the coordinator Sprite and GitHub App
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Live coordinator: [chaperone-coordinator-b6utb.sprites.app](https://chaperone-coordinator-b6utb.sprites.app)
- Demo PRs: [github.com/solutiono1/chaperone-test-target/pulls](https://github.com/solutiono1/chaperone-test-target/pulls)

## Limits and data handling

Syscall fingerprints go to TypeSafe only when the Jev path is enabled; the default verdict engine is local. Hackathon project. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 712287cae609](https://github.com/solutiono1/scudo/tree/712287cae60957f4525c22b3ba12de04acb56839). Inspected the README and `coordinator/index.js` at the pinned commit; no licence file present. Not run on the review host. Carried over from earlier runs. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
