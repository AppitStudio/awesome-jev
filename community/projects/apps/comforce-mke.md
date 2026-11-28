# ComForce MKE Community Hub by Blaze (MAIC Hacksgiving community-aid app; Jev is a second-opinion forum moderator and matches donated items)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Community response hub built at the 4th MAIC Hacksgiving hackathon (Milwaukee School of Engineering) with Community Task Force MKE: residents find aid, connect with volunteers and report needs, and coordinators organize the response. Jev is an optional second opinion: a Choice question over abuse categories for forum posts that passed local PII and keyword checks, and catalog matching for inventory items. It never gates a post by itself.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/BlazeXYZ/2026-MAIC-Hacksgiving) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/BlazeXYZ/2026-MAIC-Hacksgiving#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build; Gemini/OpenAI and TypeSafe keys are optional and yours. No public hosted version verified. Checked 2026-11-29. |
| Jev evidence | [`src/server/forums/jev.py`](https://github.com/BlazeXYZ/2026-MAIC-Hacksgiving/blob/975c5cfa2eb6427d6e53e52b2a3aa5a40bee339e/src/server/forums/jev.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Blaze](https://github.com/BlazeXYZ). Independently curated. |
| Format | Python (FastAPI) + React/TypeScript app |
| Platform and availability | Web plus Android/iOS shells (Capacitor); FastAPI backend. |
| Jev's role | Optional second-opinion moderator and inventory matcher; no key, mock mode or a failed call means no verdict and the local outcome stands. |
| Requirements | Python, Node.js, SQLite or PostgreSQL; optional TypeSafe, Gemini or OpenAI keys. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Community organizers and student teams looking at a cautious, optional use of a decision model in moderation.
- Mismatch: production moderation; the Jev path was tested against stubs.

## How it works

`src/server/forums/jev.py` scrubs contact details, caps length and posts the text to TypeSafe's `/v1/systemone` (`TYPESAFE_URL`/`TYPESAFE_MODEL` from config); `src/server/inventory/jev.py` does item matching. The author notes it was tested against stubs. Integration evidence: [`src/server/forums/jev.py`](https://github.com/BlazeXYZ/2026-MAIC-Hacksgiving/blob/975c5cfa2eb6427d6e53e52b2a3aa5a40bee339e/src/server/forums/jev.py).

## Get started

Run the FastAPI backend and Vite frontend locally; see the README.

```sh
git clone https://github.com/BlazeXYZ/2026-MAIC-Hacksgiving && cd 2026-MAIC-Hacksgiving
# backend (FastAPI) and frontend (Vite) setup: see README
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Project README: [github.com/BlazeXYZ/2026-MAIC-Hacksgiving#readme](https://github.com/BlazeXYZ/2026-MAIC-Hacksgiving#readme)

## Limits and data handling

Scrubbed post text goes to TypeSafe only when a key is set. This is MAIC Hacksgiving (Milwaukee), not the Fly.io event. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 975c5cfa2eb6](https://github.com/BlazeXYZ/2026-MAIC-Hacksgiving/tree/975c5cfa2eb6427d6e53e52b2a3aa5a40bee339e). Inspected the README and `src/server/forums/jev.py` at the pinned commit; no licence file present. Not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
