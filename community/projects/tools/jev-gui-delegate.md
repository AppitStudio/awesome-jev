# Jev GUI Delegate by YUTA-fywoo (Codex hands a GUI task to a local controller that uses Jev for semantic choices)

[All projects](../README.md) · [Browser and computer use](README.md#browser-and-computer-use)

A Windows prototype, documented in Chinese, where Codex hands over a task contract (goal, allowed actions, scope, success conditions) and a local controller carries it out in Chrome (through the host's official browser session) or Windows UI Automation. Deterministic matching runs locally; Jev is called only for semantic choices such as picking among candidate controls, with progress saving, low-confidence recovery and user takeover.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/YUTA-fywoo/jev-gui-delegate) |
| Maintainer | [YUTA-fywoo](https://github.com/YUTA-fywoo). Independently curated. |
| Format | Python controller and Codex skill (Windows) |
| Requirements | Windows, Python, Codex with its Chrome integration, `TYPESAFE_API_KEY`. |
| License | No LICENSE file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev_client.py`](https://github.com/YUTA-fywoo/jev-gui-delegate/blob/ef04cea840123fd758f404d4a6c366d1643b4b15/jev_client.py) at the pinned commit. |

## When to use

- Codex users on Windows who want repetitive, checkable GUI steps taken off the main model's loop.
- Mismatch: macOS/Linux, or tasks without a clear success condition.

## How it works

`jev_client.py` uses `typesafe_sdk` (`AsyncTypeSafeClient` at `https://api.typesafe.ai`, `jev-1.13.0` by default) to ask Choice, Noul and Score questions about candidate controls; zero-call steps are recorded as such rather than counted as Jev successes. Integration evidence: [`jev_client.py`](https://github.com/YUTA-fywoo/jev-gui-delegate/blob/ef04cea840123fd758f404d4a6c366d1643b4b15/jev_client.py).

## Get started

Use the Windows install package or run the install script, set the key, then run the verification commands.

```sh
git clone https://github.com/YUTA-fywoo/jev-gui-delegate.git
cd jev-gui-delegate
install.cmd
set-key.cmd
verify.cmd
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Validation notes: [github.com/YUTA-fywoo/jev-gui-delegate/blob/ef04cea840123fd758f404d4a6c366d1643b4b15/VALIDATION.md](https://github.com/YUTA-fywoo/jev-gui-delegate/blob/ef04cea840123fd758f404d4a6c366d1643b4b15/VALIDATION.md)
- Benchmarks: [github.com/YUTA-fywoo/jev-gui-delegate/blob/ef04cea840123fd758f404d4a6c366d1643b4b15/benchmarks/README.md](https://github.com/YUTA-fywoo/jev-gui-delegate/blob/ef04cea840123fd758f404d4a6c366d1643b4b15/benchmarks/README.md)
- Controller: [github.com/YUTA-fywoo/jev-gui-delegate/blob/ef04cea840123fd758f404d4a6c366d1643b4b15/gui_delegate/controller.py](https://github.com/YUTA-fywoo/jev-gui-delegate/blob/ef04cea840123fd758f404d4a6c366d1643b4b15/gui_delegate/controller.py)

## Limits and data handling

Control labels and page context go to TypeSafe for semantic choices. No LICENSE file on the reviewed commit. The token-reduction figures come from the author's two synthetic runs and are not repeated here. Last pushed 2026-09-27.

## Review and maintenance

Reviewed **2026-12-14** (Europe/Sofia) at [commit ef04cea84012](https://github.com/YUTA-fywoo/jev-gui-delegate/tree/ef04cea840123fd758f404d4a6c366d1643b4b15). Inspected the README, LICENSE status and `jev_client.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
