# Pic Lyric by Veda Javalagi (upload a photo and get songs from your own Spotify playlists whose lyrics mention what is in it)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Small local web app: it syncs the songs in the Spotify playlists you created, fetches their lyrics from LRCLIB, then asks Jev, in one image request, whether each thing your lyrics mention appears in the photo. Code shortlists songs that mention a detected thing (probability above 0.7), and a second Jev pass per song checks whether the lyrics refer to something in the photo; the top 3 win.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/vjavalagi/piclyric) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/vjavalagi/piclyric#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build; you supply your own TypeSafe/provider keys and any hosting costs. Checked 2026-12-01. |
| Jev evidence | [`app/questions.py`](https://github.com/vjavalagi/piclyric/blob/ed9e3eb6a06b2df40862695a1fbde279fee1e35b/app/questions.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Veda Javalagi](https://github.com/vjavalagi). Independently curated. |
| Format | Python FastAPI app |
| Platform and availability | Local FastAPI web app in the browser (runs on your machine at 127.0.0.1:8000); no hosted demo. |
| Jev's role | Detects which lyric objects appear in the photo, then re-ranks shortlisted songs; code does the matching and thresholds. |
| Requirements | Python 3.11+; a TypeSafe API key; a Spotify developer app (client ID and secret). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- People who want a playful way to find a song from their own library for a photo.
- Mismatch: music discovery beyond your own playlists.

## How it works

`app/questions.py` defines the image Noul questions (model `jev-latest`, with the `TypeSafe-Danger-Zone-Images` header) and `app/matcher.py` sends them through the official `typesafe-sdk` async client. Integration evidence: [`app/questions.py`](https://github.com/vjavalagi/piclyric/blob/ed9e3eb6a06b2df40862695a1fbde279fee1e35b/app/questions.py).

## Get started

Create the TypeSafe key and Spotify app, fill `.env`, then run the server and open 127.0.0.1.

```sh
git clone https://github.com/vjavalagi/piclyric && cd piclyric
python3.12 -m venv .venv && .venv/bin/pip install -r requirements.txt
cp .env.example .env   # TypeSafe + Spotify keys
.venv/bin/uvicorn app.main:app --reload
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Question wording and thresholds: [github.com/vjavalagi/piclyric/blob/main/app/questions.py](https://github.com/vjavalagi/piclyric/blob/main/app/questions.py)

## Limits and data handling

Your photo goes to TypeSafe; image input is marked experimental by TypeSafe. Your playlist list and lyrics are cached locally. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-01** (Europe/Sofia) at [commit ed9e3eb6a06b](https://github.com/vjavalagi/piclyric/tree/ed9e3eb6a06b2df40862695a1fbde279fee1e35b). Inspected the README, licence status (no licence file) and `app/questions.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
