# jevacation by Henni (a talk deck that listens to the presenter and lets Jev pick the next slide)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Slides and program for the talk "Judgment as a Primitive": while the presenter speaks, a director sends Jev what was just said with one typed question per possible next slide (still on topic, started that slide, how fully a talking point is covered), using TypeSafe's speculative fan-out pattern, and moves the deck when the rules say so. It has a stage page, rehearse, record and replay commands, and a simulated client for trying it without a key. The README's status says no request had yet been sent to the real Jev as of 25 November 2026.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Hendrik040/jevacation) |
| Maintainer | [Henni (Hendrik040)](https://github.com/Hendrik040). Independently curated. |
| Format | Python app + browser stage page |
| Requirements | Python (virtualenv), Chrome for the microphone; a TypeSafe API key for live mode (the simulated mode needs none). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`director/jev.py`](https://github.com/Hendrik040/jevacation/blob/58f039b62318bf26c3454b9360f4873dbf58122c/director/jev.py) at the pinned commit. |

## When to use

- Speakers and builders interested in voice-driven decks or the fan-out pattern on live speech.
- Mismatch: a finished presentation tool; the live path is untested per the README.

## How it works

`director/jev.py` (`SdkJev`) uses `AsyncTypeSafeClient` from `typesafe_sdk` to send the recent transcript with the fan-out of per-slide questions to TypeSafe's System One endpoint, at most every 0.4 seconds; `director/measure.py` times real requests after asking first. Integration evidence: [`director/jev.py`](https://github.com/Hendrik040/jevacation/blob/58f039b62318bf26c3454b9360f4873dbf58122c/director/jev.py).

## Get started

Check the deck and run the simulated rehearsal and stage page, then add a key for live mode.

```sh
git clone https://github.com/Hendrik040/jevacation && cd jevacation
.venv/bin/python -m director check
.venv/bin/python -m director rehearse --simulate
.venv/bin/python -m director serve --simulate   # http://localhost:8765 in Chrome
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Stage page screenshot: [github.com/Hendrik040/jevacation/blob/main/docs/stage-simulated.png](https://github.com/Hendrik040/jevacation/blob/main/docs/stage-simulated.png)

## Limits and data handling

In live mode the transcript goes to TypeSafe. Numbers in the README come from the simulated client, not Jev. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit 58f039b62318](https://github.com/Hendrik040/jevacation/tree/58f039b62318bf26c3454b9360f4873dbf58122c). Inspected the README, licence status (no licence file) and `director/jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
