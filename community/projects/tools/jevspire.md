# JevSpire

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

Linux mod for Slay the Spire 2 that highlights suggested moves, using Jev for boss fights and decisions outside combat.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/DustyPolk/jevspire) |
| Maintainer | [DustyPolk](https://github.com/DustyPolk). Independently curated. |
| Format | C# game mod |
| Requirements | Linux, Slay the Spire 2 v0.111.1 or later, .NET SDK 9 or later, and an optional TypeSafe API key. |
| License | [MIT](https://github.com/DustyPolk/jevspire/blob/65a531a6309ecbd2b033287936de71b7bab7fbca/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [src/Core/JevClient.cs](https://github.com/DustyPolk/jevspire/blob/65a531a6309ecbd2b033287936de71b7bab7fbca/src/Core/JevClient.cs) at the pinned commit. |

## When to use

- You want in-game advice for combat, map routes and card rewards in Slay the Spire 2.
- You want to study how local search can be combined with decision-model judgments.

## How it works

The mod reads visible game state and simulates combat lines locally, combining those results with values derived from shared player runs. Jev (jev-1.16.0) chooses among the best options in boss fights and on map, reward, shop, rest and event screens. Each choice is asked twice with reversed option order. Ordinary fights use the local planner. Integration evidence: [src/Core/JevClient.cs](https://github.com/DustyPolk/jevspire/blob/65a531a6309ecbd2b033287936de71b7bab7fbca/src/Core/JevClient.cs) at the pinned commit.

## Get started

From a fresh checkout location:

```sh
git clone https://github.com/DustyPolk/jevspire.git
cd jevspire
```

To enable Jev, create ~/.config/jevspire/env containing TYPESAFE_API_KEY and restrict it with chmod 600; live calls may incur charges. Run `./install.sh`, set STS2_DIR if the Steam installation is not found, and choose Load Mods when starting the game.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/DustyPolk/jevspire/blob/65a531a6309ecbd2b033287936de71b7bab7fbca/README.md)
- tests/README.md: [tests/README.md](https://github.com/DustyPolk/jevspire/blob/65a531a6309ecbd2b033287936de71b7bab7fbca/tests/README.md)
- tests/Core.Tests/ClientTests.cs: [tests/Core.Tests/ClientTests.cs](https://github.com/DustyPolk/jevspire/blob/65a531a6309ecbd2b033287936de71b7bab7fbca/tests/Core.Tests/ClientTests.cs)
- Jev integration: [src/Core/JevClient.cs](https://github.com/DustyPolk/jevspire/blob/65a531a6309ecbd2b033287936de71b7bab7fbca/src/Core/JevClient.cs)

## Limits and data handling

The mod only marks advice and is disabled in multiplayer. It falls back to local choices when Jev is unavailable or returns unreadable answers. With a key, run state is sent to TypeSafe; decisions are also logged locally. Modded play uses separate saves. Unofficial fan project; the game is a separate purchase.

## Review and maintenance

Reviewed **2027-01-02** (Europe/Sofia) at [commit 65a531a6309e](https://github.com/DustyPolk/jevspire/tree/65a531a6309ecbd2b033287936de71b7bab7fbca). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm ci and npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
