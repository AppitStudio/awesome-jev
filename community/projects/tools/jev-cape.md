# jev-cape

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Early-stage Python library that uses decision models to judge whether two records describe the same entity, returning accept, reject or defer for each candidate pair.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Evan-Moss/jev-cape) |
| Maintainer | [Evan-Moss](https://github.com/Evan-Moss). Independently curated. |
| Format | Python library and CLI (MIT) |
| Requirements | Python 3.11+ and uv; `OPENROUTER_API_KEY` by default, or `TYPESAFE_API_KEY` when pointing at TypeSafe. |
| License | [MIT](https://github.com/Evan-Moss/jev-cape/blob/4608ed9ed155aaa8a4007f3e2b3eb9d44d0de94a/LICENSE). External project keeps its own license. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev_cape/system_one.py`](https://github.com/Evan-Moss/jev-cape/blob/4608ed9ed155aaa8a4007f3e2b3eb9d44d0de94a/src/jev_cape/system_one.py) at the pinned commit. |

## When to use

- You need entity matching or record linkage with an accept/reject/defer outcome.
- You want to compare decision-model backends behind one System One request format.

## How it works

For each pair, jev-cape formats `Record A:` / `Record B:` text and a match question following a published entity-matching paper, sends it to a System One-compatible backend, and maps the returned probability to accept, reject or defer using thresholds. The default backend is OpenRouter with a free Perplexity Decider model; the README shows TypeSafe `https://api.typesafe.ai/v1/systemone` with `jev` as an alternative backend. Integration evidence: [`src/jev_cape/system_one.py`](https://github.com/Evan-Moss/jev-cape/blob/4608ed9ed155aaa8a4007f3e2b3eb9d44d0de94a/src/jev_cape/system_one.py).

## Get started

```bash
jev-cape judge pairs.jsonl --requests-per-minute 20 > results.jsonl
```

From a checkout, use `uv run jev-cape`. Live runs send both records to the configured provider and may incur charges or hit free-tier limits. Not run on the review host.

## Examples and demos

- System One backend: [github.com/Evan-Moss/jev-cape/blob/4608ed9ed155aaa8a4007f3e2b3eb9d44d0de94a/src/jev_cape/system_one.py](https://github.com/Evan-Moss/jev-cape/blob/4608ed9ed155aaa8a4007f3e2b3eb9d44d0de94a/src/jev_cape/system_one.py)
- Specification: [github.com/Evan-Moss/jev-cape/blob/4608ed9ed155aaa8a4007f3e2b3eb9d44d0de94a/docs/spec.md](https://github.com/Evan-Moss/jev-cape/blob/4608ed9ed155aaa8a4007f3e2b3eb9d44d0de94a/docs/spec.md)
- Project README: [github.com/Evan-Moss/jev-cape/blob/4608ed9ed155aaa8a4007f3e2b3eb9d44d0de94a/README.md](https://github.com/Evan-Moss/jev-cape/blob/4608ed9ed155aaa8a4007f3e2b3eb9d44d0de94a/README.md)

## Limits and data handling

Early development; the README says it has only had a brief trial against a real model. TypeSafe Jev is an optional backend rather than the default. Deferred pairs are only marked; downstream handling is up to you. Carried over from the 2026-12-24 pass, which prepared but did not ship this listing.

## Review and maintenance

Reviewed **2026-12-25** (Europe/Sofia) at [commit 4608ed9ed155](https://github.com/Evan-Moss/jev-cape/tree/4608ed9ed155aaa8a4007f3e2b3eb9d44d0de94a). Inspected the upstream README, license file (`MIT`), and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
