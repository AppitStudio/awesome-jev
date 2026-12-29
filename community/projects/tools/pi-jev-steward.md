# pi-jev-steward

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Pi coding-agent extension that uses TypeSafe Jev to choose reasoning effort and to review tool calls, with read-only planning and workspace-write execution postures.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/slighter12/pi-jev-steward) |
| Maintainer | [slighter12](https://github.com/slighter12). Independently curated. |
| Format | Pi extension (TypeScript) |
| Requirements | Pi and Bun; Pi credentials for OpenRouter, TypeSafe or OpenCode to serve a Jev model; optional Go 1.22+ for the history scanner. |
| License | [MIT](https://github.com/slighter12/pi-jev-steward/blob/1fd29768ae9070fa5a31393e19d184bbe8d8a2b2/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [.pi/extensions/jev/guard.ts](https://github.com/slighter12/pi-jev-steward/blob/1fd29768ae9070fa5a31393e19d184bbe8d8a2b2/.pi/extensions/jev/guard.ts), [.pi/extensions/jev/router.ts](https://github.com/slighter12/pi-jev-steward/blob/1fd29768ae9070fa5a31393e19d184bbe8d8a2b2/.pi/extensions/jev/router.ts), [.pi/extensions/jev/ladder.ts](https://github.com/slighter12/pi-jev-steward/blob/1fd29768ae9070fa5a31393e19d184bbe8d8a2b2/.pi/extensions/jev/ladder.ts) at the pinned commit. |

## When to use

- You use Pi and want model-assisted review of shell commands.
- You want an agent to stay in a read-only planning posture until a plan is agreed.

## How it works

Local rules block credential paths. Other shell commands and risky calls are reviewed by Jev, which also helps decide when a confirmed plan can switch to execution. If no Jev model is available, reviewed calls ask for confirmation or are blocked when there is no interface. Integration evidence: [.pi/extensions/jev/guard.ts](https://github.com/slighter12/pi-jev-steward/blob/1fd29768ae9070fa5a31393e19d184bbe8d8a2b2/.pi/extensions/jev/guard.ts), [.pi/extensions/jev/router.ts](https://github.com/slighter12/pi-jev-steward/blob/1fd29768ae9070fa5a31393e19d184bbe8d8a2b2/.pi/extensions/jev/router.ts), [.pi/extensions/jev/ladder.ts](https://github.com/slighter12/pi-jev-steward/blob/1fd29768ae9070fa5a31393e19d184bbe8d8a2b2/.pi/extensions/jev/ladder.ts) at the pinned commit.

## Get started

From a clone, install dependencies and start Pi in that directory, trusting the project when prompted:

```sh
bun install --omit=peer
pi
```

Use /jev status to see the active profile and provider. Agent sessions send redacted requests and command information to the Jev provider and may incur charges.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/slighter12/pi-jev-steward/blob/1fd29768ae9070fa5a31393e19d184bbe8d8a2b2/README.md)
- Jev integration: [.pi/extensions/jev/guard.ts](https://github.com/slighter12/pi-jev-steward/blob/1fd29768ae9070fa5a31393e19d184bbe8d8a2b2/.pi/extensions/jev/guard.ts)
- Jev integration: [.pi/extensions/jev/router.ts](https://github.com/slighter12/pi-jev-steward/blob/1fd29768ae9070fa5a31393e19d184bbe8d8a2b2/.pi/extensions/jev/router.ts)
- Jev integration: [.pi/extensions/jev/ladder.ts](https://github.com/slighter12/pi-jev-steward/blob/1fd29768ae9070fa5a31393e19d184bbe8d8a2b2/.pi/extensions/jev/ladder.ts)

## Limits and data handling

This is not a security sandbox: allowed commands run with the user's full permissions, and some secrets can still reach the Jev provider despite redaction. Developed on macOS; Windows support is partial.

## Review and maintenance

Reviewed **2026-12-29** (Europe/Sofia) at [commit 1fd29768ae90](https://github.com/slighter12/pi-jev-steward/tree/1fd29768ae9070fa5a31393e19d184bbe8d8a2b2). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
