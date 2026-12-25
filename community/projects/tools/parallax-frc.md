# Parallax (FRC vision scouting)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Open-source vision scouting for FIRST Robotics Competition matches by Team 2102 that tracks robots in broadcast video, with hosted TypeSafe Jev as a bumper-number reader and judge option.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Ethan012097/frc-vision-scorer) |
| Maintainer | [Ethan012097](https://github.com/Ethan012097). Independently curated. |
| Format | Python vision pipeline with web showcase (AGPL-3.0) |
| Requirements | An NVIDIA, Apple Silicon or AMD GPU setup as listed in the README; The Blue Alliance key, Hugging Face token for SAM 3; `JEV_TYPESAFE_API_TOKEN` for hosted Jev reads. |
| License | [AGPL-3.0](https://github.com/Ethan012097/frc-vision-scorer/blob/a837314bd24f1235b4911fd2d91f25a2a3007de0/LICENSE). External project keeps its own license. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`web/jev_reader.py`](https://github.com/Ethan012097/frc-vision-scorer/blob/a837314bd24f1235b4911fd2d91f25a2a3007de0/web/jev_reader.py) at the pinned commit. |

## When to use

- You scout FRC matches and want robot paths and cycles extracted from broadcast video.
- You want to compare hosted Jev bumper reads with local vision models.

## How it works

Parallax follows all six robots in a match broadcast, reads bumper numbers and turns paths into scouting data. `web/jev_reader.py` sends bumper crops to TypeSafe Jev with the image header to read numbers, and hosted Jev is listed for judge calls on Apple Silicon and AMD setups. Integration evidence: [`web/jev_reader.py`](https://github.com/Ethan012097/frc-vision-scorer/blob/a837314bd24f1235b4911fd2d91f25a2a3007de0/web/jev_reader.py).

## Get started

Follow the [install guide](https://github.com/Ethan012097/frc-vision-scorer#install) for your hardware. Hosted Jev reads send image crops to TypeSafe and may incur charges. Not run on the review host.

## Examples and demos

- Jev bumper reader: [github.com/Ethan012097/frc-vision-scorer/blob/a837314bd24f1235b4911fd2d91f25a2a3007de0/web/jev_reader.py](https://github.com/Ethan012097/frc-vision-scorer/blob/a837314bd24f1235b4911fd2d91f25a2a3007de0/web/jev_reader.py)
- Benchmarks: [github.com/Ethan012097/frc-vision-scorer/blob/a837314bd24f1235b4911fd2d91f25a2a3007de0/benchmarks/RESULTS.md](https://github.com/Ethan012097/frc-vision-scorer/blob/a837314bd24f1235b4911fd2d91f25a2a3007de0/benchmarks/RESULTS.md)
- Project README: [github.com/Ethan012097/frc-vision-scorer/blob/a837314bd24f1235b4911fd2d91f25a2a3007de0/README.md](https://github.com/Ethan012097/frc-vision-scorer/blob/a837314bd24f1235b4911fd2d91f25a2a3007de0/README.md)

## Limits and data handling

Jev is one of several reader and judge options alongside local models. Full pipeline needs large model downloads and capable hardware.

## Review and maintenance

Reviewed **2026-12-25** (Europe/Sofia) at [commit a837314bd24f](https://github.com/Ethan012097/frc-vision-scorer/tree/a837314bd24f1235b4911fd2d91f25a2a3007de0). Inspected the upstream README, license file (`AGPL-3.0`), and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
