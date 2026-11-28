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

## Custom domain (moving off Squarespace)

1. In the repo, go to **Settings → Pages → Custom domain**, enter `marisabloodgood.com`, and save. GitHub adds a `CNAME` file.
2. At your domain's DNS provider, replace the Squarespace records:
   - `A` records for `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `CNAME` for `www`: `<your-github-username>.github.io`
3. Once the certificate is issued, tick **Enforce HTTPS**.
