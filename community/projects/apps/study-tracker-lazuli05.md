# Study Tracker by Lazuli05 (a local Windows app that watches your screen and optionally your webcam and has Jev label whether you are studying, distracted, on your phone or away)

[All projects](../README.md) · [Windows apps](README.md#windows-apps)

A Python app for Windows with a local web dashboard. Every 5 seconds it takes tiny grayscale thumbnails of the screen and webcam on your machine; only when something changes (window switch, mouse movement, new screen content, head movement) or a 90-second heartbeat is due does it send full images to Jev. Jev labels the screen (study material, distraction, other) and the desk (attentive, phone, looking away, away), and the dashboard shows study time, phone pickups, desk departures, top distracting apps and a 7-day trend against a daily goal. The maintainer estimates about $0.17 an hour.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Lazuli05/studytracker) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/Lazuli05/studytracker#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build; you supply your own TypeSafe/provider keys and any hosting costs. Checked 2026-12-07. |
| Jev evidence | [`tracker.py`](https://github.com/Lazuli05/studytracker/blob/bfe651d3204c6688d7c3af57f0c7e4c8037055db/tracker.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Lazuli05](https://github.com/Lazuli05). Independently curated. |
| Format | Python desktop script (mss, OpenCV) with a local HTML dashboard |
| Platform and availability | Windows 10/11 with Python 3.10+; dashboard on localhost. |
| Jev's role | Two choice questions per check: what is on screen, and (with a webcam) what the student at the desk is doing; the answers become the logged label for that sample. |
| Requirements | Windows, Python 3.10+, a TypeSafe API key; a webcam is optional. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Students who want an honest count of focused study time rather than a self-reported timer.
- Mismatch: anyone who cannot send screenshots or webcam frames to a cloud API, or shared computers.

## How it works

`tracker.py` posts the screen and webcam images as assets with choice questions to the endpoint in `config.json` (`https://api.typesafe.ai/v1/systemone`, model `jev-1.14.0`) and stores each label in a local SQLite database; unchanged samples reuse the previous answer. Integration evidence: [`tracker.py`](https://github.com/Lazuli05/studytracker/blob/bfe651d3204c6688d7c3af57f0c7e4c8037055db/tracker.py).

## Get started

Install the requirements, put your TypeSafe key in `apikey.txt` (or `JEV_API_KEY`) and run the tracker.

```sh
git clone https://github.com/Lazuli05/studytracker.git && cd studytracker
pip install -r requirements.txt
echo <your-key> > apikey.txt
python tracker.py   # dashboard opens on localhost
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Settings file: [github.com/Lazuli05/studytracker/blob/bfe651d3204c6688d7c3af57f0c7e4c8037055db/config.json](https://github.com/Lazuli05/studytracker/blob/bfe651d3204c6688d7c3af57f0c7e4c8037055db/config.json)
- Dashboard: [github.com/Lazuli05/studytracker/blob/bfe651d3204c6688d7c3af57f0c7e4c8037055db/dashboard.html](https://github.com/Lazuli05/studytracker/blob/bfe651d3204c6688d7c3af57f0c7e4c8037055db/dashboard.html)

## Limits and data handling

Screenshots and, if enabled, webcam frames go to TypeSafe with your key whenever something changes; images are not written to disk locally. Windows only. No licence file, so reuse rights are not granted.

## Review and maintenance

Reviewed **2026-12-07** (Europe/Sofia) at [commit bfe651d3204c](https://github.com/Lazuli05/studytracker/tree/bfe651d3204c6688d7c3af57f0c7e4c8037055db). Inspected the README, the repository root (no licence file) and `tracker.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
