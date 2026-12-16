# tailor by rawsab (Chrome extension where Jev picks which resume version to send for a job posting)

[All projects](../README.md) · [Browser extensions](README.md#browser-extensions)

Right-click a job posting and choose Pick resume: tailor finds the job description (LinkedIn, Glassdoor, JobPosting data, or highlighted text), asks Jev which of your resume versions fits best, flags eligibility blockers and missing skills, and keeps a history of what you sent. It only names the file; it never stores or uploads resumes.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/rawsab/tailor) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/rawsab/tailor#readme) (source-built; no separate product site verified). |
| Pricing and access | Free MIT source build; Jev calls are billed to your own TypeSafe key. Checked 2026-12-16. |
| Jev evidence | [`jev.js`](https://github.com/rawsab/tailor/blob/782c4ce083f5a70c44f444bfb7d8f271ff6e1608/jev.js) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [rawsab](https://github.com/rawsab) (Rawsab Said). Independently curated. |
| Format | Chrome extension (Manifest V3, v1.2) |
| Platform and availability | Chrome (load unpacked from source). |
| Jev's role | Matcher: Jev compares the posting with your resume-version descriptions and check questions and picks the version to send; the extension does nothing without a Jev key. |
| Requirements | Chrome, a TypeSafe key, and a `catalog.json` describing your resume versions (template and prompt included). |
| License | [MIT](https://github.com/rawsab/tailor/blob/782c4ce083f5a70c44f444bfb7d8f271ff6e1608/LICENSE) |

## When to use

- You keep several resume versions and want a quick, consistent pick per posting.
- Mismatch: if you need resume writing or tailoring; it only picks among versions you already have.

## How it works

`jev.js` sends the posting text, your version descriptions and your check questions to `api.typesafe.ai/v1/systemone` (`jev-latest`) and shows the chosen version, the match and the checks. `test_pick.mjs` validates your catalog. Integration evidence: [`jev.js`](https://github.com/rawsab/tailor/blob/782c4ce083f5a70c44f444bfb7d8f271ff6e1608/jev.js).

## Get started

Clone the repo, create your catalog, check it, then load the extension and paste your key in its settings.

```sh
git clone https://github.com/rawsab/tailor
cd tailor
cp catalog.example.json catalog.json   # or follow CATALOG_PROMPT.md
node test_pick.mjs
# chrome://extensions → Developer mode → Load unpacked → this folder
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Catalog prompt: [github.com/rawsab/tailor/blob/782c4ce083f5a70c44f444bfb7d8f271ff6e1608/CATALOG_PROMPT.md](https://github.com/rawsab/tailor/blob/782c4ce083f5a70c44f444bfb7d8f271ff6e1608/CATALOG_PROMPT.md)
- Example catalog: [github.com/rawsab/tailor/blob/782c4ce083f5a70c44f444bfb7d8f271ff6e1608/catalog.example.json](https://github.com/rawsab/tailor/blob/782c4ce083f5a70c44f444bfb7d8f271ff6e1608/catalog.example.json)

## Limits and data handling

Each pick sends the posting text, your version descriptions and your check questions to TypeSafe; your key and history stay in the browser. Job-site layouts change, so text extraction can grab the wrong section (highlight to override). Created 2026-12-16; single maintainer.

## Review and maintenance

Reviewed **2026-12-16** (Europe/Sofia) at [commit 782c4ce083f5](https://github.com/rawsab/tailor/tree/782c4ce083f5a70c44f444bfb7d8f271ff6e1608). Inspected the README, LICENSE, manifest and `jev.js` at the pinned commit; the extension was not loaded or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
