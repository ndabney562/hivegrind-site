# Deploying HiveTempo Studio Site ($0/Month Hosting)

## Required URLs for Apple App Store Connect & OAuth Reviews
- Marketing / Support URL: `https://hivetempo.app/` and `https://hivetempo.app/support.html`
- Privacy Policy URL: `https://hivetempo.app/privacy.html` (includes Google YouTube Limited Use disclosure)
- Terms of Service URL: `https://hivetempo.app/terms.html` (includes StoreKit 2 + Apple EULA notice)

## Option A: Cloudflare Pages (Recommended — Free, Auto-SSL, Custom Domain)
1. Unzip `HiveTempo_Website_Deploy_Kit.zip` into a clean folder.
2. In Cloudflare Pages, click **Create a project > Direct Upload** (or connect a public/private GitHub repo).
3. Upload the folder containing `index.html`, `privacy.html`, `terms.html`, `support.html`.
4. Attach your custom domain (`hivetempo.app`) and set up free Cloudflare Email Routing for `support@hivetempo.app` (never expose your personal Gmail publicly).

## Option B: GitHub Pages (Free)
1. Push the 4 HTML files to a repo (e.g., `ndabney562/hivetempo-site`) on branch `main`.
2. Enable **Settings > Pages > Deploy from branch (`main` / root)**.
3. Add a `CNAME` record pointing to `ndabney562.github.io`.

## Before Going Live
- Replace `[Insert Launch Date]` and `[Legal Entity Name]` in `privacy.html` and `terms.html`.
- Have an attorney review the Privacy Policy and Terms of Service before charging paid subscriptions.
