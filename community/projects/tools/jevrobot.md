# JevRobot

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

Robotic manipulation framework where a VLM proposes sparse intermediate waypoints and TypeSafe Jev (`jev-1.14.0`) selects and executes individual robot actions in a closed loop.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/gaosc025-beep/jevrobot) |
| Maintainer | [gaosc025-beep](https://github.com/gaosc025-beep). Independently curated. |
| Format | Python robotics simulation and control framework (Python, MIT) |
| Requirements | Python, robotics simulator (LIBERO / Isaac Lab patches included), a VLM endpoint for sparse waypoint planning, and `TYPESAFE_API_KEY` (or `config/jev/apikey.txt`). |
| License | [MIT](https://github.com/gaosc025-beep/jevrobot/blob/d341519dc08614a914bd62e052207b409195dc20/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev_robot/client.py`](https://github.com/gaosc025-beep/jevrobot/blob/d341519dc08614a914bd62e052207b409195dc20/src/jev_robot/client.py) at the pinned commit. |

## When to use

- Combining slow VLM waypoint planning with fast closed-loop Jev action selection in simulated robotic manipulation tasks.
- Reproducing heterogeneous reasoning experiments across LIBERO or Isaac Lab environments.

## How it works

`src/jev_robot/client.py` calls `https://api.typesafe.ai` (`MODEL = "jev-1.14.0"`, `TYPESAFE_API_KEY`, with gzip compression for large payloads) so Jev selects each low-level robot action inside a closed control loop, while a separate VLM outputs sparse intermediate waypoints and target poses. Integration evidence: [`src/jev_robot/client.py`](https://github.com/gaosc025-beep/jevrobot/blob/d341519dc08614a914bd62e052207b409195dc20/src/jev_robot/client.py).

## Get started

Clone the repository and follow `docs/local-setup.md` and `README.md` to configure your simulator, VLM, and `TYPESAFE_API_KEY`.

```sh
git clone https://github.com/gaosc025-beep/jevrobot.git
cd jevrobot
export TYPESAFE_API_KEY="your-key"
# Follow docs/local-setup.md for simulator and VLM setup
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Repository README and task demos: [github.com/gaosc025-beep/jevrobot/blob/d341519dc08614a914bd62e052207b409195dc20/README.md](https://github.com/gaosc025-beep/jevrobot/blob/d341519dc08614a914bd62e052207b409195dc20/README.md)
- Jev client: [github.com/gaosc025-beep/jevrobot/blob/d341519dc08614a914bd62e052207b409195dc20/src/jev_robot/client.py](https://github.com/gaosc025-beep/jevrobot/blob/d341519dc08614a914bd62e052207b409195dc20/src/jev_robot/client.py)

## Limits and data handling

Requires external robotics simulation stacks (LIBERO/robosuite or Isaac Lab) and a separate VLM for waypoint planning. Visual observations are sent to TypeSafe during closed-loop control. Not installed or run on the review host.

## Review and maintenance

Reviewed **2026-12-18** (Europe/Sofia) at [commit d341519dc086](https://github.com/gaosc025-beep/jevrobot/tree/d341519dc08614a914bd62e052207b409195dc20). Inspected the upstream README, license status, and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
