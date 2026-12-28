# SKILL.md security scanner

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Security scanner for AI agent skill folders that judges SKILL.md and every file beside it against a security checklist with a decision model, TypeSafe Jev by default or the Gemini Decisions API.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/loclv/decision-model-as-a-skill-md-security-scanner) |
| Maintainer | [loclv](https://github.com/loclv). Independently curated. |
| Format | TypeScript/Bun CLI and library, plus a Goose port with a C sidecar; MIT |
| Requirements | Bun for the TypeScript CLI, or a C toolchain for the Goose port; a TypeSafe or Gemini API key. |
| License | [MIT](https://github.com/loclv/decision-model-as-a-skill-md-security-scanner/blob/1756bc41d6de98316028dd3b1862db4417938a9e/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [bun-script/src/providers.ts](https://github.com/loclv/decision-model-as-a-skill-md-security-scanner/blob/1756bc41d6de98316028dd3b1862db4417938a9e/bun-script/src/providers.ts), [bun-script/src/checklist.ts](https://github.com/loclv/decision-model-as-a-skill-md-security-scanner/blob/1756bc41d6de98316028dd3b1862db4417938a9e/bun-script/src/checklist.ts) at the pinned commit. |

## When to use

- You install third-party agent skills and want a checklist-based security review of the whole folder.
- You want the same checklist run against Jev or Gemini Decisions.

## How it works

The scanner bundles the whole skill folder, including second documents, scripts, hidden Unicode, encoded strings, archives and symbolic links, and asks the decision model the checklist questions. bun-script/src/providers.ts calls `https://api.typesafe.ai/v1/systemone` for Jev. Integration evidence: [bun-script/src/providers.ts](https://github.com/loclv/decision-model-as-a-skill-md-security-scanner/blob/1756bc41d6de98316028dd3b1862db4417938a9e/bun-script/src/providers.ts), [bun-script/src/checklist.ts](https://github.com/loclv/decision-model-as-a-skill-md-security-scanner/blob/1756bc41d6de98316028dd3b1862db4417938a9e/bun-script/src/checklist.ts) at the pinned commit.

## Get started

```sh
cd bun-script
```

See the README for the scan command and provider selection. Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/loclv/decision-model-as-a-skill-md-security-scanner/blob/1756bc41d6de98316028dd3b1862db4417938a9e/README.md)
- Jev integration: [bun-script/src/providers.ts](https://github.com/loclv/decision-model-as-a-skill-md-security-scanner/blob/1756bc41d6de98316028dd3b1862db4417938a9e/bun-script/src/providers.ts)
- Jev integration: [bun-script/src/checklist.ts](https://github.com/loclv/decision-model-as-a-skill-md-security-scanner/blob/1756bc41d6de98316028dd3b1862db4417938a9e/bun-script/src/checklist.ts)

## Limits and data handling

Skill folder contents are sent to the chosen decision model provider, and calls may incur charges. Findings are model judgments and need human review before acting.

## Review and maintenance

Reviewed **2026-12-28** (Europe/Sofia) at [commit 1756bc41d6de](https://github.com/loclv/decision-model-as-a-skill-md-security-scanner/tree/1756bc41d6de98316028dd3b1862db4417938a9e). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
