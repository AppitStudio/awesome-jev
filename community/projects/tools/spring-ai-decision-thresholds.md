# Spring AI Decision Thresholds

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Reproducible study of how a Jev model update shifts a tuned Spring AI decision threshold on 200 labeled Spring Boot issues.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/lukas-grigis/spring-ai-decision-thresholds) |
| Maintainer | [lukas-grigis](https://github.com/lukas-grigis). Independently curated. |
| Format | Java 25 / Spring AI benchmark and write-up (MIT) |
| Requirements | Java 25, Spring Boot 4.2 / Spring AI 2.1, Python 3.14 for analysis, and `TYPESAFE_API_KEY` for live re-runs. |
| License | [MIT](https://github.com/lukas-grigis/spring-ai-decision-thresholds/blob/4b8bb1af1fb83896173c7ee0ffd943d8828466b9/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/main/java/dev/lukasgrigis/blog/decision/BugGate.java`](https://github.com/lukas-grigis/spring-ai-decision-thresholds/blob/4b8bb1af1fb83896173c7ee0ffd943d8828466b9/src/main/java/dev/lukasgrigis/blog/decision/BugGate.java) at the pinned commit. |

## When to use

- You tune a confidence threshold on a Jev decision and want to see what a model-version change does to it.
- You want a Spring AI `DecisionModel` example with Jev 1.14 and 1.16 plus a local Ollama baseline.

## How it works

A Spring Boot app asks "is this a bug in Spring Boot?" for 200 closed issues through Spring AI's `DecisionModel` (`BugGate.java`), against `jev-1.14.0`, `jev-1.16.0` and a local model; `analyse.py` compares threshold behavior. Integration evidence: [`src/main/java/dev/lukasgrigis/blog/decision/BugGate.java`](https://github.com/lukas-grigis/spring-ai-decision-thresholds/blob/4b8bb1af1fb83896173c7ee0ffd943d8828466b9/src/main/java/dev/lukasgrigis/blog/decision/BugGate.java).

## Get started

Clone the repository and build with Maven/mise; the live re-run needs a TypeSafe key.

```sh
git clone https://github.com/lukas-grigis/spring-ai-decision-thresholds.git
cd spring-ai-decision-thresholds
# see README: mise run jev needs TYPESAFE_API_KEY
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/lukas-grigis/spring-ai-decision-thresholds/blob/4b8bb1af1fb83896173c7ee0ffd943d8828466b9/src/main/java/dev/lukasgrigis/blog/decision/BugGate.java](https://github.com/lukas-grigis/spring-ai-decision-thresholds/blob/4b8bb1af1fb83896173c7ee0ffd943d8828466b9/src/main/java/dev/lukasgrigis/blog/decision/BugGate.java)
- Project README: [github.com/lukas-grigis/spring-ai-decision-thresholds/blob/4b8bb1af1fb83896173c7ee0ffd943d8828466b9/README.md](https://github.com/lukas-grigis/spring-ai-decision-thresholds/blob/4b8bb1af1fb83896173c7ee0ffd943d8828466b9/README.md)

## Limits and data handling

A single-dataset study by the author; results were not independently reproduced here. Re-running against Jev makes about 1,200 billed calls.

## Review and maintenance

Reviewed **2026-12-20** (Europe/Sofia) at [commit 4b8bb1af1fb8](https://github.com/lukas-grigis/spring-ai-decision-thresholds/tree/4b8bb1af1fb83896173c7ee0ffd943d8828466b9). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
