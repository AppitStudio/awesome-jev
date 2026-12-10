# Automated research assistant by Robin Hu (a goal-driven research agent where Jev judges passage relevance and source quality and an external verifier decides when the question is answered)

[All projects](../README.md) · [Search and retrieval](README.md#search-and-retrieval)

A Python research agent, written up as an engineering report, that turns a topic into 3 to 5 sub-questions, searches (Parallel, then Tavily, then DuckDuckGo), fetches pages, and uses Jev in one call per page to judge relevance and source quality before a generator extracts facts and a synthesizer writes a cited report. An external verifier, not the searching agent, checks after every round whether the goal is met; the loop stops at three rounds, repeated gaps or a fetch budget. The author's single evaluation run: 10 of 15 FRAMES questions correct, citation faithfulness 0.93 (FRAMES) and 0.97 (six open topics), about $0.01 and 54 s per FRAMES question. Traces and results are in the repo.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/xhu703981/automated-research-assistant) |
| Maintainer | [Robin Hu (xhu703981)](https://github.com/xhu703981). Independently curated. |
| Format | Python (no agent framework) |
| Requirements | Python 3.13 and pip packages listed in the README; `OPENROUTER_API_KEY` (Jev via OpenRouter decisions, DeepSeek and Gemini for generation) and `PARALLEL_API_KEY` (Tavily optional). Offline tests need no keys. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`ara/llm.py`](https://github.com/xhu703981/automated-research-assistant/blob/65d2c2b26b8352dfdb3a0beec4cb9c0f09c77f2f/ara/llm.py) at the pinned commit. |

## When to use

- Studying how to split judging (Jev) from generation in a cited-research agent, with real traces and costs.
- Mismatch: a maintained product; it reads as a project report with one evaluation run.

## How it works

`ara/llm.py` (`jev()`) posts `state` and questions to `https://openrouter.ai/api/alpha/decisions` with model `~typesafe/jev-latest` (`ara/config.py`); `ara/filtering.py` drops pages below the relevance threshold and logs the reason. Integration evidence: [`ara/llm.py`](https://github.com/xhu703981/automated-research-assistant/blob/65d2c2b26b8352dfdb3a0beec4cb9c0f09c77f2f/ara/llm.py).

## Get started

Create a virtualenv, install the listed packages, run the offline tests, then set keys and run a topic.

```sh
git clone https://github.com/xhu703981/automated-research-assistant && cd automated-research-assistant
python3 -m venv .venv && . .venv/bin/activate
pip install requests httpx trafilatura readability-lxml beautifulsoup4 lxml_html_clean pypdf pydantic fastembed numpy ddgs pytest
python -m pytest -q
export OPENROUTER_API_KEY=... PARALLEL_API_KEY=...
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Sample trace: [github.com/xhu703981/automated-research-assistant/blob/65d2c2b26b8352dfdb3a0beec4cb9c0f09c77f2f/examples/sample_trace.jsonl](https://github.com/xhu703981/automated-research-assistant/blob/65d2c2b26b8352dfdb3a0beec4cb9c0f09c77f2f/examples/sample_trace.jsonl)
- Results: [github.com/xhu703981/automated-research-assistant/tree/65d2c2b26b8352dfdb3a0beec4cb9c0f09c77f2f/results](https://github.com/xhu703981/automated-research-assistant/tree/65d2c2b26b8352dfdb3a0beec4cb9c0f09c77f2f/results)
- Evaluation scripts: [github.com/xhu703981/automated-research-assistant/tree/65d2c2b26b8352dfdb3a0beec4cb9c0f09c77f2f/eval](https://github.com/xhu703981/automated-research-assistant/tree/65d2c2b26b8352dfdb3a0beec4cb9c0f09c77f2f/eval)

## Limits and data handling

Search queries and fetched page text go to search providers and OpenRouter. Evaluation is the author's single run on 21 items. No licence file at the reviewed commit, so treat it as source available. Single public commit (2026-12-10).

## Review and maintenance

Reviewed **2026-12-11** (Europe/Sofia) at [commit 65d2c2b26b83](https://github.com/xhu703981/automated-research-assistant/tree/65d2c2b26b8352dfdb3a0beec4cb9c0f09c77f2f). Inspected the README, the repository root (no licence file) and `ara/llm.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
