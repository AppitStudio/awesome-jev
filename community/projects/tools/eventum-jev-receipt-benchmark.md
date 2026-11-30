# Eventum Jev receipt benchmark by Alen Kabdislam (reproducible SROIE receipt-validation study: Jev 1.14.0 vs GPT-4.1 mini at matched acceptance rates)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Benchmark comparing Jev 1.14.0 with gpt-4.1-mini (forced-choice token probabilities plus Platt calibration) as validators of extracted receipt fields on SROIE. On 192 test receipts at 25% acceptance with about 10% reserved review slots, the false-acceptance rate was 24.84% for Jev and 21.57% for the baseline; the paired 95% interval (−4.27 to +10.67 points) supports similar performance on this run. Single run on annotated OCR, which can be cleaner than production OCR; no cost advantage is claimed because Jev responses omitted cost. Source, frozen config, checkpoints and offline evaluation are in a zip in the repo.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/AlenKabdislam/eventum-jev-benchmark) |
| Maintainer | [Alen Kabdislam](https://github.com/AlenKabdislam). Independently curated. |
| Format | Report plus Python package (in `eventum-source.zip`) |
| Requirements | Python 3 to rerun the offline evaluation; OpenAI and TypeSafe keys only for new runs. |
| License | [MIT (code; dataset-derived material CC-BY-4.0)](https://github.com/AlenKabdislam/eventum-jev-benchmark/blob/bba36e63b2a791cfdde9540fac44074b89dc34f7/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`REPORT.md`](https://github.com/AlenKabdislam/eventum-jev-benchmark/blob/bba36e63b2a791cfdde9540fac44074b89dc34f7/REPORT.md) at the pinned commit. |

## When to use

- Teams deciding whether a decision model can gate document-extraction output.
- Mismatch: a general accuracy claim; it is one dataset and one run.

## How it works

`REPORT.md` documents the method and results; the archived `jevbench` package calls Jev for validation and replays saved checkpoints offline. Integration evidence: [`REPORT.md`](https://github.com/AlenKabdislam/eventum-jev-benchmark/blob/bba36e63b2a791cfdde9540fac44074b89dc34f7/REPORT.md).

## Get started

Read the report; to reproduce, extract the archive and run the offline evaluation.

```sh
git clone https://github.com/AlenKabdislam/eventum-jev-benchmark && cd eventum-jev-benchmark
unzip eventum-source.zip && python -m venv .venv && . .venv/bin/activate
python -m pip install -e '.[benchmark]'
python -m jevbench.second_report experiment-v2   # offline, no paid API calls
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Short summary: [github.com/AlenKabdislam/eventum-jev-benchmark/blob/main/SHORT_SUMMARY.md](https://github.com/AlenKabdislam/eventum-jev-benchmark/blob/main/SHORT_SUMMARY.md)

## Limits and data handling

Offline reproduction uses saved checkpoints; receipt images are not bundled. Single run; the author's own measurements.

## Review and maintenance

Reviewed **2026-11-30** (Europe/Sofia) at [commit bba36e63b2a7](https://github.com/AlenKabdislam/eventum-jev-benchmark/tree/bba36e63b2a791cfdde9540fac44074b89dc34f7). Inspected the README, LICENSE and `REPORT.md` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
