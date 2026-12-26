# CodeNinja

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Terminal coding agent for asking about a repository, reviewing plans and editing files; optional TypeSafe Jev decisions can rank search results, suggest skills and choose a model for sub-agents.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/SasaCetkovic/CodeNinja`) |
| Maintainer | [SasaCetkovic](https://github.com/SasaCetkovic`). Independently curated. |
| Format | C# CLI coding harness (MIT) |
| Requirements | .NET runtime per upstream instructions; optional TypeSafe API key for Jev. |
| License | [MIT](https://github.com/SasaCetkovic/CodeNinja/blob/ff20cdab514ba5deb26d2d7798daf74ecb67bf6d/LICENSE`) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [src/CodeNinja/Jev/JevClient.cs](https://github.com/SasaCetkovic/CodeNinja/blob/ff20cdab514ba5deb26d2d7798daf74ecb67bf6d/src/CodeNinja/Jev/JevClient.cs`), [docs/jev.md](https://github.com/SasaCetkovic/CodeNinja/blob/ff20cdab514ba5deb26d2d7798daf74ecb67bf6d/docs/jev.md`) at the pinned commit. |

## When to use

- You want a terminal coding agent with optional Jev ranking and routing.
- You want to see several Jev decision points inside one agent.

## How it works

When enabled, Jev answers typed questions at up to seven decision points, such as ranking search results or picking a sub-agent model profile; code applies thresholds and falls back to defaults. Integration evidence: [src/CodeNinja/Jev/JevClient.cs](https://github.com/SasaCetkovic/CodeNinja/blob/ff20cdab514ba5deb26d2d7798daf74ecb67bf6d/src/CodeNinja/Jev/JevClient.cs`), [docs/jev.md](https://github.com/SasaCetkovic/CodeNinja/blob/ff20cdab514ba5deb26d2d7798daf74ecb67bf6d/docs/jev.md`) at the pinned commit.

## Get started

See the [README](https://github.com/SasaCetkovic/CodeNinja#readme`) and [Jev docs](https://github.com/SasaCetkovic/CodeNinja/blob/ff20cdab514ba5deb26d2d7798daf74ecb67bf6d/docs/jev.md`). Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/SasaCetkovic/CodeNinja/blob/ff20cdab514ba5deb26d2d7798daf74ecb67bf6d/README.md`)
- Jev integration: [src/CodeNinja/Jev/JevClient.cs](https://github.com/SasaCetkovic/CodeNinja/blob/ff20cdab514ba5deb26d2d7798daf74ecb67bf6d/src/CodeNinja/Jev/JevClient.cs`)
- Jev integration: [docs/jev.md](https://github.com/SasaCetkovic/CodeNinja/blob/ff20cdab514ba5deb26d2d7798daf74ecb67bf6d/docs/jev.md`)

## Limits and data handling

Jev is optional. When enabled, prompts, search queries and matching snippets (including absolute paths) are sent to TypeSafe.

## Review and maintenance

Reviewed **2026-12-26** (Europe/Sofia) at [commit ff20cdab514b](https://github.com/SasaCetkovic/CodeNinja/tree/ff20cdab514ba5deb26d2d7798daf74ecb67bf6d`). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
