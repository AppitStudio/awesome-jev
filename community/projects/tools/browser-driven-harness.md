# Browser Driven Harness by dinhlongit1998 (Chrome agent where one Jev decision picks each step's action and target, with a local inspector)

[All projects](../README.md) · [Browser and computer use](README.md#browser-and-computer-use)

Drives Chrome from one natural-language goal: each step, Jev reads an indexed table of the visible controls and picks the operation and its target in a single decision request, and a separate text model writes field values only when typing is needed. It ships the `jev_ultrafast` Python library, an agent skill for OMP and a local web inspector for stepping through decisions. Built on browser-use/jev-ultrafast, with Browser Harness as the default backend and DrissionPage as an option.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/dinhlongit1998/browser-driven-harness) |
| Maintainer | [dinhlongit1998](https://github.com/dinhlongit1998). Independently curated. |
| Format | Python library, agent skill and local inspector |
| Requirements | Python 3.12+, `uv`, Chrome with DevTools access, `TYPESAFE_API_KEY`; an OpenAI-compatible text model key for tasks that type. |
| License | [MIT](https://github.com/dinhlongit1998/browser-driven-harness/blob/e2976256056c88e79fa8b4b8ab2330d95eb35785/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`scripts/jev_ultrafast/model.py`](https://github.com/dinhlongit1998/browser-driven-harness/blob/e2976256056c88e79fa8b4b8ab2330d95eb35785/scripts/jev_ultrafast/model.py) at the pinned commit. |

## When to use

- Browser agents that want one cheap decision per step instead of a large model reading the page, with a UI to watch and step through choices.
- Mismatch: tasks that need free-form reasoning across pages, or browser profiles you don't want automated; it acts on live sites.

## How it works

`scripts/jev_ultrafast/model.py` sends each step's element table and goal to TypeSafe's System One API (`jev-latest` by default) as one choice-style decision covering operation and target. The harness checks page freshness and hit-tests targets before input, and treats a model `DONE` as a claim until a `done_when` check or captured response confirms it. Integration evidence: [`scripts/jev_ultrafast/model.py`](https://github.com/dinhlongit1998/browser-driven-harness/blob/e2976256056c88e79fa8b4b8ab2330d95eb35785/scripts/jev_ultrafast/model.py).

## Get started

Clone, sync with uv, add keys to `.env`, then open the inspector and run a demo page.

```sh
git clone https://github.com/dinhlongit1998/browser-driven-harness.git
cd browser-driven-harness && uv sync --locked
cp .env.example .env   # set TYPESAFE_API_KEY
uv run --locked jev    # inspector at http://127.0.0.1:8766
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Agent skill instructions: [github.com/dinhlongit1998/browser-driven-harness/blob/e2976256056c88e79fa8b4b8ab2330d95eb35785/SKILL.md](https://github.com/dinhlongit1998/browser-driven-harness/blob/e2976256056c88e79fa8b4b8ab2330d95eb35785/SKILL.md)
- Jev helper: [github.com/dinhlongit1998/browser-driven-harness/blob/e2976256056c88e79fa8b4b8ab2330d95eb35785/scripts/jev_helpers.py](https://github.com/dinhlongit1998/browser-driven-harness/blob/e2976256056c88e79fa8b4b8ab2330d95eb35785/scripts/jev_helpers.py)
- Upstream: [github.com/browser-use/jev-ultrafast](https://github.com/browser-use/jev-ultrafast)

## Limits and data handling

Element labels and page text from the pages you visit go to TypeSafe on each step, and typed values go to the text model you configure. A Gemini Decisions comparison is opt-in only. Derived from browser-use/jev-ultrafast (MIT); this repo adds the inspector, the OMP skill and backend options. Created 2026-12-06.

## Review and maintenance

Reviewed **2026-12-14** (Europe/Sofia) at [commit e2976256056c](https://github.com/dinhlongit1998/browser-driven-harness/tree/e2976256056c88e79fa8b4b8ab2330d95eb35785). Inspected the README, LICENSE and `scripts/jev_ultrafast/model.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
