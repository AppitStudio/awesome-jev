# JevHarnessLayer by Amr-Shams (Spring AI advisor where one Jev call picks the context, tools, model tier and instructions for each turn)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

A Java 21 decision layer beside Spring AI 2.1: before each chat turn, one batched Jev call decides which context items to show in full or summary, which tools to disclose, which model tier to use and which conditional instructions apply, while a policy validator and an execution-time guard keep tool calls inside the user's permissions. Includes OpenTelemetry spans, a JSONL decision ledger and an A/B/C benchmark runner.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Amr-Shams/JevHarnessLayer) |
| Maintainer | [Amr-Shams](https://github.com/Amr-Shams). Independently curated. |
| Format | Java 21 Maven modules (core, Spring AI adapter, benchmark) |
| Requirements | JDK 21 and Maven; Spring AI 2.1 with `spring-ai-starter-model-systemone` and a SystemOne (TypeSafe) API key for live use. Tests run offline with a keyword stub. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`decision-spring-ai/src/main/java/com/jevharness/spring/SpringAiJevDecisionAdapter.java`](https://github.com/Amr-Shams/JevHarnessLayer/blob/5538ee17320c9d96d2c56da7936682f0b671ddbd/decision-spring-ai/src/main/java/com/jevharness/spring/SpringAiJevDecisionAdapter.java) at the pinned commit. |

## When to use

- Spring AI agents that want a cheap pre-turn decision about tools, context and model tier, with permissions enforced in code rather than in the prompt.
- Mismatch: non-Spring stacks, or production use without your own evaluation; this is a 0.1.0 project created on 2026-12-12.

## How it works

`SpringAiJevDecisionAdapter` wraps Spring AI's `DecisionModel` (default `jev-1.13.0`) as a `DecisionProvider`; `DecisionRoutingAdvisor` plugs into `ChatClient`, sends the batched questions, validates the answers with `PolicyValidator` and `BudgetedSelector`, and keeps prompt-prefix caching intact. `AuthorizedToolExecutionGuard` wraps `ToolCallingManager` so an unauthorised tool call is blocked before it runs. Integration evidence: [`decision-spring-ai/src/main/java/com/jevharness/spring/SpringAiJevDecisionAdapter.java`](https://github.com/Amr-Shams/JevHarnessLayer/blob/5538ee17320c9d96d2c56da7936682f0b671ddbd/decision-spring-ai/src/main/java/com/jevharness/spring/SpringAiJevDecisionAdapter.java).

## Get started

Build and test offline, then add the adapter to a Spring AI app (the README shows `mvn install` or JitPack).

```sh
git clone https://github.com/Amr-Shams/JevHarnessLayer.git && cd JevHarnessLayer
mvn test        # offline, keyword stub provider
mvn install     # then depend on com.jevharness:decision-spring-ai:0.1.0
cp .env.example .env   # SYSTEMONE_API_KEY (and DEEPSEEK_API_KEY) for the live benchmark
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Usage examples (offline test): [github.com/Amr-Shams/JevHarnessLayer/blob/5538ee17320c9d96d2c56da7936682f0b671ddbd/decision-spring-ai/src/test/java/com/jevharness/spring/UsageExampleTest.java](https://github.com/Amr-Shams/JevHarnessLayer/blob/5538ee17320c9d96d2c56da7936682f0b671ddbd/decision-spring-ai/src/test/java/com/jevharness/spring/UsageExampleTest.java)
- Advisor: [github.com/Amr-Shams/JevHarnessLayer/blob/5538ee17320c9d96d2c56da7936682f0b671ddbd/decision-spring-ai/src/main/java/com/jevharness/spring/DecisionRoutingAdvisor.java](https://github.com/Amr-Shams/JevHarnessLayer/blob/5538ee17320c9d96d2c56da7936682f0b671ddbd/decision-spring-ai/src/main/java/com/jevharness/spring/DecisionRoutingAdvisor.java)
- Benchmark runner: [github.com/Amr-Shams/JevHarnessLayer/blob/5538ee17320c9d96d2c56da7936682f0b671ddbd/decision-benchmark/src/main/java/com/jevharness/benchmark/runner/BenchmarkRunner.java](https://github.com/Amr-Shams/JevHarnessLayer/blob/5538ee17320c9d96d2c56da7936682f0b671ddbd/decision-benchmark/src/main/java/com/jevharness/benchmark/runner/BenchmarkRunner.java)

## Limits and data handling

No licence file on the reviewed commit (all rights reserved by default; reuse terms unclear). Turn summaries, tool specs and context descriptions go to TypeSafe through Spring AI. The live benchmark also calls DeepSeek. Benchmark claims are the author's and were not reproduced here.

## Review and maintenance

Reviewed **2026-12-13** (Europe/Sofia) at [commit 5538ee17320c](https://github.com/Amr-Shams/JevHarnessLayer/tree/5538ee17320c9d96d2c56da7936682f0b671ddbd). Inspected the README, the repository root (no licence file) and `decision-spring-ai/src/main/java/com/jevharness/spring/SpringAiJevDecisionAdapter.java` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
