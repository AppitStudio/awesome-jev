# harmony-mobile-jev by Hust1037 (HarmonyOS NEXT port of mobile-jev: Jev picks GUI actions over the ArkUI tree, with an app privacy-audit mode)

[All projects](../README.md) · [Browser and computer use](README.md#browser-and-computer-use)

Chinese-language HarmonyOS NEXT counterpart to the listed droidrun/mobile-jev. It reads the ArkUI control tree through `hdc uitest` or `hmdriver2`, prunes and numbers the elements, strips injected fake-policy text, and asks Jev to choose the action type and target element; code checks the index is still fresh before tapping. An audit mode adds Noul questions for fake system dialogs, forced permission requests and hidden decline buttons, and every run writes a trace and an HTML report. It can also use an LLM or a local `/v1/systemone` server instead.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Hust1037/HarmonyMobileJev) |
| Maintainer | [Hust1037](https://github.com/Hust1037). Independently curated. |
| Format | Python package and CLI (`hmjev`) |
| Requirements | Python; HarmonyOS NEXT device or emulator with `hdc` (optional `hmdriver2`); a TypeSafe API key for the Jev brain. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/harmony_mobile_jev/jev_client.py`](https://github.com/Hust1037/HarmonyMobileJev/blob/f39f7b7904eba23c61bdfffe49aced0dcf12e1a4/src/harmony_mobile_jev/jev_client.py) at the pinned commit. |

## When to use

- HarmonyOS developers and testers who want typed, low-latency GUI automation or a first-pass dark-pattern audit of an app.
- Mismatch: Android devices (use mobile-jev) or canvas-only apps, which it flags as visual blind spots.

## How it works

`src/harmony_mobile_jev/jev_client.py` is a zero-dependency client for `https://api.typesafe.ai/v1/systemone` (cloud default `jev-1.14.0`) that parses Choice and Noul answers defensively. Integration evidence: [`src/harmony_mobile_jev/jev_client.py`](https://github.com/Hust1037/HarmonyMobileJev/blob/f39f7b7904eba23c61bdfffe49aced0dcf12e1a4/src/harmony_mobile_jev/jev_client.py).

## Get started

Install the package, check the device, then run a goal with the Jev brain.

```sh
git clone https://github.com/Hust1037/HarmonyMobileJev && cd HarmonyMobileJev
pip install -e ".[dev]"
hmjev devices
hmjev run --goal "打开设置并进入 WLAN 页面" --brain jev
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Architecture and CLI (README, Chinese): [github.com/Hust1037/HarmonyMobileJev#readme](https://github.com/Hust1037/HarmonyMobileJev#readme)

## Limits and data handling

The pruned UI tree and your goal go to TypeSafe. Audit flags are probabilities to review, not compliance findings. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-01** (Europe/Sofia) at [commit f39f7b7904eb](https://github.com/Hust1037/HarmonyMobileJev/tree/f39f7b7904eba23c61bdfffe49aced0dcf12e1a4). Inspected the README, licence status (no licence file) and `src/harmony_mobile_jev/jev_client.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
