# Aldertrace by rustybladerunner (a replayable study of when Jev can safely let a coding agent skip a prerequisite, with honest cost accounting)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Research code and saved results asking whether a small routing model can save an agent work without letting it skip something it still needs to do. It compares reading everything, fixed rules, local scoring, Jev and a chat model; the model only recommends, and code checks the evidence before a skip is allowed. On 80 synthetic held-out cases Jev allowed 34 of 40 eligible skips (rules and chat: 20) with no prohibited skips, but routing cost more input tokens than the reading it avoided. The companion jev-skills repo packages the agent workflows and a business review of the results.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/rustybladerunner/aldertrace) |
| Maintainer | [rustybladerunner (Zachary)](https://github.com/rustybladerunner). Independently curated. |
| Format | Python research code (standard library for the offline checks) + saved experiment results |
| Requirements | Python 3.11+; the offline demo and tests need no key; full replay currently requires Windows; live runs need a TypeSafe or OpenRouter key. |
| License | [MIT](https://github.com/rustybladerunner/aldertrace/blob/2076cc56d67eee0b2c6432093b9630f04d9829a4/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`study-execution/adapters.py`](https://github.com/rustybladerunner/aldertrace/blob/2076cc56d67eee0b2c6432093b9630f04d9829a4/study-execution/adapters.py) at the pinned commit. |

## When to use

- Builders of agent harnesses who want evidence on whether decision-model routing actually saves work, including where it does not.
- Mismatch: a production router; the authors say results are small, synthetic and provisionally labelled.

## How it works

`study-execution/adapters.py` defines the Jev adapters (`jev-1.13.0` at `https://api.typesafe.ai/v1/systemone`, or `typesafe/jev-1.13` via OpenRouter) used in the live study; the runner checks every recommended skip against evidence before allowing it. Integration evidence: [`study-execution/adapters.py`](https://github.com/rustybladerunner/aldertrace/blob/2076cc56d67eee0b2c6432093b9630f04d9829a4/study-execution/adapters.py).

## Get started

Run the offline demo, tests and hash check; open the saved comparison page.

```sh
git clone https://github.com/rustybladerunner/aldertrace.git && cd aldertrace
python -B skills/examples/demo.py
python -B experiments/v002/reproduce.py --hashes-only
python -B -m unittest discover -s tests
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- v002 report: [github.com/rustybladerunner/aldertrace/blob/2076cc56d67eee0b2c6432093b9630f04d9829a4/experiments/v002/REPORT.md](https://github.com/rustybladerunner/aldertrace/blob/2076cc56d67eee0b2c6432093b9630f04d9829a4/experiments/v002/REPORT.md)
- Jev skills and business review: [github.com/rustybladerunner/jev-skills](https://github.com/rustybladerunner/jev-skills)
- Project page: [impossibletask.dev](https://impossibletask.dev)

## Limits and data handling

Experimental; zero prohibited skips applies only to these synthetic cases, labels were agent-written with incomplete human review, and lower cost for complete tasks is not shown.

## Review and maintenance

Reviewed **2026-12-06** (Europe/Sofia) at [commit 2076cc56d67e](https://github.com/rustybladerunner/aldertrace/tree/2076cc56d67eee0b2c6432093b9630f04d9829a4). Inspected the README, LICENSE and `study-execution/adapters.py` at the pinned commit, plus the companion rustybladerunner/jev-skills README; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
