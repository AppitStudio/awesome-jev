# Tape

[All projects](../README.md) · [Command-line apps](README.md#command-line-apps)

Command-line pipeline that uses Jev to score SEC 8-K filings for materiality and routes notable filings to briefs and digests.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Nameahs/tape) |
| Tags | `Source unverified` · `Free source build` · `BYOK` |
| Product homepage | [github.com/Nameahs/tape](https://github.com/Nameahs/tape) — source repository; run from source. |
| Pricing and access | No app purchase fee is documented for running from source; no license file, so reuse terms are unverified. Requires your own TypeSafe API key, and [TypeSafe](https://typesafe.ai/pricing) may charge for requests. Briefing through Agent37 is a separate service. Checked 2026-12-30. |
| Jev evidence | [tape/score.py](https://github.com/Nameahs/tape/blob/5f64b80d21b17edbc74ff76be0891a09e813c6c5/tape/score.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. |
| Maintainer | [Nameahs](https://github.com/Nameahs). Independently curated. |
| Format | CLI (Python, SQLite), no license file |
| Platform and availability | Command line; run from source with Python. Early-stage (version 0.1.0). |
| Jev's role | Asks Jev (jev-latest by default) about each filing's materiality, event type, direction, surprise and boilerplate; code routes filings to immediate briefs, a digest or a log. |
| Requirements | Python 3.12+; TypeSafe API key; a real contact email for the SEC in TAPE_USER_AGENT. |
| License | No license file at the reviewed commit, so no open-source license is granted; reuse terms are unverified. |

## When to use

- You follow company disclosures and want to prioritize SEC filings.
- You want an example of using inexpensive typed decisions before a more costly summarization agent.

## How it works

Tape reads the SEC EDGAR feed, cleans each 8-K and sends it to Jev through the TypeSafe Python SDK. Results are stored in SQLite. Failed fetches and scoring attempts can be retried, and the pipeline pauses a pass after repeated outages. It also includes an evaluator that compares flagged filings with later stock movements and two baselines.

## Get started

```sh
git clone https://github.com/Nameahs/tape.git
cd tape
pip install -e ".[dev,prices]"
export TYPESAFE_API_KEY=...
export TAPE_USER_AGENT="Tape Jane Doe jane@yourfirm.com"
tape init
tape run
tape digest
```

Each new filing scored by Jev may incur a charge; backfilling many days multiplies that usage.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/Nameahs/tape/blob/5f64b80d21b17edbc74ff76be0891a09e813c6c5/README.md)
- Jev integration: [tape/score.py](https://github.com/Nameahs/tape/blob/5f64b80d21b17edbc74ff76be0891a09e813c6c5/tape/score.py)

## Limits and data handling

Filing text is sent to TypeSafe, and selected filings go to the configured briefing agent. This is an informational filtering and research tool; its scores are not investment advice. The published design includes an evaluation method, which was not rerun for this review.

## Review and maintenance

Reviewed **2026-12-30** (Europe/Sofia) at [commit 5f64b80d21b1](https://github.com/Nameahs/tape/tree/5f64b80d21b17edbc74ff76be0891a09e813c6c5). Inspected the upstream README, repository file list (no LICENSE file), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
