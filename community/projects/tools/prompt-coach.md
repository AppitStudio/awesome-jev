# Prompt coach

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Local web page that gives live feedback as you type an agent prompt, using TypeSafe Jev to judge which parts of a seven-part goal-prompt checklist are still missing.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/sfrieson/prompt-coach) |
| Maintainer | [sfrieson](https://github.com/sfrieson). Independently curated. |
| Format | Local Node.js server and web page (no LICENSE file) |
| Requirements | Node.js 22.18+ and a TypeSafe API key. |
| License | **Unspecified**: no LICENSE file at the reviewed commit. Do not assume OSI terms. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [server.ts](https://github.com/sfrieson/prompt-coach/blob/e6daf4763bd99bab8aba2832350030284f95b43b/server.ts), [src/questions.ts](https://github.com/sfrieson/prompt-coach/blob/e6daf4763bd99bab8aba2832350030284f95b43b/src/questions.ts) at the pinned commit. |

## When to use

- You want feedback while drafting an agent prompt, not only after it is finished.
- You want a small example of Jev judging a checklist live.

## How it works

The page sends your draft to a local server when you pause typing; the server asks TypeSafe Jev (via the @typesafe-ai/sdk package) about each checklist part and shows which parts are covered. Integration evidence: [server.ts](https://github.com/sfrieson/prompt-coach/blob/e6daf4763bd99bab8aba2832350030284f95b43b/server.ts), [src/questions.ts](https://github.com/sfrieson/prompt-coach/blob/e6daf4763bd99bab8aba2832350030284f95b43b/src/questions.ts) at the pinned commit.

## Get started

```sh
npm install
cp .env.example .env   # add TYPESAFE_API_KEY
npm start              # http://localhost:5177
```

Drafts are sent to TypeSafe. Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/sfrieson/prompt-coach/blob/e6daf4763bd99bab8aba2832350030284f95b43b/README.md)
- Jev integration: [server.ts](https://github.com/sfrieson/prompt-coach/blob/e6daf4763bd99bab8aba2832350030284f95b43b/server.ts)
- Jev integration: [src/questions.ts](https://github.com/sfrieson/prompt-coach/blob/e6daf4763bd99bab8aba2832350030284f95b43b/src/questions.ts)

## Limits and data handling

No LICENSE file, so reuse terms are unverified. Drafts are sent to TypeSafe on each pause. Sibling of the listed Goal prompt checklist (sfrieson/rogoff-prompt), which checks a finished prompt.

## Review and maintenance

Reviewed **2026-12-26** (Europe/Sofia) at [commit e6daf4763bd9](https://github.com/sfrieson/prompt-coach/tree/e6daf4763bd99bab8aba2832350030284f95b43b). Inspected the upstream README, repository file list (no LICENSE file), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
