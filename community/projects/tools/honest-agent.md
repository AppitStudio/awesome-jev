# The Honest Agent by José Coto (open-source evals for analytics agents, with Jev as an optional grader)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Eval harness for agentic analytics: it asks your real agent questions with known answers through the agent's own MCP server (Snowflake, MotherDuck or your own) and checks each answer for accuracy and provenance, that is, whether the agent's SQL read the tables it should. Answers are graded by text matching, number extraction or an LLM judge, and since v0.6.0 a decision model can be the `llm_judge` grader: Jev (`jev-1.14.0`), OpenAI's Decisions API or Gemini Decisions return the probability the answer is correct instead of a rationale. Every run is stored in DuckDB or MotherDuck and rendered as a hostable report. Alpha.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/jlcoto/the_honest_agent) |
| Maintainer | [José Coto (jlcoto)](https://github.com/jlcoto) ([@ev_honestagent](https://x.com/ev_honestagent) on X). Independently curated. |
| Format | Python CLI (uv) |
| Requirements | Python 3.11 with uv; an Anthropic or OpenAI key for the agent; a TypeSafe key to use Jev as the grader. |
| License | [MIT](https://github.com/jlcoto/the_honest_agent/blob/b1b272cc4f4dbe374fc36eb8a54e233dd43ae1d9/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/ev_honestagent/status/2128251869495722077)). |
| Jev evidence | [`cli/honest_agent/llm.py`](https://github.com/jlcoto/the_honest_agent/blob/b1b272cc4f4dbe374fc36eb8a54e233dd43ae1d9/cli/honest_agent/llm.py) at the pinned commit. |

## When to use

- Data teams shipping an analytics agent who need repeatable accuracy and provenance checks.
- Mismatch: grading free-text answers that need a written rationale; decision graders return only a probability.

## How it works

`cli/honest_agent/llm.py` routes `jev-*` grading models to `TypeSafeDecisionJudge`, built on `typesafe-sdk`, which asks Jev whether each answer is correct and records the probability against your threshold. Integration evidence: [`cli/honest_agent/llm.py`](https://github.com/jlcoto/the_honest_agent/blob/b1b272cc4f4dbe374fc36eb8a54e233dd43ae1d9/cli/honest_agent/llm.py).

## Get started

Create a project, run the bundled example, then set Jev as the `llm_judge` grader.

```sh
mkdir my-agent-evals && cd my-agent-evals
uv init --bare --python 3.11
uv add "honest-agent @ git+https://github.com/jlcoto/the_honest_agent.git@v0.6.0#subdirectory=cli"
uv run honest-agent init --example
# config: grading_model: {llm_judge: jev-1.14.0}  (needs TYPESAFE_API_KEY)
uv run honest-agent run && uv run honest-agent report
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Docs: [thehonestagent.dev/docs/](https://thehonestagent.dev/docs/)
- Example report: [thehonestagent.dev/report/](https://thehonestagent.dev/report/)

## Limits and data handling

Eval questions, the agent's answers and expected answers go to the grading provider (TypeSafe when Jev grades). Alpha software with breaking changes between versions.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit b1b272cc4f4d](https://github.com/jlcoto/the_honest_agent/tree/b1b272cc4f4dbe374fc36eb8a54e233dd43ae1d9). Inspected the README, LICENSE and `cli/honest_agent/llm.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
