# AI Search Readiness (GEO) — exera.mu

Audited 2026-11-27. Static artifacts in `exera.mu-audit/raw/` plus live `curl` against exera.mu.
No access to Google, ChatGPT, Perplexity, Bing, Reddit, YouTube or Wikipedia from this
environment, so **no live citation or brand-mention test was run**. Everything below is
structural analysis of the site itself. See "Checks you must run yourself".

## GEO Readiness Score: 66 / 100

| Dimension | Weight | Score | Note |
|---|---|---|---|
| Citability | 25% | 62 | Good prose, but the 9 best answers are invisible (JSON-LD only) and pricing is unanswerable |
| Structural readability | 20% | 72 | Clean single-H1 outline, Markdown alternates; headings are mostly slogans, not questions |
| Multi-modal content | 15% | 45 | No video/YouTube, no tables, no diagrams, no transcripts; alt text otherwise complete |
| Authority & brand signals | 20% | 60 | Named founders, SGS/Made in Moris, 14 attributed testimonials; zero outbound citations, no press links, no Wikipedia/YouTube |
| Technical accessibility | 20% | 88 | Fully server-rendered static HTML, sub-second LCP, open robots, llms.txt, index.md, content negotiation |

Platform estimates are **structural projections, not measurements**: Perplexity ~68 (rewards
clean extractable HTML, which this is), Google AIO ~65 (schema-rich, locally specific),
ChatGPT Search ~62 (hurt by thin corpus and absent off-site mentions), Bing Copilot ~60.

## AI crawler access (verified live)

`curl https://exera.mu/robots.txt` returns exactly one group:

```
User-agent: *
Content-Signal: search=yes, ai-input=yes, ai-train=no
Allow: /
```

There are **no per-crawler rules at all**. Against the capability each bot actually governs:

| Crawler | Governs | Status |
|---|---|---|
| OAI-SearchBot | ChatGPT Search citability | Allowed |
| Claude-SearchBot | Claude search citability | Allowed |
| PerplexityBot | Perplexity answers | Allowed |
| Googlebot | Google Search + AI Overviews | Allowed |
| Applebot | Siri/Spotlight/Safari discovery | Allowed |
| GPTBot | OpenAI model *training* | Allowed (conflicts with ai-train=no) |
| ClaudeBot | Anthropic model *training* | Allowed (conflicts with ai-train=no) |
| CCBot, cohere-ai | Training corpora | Allowed (conflicts with ai-train=no) |
| Google-Extended | Gemini/Vertex training **and grounding** | Allowed (partially conflicts) |
| Applebot-Extended | Apple Intelligence training only | Allowed (conflicts with ai-train=no) |

`llms.txt` present and well-formed. `index.md` present, served as `text/markdown`, and
`Accept: text/markdown` on `/` correctly returns the Markdown. No RSL 1.0 licensing:
`/license.xml` and `/.well-known/rsl` both 404 and robots.txt carries no `License:` line.

(Full findings mirrored in the handback report to the audit orchestrator.)

## What works (credit where due)

- **Fully server-rendered static HTML.** Every page's body text is in the raw response; no SPA shell, no JS dependency for content. LCP 756 ms home / 448 ms EXRP, CLS under 0.005. This is the single biggest GEO advantage and it is already solved.
- **robots.txt is open to every AI search crawler**, so OAI-SearchBot, Claude-SearchBot, PerplexityBot, Googlebot and Applebot all have full access.
- **A genuinely good llms.txt** with summary, page list, services, facts and contact — well above typical.
- **`index.md` plus working content negotiation.** `curl -H 'Accept: text/markdown' https://exera.mu/` returns `content-type: text/markdown`. Very few sites anywhere do this.
- **Deep, correct entity schema**: `Organization`+`ProfessionalService` with PostalAddress, GeoCoordinates, opening hours, `areaServed` (8 countries), `knowsAbout`, `award`, 4 `sameAs` profiles, two founders as `Person` with stable `@id`s reused across pages via `@id` references.
- **Named, attributed social proof**: 14 testimonials with person name + company (Muhammad Siddick / Alfar Global, Oumayrah Polin / Kler Optics, BM Yasiirah / Zariya), not anonymous blurbs.
- **Blog posts carry visible dates and bylines** ("By Exera Ltd · 30 October 2026 · 4 min read") *and* matching `datePublished`/`dateModified` in `BlogPosting`.
- **Clean heading hygiene**: exactly one H1 per page, breadcrumb schema on every subpage, canonicals correct, `max-snippet:-1` on the homepage (explicitly permits full-length snippets).
- **Agent-readiness extras**: `.well-known/mcp/server-card.json`, WebMCP tools on the homepage, `Link: rel="llms-txt"` header site-wide.

## Findings

### `ai-train=no` is a stated wish with nothing enforcing it

**Severity: High (decide deliberately, then act)**

Evidence — live robots.txt is one group with no per-crawler directives:

```
User-agent: *
Content-Signal: search=yes, ai-input=yes, ai-train=no
Allow: /
```

Content Signals is a Cloudflare preference expression, not a crawl directive. GPTBot,
ClaudeBot, CCBot, cohere-ai, Google-Extended and Applebot-Extended are all implicitly
allowed full access, so the declared "may NOT be used to train AI models" is unenforced
against every crawler that actually does training.

**Impact:** today the intent is cosmetic. Any operator that ignores Content Signals (most do)
trains on the site anyway.

**Fix — recommended split, with the trade-off stated:**

Add explicit blocks only for crawlers that are *training-only*, and keep every
search/answer crawler allowed. Training-only blocks cost you nothing in AI visibility:

```
User-agent: CCBot
Disallow: /

User-agent: Applebot-Extended
Disallow: /

User-agent: cohere-ai
Disallow: /
```

Then make a conscious call on the three where blocking has a real cost:

- **GPTBot** — training crawler. Blocking it does *not* remove you from ChatGPT Search (that is OAI-SearchBot, which you keep allowed). Low cost; recommended to block if the ai-train=no stance is sincere.
- **ClaudeBot** — training crawler. Blocking does not affect Claude search citability (Claude-SearchBot). Same reasoning; recommended block.
- **Google-Extended** — this one is genuinely two-sided: it governs Gemini/Vertex training *and* Gemini grounding, while leaving Google Search and AI Overviews (Googlebot) untouched. Blocking it protects training but can cost you Gemini app grounding citations. For a company whose buyers are Mauritian SMEs likely to ask Gemini "who builds software in Mauritius", **leave Google-Extended allowed** and soften robots.txt's comment to say training is disallowed "where the crawler is training-only".

Either way, stop the contradiction: if you keep all training crawlers allowed, change the
comment to `ai-train=no (stated preference; not enforced by directive)`. A plain-English
licence page (or RSL 1.0 at `/license.xml`, currently 404) gives the stance legal weight
that a robots comment never will.
**Effort:** 20 minutes robots.txt, 1–2 hours for a licence page.

### The nine best answers on the site are invisible to text extraction

**Severity: Critical**

The homepage carries a `FAQPage` with nine Q&As that are exactly what an AI engine wants —
and **none of them appear in the rendered page**. Grepping the live HTML, `What does Exera
Ltd do?` occurs once, inside the JSON-LD block, and `raw/text/home.txt` (1,280 words of body
text) contains no FAQ section at all. The headings list goes from "Built from zero." straight
to "Let's build something great."

The buried answers include the only pricing answer on the entire site:

> "How much does custom software or EXRP cost?" → "EXRP uses fixed, transparent pricing with no hidden fees. Custom software is quoted per project after we understand your needs. Contact us on WhatsApp at +230 5944 0110 for a free quote."

and the best entity sentence anywhere:

> "Exera Ltd is based at IconEbene, Ebene, Mauritius (founded 2021), and has served clients in 8+ countries including India, the United States, France, Switzerland, Thailand, Turkey and China."

**Impact:** Google deprecated FAQ rich results for most sites, and the LLM pipelines behind
ChatGPT Search, Perplexity and Claude score *extracted body text*, not JSON-LD. The strongest
citable passages on exera.mu are therefore doing almost no work.

**Fix:** render the nine Q&As as a visible FAQ section on the homepage with question-form H3s
(`<h3>What does Exera Ltd do?</h3>` + the answer paragraph) and keep the JSON-LD in sync.
That one change adds roughly 350 words of purpose-built, extractable answer text to the
site's most authoritative page. **Effort:** 2 hours.

### "What does EXRP cost?" has no extractable answer, and the schema says it is free

**Severity: Critical**

There is no pricing page. `/exrp/` claims fixed pricing six times without a number: "Fixed
Pricing — Straightforward pricing with no hidden fees. Know exactly what you'll pay every
month and year." The only figures are a module badge "Worker Bee Customer Management **Rs 1
Only!**" and payment-gateway fees ("Rs 0 Setup fee, Rs 0 Monthly fee, 0.9% As low as").

Worse, both `SoftwareApplication` blocks (`raw/jsonld/exrp-0.json`, `home-4.json`) declare:

```json
"offers": { "@type": "Offer", "price": "0", "priceCurrency": "MUR" }
```

**Impact:** this is the highest-intent query in the category. An engine asked "how much does
EXRP cost" today either declines, or reads the schema literally and tells a prospect EXRP is
free — then your sales call starts from a false anchor. "Rs 1 Only!" with no context reads
like a bug to a model.

**Fix:** publish `/exrp/pricing.html` with real monthly figures per tier/module in MUR,
what is included, and a one-sentence lead answer ("EXRP starts at Rs X per month for the
core modules; all tiers include unlimited invoices, products, customers and transactions").
If exact numbers must stay private, publish a band ("most SMEs pay Rs X–Y per month") —
a range is citable, silence is not. Replace `price: "0"` with a real `lowPrice`/`priceRange`
or remove the `offers` node entirely rather than asserting zero. **Effort:** half a day
(plus an internal pricing decision).

### Passage-level citability: strong in the blog, weak on the money pages

**Severity: High**

**Best passages on the site** (self-contained, specific, quotable as-is):

> "Alfar Global, a subsidiary of Home Classics, distributes cosmetics across Mauritius. Like many growing SMEs, it started out on a well-known international CRM, Salesforce." — then: "The headline outcome was cost: software expenses dropped by nearly half." (`blog_alfar-global-salesforce-to-exrp`)

> "Every product we ship carries the Made in Moris label, the Association of Mauritian Manufacturers' certification that at least 80% of production happens on Mauritian soil, verified by SGS, the world's leading inspection company." (homepage)

> "Mauritius is moving towards electronic invoicing through the MRA. Handling that on spreadsheets is painful and error-prone. An MRA E-Invoicing compliant system turns compliance into a setting rather than a scramble." (`signs-your-business-needs-an-erp`, H2 #4)

These work because each names an entity, a place and a verifiable fact, and survives being
lifted out of context.

**Worst passages** — slogan prose with no extractable content, occupying prime heading slots:

> H2 "Powerful software that's easy on the planet." → "Your software runs on clean, energy-efficient infrastructure, and we write lean code that does more with less compute. Sustainability isn't a slogan here; it's engineered in."

> H1 "Meet EXRP, your hive of productivity." / H2 "Built different, built better." / modules named "Worker Bee", "Honey Maker", "Hive Keeper", "Queen Bee", "Consult Bee", "Busy Bee", "Collector Bee", "Wise Bee", "Scout Bee", "Banker Bee", "Educator Bee"

The bee metaphor is charming for humans and actively harmful for retrieval: a model matching
"ERP with point of sale in Mauritius" sees "Collector Bee". The label does appear next to
"Point of Sale", so it is recoverable, but the H3 — the strongest structural signal on the
block — spends itself on a pun.

**Does a citable answer exist for "who builds custom software in Mauritius"?** Partly. The
title tag and meta description answer it well, and the hero paragraph ("We come on site, learn
how you really work, and build tailor-made apps around it, engineered in Mauritius and run on
clean, green servers") is usable. But there is no 2–3 sentence passage in body text that says
plainly *"Exera Ltd is a software development company based in Ebene, Mauritius, founded in
2021, that builds custom software and the EXRP cloud ERP for 40+ businesses across 8 countries."*
That sentence exists only in llms.txt and JSON-LD.

**Fix:** (a) add a one-paragraph plain-language "Who we are" answer block of 40–60 words near
the top of the homepage; (b) rewrite module H3s to `Collector Bee — Point of Sale` style so
the functional noun is inside the heading; (c) keep the blog's voice, it is already right.
**Effort:** 3 hours.

### Answer-shaped content gaps, ranked by value

**Severity: High**

Questions a Mauritian business would put to an AI assistant that this site cannot currently answer:

1. **"How much does EXRP cost per month?"** — no answer, schema says free. Highest commercial intent. (See above.)
2. **"How long does an ERP implementation take in Mauritius?"** — zero mentions of timelines anywhere. "Easy Data Migration / CSV templates" is the closest the site gets. A model asked this will cite a competitor or a generic source.
3. **"Is EXRP MRA e-invoicing compliant, and what exactly does that mean?"** — the claim appears 7+ times as a badge ("MRA Compliant — Registered EBS solution provider") but nothing explains the EBS registration, which MRA phase/mandate applies to which turnover band, or what a client must do. A dedicated "EXRP and MRA e-invoicing" page is the single best-targeted content opportunity on the site: high local search volume, near-zero competition, and you hold genuine expertise.
4. **"EXRP vs Sage / Odoo / Zoho"** — `/exrp/` has an H3 "Why choose EXRP over the big names?" that names SAP, Oracle, Odoo, Salesforce and Dynamics but delivers only a tick-list ("Boost productivity, Predictable costs, Full customization, Regular backups, Easy data migration, Local support") with no per-competitor substance. **Sage is absent entirely**, and Sage is the incumbent in Mauritian SME accounting. Zoho, the other common comparison, is also absent. Comparison queries are where AI engines cite most aggressively.
5. **"What does local support actually mean — hours, response time, SLA?"** — "reachable on WhatsApp, not a ticket queue in another time zone" is good framing but unquantified. The site states "99.9% Uptime Guaranteed SLA" for EXRP yet no support-response commitment. Opening hours exist only in schema (Mon–Fri 09:00–17:00), not in visible text.
6. **"Does EXRP work for a pharmacy / optician / restaurant in Mauritius?"** — industries are listed as bare nouns ("Retail Shops, Service Shops, Pharmacies, Optometrists, Doctors, SPAs, Food Processing, SMEs, You Name It!") with no per-industry paragraph. Each deserves 150 words.

**Fix:** in order — pricing page, MRA e-invoicing explainer, implementation-timeline FAQ,
one comparison page per incumbent (Sage first, then Odoo, then Zoho), support/SLA section.
**Effort:** roughly one page per half-day; the MRA page is the best value per hour.

### Statistics are plentiful but unsourced, undated and in places implausible

**Severity: High**

Counted across the site: ~25 numeric claims, **0 with a source, a date or a methodology**, and
**0 outbound citations to any third party on any page** (external links total 4 site-wide:
2× wa.me, 1× facebook, 1× instagram, 1× github — no references).

From `/exrp/` "NUMBERS DON'T LIE — Real metrics from across EXRP deployments":

> "99.9% Uptime Guaranteed SLA · 4.8k+ EXRP Users · 1.6M+ Total Transactions · 11.5k+ Invoices Issued · 14.4k+ Hours On EXRP · 2 Incidents Resolved · 6 Instances Deployed +100% growth · Rs 2.98M Dec 2024 Transactions Peak month"

Internal tensions a model (or a sceptical buyer) will notice: **4,800+ users across 6
deployed instances** serving a company that elsewhere claims **40+ businesses**; and
**1.6M transactions but only 11.5k invoices**. The homepage adds unexplained gauges
"94% EFFICIENCY · 99% UPTIME" (vs 99.9% on /exrp/), and the environmental block reads
"10 Trees planted · 200+ Bees saved · **302g CO2 offset**" — 302 grams is roughly one
short car journey; almost certainly a unit error (kg? tonnes?) and it undermines the
Sustainability Champions claim it sits beside.

One more inconsistency: the homepage hero says "Loved by 40+ businesses across **7**
countries" while the stat strip directly below says "**8+** Countries reached", and
llms.txt, index.md and `areaServed` all say 8.

**Impact:** engines preferentially cite figures that carry attribution, and models are
increasingly tuned to distrust round unattributed marketing numbers. Worse, an inconsistent
number ("7 or 8 countries?") is a reason for a model to drop the page in favour of a source
that agrees with itself.

**Fix:** (a) fix 7 → 8 countries; (b) re-check the 302g CO2 figure and the users/instances
ratio, or remove them; (c) add "as of November 2026" to the metrics block and a one-line
methodology ("aggregate across live EXRP instances, excluding test data"); (d) add 3–5
outbound citations to authoritative sources you already reference implicitly — the MRA
e-invoicing guidance, the Made in Moris / AMM certification page, SGS, Statistics Mauritius
for SME counts. Outbound citation to primary sources is one of the cheapest citability gains
available. **Effort:** 2–3 hours.

### Entity clarity is good, with three specific ambiguities

**Severity: Medium**

What is unambiguous: Exera Ltd is a Mauritian software company, founded 2021, at IconEbene,
Ebene, with geo coordinates, phone, email, two named founders, 8 countries served. EXRP is
clearly identified as Exera's cloud ERP, and the relationship is explicit in both directions
(`SoftwareApplication.provider` → `#organization`, and prose: "A cloud-based ERP built by
Exera"). Founder names and job titles are **consistent** across team.html visible text, the
`AboutPage`/`Person` schema (`#bilaal`, `#naailah`), the homepage `Organization.founder` array,
the meta description and llms.txt. That consistency is better than most sites achieve.

The gaps:

1. **No `sameAs` on either founder.** `Person` nodes have `@id`, `jobTitle`, `nationality`, `description` — but no LinkedIn URL, so neither founder is resolvable to an external identity. Two people with distinctive names and (per team.html) a Le Défi Économie feature are easy entities to establish; right now they exist only inside exera.mu.
2. **"As featured in Le Défi Économie, 2025" is not a link.** The site's single strongest third-party authority signal is an unlinked sentence with no article title, date or URL. A model cannot verify it, so it carries almost no weight.
3. **Pronunciation and naming.** `/exrp/` helpfully says "(pronounced X-R-P)" — good — but "XRP" collides with the cryptocurrency, a genuine retrieval hazard. `alternateName: "EXRP Cloud ERP"` helps; consider adding `"EXRP ERP"` and consistently writing "EXRP, the cloud ERP by Exera Ltd" on first mention of every page.

Also: `sameAs` lists Facebook, Instagram, LinkedIn and GitHub — no YouTube channel exists at
all, and no Wikipedia, Crunchbase or business-directory entry is referenced. YouTube mentions
show the strongest observed correlation with AI citation (~0.737 in third-party studies) and
Exera has none.

**Fix:** add `sameAs` with LinkedIn URLs to both `Person` nodes; link the Le Défi Économie
article with its real title and date (and add it as a `subjectOf`/`citation` on the
Organization); claim and link a LinkedIn company page presence consistently. **Effort:** 1 hour
for schema, ongoing for off-site presence.

### llms.txt and index.md are accurate but already drifting from the live site

**Severity: Medium**

Live `last-modified` headers: `/` = **24 Nov 2026**, `index.md` = **30 Oct 2026**,
`llms.txt` = **13 Nov 2026**. The homepage has changed twice since its Markdown twin was
written, so the alternate representation is the stalest copy of the most important page.
`sitemap.xml` also still claims `<lastmod>2026-10-30</lastmod>` for `/` — four weeks behind
the actual HTML.

Accuracy check against live pages — I found no hallucinated facts in llms.txt. Every claim
(2021, IconEbene, Made in Moris 80%/SGS, Sustainability Champions 2025, 8 countries, MRA
E-Invoicing, +230 5944 0110) is supported by on-page text. Two soft points:

- "Its founders bring 10+ years of combined software experience" — the homepage renders this as a bare stat "10+ Years of experience", which reads as company age and conflicts with "Founded 2021" (5 years). llms.txt's wording is the accurate one; the homepage's is the misleading one.
- index.md asserts "40+ businesses served" and "5.0 average client rating" — both on-page, but the rating is backed by `ratingCount: "3"` in schema while 14 testimonials are displayed. Pick one count and make schema match the visible evidence.

**What llms.txt is missing:** the two blog posts are not listed individually (only
`/blog/`), so an agent walking llms.txt never reaches the Alfar Global case study — your most
citable asset. Also absent: the MRA EBS registration, DPO registration, the Le Défi Économie
feature, and the EXRP module list.

**Pages that deserve `.md` versions:** `/exrp/` first (894 words, highest commercial value,
and its HTML is the most metaphor-heavy — a plain Markdown twin would strip the bee names
and leave the functional nouns), then the two blog posts, then `/team.html`.

**Fix:** regenerate `index.md` from current HTML and add a build step or checklist item that
touches `index.md`, `llms.txt` and `sitemap.xml` lastmod whenever a page changes; add the two
blog-post URLs to the llms.txt Pages list; add `/exrp/index.md`. **Effort:** 2 hours, plus a
process note.

### The advertised MCP endpoint returns 404

**Severity: Medium**

`/.well-known/mcp/server-card.json` serves 200 and declares:

```json
"endpoint": "https://exera.mu/mcp", "transport": "streamable-http"
```

but `curl -I https://exera.mu/mcp` returns **HTTP 404** (the 404.html body). The card also
describes "A hosted remote MCP endpoint is advertised below."

**Impact:** an agent that reads the card and tries to connect fails. A broken capability
advertisement is worse than no advertisement — it signals the metadata is aspirational, and
the WebMCP tools (`contact_exera`, `get_exera_info`) that *do* work on the homepage get
tarred with it.

**Fix:** either stand up the endpoint, or remove `endpoint`/`transport` from the card and
reword the description to cover only the in-browser WebMCP tools. **Effort:** 15 minutes to
correct the card; days to actually host MCP.

### Freshness signals are better than expected, but thin in one place

**Severity: Low**

Contrary to the brief, both blog posts **do** carry visible dates and bylines —
"EX By Exera Ltd · 30 October 2026 · 4 min read" — and matching
`datePublished`/`dateModified` of `2026-10-30`, plus dated cards on `/blog/`. That part is done
correctly.

What is missing:

- **No date anywhere on the two pages that matter most.** `/` and `/exrp/` have no visible "last updated", no `dateModified`, and the EXRP metrics block ("4.8k+ users", "Rs 2.98M Dec 2024") is undated — so a model cannot tell whether those figures are current. The one date present, "Dec 2024", is two years stale.
- **Author is an Organization, not a Person.** `"author": { "@type": "Organization", "name": "Exera Ltd" }` on both posts. You have two named, credentialed founders — attributing posts to Bilaal (technical) or Naailah (business/process) and linking to `#bilaal`/`#naailah` converts a generic byline into a verifiable author entity.
- **Only two posts, both dated the same day.** A corpus of two simultaneous posts reads as a launch batch, not an active publication.

**Impact:** AI engines weight recency, and for "current pricing / current compliance" style
queries an undated page loses to a dated competitor. Freshness also decays: by mid-2027 a
"30 October 2026" corpus with nothing after it looks abandoned.

**Fix:** add visible "Last updated: <date>" plus `dateModified` to `/` and `/exrp/`; date the
metrics block; switch blog `author` to the `Person` `@id`s; publish on a predictable cadence
(the MRA e-invoicing explainer and the Sage comparison are the next two posts). **Effort:**
1 hour for dates, ongoing for cadence.

### Multi-modal content is the weakest dimension

**Severity: Medium**

22 images on the homepage with **0 missing alt** (one missing on `/exrp/`: `mim.png`), which
is good. But: no video anywhere, no YouTube channel, no product screenshots with explanatory
captions (the "Live Dashboard" is a CSS mock-up, not an image or table), **no HTML tables at
all** on any page, and no diagrams. The module list, the competitor comparison and the
industries list are all natural tables rendered as card grids.

**Impact:** tables are disproportionately extractable — engines lift them nearly verbatim into
answers. A real `<table>` comparing EXRP against Sage/Odoo/Zoho on price model, local support,
MRA compliance and customisation would likely become the most-cited element on the site.
Separately, YouTube presence carries the strongest observed correlation with AI citation of
any brand signal measured, and Exera has zero.

**Fix:** (a) convert the module list and the competitor comparison to semantic `<table>`s;
(b) add 2–3 annotated EXRP screenshots with descriptive alt and visible captions; (c) record
three short screen-capture walkthroughs (invoicing, MRA e-invoicing, WhatsApp reports) on a
YouTube channel and embed them with transcripts on `/exrp/`. **Effort:** tables 2 hours,
screenshots half a day, video 1–2 days.

### RSL 1.0 licensing absent

**Severity: Info**

`/license.xml` → 404, `/.well-known/rsl` → 404, no `License:` line in robots.txt. Given the
site goes out of its way to state an `ai-train=no` preference, RSL 1.0 is the machine-readable
way to express it as terms rather than a wish. Optional, and it has no effect on citability
either way — but it is the natural completion of the stance already taken.
**Effort:** 2 hours.

## Top 5 highest-impact changes

| # | Change | Effort | Why |
|---|---|---|---|
| 1 | Render the 9 FAQ Q&As as visible HTML on the homepage | 2 h | Best answers on the site are currently JSON-LD only; +350 words of purpose-built extractable text |
| 2 | Publish real EXRP pricing and fix `"price": "0"` in schema | half day | Highest-intent query is unanswerable, and the schema actively misinforms |
| 3 | Write "EXRP and MRA e-invoicing: what Mauritian businesses must do" | half day | High local intent, near-zero competition, genuine expertise, you already claim EBS registration |
| 4 | Resolve the stat contradictions (7 vs 8 countries, 302g CO2, 4.8k users / 6 instances) and date the metrics block | 2–3 h | Self-contradiction is a direct reason for a model to prefer another source |
| 5 | Decide the training-crawler stance and make robots.txt match it | 20 min | Removes the ai-train=no contradiction at essentially no cost to AI search visibility |

Runners-up: comparison tables vs Sage/Odoo/Zoho; founder `sameAs` + a real link to the
Le Défi Économie piece; regenerate `index.md` and add `/exrp/index.md`; fix or de-advertise
`/mcp`.

## Checks you must run yourself

This environment had no access to Google, ChatGPT, Perplexity, Bing, Reddit, YouTube,
Wikipedia or LinkedIn, so the following were **impossible and are not estimated above as
measurements** — the platform scores are structural projections only.

1. **Live citation tests.** Ask ChatGPT (Search on), Google AI Mode/AIO, Perplexity, Gemini and Copilot: "who builds custom software in Mauritius", "best ERP for a Mauritian SME", "MRA e-invoicing compliant accounting software Mauritius", "EXRP ERP", "Exera Ltd". Record whether exera.mu is cited, and which competitor is cited instead.
2. **Brand-mention baseline.** Search for "Exera" / "EXRP" on YouTube, Reddit, LinkedIn and Wikipedia. I could not verify a single off-site mention. My expectation is near-zero on YouTube and Reddit; confirm it, because that is the likeliest ceiling on ChatGPT citability regardless of on-site work.
3. **Verify the Le Défi Économie article exists and get its URL and exact date** so it can be linked and added to schema.
4. **Google Search Console** — check whether `/` and `/exrp/` are indexed, and review the FAQ/SoftwareApplication items in the Rich Results report (particularly whether `price: 0` triggers a free-software interpretation).
5. **Crawler log check.** On Hostinger, grep access logs for `OAI-SearchBot`, `Claude-SearchBot`, `PerplexityBot`, `GPTBot`, `Google-Extended`, `Applebot-Extended` over the last 90 days. That tells you empirically which AI crawlers have actually fetched the site and whether blocking any would cost real traffic.
6. **Confirm the host honours `.htaccess`.** Content negotiation and the `Link` header both work live on Hostinger, but the `_headers` file is for Netlify/Cloudflare Pages and does nothing here — worth knowing before any migration.
