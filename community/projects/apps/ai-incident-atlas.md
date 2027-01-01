# AI Incident Atlas

[All projects](../README.md) · [Web apps](README.md#web-apps)

Portuguese and English map and timeline that uses Jev to classify public news about AI security incidents and group reports of the same event.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/prof-fabiosantos/ai-incident-atlas) |
| Tags | `Source unverified` · `Free source build` · `BYOK` |
| Product homepage | [github.com/prof-fabiosantos/ai-incident-atlas](https://github.com/prof-fabiosantos/ai-incident-atlas) — source repository; run from source. |
| Pricing and access | Readable source with no license file; live classification requires your own TypeSafe API key and may incur inference and hosting charges. Checked 2027-01-01. |
| Jev evidence | [observatorio.py](https://github.com/prof-fabiosantos/ai-incident-atlas/blob/01cb4708714f437a34a81dd4fff0d1e6dbe1a85f/observatorio.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. |
| Maintainer | [prof-fabiosantos](https://github.com/prof-fabiosantos). Independently curated. |
| Format | Static web app (Python, D3) |
| Platform and availability | Static website; build from source with Python, or publish the site directory to Vercel. |
| Jev's role | Jev classifies each news item by incident type, severity, confirmation, company, country and timing, and decides whether pairs of reports concern the same incident. |
| Requirements | Python and the dependencies in requirements.txt; TYPESAFE_API_KEY for live collection. |
| License | No license file at the reviewed commit, so no open-source license is granted; reuse terms are unverified. |

## When to use

- You want to follow reported AI security incidents on a map or timeline.
- You need an example of classifying and deduplicating news into events with manual corrections.

## How it works

The collector reads security feeds and Google News and discards unrelated items with keyword rules. Jev answers seven typed questions about each remaining article and then compares candidate pairs. Manual corrections in correcoes.csv persist across exports. A static exporter writes JSON for the D3 map and timeline.

## Get started

Run the offline mock test, then collect and export:

```sh
git clone https://github.com/prof-fabiosantos/ai-incident-atlas.git
cd ai-incident-atlas
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python testar_sem_api.py
export TYPESAFE_API_KEY=your_key_here
python observatorio.py atualizar
python exportar.py site
python -m http.server 8080 --directory site
```

Open `http://localhost:8080`. Live collection may incur TypeSafe charges.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/prof-fabiosantos/ai-incident-atlas/blob/01cb4708714f437a34a81dd4fff0d1e6dbe1a85f/README.md)
- Jev integration: [observatorio.py](https://github.com/prof-fabiosantos/ai-incident-atlas/blob/01cb4708714f437a34a81dd4fff0d1e6dbe1a85f/observatorio.py)

## Limits and data handling

Classification is automatic and can be wrong; severity reflects what the news reported rather than an independent investigation. Collected articles are sent to TypeSafe for classification. The repository stores only each article's title, link, publisher and date. No license file was found.

## Review and maintenance

Reviewed **2027-01-01** (Europe/Sofia) at [commit 01cb4708714f](https://github.com/prof-fabiosantos/ai-incident-atlas/tree/01cb4708714f437a34a81dd4fff0d1e6dbe1a85f). Inspected the upstream README, repository file list (no LICENSE file), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
