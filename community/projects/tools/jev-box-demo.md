# Jev Box demo by Jay Miller (upload an image, describe a target, get a typed bounding box back from Jev 1.14)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

A small, dependency-free Python web app that shows Jev 1.14's `box` answer type: upload or paste an image, describe what to find, and Jev returns normalized top/right/bottom/left edges plus a confidence, drawn as an overlay with a crop view. The same request asks a `noul` presence question, so the UI can say "No result" when the target is probably absent (a Box answer always has four edges).

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/kjaymiller/jev-box-demo) |
| Maintainer | [Jay Miller (kjaymiller)](https://github.com/kjaymiller). Independently curated. |
| Format | Python stdlib web server + vanilla JS front end |
| Requirements | Python 3; an OpenRouter API key (bring your own; entered in the browser). Images are normalized to Jev's 280–1568 px per side. |
| License | [MIT](https://github.com/kjaymiller/jev-box-demo/blob/c0ddf31978314e2338ad340b1c0326f51c4b7369/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`app.py`](https://github.com/kjaymiller/jev-box-demo/blob/c0ddf31978314e2338ad340b1c0326f51c4b7369/app.py) at the pinned commit. |

## When to use

- Seeing what Jev's `box` type returns on your own images, and how to pair it with a presence probability before trusting the coordinates.
- Mismatch: production object detection, multi-object boxes, or setups that cannot send images to OpenRouter.

## How it works

`app.py` posts the image as a data URL with one `box` question and one `noul` presence question to OpenRouter's Decisions endpoint (`https://openrouter.ai/api/alpha/decisions`, model `typesafe/jev-1.14` by default, `JEV_MODEL` to override) and validates the returned coordinates before the browser draws them. Integration evidence: [`app.py`](https://github.com/kjaymiller/jev-box-demo/blob/c0ddf31978314e2338ad340b1c0326f51c4b7369/app.py).

## Get started

Run the server locally, open it in a browser and paste your OpenRouter key when prompted.

```sh
git clone https://github.com/kjaymiller/jev-box-demo.git && cd jev-box-demo
python3 app.py --port 8080
# open http://127.0.0.1:8080
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (architecture, image limits, configuration): [github.com/kjaymiller/jev-box-demo/blob/c0ddf31978314e2338ad340b1c0326f51c4b7369/README.md](https://github.com/kjaymiller/jev-box-demo/blob/c0ddf31978314e2338ad340b1c0326f51c4b7369/README.md)
- Front-end geometry and overlay: [github.com/kjaymiller/jev-box-demo/blob/c0ddf31978314e2338ad340b1c0326f51c4b7369/static/geometry.js](https://github.com/kjaymiller/jev-box-demo/blob/c0ddf31978314e2338ad340b1c0326f51c4b7369/static/geometry.js)
- Tests: [github.com/kjaymiller/jev-box-demo/tree/c0ddf31978314e2338ad340b1c0326f51c4b7369/tests](https://github.com/kjaymiller/jev-box-demo/tree/c0ddf31978314e2338ad340b1c0326f51c4b7369/tests)

## Limits and data handling

Images go to OpenRouter and the routed provider. The README also links a hosted demo on the maintainer's Fly.io Sprite: there, your OpenRouter key is kept in the browser's sessionStorage but is sent to the maintainer's server on each lookup and forwarded to OpenRouter, so prefer running it locally with your own key. First commit 2026-12-11.

## Review and maintenance

Reviewed **2026-12-12** (Europe/Sofia) at [commit c0ddf3197831](https://github.com/kjaymiller/jev-box-demo/tree/c0ddf31978314e2338ad340b1c0326f51c4b7369). Inspected the README, LICENSE and `app.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
