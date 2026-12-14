# Jev Lab by ujjwal-theninehertz (local web app for testing Jev's choice, noul and score questions, consistency and a labelled benchmark)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A local React and Express workbench for trying Jev before you build on it: a request playground, pages for each question type (option-order test, threshold slider, scale comparison), multi-question batching, input-robustness and repeat-consistency checks, and a 100-case labelled benchmark. A live dashboard tracks accuracy, latency, cost and errors, and a keyword simulator lets you explore the UI without a key.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/ujjwal-theninehertz/JEV-POC) |
| Maintainer | [ujjwal-theninehertz](https://github.com/ujjwal-theninehertz). Independently curated. |
| Format | Web app (TypeScript, React + Express proxy) |
| Requirements | Node.js with npm; `TYPESAFE_API_KEY` in `.env` for live mode (simulator mode needs no key). |
| License | No LICENSE file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`server/typesafe.ts`](https://github.com/ujjwal-theninehertz/JEV-POC/blob/3f3d75fe6f9ab66c3191c7b284511c6065482cac/server/typesafe.ts) at the pinned commit. |

## When to use

- Developers evaluating Jev who want a ready test bench for question design, option-order bias and run-to-run consistency instead of writing scripts.
- Mismatch: a hosted multi-user service; the app uses one shared server key, so don't expose it publicly without adding access control.

## How it works

The browser talks only to a local Express proxy; `server/typesafe.ts` holds the key and calls `api.typesafe.ai/v1/systemone` (default `jev-latest`, `jev-1.13.0` selectable). Simulated answers are tagged `simulated` and can be filtered out of the dashboard. Integration evidence: [`server/typesafe.ts`](https://github.com/ujjwal-theninehertz/JEV-POC/blob/3f3d75fe6f9ab66c3191c7b284511c6065482cac/server/typesafe.ts).

## Get started

Copy the env file, add a key (or leave it empty for simulator mode) and start the dev server.

```sh
git clone https://github.com/ujjwal-theninehertz/JEV-POC.git
cd JEV-POC && npm install
cp .env.example .env   # set TYPESAFE_API_KEY, or leave empty for simulator mode
npm run dev            # http://localhost:5173
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Labelled dataset: [github.com/ujjwal-theninehertz/JEV-POC/blob/3f3d75fe6f9ab66c3191c7b284511c6065482cac/data/dataset.json](https://github.com/ujjwal-theninehertz/JEV-POC/blob/3f3d75fe6f9ab66c3191c7b284511c6065482cac/data/dataset.json)
- Project summary: [github.com/ujjwal-theninehertz/JEV-POC/blob/3f3d75fe6f9ab66c3191c7b284511c6065482cac/SUMMARY.md](https://github.com/ujjwal-theninehertz/JEV-POC/blob/3f3d75fe6f9ab66c3191c7b284511c6065482cac/SUMMARY.md)

## Limits and data handling

Test inputs go to TypeSafe in live mode. Benchmark results come from the bundled 100-case dataset and are not independent quality claims. No LICENSE file, so the source is readable but not open-source licensed.

## Review and maintenance

Reviewed **2026-12-14** (Europe/Sofia) at [commit 3f3d75fe6f9a](https://github.com/ujjwal-theninehertz/JEV-POC/tree/3f3d75fe6f9ab66c3191c7b284511c6065482cac). Inspected the README, LICENSE status and `server/typesafe.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
