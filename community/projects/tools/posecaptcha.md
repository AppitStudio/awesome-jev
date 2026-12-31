# poseCAPTCHA

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Embeddable camera challenge that asks Jev whether a visitor performed a requested pose and issues a single-use verification token.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/grp06/posecaptcha) |
| Maintainer | [grp06](https://github.com/grp06). Independently curated. |
| Format | JavaScript library for web forms (Node.js) |
| Requirements | Node.js 22.15 or newer; npm or pnpm; a visitor camera; TYPESAFE_API_KEY; Cloudflare Turnstile keys and shared storage for production. |
| License | [MIT](https://github.com/grp06/posecaptcha/blob/4da029188de6792b1c74cf2fd4c5ab0dfcd388f2/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [lib/judge.js](https://github.com/grp06/posecaptcha/blob/4da029188de6792b1c74cf2fd4c5ab0dfcd388f2/lib/judge.js), [lib/server.js](https://github.com/grp06/posecaptcha/blob/4da029188de6792b1c74cf2fd4c5ab0dfcd388f2/lib/server.js) at the pinned commit. |

## When to use

- You want to add a playful camera-based challenge to a web form.
- You need an example of a server-side Jev image judgment tied to a verifiable token.

## How it works

After the visitor enables the camera, the browser sends image frames to the application's server, which asks Jev through the TypeSafe SDK whether the frame shows the requested pose. By default two consecutive matches at 0.76 or higher pass a pose. A successful run returns a single-use proof that the server verifies when the form is submitted. Integration evidence: [lib/judge.js](https://github.com/grp06/posecaptcha/blob/4da029188de6792b1c74cf2fd4c5ab0dfcd388f2/lib/judge.js), [lib/server.js](https://github.com/grp06/posecaptcha/blob/4da029188de6792b1c74cf2fd4c5ab0dfcd388f2/lib/server.js) at the pinned commit.

## Get started

From your application directory, initialize the local preview:

```sh
npx posecaptcha init
```

The initial localhost preview works without keys. To integrate with a Next.js form, preview the changes and then apply them:

```sh
npx posecaptcha protect app/signup/page.tsx
npx posecaptcha protect app/signup/page.tsx --apply
```

Live camera checks send images to TypeSafe and may incur charges.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/grp06/posecaptcha/blob/4da029188de6792b1c74cf2fd4c5ab0dfcd388f2/README.md)
- public/index.html: [public/index.html](https://github.com/grp06/posecaptcha/blob/4da029188de6792b1c74cf2fd4c5ab0dfcd388f2/public/index.html)
- Jev integration: [lib/judge.js](https://github.com/grp06/posecaptcha/blob/4da029188de6792b1c74cf2fd4c5ab0dfcd388f2/lib/judge.js)
- Jev integration: [lib/server.js](https://github.com/grp06/posecaptcha/blob/4da029188de6792b1c74cf2fd4c5ab0dfcd388f2/lib/server.js)

## Limits and data handling

Upstream describes this as experimental: recorded, synthetic or virtual camera input can pass, and Jev can misjudge poses. Keep independent abuse protection and provide an accessible alternative for people who cannot use a camera. Camera images go to the application's backend and then to TypeSafe; that processing should be disclosed to users.

## Review and maintenance

Reviewed **2026-12-31** (Europe/Sofia) at [commit 4da029188de6](https://github.com/grp06/posecaptcha/tree/4da029188de6792b1c74cf2fd4c5ab0dfcd388f2). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
