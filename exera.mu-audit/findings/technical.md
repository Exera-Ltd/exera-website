# Technical SEO findings: https://exera.mu

Audit date 2026-11-27. Method: curl through the session proxy, plus the pre-collected render data (raw/render-all.json, raw/digest.txt) and the local source checkout. HTTP (port 80) could not be tested from this sandbox. Failed requests to tracker.metricool.com and cdn.amcharts.com are sandbox artefacts and are not reported as defects.

Technical score: 72/100 (estimate). Crawlability 90, Indexability 78, Security 40, URL hygiene 55, Mobile 95, CWV potential 85, Structured data 90, JS rendering 100 (static HTML).

## What works
- Fully static, server-rendered HTML. No JS needed to see content (JS rendering: pass).
- Lab vitals (desktop, no network throttling, sandbox): LCP 236-756 ms, CLS <=0.005, TTFB 174-549 ms on all 9 pages. Mobile (390px): LCP 224-880 ms, CLS 0, no horizontal overflow. These are lab values, not field data.
- Homepage transfer is about 23 KB compressed, 101 KB decoded. gzip and brotli are served.
- Canonicals present on all 9 pages and self-referencing. They also resolve correctly on /index.html, www and /?utm_source=exera.mu variants (the last one confirmed with curl: canonical is https://exera.mu/).
- robots.txt is valid: `User-agent: *`, `Allow: /`, a Sitemap line, and `Content-Signal: search=yes, ai-input=yes, ai-train=no`. The Content-Signal line is correctly placed inside the group and is syntactically fine. Unknown directives are ignored by parsers that do not support them. Note it only expresses preferences and does not block any crawler.
- sitemap.xml returns 200 and lists 9 URLs, all canonical and clean.
- Real 404s return 404. /.htaccess and /.git/config return 403.
- /exrp redirects 301 to /exrp/. Case and slash variants (/EXRP/, /Team.html, /team, /team/) return 404, so there are no case or trailing-slash duplicates.
- Viewport is present on every page. The `async` Metricool script and the non-blocking Google Fonts load (see below) keep render-blocking low.
- Rich JSON-LD on the homepage (Organization, WebSite, Service, FAQPage, SoftwareApplication) and BreadcrumbList on inner pages.
- All `target=_blank` links have rel set. 21 of 22 homepage images have alt text.

## Findings

### Malformed `Link` response header (literal backslashes)
**Severity**: Medium
Evidence:
```
$ curl -sSI https://exera.mu/ | grep -i '^link' | od -c
0000000   l   i   n   k   :       <   /   l   l   m   s   .   t   x   t
0000020   >   ;       r   e   l   =   \   "   l   l   m   s   -   t   x
...
```
Served value: `</llms.txt>; rel=\"llms-txt\", </index.md>; rel=\"alternate\"; type=\"text/markdown\"`. Source: /home/user/exera-website/.htaccess line 7. The header is delivered by hcdn (the host is not stock Apache and does not unescape the quotes). The Link header is invalid per RFC 8288, so a parser will read the rel value as `\"llms-txt\"` and will not match it.
Impact: the agent-discovery hint does not work. No ranking impact.
Fix: avoid quotes entirely, since rel tokens and type values are valid unquoted for these values:
```
<IfModule mod_headers.c>
  Header set Link "</llms.txt>; rel=llms-txt, </index.md>; rel=alternate; type=text/markdown"
</IfModule>
```
Alternative: use single-quoted outer string with `'...rel="llms-txt"...'` if the host supports it. Test again with the od -c command after deploy. Note `rel=alternate; type=text/markdown` pointing at /index.md only makes sense for the homepage; the header is sent on every URL, so consider scoping it with `<If "%{REQUEST_URI} == '/'">` or `<Files>`. Also check the host honours `Header` directives: `Vary: Accept` is present, so it does.

### Windows Zone.Identifier junk and stray dev files deployed and public
**Severity**: High
Evidence:
```
https://exera.mu/EXRP.pdf:Zone.Identifier                  200 text/plain
https://exera.mu/clients/al-ihsaan.png:Zone.Identifier     200 text/plain 144 bytes
https://exera.mu/honeycomb%20not%20fixed.png               200 image/png (130,429 bytes)
https://exera.mu/.vscode/settings.json                     200 application/json (40 bytes)
https://exera.mu/_headers                                  200 (Netlify config exposed)
https://exera.mu/EXRP.pdf                                  200 application/pdf (5,807,569 bytes)
```
The repo tracks 24 `*:Zone.Identifier` files (git ls-files | grep -c Zone.Identifier), not about 15. Also tracked: `honeycomb not fixed.png`, `.vscode/settings.json`, `_headers`, `.htaccess`.
Impact: exposes download-origin metadata (ZoneId / sometimes the referrer URL), is unprofessional, and creates crawlable junk. They are not linked, so index risk is low. `_headers` and `.vscode` leak the deployment setup. Note EXRP.pdf is a 5.8 MB public file not referenced from any crawled page; confirm it is meant to be public.
Fix:
```
git rm -r --cached -- $(git ls-files | grep ':Zone.Identifier$' | tr '\n' ' ')   # or: git ls-files -z | grep -zF ':Zone.Identifier' | xargs -0 git rm
git rm "honeycomb not fixed.png" .vscode/settings.json
echo '*:Zone.Identifier' >> .gitignore; echo '.vscode/' >> .gitignore
```
and as a belt-and-braces block in .htaccess:
```
<FilesMatch "(:Zone\.Identifier$|^\.|^_headers$)">
  Require all denied
</FilesMatch>
```
Deploy a clean tree, then verify each URL returns 404.

### www host does not redirect to the apex; /index.html duplicates /
**Severity**: High
Evidence: `curl -sI https://www.exera.mu/` returns `HTTP/2 200`; `curl -sI https://exera.mu/index.html` returns `HTTP/2 200`.
Impact: three crawlable URLs for the homepage (apex, www, /index.html). Canonicals mitigate this, so it is a consolidation risk and not an outright duplicate-content failure. Links and signals can still split.
Fix (.htaccess, before the other rules, inside the rewrite block):
```
RewriteEngine On
RewriteCond %{HTTP_HOST} ^www\.exera\.mu$ [NC]
RewriteRule ^(.*)$ https://exera.mu/$1 [R=301,L]
RewriteCond %{THE_REQUEST} \s/index\.html[\s?] [NC]
RewriteRule ^index\.html$ https://exera.mu/ [R=301,L]
```
Note this must not break the existing Accept: text/markdown rule, which matches `^(index\.html)?$`: put the index.html redirect after it, and the redirect condition uses THE_REQUEST so the internal rewrite is not affected. Also check the hosting panel for a "force apex" or "force HTTPS" toggle, which is simpler. Also add `Header always set` is not needed here.

### Security headers missing
**Severity**: Medium
Evidence: response headers on / contain only `content-security-policy: upgrade-insecure-requests`. No `strict-transport-security`, `x-content-type-options`, `referrer-policy`, `x-frame-options`, `permissions-policy`.
Impact: no direct ranking effect. Weak clickjacking and MIME-sniffing posture, and no HSTS (which also means HTTP-to-HTTPS is not pinned).
Fix:
```
<IfModule mod_headers.c>
  Header always set Strict-Transport-Security "max-age=31536000; includeSubDomains"
  Header always set X-Content-Type-Options "nosniff"
  Header always set Referrer-Policy "strict-origin-when-cross-origin"
  Header always set X-Frame-Options "SAMEORIGIN"
  Header always set Permissions-Policy "camera=(), microphone=(), geolocation=()"
</IfModule>
```
Only add `preload` to HSTS after the HTTP redirect and www redirect are verified. If the host ignores .htaccess `Header`, use hPanel's header settings. Skip includeSubDomains if any subdomain is HTTP-only.

### HTTP-to-HTTPS redirect untested
**Severity**: Info
The sandbox proxy only supports HTTPS, so http://exera.mu could not be requested. Retest from a normal machine: `curl -sI http://exera.mu/ http://www.exera.mu/` and expect a single 301 to https://exera.mu/. `upgrade-insecure-requests` is set but is not a redirect.

### No Cache-Control on HTML; ETag only
**Severity**: Medium
Evidence: `curl -sI https://exera.mu/` returns `last-modified: Tue, 24 Nov 2026 12:05:43 GMT`, `etag: W/"18bd3-..."`, `x-hcdn-cache-status: DYNAMIC`, and no cache-control. Images return `public, max-age=2592000`.
Impact: browsers apply heuristic caching; the CDN does not cache the HTML (DYNAMIC), which explains the homepage TTFB of 549 ms against about 175-190 ms on the other pages (single sample, lab).
Fix:
```
<FilesMatch "\.(html)$">
  Header set Cache-Control "public, max-age=0, s-maxage=3600, must-revalidate"
</FilesMatch>
```
Also add `ExpiresByType text/html "access plus 0 seconds"` is optional. Verify that x-hcdn-cache-status changes to HIT afterward. Also extend mod_expires to `font/woff2` and `application/json`/`text/plain` where wanted. `image/x-icon` and `image/avif` are not currently covered (no such files yet).

### Sitemap lastmod stale and uniform
**Severity**: Low
Evidence: sitemap.xml has lastmod 2026-10-30 for 8 URLs and 2026-11-13 for team.html; live HTML Last-Modified is 2026-11-24 (homepage). `changefreq` and `priority` are present but Google ignores them.
Impact: Google trusts lastmod only if it is consistently accurate; bulk-stale values devalue it.
Fix: set lastmod to the real content-change date per page (not deploy date) and update it in the deploy step; drop changefreq/priority. Also, the sitemap has no /optimumline/ page (see next).

### Orphan, indexable client page /optimumline/privacy-policy.html
**Severity**: Medium
Evidence: `curl -s https://exera.mu/optimumline/privacy-policy.html` returns 200 with `<title>Privacy Policy - Optimum Line</title>`, no `<meta name="robots">` (grep count 0), no canonical, no X-Robots-Tag header, no description, not in sitemap, no internal link. Also it has no `lang`-scoped meta beyond viewport and uses an inline unbranded style.
Impact: indexable thin page on the Exera domain about a client's brand with no canonical; if discovered by a crawler (e.g. via external link) it can dilute site quality and show a third party's policy under exera.mu.
Fix: if Exera must host it (probably for an app-store or Meta requirement), keep it but add `<meta name="robots" content="noindex, follow">`, a canonical, and a description. If not needed, remove it. Directory listings /clients/ and /optimumline/ return 403 (correct, not an issue).

### Internal footer link with UTM parameter on every page
**Severity**: Medium
Evidence: all 9 pages link to `/?utm_source=exera.mu` (digest.txt internal targets). `curl -s "https://exera.mu/?utm_source=exera.mu"` returns 200 and canonical `https://exera.mu/`.
Impact: crawlable parameterised duplicate of the homepage on every page, wasted crawl budget; it also pollutes analytics because internal clicks overwrite the session source (Metricool and any analytics). The canonical limits the SEO damage.
Fix: change the footer href to `/` on all pages (`grep -rl 'utm_source=exera.mu' --include=*.html .` then sed). Keep UTM only on external-facing links.

### favicon.ico missing
**Severity**: Low
Evidence: `https://exera.mu/favicon.ico` returns 404; index.html lines 40-41 declare `favicon.png` (icon and apple-touch-icon, the same file).
Impact: some crawlers and Google's favicon fetcher request /favicon.ico by default, and 404s in logs. Google does use the `<link rel=icon>`, so the effect is minor. A 404 is worse than no file only when the link tag is missing on some pages; check inner pages declare the icon too (not verified here, grep before assuming).
Fix: add a 48x48 or multiple-of-48 `favicon.ico` at root or `<link rel="icon" href="/favicon.ico" sizes="48x48">` plus an SVG/PNG; give the apple-touch-icon a dedicated 180x180 file.

### Viewport `maximum-scale=5.0`
**Severity**: Info (pass)
Evidence: index.html:6 and exrp/index.html:6 use `width=device-width, initial-scale=1.0, maximum-scale=5.0`; the other pages omit it.
Assessment: 5.0 still allows 500% zoom, which meets WCAG 1.4.4 (200%) and Lighthouse does not flag it (it flags `user-scalable=no` or maximum-scale below 5). It is not a problem. For consistency, drop it from both pages.

### Images lack width/height; oversized assets
**Severity**: Low
Evidence: digest: homepage 22 of 22 images have no width and height attributes, 20 are oversized (>2.2x display size). Example: logo.webp is 1024x312 but displays at 125x38; mim.png 330x330 shown at 108px (and 15px on /exrp/); client logos about 500-800 px wide displayed around 58 px tall. /exrp/ has one image with an empty alt (mim.png, likely decorative; fine if alt="" is intentional). mim.png is 107,671 bytes, og-image.png 214,585 bytes. Measured CLS is still very low (0.0014 desktop, 0 mobile).
Impact: small wasted bytes and layout shift risk on slow connections; not a current CWV failure.
Fix: add `width`/`height` attributes to every `<img>`; produce 2x-size WebP versions (e.g. logo at 250x76); convert mim.png and client PNGs to WebP. Convert the 214 KB og-image.png to an optimised JPG or PNG8 (still 1200x630). The first fold images should not be lazy-loaded, others should (`loading="lazy"` check not performed).

### Google Fonts dependency
**Severity**: Low
Evidence: index.html lines 144-147 use preconnect to fonts.googleapis.com and fonts.gstatic.com, `rel=preload as=style ... onload` swap with a `<noscript>` fallback, and `display=swap` in the URL. Homepage requests 4 families (Bricolage Grotesque, Instrument Serif, Inter and more). Subpages request Bricolage Grotesque only.
Assessment: the loading pattern is non-blocking, so the stylesheet is not render-blocking. Measured LCP is the H1 (756 ms desktop). The remaining cost is the third-party DNS/TLS round trip, a GDPR-relevant third-party request (Mauritius DPA, which the privacy page cites; check the privacy policy mentions Google Fonts), and a possible font swap shift.
Fix: self-host the woff2 subsets with `font-display: swap` and `<link rel=preload as=font type=font/woff2 crossorigin>` for the one or two above-the-fold weights; cache them for a year. Reduce the number of weights requested.

### Render-blocking resources
**Severity**: Info (pass with notes)
Evidence: no synchronous external scripts. Metricool (`be.js`) and amCharts are loaded async/dynamically (index.html lines 1169 and 1188). Homepage CSS is inline (33.5 KB) and JS inline 23 KB. Blog pages load /blog/blog.css as a normal blocking stylesheet (2 KB, trivial). The inline CSS is repeated on every page (not cacheable across pages), which is acceptable at this size: /exrp/ carries 32 KB inline. amCharts (third-party, a large library) is loaded on the homepage only; it was blocked by the sandbox so its real cost was not measured. Check that it loads lazily on scroll or intersection (lines 1123-1190).

### Thin or unbranded policy pages
**Severity**: Low
Evidence: terms.html and privacy.html have no `robots` meta, no OG or Twitter tags and no JSON-LD (digest). Titles are short (19-28 characters). Contact page title "Contact | Exera Ltd" (19 characters) is short but acceptable.
Fix: optional. Add `<meta name="robots" content="index, follow">` for consistency, and OG tags if social sharing matters. Some audits prefer noindex for legal boilerplate; either is fine.

### 404.html is directly reachable with 200
**Severity**: Info
Evidence: /404.html returns 200 with `<meta name="robots" content="noindex, follow">`, and nonexistent paths return a real 404. Fine; noindex prevents indexing. It is not in the sitemap.

### Meta description and title lengths
**Severity**: Low
Evidence: homepage description is 170 characters, /exrp/ 177, team 189, Alfar blog 195 (digest). Google commonly truncates around 155-160 characters. Titles are 53-73 characters; team.html at 73 will be truncated (about 60 characters displayed).
Fix: trim these descriptions to <=155 characters and team title to <=60 characters.

### Sandbox note
Pages were collected via Playwright with `--no-sandbox` as instructed by the caller, so any browser-rendered data came from a render without Chromium's sandbox. Cause: this container environment. Nothing was changed in settings.

## Prioritised summary
1. High: remove Zone.Identifier, honeycomb, .vscode and _headers from the deploy; deny via .htaccess.
2. High: 301 www to apex; 301 /index.html to /.
3. Medium: fix the malformed Link header; add security headers and HSTS; add HTML cache-control; noindex or remove the orphan Optimum Line page; replace the `/?utm_source=exera.mu` footer link with `/`.
4. Low: accurate sitemap lastmod; favicon.ico; image dimensions and sizes; self-host fonts; shorten descriptions.
5. Untested: HTTP-to-HTTPS redirect.
