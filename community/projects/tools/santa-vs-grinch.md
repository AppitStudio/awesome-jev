# Santa vs Grinch

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

Kubernetes chaos-engineering game in which Jev diagnoses an injected fault and a separate mechanic applies a predefined repair.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/JTTrinborg/santa-vs-grinch) |
| Maintainer | [JTTrinborg](https://github.com/JTTrinborg). Independently curated. |
| Format | Python terminal game with Kubernetes |
| Requirements | Docker, k3d, kubectl and uv; TYPESAFE_API_KEY for the Jev detective. |
| License | **Unspecified**: no LICENSE file at the reviewed commit. Do not assume OSI terms. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [jev.py](https://github.com/JTTrinborg/santa-vs-grinch/blob/4e111e995c546cdb3fb966a44b5ac43a99f8a7e0/jev.py) at the pinned commit. |

## When to use

- You want to teach or practice Kubernetes fault diagnosis in a disposable cluster.
- You want an example that limits a model's decisions to a fixed set of approved repairs.

## How it works

A fault injector creates one of three Kubernetes problems. Jev receives collected cluster facts and chooses a cause from the remaining known faults. The mechanic rejects unknown causes and acts only when confidence is at least 60%, applying a fixed repair; a referee checks whether the web page responds. Claude and a local Ollama model are alternative detectives. Integration evidence: [jev.py](https://github.com/JTTrinborg/santa-vs-grinch/blob/4e111e995c546cdb3fb966a44b5ac43a99f8a7e0/jev.py) at the pinned commit.

## Get started

Create an isolated cluster and apply the manifests from a checkout of the repository:

```sh
k3d cluster create arena -p "8081:80@loadbalancer"
kubectl --context k3d-arena apply -f k8s/arena.yaml
kubectl --context k3d-arena apply -f k8s/rbac.yaml
```

Create .env with SANTA_AI=jev and your TYPESAFE_API_KEY. Live calls send cluster facts to TypeSafe and may incur charges. Start the game:

```sh
SAFE_MODE=1 uv run --env-file .env --python 3.12 --with rich play.py
```

Remove the cluster afterwards with `k3d cluster delete arena`. The upstream tests need no cluster or key: `uv run --python 3.12 python -m unittest`.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/JTTrinborg/santa-vs-grinch/blob/4e111e995c546cdb3fb966a44b5ac43a99f8a7e0/README.md)
- mechanic.py: [mechanic.py](https://github.com/JTTrinborg/santa-vs-grinch/blob/4e111e995c546cdb3fb966a44b5ac43a99f8a7e0/mechanic.py)
- jev.txt: [jev.txt](https://github.com/JTTrinborg/santa-vs-grinch/blob/4e111e995c546cdb3fb966a44b5ac43a99f8a7e0/jev.txt)
- Jev integration: [jev.py](https://github.com/JTTrinborg/santa-vs-grinch/blob/4e111e995c546cdb3fb966a44b5ac43a99f8a7e0/jev.py)

## Limits and data handling

Only three known faults are supported, and the detective has no unknown-answer option. The game changes resources in the k3d-arena cluster. Published comparisons are small upstream tests and were not reproduced.

## Review and maintenance

Reviewed **2027-01-02** (Europe/Sofia) at [commit 4e111e995c54](https://github.com/JTTrinborg/santa-vs-grinch/tree/4e111e995c546cdb3fb966a44b5ac43a99f8a7e0). Inspected the upstream README, repository file list (no LICENSE file), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm ci and npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
