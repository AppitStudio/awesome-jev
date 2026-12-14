# mindflayr by taituo (labels your recorded coding-agent sessions with Jev to find repeated corrections, mistakes and drifts from your decisions)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Reads coding-agent sessions recorded in the wadachi format and writes annotation layers back into the store. Rule-based counts come first; then Jev answers Choice, Noul and Score questions per turn to sort corrections, mistakes and reactions, keeping every probability. The plan is to turn repeated corrections into tested skills and check work against recorded design decisions. A human reviews the vocabulary, and model labels stay marked synthetic until confirmed.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/taituo/mindflayr) |
| Maintainer | [taituo](https://github.com/taituo). Independently curated. |
| Format | Python CLI (installed from Git) |
| Requirements | Python with the `jev` extra; a wadachi session store; `TYPESAFE_API_KEY` or `OPENROUTER_API_KEY` for the Jev backend (the default). A local Laya backend is also offered. |
| License | No LICENSE file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/mindflayr/classify.py`](https://github.com/taituo/mindflayr/blob/d169ddb2345a80e5e8437ca698196c69bfba805a/src/mindflayr/classify.py) at the pinned commit. |

## When to use

- Developers who record their Claude Code or other agent sessions with wadachi and want numbers on what they keep correcting, instead of re-reading transcripts.
- Mismatch: teams without wadachi recordings; the store format is the only input.

## How it works

`classify.py` sends one request per turn through TypeSafe's Python SDK, to TypeSafe or to OpenRouter's System One endpoint, and stores the answers with their distributions as `mf_*` layers. `--dry-run` and `--show` print exactly what would be sent before anything leaves the machine. Integration evidence: [`src/mindflayr/classify.py`](https://github.com/taituo/mindflayr/blob/d169ddb2345a80e5e8437ca698196c69bfba805a/src/mindflayr/classify.py).

## Get started

Install with the Jev extra, count first (no model), preview what would be sent, then classify.

```sh
pip install 'mindflayr[jev] @ git+https://github.com/taituo/mindflayr'
mindflayr count
mindflayr classify --show
mindflayr classify --backend jev
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Docs site: [taituo.github.io/mindflayr/](https://taituo.github.io/mindflayr/)
- Session recorder it reads: [github.com/taituo/wadachi](https://github.com/taituo/wadachi)

## Limits and data handling

Early project (created 2026-12-14): skill learning, vocabulary and evaluation commands are still planned. The Jev backend sends transcript text to TypeSafe or OpenRouter; the README's privacy table and `--show` exist for that reason. No LICENSE file, so the source is readable but not open-source licensed.

## Review and maintenance

Reviewed **2026-12-15** (Europe/Sofia) at [commit d169ddb2345a](https://github.com/taituo/mindflayr/tree/d169ddb2345a80e5e8437ca698196c69bfba805a). Inspected the README, LICENSE status and `src/mindflayr/classify.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
