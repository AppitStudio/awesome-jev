# decision-model-router

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Spring Boot 4.2.0 starter wrapping AgentScope Java 2.0.5's `JevClient` for configuration-driven multi-provider and model-alias Jev decision routing.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Loongmain/decision-model-router) |
| Maintainer | [Loongmain](https://github.com/Loongmain). Independently curated. |
| Format | Java Spring Boot starter (`io.github.loongmain.modelrouter.decision`, Apache-2.0) |
| Requirements | Java, Spring Boot 4.2.0, AgentScope Java 2.0.5 (`agentscope-extensions-jev`), and `TYPESAFE_API_KEY` (or `JEV_API_KEY`). |
| License | [Apache-2.0](https://github.com/Loongmain/decision-model-router/blob/f02547f7361a138df2c5bab6ad4b5a482954c5c8/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/main/java/io/github/loongmain/modelrouter/decision/JevClientFactory.java`](https://github.com/Loongmain/decision-model-router/blob/f02547f7361a138df2c5bab6ad4b5a482954c5c8/src/main/java/io/github/loongmain/modelrouter/decision/JevClientFactory.java) at the pinned commit. |

## When to use

- Injecting and resolving configured AgentScope `JevClient` instances by provider key and model alias in a Spring Boot 4 Java service.
- Switching between TypeSafe directly (`https://api.typesafe.ai`) and System One–compatible gateways like OpenRouter via YAML properties.

## How it works

`DecisionRouterAutoConfiguration` and `JevClientFactory` read `model-router.decision.*` properties (defaulting to `https://api.typesafe.ai`, `jev-latest`, and `TYPESAFE_API_KEY` / `JEV_API_KEY`) and return AgentScope Java's official `JevClient` without reimplementing the HTTP protocol. OpenRouter's `/api/v1/systemone` endpoint is supported by overriding `base-url` and `api-key`. Integration evidence: [`src/main/java/io/github/loongmain/modelrouter/decision/JevClientFactory.java`](https://github.com/Loongmain/decision-model-router/blob/f02547f7361a138df2c5bab6ad4b5a482954c5c8/src/main/java/io/github/loongmain/modelrouter/decision/JevClientFactory.java).

## Get started

Add the `io.github.loongmain` snapshot repository and starter dependency from `README.md`, then configure `model-router.decision.*` in `application.yml`.

```sh
git clone https://github.com/Loongmain/decision-model-router.git
cd decision-model-router
# Configure model-router.decision.* and TYPESAFE_API_KEY per README.md
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Repository README (Chinese): [github.com/Loongmain/decision-model-router/blob/f02547f7361a138df2c5bab6ad4b5a482954c5c8/README.md](https://github.com/Loongmain/decision-model-router/blob/f02547f7361a138df2c5bab6ad4b5a482954c5c8/README.md)
- JevClientFactory source: [github.com/Loongmain/decision-model-router/blob/f02547f7361a138df2c5bab6ad4b5a482954c5c8/src/main/java/io/github/loongmain/modelrouter/decision/JevClientFactory.java](https://github.com/Loongmain/decision-model-router/blob/f02547f7361a138df2c5bab6ad4b5a482954c5c8/src/main/java/io/github/loongmain/modelrouter/decision/JevClientFactory.java)

## Limits and data handling

Currently at `0.1.0-SNAPSHOT` and documentation is in Chinese. Wraps AgentScope Java 2.0.5 `JevClient` and does not include OpenAI Decisions beta extensions. Not built with Maven or run live on the review host.

## Review and maintenance

Reviewed **2026-12-18** (Europe/Sofia) at [commit f02547f7361a](https://github.com/Loongmain/decision-model-router/tree/f02547f7361a138df2c5bab6ad4b5a482954c5c8). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
