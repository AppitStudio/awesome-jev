# SeaTunnel Jev transform by gbesse (row-level Apache SeaTunnel Python transform that adds a Jev route, probability and SHA-256 digest)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

A row-level Python Transform for Apache SeaTunnel: each row is sent to Jev with your question, and the transform adds `route`, `probability` and a SHA-256 digest of the input so downstream sinks can filter or audit decisions.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/gbesse/seatunnel-jev) |
| Maintainer | [gbesse](https://github.com/gbesse). Independently curated. |
| Format | Apache SeaTunnel Python transform |
| Requirements | SeaTunnel with the Python transform (documented on the Next branch); `JEV_API_KEY` on every worker; `/usr/bin/python3` allowlisted. |
| License | [MIT](https://github.com/gbesse/seatunnel-jev/blob/4981568ceb09af65550a253857389a3301b41d64/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev_common.py`](https://github.com/gbesse/seatunnel-jev/blob/4981568ceb09af65550a253857389a3301b41d64/jev_common.py) at the pinned commit. |

## When to use

- Data engineers who want a Jev decision column added to rows flowing through a SeaTunnel job.
- Mismatch: SeaTunnel versions without the Python transform; check your deployed version first.

## How it works

`seatunnel_jev.py` calls `jev_common.py`, which posts each row's text to TypeSafe's System One API (`jev-1.13.0`) and returns the route and probability. Integration evidence: [`jev_common.py`](https://github.com/gbesse/seatunnel-jev/blob/4981568ceb09af65550a253857389a3301b41d64/jev_common.py).

## Get started

Copy both Python files to each worker, export the key, enable the transform and adapt the example config.

```sh
git clone https://github.com/gbesse/seatunnel-jev.git
sudo mkdir -p /opt/seatunnel-jev && sudo cp seatunnel-jev/*.py /opt/seatunnel-jev/
export JEV_API_KEY=...   # then adapt example.conf
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Example job config: [github.com/gbesse/seatunnel-jev/blob/4981568ceb09af65550a253857389a3301b41d64/example.conf](https://github.com/gbesse/seatunnel-jev/blob/4981568ceb09af65550a253857389a3301b41d64/example.conf)

## Limits and data handling

Every processed row goes to TypeSafe, one call per row, so cost scales with row count. Community example.

## Review and maintenance

Reviewed **2026-12-14** (Europe/Sofia) at [commit 4981568ceb09](https://github.com/gbesse/seatunnel-jev/tree/4981568ceb09af65550a253857389a3301b41d64). Inspected the README, LICENSE status and `jev_common.py` at the pinned commit; nothing was installed or run on the review host. README in French, English and Spanish. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
