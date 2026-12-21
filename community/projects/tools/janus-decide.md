# Janus (janus-decide)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Measures, on your own labelled data or decision logs, the confidence threshold at which a small decision model such as Jev should hand a decision to a larger fallback model.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/FirasSX914/Janus) |
| Maintainer | [FirasSX914](https://github.com/FirasSX914). Independently curated. |
| Format | Python package and CLI on PyPI (MIT) |
| Requirements | Python 3.10+, a TypeSafe key (`typesafe` extra) and a fallback-provider key such as DeepSeek, OpenAI or Anthropic. |
| License | [MIT](https://github.com/FirasSX914/Janus/blob/a873b985b71e3f39b7f79c0d8ccb34a71012074f/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/janus/providers/typesafe.py`](https://github.com/FirasSX914/Janus/blob/a873b985b71e3f39b7f79c0d8ccb34a71012074f/src/janus/providers/typesafe.py) at the pinned commit. |

## When to use

- You route between a cheap Jev decision and a larger model and want a measured threshold instead of a guessed one.
- You have a log of past decisions and want to see how often a model agrees with a reference model.

## How it works

`janus measure` replays a dataset or decision log through a primary backend (for example `typesafe:jev-latest`) and a fallback backend, then reports accuracy, cost and latency across thresholds. The TypeSafe backend uses `typesafe-sdk`. It ships no default threshold. Integration evidence: [`src/janus/providers/typesafe.py`](https://github.com/FirasSX914/Janus/blob/a873b985b71e3f39b7f79c0d8ccb34a71012074f/src/janus/providers/typesafe.py).

## Get started

Install with the `typesafe` extra, prepare a labelled JSONL and a labels file, then run `janus measure`.

```sh
pip install "janus-decide[typesafe,deepseek]"
janus measure --dataset mydata.jsonl --labels mylabels.json \
  --primary typesafe:jev-latest --fallback deepseek:deepseek-v4-pro
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/FirasSX914/Janus/blob/a873b985b71e3f39b7f79c0d8ccb34a71012074f/src/janus/providers/typesafe.py](https://github.com/FirasSX914/Janus/blob/a873b985b71e3f39b7f79c0d8ccb34a71012074f/src/janus/providers/typesafe.py)
- Project README: [github.com/FirasSX914/Janus/blob/a873b985b71e3f39b7f79c0d8ccb34a71012074f/README.md](https://github.com/FirasSX914/Janus/blob/a873b985b71e3f39b7f79c0d8ccb34a71012074f/README.md)

## Limits and data handling

Live measurement sends your dataset rows to TypeSafe and to the fallback provider and is billed by each. Results are the author's measurements on their datasets and were not reproduced here.

## Review and maintenance

Reviewed **2026-12-21** (Europe/Sofia) at [commit a873b985b71e](https://github.com/FirasSX914/Janus/tree/a873b985b71e3f39b7f79c0d8ccb34a71012074f). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
