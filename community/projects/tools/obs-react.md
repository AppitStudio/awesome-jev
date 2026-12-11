# Obs-ReAct by Rishabh Moharir (research code that adds a System One observation gate to a ReAct agent, comparing pplx-decider, elephant-1 and Jev 1.13)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Experimental code for the Obs-ReAct pattern on AppWorld solution-injection tasks: after each step a decision model scores every observation with three noul questions (unexpected? useful? warrants a plan revision?), and when the geometric mean clears a threshold the LLM agent gets a `# PLAN REVISION` message naming that resource. The decision model never acts. In the manuscript's results (six tasks, 10 runs each, GLM 5.3 Flash as the agent) the gate lifted Interaction@1 from 1.7% (ReAct) to 53.3% with pplx-decider-v1.3. Jev 1.13 was one of three decision models compared and did worst: 11.7% Identification@1 and 5.0% Interaction@1, against 83.3% and 53.3% for pplx-decider. Useful as an honest negative data point for Jev on this task.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/redromnon/Obs-ReAct) |
| Maintainer | [Rishabh Moharir (redromnon)](https://github.com/redromnon). Independently curated. |
| Format | Python research code (AppWorld agents, evaluation scripts) |
| Requirements | Python, AppWorld, an OpenAI-compatible endpoint for the primary LLM, and a decision-model endpoint (an `opencode` URL maps to `jev-1.13`, an OpenRouter URL to pplx-decider-v1.3). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`decision_model.py`](https://github.com/redromnon/Obs-ReAct/blob/511020e0e7aafbbdf8828910dae7bf691a784f6c/decision_model.py) at the pinned commit. |

## When to use

- Studying whether a fast decision model can make an LLM agent act on what it discovers, and how different System One models compare.
- Mismatch: a production agent component, or evidence that Jev is the best model for this gate (here it wasn't).

## How it works

`decision_model.py` posts `{model, state, questions}` with three noul questions to `DECISION_MODEL_ENDPOINT`; the URL picks the model (`jev-1.13` for an opencode endpoint), and `de_react.py` combines the scores and injects the plan-revision message. Integration evidence: [`decision_model.py`](https://github.com/redromnon/Obs-ReAct/blob/511020e0e7aafbbdf8828910dae7bf691a784f6c/decision_model.py).

## Get started

Set the endpoint variables from the README, then run an agent configuration and the evaluation script.

```sh
git clone https://github.com/redromnon/Obs-ReAct.git && cd Obs-ReAct
# set OPENCODE_API_KEY, OPENCODE_BASE_URL, OPENCODE_MODEL, DECISION_MODEL_ENDPOINT (see README)
python de_react.py   # then: python evaluate.py
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (method, results tables): [github.com/redromnon/Obs-ReAct/blob/511020e0e7aafbbdf8828910dae7bf691a784f6c/README.md](https://github.com/redromnon/Obs-ReAct/blob/511020e0e7aafbbdf8828910dae7bf691a784f6c/README.md)
- Obs-ReAct agent: [github.com/redromnon/Obs-ReAct/blob/511020e0e7aafbbdf8828910dae7bf691a784f6c/de_react.py](https://github.com/redromnon/Obs-ReAct/blob/511020e0e7aafbbdf8828910dae7bf691a784f6c/de_react.py)
- Evaluation script: [github.com/redromnon/Obs-ReAct/blob/511020e0e7aafbbdf8828910dae7bf691a784f6c/evaluate.py](https://github.com/redromnon/Obs-ReAct/blob/511020e0e7aafbbdf8828910dae7bf691a784f6c/evaluate.py)

## Limits and data handling

Results are quoted from the authors' manuscript and were not reproduced. Jev was reached through an opencode endpoint as `jev-1.13`, an older version. Observations (truncated to 300 characters for some calls) go to the configured endpoints. No licence file.

## Review and maintenance

Reviewed **2026-12-11** (Europe/Sofia) at [commit 511020e0e7aa](https://github.com/redromnon/Obs-ReAct/tree/511020e0e7aafbbdf8828910dae7bf691a784f6c). Inspected the README, the repository root (no licence file) and `decision_model.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
