# TerraBlind

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

Terraria mod for tModLoader that adds AI teammates which mine, fish, build and fight, using TypeSafe Jev or OpenAI Decisions for quick combat and movement choices.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Reisenbug/TerraBlind) |
| Maintainer | [Reisenbug](https://github.com/Reisenbug). Independently curated. |
| Format | Terraria game mod (C#, tModLoader) |
| Requirements | Terraria 1.4.4.9 and tModLoader 2026.10.3.1; a signed-in local Codex CLI or a compatible tool-calling API for the main model; a TypeSafe or OpenAI Decisions key for decision features. |
| License | [MIT](https://github.com/Reisenbug/TerraBlind/blob/6273a1208a614323d807c226dfcffdb8e870fe00/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [Agent/ScriptDecision.cs](https://github.com/Reisenbug/TerraBlind/blob/6273a1208a614323d807c226dfcffdb8e870fe00/Agent/ScriptDecision.cs), [Jev/Fight/JevCombat.cs](https://github.com/Reisenbug/TerraBlind/blob/6273a1208a614323d807c226dfcffdb8e870fe00/Jev/Fight/JevCombat.cs) at the pinned commit. |

## When to use

- You want AI companions in a single-player Terraria world that follow natural-language instructions.
- You want to study how a slow planning model and fast typed decisions can share control of a real-time game.

## How it works

A main language model plans tasks and writes action scripts. With Decision enabled, Jev or OpenAI Decisions makes the fast choices: who responds in chat, whether to detour for resources, what equipment to use and how to move in a fight. Local code still handles navigation, aiming and collision forecasts, and the game checks whether a task actually succeeded. Integration evidence: [Agent/ScriptDecision.cs](https://github.com/Reisenbug/TerraBlind/blob/6273a1208a614323d807c226dfcffdb8e870fe00/Agent/ScriptDecision.cs), [Jev/Fight/JevCombat.cs](https://github.com/Reisenbug/TerraBlind/blob/6273a1208a614323d807c226dfcffdb8e870fe00/Jev/Fight/JevCombat.cs) at the pinned commit.

## Get started

Back up your characters and worlds, download TerraBlind.tmod from the project's GitHub release (v2.1.0 at review time), put it in tModLoader's Mods directory and enable it. Configure the main model in Mod Configuration, then turn on Enable Decision and enter a decision-model key. To force TypeSafe, set TERRABLIND_DECISION_PROVIDER=typesafe and provide TYPESAFE_API_KEY or enter the key in the mod config. In single-player, create a bot and tell it to follow you. Live decisions may incur provider charges.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/Reisenbug/TerraBlind/blob/6273a1208a614323d807c226dfcffdb8e870fe00/README.md)
- docs/PLAYING.md: [docs/PLAYING.md](https://github.com/Reisenbug/TerraBlind/blob/6273a1208a614323d807c226dfcffdb8e870fe00/docs/PLAYING.md)
- CAPABILITIES.md: [CAPABILITIES.md](https://github.com/Reisenbug/TerraBlind/blob/6273a1208a614323d807c226dfcffdb8e870fe00/CAPABILITIES.md)
- Jev integration: [Agent/ScriptDecision.cs](https://github.com/Reisenbug/TerraBlind/blob/6273a1208a614323d807c226dfcffdb8e870fe00/Agent/ScriptDecision.cs)
- Jev integration: [Jev/Fight/JevCombat.cs](https://github.com/Reisenbug/TerraBlind/blob/6273a1208a614323d807c226dfcffdb8e870fe00/Jev/Fight/JevCombat.cs)

## Limits and data handling

An OpenAI Decisions key, if present, takes priority unless the provider is set explicitly; without any decision model, bots can still chat and take tasks. The author describes reliability and recovery in long tasks as ongoing work. Game state and chat are sent to the configured model providers. Keys entered in Mod Config are stored in plain text, so remove them before sharing settings.

## Review and maintenance

Reviewed **2026-12-29** (Europe/Sofia) at [commit 6273a1208a61](https://github.com/Reisenbug/TerraBlind/tree/6273a1208a614323d807c226dfcffdb8e870fe00). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
