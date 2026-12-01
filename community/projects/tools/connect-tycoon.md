# CONNECT TYCOON by Wonseok Jung (Korean reinforcement-learning company simulator whose every decision is asked and answered in Jev's request format, with real Jev optional)

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

Open-source game and RL environment from a Korean AI course: a model runs a company from the top floor of a building, and each decision (staffing, inventory, marketing, support routing, refunds, payment security) is a Jev-shaped Choice request with state, question and options, answered with a choice, probabilities and confidence. Outcomes come back as money, customer satisfaction and incidents, and a month of (request, answer, reward) rows becomes training data; PPO training and human-in-the-loop questions when the model is unsure are built in. Any model that answers in that format can sit in the chair, including real `typesafe/jev-1.13` through OpenRouter for a few calls. Korean README and UI.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/wonseokjung/connect-tycoon) |
| Maintainer | [Wonseok Jung](https://github.com/wonseokjung) (CONNECT AI LAB). Independently curated. |
| Format | Python package and pygame-style game, Colab notebooks |
| Requirements | Python 3; optional OpenRouter API key for real Jev. |
| License | [Apache-2.0](https://github.com/wonseokjung/connect-tycoon/blob/4bc0ffcdf772101ab884330cc4d7d353ef45d9b2/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`connect_tycoon/jev.py`](https://github.com/wonseokjung/connect-tycoon/blob/4bc0ffcdf772101ab884330cc4d7d353ef45d9b2/connect_tycoon/jev.py) at the pinned commit. |

## When to use

- Learners who want to see decision models, rewards and RL training on a concrete business simulation.
- Mismatch: evidence of Jev's business judgment; the simulator is a teaching toy.

## How it works

`connect_tycoon/jev.py` defines the Jev request and answer format for every department and, with an OpenRouter key, posts requests to OpenRouter's `/api/alpha/decisions` with `typesafe/jev-1.13` (see `examples/03_any_jev_model.py`). Integration evidence: [`connect_tycoon/jev.py`](https://github.com/wonseokjung/connect-tycoon/blob/4bc0ffcdf772101ab884330cc4d7d353ef45d9b2/connect_tycoon/jev.py).

## Get started

Install with the game extra and start playing; add an OpenRouter key to seat real Jev.

```sh
git clone https://github.com/wonseokjung/connect-tycoon && cd connect-tycoon
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[game]"
connect-tycoon play
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Live intro page: [wonseokjung.github.io/connect-tycoon/](https://wonseokjung.github.io/connect-tycoon/)

## Limits and data handling

Real Jev calls send the simulated company state to OpenRouter and TypeSafe. Most play uses the package's own models, not Jev.

## Review and maintenance

Reviewed **2026-12-02** (Europe/Sofia) at [commit 4bc0ffcdf772](https://github.com/wonseokjung/connect-tycoon/tree/4bc0ffcdf772101ab884330cc4d7d353ef45d9b2). Inspected the README, LICENSE and `connect_tycoon/jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
