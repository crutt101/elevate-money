# elevate.money — static site

A fully self-contained static snapshot of **https://www.elevate.money**, exported
from Webflow so the site can be hosted anywhere (no Webflow subscription required).

- **Captured:** 2026-06-26
- **Source:** the live Webflow-published site (last published 2026-01-13)
- **Webflow dependency:** removed. Every CSS file, script, font, image and PDF that
  used to load from Webflow's CDN (`cdn.prod.website-files.com`) is now stored locally
  under [`assets/`](assets/) and referenced with root-relative paths (`/assets/...`).

## What's here

```
.
├── index.html              # home  (served at /)
├── about.html              # /about
├── how-it-works.html       # /how-it-works
├── faq.html  contact.html  press.html  properties.html  dividends.html
├── elevate-lens.html  sunset.html  dividend-calculator.html
├── privacy-policy.html  terms-conditions.html
├── blog.html               # /blog  (listing)
├── blog/                   # individual posts  (/blog/<slug>)
├── blog-category/          # category listings  (/blog-category/<cat>)
├── team/                   # team bios  (/team/<member>)
├── 404.html                # styled not-found page
└── assets/                 # all CSS, JS, fonts, images, PDFs (self-hosted)
```

Pages use Webflow's extensionless links (e.g. `/about`). Every major static host
serves `about.html` for `/about` automatically — see deployment below.

## Preview locally

```bash
# Python (clean-URL preview that maps /about -> about.html)
python3 -m http.server 8000          # then open http://localhost:8000
# (plain http.server needs the trailing .html, e.g. /about.html — real hosts don't)
```

For an exact preview of clean-URL behavior, any of the deploy targets below also work
with their local CLIs (`netlify dev`, `wrangler pages dev .`).

## Deploy (pick one — all have free / cheap tiers)

**Cloudflare Pages** (recommended, generous free tier)
- Connect this repo in the Cloudflare dashboard → Pages, or:
  `npx wrangler pages deploy . --project-name elevate-money`
- No build command. Output directory = `/`. Clean URLs and `404.html` work automatically.

**Netlify**
- Connect the repo (settings already in [`netlify.toml`](netlify.toml)), or drag the
  folder onto https://app.netlify.com/drop. No build step; publish dir = `.`.

**GitHub Pages**
- Repo *Settings → Pages → Deploy from a branch*, pick this branch, folder `/ (root)`.
  Serves `about.html` at `/about` and uses `404.html` automatically.

## Still loaded from third parties (by design — not Webflow)

These are external services, left pointing at their providers so the features keep
working. Remove the corresponding tags if you don't want them:

- Google Tag Manager (`GTM-N2F49ST`) — analytics
- Google Fonts (`DM Sans`, loaded via the Web Font Loader) — the THICCCBOI brand font
  is fully self-hosted under `assets/`
- Zendesk web widget — live chat
- `app.elevate.money` links — the investor app (sign in / get started)
- Embedded widgets in some pages (Calendly, calculators) and outbound citation links
  in blog/press content

## Notes / known quirks (faithful to the original)

- **Blog pagination** is rendered by Webflow's CMS at request time. In a static export
  the `/blog` listing shows the first page; every post is still reachable directly at
  `/blog/<slug>` and via the category pages.
- **Pre-existing broken links:** the original site links to `/team` and
  `/team/david-perduk`, both of which already returned 404 on Webflow. They still 404
  here (and now show the styled `404.html`). Left as-is for fidelity.
- **Social (OG) image** URLs were made root-relative. If you want rich link previews on
  social media, change the `og:image`/`twitter:image` tags to absolute URLs once you
  know the final domain.
