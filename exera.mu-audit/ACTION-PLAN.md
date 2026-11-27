# Action plan: exera.mu

Ordered by impact per hour of work. Every item cites the file to change. Detail and paste-in code are in `findings/`.

**Effort estimates assume you are editing the static HTML directly, as the repo is laid out today.**

---

## Phase 1 — Critical, week 1

### 1. Publish the nine FAQ answers as visible page content
**Where:** `index.html:112-123` (the JSON-LD) → render as a visible FAQ section
**Effort:** 2 hours · **Severity:** Critical

The nine questions and answers already exist, fully written, inside the `FAQPage` JSON-LD. Not one word appears on the page. This fails Google's rule that markup must represent visible content, and it hides roughly 350 words of exactly the question-shaped copy AI engines extract and cite.

Render them with question-form H3s. Keep the JSON-LD in sync, but understand it earns no rich result either way: Google's FAQPage documentation now redirects to its "removing FAQ rich result" update note. You are doing this for the visible text, not the markup.

The pricing answer and the single best entity sentence on the whole site are both in there.

### 2. Remove the self-serving rating and review markup
**Where:** `index.html` (home-4 block) and `exrp/index.html` (exrp-0 block)
**Effort:** 15 minutes · **Severity:** Critical

Both carry identical vendor-published `aggregateRating` and two `Review` nodes about Exera's own product, with no independent source, `ratingCount: 3` against 2 marked-up reviews and 10 displayed testimonials, no `datePublished` on either review, and one author typed as an Organization.

Delete `aggregateRating` and `review` from both. Keep the testimonials on the page; they are good. Re-add the markup only when ratings come from a named third-party source with a count you can point at. The displayed "5.0 rating · Real client reviews" tile can stay as long as the markup does not claim rich-result eligibility for it.

### 3. Remove the `"price": "0"` offer, and decide the pricing question
**Where:** `index.html` and `exrp/index.html`, the `offers` node
**Effort:** 15 minutes for the markup; the pricing decision is yours · **Severity:** Critical

`"offers": { "@type": "Offer", "price": "0", "priceCurrency": "MUR" }` on a product sold with "fixed pricing" is actively misleading. An assistant reading it will tell a prospect EXRP is free.

Delete the node now. Then see Phase 2 item 1.

### 4. Reconcile every contradictory number
**Effort:** 2-3 hours · **Severity:** High

| Claim | Where | Problem |
|---|---|---|
| "40+ businesses across 7 countries" | `index.html:607` | Seven other places say 8+ |
| "10+ Years" / "10+ Years of experience" | `index.html:627`, stats row | Unqualified, on a company founded 2021; `llms.txt` has the correct wording |
| "99% Uptime" | `index.html:1041` | `exrp/index.html:596` claims a 99.9% SLA |
| "94% Efficiency" | `index.html:1040` | Undefined metric, presented under "Live infrastructure" as if it were telemetry |
| "302g CO2 offset" | `exrp/index.html:624` | About one short car journey; off by roughly three orders of magnitude |
| "4.8k+ EXRP Users" / "6 Instances Deployed" | `exrp/index.html` | 800 users per SME, against "40+ businesses" |
| "1.6M+ Total Transactions" / "11.5k+ Invoices" | `exrp/index.html` | Ratio needs explaining |
| "Rs 2.98M Dec 2024" | `exrp/index.html` | Two years stale under a live-metrics heading |

Pick one correct figure per claim, make every occurrence agree (including `llms.txt` and `index.md`), and add "as of November 2026" plus a one-line methodology to the metrics block.

### 5. Add the www and /index.html redirects
**Where:** `.htaccess` · **Effort:** 10 minutes · **Severity:** High

```apache
RewriteCond %{HTTP_HOST} ^www\.exera\.mu$ [NC]
RewriteRule ^(.*)$ https://exera.mu/$1 [R=301,L]
RewriteCond %{THE_REQUEST} \s/index\.html[\s?] [NC]
RewriteRule ^index\.html$ https://exera.mu/ [R=301,L]
```

Place these **after** the existing `Accept: text/markdown` rewrite, which matches `^(index\.html)?$`. The `THE_REQUEST` condition keeps the internal rewrite working. Check the hPanel for a "force apex" toggle first, which is simpler if it exists.

### 6. Remove the deployed junk files
**Effort:** 15 minutes · **Severity:** High

```bash
git ls-files -z | grep -zF ':Zone.Identifier' | xargs -0 git rm --cached
git rm --cached "honeycomb not fixed.png" .vscode/settings.json
printf '*:Zone.Identifier\n.vscode/\n' >> .gitignore
```

24 `:Zone.Identifier` files, `.vscode/settings.json`, `_headers` (a Netlify file this Apache host ignores) and a 130 KB `honeycomb not fixed.png` are all publicly fetchable today. Also confirm whether the unlinked 5.8 MB `EXRP.pdf` is meant to be public.

Then belt and braces in `.htaccess`:

```apache
<FilesMatch "(:Zone\.Identifier$|^\.|^_headers$)">
  Require all denied
</FilesMatch>
```

### 7. Deal with the orphaned client privacy page
**Where:** `optimumline/privacy-policy.html` · **Effort:** 5 minutes · **Severity:** Medium

It returns 200 with no robots meta, no canonical and no description, is in no sitemap and is linked from nowhere. Add `<meta name="robots" content="noindex, follow">`, or move it to the client's own domain.

---

## Phase 2 — High impact, weeks 2-3

### 1. Publish pricing, or publish how pricing works
**Effort:** Half a day plus a business decision · **Severity:** High

"Fixed pricing" appears in the meta description, a feature card, the Vision statement, the comparison grid, both blog posts and the Terms, with no number anywhere. The only figures on the site are a "Rs 1 Only!" module badge and payment-gateway fees.

If exact prices must stay private, publish a band. A range is citable; silence is not. This is the highest-intent question in the category and currently the site cannot answer it.

### 2. Add the security headers and HTML caching
**Where:** `.htaccess` · **Effort:** 15 minutes

```apache
<IfModule mod_headers.c>
  Header always set Strict-Transport-Security "max-age=31536000"
  Header always set X-Content-Type-Options "nosniff"
  Header always set Referrer-Policy "strict-origin-when-cross-origin"
  Header always set X-Frame-Options "SAMEORIGIN"
  Header always set Permissions-Policy "camera=(), microphone=(), geolocation=()"
  <FilesMatch "\.html$">
    Header set Cache-Control "public, max-age=600, stale-while-revalidate=86400"
  </FilesMatch>
</IfModule>
```

Add HSTS `preload` only after the HTTP and www redirects are verified, and note that `includeSubDomains` would also cover `publisher.exera.mu`, so confirm that subdomain is HTTPS-only before adding it.

### 3. Fix the malformed Link header
**Where:** `.htaccess:7` · **Effort:** 10 minutes

The header currently ships with literal backslashes (`rel=\"llms-txt\"`), which is invalid per RFC 8288, so strict parsers match neither relation. Use unquoted tokens:

```apache
Header set Link "</llms.txt>; rel=llms-txt, </index.md>; rel=alternate; type=text/markdown"
```

Verify after deploy with `curl -sSI https://exera.mu/ | grep -i '^link' | od -c`. Also scope the `index.md` alternate to the homepage; it is currently sent on every URL.

### 4. Fix or withdraw the advertised MCP endpoint
**Where:** `.well-known/mcp/server-card.json` · **Effort:** 15 minutes

The card declares `"endpoint": "https://exera.mu/mcp"` with streamable-http transport. That URL returns 404. A broken capability advertisement is worse than none and it taints the WebMCP tools that do work.

A static Hostinger site cannot host a JSON-RPC endpoint, so the realistic fix is to remove `endpoint` and `transport` and correct the description sentence that claims a hosted endpoint is advertised.

### 5. Images: resize, and add dimensions
**Effort:** 1-2 hours

Re-export the 16 client logos as WebP at twice their displayed size (most render at 58 px tall, so 116 px). `mr-salami.png` alone is 206 KB for a 95x58 slot; `patisserie-du-nord.jpg` is 1389x1389 for 58x58. Run `made-in-moris.svg` (49 KB at 30x30) through SVGO, and re-export `og-image.png` under 100 KB. Add `width` and `height` to all 22 homepage images.

### 6. Fix the E-E-A-T dead ends
**Effort:** 2-3 hours

- Attribute blog posts to a named founder, in both the byline and the schema `author`, linking to the team page.
- Add founder photos, LinkedIn links and `sameAs` to both `Person` nodes (`team.html:34,41`). Today both founders are initials divs with no external identity.
- Link the Le Défi Économie feature with its real title, date and URL, and add it to the Organization schema.
- Link the Made in Moris / SGS certification and the MRA EBS registration to something verifiable.

### 7. On-page tidy-ups
**Effort:** 1-2 hours

Rewrite the four meta descriptions over 160 characters and the 19-character contact title. Promote "Why choose EXRP over the big names?" from H3 to H2. Rewrite module headings as "Collector Bee — Point of Sale" so the functional noun is in the heading. Add `aria-hidden="true"` to the marquee clones at `index.html:1053` (and remove the dead `'mtrack'` reference). Restore the full navigation on contact, terms and privacy. Drop the `?utm_source=exera.mu` from internal links. Add a `:focus` style to the skip link at `index.html:561`, which is currently unreachable at `left:-9999px`.

---

## Phase 3 — Content and authority, month 2

Ranked by expected value:

1. **Five service pages**, one per service already in the `OfferCatalog` markup. Today each service is four to eight words on the homepage. This is the biggest ranking-surface gain available.
2. **"EXRP and MRA e-invoicing: what Mauritian businesses must do."** High local intent, near-zero competition, and genuine expertise you already claim. The best value per hour on this list.
3. **Four to six case studies.** Sixteen client logos, one written case study. The Alfar Global post is the template: a named client, a real problem, a number.
4. **Comparison pages**, as real HTML tables. Start with Sage, the Mauritian SME incumbent, which the site does not mention at all, then Odoo and Zoho. AI engines lift tables near-verbatim; the comparison content is already half-drafted in the `exrp/index.html:538` grid.
5. **Rebuild the contact page**: visible opening hours (they exist in schema and nowhere else), a map, directions, and an actual form. Today it has 73 words and no form, so it offers strictly less than the homepage section it duplicates.
6. **A pricing page** if Phase 2 item 1 produced one worth its own URL.
7. **Three or four industry pages** for the sectors already named (pharmacies, opticians, food processing).
8. **Off-site**: ask clients for Google reviews on a steady cadence, never incentivised or gated; get "Website by Exera" footer links from the clients you built for; claim the Made in Moris directory listing; approach Mauritian chambers and ICT bodies.

Skip location and town pages. Mauritius is small, you have one office, and they would be doorway pages.

---

## Phase 4 — Monitoring, ongoing

- Re-run the Rich Results Test and PageSpeed Insights after each deploy.
- Generate `sitemap.xml` lastmod, `index.md` and `llms.txt` at build time. `index.md` is already four weeks behind a homepage that changed on 24 November, and nothing keeps them in sync. Add `/exrp/index.md` and Markdown twins for the blog posts, and list the individual blog posts in `llms.txt` (an agent walking it today never reaches the Alfar Global case study).
- Decide the AI training-crawler stance and make robots.txt match it. `ai-train=no` is currently a preference with no directive behind it. Blocking `CCBot`, `cohere-ai` and `Applebot-Extended` costs nothing in AI search visibility. `GPTBot` and `ClaudeBot` are training-only, so blocking them does not remove you from ChatGPT Search or Claude search. `Google-Extended` is the one with real cost: it governs Gemini grounding as well as training, so leaving it allowed is defensible. Whatever you choose, end the contradiction between the signal and the rules.
- Review Search Console coverage, Core Web Vitals and query data monthly.
- Re-audit quarterly, and after any redesign.
