# Rone by Olivier Teissonnière (a Rust CLI, MCP server and local console for System One decision models such as Jev, Laya and Clef)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A single Rust binary that sends a state plus typed questions to any `/v1/systemone` endpoint and prints readable choices and probabilities. Questions live in reusable TOML presets (triage, compliance guardrails) that can be merged into one request; `rone mcp` serves the presets as MCP tools over stdio, `rone serve` opens a local web console for profiles, presets and test requests, and a deterministic mock server is included for tests. Profiles hold the base URL, model, API key (`env:VAR`) and a minimum confidence. The README names Jev alongside Laya and Clef; the built-in default points at a local LM Studio endpoint, so Jev use means adding a profile for TypeSafe.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/oteissonniere/rone) |
| Maintainer | [Olivier Teissonnière](https://github.com/oteissonniere). Independently curated. |
| Format | Rust CLI + MCP server + local web console |
| Requirements | macOS or Linux (release binaries or Homebrew tap) or a Rust toolchain; for Jev, a profile with `base_url = "https://api.typesafe.ai/v1"`, model `jev-latest` and a TypeSafe API key. |
| License | [MIT](https://github.com/oteissonniere/rone/blob/bc45454db97dd6f6e09e87d6d4c4059ed94a8de9/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/config.rs`](https://github.com/oteissonniere/rone/blob/bc45454db97dd6f6e09e87d6d4c4059ed94a8de9/src/config.rs) at the pinned commit. |

## When to use

- Developers who want to try and script System One questions from the shell, or expose presets to an agent as MCP tools.
- Mismatch: anyone expecting a Jev-preconfigured tool; you add the TypeSafe profile yourself.

## How it works

`src/config.rs` resolves profiles (base URL, model, bearer `api_key`) and the client posts `{base_url}/systemone` with the state and preset questions; the default profile is `http://localhost:1234/v1`, so TypeSafe Jev is a user-configured profile, not the default. Integration evidence: [`src/config.rs`](https://github.com/oteissonniere/rone/blob/bc45454db97dd6f6e09e87d6d4c4059ed94a8de9/src/config.rs).

## Get started

Install a release with the script (or Homebrew), add a TypeSafe profile to the config, then ask with a preset.

```sh
curl -fsSL https://raw.githubusercontent.com/oteissonniere/rone/main/scripts/install.sh | sh -s -- --dry-run   # inspect first
curl -fsSL https://raw.githubusercontent.com/oteissonniere/rone/main/scripts/install.sh | sh
# add a [profiles.jev] table with base_url, model and api_key = "env:TYPESAFE_API_KEY"
rone ask --preset triage --text "I was billed twice, please refund the duplicate."
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Example config: [github.com/oteissonniere/rone/blob/bc45454db97dd6f6e09e87d6d4c4059ed94a8de9/config.example.toml](https://github.com/oteissonniere/rone/blob/bc45454db97dd6f6e09e87d6d4c4059ed94a8de9/config.example.toml)
- Presets: [github.com/oteissonniere/rone/tree/bc45454db97dd6f6e09e87d6d4c4059ed94a8de9/presets](https://github.com/oteissonniere/rone/tree/bc45454db97dd6f6e09e87d6d4c4059ed94a8de9/presets)
- Releases: [github.com/oteissonniere/rone/releases](https://github.com/oteissonniere/rone/releases)

## Limits and data handling

Whatever state you send goes to the configured endpoint (TypeSafe when you use a Jev profile). The web console is local; the README notes API keys are never returned by the console API. Latest release at review: v0.4.3 (2026-12-08).

## Review and maintenance

Reviewed **2026-12-08** (Europe/Sofia) at [commit bc45454db97d](https://github.com/oteissonniere/rone/tree/bc45454db97dd6f6e09e87d6d4c4059ed94a8de9). Inspected the README, LICENSE and `src/config.rs` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
