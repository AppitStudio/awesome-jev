# jev-calorie-checker by Parsa Bordbar (Persian food calorie checker where Jev matches each item to a food and estimates servings)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Small TypeScript example: type what you ate in Persian or English and get matched foods from a Persian food-calorie database with an estimated kcal total. Normalisation and a local fuzzy shortlist do the cheap work; Jev makes the two judgment calls a regex can't: which food an item refers to (a `choice` over the 12 best candidates with a `none_of_these` escape, falling back to all 163 foods) and how many servings the wording implies (a `score` on a 10-level servings rubric).

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/ParsaBordbar/jev_calorie_checker) |
| Maintainer | [Parsa Bordbar (ParsaBordbar)](https://github.com/ParsaBordbar). Independently curated. |
| Format | TypeScript CLI (pnpm) |
| Requirements | Node.js and pnpm; a TypeSafe API key (or an OpenRouter base URL and key); the food database in MongoDB or a JSON export (`FOODS_JSON`). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev.ts`](https://github.com/ParsaBordbar/jev_calorie_checker/blob/484a294004844d500422a4a6a80d03b87588f7b1/src/jev.ts) at the pinned commit. |

## When to use

- Developers looking for a compact example of Jev choosing from a shortlist and estimating a quantity in a non-English domain.
- Mismatch: medical or dietary advice; calorie figures come from the database and are estimates.

## How it works

`src/jev.ts` sends a `noul` (is this food?) plus a `choice` over the shortlisted foods, then a `score` question for the serving multiplier, and uses the probability-weighted mean of the levels as the portion estimate. Integration evidence: [`src/jev.ts`](https://github.com/ParsaBordbar/jev_calorie_checker/blob/484a294004844d500422a4a6a80d03b87588f7b1/src/jev.ts).

## Get started

Install, add your key and database settings, then check a meal description.

```sh
git clone https://github.com/ParsaBordbar/jev_calorie_checker && cd jev_calorie_checker
pnpm install
cp .env.example .env   # TYPESAFE_API_KEY, MONGO_URL or FOODS_JSON
pnpm check "two boiled eggs and a bowl of barley soup"
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README pipeline walkthrough: [github.com/ParsaBordbar/jev_calorie_checker#readme](https://github.com/ParsaBordbar/jev_calorie_checker#readme)

## Limits and data handling

Meal text goes to TypeSafe (or OpenRouter). The food database is a separate project and is not bundled. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit 484a29400484](https://github.com/ParsaBordbar/jev_calorie_checker/tree/484a294004844d500422a4a6a80d03b87588f7b1). Inspected the README, licence status (no licence file) and `src/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
