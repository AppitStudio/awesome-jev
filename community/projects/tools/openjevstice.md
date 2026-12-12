# openjevstice by Dmitry Palamarchuk (Jevstice typed-verdict checks ported to OpenCode V2)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A port of the Jevstice extension (already in this catalog for oh-my-pi) to OpenCode V2. Jev (`jev-latest`) acts as an independent typed judge on what a coding agent actually did: requirements checked against exact quotes from your prompt, plan reviews, acceptance judged on the recorded edits and shell output (later edits make earlier verification stale), and fact-checks on fetched sources. Verdicts are diagnostic records and never block a tool call; OpenCode's permission rules stay authoritative.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/moonbrv/openjevstice) |
| Maintainer | [Dmitry Palamarchuk (moonbrv)](https://github.com/moonbrv); port of [veschin/jevstice](https://github.com/veschin/jevstice). Independently curated. |
| Format | OpenCode V2 plugin (TypeScript, Bun) |
| Requirements | OpenCode 2.5+, Bun, and a TypeSafe API key (or an OpenCode decision model, per the configuration section). |
| License | [MIT](https://github.com/moonbrv/openjevstice/blob/1c41035e5bb0977c76797467bb759d8994c129ef/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/judge.ts`](https://github.com/moonbrv/openjevstice/blob/1c41035e5bb0977c76797467bb759d8994c129ef/src/judge.ts) at the pinned commit. |

## When to use

- OpenCode users who want a second, cheap check on misread requirements, plan drift and "done" claims without evidence.
- Mismatch: hard enforcement (verdicts never block), or oh-my-pi users (use the upstream Jevstice listing).

## How it works

`src/judge.ts` is the single TypeSafe adapter (official `@typesafe-ai/sdk`, Choice/Noul/Score questions); `src/opencodeJudge.ts` adds the OpenCode decision-model alternative, and the plugin registers 15 `jev_*` tools plus `/jev` commands. Integration evidence: [`src/judge.ts`](https://github.com/moonbrv/openjevstice/blob/1c41035e5bb0977c76797467bb759d8994c129ef/src/judge.ts).

## Get started

Clone into a plugins folder, `bun install`, add it to `plugins` in `opencode.json`, and export your TypeSafe key for the OpenCode service.

```sh
git clone https://github.com/moonbrv/openjevstice.git ~/opencode-plugins/openjevstice
cd ~/opencode-plugins/openjevstice && bun install
# opencode.json: "plugins": ["~/opencode-plugins/openjevstice"]
export TYPESAFE_API_KEY=...
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (what it catches, install, OMP → OpenCode mapping): [github.com/moonbrv/openjevstice/blob/1c41035e5bb0977c76797467bb759d8994c129ef/README.md](https://github.com/moonbrv/openjevstice/blob/1c41035e5bb0977c76797467bb759d8994c129ef/README.md)
- Behaviour scenarios: [github.com/moonbrv/openjevstice/tree/1c41035e5bb0977c76797467bb759d8994c129ef/scenarios](https://github.com/moonbrv/openjevstice/tree/1c41035e5bb0977c76797467bb759d8994c129ef/scenarios)
- Tests: [github.com/moonbrv/openjevstice/tree/1c41035e5bb0977c76797467bb759d8994c129ef/tests](https://github.com/moonbrv/openjevstice/tree/1c41035e5bb0977c76797467bb759d8994c129ef/tests)

## Limits and data handling

Session evidence (prompt quotes, edits, shell output, fetched sources) is sent to TypeSafe for each check. If the key is missing or rejected, checks report `unavailable` and work continues. Version 0.1.0, first published 2026-12-11.

## Review and maintenance

Reviewed **2026-12-12** (Europe/Sofia) at [commit 1c41035e5bb0](https://github.com/moonbrv/openjevstice/tree/1c41035e5bb0977c76797467bb759d8994c129ef). Inspected the README, LICENSE and `src/judge.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
