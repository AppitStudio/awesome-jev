# jev-ran by Markus Gierlinger (agent loop where Jev steers Ran adversary-emulation campaigns against a Kubernetes cluster you control)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Agent loop for authorised security testing: it drives campaigns of the author's Ran adversary-emulation tool against a Kubernetes cluster you control, with Jev making every typed decision (continue or stop, which tactic, which technique and target, how revealing or noisy an action would be, whether it succeeded) and a general LLM used only for free-form arguments or mid-confidence tie-breaks. Routing uses decisiveness normalised for the number of options, every step is journalled for replay, and there is a dry-run mode, a risk ceiling and a terminal or browser dashboard. A local Strands Decider model can replace Jev.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Magier/Jev-Ran) |
| Maintainer | [Markus Gierlinger](https://github.com/Magier). Independently curated. |
| Format | Python 3.11+ CLI with terminal and web dashboards |
| Requirements | Python 3.11+, a running Ran instance, a TypeSafe API key, and an OpenAI or Anthropic key for the delegate. |
| License | [MIT](https://github.com/Magier/Jev-Ran/blob/17453447ec517b56c476fdd0791d7bb31186e904/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev_ran/brain/jev.py`](https://github.com/Magier/Jev-Ran/blob/17453447ec517b56c476fdd0791d7bb31186e904/jev_ran/brain/jev.py) at the pinned commit. |

## When to use

- Security teams running adversary emulation on their own clusters who want auditable, typed decisions.
- Mismatch: any system you are not authorised to test; Ran executes real techniques.

## How it works

`jev_ran/brain/jev.py` asks Choice, Noul and Score questions through the official `typesafe_sdk`; `JEVRAN_DECIDER` can switch to another model that speaks `POST /v1/systemone`. Integration evidence: [`jev_ran/brain/jev.py`](https://github.com/Magier/Jev-Ran/blob/17453447ec517b56c476fdd0791d7bb31186e904/jev_ran/brain/jev.py).

## Get started

Install into a virtual environment, add keys to `.env`, check the setup and start with a dry run.

```sh
git clone https://github.com/Magier/Jev-Ran && cd Jev-Ran
uv venv --python 3.13 && uv pip install -e .
cp .env.example .env   # TYPESAFE_API_KEY, ANTHROPIC_API_KEY
jev-ran doctor && jev-ran run --dry-run
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Ran: [github.com/Magier/Ran](https://github.com/Magier/Ran)

## Limits and data handling

Only for clusters you control or are authorised to test: Ran executes real attack techniques, so run `--dry-run` first and keep the risk ceiling set. Campaign state is sent to TypeSafe and parts to the delegate LLM.

## Review and maintenance

Reviewed **2026-11-30** (Europe/Sofia) at [commit 17453447ec51](https://github.com/Magier/Jev-Ran/tree/17453447ec517b56c476fdd0791d7bb31186e904). Inspected the README, LICENSE and `jev_ran/brain/jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
