# Pre-arrival house rules quiz

[All projects](../README.md) · [Web apps](README.md#web-apps)

Proof-of-concept web app that quizzes lodging guests on house rules before arrival, using Jev to check generated questions against the rules.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Kayhusk/pre-arrival-quiz) |
| Tags | `Source unverified` · `Free source build` · `BYOK` |
| Product homepage | [pre-arrival-quiz.vercel.app](https://pre-arrival-quiz.vercel.app) — hosted guest demo; source can also run locally. |
| Pricing and access | No app purchase fee is documented for building from source; no license file, so reuse terms are unverified. The [hosted demo](https://pre-arrival-quiz.vercel.app) lets visitors try the guest flow; staff access to the hosted demo is restricted, and the author says the demo's AI access lasts until 28 January 2027. Hosted pricing is not otherwise stated. Local live generation needs Claude and AI Gateway credentials, which may incur charges. Checked 2026-12-30. |
| Jev evidence | [src/ai-clients.ts](https://github.com/Kayhusk/pre-arrival-quiz/blob/3652ff016dc9fa619be41a312c20e5a8056b0ca1/src/ai-clients.ts), [src/judge-rubrics.ts](https://github.com/Kayhusk/pre-arrival-quiz/blob/3652ff016dc9fa619be41a312c20e5a8056b0ca1/src/judge-rubrics.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. |
| Maintainer | [Kayhusk](https://github.com/Kayhusk). Independently curated. |
| Format | Web app (Node.js, TypeScript), no license file |
| Platform and availability | Web browser; hosted guest demo or local Node.js build from source. Proof of concept with made-up guests. |
| Jev's role | Jev (typesafe-ai/jev-1.16.0, via Vercel AI Gateway) checks the questions and answers that Claude writes against the house-rules text. |
| Requirements | Node.js 24; PostgreSQL for online hosting (built-in database locally); for live generation, ANTHROPIC_API_KEY and Vercel AI Gateway credentials. |
| License | No license file at the reviewed commit, so no open-source license is granted; reuse terms are unverified. |

## When to use

- You want to study how a second decision model can check generated quiz questions against a source document.
- You are prototyping a pre-arrival questionnaire for a lodging property.

## How it works

Claude drafts questions from a house-rules page. Jev separately judges whether each answer is supported by the rules, which rule a question concerns and whether the wording fits. Unsupported questions are dropped. If generation fails or times out, guests keep existing questions. Scores are calculated in code and never block a stay; staff views show which rules guests missed.

## Get started

```sh
git clone https://github.com/Kayhusk/pre-arrival-quiz.git
cd pre-arrival-quiz
npm ci && npm run build && npm start
```

Open `http://127.0.0.1:8813` and run npm run seed:demo in a second terminal. Without keys, the local app uses saved question sets.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/Kayhusk/pre-arrival-quiz/blob/3652ff016dc9fa619be41a312c20e5a8056b0ca1/README.md)
- Jev integration: [src/ai-clients.ts](https://github.com/Kayhusk/pre-arrival-quiz/blob/3652ff016dc9fa619be41a312c20e5a8056b0ca1/src/ai-clients.ts)
- Jev integration: [src/judge-rubrics.ts](https://github.com/Kayhusk/pre-arrival-quiz/blob/3652ff016dc9fa619be41a312c20e5a8056b0ca1/src/judge-rubrics.ts)

## Limits and data handling

There is no hotel-system integration, personal login or outbound messaging. The author states that no real guest has used it yet. Live generation sends house-rules text and draft questions to the configured AI services. Use invented guest data, as the README advises.

## Review and maintenance

Reviewed **2026-12-30** (Europe/Sofia) at [commit 3652ff016dc9](https://github.com/Kayhusk/pre-arrival-quiz/tree/3652ff016dc9fa619be41a312c20e5a8056b0ca1). Inspected the upstream README, repository file list (no LICENSE file), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
