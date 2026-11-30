# JEV Learning Lab by Jev Engineering (Jupyter course from typed decisions to auditable agents: 42 lessons that run offline by default)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Self-contained Jupyter course (also as an HTML edition): 42 lessons, 50 executable cells and 42 exercises with hints, from Choice, Noul and Score basics and batching through RAG, citations, moderation, prompt-injection boundaries, game agents, retries, audit receipts and replay, evaluation, drift and an incident-copilot capstone. Each lesson states the model/code boundary. It runs offline on author-written fixtures by default; live Jev calls are opt-in with a key entered at runtime and a 10-call default cap. The README says plainly that offline answers are fixtures, not Jev results.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Jev-Engineering/jev-learning-lab) |
| Maintainer | [Jev Engineering](https://github.com/Jev-Engineering) (CompleteTech LLC). Independently curated. |
| Format | Jupyter notebook + HTML edition (Python 3.10+, standard library runtime) |
| Requirements | Python 3.10+ and Jupyter; a TypeSafe API key only for opt-in live lessons. |
| License | [MIT](https://github.com/Jev-Engineering/jev-learning-lab/blob/4658fe223d9ad5df34de4341b98f05ac1ee8e4a2/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev_runtime.py`](https://github.com/Jev-Engineering/jev-learning-lab/blob/4658fe223d9ad5df34de4341b98f05ac1ee8e4a2/src/jev_runtime.py) at the pinned commit. |

## When to use

- Developers learning to design around a decision model, with exercises and an offline mode.
- Mismatch: measuring Jev quality; offline results are fixtures.

## How it works

`src/jev_runtime.py` is the course's dependency-free runtime: offline it returns fixtures, and in live mode it posts to `https://api.typesafe.ai/v1/systemone` with the key held only in kernel memory. Integration evidence: [`src/jev_runtime.py`](https://github.com/Jev-Engineering/jev-learning-lab/blob/4658fe223d9ad5df34de4341b98f05ac1ee8e4a2/src/jev_runtime.py).

## Get started

Create a virtual environment, install the notebook tools and open the course; press Enter at the key prompt to stay offline.

```sh
git clone https://github.com/Jev-Engineering/jev-learning-lab && cd jev-learning-lab
python -m venv .venv && source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyterlab JEV_Learning_Lab.ipynb
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- HTML edition: [github.com/Jev-Engineering/jev-learning-lab/blob/main/JEV_Learning_Lab.html](https://github.com/Jev-Engineering/jev-learning-lab/blob/main/JEV_Learning_Lab.html)

## Limits and data handling

Live mode sends lesson inputs to TypeSafe and may incur charges; the call cap is not a dollar cap. Simulations only (no Discord, GitHub or machine actions).

## Review and maintenance

Reviewed **2026-11-30** (Europe/Sofia) at [commit 4658fe223d9a](https://github.com/Jev-Engineering/jev-learning-lab/tree/4658fe223d9ad5df34de4341b98f05ac1ee8e4a2). Inspected the README, LICENSE and `src/jev_runtime.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
