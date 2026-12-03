# javafest by Ranganath S (three Scala 3 examples of System One decisions with Jev or local Kev, and a System Two comparison)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Scala 3 / ZIO examples built on James Ward's zio-decisions library: support-ticket triage with typed questions and a routing decision, PDF triage where the text is extracted locally with PDFBox before the questions are asked, and a side-by-side benchmark of a System One model against llama3.2 through Ollama. The same code runs against hosted Jev or the open Kev model on your laptop.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Ranganaths/javafest) |
| Maintainer | [Ranganath S (Ranganaths)](https://github.com/Ranganaths). Independently curated. |
| Format | Scala 3 (sbt) examples |
| Requirements | JDK and sbt; a TypeSafe API key for Jev, or a local Kev server (free) via `run-local.sh`; Ollama for the comparison. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/main/scala/support/TicketRouter.scala`](https://github.com/Ranganaths/javafest/blob/af62d6cd3fd9c9fc3871513efc069fd93d8ae585/src/main/scala/support/TicketRouter.scala) at the pinned commit. |

## When to use

- JVM and Scala developers who want runnable typed-decision examples to copy.
- Mismatch: a library; these are conference-style examples on top of zio-decisions.

## How it works

`src/main/scala/support/TicketRouter.scala` declares the ticket questions with zio-decisions and calls the `TypeSafe` backend (`https://api.typesafe.ai`, `jev-latest`) or a local System One endpoint chosen by `DECISION_ENDPOINT`. Integration evidence: [`src/main/scala/support/TicketRouter.scala`](https://github.com/Ranganaths/javafest/blob/af62d6cd3fd9c9fc3871513efc069fd93d8ae585/src/main/scala/support/TicketRouter.scala).

## Get started

Start local Kev and run the ticket example, or point the endpoint at TypeSafe.

```sh
git clone https://github.com/Ranganaths/javafest && cd javafest
./run-local.sh   # local Kev + ticket example
# hosted Jev: set DECISION_ENDPOINT=https://api.typesafe.ai, DECISION_API_KEY and DECISION_MODEL=jev-latest; see RUNNING.md
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Run guide: [github.com/Ranganaths/javafest/blob/main/RUNNING.md](https://github.com/Ranganaths/javafest/blob/main/RUNNING.md)
- zio-decisions library: [github.com/jamesward/zio-decisions](https://github.com/jamesward/zio-decisions)

## Limits and data handling

With Jev selected, ticket text or extracted PDF text goes to TypeSafe; with Kev everything stays local. Tests use a fake System One server. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit af62d6cd3fd9](https://github.com/Ranganaths/javafest/tree/af62d6cd3fd9c9fc3871513efc069fd93d8ae585). Inspected the README, licence status (no licence file) and `src/main/scala/support/TicketRouter.scala` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
