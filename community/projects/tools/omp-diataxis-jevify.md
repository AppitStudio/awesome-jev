# omp-diataxis-jevify by Eric Juta (Oh My Pi plugin for Diátaxis documentation audits: Jev classifies pages by quadrant, flags mixed-mode pages and checks doc claims against code)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Oh My Pi plugin with two skills: a Diátaxis-Jevify skill built on ericjuta/omp-jevify and a vendored Diátaxis agent skill. Deterministic pre-checks run first; then frozen rubrics go to Jev through the host's `judge_batch` to classify each page as tutorial, how-to, reference or explanation, detect anti-patterns, plan splits for mixed pages, and pair each documentation claim with the code span that decides it (`supported`, `contradicted`, `stale` or `insufficient`). Refusals are treated as valid results, and an audit summary names the quadrants a docs folder is missing.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/ericjuta/omp-diataxis-jevify) |
| Maintainer | Eric Juta ([ericjuta](https://github.com/ericjuta)). Independently curated. |
| Format | Oh My Pi plugin (skills plus a Python harness) |
| Requirements | Oh My Pi with an eval kernel that provides `judge_batch` (Jev); Python standard library for the offline parts. |
| License | [MIT and CC-BY-SA-4.0](https://github.com/ericjuta/omp-diataxis-jevify/blob/17af5d18d456a747cfea257d853cfd6bea35b0ae/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`skills/omp-diataxis-jevify/jevify.py`](https://github.com/ericjuta/omp-diataxis-jevify/blob/17af5d18d456a747cfea257d853cfd6bea35b0ae/skills/omp-diataxis-jevify/jevify.py) at the pinned commit. |

## When to use

- Doc maintainers who want cheap, repeatable quadrant lints and drift checks over a whole docs folder.
- Mismatch: writing docs; it classifies and checks, and quadrant labels are a lint on prose, not a quality score.

## How it works

`skills/omp-diataxis-jevify/jevify.py` packs rubric questions into Jev batches, enforcing limits measured on the jev-1.13 route (about 32k tokens per state, 255 choice labels), and submits them through the kernel's `judge_batch`. Integration evidence: [`skills/omp-diataxis-jevify/jevify.py`](https://github.com/ericjuta/omp-diataxis-jevify/blob/17af5d18d456a747cfea257d853cfd6bea35b0ae/skills/omp-diataxis-jevify/jevify.py).

## Get started

Install the plugin in Oh My Pi, then follow the how-to for a docs-folder audit.

```sh
omp plugin install 'git+https://github.com/ericjuta/omp-diataxis-jevify.git#v0.3.0'
# in an Oh My Pi eval kernel:
# %load skill://omp-diataxis-jevify/diataxis_jevify.py
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- How-to: check docs for drift: [github.com/ericjuta/omp-diataxis-jevify/blob/main/docs/how-to/check-docs-for-drift.md](https://github.com/ericjuta/omp-diataxis-jevify/blob/main/docs/how-to/check-docs-for-drift.md)

## Limits and data handling

Doc text and code spans go to Jev through the Oh My Pi host. Code and harness are MIT; the Diátaxis-derived rubrics, skill text and references are CC-BY-SA-4.0.

## Review and maintenance

Reviewed **2026-12-01** (Europe/Sofia) at [commit 17af5d18d456](https://github.com/ericjuta/omp-diataxis-jevify/tree/17af5d18d456a747cfea257d853cfd6bea35b0ae). Inspected the README, LICENSE and `skills/omp-diataxis-jevify/jevify.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
