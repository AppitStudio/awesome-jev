# Jev handoff (store chat prototype)

[All projects](../README.md) · [Customer feedback and marketing](README.md#customer-feedback-and-marketing)

Prototype that reads an electronics-store chat and tells staff when a human manager should join instead of the bot, using Jev 1.13 Free through OpenCode, with an experiment on synthetic dialogues.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/notix3333/jev-handoff) |
| Maintainer | [notix3333](https://github.com/notix3333). Independently curated. |
| Format | Python stdlib prototype (no license file; README in Russian) |
| Requirements | Python 3.10+; no key for the free OpenCode endpoint (availability not guaranteed). |
| License | No license file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev_live.py`](https://github.com/notix3333/jev-handoff/blob/4dd32b6688504cce3bfb0cb404f7f774306a127e/jev_live.py) at the pinned commit. |

## When to use

- You want a tiny, dependency-free Jev example for bot-versus-human handoff.
- You want to try Jev without a TypeSafe key through OpenCode's free tier.

## How it works

`jev_live.py` runs a local server that posts synthetic chat messages to OpenCode's free System One endpoint (`https://opencode.ai/inference/systemone/v1/systemone`) with no key; the README says free access depends on the provider. Integration evidence: [`jev_live.py`](https://github.com/notix3333/jev-handoff/blob/4dd32b6688504cce3bfb0cb404f7f774306a127e/jev_live.py).

## Get started

Download the project, then run the Python script; it opens a local page on port 8770.

```sh
git clone https://github.com/notix3333/jev-handoff.git
cd jev-handoff
python3 jev_live.py
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/notix3333/jev-handoff/blob/4dd32b6688504cce3bfb0cb404f7f774306a127e/jev_live.py](https://github.com/notix3333/jev-handoff/blob/4dd32b6688504cce3bfb0cb404f7f774306a127e/jev_live.py)
- Project README: [github.com/notix3333/jev-handoff/blob/4dd32b6688504cce3bfb0cb404f7f774306a127e/README.md](https://github.com/notix3333/jev-handoff/blob/4dd32b6688504cce3bfb0cb404f7f774306a127e/README.md)

## Limits and data handling

No license file, so no open-source license is granted. README is in Russian. It is a prototype on synthetic dialogues and not connected to a real store, payments or CRM; enter only fictional messages because chat text goes to OpenCode.

## Review and maintenance

Reviewed **2026-12-21** (Europe/Sofia) at [commit 4dd32b668850](https://github.com/notix3333/jev-handoff/tree/4dd32b6688504cce3bfb0cb404f7f774306a127e). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
