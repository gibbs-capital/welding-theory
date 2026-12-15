# Welding Theory — rules for any coding agent (Ue, ChatGPT, anyone)

Owner's words (2026-12-15): "We need this website to be super efficient I don't want to use a bunch of data stupidly."
That means **GitHub repo storage first**, page weight second. This repo is 331 KB total — keep it that way.
(The gibbs-capital repo ballooned to 444 MB with MP3s/clips. Never repeat that here.)

## Repo storage discipline (the main rule)
- **Keep the whole repo under a few MB.** Currently ~331 KB. If a commit would push it past ~5 MB, stop and ask the owner.
- **Never commit big binaries**: no audio, no video, no zip files, no raw photos. Media lives elsewhere or not at all.
- **Never embed base64 media in HTML.** No data-URI images/audio. Ever.
- **Product photos stay external hotlinks** (seller/CDN URLs in the data). Never download product photos into this repo.
- **Compress any image before commit**: resize to display size, WebP, quality ~80. Logo header is `logo-small.webp` (192px, ~7 KB). The original `logo.webp` stays for the install icon only — don't add more copies or sizes.
- **One small HTML file per page** (`index.html`, `preview.html`). No frameworks, no build step, no node_modules, no vendored libraries.
- **Delete replaced files; don't stack versions.** No `preview-v2.html`, `old.html`, `backup.html` in the repo. Git history is the backup.
- **Every publish adds git-history blobs forever** (delete + re-upload included). Small files = small history. Don't publish 20 times a day for trivia; batch changes.

## Page weight (visitor data)
- Budget: HTML < 50 KB, total first load < 300 KB.
- Thumbnail images only: rewrite CDN URLs to ~120px (`&width=120` Shopify, `s-l140` eBay, `stencil/160w` BigCommerce, `odnWidth=120` Walmart, `width=120&height=120` Harbor Freight). Never load a full-size photo into a 48px thumb. Verify a rewritten URL returns 200 before committing it; if unsure, keep the original.
- Every product `<img>`: `loading="lazy" decoding="async" width="48" height="48"`.
- No webfonts (system fonts only), no trackers, no analytics scripts, no external JS/CSS files.

## Content rules
- **Preview gate:** new work goes to `preview.html` only. Never overwrite live `index.html` until the owner says go.
- **Brand-name-only:** the owner's personal name never appears in page text (byline, footer, Truth Log). "Welding Theory" only.
- **No hand wire brushes.** Owner ruling 2026-12-15: "I don't care about hand wire brushes they're useless." Never re-add that bucket. Wire wheels/stringer wheels are fine.
- Every board row needs a working Buy link + seller product photo; no link = not listed.
- Test at phone width (~390px) before publishing; buckets must not squeeze or overlap.
- Logo animation: one-shot spark circling the emblem rim on open, then settle. No loop, no shine/filter sweep.
