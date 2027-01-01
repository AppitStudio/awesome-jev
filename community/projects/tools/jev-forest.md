# Jev Forest

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Local visual editor for building and tracing Jev decision trees and comparing decision architectures on labeled examples.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/bjn-blt/jev-forest) |
| Maintainer | [bjn-blt](https://github.com/bjn-blt). Independently curated. |
| Format | Python backend and web Studio; portable Windows app |
| Requirements | Python 3.12+, Node.js 22.12+ and npm, or the Windows x64 portable download; a TypeSafe API key only for live Jev runs. |
| License | [MIT](https://github.com/bjn-blt/jev-forest/blob/7dee2d677a82812c53cb0b8aa6dff6d098440116/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [backend/app/providers/jev.py](https://github.com/bjn-blt/jev-forest/blob/7dee2d677a82812c53cb0b8aa6dff6d098440116/backend/app/providers/jev.py) at the pinned commit. |

## When to use

- You want to design branching Jev decisions visually.
- You want to compare several decision-tree layouts on the same labeled cases.

## How it works

Users edit graphs whose decision nodes ask Choice, Score or Noul questions. In live mode the backend uses AsyncTypeSafeClient to send the input and preceding decisions to TypeSafe, validates the returned answers and records traces. Mock mode uses deterministic offline responses. Experiments run labeled cases through different architectures and export JSON reports. Integration evidence: [backend/app/providers/jev.py](https://github.com/bjn-blt/jev-forest/blob/7dee2d677a82812c53cb0b8aa6dff6d098440116/backend/app/providers/jev.py) at the pinned commit.

## Get started

For Windows, download Jev-Forest-0.1.1-Windows-x64.exe and SHA256SUMS.txt from the [upstream releases](https://github.com/bjn-blt/jev-forest/releases/latest) and compare the checksum. On Linux or macOS, install dependencies from a checkout:

```sh
git clone https://github.com/bjn-blt/jev-forest.git
cd jev-forest
python3 -m venv backend/.venv
backend/.venv/bin/python -m pip install -r backend/requirements.lock.txt -e './backend[dev]'
npm ci --prefix frontend
```

Start the backend and Studio in separate terminals as described in the README. Select Customer Support Forest, leave Mock selected and click Run forest. For live runs, copy .env.example to .env, set TYPESAFE_API_KEY, restart the backend and select Jev; live calls may incur charges.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/bjn-blt/jev-forest/blob/7dee2d677a82812c53cb0b8aa6dff6d098440116/README.md)
- docs/desktop.md: [docs/desktop.md](https://github.com/bjn-blt/jev-forest/blob/7dee2d677a82812c53cb0b8aa6dff6d098440116/docs/desktop.md)
- backend/tests/test_jev.py: [backend/tests/test_jev.py](https://github.com/bjn-blt/jev-forest/blob/7dee2d677a82812c53cb0b8aa6dff6d098440116/backend/tests/test_jev.py)
- Jev integration: [backend/app/providers/jev.py](https://github.com/bjn-blt/jev-forest/blob/7dee2d677a82812c53cb0b8aa6dff6d098440116/backend/app/providers/jev.py)

## Limits and data handling

Mock responses demonstrate the engine and do not measure Jev accuracy. The upstream Windows guide says live Jev calls have not been tested there, and the Windows executable is unsigned. Live execution sends the supplied input and preceding decisions to TypeSafe; mock execution does not contact the model API.

## Review and maintenance

Reviewed **2027-01-01** (Europe/Sofia) at [commit 7dee2d677a82](https://github.com/bjn-blt/jev-forest/tree/7dee2d677a82812c53cb0b8aa6dff6d098440116). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
