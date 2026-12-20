# Jevski

[All projects](../README.md) · [Browser and computer use](README.md#browser-and-computer-use)

Open-source Chrome side-panel agent that clicks, types and scrolls with a visible green cursor; Jev is one supported model backend (with Jevski Cloud) and it exposes 26 MCP tools.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/zaharenok/jevski) |
| Maintainer | [zaharenok](https://github.com/zaharenok). Independently curated. |
| Format | Chrome extension (Manifest V3, MIT) |
| Requirements | Chrome, plus your own provider key (TypeSafe, z.ai, Command Code) or a Jevski Cloud key. |
| License | [MIT](https://github.com/zaharenok/jevski/blob/3273493cefe298bb90d33e24b06a217554f07256/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`docs/agents/jev-decide.md`](https://github.com/zaharenok/jevski/blob/3273493cefe298bb90d33e24b06a217554f07256/docs/agents/jev-decide.md) at the pinned commit. |

## When to use

- You want an inspectable DOM-based browser agent in Chrome with a step-by-step mode.
- You want to power a browser agent with your own TypeSafe key or a hosted Jevski key.

## How it works

The extension reads page elements, decides with the configured provider (TypeSafe Jev, z.ai, Command Code, or Jevski Cloud), acts, then checks; Jev logic lives in the `jev-*.js` modules and `docs/agents/jev-decide.md`. Integration evidence: [`docs/agents/jev-decide.md`](https://github.com/zaharenok/jevski/blob/3273493cefe298bb90d33e24b06a217554f07256/docs/agents/jev-decide.md).

## Get started

Download the release zip, load it unpacked at `chrome://extensions`, and add a key in the side panel.

```sh
git clone https://github.com/zaharenok/jevski.git
cd jevski
# load the folder in chrome://extensions (Developer mode)
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/zaharenok/jevski/blob/3273493cefe298bb90d33e24b06a217554f07256/docs/agents/jev-decide.md](https://github.com/zaharenok/jevski/blob/3273493cefe298bb90d33e24b06a217554f07256/docs/agents/jev-decide.md)
- Project README: [github.com/zaharenok/jevski/blob/3273493cefe298bb90d33e24b06a217554f07256/README.md](https://github.com/zaharenok/jevski/blob/3273493cefe298bb90d33e24b06a217554f07256/README.md)

## Limits and data handling

Jev is one of several backends. Page content goes to the chosen provider. A hosted Jevski Cloud option exists with its own terms and pricing that were not reviewed.

## Review and maintenance

Reviewed **2026-12-20** (Europe/Sofia) at [commit 3273493cefe2](https://github.com/zaharenok/jevski/tree/3273493cefe298bb90d33e24b06a217554f07256). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
