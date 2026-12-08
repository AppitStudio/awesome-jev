# pi-jev by DysektAI (a Pi coding-agent package that adds a typed Ask Jev tool plus two Jev skills)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

An optional package for the Pi coding agent that registers a `typesafe_ask` tool so the agent can put a state and 1–64 typed `noul`, `choice` or `score` questions to TypeSafe Jev and act on the calibrated answers. It ships two skills: `jev-judgments`, a runtime guide for spotting bounded judgments and sending neutral evidence, and `typesafe-ai`, a builder guide for designing TypeSafe integrations. An opt-in `TYPESAFE_AUTO` mode sends eligible prompts for an advisory pre-check; `/jev` shows setup status without a network call.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/DysektAI/pi-jev) |
| Maintainer | [DysektAI](https://github.com/DysektAI). Independently curated. |
| Format | Pi package (TypeScript extension + skills) |
| Requirements | The Pi coding agent and a TypeSafe API key (in `~/.pi/agent/auth.json` or `TYPESAFE_API_KEY`). |
| License | [MIT](https://github.com/DysektAI/pi-jev/blob/41d5cc53db093a312fa9e060f249796acca389db/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`extensions/typesafe/client.ts`](https://github.com/DysektAI/pi-jev/blob/41d5cc53db093a312fa9e060f249796acca389db/extensions/typesafe/client.ts) at the pinned commit. |

## When to use

- Pi users who want their agent to ask Jev bounded yes/no, choice or score questions instead of guessing in prose.
- Mismatch: other agent hosts; it is a Pi package only.

## How it works

`extensions/typesafe/client.ts` posts to `https://api.typesafe.ai/v1` (overridable with `TYPESAFE_BASE_URL`) with `TYPESAFE_MODEL`, default `jev-latest`; `extensions/typesafe/index.ts` registers the tool with size caps and a 30-second deadline. Integration evidence: [`extensions/typesafe/client.ts`](https://github.com/DysektAI/pi-jev/blob/41d5cc53db093a312fa9e060f249796acca389db/extensions/typesafe/client.ts).

## Get started

Resolve the current commit and install that revision into Pi, then add your key and restart Pi.

```sh
git ls-remote https://github.com/DysektAI/pi-jev.git HEAD
pi install git:github.com/DysektAI/pi-jev@<commit>
export TYPESAFE_API_KEY=tsk_...
# restart Pi, then:
/jev
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Runtime skill: [github.com/DysektAI/pi-jev/tree/41d5cc53db093a312fa9e060f249796acca389db/skills/jev-judgments](https://github.com/DysektAI/pi-jev/tree/41d5cc53db093a312fa9e060f249796acca389db/skills/jev-judgments)
- Builder skill: [github.com/DysektAI/pi-jev/tree/41d5cc53db093a312fa9e060f249796acca389db/skills/typesafe-ai](https://github.com/DysektAI/pi-jev/tree/41d5cc53db093a312fa9e060f249796acca389db/skills/typesafe-ai)
- Tests: [github.com/DysektAI/pi-jev/blob/41d5cc53db093a312fa9e060f249796acca389db/extensions/typesafe/tests.ts](https://github.com/DysektAI/pi-jev/blob/41d5cc53db093a312fa9e060f249796acca389db/extensions/typesafe/tests.ts)

## Limits and data handling

Whatever state and questions the agent passes go to TypeSafe; with `TYPESAFE_AUTO=on`, eligible prompt text is sent too (off by default). Upstream errors are not echoed back. The README notes confidence values are evidence, not authorisation to act.

## Review and maintenance

Reviewed **2026-12-08** (Europe/Sofia) at [commit 41d5cc53db09](https://github.com/DysektAI/pi-jev/tree/41d5cc53db093a312fa9e060f249796acca389db). Inspected the README, LICENSE and `extensions/typesafe/client.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
