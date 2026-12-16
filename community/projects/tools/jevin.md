# jevin by domattioli (coding-agent harness where Claude does the work and Jev judges shell-command risk)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A small coding-agent harness: Claude (or any OpenAI-compatible model) runs the tool loop, and Jev answers narrow yes/no risk questions about each shell command (deletes files, network, outside the workspace, installs software, discards git work, reads secrets, admin rights). Plain code reads the probabilities: below 0.3 it runs, 0.7 or more it asks and names the risk, in between it asks and says Jev wasn't sure, and a failed Jev call always asks. A spend ledger caps Jev usage.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/domattioli/jevin) |
| Maintainer | [domattioli](https://github.com/domattioli). Independently curated. |
| Format | Node CLI harness (TypeScript, v0.1.0) |
| Requirements | Node 22.6+, an Anthropic key (or an OpenAI-compatible endpoint) for the working model, and `TYPESAFE_API_KEY` for the risk judge. |
| License | No LICENSE file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/judge/jev.ts`](https://github.com/domattioli/jevin/blob/215d8780ad0434628a67a0bb8fccf8f4b103957b/src/judge/jev.ts) at the pinned commit. |

## When to use

- You want to study or build a coding agent where risky shell commands are gated by calibrated probabilities instead of a fixed allow-list.
- Mismatch: if you want a finished, supported agent; this is a v0 created on 2026-12-16.

## How it works

`src/judge/jev.ts` sends the command and the seven risk questions to TypeSafe as Noul questions in one request; `src/permission/policy.ts` turns the probabilities into run or ask. Project gates ask each question twice with opposite framing and drop gates whose answers don't flip. Integration evidence: [`src/judge/jev.ts`](https://github.com/domattioli/jevin/blob/215d8780ad0434628a67a0bb8fccf8f4b103957b/src/judge/jev.ts).

## Get started

Install dependencies, sign in to the working model, set your Jev key and start the harness.

```sh
git clone https://github.com/domattioli/jevin
cd jevin
npm install
export ANTHROPIC_API_KEY=...   # or `ant auth login`
export TYPESAFE_API_KEY=...
node bin/jevin.js
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Spec index: [github.com/domattioli/jevin/blob/215d8780ad0434628a67a0bb8fccf8f4b103957b/docs/specs/00-spec-of-specs.md](https://github.com/domattioli/jevin/blob/215d8780ad0434628a67a0bb8fccf8f4b103957b/docs/specs/00-spec-of-specs.md)
- Permission policy: [github.com/domattioli/jevin/blob/215d8780ad0434628a67a0bb8fccf8f4b103957b/src/permission/policy.ts](https://github.com/domattioli/jevin/blob/215d8780ad0434628a67a0bb8fccf8f4b103957b/src/permission/policy.ts)

## Limits and data handling

Created on the review date and early (v0). No LICENSE file, so no open-source license is granted. Commands and prompts go to Anthropic or your chosen provider; command text goes to TypeSafe. Optional web, memory and mail services turn on only when their keys are set.

## Review and maintenance

Reviewed **2026-12-16** (Europe/Sofia) at [commit 215d8780ad04](https://github.com/domattioli/jevin/tree/215d8780ad0434628a67a0bb8fccf8f4b103957b). Inspected the README, repository root (no LICENSE file), `src/judge/jev.ts` and the permission policy at the pinned commit; the harness was not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
