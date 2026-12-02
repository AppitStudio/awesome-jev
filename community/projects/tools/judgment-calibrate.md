# judgment-calibrate by Vignesh Rajendran (checks whether Jev's yes/no probabilities are calibrated on your data and picks a cost-based threshold)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Dependency-free Python CLI that answers two questions before you wire a yes/no model into code: does a 0.8 mean 0.8 on your data, and where should the threshold go? Give it labelled history and the cost of a miss versus a false alarm. It scores every case through Jev once (cached, resumable, with a cost estimate first and a confirmation before any text is sent), then reports a reliability diagram with intervals, the threshold implied by your costs, a threshold chosen on calibration cases, and the held-out cost of each, and says plainly when the sample is too small. The README's BANKING77 demo is reproducible offline and comes with its own caveats.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/vickyonit/judgment-calibrate) |
| Maintainer | [Vignesh Rajendran (vickyonit)](https://github.com/vickyonit). Independently curated. |
| Format | Python CLI (`pip install -e .`) |
| Requirements | Python 3.11+; a TypeSafe API key for live scoring (the demo report needs none). |
| License | [Apache-2.0](https://github.com/vickyonit/judgment-calibrate/blob/f2d1200bbea8bfa14c5fe338d4bfd82c0a20b06a/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/judgment_calibrate/providers/jev.py`](https://github.com/vickyonit/judgment-calibrate/blob/f2d1200bbea8bfa14c5fe338d4bfd82c0a20b06a/src/judgment_calibrate/providers/jev.py) at the pinned commit. |

## When to use

- Anyone routing Jev yes/no answers to automation versus human review who needs a defensible threshold.
- Mismatch: multi-class choices; it handles yes/no probabilities.

## How it works

`src/judgment_calibrate/providers/jev.py` sends each case and your question to TypeSafe's System One API (`https://api.typesafe.ai/v1/systemone`, configured in `examples/unauthorized.toml`) and records the probability and request id; the core analysis does not depend on Jev. Integration evidence: [`src/judgment_calibrate/providers/jev.py`](https://github.com/vickyonit/judgment-calibrate/blob/f2d1200bbea8bfa14c5fe338d4bfd82c0a20b06a/src/judgment_calibrate/providers/jev.py).

## Get started

Reproduce the demo offline, then estimate and run on your own CSV.

```sh
git clone https://github.com/vickyonit/judgment-calibrate && cd judgment-calibrate
pip install -e .
judgment-calibrate report --scores demo/results/scores.csv --config demo/config.toml --out report   # offline
judgment-calibrate estimate --config my.toml --data my.csv
judgment-calibrate run --config my.toml --data my.csv --out out --yes
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- BANKING77 finding: [github.com/vickyonit/judgment-calibrate/blob/main/demo/FINDING.md](https://github.com/vickyonit/judgment-calibrate/blob/main/demo/FINDING.md)

## Limits and data handling

The text of your cases is sent to TypeSafe on a live run; the local cache keeps request fingerprints and answers. Independent project, not affiliated with TypeSafe.

## Review and maintenance

Reviewed **2026-12-02** (Europe/Sofia) at [commit f2d1200bbea8](https://github.com/vickyonit/judgment-calibrate/tree/f2d1200bbea8bfa14c5fe338d4bfd82c0a20b06a). Inspected the README, LICENSE and `src/judgment_calibrate/providers/jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
