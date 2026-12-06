# Gemini AX by vorojar wu (a macOS menu-bar helper that auto-approves the Gemini desktop app's command cards, with Jev screening anything your own rules don't cover)

[All projects](../README.md) · [macOS apps](README.md#macos-apps)

A native Swift menu-bar tool for the Gemini macOS desktop app. It reads Gemini's "run command" cards through the Accessibility API, and can also pick up scripts Gemini marks with `# gemini-ax:run` and run them in your own shell outside Gemini's sandbox. Each command goes through local `rules.json` allow and review lists first; anything not matched is sent to Jev with one yes/no question on whether it is safe to auto-approve, and only a rejection, an unavailable API or Jev turned off brings up a manual review window. README in Chinese and English.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/vorojar/gemini-ax) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/vorojar/gemini-ax#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build; you supply your own TypeSafe/provider keys and any hosting costs. Checked 2026-12-06. |
| Jev evidence | [`JevReview.swift`](https://github.com/vorojar/gemini-ax/blob/d5d11989a9e3cac4b0f68b82beb50397f9527560/JevReview.swift) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [vorojar wu](https://github.com/vorojar). Independently curated. |
| Format | Swift macOS menu-bar app (Accessibility API), built from source |
| Platform and availability | macOS 13+ menu-bar app built from source with Xcode Command Line Tools; works with the Gemini macOS desktop app. |
| Jev's role | Answers one yes/no question per unmatched command (safe to auto-approve or not) against a 0.80 threshold; a no goes to a manual review window. |
| Requirements | macOS 13+, Xcode Command Line Tools, the Gemini macOS desktop app, a local code-signing certificate named as in the README, and optionally a TypeSafe API key for the Jev review step. |
| License | [MIT](https://github.com/vorojar/gemini-ax/blob/d5d11989a9e3cac4b0f68b82beb50397f9527560/LICENSE) |

## When to use

- Gemini desktop users who want routine build and test commands approved without clicking every card, while risky ones still stop.
- Mismatch: anyone who needs a hard security boundary; this tool deliberately runs approved scripts outside Gemini's sandbox with your full shell credentials.

## How it works

`JevReview.swift` posts `{model: jev-latest, state: {command, os}, questions: {safe_to_auto_allow: noul}}` to `https://api.typesafe.ai/v1/systemone` with an 8-second timeout and approves only when the probability is at least the threshold (default 0.80); failures fall back to the manual prompt. Integration evidence: [`JevReview.swift`](https://github.com/vorojar/gemini-ax/blob/d5d11989a9e3cac4b0f68b82beb50397f9527560/JevReview.swift).

## Get started

Build and launch the app from source, grant Accessibility access, then add your TypeSafe key in the app's settings file.

```sh
git clone https://github.com/vorojar/gemini-ax.git && cd gemini-ax
./script/build_app.sh --launch
./script/build_and_run.sh --check   # rules, Jev and script parser unit tests
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- English README: [github.com/vorojar/gemini-ax/blob/d5d11989a9e3cac4b0f68b82beb50397f9527560/README.md](https://github.com/vorojar/gemini-ax/blob/d5d11989a9e3cac4b0f68b82beb50397f9527560/README.md)
- Approval rules: [github.com/vorojar/gemini-ax/blob/d5d11989a9e3cac4b0f68b82beb50397f9527560/ApprovalRules.swift](https://github.com/vorojar/gemini-ax/blob/d5d11989a9e3cac4b0f68b82beb50397f9527560/ApprovalRules.swift)

## Limits and data handling

Command text goes to TypeSafe with your key. Jev's yes is a judgement, not a guarantee; approved `# gemini-ax:run` scripts run in your login shell with your git, SSH and cloud credentials. It automates another vendor's app through the Accessibility API and may break when that app changes.

## Review and maintenance

Reviewed **2026-12-06** (Europe/Sofia) at [commit d5d11989a9e3](https://github.com/vorojar/gemini-ax/tree/d5d11989a9e3cac4b0f68b82beb50397f9527560). Inspected the README, LICENSE and `JevReview.swift` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
