# /KEEL3 by Jack (Optik Media and Design) (live watcher skill for Claude Code Desktop; 140 Jev checks flag drift, made-up rules, fake proof, skipped asks and secret leaks)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Claude Code Desktop skill that watches the active chat while the agent works and asks Jev about 140 yes/no checks per turn: drifting from the task, inventing rules, claiming proof it did not show, skipping what you asked, or touching secrets. Depending on the mode it logs, nudges the agent or blocks before tools run, and `/keel3 spend` shows token use. Secrets are redacted locally before anything is sent, and it works offline with `--dry-run` if you have no key. A setup wizard runs on 127.0.0.1. The author describes it as a personal tool taken from a larger Keel app that is not yet released. Not the same project as the listed Keel app by codejunkie99.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/OptikToolsGit/Keel_Skill) |
| Maintainer | [Jack, Optik Media and Design](https://github.com/OptikToolsGit). Independently curated. |
| Format | Claude Code skill with Node.js 18+ scripts (no npm dependencies) |
| Requirements | Claude Code Desktop (Windows or macOS) and Node.js 18+; a TypeSafe API key for live checks (optional). |
| License | [Apache-2.0](https://github.com/OptikToolsGit/Keel_Skill/blob/11b2fec2112c4cfda20da83c2402c7b2b95c7398/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`KEEL3_SKILL_FOLDER/skill/scripts/keel3_client.mjs`](https://github.com/OptikToolsGit/Keel_Skill/blob/11b2fec2112c4cfda20da83c2402c7b2b95c7398/KEEL3_SKILL_FOLDER/skill/scripts/keel3_client.mjs) at the pinned commit. |

## When to use

- Claude Code Desktop users running long or overnight sessions who want a second check on what the agent claims and does.
- Mismatch: other agent apps (only a skeleton port is included) or a security boundary; it is a watcher.

## How it works

`KEEL3_SKILL_FOLDER/skill/scripts/keel3_client.mjs` sends redacted turn snippets with the enabled check questions to TypeSafe's `/v1/systemone` over HTTPS and turns the probabilities into log, nudge or block actions. Integration evidence: [`KEEL3_SKILL_FOLDER/skill/scripts/keel3_client.mjs`](https://github.com/OptikToolsGit/Keel_Skill/blob/11b2fec2112c4cfda20da83c2402c7b2b95c7398/KEEL3_SKILL_FOLDER/skill/scripts/keel3_client.mjs).

## Get started

Run the setup wizard (or hand `give_agent_this_doc.txt` to Claude Code), then start `/keel3` in a chat.

```sh
git clone https://github.com/OptikToolsGit/Keel_Skill && cd Keel_Skill
node KEEL3_SKILL_FOLDER/setup_wizard.mjs   # local wizard on 127.0.0.1
# then, in Claude Code Desktop:
/keel3
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Privacy and safety notes: [github.com/OptikToolsGit/Keel_Skill/blob/main/KEEL3_SKILL_FOLDER/docs/PRIVACY_AND_SAFETY.md](https://github.com/OptikToolsGit/Keel_Skill/blob/main/KEEL3_SKILL_FOLDER/docs/PRIVACY_AND_SAFETY.md)

## Limits and data handling

Redacted chat snippets are sent to TypeSafe for live checks; nothing goes to the author. Personal tool, use at your own risk per the README.

## Review and maintenance

Reviewed **2026-12-01** (Europe/Sofia) at [commit 11b2fec2112c](https://github.com/OptikToolsGit/Keel_Skill/tree/11b2fec2112c4cfda20da83c2402c7b2b95c7398). Inspected the README, LICENSE and `KEEL3_SKILL_FOLDER/skill/scripts/keel3_client.mjs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
