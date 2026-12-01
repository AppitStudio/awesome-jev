# Jev Router for Spring AI by Shabbir Dawoodi (Spring Boot demo where Jev picks local, fast or frontier LLM per prompt, after a local secret check)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Spring Boot and Spring AI demo. A local SecretGuard sends prompts with known secret patterns straight to a local Ollama model; every other prompt goes to Jev, which answers four typed questions in one call (tier, difficulty, sensitivity, task). A plain-Java policy turns that into a tier: local Qwen, Claude Haiku or Claude Opus. When Jev is unsure, the cheaper tier answers, Jev verifies the answer, and a weak answer is escalated one tier. A web UI shows each routing card, cost against an all-frontier baseline, and a race of Jev against a local LLM doing the routing.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/shabbirdwd53/jev-router) |
| Maintainer | Shabbir Dawoodi ([shabbirdwd53](https://github.com/shabbirdwd53)). Independently curated. |
| Format | Java Spring Boot app (Maven) |
| Requirements | Java with Maven wrapper; Ollama for the local tier; TypeSafe and Anthropic API keys for routing and cloud tiers. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/main/java/com/dailycodebuffer/router/jev/JevClient.java`](https://github.com/shabbirdwd53/jev-router/blob/39839a0820d186f45305add36d1a574b1f4bb610/src/main/java/com/dailycodebuffer/router/jev/JevClient.java) at the pinned commit. |

## When to use

- Java teams who want a worked Spring AI example of decision-model routing with privacy locks.
- Mismatch: complete secret detection; SecretGuard only catches patterns it knows.

## How it works

`JevClient.java` posts route and verify questions to `/v1/systemone` on `https://api.typesafe.ai` (default `jev-latest`, configurable in `application.yml`); `route/RoutePolicy.java` applies the tier rules. Integration evidence: [`src/main/java/com/dailycodebuffer/router/jev/JevClient.java`](https://github.com/shabbirdwd53/jev-router/blob/39839a0820d186f45305add36d1a574b1f4bb610/src/main/java/com/dailycodebuffer/router/jev/JevClient.java).

## Get started

Build, set the keys, run, and open localhost:8086.

```sh
git clone https://github.com/shabbirdwd53/jev-router && cd jev-router
./mvnw package -DskipTests
TYPESAFE_API_KEY=... ANTHROPIC_API_KEY=... java -jar target/jev-router-1.0.0.jar
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Routing race and 20-prompt live run (README): [github.com/shabbirdwd53/jev-router#run](https://github.com/shabbirdwd53/jev-router#run)

## Limits and data handling

Prompts without a matched secret go to TypeSafe, and cloud tiers go to Anthropic. Model names and prices are the demo's own settings. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-01** (Europe/Sofia) at [commit 39839a0820d1](https://github.com/shabbirdwd53/jev-router/tree/39839a0820d186f45305add36d1a574b1f4bb610). Inspected the README, licence status (no licence file) and `src/main/java/com/dailycodebuffer/router/jev/JevClient.java` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
