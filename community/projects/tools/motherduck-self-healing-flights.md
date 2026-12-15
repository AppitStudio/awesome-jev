# Self-healing pipelines with MotherDuck Flights (Jev groups pipeline failures into incidents, with an LLM fallback when unsure)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

MotherDuck cookbook recipe in which a healer Flight watches pipeline Flights, groups failures into incidents, and has AI coding agents fix them on zero-copy clones, with independent review and human approval. Jev (via MotherDuck's `prompt_jev`) decides whether a failure joins an open incident and classifies new ones as fix, watch or escalate; an LLM decides only when Jev is unsure.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/motherduckdb/motherduck-cookbook/tree/main/self-healing-flights) |
| Maintainer | [MotherDuck](https://github.com/motherduckdb) (vendor cookbook). Independently curated. |
| Format | MotherDuck recipe (Python Flights, SQL schema, Dive) |
| Requirements | A MotherDuck account with Flights, AI functions (`prompt_jev`, billed in AI Units) and Dives; an OpenRouter key for the fixing and reviewing agents. |
| License | [Apache-2.0](https://github.com/motherduckdb/motherduck-cookbook/blob/ba974cbe16f60cfea918c631171cb38e33ef477d/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Vendor recipe for MotherDuck, a commercial product (Lite plan from $0; Business plan paid). Commercial. Discovered via X ([post](https://x.com/motherduck/status/2132857050300346879)). |
| Jev evidence | [`self-healing-flights/healer_flight.py`](https://github.com/motherduckdb/motherduck-cookbook/blob/ba974cbe16f60cfea918c631171cb38e33ef477d/self-healing-flights/healer_flight.py) at the pinned commit. |

## When to use

- MotherDuck users who want failed pipelines grouped into incidents and fixed by agents behind review gates.
- Mismatch: outside MotherDuck; the Jev step depends on its `prompt_jev` SQL function.

## How it works

`healer_flight.py` masks each failure message and asks Jev, through `prompt_jev`, a companion Noul plus Choice question (same root cause as an open incident? which one?). It attaches at 0.8 or above, opens a new incident at 0.3 or below, and sends the middle band to an LLM. New incidents are classified with a `prompt_jev` Choice; below 0.8 confidence an LLM classifies instead. Integration evidence: [`self-healing-flights/healer_flight.py`](https://github.com/motherduckdb/motherduck-cookbook/blob/ba974cbe16f60cfea918c631171cb38e33ef477d/self-healing-flights/healer_flight.py).

## Get started

Follow the recipe's deploy script, which creates the Flights, the `heal` database and the Dive (safe to re-run).

```sh
git clone https://github.com/motherduckdb/motherduck-cookbook
cd motherduck-cookbook/self-healing-flights
python deploy.py   # see the README for required MotherDuck and OpenRouter settings
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Recipe docs: [motherduck.com/docs/cookbook/self-healing-flights/](https://motherduck.com/docs/cookbook/self-healing-flights/)
- Blog post: [motherduck.com/blog/your-data-pipelines-should-fix-themselves/](https://motherduck.com/blog/your-data-pipelines-should-fix-themselves/)
- Related listing: [MotherDuck prompt_jev](motherduck-prompt-jev.md)

## Limits and data handling

Commercial platform: Flights and AI functions are billed by MotherDuck (AI Units at $1 each, with a default soft limit of 10 AI Units a day on Lite and Business). Failure text is sent to TypeSafe through MotherDuck and to OpenRouter models. Vendor recipe; not run by this catalog.

## Review and maintenance

Reviewed **2026-12-16** (Europe/Sofia) at [commit ba974cbe16f6](https://github.com/motherduckdb/motherduck-cookbook/tree/ba974cbe16f60cfea918c631171cb38e33ef477d/self-healing-flights). Inspected the recipe README and `healer_flight.py` at the pinned commit of the cookbook repository (Apache-2.0); nothing was deployed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
