# JevPOC by JonesDevlin (sorts a folder of pictures into modern, fantasy or review with Jev's image preview)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Single Python script that asks Jev two questions about each picture in a folder (is it clearly a modern or fantasy scene, and which) and moves the original file into `modern`, `fantasy` or `review`. Pictures below the confidence threshold or out of category go to `review` instead of being forced into a label, a failed call leaves the file in place, and `--dry-run` prints decisions without moving anything. Only a resized JPEG is sent.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/JonesDevlin/JevPOC) |
| Maintainer | [JonesDevlin](https://github.com/JonesDevlin). Independently curated. |
| Format | Python script (CLI) |
| Requirements | Python 3.11+; `typesafe-sdk[pil]`; a TypeSafe API key with access to the image preview. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`classify_images.py`](https://github.com/JonesDevlin/JevPOC/blob/d567ea0f70328e1bfb3774ac1551904a15e3b336/classify_images.py) at the pinned commit. |

## When to use

- A small, readable example of image classification with a review bucket for low-confidence answers.
- Mismatch: large photo libraries; it is a proof of concept for two categories.

## How it works

`classify_images.py` resizes each image, sends a Noul and a Choice question to `jev-1.14.0` with the `TypeSafe-Danger-Zone-Images: true` preview header through `typesafe-sdk`, and moves the file by threshold. Integration evidence: [`classify_images.py`](https://github.com/JonesDevlin/JevPOC/blob/d567ea0f70328e1bfb3774ac1551904a15e3b336/classify_images.py).

## Get started

Create a virtualenv, install the SDK with Pillow and run a dry run on a folder.

```sh
git clone https://github.com/JonesDevlin/JevPOC && cd JevPOC
uv venv --python 3.12 .venv && uv pip install --python .venv/bin/python "typesafe-sdk[pil]"
export TYPESAFE_API_KEY=...
.venv/bin/python classify_images.py ~/Pictures/inbox --dry-run
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README usage: [github.com/JonesDevlin/JevPOC#usage](https://github.com/JonesDevlin/JevPOC#usage)

## Limits and data handling

Resized images go to TypeSafe; image input is an opt-in preview. `--dry-run` still calls Jev. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) at [commit d567ea0f7032](https://github.com/JonesDevlin/JevPOC/tree/d567ea0f70328e1bfb3774ac1551904a15e3b336). Inspected the README, licence status (no licence file) and `classify_images.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
