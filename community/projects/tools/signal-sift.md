# signal-sift

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Python CLI that collects RSS/Atom feeds, Hacker News top stories and GitHub releases, deduplicates them, scores each item (offline keywords, Cloudflare Workers AI, or TypeSafe Jev) and writes a Markdown briefing of the top items.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/wangjomes2-del/signal-sift) |
| Maintainer | [wangjomes2-del](https://github.com/wangjomes2-del). Independently curated. |
| Format | Python CLI, standard library only (MIT) |
| Requirements | Python 3.10+; for the Jev scorer, a TypeSafe API key; for the Cloudflare scorer, Cloudflare credentials. |
| License | [MIT](https://github.com/wangjomes2-del/signal-sift/blob/fe269a5d85c79c8ee74fff3fe9f57d7e21cfe82a/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [signal_sift/scoring.py](https://github.com/wangjomes2-del/signal-sift/blob/fe269a5d85c79c8ee74fff3fe9f57d7e21cfe82a/signal_sift/scoring.py) at the pinned commit. |

## When to use

- You follow many feeds and want a short ranked briefing instead of a chronological list.
- You want a small example of a Jev score used as one of several scoring backends.

## How it works

The default scorer is keyword weights. With scorer set to jev, each item is sent to `https://api.typesafe.ai/v1/systemone` and Jev returns a typed 0-10 score with a short reason; remote scorers fall back to the keyword score on a missing key or network error. Integration evidence: [signal_sift/scoring.py](https://github.com/wangjomes2-del/signal-sift/blob/fe269a5d85c79c8ee74fff3fe9f57d7e21cfe82a/signal_sift/scoring.py) at the pinned commit.

## Get started

```sh
git clone https://github.com/wangjomes2-del/signal-sift
cd signal-sift
python3 -m signal_sift --config examples/config.example.json --top 10
```

The example config uses the keyword scorer. Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/wangjomes2-del/signal-sift/blob/fe269a5d85c79c8ee74fff3fe9f57d7e21cfe82a/README.md)
- Jev integration: [signal_sift/scoring.py](https://github.com/wangjomes2-del/signal-sift/blob/fe269a5d85c79c8ee74fff3fe9f57d7e21cfe82a/signal_sift/scoring.py)

## Limits and data handling

Jev scoring is opt-in through the config. With a remote scorer, item titles and text go to that provider, and calls may incur charges.

## Review and maintenance

Reviewed **2026-12-27** (Europe/Sofia) at [commit fe269a5d85c7](https://github.com/wangjomes2-del/signal-sift/tree/fe269a5d85c79c8ee74fff3fe9f57d7e21cfe82a). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
