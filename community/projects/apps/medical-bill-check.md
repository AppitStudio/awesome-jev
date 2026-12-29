# Medical Bill Checker

[All projects](../README.md) · [Web apps](README.md#web-apps)

Educational web app that flags possible duplicate charges and discrepancies in medical bills, with optional TypeSafe Jev judgments alongside deterministic arithmetic checks.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/buddhacoder/medical-bill-check) |
| Tags | `Source unverified` · `Free source build` · `BYOK` |
| Product homepage | [github.com/buddhacoder/medical-bill-check](https://github.com/buddhacoder/medical-bill-check) — source repository; run from source. |
| Pricing and access | Free to build from source; no license file, so reuse terms are unverified. Basic checks need no key. Optional AI needs your own TypeSafe or OpenAI key and may incur charges. Checked 2026-12-29. |
| Jev evidence | [server/providers.ts](https://github.com/buddhacoder/medical-bill-check/blob/22981c65caef46bfb8304c198115bf04d8353a77/server/providers.ts), [server/questions.ts](https://github.com/buddhacoder/medical-bill-check/blob/22981c65caef46bfb8304c198115bf04d8353a77/server/questions.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. |
| Maintainer | [buddhacoder](https://github.com/buddhacoder). Independently curated. |
| Format | Web app (React, Express, TypeScript), no license file |
| Platform and availability | Web app; run locally or in Docker, or configure the included Vercel deployment. Curated experimental snapshot. |
| Jev's role | Opt-in. When the user enables AI and acknowledges data sharing, Jev answers separate questions about duplicates, bundled services, quantities, description and code mismatches, and severity. OpenAI can extract fields; without AI, the app uses labeled local heuristics. |
| Requirements | Node.js 22.12+ and npm; optional server-side TYPESAFE_API_KEY and OPENAI_API_KEY. |
| License | No license file at the reviewed commit, so no open-source license is granted; reuse terms are unverified. |

## When to use

- You want to see optional model judgments combined with deterministic financial checks.
- You need an educational screening example with synthetic billing data.

## How it works

Application code extracts or parses bill lines and performs all money calculations in integer cents. Model answers are linked back to source lines and become suggested questions for the billing office; lower-confidence findings are marked as possible. A provider failure produces an error rather than forwarding the bill to another provider.

## Get started

From a clone, run:

```sh
npm install
npm run dev
```

Open <http://127.0.0.1:5173> and check one of the three synthetic example bills; these need no credentials. To enable live AI, copy .env.example to .env, add a key and restart.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/buddhacoder/medical-bill-check/blob/22981c65caef46bfb8304c198115bf04d8353a77/README.md)
- Jev integration: [server/providers.ts](https://github.com/buddhacoder/medical-bill-check/blob/22981c65caef46bfb8304c198115bf04d8353a77/server/providers.ts)
- Jev integration: [server/questions.ts](https://github.com/buddhacoder/medical-bill-check/blob/22981c65caef46bfb8304c198115bf04d8353a77/server/questions.ts)

## Limits and data handling

The upstream README says live AI inference was not verified by its author; only mocked provider tests covered the integration. It is not medical, legal or billing advice. Enabling AI sends bill text or structured lines to the configured provider, so use synthetic or de-identified data unless your privacy arrangements are appropriate.

## Review and maintenance

Reviewed **2026-12-29** (Europe/Sofia) at [commit 22981c65caef](https://github.com/buddhacoder/medical-bill-check/tree/22981c65caef46bfb8304c198115bf04d8353a77). Inspected the upstream README, repository file list (no LICENSE file), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
