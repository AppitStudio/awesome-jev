# Does Jev Speak Portuguese? (jev-polyglot)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Reproducible paired evaluation of TypeSafe Jev (jev-1.16.0) in Brazilian Portuguese versus English on agent decision tasks, crossing case language with label-code language, with cases, answer key, frozen questions and raw results included.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/md-augustolinhares/jev-polyglot) |
| Maintainer | [md-augustolinhares](https://github.com/md-augustolinhares). Independently curated. |
| Format | Python evaluation scripts and data (MIT) |
| Requirements | Python 3; a TypeSafe API key to rerun live calls. |
| License | [MIT](https://github.com/md-augustolinhares/jev-polyglot/blob/2cd60dc948d654b3f7ed5db8a7a0d489813197a9/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [src/run.py](https://github.com/md-augustolinhares/jev-polyglot/blob/2cd60dc948d654b3f7ed5db8a7a0d489813197a9/src/run.py) at the pinned commit. |

## When to use

- You want evidence on whether Jev handles Brazilian Portuguese agent decisions like English ones.
- You want a reusable paired-language evaluation design for decision models.

## How it works

src/run.py pins jev-1.16.0 and sends 170 invented cases, each mirrored in Portuguese and English, as typed decision questions; it records answers, confidence, tokens and latency, and is resumable. Integration evidence: [src/run.py](https://github.com/md-augustolinhares/jev-polyglot/blob/2cd60dc948d654b3f7ed5db8a7a0d489813197a9/src/run.py) at the pinned commit.

## Get started

```sh
python3 src/run.py --types pedido,sustentacao --languages pt,en --output data/results.json
```

Rerunning makes live calls. Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/md-augustolinhares/jev-polyglot/blob/2cd60dc948d654b3f7ed5db8a7a0d489813197a9/README.md)
- METHOD.md: [METHOD.md](https://github.com/md-augustolinhares/jev-polyglot/blob/2cd60dc948d654b3f7ed5db8a7a0d489813197a9/METHOD.md)
- Jev integration: [src/run.py](https://github.com/md-augustolinhares/jev-polyglot/blob/2cd60dc948d654b3f7ed5db8a7a0d489813197a9/src/run.py)

## Limits and data handling

Results are the author's own run on 26 December 2026 for jev-1.16.0 and a small synthetic case set; they are not independently reproduced here and will age as the model changes.

## Review and maintenance

Reviewed **2026-12-27** (Europe/Sofia) at [commit 2cd60dc948d6](https://github.com/md-augustolinhares/jev-polyglot/tree/2cd60dc948d654b3f7ed5db8a7a0d489813197a9). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
