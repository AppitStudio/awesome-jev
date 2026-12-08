# Cardinal by psygreg (an OpenCode plugin that uses a System One decision model, such as Jev, for confidence checks, task typing and a shell guardrail)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

An OpenCode plugin for workflow optimisation and safeguarding. A System One decision model answers typed questions for a confidence tool (is the current plan circular or stuck: continue or restart), classifies each conversation's opening request as information, work or a multi-step job, and backs a shell guardrail that blocks commands that could damage a repo or leak secrets. Optional embeddings add history compaction, tool and skill retrieval, project and user memory, semantic search and stuck-loop detection. The decision model is configurable: the README's example uses a local llama.cpp model, and TypeSafe Jev is available through the `typesafe` preset or OpenCode Go (`jev-1.14` is its default decision model there).

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/psygreg/cardinal) |
| Maintainer | [psygreg](https://github.com/psygreg). Independently curated. |
| Format | OpenCode plugin (TypeScript) |
| Requirements | OpenCode, and a decision-model endpoint: a TypeSafe API key for Jev (or OpenRouter, Vercel or OpenCode Go), or a local llama.cpp, Ollama or LM Studio model. Embeddings are optional. |
| License | [Apache-2.0](https://github.com/psygreg/cardinal/blob/d905a9a713857092463f978586c95f182d48a155/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`plugins/opencode/provider.ts`](https://github.com/psygreg/cardinal/blob/d905a9a713857092463f978586c95f182d48a155/plugins/opencode/provider.ts) at the pinned commit. |

## When to use

- OpenCode users who want a decision model to sanity-check plans and shell commands, with Jev as one supported backend.
- Mismatch: anyone wanting a Jev-only tool; the default setup in the README is a local model.

## How it works

`plugins/opencode/provider.ts` maps the `typesafe` preset to `https://api.typesafe.ai/v1` and sets `jev-1.14` as the OpenCode Go default; `plugins/opencode/decision.ts` sends System One requests, fitted to the model's context window, for the confidence, task-type and guardrail checks. Integration evidence: [`plugins/opencode/provider.ts`](https://github.com/psygreg/cardinal/blob/d905a9a713857092463f978586c95f182d48a155/plugins/opencode/provider.ts).

## Get started

Add the plugin, then set the `decision` block in your OpenCode config to the TypeSafe preset.

```sh
opencode plugin add psygreg/cardinal
# opencode.jsonc -> plugin options:
#   "decision": { "provider": "typesafe", "model": "jev-latest", "apiKey": "{env:TYPESAFE_API_KEY}" }
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Example config: [github.com/psygreg/cardinal/blob/d905a9a713857092463f978586c95f182d48a155/opencode.example.jsonc](https://github.com/psygreg/cardinal/blob/d905a9a713857092463f978586c95f182d48a155/opencode.example.jsonc)
- Decision client: [github.com/psygreg/cardinal/blob/d905a9a713857092463f978586c95f182d48a155/plugins/opencode/decision.ts](https://github.com/psygreg/cardinal/blob/d905a9a713857092463f978586c95f182d48a155/plugins/opencode/decision.ts)

## Limits and data handling

With the TypeSafe preset, request summaries, plans and candidate shell commands go to TypeSafe. Jev is one of several supported decision backends, not the default. The shell guardrail is a safety net, not a sandbox.

## Review and maintenance

Reviewed **2026-12-08** (Europe/Sofia) at [commit d905a9a71385](https://github.com/psygreg/cardinal/tree/d905a9a713857092463f978586c95f182d48a155). Inspected the README, LICENSE and `plugins/opencode/provider.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
