# jev-video-bisect

[All projects](../README.md) · [Search and retrieval](README.md#search-and-retrieval)

Command-line tool that finds when an item disappears from fixed-camera video by binary search, asking TypeSafe Jev a yes/no question about selected frames.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/tanmay958/jev-video-bisect) |
| Maintainer | [tanmay958](https://github.com/tanmay958). Independently curated. |
| Format | CLI (Python) |
| Requirements | Python 3.9+ with PyAV and Pillow (installed as dependencies); TYPESAFE_API_KEY for live searches. |
| License | [MIT](https://github.com/tanmay958/jev-video-bisect/blob/fd7fac95825af114eccaaf390a6cb7a3f4c920f6/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [src/jev_video_bisect/judge.py](https://github.com/tanmay958/jev-video-bisect/blob/fd7fac95825af114eccaaf390a6cb7a3f4c920f6/src/jev_video_bisect/judge.py), [src/jev_video_bisect/search.py](https://github.com/tanmay958/jev-video-bisect/blob/fd7fac95825af114eccaaf390a6cb7a3f4c920f6/src/jev_video_bisect/search.py) at the pinned commit. |

## When to use

- You need to locate the moment a specific object was removed from hours of stationary camera footage.
- You want to adapt binary search to other yes/no questions about a single change in a video.

## How it works

The tool checks the first and last seconds, then repeatedly sends a middle frame to Jev (jev-1.16.0) with the user's question. After finding a transition, it checks frames at increasing intervals in case the item was only briefly blocked. A bounding box can zoom in on a small item. Integration evidence: [src/jev_video_bisect/judge.py](https://github.com/tanmay958/jev-video-bisect/blob/fd7fac95825af114eccaaf390a6cb7a3f4c920f6/src/jev_video_bisect/judge.py), [src/jev_video_bisect/search.py](https://github.com/tanmay958/jev-video-bisect/blob/fd7fac95825af114eccaaf390a6cb7a3f4c920f6/src/jev_video_bisect/search.py) at the pinned commit.

## Get started

Install from the repository:

```sh
git clone https://github.com/tanmay958/jev-video-bisect
cd jev-video-bisect
pip install -e .
```

Live search (sends frames to TypeSafe and may incur charges): set TYPESAFE_API_KEY, then run:

```sh
jev-video-bisect lobby.avi "Is there a laptop on the round table near the doors?" --save out
```

It prints each checked second with a probability and the estimated disappearance time.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/tanmay958/jev-video-bisect/blob/fd7fac95825af114eccaaf390a6cb7a3f4c920f6/README.md)
- tests/test_search.py: [tests/test_search.py](https://github.com/tanmay958/jev-video-bisect/blob/fd7fac95825af114eccaaf390a6cb7a3f4c920f6/tests/test_search.py)
- Jev integration: [src/jev_video_bisect/judge.py](https://github.com/tanmay958/jev-video-bisect/blob/fd7fac95825af114eccaaf390a6cb7a3f4c920f6/src/jev_video_bisect/judge.py)
- Jev integration: [src/jev_video_bisect/search.py](https://github.com/tanmay958/jev-video-bisect/blob/fd7fac95825af114eccaaf390a6cb7a3f4c920f6/src/jev_video_bisect/search.py)

## Limits and data handling

Requires a fixed camera and an item that disappears and stays gone; long occlusions can still produce a wrong time. Every inspected frame goes to TypeSafe. The upstream README notes that TypeSafe describes Jev image support as not ready for production; the code enables images with the TypeSafe-Danger-Zone-Images header. The author's evaluation covers only a few clips.

## Review and maintenance

Reviewed **2026-12-29** (Europe/Sofia) at [commit fd7fac95825a](https://github.com/tanmay958/jev-video-bisect/tree/fd7fac95825af114eccaaf390a6cb7a3f4c920f6). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
