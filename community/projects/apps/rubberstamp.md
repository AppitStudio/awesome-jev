# Rubberstamp by Sargun Vohra (a GitHub App that labels new issues and pull requests from your label descriptions, with Jev judging which labels fit)

[All projects](../README.md) · [Web apps](README.md#web-apps)

A hosted GitHub App that labels new issues and pull requests using the label descriptions your repository already has. You group labels in `.config/rubberstamp.yml` with minimum and maximum counts; Rubberstamp asks Jev whether each label fits, or asks one choice question for single-label groups, and applies those above the threshold. Rules can apply or skip labels first based on item type, changed files or an extra yes/no question to Jev. It can also judge which CI units a pull request's changes need. A dashboard shows what it labeled and previews how a config would label your recent items.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/sargunv/rubberstamp) |
| Tags | `Open source` · `Free` |
| Product homepage | [Product homepage](https://rubberstamp.sargunv.dev) |
| Pricing and access | Free for public repositories; private repositories by invitation, per the README. Dashboard and app page load (HTTP 200, checked 2026-12-07). |
| Jev evidence | [`packages/core/src/jev.ts`](https://github.com/sargunv/rubberstamp/blob/787635a30220aecc38f2c885eabe30c8d882b76f/packages/core/src/jev.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Sargun Vohra](https://github.com/sargunv). Independently curated. |
| Format | Hosted GitHub App and dashboard (TypeScript on Cloudflare Workers) |
| Platform and availability | Hosted GitHub App with a web dashboard (Cloudflare Workers); the source can be self-hosted. |
| Jev's role | Answers one yes/no question per label (or one choice per single-label group) on whether it fits the issue or pull request, plus optional rule questions and CI-unit questions. |
| Requirements | A GitHub repository where you can install the app, and clear label descriptions. |
| License | [AGPL-3.0](https://github.com/sargunv/rubberstamp/blob/787635a30220aecc38f2c885eabe30c8d882b76f/LICENSE) |

## When to use

- Maintainers of public repositories who want issues and pull requests labeled consistently from their own label descriptions.
- Mismatch: private repositories without an invitation, or teams needing labeling rules no description can express.

## How it works

`packages/core/src/jev.ts` posts batched questions to `https://api.typesafe.ai/v1/systemone` (default `jev-latest`); `labels.ts` builds a `noul` per label or a `choice` per single-label group, `rules.ts` adds `ask` questions, and labels above 0.65 (or 0.5 for single choices) are applied. Integration evidence: [`packages/core/src/jev.ts`](https://github.com/sargunv/rubberstamp/blob/787635a30220aecc38f2c885eabe30c8d882b76f/packages/core/src/jev.ts).

## Get started

Install the Rubberstamp Bot app on a repository, give your labels clear descriptions and add a config file on the default branch.

```sh
# 1. Install https://github.com/apps/rubberstamp-bot on your repository
# 2. Add .config/rubberstamp.yml on the default branch:
version: 1
labels:
  groups:
    kind: { min: 1, max: 1, labels: [bug, feature, chore] }
    area: { labels: ["area:*"] }
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Dashboard: [rubberstamp.sargunv.dev](https://rubberstamp.sargunv.dev)
- GitHub App: [github.com/apps/rubberstamp-bot](https://github.com/apps/rubberstamp-bot)

## Limits and data handling

Issue and pull request titles, bodies and changed-file paths go to TypeSafe through the hosted service (see the dashboard's privacy page). Labels are judgements and can be wrong. AGPL-3.0 applies if you modify and host it yourself.

## Review and maintenance

Reviewed **2026-12-07** (Europe/Sofia) at [commit 787635a30220](https://github.com/sargunv/rubberstamp/tree/787635a30220aecc38f2c885eabe30c8d882b76f). Inspected the README, LICENSE and `packages/core/src/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
