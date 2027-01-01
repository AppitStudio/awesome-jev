# Bard Assist

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Statamic editor addon that uses Jev to suggest which structured Bard set each paragraph should become and lets editors accept or undo the suggestion.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/goldnead/statamic-bard-assist) |
| Maintainer | [goldnead](https://github.com/goldnead). Independently curated. |
| Format | PHP addon for Statamic |
| Requirements | Statamic 6.34+ with Bard; PHP 8.2+; Composer; a TypeSafe or Vercel AI Gateway API key. |
| License | [MIT](https://github.com/goldnead/statamic-bard-assist/blob/bda435fa0f307c9a6c80c49886e1a82facb2cbc2/LICENSE.md) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [src/Jev.php](https://github.com/goldnead/statamic-bard-assist/blob/bda435fa0f307c9a6c80c49886e1a82facb2cbc2/src/Jev.php) at the pinned commit. |

## When to use

- Your Statamic editors write plain paragraphs that must become structured content blocks.
- You want content-structuring suggestions that an editor reviews before applying.

## How it works

For Bard fields that opt in, the Statamic server sends paragraph text, field definitions and earlier editor corrections to Jev, directly or through Vercel AI Gateway. Jev chooses among the configured sets and maps lines to fields without writing new text. Below a threshold the editor is asked to choose. Nothing changes until the editor accepts. Integration evidence: [src/Jev.php](https://github.com/goldnead/statamic-bard-assist/blob/bda435fa0f307c9a6c80c49886e1a82facb2cbc2/src/Jev.php) at the pinned commit.

## Get started

Install in a Statamic project and set BARD_ASSIST_API_KEY in .env:

```sh
composer require goldnead/statamic-bard-assist
```

Enable Bard Assist on a Bard field in the blueprint:

```yaml
content:
  type: bard
  bard_assist: true
```

Keep the field's existing sets configuration. Write paragraphs separated by an empty line and click a suggestion to accept it. Inference calls may incur provider charges; Statamic itself may have separate licensing costs.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/goldnead/statamic-bard-assist/blob/bda435fa0f307c9a6c80c49886e1a82facb2cbc2/README.md)
- config/bard-assist.php: [config/bard-assist.php](https://github.com/goldnead/statamic-bard-assist/blob/bda435fa0f307c9a6c80c49886e1a82facb2cbc2/config/bard-assist.php)
- Jev integration: [src/Jev.php](https://github.com/goldnead/statamic-bard-assist/blob/bda435fa0f307c9a6c80c49886e1a82facb2cbc2/src/Jev.php)

## Limits and data handling

Supports top-level Bard fields only. Paragraphs, neighboring context and link-target metadata are sent to TypeSafe or Vercel. The latest twelve corrections are stored in the browser and sent with later requests from that field, including for another user of the same browser profile. Clear the control panel's site data to remove them.

## Review and maintenance

Reviewed **2027-01-01** (Europe/Sofia) at [commit bda435fa0f30](https://github.com/goldnead/statamic-bard-assist/tree/bda435fa0f307c9a6c80c49886e1a82facb2cbc2). Inspected the upstream README, LICENSE.md (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
