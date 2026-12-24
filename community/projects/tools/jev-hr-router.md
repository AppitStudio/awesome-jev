# jev-hr-router

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Small Python router that sorts HR inbox messages into queues with TypeSafe Jev and sends sensitive, unclear or low-confidence messages to a person.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/ndowler/jev-hr-router) |
| Maintainer | [ndowler](https://github.com/ndowler). Independently curated. |
| Format | Python scripts (standard library; MIT) |
| Requirements | Python 3.8+; `TYPESAFE_API_KEY` to route live messages (scoring saved answers needs no key). |
| License | [MIT](https://github.com/ndowler/jev-hr-router/blob/49781e2b4f92edb017d17cac76ac774282945a56/LICENSE). External project keeps its own license. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`router.py`](https://github.com/ndowler/jev-hr-router/blob/49781e2b4f92edb017d17cac76ac774282945a56/router.py) at the pinned commit. |

## When to use

- You want a worked example of routing inbox messages with Jev while keeping sensitive cases with a human.
- You want to inspect saved evaluation results on synthetic tickets.

## How it works

Jev answers three typed questions about a message. `decide()` in `router.py` applies ordered thresholds: sensitive probability 0.30 or more, best-queue fit under 0.70, best-queue probability under 0.90, or Jev failure all send the message to a person; otherwise it goes to payroll, benefits, time off, HR systems or records. Integration evidence: [`router.py`](https://github.com/ndowler/jev-hr-router/blob/49781e2b4f92edb017d17cac76ac774282945a56/router.py).

## Get started

```sh
git clone https://github.com/ndowler/jev-hr-router.git
cd jev-hr-router
python evaluate.py report 2
```

To route a message live, set `TYPESAFE_API_KEY` and pipe text into `python router.py`. Live routing sends message text to TypeSafe and may incur charges. Not run on the review host.

## Examples and demos

- Routing rules: [github.com/ndowler/jev-hr-router/blob/49781e2b4f92edb017d17cac76ac774282945a56/router.py](https://github.com/ndowler/jev-hr-router/blob/49781e2b4f92edb017d17cac76ac774282945a56/router.py)
- Questions: [github.com/ndowler/jev-hr-router/blob/49781e2b4f92edb017d17cac76ac774282945a56/questions.json](https://github.com/ndowler/jev-hr-router/blob/49781e2b4f92edb017d17cac76ac774282945a56/questions.json)
- Project README: [github.com/ndowler/jev-hr-router/blob/49781e2b4f92edb017d17cac76ac774282945a56/README.md](https://github.com/ndowler/jev-hr-router/blob/49781e2b4f92edb017d17cac76ac774282945a56/README.md)

## Limits and data handling

All 150 evaluation tickets are synthetic, written and labelled by Claude, and not checked by an HR team. In round 2, 13 of 15 subtly sensitive tickets reached a person. The tool never replies to employees or makes decisions about people.

## Review and maintenance

Reviewed **2026-12-24** (Europe/Sofia) at [commit 49781e2b4f92](https://github.com/ndowler/jev-hr-router/tree/49781e2b4f92edb017d17cac76ac774282945a56). Inspected the upstream README, license file (`MIT`), and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
