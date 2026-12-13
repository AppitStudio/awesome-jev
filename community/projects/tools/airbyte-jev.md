# airbyte-jev by gbesse (sidecar that adds Jev routes to Airbyte Protocol record streams and keeps STATE messages)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

A sidecar process that sits between an Airbyte source and destination: it reads Airbyte Protocol JSONL, asks Jev one question about a chosen field of each record, adds the route and probability, and passes STATE messages through untouched.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/gbesse/airbyte-jev) |
| Maintainer | [gbesse](https://github.com/gbesse). Independently curated. |
| Format | Python CLI (Airbyte Protocol stream transformer) |
| Requirements | Python 3 and a TypeSafe API key; an Airbyte source/destination you can pipe. |
| License | [MIT](https://github.com/gbesse/airbyte-jev/blob/52dc58a75f5cdcf69f671d2d989b412814d890b9/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev_common.py`](https://github.com/gbesse/airbyte-jev/blob/52dc58a75f5cdcf69f671d2d989b412814d890b9/jev_common.py) at the pinned commit. |

## When to use

- Adding a semantic label to records in transit without changing the source or destination connector.
- Mismatch: an in-platform Airbyte plugin; this is a separate process.

## How it works

`jev_common.py` posts each record's field to TypeSafe's System One API (`jev-1.13.0`) and maps the probability to yes, no or review; `airbyte_jev.py` handles the protocol stream. Integration evidence: [`jev_common.py`](https://github.com/gbesse/airbyte-jev/blob/52dc58a75f5cdcf69f671d2d989b412814d890b9/jev_common.py).

## Get started

Pipe a source's output through the script.

```sh
python airbyte_jev.py --field review --question "Does this review recommend the movie?" < source.jsonl > classified.jsonl
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Transformer: [github.com/gbesse/airbyte-jev/blob/52dc58a75f5cdcf69f671d2d989b412814d890b9/airbyte_jev.py](https://github.com/gbesse/airbyte-jev/blob/52dc58a75f5cdcf69f671d2d989b412814d890b9/airbyte_jev.py)

## Limits and data handling

The chosen field of every record goes to TypeSafe, one call per record.

## Review and maintenance

Reviewed **2026-12-14** (Europe/Sofia) at [commit 52dc58a75f5c](https://github.com/gbesse/airbyte-jev/tree/52dc58a75f5cdcf69f671d2d989b412814d890b9). Inspected the README, LICENSE and `jev_common.py` at the pinned commit; nothing was installed or run on the review host. README in French, English and Spanish. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
