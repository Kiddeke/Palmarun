# Palmarun

The website for **[Palma](https://github.com/Kiddeke/Palma)**, the Catholic
running tracker for iPhone — served at **palmarun.com**.

Plain static HTML/CSS, no build step. The design tokens in `css/site.css`
(palm, sand, gold, crimson; Fraunces + Archivo) mirror the app's
`src/theme/colors.ts` and `src/theme/typography.ts` — keep them in sync so
the site and the app look like one product.

## Pages

- `index.html` — marketing landing page
- `privacy.html` — privacy policy (App Store review requires this URL)
- `support.html` — support / FAQ (App Store review requires this URL)
- `404.html` — not-found page
- `assets/` — app icon, favicon, and the frond mark (copied from the Palma repo)

## Preview locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploying to palmarun.com (GitHub Pages)

One-time setup:

1. Merge this branch into `master`.
2. In this repo's **Settings → Pages**, set Source to **Deploy from a
   branch**, branch `master`, folder `/ (root)`.
3. The `CNAME` file in the repo root already points Pages at
   `palmarun.com`. In **Settings → Pages → Custom domain**, enter
   `palmarun.com` and enable **Enforce HTTPS** once the certificate is
   issued.
4. At your DNS provider for palmarun.com, add:
   - Four **A** records on the apex (`@`) → `185.199.108.153`,
     `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - A **CNAME** record on `www` → `kiddeke.github.io`

After that, every push to `master` deploys automatically.

## App Store Connect URLs

- Marketing URL: `https://palmarun.com`
- Support URL: `https://palmarun.com/support.html`
- Privacy Policy URL: `https://palmarun.com/privacy.html`
