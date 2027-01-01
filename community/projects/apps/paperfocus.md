# PaperFocus

[All projects](../README.md) · [Web apps](README.md#web-apps)

Local PDF reader that uses Jev to score passages against a question and highlights the strongest evidence on the original research paper.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/YiLight0/paperfocus) |
| Tags | `Source unverified` · `Free source build` · `BYOK` |
| Product homepage | [github.com/YiLight0/paperfocus](https://github.com/YiLight0/paperfocus) — source repository; run from source. |
| Pricing and access | Readable source with no license file; live analysis requires your own TypeSafe API key and may incur inference charges. Checked 2027-01-01. |
| Jev evidence | [server.py](https://github.com/YiLight0/paperfocus/blob/a1f5f9761e7931dc8cfd611cabb74455275f6e22/server.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. |
| Maintainer | [YiLight0](https://github.com/YiLight0). Independently curated. |
| Format | Local web app (Python) |
| Platform and availability | Browser interface served locally at 127.0.0.1:8765; Windows launcher included. |
| Jev's role | Jev screens paragraphs for relevance to the question and then scores individual sentences, figures via captions, and other evidence; local code ranks and renders the highlights. |
| Requirements | Python 3.10+; a TypeSafe API key. |
| License | No license file at the reviewed commit, so no open-source license is granted; reuse terms are unverified. |

## When to use

- You want to locate evidence for a specific question inside the original paper.
- You prefer highlighted source passages over a generated summary.

## How it works

PyMuPDF extracts paragraphs, sentences and captions locally. The server sends candidate text and the question to TypeSafe's /v1/systemone endpoint in stages, validates the returned scores and maps the selected evidence back to page coordinates. Results can be viewed in original or relevance order and exported as JSON.

## Get started

Clone and install:

```sh
git clone https://github.com/YiLight0/paperfocus.git
cd paperfocus
python -m pip install -r requirements.txt
```

Create .env from the included template with TYPESAFE_API_KEY, or enter the key temporarily through Connect Jev. Run python server.py, open `http://127.0.0.1:8765`, import a PDF and ask a question. Live analysis may incur charges.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/YiLight0/paperfocus/blob/a1f5f9761e7931dc8cfd611cabb74455275f6e22/README.md)
- Jev integration: [server.py](https://github.com/YiLight0/paperfocus/blob/a1f5f9761e7931dc8cfd611cabb74455275f6e22/server.py)

## Limits and data handling

Default limits are 200 MB, 100 pages and 5,000 extracted sentences per PDF. Text must be extractable; scanned papers need separate OCR. Candidate text and the user's question are sent to TypeSafe, while PDF parsing and rendering stay local. Complex layouts can be segmented imperfectly. No license file was found.

## Review and maintenance

Reviewed **2027-01-01** (Europe/Sofia) at [commit a1f5f9761e79](https://github.com/YiLight0/paperfocus/tree/a1f5f9761e7931dc8cfd611cabb74455275f6e22). Inspected the upstream README, repository file list (no LICENSE file), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
