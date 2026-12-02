# Steady Hand Dev — Website

Public portfolio and app pages for Steady Hand Dev, hosted on GitHub Pages.

**Live:** https://steady-hand-dev.github.io/

## Pages

| File | URL | Purpose |
|---|---|---|
| `index.html` | / | Portfolio: Real Chinese (carousel + video + download links), other works (YouTube + Upwork) |
| `download/index.html` | /download/ | App download landing page, UTM → Google Play referrer |
| `privacy-policy.html` | /privacy-policy.html | Privacy Policy (English only) |
| `terms-of-use.html` | /terms-of-use.html | Terms of Use (English only) |
| `support.html` | /support.html | Support / feedback |
| `assets/shots/` | — | 5 in-app screenshots extracted from the demo video |

## Maintenance

- Swap screenshots: replace `assets/shots/01-*.jpg` ~ `05-*.jpg` (keep filenames)
- Add a project card: copy a `<a class="work">` block in `#works`, change title/link/thumbnail ID
- App status: the `.status` line in `index.html`
- View counts are hardcoded in the work cards — update manually when needed

## Publishing

Repository Settings → Pages → Source: `main` branch, `/ (root)`. Includes `.nojekyll`.

> The old repository `MapleCode86/learncn-legal` keeps the legal pages because the shipped apps link there. Its root `index.html` redirects to this site.
