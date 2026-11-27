# Sitemap & site structure

## What works

- `sitemap.xml` is valid XML, uses the correct `urlset` namespace, lists 9 URLs, and every one returns HTTP 200 with no redirect (verified individually with curl).
- It is declared in `robots.txt` (`Sitemap: https://exera.mu/sitemap.xml`) and uses absolute, canonical, https, apex-host URLs that match each page's own canonical tag exactly.
- No noindex page, no redirect and no 404 is listed. No orphan URL is listed that the site does not serve.
- Priorities are sensibly graded (1.0 home, 0.9 EXRP, 0.7 blog, 0.6 team/contact, 0.3 legal) and `changefreq` values are plausible.

## Findings

### lastmod values are stale
**Severity: Low**

Eight of the nine URLs carry `lastmod` 2026-10-30 and team.html carries 2026-11-13, but the live `last-modified` response header for the homepage is **Tue, 24 Nov 2026 12:05:43 GMT**.

Evidence: `curl -sSI https://exera.mu/` returns `last-modified: Tue, 24 Nov 2026 12:05:43 GMT`; `sitemap.xml:5` says `<lastmod>2026-10-30</lastmod>`.

Google treats `lastmod` as a hint and ignores it when it proves unreliable. Since the site is a static repo, generate the sitemap at deploy time from each file's git commit date rather than maintaining it by hand.

### An indexable page is missing from the sitemap and from the link graph
**Severity: Medium**

`https://exera.mu/optimumline/privacy-policy.html` returns 200, has no robots meta, no canonical, no meta description and no structured data. It is in neither the sitemap nor any page's links, so it is a fully indexable orphan.

It appears to be a privacy policy hosted on Exera's domain for a client (Optimum Line). Hosting a client's legal page on your own domain means Google may index it under exera.mu and associate the content with your site. Either `noindex` it, move it to the client's own domain, or, if it must stay public for an app-store listing, add `<meta name="robots" content="noindex, follow">` and keep it out of the sitemap as now.

### Deployed files that should not be public
**Severity: Medium**

Several non-content files are served with HTTP 200 and are crawlable:

- 24 `*:Zone.Identifier` files (Windows "downloaded from the internet" metadata). Confirmed: `https://exera.mu/EXRP.pdf:Zone.Identifier` returns 200.
- `https://exera.mu/honeycomb%20not%20fixed.png` (130 KB stray working file, with an unfortunate name)
- `https://exera.mu/.vscode/settings.json` (editor config)
- `https://exera.mu/_headers` (a Netlify/Cloudflare config file that this Apache host ignores anyway)
- `https://exera.mu/EXRP.pdf` (5.8 MB, linked from no crawled page: confirm it is meant to be public)

None of this is a security problem, but it is crawlable clutter on a 9-page site, and `honeycomb not fixed.png` is the kind of filename that should not appear in an image search for a software company. Delete the junk from the repo, add `.gitignore` entries for `*:Zone.Identifier`, and deny the rest in `.htaccess`.

### Structure is sound but shallow
**Severity: Info**

The architecture is flat and correct for the current size: home, product, blog hub, two posts, team, contact, two legal pages. There are no crawl traps, no pagination, no faceted URLs and no orphan content other than the Optimum Line page.

The real structural gap is coverage, not hierarchy: six services are marked up in `OfferCatalog` schema but none of them has a URL. That is the main growth opportunity, covered in the content findings.

### No HTML sitemap and no breadcrumb navigation
**Severity: Info**

`BreadcrumbList` schema is present and valid on six pages, but no breadcrumb trail is visible to users on any of them. Google can show breadcrumbs in results from the markup alone, so this is not an error, but markup is meant to describe what is on the page. Either render a visible breadcrumb on the inner pages or accept the mismatch knowingly.
