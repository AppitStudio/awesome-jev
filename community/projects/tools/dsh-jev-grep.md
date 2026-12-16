# dsh-jev-grep by jipika (DeepSeek Harness plugin where Jev ranks a flood of grep hits so the agent reads only the top ~30 lines)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A DeepSeek Harness (DSH) plugin for the moment after a search returns hundreds or thousands of lines. Its `jev_search` tool runs ripgrep, sends the hits to Jev in batches as Noul or Choice questions, and returns each line with a calibrated probability, a ranking and a cut line, so the reply stays about 30 lines whether there were 40 hits or 4,000. Large `grep`/`glob` results get a short nudge toward it.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/jipika/dsh-jev-grep) |
| Maintainer | [jipika](https://github.com/jipika). Independently curated. |
| Format | DSH host plugin (Node, no npm dependencies; README in Chinese) |
| Requirements | DeepSeek Harness (Node 18+ bundled) and one Jev endpoint with a key: OpenCode Zen's free tier (`jev-1.13-free`), TypeSafe (`jev-latest`), or OpenRouter (`~typesafe/jev-latest`). |
| License | [MIT](https://github.com/jipika/dsh-jev-grep/blob/4bc991c0523d5a18fe97df3a20f26ef1782d77fb/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`lib/index.js`](https://github.com/jipika/dsh-jev-grep/blob/4bc991c0523d5a18fe97df3a20f26ef1782d77fb/lib/index.js) at the pinned commit. |

## When to use

- You use DeepSeek Harness and searches often return far more lines than the agent should read.
- Mismatch: if you don't use DSH, or matching lines must stay on your machine.

## How it works

`lib/index.js` finds candidates with ripgrep, sends them in concurrent batches under a per-call token budget to the configured `/systemone`-shaped endpoint, and sorts by probability with a 0.7 default cut. If the endpoint fails, times out or has no key, it returns the raw grep lines marked `adjudicated:false`. Integration evidence: [`lib/index.js`](https://github.com/jipika/dsh-jev-grep/blob/4bc991c0523d5a18fe97df3a20f26ef1782d77fb/lib/index.js).

## Get started

Clone into your DSH local plugins, link it in your profile, run `pnpm install` and restart DSH.

```sh
git clone https://github.com/jipika/dsh-jev-grep.git ~/.dsh/local-plugins/dsh-jev-grep
# profile package.json: "dsh-jev-grep": "link:../../local-plugins/dsh-jev-grep"
# profile cordis.patch.yml: insert id dsh-jev-grep
pnpm install   # in ~/.dsh/profiles/<profile>/, then restart DSH
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Self-test: [github.com/jipika/dsh-jev-grep/blob/4bc991c0523d5a18fe97df3a20f26ef1782d77fb/test-self.mjs](https://github.com/jipika/dsh-jev-grep/blob/4bc991c0523d5a18fe97df3a20f26ef1782d77fb/test-self.mjs)

## Limits and data handling

Matching lines go to the configured endpoint (OpenCode, TypeSafe or OpenRouter). The default endpoint is OpenCode Zen's free Jev tier, whose terms are OpenCode's. Settings live in `~/.dsh/dsh-jev-grep/settings.json`.

## Review and maintenance

Reviewed **2026-12-16** (Europe/Sofia) at [commit 4bc991c0523d](https://github.com/jipika/dsh-jev-grep/tree/4bc991c0523d5a18fe97df3a20f26ef1782d77fb). Inspected the README, LICENSE and `lib/index.js` at the pinned commit; the plugin was not installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
