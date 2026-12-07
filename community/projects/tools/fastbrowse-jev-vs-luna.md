# Fastbrowse with Jev vs. direct GPT-6 Luna (code and raw traces for 20 browser tasks × 3 attempts)

[All projects](../README.md) · [Browser and computer use](README.md#browser-and-computer-use)

The code and raw results behind the blog post "Do decision models like Jev actually pay off in computer use?". Fastbrowse with Jev (`jev-1.13`) choosing browser actions and GPT-6 Luna planning was compared with GPT-6 Luna in Codex driving the same Chrome through Playwright, on 20 mock-site tasks, three attempts each, run locally on one Mac on 2026-12-01. The Jev run passed 53 of 60 attempts at a median 13.6 s and $0.160 total; the direct run passed 58 of 60 at 16.4 s and $0.556. Per-attempt traces and graders are included, so the run can be resumed or repeated. Companion to the separately listed Fastbrowse.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/m13v/fastbrowse-jev-vs-luna) |
| Maintainer | [m13v](https://github.com/m13v). Independently curated. |
| Format | Python benchmark harness + raw traces |
| Requirements | Python 3, a vendored Fastbrowse build, Chrome, Codex (for the direct run) and an OpenRouter API key. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`adapters.py`](https://github.com/m13v/fastbrowse-jev-vs-luna/blob/36e44a9b95052430943182278f09e14932236b8a/adapters.py) at the pinned commit. |

## When to use

- Developers weighing whether a decision model in the browser loop saves time and money against a frontier model alone.
- Mismatch: a general browser benchmark; it is 20 mock-site tasks on one machine.

## How it works

`adapters.py` runs Fastbrowse with `FASTBROWSE_JEV_SOURCE=openrouter` and decision model `jev-1.13`, and proxies Codex's Luna calls through a local OpenRouter forwarder so both runs' costs are counted the same way; `run.py` grades each attempt. Integration evidence: [`adapters.py`](https://github.com/m13v/fastbrowse-jev-vs-luna/blob/36e44a9b95052430943182278f09e14932236b8a/adapters.py).

## Get started

Install the requirements and the vendored Fastbrowse, then run the full experiment (it resumes where it stopped).

```sh
git clone https://github.com/m13v/fastbrowse-jev-vs-luna.git && cd fastbrowse-jev-vs-luna
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
pip install -e vendor/fastbrowse-4e7143c85b5b04d90d3793ad0da75415405fbc62
python full.py
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Results folder: [github.com/m13v/fastbrowse-jev-vs-luna/tree/36e44a9b95052430943182278f09e14932236b8a/results](https://github.com/m13v/fastbrowse-jev-vs-luna/tree/36e44a9b95052430943182278f09e14932236b8a/results)
- Experiment runner: [github.com/m13v/fastbrowse-jev-vs-luna/blob/36e44a9b95052430943182278f09e14932236b8a/full.py](https://github.com/m13v/fastbrowse-jev-vs-luna/blob/36e44a9b95052430943182278f09e14932236b8a/full.py)

## Limits and data handling

Results are the maintainer's single run on one Mac with mock sites; three attempts per task is a small sample. A full run calls OpenRouter (Jev and GPT-6 Luna) and bills your key. No licence file, so reuse rights for code and traces are not granted.

## Review and maintenance

Reviewed **2026-12-08** (Europe/Sofia) at [commit 36e44a9b9505](https://github.com/m13v/fastbrowse-jev-vs-luna/tree/36e44a9b95052430943182278f09e14932236b8a). Inspected the README, the repository root (no licence file) and `adapters.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
