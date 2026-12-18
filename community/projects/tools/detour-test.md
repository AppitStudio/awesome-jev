# detour-test

[All projects](../README.md) · [Browser and computer use](README.md#browser-and-computer-use)

Web-app exploratory test tool that sends TypeSafe Jev toward user goals using only the screen, injects detours and chaos, measures UI lostness, and shrinks discovered failures.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/yonhon/detour-test) |
| Maintainer | [yonhon](https://github.com/yonhon). Independently curated. |
| Format | CLI test runner (Node.js ESM, MIT) |
| Requirements | Node.js and `TYPESAFE_API_KEY` for `scenario` and `chaos` commands (`fuzz` and `replay` run without Jev). |
| License | [MIT](https://github.com/yonhon/detour-test/blob/8ada66111d2456f52d16429e783299ca9d81c3e9/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev.mjs`](https://github.com/yonhon/detour-test/blob/8ada66111d2456f52d16429e783299ca9d81c3e9/src/jev.mjs) at the pinned commit. |

## When to use

- Finding deep-path bugs and confusing UI flows in web apps by having Jev navigate solely from visible screen state.
- Combining Jev goal-directed testing (`scenario`, `chaos`) with fast goal-less fuzzing and response-timing replay.

## How it works

`src/jev.mjs` calls `https://api.typesafe.ai/v1/systemone` (`jev-1.14.0`) directly with `fetch` and `TYPESAFE_API_KEY` (no external SDK dependency). In `scenario` and `chaos` modes, Jev chooses actions toward a goal while the runner tracks lostness, no-op steps, and anomalies after injected detours (reloads, undo/redo, canceled dialogs). Integration evidence: [`src/jev.mjs`](https://github.com/yonhon/detour-test/blob/8ada66111d2456f52d16429e783299ca9d81c3e9/src/jev.mjs).

## Get started

Clone the repository, review `docs/getting-started.md`, and set `TYPESAFE_API_KEY` to run `scenario` or `chaos` tests.

```sh
git clone https://github.com/yonhon/detour-test.git
cd detour-test
export TYPESAFE_API_KEY="your-key"
node detour.mjs --help
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Repository README: [github.com/yonhon/detour-test/blob/8ada66111d2456f52d16429e783299ca9d81c3e9/README.md](https://github.com/yonhon/detour-test/blob/8ada66111d2456f52d16429e783299ca9d81c3e9/README.md)
- Getting started guide: [github.com/yonhon/detour-test/blob/8ada66111d2456f52d16429e783299ca9d81c3e9/docs/getting-started.md](https://github.com/yonhon/detour-test/blob/8ada66111d2456f52d16429e783299ca9d81c3e9/docs/getting-started.md)

## Limits and data handling

Screen contents from the app under test are sent to TypeSafe in `scenario` and `chaos` modes; avoid running against production data you cannot share. Not run against a live browser on the review host.

## Review and maintenance

Reviewed **2026-12-18** (Europe/Sofia) at [commit 8ada66111d24](https://github.com/yonhon/detour-test/tree/8ada66111d2456f52d16429e783299ca9d81c3e9). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
