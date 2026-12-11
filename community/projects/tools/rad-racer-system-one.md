# system-one-rad-racer-driver by Máté Biczó (Jev drives Rad Racer on the NES through an FCEUX Lua bridge)

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

Lets a System One model play Rad Racer (NES) in the FCEUX emulator: a Lua script reads car position, speed, score and the cars in each lane from RAM and sends them over TCP to a Java server, which asks the model how to steer and whether to accelerate and sends back the buttons to hold. Defaults to `jev-latest` on `https://api.typesafe.ai`; any System One-compatible endpoint works.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/biczomate/system-one-rad-racer-driver) |
| Maintainer | [Máté Biczó (biczomate)](https://github.com/biczomate). Independently curated. |
| Format | Java 25 server (Gradle) + FCEUX Lua script |
| Requirements | Java 25+, FCEUX with Lua (and bash), your own Rad Racer ROM, and `SYSTEMONE_API_KEY` for TypeSafe. |
| License | No license file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`server/src/main/java/com/github/biczomate/radracerdriver/Main.java`](https://github.com/biczomate/system-one-rad-racer-driver/blob/6dadbcbc4f2f1aef806141c51719095c496fd626/server/src/main/java/com/github/biczomate/radracerdriver/Main.java) at the pinned commit. |

## When to use

- A playful, inspectable example of Jev making real-time control decisions from structured game state.
- Mismatch: anything competitive or production; game ROMs are not included.

## How it works

`Main.java` defaults `--url` to `https://api.typesafe.ai` and `--model` to `jev-latest`; `systemone/SystemOneClientImpl.java` posts the game state with steering and gas questions and maps the answers to joypad buttons. Integration evidence: [`server/src/main/java/com/github/biczomate/radracerdriver/Main.java`](https://github.com/biczomate/system-one-rad-racer-driver/blob/6dadbcbc4f2f1aef806141c51719095c496fd626/server/src/main/java/com/github/biczomate/radracerdriver/Main.java).

## Get started

Start the server on port 5000, then load the bridge script in FCEUX with the game open.

```sh
git clone https://github.com/biczomate/system-one-rad-racer-driver.git && cd system-one-rad-racer-driver/server
export SYSTEMONE_API_KEY=...
./gradlew run --args="--port 5000"
# FCEUX: File -> Lua -> New Lua Script Window -> fceux-script/bridge.lua
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (protocol, options): [github.com/biczomate/system-one-rad-racer-driver/blob/6dadbcbc4f2f1aef806141c51719095c496fd626/README.md](https://github.com/biczomate/system-one-rad-racer-driver/blob/6dadbcbc4f2f1aef806141c51719095c496fd626/README.md)
- System One client: [github.com/biczomate/system-one-rad-racer-driver/blob/6dadbcbc4f2f1aef806141c51719095c496fd626/server/src/main/java/com/github/biczomate/radracerdriver/systemone/SystemOneClientImpl.java](https://github.com/biczomate/system-one-rad-racer-driver/blob/6dadbcbc4f2f1aef806141c51719095c496fd626/server/src/main/java/com/github/biczomate/radracerdriver/systemone/SystemOneClientImpl.java)
- Bridge script: [github.com/biczomate/system-one-rad-racer-driver/blob/6dadbcbc4f2f1aef806141c51719095c496fd626/fceux-script/bridge.lua](https://github.com/biczomate/system-one-rad-racer-driver/blob/6dadbcbc4f2f1aef806141c51719095c496fd626/fceux-script/bridge.lua)

## Limits and data handling

Each game state (a few numbers, no images) goes to the configured endpoint; in `SYNC` mode the game waits for every answer, so latency sets the pace. No licence file, so no reuse grant from the author. First commit 2026-12-11.

## Review and maintenance

Reviewed **2026-12-12** (Europe/Sofia) at [commit 6dadbcbc4f2f](https://github.com/biczomate/system-one-rad-racer-driver/tree/6dadbcbc4f2f1aef806141c51719095c496fd626). Inspected the README, the repository root (no licence file) and `server/src/main/java/com/github/biczomate/radracerdriver/Main.java` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
