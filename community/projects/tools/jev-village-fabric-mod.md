# Jev Village by onlynextstep (Minecraft Fabric mod where Jev villagers answer a DeepSeek chief's job and food offers)

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

A Fabric mod for Minecraft Java 1.21.1 that tracks villagers' work, meals and physical emeralds with a live HUD. It runs locally with rules and no key; in the optional live experiment a DeepSeek village chief makes hiring and trade offers and Jev decides how each villager responds. Ships as a mod JAR and an importable `.mrpack`. Not related to the listed Hearth project.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/onlynextstep/jev-village) |
| Maintainer | [onlynextstep](https://github.com/onlynextstep). Independently curated. |
| Format | Java Fabric mod (JAR and Modrinth modpack) |
| Requirements | Minecraft Java 1.21.1 with Fabric (or the `.mrpack` in Modrinth App / Prism Launcher); a TypeSafe key and a DeepSeek key only for the live experiment; JDK 21 to build. |
| License | [MIT](https://github.com/onlynextstep/jev-village/blob/b0255614b57f8b89a9f6ebebc098463f629a8272/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/main/java/dev/zyzy/jev/network/JevHttpClient.java`](https://github.com/onlynextstep/jev-village/blob/b0255614b57f8b89a9f6ebebc098463f629a8272/src/main/java/dev/zyzy/jev/network/JevHttpClient.java) at the pinned commit. |

## When to use

- Watching a small, observable villager economy where model decisions and fallbacks are labelled live.
- Mismatch: survival servers you care about; the README calls it an experimental release and says to use a disposable world.

## How it works

Villager observations (position, inventory, hunger, the offer on the table) are packed into typed questions; `JevHttpClient` posts them to TypeSafe's System One API and the mod applies the chosen action, falling back to local rules when a call fails or a per-save limit is reached. The HUD labels each action as vanilla, local rule, model decision or fallback. Integration evidence: [`src/main/java/dev/zyzy/jev/network/JevHttpClient.java`](https://github.com/onlynextstep/jev-village/blob/b0255614b57f8b89a9f6ebebc098463f629a8272/src/main/java/dev/zyzy/jev/network/JevHttpClient.java).

## Get started

Import the release modpack, create a Superflat creative world, then run the setup function and HUD commands.

```sh
# Modrinth App / Prism Launcher: import jev-village-0.2.1.mrpack from the v0.2.1 release
/function jev_lab:setup
/jev town
/jev hud village
# build from source: ./gradlew build
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Village lab guide: [github.com/onlynextstep/jev-village/blob/b0255614b57f8b89a9f6ebebc098463f629a8272/docs/village-lab.md](https://github.com/onlynextstep/jev-village/blob/b0255614b57f8b89a9f6ebebc098463f629a8272/docs/village-lab.md)
- Field notes: [github.com/onlynextstep/jev-village/blob/b0255614b57f8b89a9f6ebebc098463f629a8272/docs/field-notes.md](https://github.com/onlynextstep/jev-village/blob/b0255614b57f8b89a9f6ebebc098463f629a8272/docs/field-notes.md)
- Release v0.2.1: [github.com/onlynextstep/jev-village/releases/tag/v0.2.1](https://github.com/onlynextstep/jev-village/releases/tag/v0.2.1)

## Limits and data handling

Remote decisions are optional and billable, and each of the three channels defaults to unlimited requests once enabled; set the per-save limits first. Requests can include positions, resident IDs, inventories and offers. The chief's side goes to DeepSeek. Not an official Minecraft product.

## Review and maintenance

Reviewed **2026-12-13** (Europe/Sofia) at [commit b0255614b57f](https://github.com/onlynextstep/jev-village/tree/b0255614b57f8b89a9f6ebebc098463f629a8272). Inspected the README, LICENSE and `src/main/java/dev/zyzy/jev/network/JevHttpClient.java` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
