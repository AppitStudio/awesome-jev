# Waffle

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Lean terminal coding agent in Go that runs in auto mode without permission prompts; every tool call passes a guard whose judge can be a decision model such as TypeSafe Jev through OpenRouter.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/minimagate/waffle) |
| Maintainer | [minimagate](https://github.com/minimagate). Independently curated. |
| Format | Go CLI with a terminal UI, MIT |
| Requirements | macOS, Linux or Windows; install with Homebrew, the install script or go install; provider keys for the models you use. |
| License | [MIT](https://github.com/minimagate/waffle/blob/5c0b655f8602458ac492476bedccb9e21d82c54d/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [internal/guard/judge.go](https://github.com/minimagate/waffle/blob/5c0b655f8602458ac492476bedccb9e21d82c54d/internal/guard/judge.go), [internal/model/decide.go](https://github.com/minimagate/waffle/blob/5c0b655f8602458ac492476bedccb9e21d82c54d/internal/model/decide.go) at the pinned commit. |

## When to use

- You want a terminal coding agent that checks each tool call for danger without asking permission.
- You want to route that safety check to a decision model such as Jev.

## How it works

The guard applies rules and trust first, then a judge that asks whether a call is dangerous. Setting judge_api = "decisions" uses a decision model such as openrouter/typesafe/jev-1.16; the default judge uses a chat model. Integration evidence: [internal/guard/judge.go](https://github.com/minimagate/waffle/blob/5c0b655f8602458ac492476bedccb9e21d82c54d/internal/guard/judge.go), [internal/model/decide.go](https://github.com/minimagate/waffle/blob/5c0b655f8602458ac492476bedccb9e21d82c54d/internal/model/decide.go) at the pinned commit.

## Get started

```sh
brew install minimagate/waffle/waffle
```

Or use the install script in the README. Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/minimagate/waffle/blob/5c0b655f8602458ac492476bedccb9e21d82c54d/README.md)
- Jev integration: [internal/guard/judge.go](https://github.com/minimagate/waffle/blob/5c0b655f8602458ac492476bedccb9e21d82c54d/internal/guard/judge.go)
- Jev integration: [internal/model/decide.go](https://github.com/minimagate/waffle/blob/5c0b655f8602458ac492476bedccb9e21d82c54d/internal/model/decide.go)

## Limits and data handling

Jev is an optional judge, not the default. Tool calls sent to the judge go to the configured provider, and calls may incur charges.

## Review and maintenance

Reviewed **2026-12-28** (Europe/Sofia) at [commit 5c0b655f8602](https://github.com/minimagate/waffle/tree/5c0b655f8602458ac492476bedccb9e21d82c54d). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
