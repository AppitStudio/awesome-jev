# Context Shield

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Hook for Claude Code and Codex CLI that has TypeSafe Jev judge tool output and subagent replies against a policy before they reach the main agent, replacing matches with a short notice or asking the subagent to revise.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/bojieli/context-shield) |
| Maintainer | [bojieli](https://github.com/bojieli). Independently curated. |
| Format | Go CLI and hooks (MIT) |
| Requirements | macOS or Linux, Go 1.23+; a TypeSafe API key for live screening (a local demo mode needs no key). |
| License | [MIT](https://github.com/bojieli/context-shield/blob/571c416f41e2156ee93dcb8a28b510e3518edc42/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [guard.go](https://github.com/bojieli/context-shield/blob/571c416f41e2156ee93dcb8a28b510e3518edc42/guard.go), [policy.json](https://github.com/bojieli/context-shield/blob/571c416f41e2156ee93dcb8a28b510e3518edc42/policy.json) at the pinned commit. |

## When to use

- You run long Claude Code or Codex CLI sessions and want policy-based screening of tool output before it reaches the model.
- You want a hook that judges meaning against rules rather than matching keywords.

## How it works

PostToolUse-style hooks send covered results to a local worker, which asks Jev (`https://api.typesafe.ai/v1/systemone`) whether a passage matches the policy rules; matches are withheld or sent back for revision, and ordinary results pass through. Integration evidence: [guard.go](https://github.com/bojieli/context-shield/blob/571c416f41e2156ee93dcb8a28b510e3518edc42/guard.go), [policy.json](https://github.com/bojieli/context-shield/blob/571c416f41e2156ee93dcb8a28b510e3518edc42/policy.json) at the pinned commit.

## Get started

```sh
go install github.com/bojieli/context-shield@latest
context-shield --help
```

The README includes a local demo that uses a synthetic marker and makes no API requests. Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/bojieli/context-shield/blob/571c416f41e2156ee93dcb8a28b510e3518edc42/README.md)
- docs/reference.md: [docs/reference.md](https://github.com/bojieli/context-shield/blob/571c416f41e2156ee93dcb8a28b510e3518edc42/docs/reference.md)
- Jev integration: [guard.go](https://github.com/bojieli/context-shield/blob/571c416f41e2156ee93dcb8a28b510e3518edc42/guard.go)
- Jev integration: [policy.json](https://github.com/bojieli/context-shield/blob/571c416f41e2156ee93dcb8a28b510e3518edc42/policy.json)

## Limits and data handling

Covered results, which can include code, credentials, paths and private reports, are sent to TypeSafe. Checks fail open: if Jev is unavailable, times out, or the result exceeds 32,000 bytes, the original can reach the model. Screening cannot guarantee an uninterrupted run.

## Review and maintenance

Reviewed **2026-12-27** (Europe/Sofia) at [commit 571c416f41e2](https://github.com/bojieli/context-shield/tree/571c416f41e2156ee93dcb8a28b510e3518edc42). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
