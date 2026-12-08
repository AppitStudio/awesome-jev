# jev-resilience by Vicente Damasceno (a Spring WebFlux starter where a decision model such as Jev spots HTTP 200 responses that are really failures)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

A Spring Boot 3 starter for Java 17+ and WebFlux. An annotated service screens each successful response body with one typed yes/no question (is this a silent failure?), and a verdict above the threshold becomes a `SemanticFailureException` that the caller can map to a 503 and Resilience4j can count toward opening a circuit breaker. Jev is one of twelve selectable providers (others include OpenAI Decisions, Cloudflare Clef, Perplexity, Liquid, Ollama, a custom HTTP endpoint, a local heuristic and a mock); the default in the example config is the local heuristic.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Vicente-MD/jev-resilience) |
| Maintainer | [Vicente Damasceno](https://github.com/Vicente-MD). Independently curated. |
| Format | Java library (Spring Boot starter, Maven/JitPack) |
| Requirements | Java 17+, Spring Boot 3 with WebFlux, and for Jev a TypeSafe key (`JEV_API_KEY` or `TYPESAFE_API_KEY`) with `resilience.semantic.provider=jev`; OpenRouter (`typesafe/jev-1.14`) is a separate provider option. JitPack serves `0.2.0` once its tag exists; until then install from a checkout. |
| License | [MIT](https://github.com/Vicente-MD/jev-resilience/blob/154ecc1ee456aab7320d45ed403722a0da8a4625/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/main/java/ai/jev/resilience/provider/SystemOneDetector.java`](https://github.com/Vicente-MD/jev-resilience/blob/154ecc1ee456aab7320d45ed403722a0da8a4625/src/main/java/ai/jev/resilience/provider/SystemOneDetector.java) at the pinned commit. |

## When to use

- Spring WebFlux services calling APIs that return `200 OK` with error bodies, where a circuit breaker should count those as failures.
- Mismatch: blocking Spring MVC apps, or teams that cannot send response bodies to a hosted model.

## How it works

`SystemOneDetector.java` posts the response body and a single Noul question to `/v1/systemone` (base URL `https://api.typesafe.ai`, model `jev-latest` by default, set in `JevResilienceProperties.java`) and compares the yes probability with `resilience.semantic.threshold` (0.85 in the example). `fail-open` and a payload-size cap control what happens when the provider is unavailable or the body is too large. Integration evidence: [`src/main/java/ai/jev/resilience/provider/SystemOneDetector.java`](https://github.com/Vicente-MD/jev-resilience/blob/154ecc1ee456aab7320d45ed403722a0da8a4625/src/main/java/ai/jev/resilience/provider/SystemOneDetector.java).

## Get started

Build the starter and run the bundled payment demo (local heuristic, no key), then switch the provider to Jev.

```sh
./mvnw install
./mvnw -f examples/payment-service/pom.xml spring-boot:run
# with Jev
export TYPESAFE_API_KEY=...
./mvnw -f examples/payment-service/pom.xml spring-boot:run -Dspring-boot.run.arguments=--resilience.semantic.provider=jev
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Payment demo: [github.com/Vicente-MD/jev-resilience/tree/154ecc1ee456aab7320d45ed403722a0da8a4625/examples/payment-service](https://github.com/Vicente-MD/jev-resilience/tree/154ecc1ee456aab7320d45ed403722a0da8a4625/examples/payment-service)
- Example config: [github.com/Vicente-MD/jev-resilience/blob/154ecc1ee456aab7320d45ed403722a0da8a4625/src/main/resources/application-example.yml](https://github.com/Vicente-MD/jev-resilience/blob/154ecc1ee456aab7320d45ed403722a0da8a4625/src/main/resources/application-example.yml)
- Changelog: [github.com/Vicente-MD/jev-resilience/blob/154ecc1ee456aab7320d45ed403722a0da8a4625/CHANGELOG.md](https://github.com/Vicente-MD/jev-resilience/blob/154ecc1ee456aab7320d45ed403722a0da8a4625/CHANGELOG.md)

## Limits and data handling

With a remote provider the screened response body (up to the configured size cap) is sent to that provider; `include-payload-in-exception` is off by default. Probabilities are not calibrated the same way across providers, and the threshold should be tuned per provider. Spring Boot 4 support needs the Jackson 2 compatibility module.

## Review and maintenance

Reviewed **2026-12-09** (Europe/Sofia) at [commit 154ecc1ee456](https://github.com/Vicente-MD/jev-resilience/tree/154ecc1ee456aab7320d45ed403722a0da8a4625). Inspected the README, LICENSE and `src/main/java/ai/jev/resilience/provider/SystemOneDetector.java` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
