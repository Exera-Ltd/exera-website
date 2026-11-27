# Performance & Core Web Vitals

**Method.** Nine pages rendered twice (desktop 1440x900, mobile iPhone 13 emulation) in headless Chromium through the session proxy, with PerformanceObserver capturing LCP, FCP and CLS, plus Navigation and Resource Timing. These are **lab numbers on an unthrottled container**, so they are optimistic: they are useful for spotting structural problems, not as a substitute for field data. No CrUX or Search Console field data was available (no API credentials configured, and the CrUX endpoint was not reachable from this environment).

**Chromium was launched with `--no-sandbox`** because this container cannot use the browser sandbox. That affects nothing in the measurements, but it is a limitation of the environment.

## What works

- **No render-blocking resources.** There is no synchronous external JavaScript. Google Fonts is loaded with `preconnect` + `preload as=style` + an `onload` swap and `display=swap`, with a `<noscript>` fallback (`index.html:144-146`). This is the correct pattern.
- **Lab LCP is excellent everywhere**: 236-756 ms desktop, 224-880 ms mobile. The LCP element is the H1 or a paragraph on every page, i.e. text, not an image. Text LCP is the cheapest kind and it means no hero image is on the critical path.
- **Lab CLS is effectively zero**: 0.0048 or lower on desktop, 0.0000 on mobile, across all nine pages.
- **HTML is small and compressed.** The homepage is 101 KB decoded but only 23 KB over the wire; brotli and gzip are both served.
- **CSS and JS are inlined** (33 KB CSS + 23 KB JS on the homepage), so the critical path is a single HTML request.
- **Static assets are cached** for 30 days (`cache-control: public, max-age=2592000`).
- **18 of 22 homepage images are lazy-loaded**, and the above-the-fold logo correctly is not.

## Findings

### No Cache-Control header on HTML responses
**Severity: Medium**

HTML responses carry no `cache-control` at all, and Hostinger reports `x-hcdn-cache-status: DYNAMIC`, meaning the CDN is not caching the page. For a static HTML site this is pure waste: every visit and every crawl goes to origin.

Evidence: `curl -sSI https://exera.mu/` returns `etag` and `last-modified` but no `cache-control`. Homepage TTFB measured 549 ms against 174-255 ms on the inner pages.

Fix (`.htaccess`):

```apache
<IfModule mod_headers.c>
  <FilesMatch "\.html$">
    Header set Cache-Control "public, max-age=600, stale-while-revalidate=86400"
  </FilesMatch>
</IfModule>
```

Ten minutes is conservative and safe for a site that changes a few times a month; the CDN can then serve HTML from edge and TTFB drops.

### Client logos are 2-17x larger than they are displayed
**Severity: Medium**

Every client logo is served at full resolution and scaled down in CSS. Measured natural versus displayed size:

| Image | On disk | Natural | Displayed | Needed @2x | Overshoot |
|---|---|---|---|---|---|
| `clients/mr-salami.png` | 206 KB | 768x471 | 95x58 | 190px | 4.0x |
| `clients/home-classics.png` | 93 KB | 524x427 | 71x58 | 142px | 3.7x |
| `clients/abus-tackle.png` | 91 KB | 756x403 | 109x58 | 218px | 3.5x |
| `clients/al-ihsaan.png` | 79 KB | 556x178 | 181x58 | 362px | 1.5x |
| `clients/patisserie-du-nord.jpg` | 48 KB | 1389x1389 | 58x58 | 116px | 12.0x |
| `clients/manjoo.jpg` | 23 KB | 738x737 | 58x58 | 116px | 6.4x |
| `made-in-moris.svg` | 49 KB | 1024x1024 | 30x30 | - | oversized SVG |

The client logo strip totals roughly 800 KB for images that render at 58 px tall. Re-exported to WebP at 2x display size the whole strip should land near 60-80 KB.

Impact is on bandwidth and mobile data rather than LCP, because all of these are below the fold and lazy-loaded. On a Mauritian mobile connection it still matters. The 49 KB `made-in-moris.svg` rendered at 30x30 suggests an un-simplified vector; run it through SVGO.

### No `width` and `height` attributes on any image
**Severity: Low**

0 of 22 homepage images declare `width`/`height` (`index.html`, all `<img>` tags). Measured CLS is still near zero because the CSS reserves space, so this is not currently causing layout shift. It remains a fragility: any CSS change that stops reserving space would immediately produce shift, and the browser cannot reserve space before CSS applies.

Fix: add intrinsic `width` and `height` (or `aspect-ratio` in CSS) to each `<img>`.

### og-image.png is 214 KB
**Severity: Low**

`og-image.png` is 1200x630 at 214 KB. It is only fetched by social and chat scrapers, not by page visitors, so it does not affect page speed. Some scrapers do impose size limits. Re-export as WebP or a compressed PNG under 100 KB.

### Two third-party scripts could not be measured
**Severity: Info**

`tracker.metricool.com/resources/be.js` (all pages) and `cdn.amcharts.com/lib/5/index.js` (homepage) are blocked by **this sandbox**, not by the site, so their real cost was never measured. amCharts 5 is a heavy library; if it only powers the small "Green servers" bar visual, check whether it is actually loaded on the homepage in production and whether a few divs would do instead. Measure both with PageSpeed Insights from a normal network before deciding.

## Checks you must run yourself

1. **PageSpeed Insights** on `https://exera.mu/` and `https://exera.mu/exrp/` for throttled lab scores and, if the site has enough traffic, CrUX field data.
2. **Search Console Core Web Vitals report** for real-user LCP/INP/CLS. INP cannot be measured in a scripted load at all; it needs real interaction data, so it is the one vital this audit says nothing about.
3. Re-measure TTFB from Mauritius specifically. All numbers here were taken from a container, and the Hostinger edge node that served it was `bos-edge11` (Boston).
