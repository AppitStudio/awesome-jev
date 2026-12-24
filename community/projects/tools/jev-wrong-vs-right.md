# Jev: the wrong way and the right way

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Teaching repository that pairs eight common mistakes when asking TypeSafe Jev with a better phrasing and scores both on the same labelled examples.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Hijanhv/jev-wrong-vs-right) |
| Maintainer | [Hijanhv](https://github.com/Hijanhv). Independently curated. |
| Format | Python experiments (MIT) |
| Requirements | Python 3 with the official `typesafe-sdk`; `TYPESAFE_API_KEY` for live scoring. |
| License | [MIT](https://github.com/Hijanhv/jev-wrong-vs-right/blob/0abaa1687c23811aef5b8c23de2fda4cc2eaae02/LICENSE). External project keeps its own license. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`experiments.py`](https://github.com/Hijanhv/jev-wrong-vs-right/blob/0abaa1687c23811aef5b8c23de2fda4cc2eaae02/experiments.py) at the pinned commit. |

## When to use

- You are learning how to phrase Jev questions and want side-by-side wrong and better versions.
- You want a small harness for comparing question designs on labelled examples.

## How it works

Each experiment asks Jev the same labelled examples twice, once with a common mistake (vague questions, counting, dates, double negatives, too much state, argumentative text, clashing criteria, option order) and once with the suggested fix, using the official SDK's `system_one` calls. Results are saved to `results/`. Integration evidence: [`experiments.py`](https://github.com/Hijanhv/jev-wrong-vs-right/blob/0abaa1687c23811aef5b8c23de2fda4cc2eaae02/experiments.py).

## Get started

```sh
git clone https://github.com/Hijanhv/jev-wrong-vs-right
cd jev-wrong-vs-right
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
export TYPESAFE_API_KEY=your-key
python run.py
```

A full run makes about 160 small requests to TypeSafe and may incur charges. Tests run offline. Not run on the review host.

## Examples and demos

- Experiments: [github.com/Hijanhv/jev-wrong-vs-right/blob/0abaa1687c23811aef5b8c23de2fda4cc2eaae02/experiments.py](https://github.com/Hijanhv/jev-wrong-vs-right/blob/0abaa1687c23811aef5b8c23de2fda4cc2eaae02/experiments.py)
- Runner: [github.com/Hijanhv/jev-wrong-vs-right/blob/0abaa1687c23811aef5b8c23de2fda4cc2eaae02/run.py](https://github.com/Hijanhv/jev-wrong-vs-right/blob/0abaa1687c23811aef5b8c23de2fda4cc2eaae02/run.py)
- Project README: [github.com/Hijanhv/jev-wrong-vs-right/blob/0abaa1687c23811aef5b8c23de2fda4cc2eaae02/README.md](https://github.com/Hijanhv/jev-wrong-vs-right/blob/0abaa1687c23811aef5b8c23de2fda4cc2eaae02/README.md)

## Limits and data handling

The README states that no scores exist yet because the author has not run it against the real Jev API. Mistakes are drawn from TypeSafe's documented weak spots.

## Review and maintenance

Reviewed **2026-12-24** (Europe/Sofia) at [commit 0abaa1687c23](https://github.com/Hijanhv/jev-wrong-vs-right/tree/0abaa1687c23811aef5b8c23de2fda4cc2eaae02). Inspected the upstream README, license file (`MIT`), and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
