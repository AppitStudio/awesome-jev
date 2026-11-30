# JEV merge-interference study (CIn/UFPE course project testing Jev as a classifier for semantic merge conflicts in Java; in Portuguese)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

University course project (IN0977, CIn/UFPE): Jev receives the base, left, right and merged versions of a Java merge scenario and answers interference or not, with probabilities, under three prompt styles. It scores well on a 20-case toy dataset but poorly on the real MergeDataset (F1 0.18 to 0.28, against 0.50 for a published static analysis on a different dataset), at 0.2 to 0.4 s per call. Ships the raw model responses, spreadsheets, slides and a Docker replication; README and slides are in Portuguese.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/IN0977-TAES-I/jev_merge) |
| Maintainer | Richardson Bruno da Silva Andrade and Igor de Lima ([IN0977-TAES-I](https://github.com/IN0977-TAES-I)), CIn/UFPE. Independently curated. |
| Format | TypeScript/Python/Java experiment with Docker replication |
| Requirements | Docker (Node.js 22, Python 3 and Java 17 inside); a TypeSafe API key only to make new calls. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`experimento/code/java/interference_java.ts`](https://github.com/IN0977-TAES-I/jev_merge/blob/011b7a121207dbf0e176d6efca8913e2277cb271/experimento/code/java/interference_java.ts) at the pinned commit. |

## When to use

- Researchers studying decision models for software-merge or code-analysis classification, including negative results.
- Mismatch: a merge tool; this is a frozen course experiment.

## How it works

`experimento/code/java/interference_java.ts` uses the official `@typesafe-ai/sdk` with Choice and Score questions per merge scenario; saved responses let the tables be recomputed without calls. Integration evidence: [`experimento/code/java/interference_java.ts`](https://github.com/IN0977-TAES-I/jev_merge/blob/011b7a121207dbf0e176d6efca8913e2277cb271/experimento/code/java/interference_java.ts).

## Get started

Recompute the published tables from the saved responses in the container; add your key to `.env` only to re-run the model.

```sh
git clone https://github.com/IN0977-TAES-I/jev_merge && cd jev_merge
docker compose build
docker compose run --rm replica   # tables from saved responses, no key needed
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Final slides (PDF): [github.com/IN0977-TAES-I/jev_merge/blob/main/apresentacao/apresentacao.pdf](https://github.com/IN0977-TAES-I/jev_merge/blob/main/apresentacao/apresentacao.pdf)

## Limits and data handling

Small samples; some 3SAT figures come from the slides because their raw responses are not in the repository. New runs send code from the datasets to TypeSafe. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-30** (Europe/Sofia) at [commit 011b7a121207](https://github.com/IN0977-TAES-I/jev_merge/tree/011b7a121207dbf0e176d6efca8913e2277cb271). Inspected the README, licence status (no licence file) and `experimento/code/java/interference_java.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
