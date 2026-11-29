# LLMRix Model Router by llmrix (Java multi-model router; optional Jev semantic routing picks route tags)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Java 17+/Spring Boot framework for routing and orchestrating calls across several LLM providers (OpenAI, DeepSeek, OpenRouter) with failover, quotas, semantic routing, contextual bandits and an OpenAI-compatible server. Its optional JEV semantic routing sends the request and your routing tags to Jev, which returns preferred tags and a confidence; the existing route strategy still selects the model, and the tag list is an allow-list.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/llmrix/llmrix-router) |
| Maintainer | [llmrix](https://github.com/llmrix). Independently curated. |
| Format | Java library + Spring Boot server (Maven Central) |
| Requirements | Java 17+, Maven or Gradle, provider keys; a TypeSafe API key for Jev routing. |
| License | [MIT](https://github.com/llmrix/llmrix-router/blob/76cd931cf781cfed0a60b005f0a4644017aaf6ca/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`llmrix-model-router/llmrix-model-router-integrations/src/main/java/com/llmrix/model/router/integrations/decision/TypesafeJevDecisionProvider.java`](https://github.com/llmrix/llmrix-router/blob/76cd931cf781cfed0a60b005f0a4644017aaf6ca/llmrix-model-router/llmrix-model-router-integrations/src/main/java/com/llmrix/model/router/integrations/decision/TypesafeJevDecisionProvider.java) at the pinned commit. |

## When to use

- Java teams who already route across LLM providers and want a cheap semantic tag decision.
- Mismatch: non-JVM stacks.

## How it works

`TypesafeJevDecisionProvider.java` posts the request summary and routing tags to `{JEV_BASE_URL}/v1/systemone` (default `https://api.typesafe.ai`, `jev-latest`) and maps Jev's answer to preferred route tags. Integration evidence: [`llmrix-model-router/llmrix-model-router-integrations/src/main/java/com/llmrix/model/router/integrations/decision/TypesafeJevDecisionProvider.java`](https://github.com/llmrix/llmrix-router/blob/76cd931cf781cfed0a60b005f0a4644017aaf6ca/llmrix-model-router/llmrix-model-router-integrations/src/main/java/com/llmrix/model/router/integrations/decision/TypesafeJevDecisionProvider.java).

## Get started

Add the core and integrations artifacts, then enable the `jev` decision provider in the routing config.

```sh
# Maven: com.llmrix.model:llmrix-model-router-core and llmrix-model-router-integrations
# application.yml: decision provider: jev, base-url: https://api.typesafe.ai, api-key: ${JEV_API_KEY}
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- JEV semantic routing docs: [github.com/llmrix/llmrix-router/blob/main/docs/server.md#jev-semantic-routing](https://github.com/llmrix/llmrix-router/blob/main/docs/server.md#jev-semantic-routing)

## Limits and data handling

With Jev routing on, request text is sent to TypeSafe before the chosen provider. Jev routing is optional.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 76cd931cf781](https://github.com/llmrix/llmrix-router/tree/76cd931cf781cfed0a60b005f0a4644017aaf6ca). Inspected the README, LICENSE and `llmrix-model-router/llmrix-model-router-integrations/src/main/java/com/llmrix/model/router/integrations/decision/TypesafeJevDecisionProvider.java` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
