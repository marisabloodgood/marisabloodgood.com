# marisabloodgood.com

Personal portfolio site, hosted on GitHub Pages. It's plain HTML and CSS, with no build step.

## Files

- `index.html`: the page itself. Look for `TODO` comments marking text to replace.
- `styles.css`: colors, fonts, and layout. The colors are variables at the top, with a dark-mode set below them.
- `404.html`: shown for missing pages.
- `favicon.svg`: the browser-tab icon.

## Edit locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Publish

Every push to `main` redeploys the site through GitHub Pages (Settings → Pages → Deploy from branch `main`, folder `/`).

## Custom domain

The site is served at https://marisabloodgood.com. The `CNAME` file in this repo tells GitHub Pages which domain to use, so don't delete it.

The domain was bought through Google Workspace. Its registration is held by Squarespace Domains, and it renews through Workspace billing.

- **DNS lives in Squarespace, not in Google:** go to account.squarespace.com, open Domains, then marisabloodgood.com, then DNS Settings. Sign in with Google as `mb@marisabloodgood.com`. The Admin console links there from Account → Domains → Manage domains → View details → "Manage domain (via Squarespace)".
- **Website records**, under Custom records:
  - `A` records for `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
  - `CNAME` for `www`: `marisabloodgood.github.io`
- **Email records** (MX, SPF, DKIM) point to Google Workspace. Leave them alone, or `mb@marisabloodgood.com` will stop receiving mail.
