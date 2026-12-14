# Soft-Hinge Jev traffic signal study by tasadapullo-svg (SUMO experiments on Jev as a supervisory layer for adaptive traffic signal control)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

The code and artifacts for a study of Jev as a supervisory decision layer above physics-constrained adaptive traffic signal control under sparse floating-car data. It includes probe suites, closed-loop SUMO/TraCI benchmarks, stress tests and audit scripts, with raw Jev responses and calibration files checked in so most analyses can be rerun offline.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/tasadapullo-svg/Soft-Hinge-JEV-Low-FCD-20261214) |
| Maintainer | [tasadapullo-svg](https://github.com/tasadapullo-svg). Independently curated. |
| Format | Python research code and data (SUMO/TraCI) |
| Requirements | Python with SUMO/TraCI; `TYPESAFE_API_KEY` and `typesafe_sdk` only for the online probe and closed-loop stages. |
| License | [MIT](https://github.com/tasadapullo-svg/Soft-Hinge-JEV-Low-FCD-20261214/blob/81052e714ec7bfa26359eaff9014e586d918b65c/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`00_G05_clean_probes/run_g05_probes.py`](https://github.com/tasadapullo-svg/Soft-Hinge-JEV-Low-FCD-20261214/blob/81052e714ec7bfa26359eaff9014e586d918b65c/00_G05_clean_probes/run_g05_probes.py) at the pinned commit. |

## When to use

- Transport researchers looking at where a decision model can safely supervise, but not replace, a signal controller.
- Mismatch: deployable signal control; this is simulation research.

## How it works

`run_g05_probes.py` and the closed-loop supervisors use `typesafe_sdk` (`TypeSafeClient` with Choice, Noul and Score questions) against `jev-1.14.0`, with an API cache so audits replay saved responses. The README lists which stages make live calls. Integration evidence: [`00_G05_clean_probes/run_g05_probes.py`](https://github.com/tasadapullo-svg/Soft-Hinge-JEV-Low-FCD-20261214/blob/81052e714ec7bfa26359eaff9014e586d918b65c/00_G05_clean_probes/run_g05_probes.py).

## Get started

Read the README's stage map, rerun the offline audits, and set a key only for the online stages.

```sh
git clone https://github.com/tasadapullo-svg/Soft-Hinge-JEV-Low-FCD-20261214.git
# offline audits replay cached responses; online stages need:
export TYPESAFE_API_KEY=...
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README with stage map: [github.com/tasadapullo-svg/Soft-Hinge-JEV-Low-FCD-20261214/blob/81052e714ec7bfa26359eaff9014e586d918b65c/README.md](https://github.com/tasadapullo-svg/Soft-Hinge-JEV-Low-FCD-20261214/blob/81052e714ec7bfa26359eaff9014e586d918b65c/README.md)
- Zenodo record: [doi.org/10.5281/zenodo.20919480](https://doi.org/10.5281/zenodo.20919480)

## Limits and data handling

Simulated traffic state goes to TypeSafe in the online stages only. The paper's accuracy, safety and cost figures are the author's and are not repeated or verified here. Created 2026-12-14.

## Review and maintenance

Reviewed **2026-12-14** (Europe/Sofia) at [commit 81052e714ec7](https://github.com/tasadapullo-svg/Soft-Hinge-JEV-Low-FCD-20261214/tree/81052e714ec7bfa26359eaff9014e586d918b65c). Inspected the README, LICENSE status and `00_G05_clean_probes/run_g05_probes.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
