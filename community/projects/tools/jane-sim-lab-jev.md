# jane-sim-lab by couplet-physical-ai (simulated materials lab where Jev supervises a scripted robot arm: pause, abort or pick a recovery)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

The simulated materials lab and episode harness used by the Jane robot-learning agent. Its "Scripted + Jev" paradigm withholds the scripted teacher's edge-case branches and lets Jev take over: every third of a second it watches the robot's own camera frames and sensors and can pause for a human hand or abort a stage, and when a routine fails it picks a recovery (retry, regrasp, replan, wait, give up). It is scored against scripted-only control rows and VLA candidates on frozen suites.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/couplet-physical-ai/jane-sim-lab) |
| Maintainer | [couplet-physical-ai](https://github.com/couplet-physical-ai) (Exowatt). Independently curated. |
| Format | Python research harness (MuJoCo; Isaac Sim optional) |
| Requirements | Python with the `mujoco` and `test` extras (OSMesa or EGL for headless rendering); `TYPESAFE_API_KEY` for the Jev supervisor; NVIDIA Isaac Sim 6 only for the full lab twin. |
| License | [Apache-2.0 (some assets CERN-OHL-S-2.0)](https://github.com/couplet-physical-ai/jane-sim-lab/blob/44c39d200e75034f6938766f4218549a8f067210/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`learning/vla/jev/client.py`](https://github.com/couplet-physical-ai/jane-sim-lab/blob/44c39d200e75034f6938766f4218549a8f067210/learning/vla/jev/client.py) at the pinned commit. |

## When to use

- Robotics researchers who want a worked example of a decision model as a runtime supervisor over scripted motion, with latency charged honestly.
- Mismatch: quick demos; this is a large research repository (about 1,000 files) and the full lab needs Isaac Sim.

## How it works

`learning/vla/jev/client.py` posts to `api.typesafe.ai/v1/systemone` (`jev-latest` unless `JEV_MODEL` is set) with JPEG frames, sensor readings and the routine's stage; `supervisor.py` is an episode hook that applies Choice and Noul answers with vote thresholds and charges the call's measured latency to the sim clock. Design notes are in `learning/vla/jev/DESIGN.md`. Integration evidence: [`learning/vla/jev/client.py`](https://github.com/couplet-physical-ai/jane-sim-lab/blob/44c39d200e75034f6938766f4218549a8f067210/learning/vla/jev/client.py).

## Get started

Install with the MuJoCo extras, then enable the supervisor hook in an episode config.

```sh
pip install -e ".[mujoco,test]"
export TYPESAFE_API_KEY=...
# episode config: hooks: ["learning.vla.jev.supervisor:make_hook"], jev: {"mode": "jev"}
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Paradigm design: [github.com/couplet-physical-ai/jane-sim-lab/blob/44c39d200e75034f6938766f4218549a8f067210/learning/vla/jev/DESIGN.md](https://github.com/couplet-physical-ai/jane-sim-lab/blob/44c39d200e75034f6938766f4218549a8f067210/learning/vla/jev/DESIGN.md)
- Supervisor hook: [github.com/couplet-physical-ai/jane-sim-lab/blob/44c39d200e75034f6938766f4218549a8f067210/learning/vla/jev/supervisor.py](https://github.com/couplet-physical-ai/jane-sim-lab/blob/44c39d200e75034f6938766f4218549a8f067210/learning/vla/jev/supervisor.py)
- Agent: [github.com/couplet-physical-ai/jane-hegemon](https://github.com/couplet-physical-ai/jane-hegemon)

## Limits and data handling

Robot camera frames and sensor values go to TypeSafe during supervised episodes. Research code with a submodule (openyam-bench) and per-path licensing (REUSE.toml); some meshes are CERN-OHL-S-2.0. Results are the maintainers' and were not reproduced here.

## Review and maintenance

Reviewed **2026-12-14** (Europe/Sofia) at [commit 44c39d200e75](https://github.com/couplet-physical-ai/jane-sim-lab/tree/44c39d200e75034f6938766f4218549a8f067210). Inspected the README, LICENSE and `learning/vla/jev/client.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
