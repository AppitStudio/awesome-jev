# YoJo by Tiago Caldeira et al. (You Only Jev Once: research code that checks OpenStreetMap road attributes against dashcam video with one Jev call per frame)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Code, question sets, maps and paper source for the preprint "YoJo: Low-Cost Verification and Correction of Road Map Attributes from Driving Video". Each selected dashcam frame gets one typed Jev call that returns road type, lanes, speed limit, signs, lights and scene with confidences; OCR re-reads visible speed signs and a cascade keeps the more confident answer. Frames are matched to OpenStreetMap ways with a phone GPS track, producing a short list of proposed corrections and filled gaps for a person to confirm before any OSM edit.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/docilio/yojo) |
| Maintainer | [docilio](https://github.com/docilio) (Tiago Caldeira et al.). Independently curated. |
| Format | Python research pipeline + LaTeX paper source |
| Requirements | Python 3 with numpy, pandas, OpenCV, osmnx, RapidOCR and ultralytics, ffmpeg, your own dashcam video and GPX track, and a TypeSafe API key (a `--mock` mode runs offline). |
| License | [MIT](https://github.com/docilio/yojo/blob/00c9648053635d71e3226bb537de6dddeccdcfe1/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/drive_probe.py`](https://github.com/docilio/yojo/blob/00c9648053635d71e3226bb537de6dddeccdcfe1/src/drive_probe.py) at the pinned commit. |

## When to use

- Mapping and autonomy researchers who want a cheap way to flag outdated speed limits and road attributes from ordinary dashcam drives.
- Mismatch: automatic OSM editing; every correction needs a person to confirm it.

## How it works

`src/drive_probe.py` sends each frame with the question set from `questions/` to `${TYPESAFE_BASE_URL:-https://api.typesafe.ai}/v1/systemone` (default model `jev-1.14.0`), caching answers in a ledger keyed by request hash; later scripts run OCR and compare the answers with OSM ways. Integration evidence: [`src/drive_probe.py`](https://github.com/docilio/yojo/blob/00c9648053635d71e3226bb537de6dddeccdcfe1/src/drive_probe.py).

## Get started

Install the Python dependencies and ffmpeg, set your key, then follow the README's reproduce-a-drive steps.

```sh
git clone https://github.com/docilio/yojo.git && cd yojo/src
export TYPESAFE_API_KEY=...
python3 gpx_sync.py --video GX010123.MP4 --gpx track.gpx
python3 drive_probe.py ask --out run5 --model jev-1.14.0 --workers 8 --max-calls 500
# or: python3 drive_probe.py ask --out run --mock
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Route planner experiment: [github.com/docilio/yojo/blob/00c9648053635d71e3226bb537de6dddeccdcfe1/planner/yojo_planner_exp.py](https://github.com/docilio/yojo/blob/00c9648053635d71e3226bb537de6dddeccdcfe1/planner/yojo_planner_exp.py)
- Paper source: [github.com/docilio/yojo/blob/00c9648053635d71e3226bb537de6dddeccdcfe1/paper/jev_video_v45.tex](https://github.com/docilio/yojo/blob/00c9648053635d71e3226bb537de6dddeccdcfe1/paper/jev_video_v45.tex)

## Limits and data handling

Dashcam frames are sent to TypeSafe, so faces and number plates in them leave your machine. Results are from the authors' own drives in a preprint, not peer reviewed. Follow OpenStreetMap's editing rules when submitting corrections.

## Review and maintenance

Reviewed **2026-12-07** (Europe/Sofia) at [commit 00c964805363](https://github.com/docilio/yojo/tree/00c9648053635d71e3226bb537de6dddeccdcfe1). Inspected the README, LICENSE and `src/drive_probe.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
