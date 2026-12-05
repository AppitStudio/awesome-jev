# pi-feedback-memory by Sergio Malkin (a Pi extension where Jev spots dissatisfaction with the agent and a chat model turns it into a project rule)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A Pi coding-agent extension that queues each ordinary user message and asks Jev whether it expresses dissatisfaction with the agent's work. Above 0.75, a configured chat model gets that message plus the previous request and the agent's visible work and may extract a durable, project-specific correction, which is stored locally and added to future prompts. Processing runs in the background; the current reply never waits for it.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Sergionius/pi-feedback-memory) |
| Maintainer | [Sergio Malkin (Sergionius)](https://github.com/Sergionius). Independently curated. |
| Format | Pi extension (TypeScript) |
| Requirements | Pi 1.5.0+, Node.js 22+, a Git repository per project; `JEV_TOKEN` and `PI_FEEDBACK_MEMORY_MODEL` in Pi's environment. |
| License | [MIT](https://github.com/Sergionius/pi-feedback-memory/blob/fbaf43afd879c0290c88bde75b9d2de4c1e931e1/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`extensions/feedback-memory.ts`](https://github.com/Sergionius/pi-feedback-memory/blob/fbaf43afd879c0290c88bde75b9d2de4c1e931e1/extensions/feedback-memory.ts) at the pinned commit. |

## When to use

- Pi users who keep correcting the agent the same way and want those corrections remembered per project without writing rules by hand.
- Mismatch: conversations that must not leave the machine; the README says not to enable it for them.

## How it works

`extensions/feedback-memory.ts` posts only the new user text to `https://api.typesafe.ai/v1/systemone` (`jev-latest`) as a yes/no question, then calls the configured Pi model to extract and validate a rule and writes it to `.pi/feedback-memory/memory.json`, excluded from Git. Integration evidence: [`extensions/feedback-memory.ts`](https://github.com/Sergionius/pi-feedback-memory/blob/fbaf43afd879c0290c88bde75b9d2de4c1e931e1/extensions/feedback-memory.ts).

## Get started

Install it as a Pi package, set the two environment variables and reload Pi.

```sh
pi install git:github.com/Sergionius/pi-feedback-memory
# in Pi's environment:
export JEV_TOKEN=...
export PI_FEEDBACK_MEMORY_MODEL=provider/model
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Install and behaviour notes: [github.com/Sergionius/pi-feedback-memory/blob/fbaf43afd879c0290c88bde75b9d2de4c1e931e1/README.md](https://github.com/Sergionius/pi-feedback-memory/blob/fbaf43afd879c0290c88bde75b9d2de4c1e931e1/README.md)

## Limits and data handling

User messages go to TypeSafe, and on a detected complaint the message and recent visible agent work go to the configured chat model. Rules stay on disk, outside Git; delete `.pi/feedback-memory/` to remove them.

## Review and maintenance

Reviewed **2026-12-05** (Europe/Sofia) at [commit fbaf43afd879](https://github.com/Sergionius/pi-feedback-memory/tree/fbaf43afd879c0290c88bde75b9d2de4c1e931e1). Inspected the README, LICENSE and `extensions/feedback-memory.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
