# Jev + Cua for Windows by shlummie (a bridge where Jev picks the next click or text entry in a Windows app from its accessibility tree, and Cua Driver performs it)

[All projects](../README.md) · [Browser and computer use](README.md#browser-and-computer-use)

An unofficial Python bridge between TypeSafe's Jev and the Cua Driver for Windows. It reads the chosen window's accessibility text, turns each clickable or editable control into a numbered option (plus DONE, BLOCKED and WAIT), asks Jev to choose the single next action, and runs it through Cua's MCP interface, observing the window again after every step. Text can only be typed from strings you pass with `--text`; Jev never writes prose. Runs stop at 12 decisions by default (25 at most).

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Shlummie/jevcua) |
| Maintainer | [shlummie](https://github.com/Shlummie). Independently curated. |
| Format | Python CLI (Windows) |
| Requirements | Windows 10/11 x64, Python 3.10+, the pinned Cua Driver release that `setup.ps1` downloads, and a TypeSafe key (`TYPESAFE_API_KEY`; default model `jev-1.13.0`). Jev requests are billable. |
| License | [MIT](https://github.com/Shlummie/jevcua/blob/c0937f5b1f78ff9a684172001332937c67d06e4e/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jevcua.py`](https://github.com/Shlummie/jevcua/blob/c0937f5b1f78ff9a684172001332937c67d06e4e/jevcua.py) at the pinned commit. |

## When to use

- Driving accessible Windows apps with short, checkable goals (click a named button, fill a field with a known value).
- Mismatch: canvas-only apps, pixel targeting, keyboard shortcuts, window switching or tasks that need generated text.

## How it works

`jevcua.py` uses `AsyncTypeSafeClient` from `typesafe-sdk` and sends one Choice question (`next_action`) whose criteria are the generated action descriptions, together with the goal, the window's controls and recent actions. An answer outside the offered set stops the run; `DONE` is treated as the model's opinion, and the bundled demo checks its expected status separately. Integration evidence: [`jevcua.py`](https://github.com/Shlummie/jevcua/blob/c0937f5b1f78ff9a684172001332937c67d06e4e/jevcua.py).

## Get started

Run the setup script, add your key to `.env`, check the local connection, then try the one-request demo.

```sh
powershell -NoProfile -ExecutionPolicy Bypass -File .\setup.ps1
.\jev.cmd doctor
.\jev.cmd demo
.\jev.cmd windows
.\jev.cmd plan --pid 1234 --window 5678 --goal 'Click the Preferences button'
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Tests: [github.com/Shlummie/jevcua/tree/c0937f5b1f78ff9a684172001332937c67d06e4e/tests](https://github.com/Shlummie/jevcua/tree/c0937f5b1f78ff9a684172001332937c67d06e4e/tests)
- Setup script: [github.com/Shlummie/jevcua/blob/c0937f5b1f78ff9a684172001332937c67d06e4e/setup.ps1](https://github.com/Shlummie/jevcua/blob/c0937f5b1f78ff9a684172001332937c67d06e4e/setup.ps1)
- Cua: [github.com/trycua/cua](https://github.com/trycua/cua)

## Limits and data handling

`plan`, `run` and `demo` send the target window's title, accessibility text, controls, goal and recent actions to TypeSafe; screenshots are not sent, but UI text can contain private data. Actions run with your user's permissions. Automatic API retries are off. Windows only.

## Review and maintenance

Reviewed **2026-12-09** (Europe/Sofia) at [commit c0937f5b1f78](https://github.com/Shlummie/jevcua/tree/c0937f5b1f78ff9a684172001332937c67d06e4e). Inspected the README, LICENSE and `jevcua.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
