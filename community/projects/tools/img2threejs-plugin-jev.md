# img2threejs Jev plugin (advisory routing, build-strategy, quality-review and repair decisions from Jev for the img2threejs image-to-Three.js harness)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

An official plugin for img2threejs, the harness that rebuilds an object from a reference image as a procedural Three.js model. At the harness's decision boundaries it asks Jev for bounded advice on routing, build strategy, quality review and repair, plus legacy text-only checkpoint advice. Jev only recommends: validators measure, it never grants acceptance or changes a scene, and the default `shadow` mode records advice while the baseline workflow runs unchanged. Image disclosure and paid calls need a separate, per-run consent with a token budget.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/img2threejs/plugin-jev) |
| Maintainer | [img2threejs](https://github.com/img2threejs) (commits by Nick / Hoài Nhớ). Independently curated. |
| Format | img2 harness plugin + agent skill (Python) |
| Requirements | Python 3.10+, img2 harness 0.2.5+, a TypeSafe key stored via `img2-jev login` (Keychain or `TYPESAFE_API_KEY` from a secret manager); image-aware commands need `requirements-decisions.txt`. |
| License | [Apache-2.0](https://github.com/img2threejs/plugin-jev/blob/b8fa2ee8ef6d8bc59a55888bf8951aa4550a7b17/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`tools/jev_decision_transport.py`](https://github.com/img2threejs/plugin-jev/blob/b8fa2ee8ef6d8bc59a55888bf8951aa4550a7b17/tools/jev_decision_transport.py) at the pinned commit. |

## When to use

- img2threejs users who want a second opinion on routing, build strategy or repairs without giving up the harness's own gates.
- Mismatch: using Jev as the judge of final quality; the plugin is advisory by design.

## How it works

`tools/jev_decision_transport.py` sends the prepared state, consented images and typed questions to `api.typesafe.ai`; `tools/jev_decision_provider.py` and `tools/jev_decision_questions.py` define the four purposes and enforce the consent and per-run budget described in `DECISIONS.md`. Integration evidence: [`tools/jev_decision_transport.py`](https://github.com/img2threejs/plugin-jev/blob/b8fa2ee8ef6d8bc59a55888bf8951aa4550a7b17/tools/jev_decision_transport.py).

## Get started

Link the plugin into img2, log in with your key and check the setup.

```sh
img2 add --link /absolute/path/to/plugin-jev
img2-jev login
img2 doctor
img2 sync --check
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Decision commands: [github.com/img2threejs/plugin-jev/blob/b8fa2ee8ef6d8bc59a55888bf8951aa4550a7b17/DECISIONS.md](https://github.com/img2threejs/plugin-jev/blob/b8fa2ee8ef6d8bc59a55888bf8951aa4550a7b17/DECISIONS.md)
- Skill: [github.com/img2threejs/plugin-jev/blob/b8fa2ee8ef6d8bc59a55888bf8951aa4550a7b17/SKILL.md](https://github.com/img2threejs/plugin-jev/blob/b8fa2ee8ef6d8bc59a55888bf8951aa4550a7b17/SKILL.md)
- img2threejs: [github.com/img2threejs/img2threejs](https://github.com/img2threejs/img2threejs)

## Limits and data handling

With consent, reference images and renders are sent to TypeSafe; legacy commands send structured text only. Calls are billable and capped by the per-run token budget you approve. Advice in shadow mode doesn't change the workflow.

## Review and maintenance

Reviewed **2026-12-09** (Europe/Sofia) at [commit b8fa2ee8ef6d](https://github.com/img2threejs/plugin-jev/tree/b8fa2ee8ef6d8bc59a55888bf8951aa4550a7b17). Inspected the README, LICENSE, `SKILL.md`, `DECISIONS.md` and `tools/jev_decision_transport.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
