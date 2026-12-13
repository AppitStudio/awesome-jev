# QGIS Jev Feature Review by gbesse (QGIS plugin that triages selected features' attributes with Jev and keeps exact feature IDs)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

An experimental QGIS plugin: select features on a vector layer and Jev routes each record's attributes to `consistent`, `needs_review` or `out_of_scope`, with low-confidence answers always sent to review. Geometry is never sent, results are previewed against feature IDs, and version 0.1.0 applies no layer edits.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/gbesse/qgis-jev-review) |
| Maintainer | [gbesse](https://github.com/gbesse). Independently curated. |
| Format | QGIS plugin (Python) |
| Requirements | QGIS with Python plugins; `TYPESAFE_API_KEY` in the QGIS process environment. |
| License | [MIT](https://github.com/gbesse/qgis-jev-review/blob/d05c9b05c87d3f671e08a3d8e7b8ec1d907acf25/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev_qgis_review/client.py`](https://github.com/gbesse/qgis-jev-review/blob/d05c9b05c87d3f671e08a3d8e7b8ec1d907acf25/jev_qgis_review/client.py) at the pinned commit. |

## When to use

- GIS data-quality checks where a reviewer wants records flagged, not edited, with the feature ID kept.
- Mismatch: spatial analysis; it doesn't look at geometry or spatial relationships.

## How it works

`jev_qgis_review/client.py` posts the selected records' attributes to TypeSafe's System One API (`jev-1.13.0`); `core.py` validates probabilities and thresholds and computes the review status. Integration evidence: [`jev_qgis_review/client.py`](https://github.com/gbesse/qgis-jev-review/blob/d05c9b05c87d3f671e08a3d8e7b8ec1d907acf25/jev_qgis_review/client.py).

## Get started

Run the offline tests and demo, then package the plugin and install it from ZIP.

```sh
python3 -m unittest discover -s tests && python3 demo.py
sh scripts/package.sh   # then Plugins → Install from ZIP
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Plugin entry: [github.com/gbesse/qgis-jev-review/blob/d05c9b05c87d3f671e08a3d8e7b8ec1d907acf25/jev_qgis_review/plugin.py](https://github.com/gbesse/qgis-jev-review/blob/d05c9b05c87d3f671e08a3d8e7b8ec1d907acf25/jev_qgis_review/plugin.py)

## Limits and data handling

Attribute values of selected features go to TypeSafe; the MVP sends all visible fields on the active layer, so check sensitivity first. Preview only in 0.1.0.

## Review and maintenance

Reviewed **2026-12-14** (Europe/Sofia) at [commit d05c9b05c87d](https://github.com/gbesse/qgis-jev-review/tree/d05c9b05c87d3f671e08a3d8e7b8ec1d907acf25). Inspected the README, LICENSE and `jev_qgis_review/client.py` at the pinned commit; nothing was installed or run on the review host. README in French, English and Spanish. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
