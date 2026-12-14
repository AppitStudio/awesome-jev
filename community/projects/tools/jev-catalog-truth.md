# Jev Backstage Catalog Truth by gbesse (checks whether a Backstage component descriptor change matches its stated reason and README)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Compares two versions of a Backstage `catalog-info.yaml` with the stated reason for the change and a README excerpt, and Jev returns `consistent`, `contradiction` or `review`. Owner or lifecycle changes always go to human review, and the tool never edits the catalog or YAML files.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/gbesse/jev-catalog-truth) |
| Maintainer | [gbesse](https://github.com/gbesse). Independently curated. |
| Format | Python CLI |
| Requirements | Python 3 with `requirements.txt`; `TYPESAFE_API_KEY` for live checks. |
| License | [MIT](https://github.com/gbesse/jev-catalog-truth/blob/ac24f2896a3f1276b53e9656b6a471d36e946805/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev.py`](https://github.com/gbesse/jev-catalog-truth/blob/ac24f2896a3f1276b53e9656b6a471d36e946805/jev.py) at the pinned commit. |

## When to use

- Platform teams reviewing Backstage catalog PRs who want description, type and owner edits checked against the service's own docs.
- Mismatch: catalog-wide audits; it checks one component change at a time.

## How it works

`jev.py` posts the descriptor diff, reason and README excerpt to TypeSafe's System One API (`jev-1.13.0`); `review_core.py` applies the deterministic owner/lifecycle rules first. Integration evidence: [`jev.py`](https://github.com/gbesse/jev-catalog-truth/blob/ac24f2896a3f1276b53e9656b6a471d36e946805/jev.py).

## Get started

Run the demo, then compare your own before/after files.

```sh
python3 -m pip install -r requirements.txt
python3 app.py --demo
python3 app.py --before old.yaml --after new.yaml --readme excerpt.txt --reason "Change reason"
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- App entry: [github.com/gbesse/jev-catalog-truth/blob/ac24f2896a3f1276b53e9656b6a471d36e946805/app.py](https://github.com/gbesse/jev-catalog-truth/blob/ac24f2896a3f1276b53e9656b6a471d36e946805/app.py)

## Limits and data handling

Descriptor fields, the reason and the README excerpt go to TypeSafe.

## Review and maintenance

Reviewed **2026-12-14** (Europe/Sofia) at [commit ac24f2896a3f](https://github.com/gbesse/jev-catalog-truth/tree/ac24f2896a3f1276b53e9656b6a471d36e946805). Inspected the README, LICENSE status and `jev.py` at the pinned commit; nothing was installed or run on the review host. README in French, English and Spanish. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
