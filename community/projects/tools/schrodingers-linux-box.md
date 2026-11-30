# Schrödinger's Linux Box by ashu (detonation lab on a Fly.io Sprite: traces suspicious scripts, files or URLs, Jev scores the behaviour, then the VM wipes itself)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Hackathon security agent that runs inside a Firecracker-isolated Fly.io Sprite: drop in a sketchy script, file or URL and it detonates or fetches it in a sandbox, traces it with `strace` and a filesystem diff against a clean checkpoint, and asks Jev for a threat class (benign, credential theft, persistence, prompt injection), a paranoia score and wipe decisions. Gemini (or Ollama Cloud / OpenRouter) writes a tongue-in-cheek forensic dossier, Pinecone keeps threat fingerprints across wipes, Box can archive dossiers, and the Sprite restores its own disk from the clean checkpoint. Keys come only from Sprites connectors; a heuristic stands in when the TypeSafe connector is missing.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/ashukirtania/schrodingers-linux-box) |
| Maintainer | [ashu](https://github.com/ashukirtania). Independently curated. |
| Format | Python 3 (standard library) server for Fly.io Sprites |
| Requirements | A Fly.io Sprite with connectors for TypeSafe and optionally Gemini/Ollama Cloud/OpenRouter, Pinecone, Apify and Box. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`connectors.py`](https://github.com/ashukirtania/schrodingers-linux-box/blob/631b623d9f94641843b0f71b4b8eae702c6938c6/connectors.py) at the pinned commit. |

## When to use

- Developers curious how a disposable microVM, checkpoints and a decision model combine for quick triage of suspicious artefacts.
- Mismatch: production malware analysis; it is a hackathon demo with a playful persona.

## How it works

`connectors.py` `score_with_jev()` posts sandbox telemetry to `/v1/systemone` with `jev-latest` through the Sprites connector gateway, with Choice, Score and Noul questions about threat class, paranoia and exfiltration. Integration evidence: [`connectors.py`](https://github.com/ashukirtania/schrodingers-linux-box/blob/631b623d9f94641843b0f71b4b8eae702c6938c6/connectors.py).

## Get started

Deploy to your own Sprite with the script, then grant connector access in the Fly dashboard.

```sh
git clone https://github.com/ashukirtania/schrodingers-linux-box && cd schrodingers-linux-box
sprite login
./deploy_sprite.sh schrodingers-box
python3 -m unittest discover -s tests -v   # local tests
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Live demo Sprite: [schrodingers-box-bgrcr.sprites.app](https://schrodingers-box-bgrcr.sprites.app)

## Limits and data handling

It executes untrusted specimens: deploy it only to a disposable Sprite, never run detonations on your own machine, and keep custom execution off (`ENABLE_CUSTOM_EXEC=0`, the default) on any public URL. Telemetry goes to TypeSafe, the dossier model and Pinecone. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-30** (Europe/Sofia) at [commit 631b623d9f94](https://github.com/ashukirtania/schrodingers-linux-box/tree/631b623d9f94641843b0f71b4b8eae702c6938c6). Inspected the README, licence status (no licence file) and `connectors.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
