# Benchmark: LLM vs Decision Engine by Brian Dombrowski (phishing detection on 182 public emails: Jev against Gemini Flash-Lite and other decision engines)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

A Bun/TypeScript benchmark that runs the same 182 public sample emails through a generative LLM baseline (Gemini Flash-Lite), Jev, Google's decision engine and OpenAI Decisions, and reports accuracy, latency and cost across three prompt trials. The author finds Jev fastest, cheapest and most accurate here, but notes the one-email gap over the LLM is not statistically meaningful.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/bdombro/benchmark-llm-decision-engine-jev) |
| Maintainer | [Brian Dombrowski (bdombro)](https://github.com/bdombro). Independently curated. |
| Format | TypeScript (Bun) benchmark harness + run data |
| Requirements | Bun; API keys for each engine you want to run live. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/providers/provider-jev.ts`](https://github.com/bdombro/benchmark-llm-decision-engine-jev/blob/f76c5e351aa27b043d3056197504d0cf144108fc/src/providers/provider-jev.ts) at the pinned commit. |

## When to use

- Teams choosing between an LLM and a decision model for a moderation-style yes/no gate.
- Mismatch: a production phishing filter; the sample lacks common legitimate mail.

## How it works

`src/providers/provider-jev.ts` posts each email with closed phishing questions to `https://api.typesafe.ai/v1/systemone` (`jev-1.14.0`); run configs and results live in `runs/trial1`–`trial3`. Integration evidence: [`src/providers/provider-jev.ts`](https://github.com/bdombro/benchmark-llm-decision-engine-jev/blob/f76c5e351aa27b043d3056197504d0cf144108fc/src/providers/provider-jev.ts).

## Get started

Install, prepare fixtures and run the benchmark or the saved trials.

```sh
git clone https://github.com/bdombro/benchmark-llm-decision-engine-jev && cd benchmark-llm-decision-engine-jev
bun install
bun run fixtures:prepare
bun run benchmark   # needs engine keys
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Trial 1 results: [github.com/bdombro/benchmark-llm-decision-engine-jev/tree/f76c5e351aa27b043d3056197504d0cf144108fc/runs/trial1](https://github.com/bdombro/benchmark-llm-decision-engine-jev/tree/f76c5e351aa27b043d3056197504d0cf144108fc/runs/trial1)

## Limits and data handling

Emails go to each provider under test. Results are the author's own on a small public sample. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-05** (Europe/Sofia) at [commit f76c5e351aa2](https://github.com/bdombro/benchmark-llm-decision-engine-jev/tree/f76c5e351aa27b043d3056197504d0cf144108fc). Inspected the README, licence status (no licence file) and `src/providers/provider-jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
