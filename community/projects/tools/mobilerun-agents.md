# Mobilerun Agents by Droidrun (phone-automation agent runtime where Jev can be the native action selector)

[All projects](../README.md) · [Browser and computer use](README.md#browser-and-computer-use)

The local agent runtime for Mobilerun devices: turn plain-language goals into actions on Android and iOS phones, with guarded macro replay, planner/executor setups and pluggable operators. Jev is the supported decision-model profile: a TypeSafe profile picks the next action from the on-screen options natively (Choice, with optional vision and a minimum confidence), and can delegate to an LLM when unsure.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/droidrun/mobilerun-agents) |
| Maintainer | [Droidrun](https://github.com/droidrun) ([droidrun.ai](https://droidrun.ai)). Independently curated. |
| Format | Python package and CLI (`mobilerun-agents`, pairs with `mobilerun` 1.0) |
| Requirements | Python, a Mobilerun device (local Android via ADB or a cloud phone), and `TYPESAFE_API_KEY` for the Jev profile; LLM providers for planner/delegate profiles. |
| License | [MIT](https://github.com/droidrun/mobilerun-agents/blob/b51c95187f106ab621463df42c809dfac2485556/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/mobilerun_agents/agent/action_selector/decision_model/typesafe.py`](https://github.com/droidrun/mobilerun-agents/blob/b51c95187f106ab621463df42c809dfac2485556/src/mobilerun_agents/agent/action_selector/decision_model/typesafe.py) at the pinned commit. |

## When to use

- Fast, cheap action selection for phone automation, with an LLM fallback for unclear screens.
- Mismatch: screens with sensitive content you cannot send to a hosted model.

## How it works

`src/mobilerun_agents/agent/action_selector/decision_model/typesafe.py` uses the official `typesafe_sdk` (`AsyncTypeSafeClient`, `Choice`, `Box`, `Image`) to choose among action options; the CLI guide shows `mobilerun agent profiles add jev-on --provider typesafe --vision on --min-confidence 0.7`. Integration evidence: [`src/mobilerun_agents/agent/action_selector/decision_model/typesafe.py`](https://github.com/droidrun/mobilerun-agents/blob/b51c95187f106ab621463df42c809dfac2485556/src/mobilerun_agents/agent/action_selector/decision_model/typesafe.py).

## Get started

Add a TypeSafe profile and use it as the selector or executor in a setup.

```sh
pip install mobilerun-agents
mobilerun agent providers add typesafe
mobilerun agent profiles add jev-on --provider typesafe --vision on --min-confidence 0.7
mobilerun agent configure fast --selector jev-on
mobilerun agent run "Open Settings and read the Android version" DEVICE --setup fast
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (quick start, operators): [github.com/droidrun/mobilerun-agents/blob/b51c95187f106ab621463df42c809dfac2485556/README.md](https://github.com/droidrun/mobilerun-agents/blob/b51c95187f106ab621463df42c809dfac2485556/README.md)
- Agent CLI guide (Jev profile): [github.com/droidrun/mobilerun-agents/blob/b51c95187f106ab621463df42c809dfac2485556/src/mobilerun_agents/cli/agent/README.md](https://github.com/droidrun/mobilerun-agents/blob/b51c95187f106ab621463df42c809dfac2485556/src/mobilerun_agents/cli/agent/README.md)
- Selector loader: [github.com/droidrun/mobilerun-agents/blob/b51c95187f106ab621463df42c809dfac2485556/src/mobilerun_agents/agent/action_selector/loader.py](https://github.com/droidrun/mobilerun-agents/blob/b51c95187f106ab621463df42c809dfac2485556/src/mobilerun_agents/agent/action_selector/loader.py)

## Limits and data handling

Agent runs may send screen contents to the configured model providers and incur charges (README). Jev is one of several provider options; other profiles use LLMs. Cloud phones need a Mobilerun login.

## Review and maintenance

Reviewed **2026-12-12** (Europe/Sofia) at [commit b51c95187f10](https://github.com/droidrun/mobilerun-agents/tree/b51c95187f106ab621463df42c809dfac2485556). Inspected the README, LICENSE and `src/mobilerun_agents/agent/action_selector/decision_model/typesafe.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
