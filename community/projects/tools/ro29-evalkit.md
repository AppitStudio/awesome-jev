# evalkit by rohit jain (a Go evaluation engine for APIs, UIs and prompts with a Jev semantic grader beside exact rules and LLM judges)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A single static Go binary that runs six reusable eval stages (define, run, capture evidence, normalise, grade, gate) for backend APIs, UI components, prompts and custom services, with a JSON-RPC plugin protocol and SDKs for Go, Node.js, React, Angular, Rust, PHP, vanilla JS and Python. Grading mixes 21 exact rule types with a Jev grader for free-text answers that can be worded many ways, plus optional LLM judges. Results gate CI with pass@k and pass^k statistics, and a browser workbench lets you step through the stages and Jev uncertainty bands.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/RO-29/evalkit) |
| Maintainer | [rohit jain (RO-29)](https://github.com/RO-29). Independently curated. |
| Format | Go CLI (single binary) with polyglot plugin SDKs |
| Requirements | Go 1.24+ to build; a TypeSafe API key only for Jev-graded checks. |
| License | [MIT](https://github.com/RO-29/evalkit/blob/2f385b1c73d357a8d1a9aaad89d770afba378b83/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`pkg/grader/jev.go`](https://github.com/RO-29/evalkit/blob/2f385b1c73d357a8d1a9aaad89d770afba378b83/pkg/grader/jev.go) at the pinned commit. |

## When to use

- Teams wanting one eval runner across API, UI and prompt tests, with a calibrated grader for free-text answers.
- Mismatch: exact checks alone; Jev is only needed for answers that can be phrased many ways.

## How it works

`pkg/grader/jev.go` posts the captured answer as state with `choice`, `noul` or `score` questions to `https://api.typesafe.ai/v1/systemone` (default `jev-latest`, key from `TYPESAFE_API_KEY`), retries 429/529 with backoff, and turns probabilities into pass, fail or uncertain against configured thresholds; `hard_gate` makes a failing safety rule block CI. Integration evidence: [`pkg/grader/jev.go`](https://github.com/RO-29/evalkit/blob/2f385b1c73d357a8d1a9aaad89d770afba378b83/pkg/grader/jev.go).

## Get started

Build the binary, then run the Node.js support-agent example, which uses Jev Choice and Noul graders.

```sh
git clone https://github.com/RO-29/evalkit.git && cd evalkit
go build -o bin/evalkit ./cmd/evalkit
export TYPESAFE_API_KEY=...
./bin/evalkit run examples/02-nodejs-support-agent/evalkit.json --out reports/support.json
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev example: [github.com/RO-29/evalkit/tree/2f385b1c73d357a8d1a9aaad89d770afba378b83/examples/02-nodejs-support-agent](https://github.com/RO-29/evalkit/tree/2f385b1c73d357a8d1a9aaad89d770afba378b83/examples/02-nodejs-support-agent)
- Browser workbench: [github.com/RO-29/evalkit/blob/2f385b1c73d357a8d1a9aaad89d770afba378b83/docs/index.html](https://github.com/RO-29/evalkit/blob/2f385b1c73d357a8d1a9aaad89d770afba378b83/docs/index.html)

## Limits and data handling

Graded answers and rubric text go to TypeSafe for Jev checks. Jev returns probabilities; the maintainer recommends pinning a dated model after calibration rather than `jev-latest`.

## Review and maintenance

Reviewed **2026-12-07** (Europe/Sofia) at [commit 2f385b1c73d3](https://github.com/RO-29/evalkit/tree/2f385b1c73d357a8d1a9aaad89d770afba378b83). Inspected the README, LICENSE and `pkg/grader/jev.go` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
