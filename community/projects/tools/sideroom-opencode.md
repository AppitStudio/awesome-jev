# Sideroom OpenCode

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

OpenCode v2 plugin that gates edits on project guidelines, asks before guessing, and reviews changes before finishing, with optional TypeSafe Jev semantic review of changed code and task completions.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/RMRdeveloper/sideroom-opencode) |
| Maintainer | [RMRdeveloper](https://github.com/RMRdeveloper). Independently curated. |
| Format | OpenCode v2 plugin (TypeScript; MIT) |
| Requirements | OpenCode v2.6+ and Node.js 22.19+; optional TypeSafe API key for the Jev review. |
| License | [MIT](https://github.com/RMRdeveloper/sideroom-opencode/blob/86333f21fc0041ec3282c45f47b4bf2a671be63e/LICENSE). External project keeps its own license. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/extensions/jev/index.ts`](https://github.com/RMRdeveloper/sideroom-opencode/blob/86333f21fc0041ec3282c45f47b4bf2a671be63e/src/extensions/jev/index.ts) at the pinned commit. |

## When to use

- You use OpenCode v2 and want the agent to follow code rules and review its own changes before declaring work done.
- You want an optional Jev check on changed code, questionnaires or completion claims.

## How it works

Sideroom registers packaged skills, blocks writes until the general contract and language guide are loaded, and steers a bounded end-of-run review. The optional Jev extension sends review questions about changed code and completions to `https://api.typesafe.ai/v1/systemone` and feeds findings into the review steer, with configurable cutoff and gate thresholds. Integration evidence: [`src/extensions/jev/index.ts`](https://github.com/RMRdeveloper/sideroom-opencode/blob/86333f21fc0041ec3282c45f47b4bf2a671be63e/src/extensions/jev/index.ts).

## Get started

Add the plugin path (or package, once published) to OpenCode v2 configuration:

```jsonc
{
  "plugins": ["/path/to/sideroom-opencode"]
}
```

Configure the Jev key from the F10 Jev status menu. Jev review is optional; live reviews send code context to TypeSafe and may incur charges. Not installed on the review host.

## Examples and demos

- Jev client: [github.com/RMRdeveloper/sideroom-opencode/blob/86333f21fc0041ec3282c45f47b4bf2a671be63e/src/extensions/jev/client.ts](https://github.com/RMRdeveloper/sideroom-opencode/blob/86333f21fc0041ec3282c45f47b4bf2a671be63e/src/extensions/jev/client.ts)
- Jev settings: [github.com/RMRdeveloper/sideroom-opencode/blob/86333f21fc0041ec3282c45f47b4bf2a671be63e/src/shared/config.ts](https://github.com/RMRdeveloper/sideroom-opencode/blob/86333f21fc0041ec3282c45f47b4bf2a671be63e/src/shared/config.ts)
- Project README: [github.com/RMRdeveloper/sideroom-opencode/blob/86333f21fc0041ec3282c45f47b4bf2a671be63e/README.md](https://github.com/RMRdeveloper/sideroom-opencode/blob/86333f21fc0041ec3282c45f47b4bf2a671be63e/README.md)

## Limits and data handling

Jev review is optional. Code diffs and task context sent for review go to TypeSafe. Behaviour parity with the author's Pi version is claimed by the README and was not verified on the review host.

## Review and maintenance

Reviewed **2026-12-24** (Europe/Sofia) at [commit 86333f21fc00](https://github.com/RMRdeveloper/sideroom-opencode/tree/86333f21fc0041ec3282c45f47b4bf2a671be63e). Inspected the upstream README, license file (`MIT`), and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
