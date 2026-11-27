# Full SEO audit: exera.mu

**Audited** 27 November 2026 · **Pages crawled** 9 (the complete site) · **SEO Health Score 70/100**

**Business type detected:** B2B custom software development company (professional service) with a SaaS product, the EXRP cloud ERP. Hybrid audience: a Mauritian local business with a physical office in Ebene, selling internationally to 8 countries.

| Category | Weight | Score |
|---|---|---|
| Technical SEO | 22 % | 72 |
| Content Quality | 23 % | 66 |
| On-Page SEO | 20 % | 74 |
| Schema / Structured Data | 10 % | 60 |
| Performance (Core Web Vitals) | 10 % | 88 |
| AI Search Readiness | 10 % | 66 |
| Images | 5 % | 62 |
| **Weighted total** | | **70** |

Specialist sub-scores: E-E-A-T 66, AI citation readiness 58, GEO readiness 66.

## How this audit was run, and what it could not see

Nine pages were crawled live, rendered twice each (desktop 1440x900 and iPhone 13) in headless Chromium, with Performance Observer capturing LCP, FCP and CLS, plus curl checks of headers, redirects, compression, discovery files and status codes. The site source is also checked out locally, so findings cite exact file and line numbers.

Three limits matter, and nothing in this report pretends otherwise:

- **No Google data.** No Search Console, no Analytics, no CrUX field data and no API credentials were available. There is nothing here about rankings, traffic, impressions or real-user Core Web Vitals. All vitals below are **lab numbers from an unthrottled container**, which flatter the site.
- **No competitor or SERP data.** The audit environment could not reach Google, ChatGPT, Perplexity or any third party, so no live citation test, no brand-mention baseline and no competitive comparison was possible. Everything about AI search in this report is structural analysis, not measurement.
- **HTTP (port 80) was untestable** because the audit proxy is HTTPS-only. Verify the HTTP-to-HTTPS redirect yourself.

Each category's full detail, with evidence and paste-in fixes, is in `findings/`.

## Executive summary

This is a well-built site. It is fully static server-rendered HTML with sub-second lab LCP on every page, correct canonicals everywhere, valid robots.txt and sitemap, 17 JSON-LD blocks, complete alt text, and an agent-readiness layer (llms.txt, a Markdown alternate, working `Accept: text/markdown` content negotiation, a WebMCP registration and an MCP server card) that almost no small business site has. The prose is genuinely good and demonstrably human: a repo-wide scan for invisible watermark characters and AI-typical phrasing came back clean.

The score is 70 rather than 85 because of one recurring pattern, not because of sloppiness. **The site's best material is written but not published where it counts.**

- Nine FAQ answers, roughly 350 words of exactly the high-intent copy search engines and AI assistants want, exist **only inside JSON-LD**. None of it appears on the page. That is both a structured-data policy violation and the single largest wasted asset on the site. Buried in it is the only pricing answer anywhere.
- "Fixed pricing" is the most-repeated promise on the EXRP page, and **no price is published**. Worse, the schema declares `"price": "0"` in MUR, so an AI assistant reading the markup literally will tell a prospect EXRP is free.
- Six services are marked up in `OfferCatalog` structured data. **None of them has a page.** The site has nine URLs and no pricing, comparison, industry or service page, which is the ceiling on what it can rank for.
- Rating and review markup is **self-published about Exera's own product** on two URLs, with `ratingCount: 3` against 2 marked-up reviews and 10 displayed testimonials. This is the category of markup Google acts against.

Alongside that sits a cluster of **numbers that contradict each other**: "7 countries" in the hero against "8+ countries" seven other places on the same site, 99 % uptime against a 99.9 % SLA, an unqualified "10+ Years" on a company founded in 2021, "4.8k+ users" across "6 deployed instances" for "40+ businesses", and "302g CO2 offset", which is about one short car journey and is almost certainly a unit error. For a business whose whole pitch is verifiable local credibility, and whose content is explicitly written to be quoted by AI assistants, self-contradiction is the most expensive kind of error. A model that finds two of your numbers disagreeing cites someone else.

The housekeeping items are easy: www and /index.html both answer 200 instead of redirecting, 24 Windows `:Zone.Identifier` files and a stray `honeycomb not fixed.png` are deployed and publicly fetchable, HTML carries no Cache-Control so the CDN never caches a static site, five security headers are absent, the `Link` header ships with literal backslashes, and the `/mcp` endpoint advertised in the server card returns 404.

**None of this is a crawling or indexing emergency.** Every page is reachable, indexable and fast. The work is about making the site say plainly, in visible text, what it already knows.

## Top 5 critical issues

1. **Nine FAQ answers are invisible** (`index.html:112-123`). Structured-data policy requires markup to reflect visible content, and AI engines extract rendered text, not JSON-LD. Fix: publish them. The copy is already written.
2. **Self-serving AggregateRating and Review markup** on `/` and `/exrp/`, with a review count that matches neither the markup nor the page. Risk: a spammy-structured-data manual action. Fix: remove until genuinely third-party ratings exist.
3. **`offers.price` is "0" MUR on a paid product**, while no price is published anywhere. Fix: publish a price or a band, and remove or correct the offers node.
4. **Statistics contradict each other across the site.** Fix: reconcile every figure, then date and source them.
5. **www.exera.mu and /index.html both return 200**, splitting homepage signals three ways. Fix: two 301s in `.htaccess`.

## Top 5 quick wins

1. Change "7 countries" to "8+" in the hero (`index.html:607`) and qualify "10+ Years" as combined founder experience. Five minutes, and it removes a visible self-contradiction.
2. Add the www and `/index.html` 301 redirects. Ten minutes in `.htaccess`.
3. Delete the 24 `:Zone.Identifier` files, `.vscode/settings.json`, `_headers` and `honeycomb not fixed.png`, and block the patterns. Fifteen minutes.
4. Add the five security headers and a Cache-Control for HTML. Fifteen minutes, and the Cache-Control alone should cut homepage TTFB.
5. Re-export the 16 client logos at twice their displayed size: roughly 800 KB down to about 70 KB. An hour.

## Category summaries

### Technical SEO — 72 ([findings/technical.md](findings/technical.md))
Crawling and indexing are in good shape: static HTML, self-referencing canonicals on all nine pages, valid robots.txt with a sitemap declaration, real 404s, `/exrp` correctly 301ing to `/exrp/`, no case or trailing-slash duplicates, both gzip and brotli, and `.htaccess` and `.git/config` correctly returning 403. The deductions are the www and `/index.html` duplicates, the deployed junk files, five missing security headers, no HTML caching, a malformed `Link` header, and an indexable orphan page hosting a client's privacy policy on your domain.

### Content Quality — 66 ([findings/content.md](findings/content.md))
Strong foundations: named founders with substantive bios, 16 named clients, 10 testimonials attributed to real people at named companies, Made in Moris explained rather than just badged, and two locally grounded blog posts with visible dates. The Alfar Global case study, with a sourced "costs dropped by nearly half" claim mirrored in schema, is the model the rest of the site should follow. The gaps are the invisible FAQ, the contradictory statistics, no pricing, no named author on either post, no verifiable credential on the team page (no photos, no LinkedIn, no link to the Le Défi Économie feature), a 73-word contact page with no form, and six commercial-intent page types that do not exist.

### On-Page SEO — 74 ([findings/content.md](findings/content.md), [findings/visual.md](findings/visual.md))
Unique titles and descriptions on all nine pages, one H1 each, canonicals everywhere, and complete Open Graph on seven of nine. Deductions: four descriptions over 160 characters, a 19-character contact title, keyword-less H1s on the two highest-value pages, the site's best commercial block demoted to an H3, a JS marquee that renders 20 testimonial headings where there are 10, and contact/terms/privacy dropping the main navigation.

### Schema / Structured Data — 60 ([findings/schema.md](findings/schema.md))
Unusually rich for a site this size: 17 blocks, all parsing, with a coherent `@id` scheme on the homepage and valid BreadcrumbList on all six inner pages. The score is held down by two policy risks (self-serving reviews, FAQ markup with no visible counterpart), a misleading zero price, EXRP marked up as two separate entities, and cross-page `@id` references that do not resolve because Google parses each page alone. No external validator was reachable, so re-run the Rich Results Test after fixing.

### Performance — 88 ([findings/performance.md](findings/performance.md))
The best category. No render-blocking resources, fonts loaded correctly with preload and swap, 23 KB over the wire for the homepage, lab LCP 236-756 ms desktop and 224-880 ms mobile, lab CLS at or below 0.005 everywhere, and no horizontal overflow at 390 px. Remaining work is caching HTML, resizing the logo strip, and adding intrinsic image dimensions. **INP was not measured at all** and needs field data.

### AI Search Readiness — 66 ([findings/geo.md](findings/geo.md), [findings/agentic.md](findings/agentic.md))
The infrastructure is excellent and the content is not yet pulling its weight. llms.txt, index.md, working content negotiation, a WebMCP registration and deep entity schema are all in place. But the nine best answers are invisible, the highest-intent question in the category has no extractable answer, there are no tables on any page (AI engines lift tables near-verbatim), there are zero outbound citations, `index.md` has already drifted from a homepage edited four weeks later, and the `/mcp` endpoint the server card advertises returns 404. One thing to decide deliberately: `Content-Signal: ai-train=no` is a stated preference with no per-crawler rule enforcing it, so every training crawler currently has full access.

### Images — 62 ([findings/performance.md](findings/performance.md))
Alt text is essentially complete and lazy loading is applied correctly. The problems are weight and discipline: roughly 800 KB of client logos rendering at 58 px tall, overshoot between 1.5x and 17x, a 49 KB SVG displayed at 30x30, a 214 KB OG image, and no `width`/`height` on any of the 22 homepage images.

## Checks you must run yourself

1. `curl -sI http://exera.mu/` and `http://www.exera.mu/` from a normal machine: expect one 301 to `https://exera.mu/`.
2. Google Search Console: indexation of all nine URLs, the Core Web Vitals report (for INP especially), and the Rich Results report for the FAQ and SoftwareApplication items.
3. PageSpeed Insights on `/` and `/exrp/` for throttled lab scores and CrUX field data.
4. Rich Results Test on `/`, `/exrp/` and one blog post, after the schema fixes.
5. Live AI citation test: ask ChatGPT, Google AI Mode, Perplexity, Gemini and Copilot "who builds custom software in Mauritius", "best ERP for a Mauritian SME" and "EXRP ERP", and record who gets cited.
6. Google Business Profile: confirm it exists, is verified, has the right primary category, and that its NAP matches the site exactly. See `findings/local.md` for the full 12-step list.
7. Verify the Le Défi Économie article and get its URL and date.
8. Hostinger access logs: grep 90 days for the AI crawler user agents before deciding the training-crawler stance.
