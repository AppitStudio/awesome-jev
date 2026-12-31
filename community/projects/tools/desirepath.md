# desirepath

[All projects](../README.md) · [Browser and computer use](README.md#browser-and-computer-use)

Experimental Playwright browser agent that saves successful navigation routes and uses Jev to choose page elements and check planned steps.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/JACEGE/Desirepath-public) |
| Maintainer | [JACEGE](https://github.com/JACEGE). Independently curated. |
| Format | TypeScript library and CLI (Playwright) |
| Requirements | Node.js 22.18 or newer; pnpm; Chromium; ANTHROPIC_API_KEY for planning; TYPESAFE_API_KEY for Jev checks. |
| License | [MIT](https://github.com/JACEGE/Desirepath-public/blob/b8ac8812b0ff2edcb31cfeca5fd9da234cfa4fcc/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [packages/decision/src/ranker/jev/JevRanker.ts](https://github.com/JACEGE/Desirepath-public/blob/b8ac8812b0ff2edcb31cfeca5fd9da234cfa4fcc/packages/decision/src/ranker/jev/JevRanker.ts), [packages/decision/src/ranker/jev/JevClient.ts](https://github.com/JACEGE/Desirepath-public/blob/b8ac8812b0ff2edcb31cfeca5fd9da234cfa4fcc/packages/decision/src/ranker/jev/JevClient.ts), [packages/decision/src/ranker/jev/JevStepChecker.ts](https://github.com/JACEGE/Desirepath-public/blob/b8ac8812b0ff2edcb31cfeca5fd9da234cfa4fcc/packages/decision/src/ranker/jev/JevStepChecker.ts) at the pinned commit. |

## When to use

- You repeatedly automate the same browser tasks and want to reuse verified routes.
- You want a separate decision model to check a planner's browser actions.

## How it works

Known routes are replayed from a local navigation graph and verified against the page without a model. For unknown tasks, Claude Haiku plans steps, and jev-latest selects page elements and objects to steps that do not fit the task. An optional vision detector handles pages without a usable DOM. Irreversible clicks such as buying, sending or deleting are denied unless a confirmation callback allows them. Integration evidence: [packages/decision/src/ranker/jev/JevRanker.ts](https://github.com/JACEGE/Desirepath-public/blob/b8ac8812b0ff2edcb31cfeca5fd9da234cfa4fcc/packages/decision/src/ranker/jev/JevRanker.ts), [packages/decision/src/ranker/jev/JevClient.ts](https://github.com/JACEGE/Desirepath-public/blob/b8ac8812b0ff2edcb31cfeca5fd9da234cfa4fcc/packages/decision/src/ranker/jev/JevClient.ts), [packages/decision/src/ranker/jev/JevStepChecker.ts](https://github.com/JACEGE/Desirepath-public/blob/b8ac8812b0ff2edcb31cfeca5fd9da234cfa4fcc/packages/decision/src/ranker/jev/JevStepChecker.ts) at the pinned commit.

## Get started

Clone, install and configure:

```sh
git clone https://github.com/JACEGE/Desirepath-public.git
cd Desirepath-public
pnpm install
pnpm --filter @desirepath/agent exec playwright install --with-deps chromium
cp .env.example .env
```

Add your keys to .env and run a task; run it twice to see the saved route replayed:

```sh
pnpm try https://demo.playwright.dev/todomvc/ "Add the todo item: buy milk" --show
```

Live tasks may incur Anthropic and TypeSafe charges. The upstream tests, pnpm test, need no keys.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/JACEGE/Desirepath-public/blob/b8ac8812b0ff2edcb31cfeca5fd9da234cfa4fcc/README.md)
- docs/architecture.md: [docs/architecture.md](https://github.com/JACEGE/Desirepath-public/blob/b8ac8812b0ff2edcb31cfeca5fd9da234cfa4fcc/docs/architecture.md)
- Jev integration: [packages/decision/src/ranker/jev/JevRanker.ts](https://github.com/JACEGE/Desirepath-public/blob/b8ac8812b0ff2edcb31cfeca5fd9da234cfa4fcc/packages/decision/src/ranker/jev/JevRanker.ts)
- Jev integration: [packages/decision/src/ranker/jev/JevClient.ts](https://github.com/JACEGE/Desirepath-public/blob/b8ac8812b0ff2edcb31cfeca5fd9da234cfa4fcc/packages/decision/src/ranker/jev/JevClient.ts)
- Jev integration: [packages/decision/src/ranker/jev/JevStepChecker.ts](https://github.com/JACEGE/Desirepath-public/blob/b8ac8812b0ff2edcb31cfeca5fd9da234cfa4fcc/packages/decision/src/ranker/jev/JevStepChecker.ts)

## Limits and data handling

The author describes it as an experiment that is not on npm and whose interfaces change without notice. Without a TypeSafe key the agent still runs, but its steps are not checked by Jev. Task and page information go to the configured model providers; the README says form values are passed by name and do not reach models or the graph.

## Review and maintenance

Reviewed **2026-12-31** (Europe/Sofia) at [commit b8ac8812b0ff](https://github.com/JACEGE/Desirepath-public/tree/b8ac8812b0ff2edcb31cfeca5fd9da234cfa4fcc). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
