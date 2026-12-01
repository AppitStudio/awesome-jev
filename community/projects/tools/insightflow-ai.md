# insightflow-ai by fxhxyz4 (scheduled agentic-AI news digest that compares TF-IDF, local LLMs and Jev as the category classifier)

[All projects](../README.md) · [Search and retrieval](README.md#search-and-retrieval)

RSS news digest on agentic AI: collect feeds, classify each item, then a from-scratch ReAct agent with database tools writes a periodic report. Four classifiers run under the same protocol on the same hand-labelled set: a TF-IDF baseline, Phi-4-mini and Qwen3-4B running locally, and Jev, whose Choice answer also includes an "other" class for sport and celebrity news. The daily run uses Jev when a key is set and falls back to the offline baseline otherwise. Comes with a bootstrap comparison of the classifiers, Docker Compose and a scheduler.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/fxhxyz4/insightflow-ai) |
| Maintainer | [fxhxyz4](https://github.com/fxhxyz4). Independently curated. |
| Format | Python (CLI, web UI, scheduler; Docker Compose) |
| Requirements | Python 3.12; optional TypeSafe API key; CPU for the local models. |
| License | [MIT](https://github.com/fxhxyz4/insightflow-ai/blob/c6642b4da55b81a163c2342b476d29cd75be50be/LICENSE.md) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev.py`](https://github.com/fxhxyz4/insightflow-ai/blob/c6642b4da55b81a163c2342b476d29cd75be50be/src/jev.py) at the pinned commit. |

## When to use

- Developers comparing a decision model against small local LLMs on the same classification task.
- Mismatch: a hosted news service; it is a self-run project.

## How it works

`src/jev.py` posts each news item as state with one Choice question over the categories to `{base_url}/v1/systemone`; `src/classify.py` picks Jev or the baseline. Integration evidence: [`src/jev.py`](https://github.com/fxhxyz4/insightflow-ai/blob/c6642b4da55b81a163c2342b476d29cd75be50be/src/jev.py).

## Get started

Install, optionally add your key, collect news and build the digest.

```sh
git clone https://github.com/fxhxyz4/insightflow-ai && cd insightflow-ai
uv venv --seed --python 3.12 .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # optional TYPESAFE_API_KEY
python -m src.ingest && python -m src.run_daily --no-ingest
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Classifier evaluation: [github.com/fxhxyz4/insightflow-ai/tree/main/eval](https://github.com/fxhxyz4/insightflow-ai/tree/main/eval)

## Limits and data handling

News headlines and summaries go to TypeSafe when Jev is enabled. Evaluation numbers are on the author's own labelled sample.

## Review and maintenance

Reviewed **2026-12-02** (Europe/Sofia) at [commit c6642b4da55b](https://github.com/fxhxyz4/insightflow-ai/tree/c6642b4da55b81a163c2342b476d29cd75be50be). Inspected the README, LICENSE and `src/jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
