# AI Reply Detector for X by Amicatek (Chrome extension that badges likely AI-written posts and replies using Jev probabilities)

[All projects](../README.md) · [Browser extensions](README.md#browser-extensions)

A Chrome extension that puts a small `AI 86%` / `AI bait 74%` / `unsure` pill on X posts and replies that look machine-generated. A free local pre-filter runs first; only posts that pass go to an OpenRouter decision model (Jev 1.14 by default) with your own key, and the probabilities drive a threshold you set. No server of its own, opt-in privacy checkbox, muted accounts, a per-minute call cap and a spend counter.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/amicatek/ai-reply-detector) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/amicatek/ai-reply-detector#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build; you supply your own TypeSafe/provider keys and any hosting costs. Checked 2026-12-12. |
| Jev evidence | [`src/shared/settings.ts`](https://github.com/amicatek/ai-reply-detector/blob/8da52c4f5f951fe8bfd7fa225f661edb27eec8e8/src/shared/settings.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Amicatek](https://github.com/amicatek). Independently curated. |
| Format | Chrome extension (TypeScript, built locally) |
| Platform and availability | Chrome 116+ (load unpacked from a local build); works on x.com. |
| Jev's role | Default classifier (`typesafe/jev-1.14` on OpenRouter): answers typed questions such as "was this written by a model?" and "human, generated or engagement bait?" with probabilities, which drive the badge thresholds. |
| Requirements | Chrome 116+, Node.js to build, and your own OpenRouter API key (a small monthly limit is recommended). |
| License | [MIT](https://github.com/amicatek/ai-reply-detector/blob/8da52c4f5f951fe8bfd7fa225f661edb27eec8e8/LICENSE) |

## When to use

- Getting a calibrated, opt-in signal for AI-generated replies while reading X, with costs you control.
- Mismatch: treating the badge as proof of authorship, or browsers other than Chrome.

## How it works

`src/shared/settings.ts` sets the default model to `typesafe/jev-1.14`; `src/shared/gate.ts` applies the local pre-filter and thresholds before posts go to OpenRouter's Decisions endpoint (`https://openrouter.ai/api/alpha/decisions`). The model can be switched to any listed OpenRouter decision model. Integration evidence: [`src/shared/settings.ts`](https://github.com/amicatek/ai-reply-detector/blob/8da52c4f5f951fe8bfd7fa225f661edb27eec8e8/src/shared/settings.ts).

## Get started

Build the extension, load it unpacked, paste your OpenRouter key and tick the privacy opt-in.

```sh
git clone https://github.com/amicatek/ai-reply-detector.git && cd ai-reply-detector
npm install && npm run build
# chrome://extensions -> Developer mode -> Load unpacked -> dist/
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (install, key handling, settings): [github.com/amicatek/ai-reply-detector/blob/8da52c4f5f951fe8bfd7fa225f661edb27eec8e8/README.md](https://github.com/amicatek/ai-reply-detector/blob/8da52c4f5f951fe8bfd7fa225f661edb27eec8e8/README.md)
- Benchmark script: [github.com/amicatek/ai-reply-detector/blob/8da52c4f5f951fe8bfd7fa225f661edb27eec8e8/bench/run.mjs](https://github.com/amicatek/ai-reply-detector/blob/8da52c4f5f951fe8bfd7fa225f661edb27eec8e8/bench/run.mjs)
- Evidence screenshots: [github.com/amicatek/ai-reply-detector/tree/8da52c4f5f951fe8bfd7fa225f661edb27eec8e8/docs/evidence](https://github.com/amicatek/ai-reply-detector/tree/8da52c4f5f951fe8bfd7fa225f661edb27eec8e8/docs/evidence)

## Limits and data handling

Post text (and the post a reply answers) goes from your browser to OpenRouter only after you opt in; your key is stored in `chrome.storage.local`. AI-text detection is probabilistic and can be wrong in both directions; accuracy figures in the repo are the maintainer's. Not in the Chrome Web Store on the review date.

## Review and maintenance

Reviewed **2026-12-12** (Europe/Sofia) at [commit 8da52c4f5f95](https://github.com/amicatek/ai-reply-detector/tree/8da52c4f5f951fe8bfd7fa225f661edb27eec8e8). Inspected the README, LICENSE and `src/shared/settings.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
