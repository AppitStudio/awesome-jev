# jev-detect-ai

[All projects](../README.md) · [Command-line apps](README.md#command-line-apps)

Zero-dependency Python CLI and agent skill that pairs `jev-1.16.0` prose/rhetorical screening with deterministic writing-tell checks.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/RickTorresJr/jev-detect-ai) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/RickTorresJr/jev-detect-ai#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build (MIT); `--local` runs deterministic checks offline, and live Jev screening uses your own `TYPESAFE_API_KEY`. Checked 2026-12-19. |
| Jev evidence | [`scripts/jev_detect_ai.py`](https://github.com/RickTorresJr/jev-detect-ai/blob/5a0734d6194253773d3fad91cd39a2b757147675/scripts/jev_detect_ai.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [RickTorresJr](https://github.com/RickTorresJr). Independently curated. |
| Format | Zero-dependency Python CLI and agent skill (MIT) |
| Platform and availability | Cross-platform CLI (Python 3.10+ standard library only) |
| Jev's role | Runs two-stage `jev-1.16.0` prose, polish, and rhetorical-contrast screening while Python handles literal pattern rules, budget caps, and `--local` offline checks. |
| Requirements | Python 3.10+ (stdlib only); `TYPESAFE_API_KEY` required unless running with `--local`. |
| License | [MIT](https://github.com/RickTorresJr/jev-detect-ai/blob/5a0734d6194253773d3fad91cd39a2b757147675/LICENSE) |

## When to use

- You want to flag AI-sounding sentences and paragraphs (`fix` / `warn`) in drafts without rewriting your prose.
- You want calibrated cutoffs by `--kind` (`newsletter`, `post`, `email`, `message`, `review`, `general`) plus an offline `--local` mode.

## How it works

Separates literal pattern matching (`scripts/jev_detect_ai_rules.py`) from prose judgment (`scripts/jev_detect_ai.py`), calling `jev-1.16.0` for whole-draft AI/polish screens and rhetorical-contrast checks with a local spend ledger (`JEV_DETECT_AI_BUDGET_USD`). Integration evidence: [`scripts/jev_detect_ai.py`](https://github.com/RickTorresJr/jev-detect-ai/blob/5a0734d6194253773d3fad91cd39a2b757147675/scripts/jev_detect_ai.py).

## Get started

Clone the repository and run the checker locally with `--local` or with `TYPESAFE_API_KEY` set for live Jev 1.16 screening.

```sh
git clone https://github.com/RickTorresJr/jev-detect-ai.git
cd jev-detect-ai
python3 scripts/jev_detect_ai.py check --local README.md
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Main CLI and Jev 1.16 screening logic: [github.com/RickTorresJr/jev-detect-ai/blob/5a0734d6194253773d3fad91cd39a2b757147675/scripts/jev_detect_ai.py](https://github.com/RickTorresJr/jev-detect-ai/blob/5a0734d6194253773d3fad91cd39a2b757147675/scripts/jev_detect_ai.py)
- Deterministic rule checks: [github.com/RickTorresJr/jev-detect-ai/blob/5a0734d6194253773d3fad91cd39a2b757147675/scripts/jev_detect_ai_rules.py](https://github.com/RickTorresJr/jev-detect-ai/blob/5a0734d6194253773d3fad91cd39a2b757147675/scripts/jev_detect_ai_rules.py)

## Limits and data handling

Sends draft text to TypeSafe in live mode (skipped when `--local` is passed). Probabilistic writing-tell scores are heuristic editorial signals, not proof of authorship.

## Review and maintenance

Reviewed **2026-12-19** (Europe/Sofia) at [commit 5a0734d61942](https://github.com/RickTorresJr/jev-detect-ai/tree/5a0734d6194253773d3fad91cd39a2b757147675). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
