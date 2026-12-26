# pi-codemode-review

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Pi extension that reviews codemode tool calls before execution with static checks, a Jev judge sidecar and LLM repair, plus a guarded retry after failure.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/G0-0000/pi-codemode-review`) |
| Maintainer | [G0-0000](https://github.com/G0-0000`). Independently curated. |
| Format | Pi extension, TypeScript (no LICENSE file) |
| Requirements | Pi with the codemode extension; TypeSafe access through Pi's native classifier or a self-hosted failover chain. |
| License | **Unspecified**: no LICENSE file at the reviewed commit. Do not assume OSI terms. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [src/judge.ts](https://github.com/G0-0000/pi-codemode-review/blob/7297433bfd8a74bc46651bd377b3fd646fabc4a1/src/judge.ts`), [src/selfhost-jev.ts](https://github.com/G0-0000/pi-codemode-review/blob/7297433bfd8a74bc46651bd377b3fd646fabc4a1/src/selfhost-jev.ts`) at the pinned commit. |

## When to use

- You use Pi codemode and want broken scripts caught or repaired before they run.
- You want an example of Jev classifying code for repair routing.

## How it works

Static passes normalize and syntax-check the script. The judge classifies scripts as clean, program_fixable, llm_repairable or unclear_intent; its default chain is provider typesafe, model jev-latest. Code applies patches, validates repairs and guards retries. Integration evidence: [src/judge.ts](https://github.com/G0-0000/pi-codemode-review/blob/7297433bfd8a74bc46651bd377b3fd646fabc4a1/src/judge.ts`), [src/selfhost-jev.ts](https://github.com/G0-0000/pi-codemode-review/blob/7297433bfd8a74bc46651bd377b3fd646fabc4a1/src/selfhost-jev.ts`) at the pinned commit.

## Get started

See the [README](https://github.com/G0-0000/pi-codemode-review#readme`) for installation and config. Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/G0-0000/pi-codemode-review/blob/7297433bfd8a74bc46651bd377b3fd646fabc4a1/README.md`)
- Jev integration: [src/judge.ts](https://github.com/G0-0000/pi-codemode-review/blob/7297433bfd8a74bc46651bd377b3fd646fabc4a1/src/judge.ts`)
- Jev integration: [src/selfhost-jev.ts](https://github.com/G0-0000/pi-codemode-review/blob/7297433bfd8a74bc46651bd377b3fd646fabc4a1/src/selfhost-jev.ts`)

## Limits and data handling

No LICENSE file, so reuse terms are unverified. Script text and callable tool names go to the judge provider. The judge can be disabled.

## Review and maintenance

Reviewed **2026-12-26** (Europe/Sofia) at [commit 7297433bfd8a](https://github.com/G0-0000/pi-codemode-review/tree/7297433bfd8a74bc46651bd377b3fd646fabc4a1`). Inspected the upstream README, repository file list (no LICENSE file), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
