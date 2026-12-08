# opencode-jev-approvals by Lucas Vagnier (an OpenCode plugin where a Jev classifier decides which `ask` permission prompts can run without asking)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

An OpenCode plugin that classifies every operation OpenCode resolved to `ask` (shell, edit, webfetch and so on) once with Jev, getting a decision, intent, risk and confidence. Without a rules file, low and medium risk run and high or critical risk ask you; a rules file can allow specific intent/risk pairs or add a confidence floor. OpenCode's own `allow` and `deny` are never rewritten, the plugin never denies by itself, and any classifier failure, timeout, malformed answer or failed audit write stays `ask`. Each decision is written to an audit file.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/lucasvdev/opencode-jev-approvals) |
| Maintainer | [Lucas Vagnier](https://github.com/lucasvdev). Independently curated. |
| Format | OpenCode plugin (JavaScript) |
| Requirements | OpenCode and a Jev credential: an OpenCode Go key (`OPENCODE_GO_API_KEY`, default endpoint) or a TypeSafe key (`TYPESAFE_API_KEY`) with `JEV_ENDPOINT` set; it can also reuse OpenChamber's classifier key file. Not published to npm; install from a checkout. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/config.js`](https://github.com/lucasvdev/opencode-jev-approvals/blob/404943423252502d86d7ca4d0c8bdea9f8b66887/src/config.js) at the pinned commit. |

## When to use

- OpenCode users who want fewer confirmation prompts for low-risk actions while keeping a human check on risky ones.
- Mismatch: anyone who wants every action confirmed; this plugin auto-allows what it rates low or medium risk.

## How it works

`src/config.js` sets the default endpoint to OpenCode Go's System One route (`https://opencode.ai/inference/go/systemone/v1/systemone`) with model `jev-1.14`, overridable with `JEV_ENDPOINT` and `JEV_MODEL`; `src/jev.js` sends the operation and `src/rules.js` maps the answer to `allow` or `ask`. Integration evidence: [`src/config.js`](https://github.com/lucasvdev/opencode-jev-approvals/blob/404943423252502d86d7ca4d0c8bdea9f8b66887/src/config.js).

## Get started

Clone the plugin, add the checkout to OpenCode's plugin list, set `ask` permissions for the actions to review, and restart OpenCode.

```sh
git clone https://github.com/lucasvdev/opencode-jev-approvals
# opencode config: { "plugins": [ { "package": "/path/to/opencode-jev-approvals" } ] }
export OPENCODE_GO_API_KEY=...   # or TYPESAFE_API_KEY with JEV_ENDPOINT
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Default rules: [github.com/lucasvdev/opencode-jev-approvals/blob/404943423252502d86d7ca4d0c8bdea9f8b66887/rules.default.json](https://github.com/lucasvdev/opencode-jev-approvals/blob/404943423252502d86d7ca4d0c8bdea9f8b66887/rules.default.json)
- Docs: [github.com/lucasvdev/opencode-jev-approvals/tree/404943423252502d86d7ca4d0c8bdea9f8b66887/docs](https://github.com/lucasvdev/opencode-jev-approvals/tree/404943423252502d86d7ca4d0c8bdea9f8b66887/docs)
- Tests: [github.com/lucasvdev/opencode-jev-approvals/tree/404943423252502d86d7ca4d0c8bdea9f8b66887/test](https://github.com/lucasvdev/opencode-jev-approvals/tree/404943423252502d86d7ca4d0c8bdea9f8b66887/test)

## Limits and data handling

The command or edit being approved is sent to the classifier endpoint (OpenCode Go by default). With the built-in rules, actions rated low or medium risk run without asking, so a misclassification can let an action through; keep `deny` rules for secrets. The repository has no licence file.

## Review and maintenance

Reviewed **2026-12-09** (Europe/Sofia) at [commit 404943423252](https://github.com/lucasvdev/opencode-jev-approvals/tree/404943423252502d86d7ca4d0c8bdea9f8b66887). Inspected the README, the repository root (no licence file) and `src/config.js` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
