# Fewer Calls by krtadev (an experiment asking whether Jev can fill dental insurance checklists from insurer pages so fewer phone calls are needed)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

An experiment and article on dental insurance benefit checks before a visit. For each of 100 made-up patients the insurer page goes to Jev as state and the whole checklist as choice questions in one request; answers above a confidence cut-off are filled in, the rest become phone calls. At a 90% cut-off the maintainer reports 973 of 1,010 answers that were on the page filled automatically, none filled wrongly, and about 255 ms per patient. Includes the TypeScript tool, the benchmark and tests.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/krtadev/fewer-calls) |
| Maintainer | [krtadev](https://github.com/krtadev). Independently curated. |
| Format | TypeScript / Node.js tool + benchmark + static article (GitHub Pages) |
| Requirements | Node.js and npm; a TypeSafe API key for the live tool and benchmark (unit tests make no API calls). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`code/src/jev.ts`](https://github.com/krtadev/fewer-calls/blob/056c01f11b5d98812676594726bc650ed2652141/code/src/jev.ts) at the pinned commit. |

## When to use

- Builders of healthcare admin or document-checking flows who want a worked example of confidence cut-offs that send uncertain answers to a person.
- Mismatch: production benefit verification; all patients, insurers and pages are made up.

## How it works

`code/src/jev.ts` builds one request per patient (insurer page text plus treatment details as state, every checklist item as a choice question) and posts it to `https://api.typesafe.ai/v1/systemone` with model `jev-latest`; the decision rules turn low-confidence answers into calls. Integration evidence: [`code/src/jev.ts`](https://github.com/krtadev/fewer-calls/blob/056c01f11b5d98812676594726bc650ed2652141/code/src/jev.ts).

## Get started

Install the tool, add your TypeSafe key and run the local page or the 100-patient benchmark.

```sh
git clone https://github.com/krtadev/fewer-calls.git && cd fewer-calls/code
npm install
cp .env.example .env   # add your TypeSafe API key
npm test               # no API calls
npm run bench          # the 100-patient benchmark
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Article: [krtadev.github.io/fewer-calls/](https://krtadev.github.io/fewer-calls/)
- Benchmark results: [github.com/krtadev/fewer-calls/blob/056c01f11b5d98812676594726bc650ed2652141/code/bench/results.json](https://github.com/krtadev/fewer-calls/blob/056c01f11b5d98812676594726bc650ed2652141/code/bench/results.json)

## Limits and data handling

Insurer page text goes to TypeSafe with your key. Results are the maintainer's own benchmark on synthetic data. No licence file, so reuse rights are not granted.

## Review and maintenance

Reviewed **2026-12-06** (Europe/Sofia) at [commit 056c01f11b5d](https://github.com/krtadev/fewer-calls/tree/056c01f11b5d98812676594726bc650ed2652141). Inspected the README, the repository root (no licence file) and `code/src/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
