# Multi-agent research assistant

[All projects](../README.md) · [Search and retrieval](README.md#search-and-retrieval)

LangGraph research assistant whose parallel researchers draft a cited report, with TypeSafe Jev checking sources and answers before a person approves delivery.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Kushagra077/multi-agent-research-assistant) |
| Maintainer | [Kushagra077](https://github.com/Kushagra077). Independently curated. |
| Format | Python application (LangGraph, FastAPI, Streamlit) |
| Requirements | Python 3.14 and uv; GROQ_API_KEY, TAVILY_API_KEY and TYPESAFE_API_KEY for a live run; optional GEMINI_API_KEY. |
| License | [MIT](https://github.com/Kushagra077/multi-agent-research-assistant/blob/a37f0014a43f98c9db7596b947678cbf466edde2/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [src/research_assistant/decisions/jev.py](https://github.com/Kushagra077/multi-agent-research-assistant/blob/a37f0014a43f98c9db7596b947678cbf466edde2/src/research_assistant/decisions/jev.py) at the pinned commit. |

## When to use

- You want a reference implementation of durable research workflows with human approval.
- You want to see different fallback policies for decision-model outages.

## How it works

A language model splits a question into subtasks and researchers search the web. Jev scores each source, checks whether each answer addresses its subtask, chooses retry or escalation within a fixed retry limit, and judges whether the draft is ready. The run checkpoints to SQLite and pauses for a person to approve, reject with feedback or replace the report. Integration evidence: [src/research_assistant/decisions/jev.py](https://github.com/Kushagra077/multi-agent-research-assistant/blob/a37f0014a43f98c9db7596b947678cbf466edde2/src/research_assistant/decisions/jev.py) at the pinned commit.

## Get started

Offline tests with faked models and search:

```sh
uv sync
uv run pytest
```

For a live run, copy .env.example to .env and fill in the keys, then start the API and review page in separate terminals. Live runs use the configured providers and may incur charges.

```sh
uv run uvicorn research_assistant.api:app
uv run streamlit run src/research_assistant/review_ui.py
```

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/Kushagra077/multi-agent-research-assistant/blob/a37f0014a43f98c9db7596b947678cbf466edde2/README.md)
- docs/DESIGN.md: [docs/DESIGN.md](https://github.com/Kushagra077/multi-agent-research-assistant/blob/a37f0014a43f98c9db7596b947678cbf466edde2/docs/DESIGN.md)
- Jev integration: [src/research_assistant/decisions/jev.py](https://github.com/Kushagra077/multi-agent-research-assistant/blob/a37f0014a43f98c9db7596b947678cbf466edde2/src/research_assistant/decisions/jev.py)

## Limits and data handling

Jev is pinned to jev-1.13.0, which TypeSafe has marked for upcoming deprecation. Jev does not verify claims against sources. If Jev is unavailable, the run continues with flagged defaults and escalates weak subtasks. The command-line entry point has no review gate. The API has no login; keep it local. Questions, web pages and drafts go to the configured providers.

## Review and maintenance

Reviewed **2026-12-29** (Europe/Sofia) at [commit a37f0014a43f](https://github.com/Kushagra077/multi-agent-research-assistant/tree/a37f0014a43f98c9db7596b947678cbf466edde2). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
