# PassGate

<p align="center">
  <img src=".github/readme/banner.webp" alt="PassGate homepage hero" width="100%">
</p>

<p align="center">
  [![Live](https://img.shields.io/badge/live-passgate.incidental.site-2f4f3e?style=flat-square)](https://passgate.incidental.site/)
  ![Updates](https://img.shields.io/badge/updates-editorial-5a4a32?style=flat-square)
  ![License](https://img.shields.io/badge/license-see_pack-555555?style=flat-square)
</p>

A passkey (WebAuthn) implementation kit for small SaaS teams: a do-it-yourself template or a fixed-fee install. It is implementation help, not a security audit.

**Live site:** [https://passgate.incidental.site/](https://passgate.incidental.site/)

Listed prices on the site: **template $49**, **done-for-you install $299** (a $499 plan is also listed). Live card charges are not enabled; checkout currently runs in **test mode** only.

## Screenshots

<p align="center">
  <img src=".github/readme/desktop-light.webp" alt="PassGate on a desktop, light theme" width="78%">
  &nbsp;
  <img src=".github/readme/mobile-light.webp" alt="PassGate on a phone, light theme" width="20%">
</p>

<p align="center">
  <img src=".github/readme/desktop-dark.webp" alt="PassGate on a desktop, dark theme" width="78%">
</p>

## Highlights

- Landing page with scope, a labelled simulated walkthrough, pricing, FAQ and a template-pack page
- Template contents are documented on [template.html](https://passgate.incidental.site/template.html) (Next.js WebAuthn, migration notes, checklist, test plan)
- A free sample checklist: [samples/CHECKLIST.md](https://passgate.incidental.site/samples/CHECKLIST.md)
- Privacy, terms and refunds pages, with support at support@incidental.site
- Ten locales, with language chosen from a saved preference, `?lang=`, the browser, or a timezone fallback
- Light and dark themes

## Data sources and licences

PassGate is an independent product site. It does not audit your security and does not reuse the Always-on Usage dataset. The template pack’s own licence is described on the template page (what you may and may not do with the files). Third-party marks (WebAuthn, passkeys, and any named vendors in the compatibility notes) remain with their owners.

Interest and checkout requests, when used, go to same-origin APIs on this hostname. The interest form is rate-limited and does not ask for card details on the page itself.

## Tech stack

- Static HTML, CSS and JavaScript (`index.html`, `template.html`, `app.js`, `styles.css`) plus ten locale JSON files in `i18n/`
- Cloudflare Worker asset serving on `passgate.incidental.site`
- Optional server routes in `server/api.mjs` (interest list, checkout status, test-mode checkout), assembled by `tools/mk_deploy.mjs`
- Locale files are rebuilt with `python3 tools/build_i18n.py` (Traditional Chinese via OpenCC)

## Auto-update

This is a product marketing site, not a news crawl. There is no hourly source fetcher and no GitHub Actions deploy workflow in this repository. Content changes are edited here and published by deploying the Worker (see `ARCHITECTURE.md`).

`GET /api/checkout/status` currently reports `enabled: true` and `mode: "test"`. Live Creem charges are not enabled.

## Languages

Simplified Chinese, Traditional Chinese, English, Japanese, Korean, Malay, Vietnamese, French, Spanish and German.
