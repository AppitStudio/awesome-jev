# jev-spring-intro by Horatiu Dan (calling Jev from Java with Spring Boot's RestClient, no SDK)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Companion project for the DZone tutorial "Integrating Jev via REST With Java and Spring RestClient" (2026-12-03). A small Spring Boot 4.1 / Java 25 app with Java records that mirror the System One request and response JSON (a sealed interface with one record per answer type), a `RestClient` bean configured from `application.yaml`, a thin `JevClient` that sends a state and a map of questions in one call, and a runner that asks three code-review questions about three comments.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/horatiucd/jev-spring-intro) |
| Maintainer | [Horatiu Dan (horatiucd)](https://github.com/horatiucd). Independently curated. |
| Format | Spring Boot sample project (Java 25, Maven) |
| Requirements | Java 21+ (built on 25); Maven wrapper included; a TypeSafe API key. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/main/java/com/hcd/jevintro/jev/JevClient.java`](https://github.com/horatiucd/jev-spring-intro/blob/219b03ad94f710c2977b8755df59068e83936526/src/main/java/com/hcd/jevintro/jev/JevClient.java) at the pinned commit. |

## When to use

- Java and Spring developers who want a plain HTTP integration without an SDK.
- Mismatch: production client libraries; this is a tutorial sample.

## How it works

`JevClient.java` posts the state and questions to `https://api.typesafe.ai/v1/systemone` (model `jev-latest` in `application.yaml`) and maps the typed answers with the DTOs in `jev/dto`. Integration evidence: [`src/main/java/com/hcd/jevintro/jev/JevClient.java`](https://github.com/horatiucd/jev-spring-intro/blob/219b03ad94f710c2977b8755df59068e83936526/src/main/java/com/hcd/jevintro/jev/JevClient.java).

## Get started

Set your key and run the sample with the Maven wrapper (the repository has no README; the DZone article walks through it).

```sh
git clone https://github.com/horatiucd/jev-spring-intro && cd jev-spring-intro
export TYPESAFE_API_KEY=...   # read by application.yaml
./mvnw spring-boot:run
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Tutorial: [dzone.com/articles/typesafe-jev-java-integration](https://dzone.com/articles/typesafe-jev-java-integration)

## Limits and data handling

The sample's review comments go to TypeSafe. No README in the repository; documentation is the DZone article. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit 219b03ad94f7](https://github.com/horatiucd/jev-spring-intro/tree/219b03ad94f710c2977b8755df59068e83936526). Inspected the README, licence status (no licence file) and `src/main/java/com/hcd/jevintro/jev/JevClient.java` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
