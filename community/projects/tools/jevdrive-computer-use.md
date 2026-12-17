# jevdrive by awesamarth (MCP tool that hands a coding agent's GUI tasks to Jev and Cua Driver on macOS)

[All projects](../README.md) · [Browser and computer use](README.md#browser-and-computer-use)

Your agent gives jevdrive a goal, such as opening a settings page or following links on a site, and jevdrive does the clicking. Jev (`jev-1.16.0`) picks each step from the accessibility tree or page and Cua Driver performs it in the background, so the agent makes one tool call instead of a model turn per click. The agent steps back in only to supply text or when Jev is unsure. Distinct from the listed JEVDrive driving simulation.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/awesamarth/jevdrive) |
| Maintainer | [awesamarth](https://github.com/awesamarth) (Samarth Saxena). Independently curated. |
| Format | MCP server + CLI (TypeScript, npm `jevdrive` 0.1.0-alpha.0) |
| Requirements | macOS, Node.js 22+ (or Bun), Cua Driver (installed by `jevdrive setup`) and a TypeSafe API key. |
| License | [MIT](https://github.com/awesamarth/jevdrive/blob/9c8d4c41154d52e827d0cd82a2180343147d4d99/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/decide/jev.ts`](https://github.com/awesamarth/jevdrive/blob/9c8d4c41154d52e827d0cd82a2180343147d4d99/src/decide/jev.ts) at the pinned commit. |

## When to use

- Your coding agent needs to click through a native macOS app or a website and you want fewer expensive model turns.
- Mismatch: if you're not on macOS, or you need a mature tool; the README marks it alpha.

## How it works

`src/decide/jev.ts` and `src/decide/client.ts` use the official `@typesafe-ai/sdk` to ask Jev which action to take next; Cua Driver carries it out. An optional voice mode uses a chat model of your choice (OpenAI, Anthropic or any compatible endpoint) as its conversational front end; Jev still picks the clicks. Integration evidence: [`src/decide/jev.ts`](https://github.com/awesamarth/jevdrive/blob/9c8d4c41154d52e827d0cd82a2180343147d4d99/src/decide/jev.ts).

## Get started

Install from npm, run setup, then call it from your agent over MCP or from the command line.

```sh
npm install -g jevdrive
jevdrive setup                      # installs or checks Cua Driver
jevdrive run "The Bluetooth page is open in System Settings" --app "System Settings"
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Spot-check results in the README: [github.com/awesamarth/jevdrive/blob/9c8d4c41154d52e827d0cd82a2180343147d4d99/README.md](https://github.com/awesamarth/jevdrive/blob/9c8d4c41154d52e827d0cd82a2180343147d4d99/README.md)

## Limits and data handling

Alpha and macOS only. jevdrive can act in your own browser with your logins (it opens its own tab). Screen and page content go to TypeSafe. The README's speed and cost table is a spot check by the author on one Mac, not a benchmark, and was not re-run here.

## Review and maintenance

Reviewed **2026-12-17** (Europe/Sofia) at [commit 9c8d4c41154d](https://github.com/awesamarth/jevdrive/tree/9c8d4c41154d52e827d0cd82a2180343147d4d99). Inspected the README, LICENSE, `src/decide/jev.ts`, `src/decide/client.ts` and `src/voice/brain.ts` at the pinned commit; npm shows `jevdrive` 0.1.0-alpha.0 (MIT). Not installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
