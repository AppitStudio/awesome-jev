# aur-diff-check

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Go tools that review AUR and Tangled packaging diffs with Jev through OpenRouter, labeling each package base suspicious, manual or nothing before recipes are sourced and built.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/kzhrv/aur-diff-check`) |
| Maintainer | [kzhrv](https://github.com/kzhrv`). Independently curated. |
| Format | Go CLI tools and a yay hook (Apache-2.0) |
| Requirements | Go to build; an OpenRouter API key; yay for the batch review hook. |
| License | [Apache-2.0](https://github.com/kzhrv/aur-diff-check/blob/6df541f4f05bb5f797666e660ac00e452ee64ed6/LICENSE`) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [internal/check/check.go](https://github.com/kzhrv/aur-diff-check/blob/6df541f4f05bb5f797666e660ac00e452ee64ed6/internal/check/check.go`) at the pinned commit. |

## When to use

- You install AUR packages and want packaging changes triaged before building.
- You want an example of Jev reviewing diffs through OpenRouter.

## How it works

Each diff is sent to OpenRouter's decisions endpoint (`https://openrouter.ai/api/alpha/decisions`) with model typesafe/jev-1.14 by default; code renders the category and asks once whether to proceed with a batch. Integration evidence: [internal/check/check.go](https://github.com/kzhrv/aur-diff-check/blob/6df541f4f05bb5f797666e660ac00e452ee64ed6/internal/check/check.go`) at the pinned commit.

## Get started

See the [README](https://github.com/kzhrv/aur-diff-check#readme`) for install and yay hook setup. Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/kzhrv/aur-diff-check/blob/6df541f4f05bb5f797666e660ac00e452ee64ed6/README.md`)
- Jev integration: [internal/check/check.go](https://github.com/kzhrv/aur-diff-check/blob/6df541f4f05bb5f797666e660ac00e452ee64ed6/internal/check/check.go`)

## Limits and data handling

Diffs are sent to OpenRouter and the Jev model. A nothing result is not a safety certificate; unchanged code, upstream sources and binaries are not audited.

## Review and maintenance

Reviewed **2026-12-26** (Europe/Sofia) at [commit 6df541f4f05b](https://github.com/kzhrv/aur-diff-check/tree/6df541f4f05bb5f797666e660ac00e452ee64ed6`). Inspected the upstream README, LICENSE (Apache-2.0), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
