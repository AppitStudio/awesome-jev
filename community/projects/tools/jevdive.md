# JevDive

[All projects](../README.md) · [Browser and computer use](README.md#browser-and-computer-use)

Windows desktop agent driven by System One decision models (TypeSafe Jev, Kev, Drex, Cua-S1) through CUA Driver, with optional voice call mode.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/DrGekoz/JevDive) |
| Maintainer | [DrGekoz](https://github.com/DrGekoz). Independently curated. |
| Format | Python & Rust Windows desktop agent (MIT) |
| Requirements | Windows 10/11, Python 3.10+, Rust/Tauri for the desktop shell, and a TypeSafe API key (or a local/OpenRouter System One endpoint). |
| License | [MIT](https://github.com/DrGekoz/JevDive/blob/f8f3f03d2355be1a0f7a7b5d2ed11916f402650a/LICENSE). External project keeps its own license. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jevdive/decision/typesafe.py`](https://github.com/DrGekoz/JevDive/blob/f8f3f03d2355be1a0f7a7b5d2ed11916f402650a/src/jevdive/decision/typesafe.py) at the pinned commit. |

## When to use

- You want a Windows desktop agent that delegates step-by-step UI action selection to TypeSafe Jev or compatible System One decision models.
- You want a multi-provider decision-model desktop harness comparing cloud Jev with local System One models over CUA Driver.

## How it works

JevDive observes the Windows desktop via CUA Driver and calls a System One decision model (`src/jevdive/decision/typesafe.py` for TypeSafe Jev, plus adapters for Kev, Drex, and OpenJev) to choose UI actions and gate execution, with an optional desktop UI and voice call mode. Integration evidence: [`src/jevdive/decision/typesafe.py`](https://github.com/DrGekoz/JevDive/blob/f8f3f03d2355be1a0f7a7b5d2ed11916f402650a/src/jevdive/decision/typesafe.py).

## Get started

```sh
git clone https://github.com/DrGekoz/JevDive.git
cd JevDive
python -m venv .venv
# Windows: .venv\Scripts\activate
pip install -e ".[dev,typesafe]"
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/DrGekoz/JevDive/blob/f8f3f03d2355be1a0f7a7b5d2ed11916f402650a/src/jevdive/decision/typesafe.py](https://github.com/DrGekoz/JevDive/blob/f8f3f03d2355be1a0f7a7b5d2ed11916f402650a/src/jevdive/decision/typesafe.py)
- Project README: [github.com/DrGekoz/JevDive/blob/f8f3f03d2355be1a0f7a7b5d2ed11916f402650a/README.md](https://github.com/DrGekoz/JevDive/blob/f8f3f03d2355be1a0f7a7b5d2ed11916f402650a/README.md)

## Limits and data handling

Targets Windows desktop automation and captures screen state that is sent to the configured decision provider (such as TypeSafe or OpenRouter), which may incur API charges; test in an isolated account or VM first. Author claims and benchmarks were not reproduced on the review host.

## Review and maintenance

Reviewed **2026-12-23** (Europe/Sofia) at [commit f8f3f03d2355](https://github.com/DrGekoz/JevDive/tree/f8f3f03d2355be1a0f7a7b5d2ed11916f402650a). Inspected the upstream README, license file (`MIT`), and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
