# tacter-sunset-static-page

Static shutdown announcement page served at **[tacter.com](https://tacter.com)** via GitHub Pages.

## What's here

| File | Purpose |
|------|---------|
| `index.html` | Single-page shutdown notice with auto-detected language and a manual switcher (EN / ES / DE / FR / PT / PL / TR / VI) |
| `404.html` | Catches any unmatched `tacter.com/*` path and redirects to `/` |
| `favicon.svg` | Brand favicon |
| `CNAME` | Tells GitHub Pages to serve the site at `tacter.com` |

No build step, no dependencies. The page is plain HTML/CSS/JS.

## Hosting

- **tacter.com** → GitHub Pages (this repo, `master` branch, root folder)
- **tacter.app** → 301 redirect to `https://tacter.com`

## Making changes

Edit `index.html` and push to `master`. GitHub Pages deploys automatically within ~1 minute.
