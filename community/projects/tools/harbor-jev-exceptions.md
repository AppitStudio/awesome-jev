# Harbor Jev Exceptions by gbesse (rates the quality of a CVE exception request for a Harbor image as supported, weak or review)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A service that judges whether a request to accept a vulnerability exception for a Harbor container image is well argued (`supported`, `weak` or `review`), never whether the image is safe. It takes Harbor's scan-completed webhook, a person submits the justification and mitigations, and a human decides; it changes no allowlist and authorizes no deployment.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/gbesse/harbor-jev-exceptions) |
| Maintainer | [gbesse](https://github.com/gbesse). Independently curated. |
| Format | Python webhook service |
| Requirements | Python 3 with `requirements.txt`, Harbor with a `SCANNING_COMPLETED` webhook, `TYPESAFE_API_KEY`, `HARBOR_WEBHOOK_TOKEN` and `JEV_REVIEW_TOKEN`. |
| License | [MIT](https://github.com/gbesse/harbor-jev-exceptions/blob/a5255bf8fe03901ef505c984af605b1d5bc689be/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev.py`](https://github.com/gbesse/harbor-jev-exceptions/blob/a5255bf8fe03901ef505c984af605b1d5bc689be/jev.py) at the pinned commit. |

## When to use

- Security teams that want a consistent first read of exception requests before a human signs off.
- Mismatch: vulnerability assessment itself; it doesn't evaluate image safety.

## How it works

`jev.py` posts the scan summary and exception dossier to TypeSafe's System One API (`jev-1.13.0`); `service.py` keeps a digest and decision in SQLite and deduplicates identical submissions. Integration evidence: [`jev.py`](https://github.com/gbesse/harbor-jev-exceptions/blob/a5255bf8fe03901ef505c984af605b1d5bc689be/jev.py).

## Get started

Install, set the tokens, and run; then point Harbor's webhook at `/scan`.

```sh
python3 -m pip install -r requirements.txt
python3 app.py --demo
python3 app.py --serve   # 127.0.0.1:8098
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Example case: [github.com/gbesse/harbor-jev-exceptions/blob/a5255bf8fe03901ef505c984af605b1d5bc689be/examples/case.json](https://github.com/gbesse/harbor-jev-exceptions/blob/a5255bf8fe03901ef505c984af605b1d5bc689be/examples/case.json)

## Limits and data handling

Exception justifications and scan summaries go to TypeSafe. The README says the Jev API was tested with synthetic input.

## Review and maintenance

Reviewed **2026-12-14** (Europe/Sofia) at [commit a5255bf8fe03](https://github.com/gbesse/harbor-jev-exceptions/tree/a5255bf8fe03901ef505c984af605b1d5bc689be). Inspected the README, LICENSE and `jev.py` at the pinned commit; nothing was installed or run on the review host. README in French, English and Spanish. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
