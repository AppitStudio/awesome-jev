# Jev-toolkit-FactCheck by Wrenik (code checks that each quoted source exists, then Jev rates whether it supports the claim)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A fact checker with hover evidence: an LLM (for example Claude) lists each claim with a source URL and a verbatim quote, plain code checks the quote is really in the fetched page, Jev rates whether the passage supports the claim with a probability, and failures go back for correction under a hard round limit. Produces a static HTML report. Split out of the now-archived jev-toolkit; alpha.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Wrenik/Jev-toolkit-FactCheck) |
| Maintainer | [Wrenik](https://github.com/Wrenik). Independently curated. |
| Format | Python package and CLI |
| Requirements | Python 3.11+, the listed Jev-toolkit-usage package (`jev_core`), and a TypeSafe API key for the judge; `--no-judge` and the demo run without one. |
| License | [MIT](https://github.com/Wrenik/Jev-toolkit-FactCheck/blob/407c772e65d1f8dd0e51b29193900ead161fbdc9/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev_factcheck/judging.py`](https://github.com/Wrenik/Jev-toolkit-FactCheck/blob/407c772e65d1f8dd0e51b29193900ead161fbdc9/src/jev_factcheck/judging.py) at the pinned commit. |

## When to use

- Checking that an LLM's citations exist and actually support what it claims, with the evidence visible in the report.
- Mismatch: open-ended fact verification without sources; it only judges the quotes it is given.

## How it works

`src/jev_factcheck/match.py` does exact and normalised quote matching with offsets; `src/jev_factcheck/judging.py` asks Jev, through the `jev_core` judge interface, typed yes/no and rating questions about each claim and quoted passage, and `verdict.py` combines them. Unusual source domains are flagged against your own per-topic lists. Integration evidence: [`src/jev_factcheck/judging.py`](https://github.com/Wrenik/Jev-toolkit-FactCheck/blob/407c772e65d1f8dd0e51b29193900ead161fbdc9/src/jev_factcheck/judging.py).

## Get started

Install from GitHub, try the offline demo, then check your own claims file.

```sh
python -m venv ~/jev-venv && . ~/jev-venv/bin/activate
python -m pip install "git+https://github.com/Wrenik/Jev-toolkit-FactCheck.git"
python -m jev_factcheck demo --out demo.html   # stand-in judge, not Jev
python -m jev_factcheck check claims.json --out report.html
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Design notes: [github.com/Wrenik/Jev-toolkit-FactCheck/blob/407c772e65d1f8dd0e51b29193900ead161fbdc9/docs/FACT_CHECKER.md](https://github.com/Wrenik/Jev-toolkit-FactCheck/blob/407c772e65d1f8dd0e51b29193900ead161fbdc9/docs/FACT_CHECKER.md)
- Example report: [github.com/Wrenik/Jev-toolkit-FactCheck/blob/407c772e65d1f8dd0e51b29193900ead161fbdc9/docs/example_report.html](https://github.com/Wrenik/Jev-toolkit-FactCheck/blob/407c772e65d1f8dd0e51b29193900ead161fbdc9/docs/example_report.html)
- Claude prompt: [github.com/Wrenik/Jev-toolkit-FactCheck/blob/407c772e65d1f8dd0e51b29193900ead161fbdc9/docs/CLAUDE_PROMPT.md](https://github.com/Wrenik/Jev-toolkit-FactCheck/blob/407c772e65d1f8dd0e51b29193900ead161fbdc9/docs/CLAUDE_PROMPT.md)

## Limits and data handling

With the judge on, the claim, the quote and a bounded window of the matched passage go to TypeSafe; the README says where TypeSafe processes data is not verified. The offline demo uses a word-overlap stand-in, not Jev. The author calls it an experimental learning project.

## Review and maintenance

Reviewed **2026-12-13** (Europe/Sofia) at [commit 407c772e65d1](https://github.com/Wrenik/Jev-toolkit-FactCheck/tree/407c772e65d1f8dd0e51b29193900ead161fbdc9). Inspected the README, LICENSE and `src/jev_factcheck/judging.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
