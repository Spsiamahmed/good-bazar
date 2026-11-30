# Good Bazar — SEO Optimization Report
Date: 2026-11-30
Skill used: claude-seo v2.6.3 (AgriciDaniel/claude-seo) — installed at `~/workspace/custom-skills/seo`, with sub-skills seo-ecommerce, seo-schema, seo-sitemap, seo-technical, seo-hreflang, seo-images
Domain used in this package: https://www.goodbazarbay.com/ — found in web search as "GOOD BAZAR BAY, www.goodbazarbay.com, Shop Smart. Live Better."
**Confirm this is your domain before publishing. If your domain is different, replace every `goodbazarbay.com` URL in index.html, en/index.html, sitemap.xml and robots.txt.**

## What was found
- No Good Bazar website files existed in this workspace. I searched `~/workspace` and `~/user` — no `index.html`, no project folder.
- The live site was not edited. This package is a ready-to-drop-in SEO starter built from the skill rules, so you can copy it into your real project.
- The Facebook posts found in search say the Good Bazar Bay website was "under development / launching soon" and orders were via Facebook / WhatsApp / Messenger in the meantime.

## What was applied (per the skill)

### 1. Bangla + English meta tags — `index.html` (bn) and `en/index.html` (en)
- `lang="bn"` on the Bangla homepage, `lang="en"` on the English page
- Title < 60 chars: Bangla 48 chars, English 55 chars
- Meta description < 155 chars: Bangla 133 chars, English 141 chars
- Single `<h1>` per page
- Canonical, Open Graph (`og:locale bn_BD` / `en_US`) and Twitter cards on both pages

### 2. hreflang — per seo-hreflang
- `bn`, `en`, and `x-default` on both pages, self-referencing, with return tags (A→B and B→A)
- Same set also in `sitemap.xml` with the `xmlns:xhtml` namespace
- Codes are ISO 639-1 (`bn`, `en`), not `ben` / `eng`

### 3. JSON-LD Product schema in BDT — per seo-schema + seo-ecommerce
- In the initial server-rendered HTML in `index.html`, not injected by JavaScript
- `@graph` with Organization, WebSite, WebPage, BreadcrumbList, and 3 Products
- Required Product fields present: `name`, `image`, `offers` with `priceCurrency: "BDT"`, `price` as a number-string (e.g. `"1499.00"`, no ৳ / $ symbol), `availability` as a full Schema.org URL
- Plus `sku`, `brand`, `category`, `description` (Bangla + English)
- **No fake reviews:** no `aggregateRating` / `review` was added, because there are no verified reviews. Add them only with real reviews.
- **No HowTo / FAQPage schema** — HowTo is deprecated, FAQ rich results were retired 7 May 2026 per the skill.

### 4. Image alt tags — per seo-images / seo-ecommerce
- All 6 `<img>` tags have alt text (0 missing in validation)
- Alt includes product name + distinguishing feature, in Bangla + English on the Bangla page
- Descriptive filenames, not `IMG_001.jpg`:
  - `images/wireless-bluetooth-headphones-black.svg`
  - `images/running-sneakers-white-blue.svg`
  - `images/skincare-gift-set.svg`
- These SVGs are placeholders. Replace with real WebP product photos (800px+, descriptive filenames) before publishing, and keep the same alt text pattern.

### 5. sitemap.xml
- Valid XML, 2 URLs (only pages that exist in this package — no non-200 / non-canonical URLs)
- HTTPS only, `<lastmod>2026-11-30</lastmod>` in W3C date format
- No `<priority>` / `<changefreq>` — Google ignores them
- Well under the 50,000 URL / 50MB per-file limits; split with a sitemap index if you ever pass those

### 6. robots.txt
- `Allow: /` for search crawlers, `Sitemap: https://www.goodbazarbay.com/sitemap.xml`
- Training-only crawlers blocked (`GPTBot`, `Google-Extended`, `Bytespider`); AI *search* crawlers (`OAI-SearchBot`, `Claude-SearchBot`, `PerplexityBot`) are allowed so the shop can be cited in AI search. Remove the training blocks if you want training use too.

## SAMPLE warning — read before publishing
The 3 products (Headphones ৳1,499, Sneakers ৳2,499, Skincare Set ৳999) are **samples** taken from the categories shown in Good Bazar Bay's promo material (smart gadgets, fashion, skincare). They are **not** verified real prices, stock, or images.
Before publishing:
1. Replace product names, BDT prices, stock, SKUs, descriptions and images with your real catalogue
2. Replace the domain if it is not `goodbazarbay.com`
3. Add real `shippingDetails` and `hasMerchantReturnPolicy` once you confirm delivery fees and return days — I did not invent them
4. Add real reviews / ratings only if they are genuine and disclosed
5. Validate the JSON-LD in Google's Rich Results Test and submit `sitemap.xml` in Google Search Console

## Files in this package
- `index.html` — Bangla homepage, full SEO head + Product JSON-LD
- `en/index.html` — English homepage, reciprocal hreflang
- `sitemap.xml`
- `robots.txt`
- `images/` — 3 placeholder product images (SVG)
- `SEO-REPORT.md` — this file

## Validation run 2026-11-30
- Titles: 48 / 55 chars (< 60) ✓
- Meta descriptions: 133 / 141 chars (< 155) ✓
- H1: 1 per page ✓
- Images with missing alt: 0 ✓
- JSON-LD parses, 3 Products with `priceCurrency: BDT`, price > 0 ✓
- sitemap.xml parses as valid XML ✓
