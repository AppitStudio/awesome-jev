# Brailly

[All projects](../README.md) · [Browser extensions](README.md#browser-extensions)

Accessibility reader and Chrome extension that uses Jev to prioritize webpage content for a task and present it on a simulated Braille display.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/CiegosNoven/Brailly) |
| Tags | `Source unverified` · `Free source build` · `BYOK` |
| Product homepage | [Brailly hosted demo](https://brailly-jev.vercel.app/) |
| Pricing and access | [Source setup instructions](https://github.com/CiegosNoven/Brailly#run-locally); local use requires your own TypeSafe key, and visual or voice features add provider costs. Hosted demo pricing was not documented. Checked 2027-01-02. |
| Jev evidence | [server/dom-jev.ts](https://github.com/CiegosNoven/Brailly/blob/cdb07b3993cbf1c6b3f5a794fff5ca3e2f189a34/server/dom-jev.ts), [server/jev.ts](https://github.com/CiegosNoven/Brailly/blob/cdb07b3993cbf1c6b3f5a794fff5ca3e2f189a34/server/jev.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. |
| Maintainer | [CiegosNoven](https://github.com/CiegosNoven). Independently curated. |
| Format | Web application and Chrome extension |
| Platform and availability | Web and Chrome; hackathon prototype with a hosted demo and an unpacked extension, not listed in the Chrome Web Store. |
| Jev's role | Jev rates webpage blocks by relevance, labels their content type and decides whether page changes should interrupt the reader. |
| Requirements | Chrome for the extension; Node.js 22.18 or newer in the 22.x line and TYPESAFE_API_KEY to self-host. |
| License | No license file at the reviewed commit, so no open-source license is granted; reuse terms are unverified. |

## When to use

- You want to explore task-based reading for Braille displays or accessibility interfaces.
- You want a web reader that handles dynamic page updates without losing your place.

## How it works

Brailly sends the reader's task and page text to Jev, which scores relevance and classifies each block. The reader orders content for the task and preserves the reading position across updates. Optional Browserbase vision and ElevenLabs services provide visual descriptions and speech.

## Get started

From a checkout of the repository:

```sh
npm ci
cp .env.example .env
```

Set TYPESAFE_API_KEY in .env, run `npm run dev` and open <http://127.0.0.1:5173>. Choose Museum demo, enter a reading task and click Analyze page. Analysis sends the task and page text to TypeSafe and may incur charges. Alternatively, the [hosted demo](https://brailly-jev.vercel.app/) and its extension download are available.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/CiegosNoven/Brailly/blob/cdb07b3993cbf1c6b3f5a794fff5ca3e2f189a34/README.md)
- Jev integration: [server/dom-jev.ts](https://github.com/CiegosNoven/Brailly/blob/cdb07b3993cbf1c6b3f5a794fff5ca3e2f189a34/server/dom-jev.ts)
- Jev integration: [server/jev.ts](https://github.com/CiegosNoven/Brailly/blob/cdb07b3993cbf1c6b3f5a794fff5ca3e2f189a34/server/jev.ts)

## Limits and data handling

Physical Braille hardware has not been tested by the authors. While the extension's side panel is open, it automatically analyzes the active page; it skips password fields and input values. It captures up to 60 text blocks of 800 characters each. Uncertain updates do not interrupt reading.

## Review and maintenance

Reviewed **2027-01-02** (Europe/Sofia) at [commit cdb07b3993cb](https://github.com/CiegosNoven/Brailly/tree/cdb07b3993cbf1c6b3f5a794fff5ca3e2f189a34). Inspected the upstream README, repository file list (no LICENSE file), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm ci and npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
