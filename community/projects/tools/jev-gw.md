# jev-gw by INEMA (stdlib Python gateway that adds a daily spend cap, cache and review fallback in front of Jev)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

A single entry point for every Jev request in a system: it validates the request, enforces a daily spending limit, caches answers, applies an abstention policy and records cost and latency. When Jev is down, the key is wrong, a call times out or the limit is reached, it returns a request for human review instead of breaking the caller. Use it as a Python import, a local HTTP endpoint or a CLI (exit 0 = suggestion, 2 = needs review).

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/inematds/jev-gw) |
| Maintainer | [inematds](https://github.com/inematds) (INEMA). Independently curated. |
| Format | Python package (standard library only, 3.10+) |
| Requirements | Python 3.10+ and `TYPESAFE_API_KEY` (or `OPENROUTER_API_KEY` with `JEV_PROVIDER=openrouter`). |
| License | [MIT](https://github.com/inematds/jev-gw/blob/a9ae11ce7433b784c64122b98b62fabd49489f0a/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev_gw/vendor/jev_core.py`](https://github.com/inematds/jev-gw/blob/a9ae11ce7433b784c64122b98b62fabd49489f0a/jev_gw/vendor/jev_core.py) at the pinned commit. |

## When to use

- Production code that calls Jev and must never break when Jev or the key fails, with a hard daily budget.
- Mismatch: if you only make occasional calls from a notebook; the SDK alone is simpler.

## How it works

`jev_gw/nucleo.py` runs each decision through validation, the spend cap, the cache and the Jev call, then applies the abstention policy and returns `suggest` or `review` with a reason. `jev_gw/vendor/jev_core.py` sends the call to `api.typesafe.ai/v1/systemone`, or to OpenRouter's decisions route for `~typesafe/` models. The 23 bundled tests use no credits. Integration evidence: [`jev_gw/vendor/jev_core.py`](https://github.com/inematds/jev-gw/blob/a9ae11ce7433b784c64122b98b62fabd49489f0a/jev_gw/vendor/jev_core.py).

## Get started

Clone the repository, run the offline tests, and send a decision from the CLI or the local server.

```sh
git clone https://github.com/inematds/jev-gw.git
cd jev-gw
python3 -m unittest discover -s testes   # 23 tests, no credits
export TYPESAFE_API_KEY=...
python3 -m jev_gw decidir pedido.json     # or: python3 -m jev_gw servir
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- User guide (English): [inematds.github.io/jev-gw/guia/en/](https://inematds.github.io/jev-gw/guia/en/)
- Architecture: [github.com/inematds/jev-gw/blob/a9ae11ce7433b784c64122b98b62fabd49489f0a/ARQUITETURA.md](https://github.com/inematds/jev-gw/blob/a9ae11ce7433b784c64122b98b62fabd49489f0a/ARQUITETURA.md)
- Same maintainer: [INEMA Jev decision lab](inema-jev-decision-lab.md)

## Limits and data handling

Docs and code identifiers are mainly in Portuguese (English and Spanish READMEs and guides exist). Examples pin `jev-1.13.0`. Same maintainer as two existing listings.

## Review and maintenance

Reviewed **2026-12-16** (Europe/Sofia) at [commit a9ae11ce7433](https://github.com/inematds/jev-gw/tree/a9ae11ce7433b784c64122b98b62fabd49489f0a). Inspected the English README, LICENSE, `jev_gw/nucleo.py` and `jev_gw/vendor/jev_core.py` at the pinned commit; tests and live calls were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
