# Jev Judge

[All projects](../README.md) · [Web apps](README.md#web-apps)

Japanese prototype web app that uses Jev to grade written answers against rubric points and award partial credit.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Juna1013/jev-judge) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [github.com/Juna1013/jev-judge](https://github.com/Juna1013/jev-judge) — source repository; run from source. |
| Pricing and access | Free to build from source; live grading uses your TypeSafe API key and may incur inference charges, plus hosting costs on Vercel. Checked 2027-01-01. |
| Jev evidence | [packages/judge/judge/grade.py](https://github.com/Juna1013/jev-judge/blob/d0014c78c78c8d4bf9b73651acd58cd7524577fa/packages/judge/judge/grade.py), [packages/judge/judge/make_rubric.py](https://github.com/Juna1013/jev-judge/blob/d0014c78c78c8d4bf9b73651acd58cd7524577fa/packages/judge/judge/make_rubric.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. |
| Maintainer | [Juna1013](https://github.com/Juna1013). Independently curated. |
| Format | Web app (React, FastAPI) |
| Platform and availability | Web; local source build (React and FastAPI), with optional Vercel deployment. |
| Jev's role | Jev helps build rubric points from sample answers and judges how fully each written answer covers each point; code calculates the score. |
| Requirements | Node.js 22.12+; uv; a TypeSafe API key in TYPESAFE_API_KEY. |
| License | [MIT](https://github.com/Juna1013/jev-judge/blob/d0014c78c78c8d4bf9b73651acd58cd7524577fa/LICENSE) |

## When to use

- You teach or study in Japanese and want partial-credit feedback on short written answers.
- You want to batch-grade CSV answers against an editable rubric.

## How it works

A rubric generated from questions and sample answers lists scoring points and weights. For a submitted answer, the Python package calls Jev through the TypeSafe SDK and assigns full, half, quarter or zero credit per point. Code sums the points out of 25. A React interface grades single answers, and a separate command grades CSV files.

## Get started

Clone, install and configure:

```sh
git clone https://github.com/Juna1013/jev-judge && cd jev-judge
npm install
uv sync
printf 'TYPESAFE_API_KEY=your_api_key\n' > .env
npm run dev
```

Open `http://localhost:5173`, choose a question and submit an answer. The upstream npm test command replaces Jev with a fake and needs no key.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/Juna1013/jev-judge/blob/d0014c78c78c8d4bf9b73651acd58cd7524577fa/README.md)
- Jev integration: [packages/judge/judge/grade.py](https://github.com/Juna1013/jev-judge/blob/d0014c78c78c8d4bf9b73651acd58cd7524577fa/packages/judge/judge/grade.py)
- Jev integration: [packages/judge/judge/make_rubric.py](https://github.com/Juna1013/jev-judge/blob/d0014c78c78c8d4bf9b73651acd58cd7524577fa/packages/judge/judge/make_rubric.py)

## Limits and data handling

The author describes this as a prototype: scores can vary between runs, and grades that count should be checked by a person. Questions and answers are sent to TypeSafe. The app has no login, so a Vercel deployment should use Deployment Protection for all deployments.

## Review and maintenance

Reviewed **2027-01-01** (Europe/Sofia) at [commit d0014c78c78c](https://github.com/Juna1013/jev-judge/tree/d0014c78c78c8d4bf9b73651acd58cd7524577fa). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
