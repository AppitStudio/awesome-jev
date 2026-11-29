# JAO by Sung Un You (Korean-first standard and Claude Code plugin; one Jev call decides where, by whom and how deeply each request runs)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Jev Agent Auto-Orchestration: a harness-independent intent-routing standard plus a Claude Code reference plugin. One Jev call (about 190 ms) answers six questions per prompt (kind of work, reasoning depth, reading load, risk, prose vs code, topic continuity) and a published policy turns them into a placement (main loop, subagent, background subagent or new session), a role, a model tier and an effort, keeping heavy or off-topic work out of the main context. Korean-first with an English question set, conformance vectors and an eval harness.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/ysu7120-lab/Jev-Agent-auto-ocastration) |
| Maintainer | [ysu7120-lab](https://github.com/ysu7120-lab). Independently curated. |
| Format | Spec + Claude Code plugin (TypeScript hooks) |
| Requirements | Claude Code and a TypeSafe API key. |
| License | [MIT](https://github.com/ysu7120-lab/Jev-Agent-auto-ocastration/blob/4338cb2270d8e91946421ced6dba45ae614500bc/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`plugins/jao-orchestrator/hooks/jev.ts`](https://github.com/ysu7120-lab/Jev-Agent-auto-ocastration/blob/4338cb2270d8e91946421ced6dba45ae614500bc/plugins/jao-orchestrator/hooks/jev.ts) at the pinned commit. |

## When to use

- Claude Code subscribers who want to save tokens and keep the main context clean.
- Mismatch: harnesses other than Claude Code without porting the spec.

## How it works

`plugins/jao-orchestrator/hooks/jev.ts` posts each prompt with six typed questions to `https://api.typesafe.ai/v1/systemone` before it is sent, and the policy code maps the answers to placement, role, tier and effort. Integration evidence: [`plugins/jao-orchestrator/hooks/jev.ts`](https://github.com/ysu7120-lab/Jev-Agent-auto-ocastration/blob/4338cb2270d8e91946421ced6dba45ae614500bc/plugins/jao-orchestrator/hooks/jev.ts).

## Get started

Install the plugin from its marketplace and set your TypeSafe key in the plugin config.

```sh
/plugin install jao-orchestrator --marketplace ysu7120-lab/Jev-Agent-auto-ocastration
# then set typesafeApiKey (and locale "en" for English) under pluginConfigs["jao-orchestrator@jao"]
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- English spec: [github.com/ysu7120-lab/Jev-Agent-auto-ocastration/blob/main/spec/JAO-SPEC.en.md](https://github.com/ysu7120-lab/Jev-Agent-auto-ocastration/blob/main/spec/JAO-SPEC.en.md)

## Limits and data handling

Every prompt is sent to TypeSafe for classification. The author's eval covers 40 Korean prompts.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 4338cb2270d8](https://github.com/ysu7120-lab/Jev-Agent-auto-ocastration/tree/4338cb2270d8e91946421ced6dba45ae614500bc). Inspected the README, LICENSE and `plugins/jao-orchestrator/hooks/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
