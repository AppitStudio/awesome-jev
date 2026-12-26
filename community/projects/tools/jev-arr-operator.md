# JevArrOperator

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Sidecar for Sonarr and Radarr that uses Jev to decide what a waiting download actually is, then either performs the import or blocklists the release and searches again.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/grdnkln/JevArrOperator) |
| Maintainer | [grdnkln](https://github.com/grdnkln). Independently curated. |
| Format | Python sidecar with web UI, Docker (no LICENSE file) |
| Requirements | Docker or Python, Sonarr/Radarr URLs and API keys, and a Jev API key. |
| License | **Unspecified**: no LICENSE file at the reviewed commit. Do not assume OSI terms. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [app/jev/client.py](https://github.com/grdnkln/JevArrOperator/blob/0c70e2c95a4bf3fb381f9523c2cffc5f606cbbfa/app/jev/client.py), [app/jev/mapping.py](https://github.com/grdnkln/JevArrOperator/blob/0c70e2c95a4bf3fb381f9523c2cffc5f606cbbfa/app/jev/mapping.py) at the pinned commit. |

## When to use

- You run Sonarr or Radarr and want stuck imports assessed automatically.
- You want an example of Jev mapping files to episodes with code enforcing safety checks.

## How it works

Code groups queue items, probes files with ffprobe and rejects executables, samples and unreadable video; Jev maps episode files, including title matching when filename numbers differ. Code imports confirmed maps or blocklists bad downloads, and leaves items alone when Jev fails. Integration evidence: [app/jev/client.py](https://github.com/grdnkln/JevArrOperator/blob/0c70e2c95a4bf3fb381f9523c2cffc5f606cbbfa/app/jev/client.py), [app/jev/mapping.py](https://github.com/grdnkln/JevArrOperator/blob/0c70e2c95a4bf3fb381f9523c2cffc5f606cbbfa/app/jev/mapping.py) at the pinned commit.

## Get started

```sh
docker compose up --build   # UI on port 8787
```

Jobs run only when started from the web UI. Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/grdnkln/JevArrOperator/blob/0c70e2c95a4bf3fb381f9523c2cffc5f606cbbfa/README.md)
- Jev integration: [app/jev/client.py](https://github.com/grdnkln/JevArrOperator/blob/0c70e2c95a4bf3fb381f9523c2cffc5f606cbbfa/app/jev/client.py)
- Jev integration: [app/jev/mapping.py](https://github.com/grdnkln/JevArrOperator/blob/0c70e2c95a4bf3fb381f9523c2cffc5f606cbbfa/app/jev/mapping.py)

## Limits and data handling

No LICENSE file, so reuse terms are unverified. File and episode details are sent to TypeSafe through typesafe-sdk. A scheduler is only a stub.

## Review and maintenance

Reviewed **2026-12-26** (Europe/Sofia) at [commit 0c70e2c95a4b](https://github.com/grdnkln/JevArrOperator/tree/0c70e2c95a4bf3fb381f9523c2cffc5f606cbbfa). Inspected the upstream README, repository file list (no LICENSE file), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
