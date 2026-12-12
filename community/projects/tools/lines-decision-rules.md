# Lines by nkaustin83 (turn an agent's small choices into signed decision rules that Jev scores, with a file line and a call line)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Each small agent choice (which label fits this issue, how urgent is it) becomes a decision rule with fixed, human-written options; a decision model scores them, and two signed thresholds decide whether the agent files it, suggests it or asks. You can race decision models on your own cases before signing. Comes with The Brief, an agent that posts a GitHub repo's new issues to Slack as tappable cards. The shipped rules use Jev 1.14.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/nkaustin83/lines-app) |
| Maintainer | [nkaustin83](https://github.com/nkaustin83). Independently curated. |
| Format | TypeScript monorepo (Vercel agent, workbench, CLI, packages) |
| Requirements | Node 24+, pnpm 10, the Vercel CLI, your own Vercel project, Slack app, GitHub repo and Postgres; model calls go through your Vercel AI Gateway (no separate model key). |
| License | [MIT](https://github.com/nkaustin83/lines-app/blob/fdfeb08dc0f0a43388acdc47021dd304a2061d6d/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`packages/lane/src/ask.ts`](https://github.com/nkaustin83/lines-app/blob/fdfeb08dc0f0a43388acdc47021dd304a2061d6d/packages/lane/src/ask.ts) at the pinned commit. |

## When to use

- Giving an agent explicit, signed confidence thresholds for routine triage, with a model race on your own cases first.
- Mismatch: a quick local script; the full setup needs Vercel, Slack, GitHub and Postgres.

## How it works

`packages/lane/src/ask.ts` makes the one decision call with the AI SDK's `experimental_decide`; the bundled rules (`rules/*/lines.json`) name `typesafe-ai/jev-1.14.0`, and `packages/race` runs the same cases against other gateway decision models (OpenAI, Google) to compare before you sign the lines. Integration evidence: [`packages/lane/src/ask.ts`](https://github.com/nkaustin83/lines-app/blob/fdfeb08dc0f0a43388acdc47021dd304a2061d6d/packages/lane/src/ask.ts).

## Get started

See the bundled cards without any key, then fork, initialise and deploy your own copy.

```sh
git clone https://github.com/nkaustin83/lines-app && cd lines-app
pnpm install
pnpm --dir agents/brief cards   # no key, nothing sent
pnpm lines init
pnpm lines setup --dry-run
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Shipped rules: [github.com/nkaustin83/lines-app/blob/fdfeb08dc0f0a43388acdc47021dd304a2061d6d/rules/priority/lines.json](https://github.com/nkaustin83/lines-app/blob/fdfeb08dc0f0a43388acdc47021dd304a2061d6d/rules/priority/lines.json)
- Decision answer shapes: [github.com/nkaustin83/lines-app/blob/fdfeb08dc0f0a43388acdc47021dd304a2061d6d/packages/lane/src/adapter.ts](https://github.com/nkaustin83/lines-app/blob/fdfeb08dc0f0a43388acdc47021dd304a2061d6d/packages/lane/src/adapter.ts)
- Security notes: [github.com/nkaustin83/lines-app/blob/fdfeb08dc0f0a43388acdc47021dd304a2061d6d/SECURITY.md](https://github.com/nkaustin83/lines-app/blob/fdfeb08dc0f0a43388acdc47021dd304a2061d6d/SECURITY.md)

## Limits and data handling

Issue text and rule options go to the AI Gateway and the chosen decision model. Starting a race spends your gateway credit. Anyone can request an account on your workbench; the owner approves or removes people.

## Review and maintenance

Reviewed **2026-12-13** (Europe/Sofia) at [commit fdfeb08dc0f0](https://github.com/nkaustin83/lines-app/tree/fdfeb08dc0f0a43388acdc47021dd304a2061d6d). Inspected the README, LICENSE and `packages/lane/src/ask.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
