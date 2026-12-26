# Speech Craft

[All projects](../README.md) · [Desktop apps](README.md#desktop-apps)

Voxel sandbox game where you change the world by talking or typing to Pip, a lantern-robot helper; Jev is the first decider that turns what you say into building actions.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/joeflack4/speech-craft) |
| Tags | `Open source` · `Free` · `BYOK` |
| Product homepage | [Windows download](https://github.com/joeflack4/speech-craft/releases/latest/download/SpeechCraft-Setup.exe) |
| Pricing and access | Free to play (GPL-3.0). Smarter Pip needs your own TypeSafe key and a Hugging Face token; daily limits cap calls (defaults: 3,000 Jev calls and 500 chat-model calls). Checked 2026-12-26. |
| Jev evidence | [packages/effects/src/deciders/jev.ts](https://github.com/joeflack4/speech-craft/blob/dcf06b42f33fce59d5939f3325a1c7ee4e9fd7d5/packages/effects/src/deciders/jev.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. |
| Maintainer | [joeflack4](https://github.com/joeflack4). Independently curated. |
| Format | Electron desktop game for Windows, with browser multiplayer for invited friends |
| Platform and availability | Windows installer, or run from source; invite-only browser play at jf4.dev/speech-craft for friends of a host. |
| Jev's role | Pip's helper asks Jev (TypeSafe's decision model) first to decide what a spoken or typed request means; a Hugging Face chat model and rules follow when Jev is unavailable or unsure. Code carries out the chosen action in the world. |
| Requirements | Windows for the installer; Node.js 22+ to run from source. Optional TypeSafe and Hugging Face keys for smarter Pip. |
| License | [GPL-3.0](https://github.com/joeflack4/speech-craft/blob/dcf06b42f33fce59d5939f3325a1c7ee4e9fd7d5/LICENSE) |

## When to use

- You want a family-friendly sandbox game controlled by voice, with visible decisions.
- You want an example of Jev as the first, fast decider in a game helper.

## How it works

Speech is transcribed locally, then the helper decides the requested action. Jev answers typed questions about the request, and the game applies the result. F4 shows how Pip decided.

## Get started

Download the [Windows installer](https://github.com/joeflack4/speech-craft/releases/latest/download/SpeechCraft-Setup.exe), or clone and run npm install then npm run desktop. Add keys under **For parents → Keys for Pip's helper**. Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/joeflack4/speech-craft/blob/dcf06b42f33fce59d5939f3325a1c7ee4e9fd7d5/README.md)
- docs/questions.md: [docs/questions.md](https://github.com/joeflack4/speech-craft/blob/dcf06b42f33fce59d5939f3325a1c7ee4e9fd7d5/docs/questions.md)
- Jev integration: [packages/effects/src/deciders/jev.ts](https://github.com/joeflack4/speech-craft/blob/dcf06b42f33fce59d5939f3325a1c7ee4e9fd7d5/packages/effects/src/deciders/jev.ts)

## Limits and data handling

Requests to Pip go to TypeSafe or Hugging Face when keys are set. Friends in multiplayer use the host's keys, and their words go online only after a grown-up agrees. The Windows installer is unsigned.

## Review and maintenance

Reviewed **2026-12-26** (Europe/Sofia) at [commit dcf06b42f33f](https://github.com/joeflack4/speech-craft/tree/dcf06b42f33fce59d5939f3325a1c7ee4e9fd7d5). Inspected the upstream README, LICENSE (GPL-3.0), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
