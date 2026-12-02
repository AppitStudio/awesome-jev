# GoodHunch by Taylor Dolezal (deterministic-first maintainer tools: docs drift, security-report triage and supply-chain checks with Jev for the judgment calls)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Three GitHub tools for open-source maintainers. `docs-drift` flags pull requests that change a flag, default or UI without updating README, AGENTS.md or screenshots (Jev `noul` checks plus `box` localisation on screenshots); `sec-triage` checks whether a security report cites code your repo actually has; `supply-chain` inspects dependency and Action bumps for changed install behaviour. Plain code runs every check it can prove, Jev answers narrow yes/no questions only when judgment is needed, and no model-written comments are posted: output is JSON, fixed checklists, annotations and annotated screenshots. The README reports runs over 364 real PRs and advisories for about $0.11.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/onlydole/goodhunch) |
| Maintainer | [Taylor Dolezal (onlydole)](https://github.com/onlydole). Independently curated. |
| Format | Bun/TypeScript packages + GitHub Actions |
| Requirements | Bun; a TypeSafe API key for the Jev checks; GitHub Actions to run it on your repository. |
| License | [MIT](https://github.com/onlydole/goodhunch/blob/fcf34a342a3918c0f425df6875466f3b6b345e15/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`packages/core/src/client.ts`](https://github.com/onlydole/goodhunch/blob/fcf34a342a3918c0f425df6875466f3b6b345e15/packages/core/src/client.ts) at the pinned commit. |

## When to use

- Maintainers buried in AI-generated security reports, bot bumps and PRs that forget the docs.
- Mismatch: if you want a bot that writes review comments; GoodHunch deliberately doesn't.

## How it works

`packages/core/src/client.ts` wraps `TypeSafeClient` from `@typesafe-ai/sdk` with a two-threshold router and fail-open / fail-closed guards shared by all three tools. Integration evidence: [`packages/core/src/client.ts`](https://github.com/onlydole/goodhunch/blob/fcf34a342a3918c0f425df6875466f3b6b345e15/packages/core/src/client.ts).

## Get started

Run the local demo, then drop the actions into your repository.

```sh
git clone https://github.com/onlydole/goodhunch && cd goodhunch
bun install
bun test
bun run demo
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Interactive walkthrough: [onlydole.dev/goodhunch/](https://onlydole.dev/goodhunch/)
- Evaluation notes: [github.com/onlydole/goodhunch/blob/main/eval/README.md](https://github.com/onlydole/goodhunch/blob/main/eval/README.md)

## Limits and data handling

Changed doc sections, code windows, package diffs and screenshots go to TypeSafe. Evaluation numbers are the maintainer's own.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit fcf34a342a39](https://github.com/onlydole/goodhunch/tree/fcf34a342a3918c0f425df6875466f3b6b345e15). Inspected the README, LICENSE and `packages/core/src/client.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
