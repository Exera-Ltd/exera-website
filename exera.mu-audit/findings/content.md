# Content Quality Findings — exera.mu

Scope: 9 indexable pages (per `/home/user/exera-website/exera.mu-audit/raw/page-index.json`).
Evidence: `exera.mu-audit/raw/text/*.txt`, `exera.mu-audit/raw/digest.txt`, and the site source in
`/home/user/exera-website`. No Search Console or analytics data was available, so nothing here
claims a ranking or traffic effect.

**Content quality score: 66 / 100**

| E-E-A-T factor | Weight | Score | Note |
|---|---|---|---|
| Experience | 20% | 16/20 | Strong first-hand signals: on-site discovery narrative, one real case study, 16 named clients, 10 named-person testimonials |
| Expertise | 25% | 15/25 | Founder bios are specific and credible, but no credentials, no named author on any article, no technical depth pages |
| Authoritativeness | 25% | 14/25 | Made in Moris / SGS / MRA EBS / Le Défi Économie are real external signals; none is linked out or evidenced on-page, no certifications page |
| Trustworthiness | 30% | 21/30 | Address, phone, DPO registration, Terms + Privacy all present; undermined by unattributed and mutually contradictory statistics |

**Weighted E-E-A-T: 66 / 100**
**AI citation readiness: 58 / 100** — headings are conversational rather than question-shaped, the
nine best quotable answers exist only inside JSON-LD, and the strongest numeric claims are unsourced.

---

## What works

- **Founders are real, named, and specific.** `team.html` carries full names, titles, and biography
  detail that cannot be generated generically: *"he chose to step away and learn business from the
  ground up, spending three years in retail while building IT tools on the side"* and a direct quote,
  *"That experience taught me how businesses really work: stock, sales, the day-to-day."*
  Two `Person` nodes back this in JSON-LD (`team.html:34`, `team.html:41`).
- **Named clients with logos, not stock placeholders.** 16 businesses with sector labels
  (`index.html:788` onward): Vallé Advenature Park (Theme Park), Alfar Global Ltd (Cosmetics),
  Kler Optics (Eyecare & Optical), Optimum Line (Freight Forwarding), and so on.
- **Testimonials attributed to real people at named companies**, not "John D., CEO": Muhammad Siddick
  (Alfar Global Ltd), Oumayrah Polin (Kler Optics), BM Yasiirah (Zariya Designer Wear),
  M. Azfar Rujub (Professional Civil Engineer), Faeez Husnoo (Green Life Gardening Ltd).
- **A verifiable third-party certification explained properly.** The homepage does not just show the
  badge, it explains it: *"the Association of Mauritian Manufacturers' certification that at least
  80% of production happens on Mauritian soil, verified by SGS"*.
- **Real trust furniture:** physical office (IconEbene, Ebene), phone `+230 5944 0110`, email,
  Terms of Service, Privacy Policy stating *"DPO registered and compliant with the Mauritius Data
  Protection Act"*, plus a press mention (*"As featured in Le Défi Économie, 2025"*).
- **The copy is genuinely well written and does not read as machine-generated.** See the
  last-mile scan below — the scan came back effectively clean, which is unusual and worth saying.
- **Both blog posts carry a visible byline and date** (*"By Exera Ltd · 30 October 2026 · 4 min read"*)
  and `datePublished`/`dateModified` in `BlogPosting` schema. The listing page shows dates too.
- **Blog posts are locally grounded,** not generic ERP filler: MRA e-invoicing, Mauritian currency
  exposure on per-seat licensing, WhatsApp-reachable support.

---

### Nine FAQ answers exist only in JSON-LD, with no visible counterpart on the page

**Severity: High**

`index.html` lines 112–123 contain a `FAQPage` with nine `Question`/`Answer` pairs. A case-insensitive
search for a rendered FAQ section returns nothing: `grep -n -i "faq\|frequently asked" index.html`
matches only the schema block itself. The rendered body text in
`raw/text/home.txt` contains none of the answer strings.

These are the single best-written, most quotable passages on the whole site, and users never see them.
Example (`index.html:122`):

> "EXRP uses fixed, transparent pricing with no hidden fees. Custom software is quoted per project
> after we understand your needs. Contact us on WhatsApp at +230 5944 0110 for a free quote."

Two separate problems. First, Google's structured-data policy requires that FAQ markup reflect
question-and-answer content visible on the page; markup with no visible equivalent is a
guidelines violation and the rich result is at risk regardless. Second, and more important here,
self-contained Q&A prose is exactly the shape an AI answer engine extracts, and burying it in a
script tag wastes it on human readers who would also convert on it.

**Fix:** render all nine Q&As as a visible FAQ section on the homepage — `<h2>` "Common questions",
one `<h3>` per question using the exact question string, one paragraph per answer using the exact
answer string. Keep the JSON-LD and keep the two in sync. This also adds roughly 350 words of
high-intent, keyword-natural copy to the homepage at zero authoring cost, since the text is already
written.

---

### Site-wide statistics contradict each other and are unattributed

**Severity: High**

Trust is the heaviest E-E-A-T factor, and numbers that disagree with each other on the same site are
the fastest way to lose it. Confirmed contradictions:

| Claim | Location | Conflicting claim | Location |
|---|---|---|---|
| "Loved by 40+ businesses across **7 countries**" | `index.html:607` | "serving **8+ countries**" | `index.html:11` (meta), `index.html:815` (H3), `index.html:117` (FAQ schema) |
| "**99%** Uptime" | `index.html:1041` (JS-injected ring value) | "**99.9%** Uptime — Guaranteed SLA" | `exrp/index.html:596` |

Additional unsupported or implausible figures:

- `index.html:726` renders a metric labelled only **"Efficiency"** at a hardcoded **94%**
  (`animate('ring1', 'ringv1', 94, 314);`, `index.html:1040`). Efficiency of what, measured how, is
  never stated anywhere on the site. An undefined percentage under a heading that reads
  *"Live infrastructure / Running clean"* implies live telemetry that is not live — both ring values
  are literals in the source.
- `exrp/index.html:624` claims **"302g CO2 offset"**. 302 grams is roughly the carbon of a single
  short car trip. Presented next to "10 Trees planted" and "1.6M+ Total Transactions" it reads as a
  typo for kg or tonnes, and a sustainability claim that is wrong by three orders of magnitude does
  more damage than no claim, especially for a company whose differentiator *is* sustainability.
- `/exrp/` presents "4.8k+ EXRP Users" alongside "6 Instances Deployed" and "11.5k+ Invoices Issued"
  alongside "1.6M+ Total Transactions", under the kicker **"NUMBERS DON'T LIE"** and the heading
  *"Real metrics from across EXRP deployments."* 4,800 users across 6 instances is 800 users per SME
  deployment; the figures invite exactly the arithmetic that undermines them.
- `index.html:627` shows a stat block reading **"10+ / Years"** adjacent to "40+ Businesses served".
  The company was founded in 2021. `llms.txt` is precise about this — *"founders bring 10+ years of
  combined software experience"* — but the homepage stat block drops the qualifier, so the only
  available reading is company age, which is wrong.

**Fix:** pick one canonical number per claim and propagate it. Change `index.html:607` to
"8 countries". Reconcile 99% / 99.9% to whatever the SLA actually says. Either define the Efficiency
metric in visible copy ("94% average server utilisation efficiency across our hosting fleet, measured
monthly") or delete the ring. Re-check the CO2 figure and restate with units that match reality.
Relabel `index.html:627` to "10+ Years combined experience". Add an as-of date under the `/exrp/` stat
grid ("Figures as of October 2026, across all EXRP instances") — a date makes an unverifiable number
credible, and gives you a freshness signal you currently lack.

---

### No author byline attributable to a person on either blog post

**Severity: Medium**

Both posts credit the company, not a human: `blog/alfar-global-salesforce-to-exrp.html:35` sets
`"author": { "@type": "Organization", "name": "Exera Ltd", ... }`, and the visible byline is
*"By Exera Ltd · 30 October 2026"*. There is no author page, no link from a post to `team.html`, and
no bio block at the foot of either article.

This is the clearest Expertise gap on the site, and it is cheap to fix because the expertise already
exists one click away. The ERP guide is substantive advice about when to replace spreadsheets; that
advice is worth more coming from the co-founder who *"spent three years in retail while building IT
tools on the side"* than from a logo. Note for accuracy: visible dates are **not** missing — that part
of the brief does not hold.

**Fix:** attribute each post to Bilaal Abdel Hassan or Naailah Aadilah Gunglee. Change the JSON-LD
`author` to a `Person` with `"@id": "https://exera.mu/team.html#bilaal"`, which already resolves to
the `Person` node at `team.html:34`. Make the visible byline a link to `team.html`. Add a three-line
author bio box at the end of each post naming the role and the relevant experience.

---

### Team page omits every externally verifiable credential

**Severity: Medium**

`team.html` has strong narrative but no proof surface:

- The two `Person` nodes (`team.html:34`, `team.html:41`) have `name`, `jobTitle`, `worksFor`,
  `nationality`, `description` — and no `sameAs`, no `image`, no `alumniOf`, no `knowsAbout`.
- There is no LinkedIn link on the page. `grep -i "linkedin" team.html` returns nothing; the company
  LinkedIn (`linkedin.com/company/exera-ltd`) and GitHub (`github.com/Exera-Ltd`) appear only in
  `index.html:75`, `index.html:930`, `index.html:931`.
- There are no founder photographs. Both "photos" are initials in a div, explicitly hidden from
  assistive tech: `<div class="f-photo" aria-hidden="true">BA</div>` (`team.html:161`) and
  `...>NG</div>` (`team.html:174`).
- Claims with external referents are stated but never linked: *"As featured in Le Défi Économie,
  2025"*, *"Made in Moris Sustainability Champions"*, and on `/exrp/` *"Registered EBS solution
  provider"*. None links to the article, the cohort announcement, or an MRA register entry.

**Fix:** add real headshots (a page introducing two people with no faces reads as placeholder).
Add `sameAs` arrays with each founder's personal LinkedIn to both `Person` nodes and visible icon
links next to each bio. Add `knowsAbout` (e.g. `["ERP implementation", "Custom software
development", "MRA e-invoicing"]`). Link the Le Défi Économie mention to the article, and the
Made in Moris claim to the AMM certification listing.

---

### No certifications or trust page, so every proof claim is a dead end

**Severity: Medium**

The site makes four verifiable third-party claims — Made in Moris (SGS-verified, 80%+ local),
Sustainability Champions 2025, MRA registered EBS solution provider, DPO registered — and scatters
them across `index.html`, `exrp/index.html` ("TRUST & COMPLIANCE" block) and `privacy.html`. None has
a destination. A visitor who wants to check cannot, and there is no single URL that an AI answer
engine can cite for "is Exera certified".

**Fix:** create `/certifications.html` (target 600–800 words): one section per certification with
what it is, who issues it, what it required, when it was granted, the registration or certificate
number where one exists, and an outbound link to the issuing body. Link it from the footer of every
page and from the `/exrp/` compliance block. This is also the natural home for the DPO registration
number, which currently appears nowhere as a number.

---

### /contact.html is 73 words and carries no unique content

**Severity: Medium**

`raw/text/contact_html.txt` records 73 words, the thinnest page on the site. The entire body is a
one-line intro plus four labelled contact methods, and the only H1 is the generic *"Contact Exera"*.
The page has no form — `digest.txt:368` records `FORMS: []` for `/contact.html`, while the homepage
has a 4-field form (`digest.txt:90`). So the dedicated contact page offers strictly less than the
homepage contact section it duplicates.

Judged by page type this is the *least* severe thin-content case: contact pages are legitimately
short, and the page does carry NAP, `ContactPage` schema and `PostalAddress`. The problem is not word
count, it is that the page answers none of the questions a prospect actually has before making contact.

**Fix:** target 300–400 words by adding things only Exera can say — office hours (the homepage already
has `OpeningHoursSpecification` in schema at `index.html:58`, so the data exists and is simply not
rendered), expected response time stated as a commitment rather than *"we usually reply the same
day"*, what to include in a first message, what happens after you make contact (discovery visit →
scope → quote), and the free-consultation promise that `team.html` makes but this page does not.
Add the 4-field form from the homepage, and a short "Visiting us" paragraph with directions to
IconEbene plus an embedded map. Also lengthen the weak title (see below).

---

### /blog/ is 146 words with two posts, and the hub cannot rank or sustain the section

**Severity: Medium**

`raw/text/blog.txt` records 146 words across exactly two entries, both dated the same day
(*"30 Oct 2026"* for both). The two posts themselves — 656 and 603 words — are also well under the
1,500-word floor for an editorial post, though both are focused, complete pieces that answer their
question, so length is a coverage observation rather than a defect in itself.

For a listing page, 146 words is near-normal and the page type tolerates it. The real issue is
section viability: a two-post blog where both posts went live on the same date signals an abandoned
initiative, and the sitemap confirms nothing has been published since (`sitemap.xml` `lastmod`
`2026-10-30` for both posts).

**Fix:** two tracks. (1) On the hub, add a 150–200 word intro explaining who writes it and what gets
covered, and add category groupings (Case studies / ERP guides / Mauritian business) so the page has
structure to grow into. (2) Publishing cadence matters more than the hub: commit to one post a month.
The existing posts show the right instinct — specific, local, and useful — so this is a volume
problem, not a quality one.

---

### Meta descriptions over ~160 characters on four pages

**Severity: Low**

Measured lengths from `digest.txt`:

| Page | Len | Status |
|---|---|---|
| `/blog/alfar-global-salesforce-to-exrp.html` | **195** | Truncates; last sentence *"Here's the story."* will be cut |
| `/team.html` | **189** | Truncates |
| `/exrp/` | **177** | Truncates |
| `/` | **170** | Truncates; *"Get a free quote."* (the CTA) is what gets cut |
| `/blog/signs-your-business-needs-an-erp.html` | 165 | Borderline |
| `/privacy.html` | 152 | OK |
| `/blog/` | 148 | OK |
| `/contact.html` | 137 | OK |
| `/terms.html` | 83 | Short but adequate for the page type |

The pattern is consistent: the call to action sits at the end, which is precisely the part that gets
truncated. Rewrites, all under 158 characters:

- **`/`** (170 → 155): "Exera Ltd builds custom software, web and mobile apps, and the EXRP cloud ERP in Mauritius. Made in Moris certified, green-hosted. Get a free quote."
- **`/exrp/`** (177 → 157): "EXRP is a Mauritian cloud ERP for SMEs: unlimited invoices, products and transactions, fixed pricing, MRA e-invoicing compliant. Book a free demo."
- **`/team.html`** (189 → 152): "Exera was founded in 2021 by Bilaal Abdel Hassan and Naailah Aadilah Gunglee, blending technology, educational inclusion and ecology in Mauritius."
- **`/blog/alfar-global-salesforce-to-exrp.html`** (195 → 149): "A Mauritian cosmetics distributor replaced Salesforce with EXRP and cut software costs nearly in half. Read how the switch worked, and why."
- **`/terms.html`** (83 → 128): "Terms of Service for Exera Ltd (exera.mu), covering website use, custom software projects, and EXRP subscriptions and pricing."

No templating risk: all nine descriptions are individually written, none restates its own title, and
there is no shared closing CTA phrase across the set. Credit where due — bulk-generated metadata is
the usual failure at this site size, and this site does not have it.

---

### /contact.html title is 19 characters and wastes the slot

**Severity: Low**

`digest.txt:338` — `TITLE (19): 'Contact | Exera Ltd'`. The shortest title on the site, in a
~60-character budget, on a page targeting commercial-intent local queries. The Open Graph title on
the same page is already better: *"Contact Exera Ltd | Software Company in Mauritius"*
(`digest.txt:345`), so the right text exists in the file and just is not in the `<title>`.

**Fix:** `Contact Exera Ltd | Software Company in Ebene, Mauritius` (56 chars). Adds the locality,
the service noun, and matches the OG title.

Also worth trimming: `/team.html` at **73 characters** (`'Meet the Founders | Bilaal Abdel Hassan &
Naailah Aadilah Gunglee | Exera'`) will truncate mid-name. Suggested: `Meet the Founders of Exera |
Bilaal Abdel Hassan & Naailah Gunglee` (65). Titles on the remaining seven pages are 26–65
characters and well-formed.

---

### Keyword-less H1s on the two highest-value pages

**Severity: Medium**

| Page | H1 | Problem |
|---|---|---|
| `/` | *"Software that fits your growth perfectly."* | No "Mauritius", no "custom software development" |
| `/exrp/` | *"Meet EXRP, your hive of productivity."* | No "ERP", no "cloud", no "Mauritius" |
| `/contact.html` | *"Contact Exera"* | Generic |
| `/team.html` | *"Meet the founders."* | Generic (acceptable, names are in the body and title) |

The homepage and `/exrp/` H1s are good brand copy and I would not flatten them into keyword strings —
that trade is rarely worth it. But the page's single most prominent heading currently contains none of
the terms the page is about, and on both pages the H1 is also the LCP element (`digest.txt:81`,
`digest.txt:164`), so it is the first thing both users and crawlers resolve.

**Fix:** keep the voice, add the nouns. `/`: *"Software that fits your growth perfectly."* →
*"Custom software that fits your growth perfectly."* with the existing eyebrow line (*"Bespoke
software · Made in Moris · Green-hosted"*) expanded to name Mauritius. `/exrp/`: *"Meet EXRP, your
hive of productivity."* → keep, but the existing subtitle (*"A cloud-based ERP built by Exera to help
startups and SMEs run efficiently and scale fast"*) should be promoted to a visible tagline directly
under the H1 rather than sitting after the pronunciation gloss.

---

### "Why choose EXRP over the big names?" is an H3, demoting the site's best commercial content

**Severity: Medium**

`exrp/index.html:538` — `<h3>Why choose <span class="grad-text">EXRP</span> over the big names?</h3>`.
This H3 opens its own full section (kicker "LOCAL ADVANTAGE") and introduces the comparison grid
*"vs SAP · vs Oracle · vs Odoo · vs Salesforce · vs Dynamics"* plus the Alfar Global success quote.
It is the highest commercial-intent block on the site, and it is marked up as a subordinate of the
preceding H2 *"Built different, built better."* (`exrp/index.html:479`), which is about feature cards.

Related heading-hierarchy issues on the same page: `Our Vision` (`:517`), `Our Mission` (`:521`) and
`Our Values` (`:525`) are also H3s parented to that same feature-card H2 despite being an unrelated
content block.

**Fix:** promote line 538 to `<h2>Why choose EXRP over the big names?</h2>`. Wrap Vision/Mission/Values
in their own `<h2>` (e.g. "What we stand for"). This is also the content that should be spun out into
standalone comparison pages (see below).

---

### 20 testimonial H3s in the rendered DOM where there are 10 testimonials

**Severity: Low**

Confirmed real, and confirmed to be a JavaScript artefact rather than duplicated source. The source
contains each testimonial exactly once — `grep -n "Muhammad Siddick" index.html` returns one body
match (`index.html:835`) plus one JSON-LD review (`index.html:138`). The duplication is created at
runtime by `index.html:1053`:

```js
['mtrack', 'revA', 'revB'].forEach(id => { const t = document.getElementById(id); if (t) t.innerHTML += t.innerHTML; });
```

`revA` and `revB` are the two testimonial marquee tracks (`index.html:834`, `index.html:841`), each
holding five reviews. Doubling their `innerHTML` is the standard CSS-marquee seamless-loop trick, and
it is why `digest.txt:43-52` lists Muhammad Siddick, Abu's Tackle Shop, Oumayrah Polin,
Abdur-Raheem Hosany and BM Yasiirah twice in a row. The rendered heading outline therefore contains
20 H3s for 10 testimonials, and the rendered body text in `raw/text/home.txt` contains each of the
first five testimonial bodies verbatim twice.

**Does it matter?** Mildly, and less than it looks. This is a well-known pattern, the clones are
visually identical to the originals, and there is no cloaking or keyword gain. But the duplicated
nodes are headings and visible text, so (a) the accessibility tree announces ten phantom headings,
(b) the rendered-page heading outline is noise, and (c) text-extraction pipelines — including the
ones AI answer engines use — see each of five testimonials twice, which is exactly the "repetitive
structure" pattern the QRG flags, reached here by accident rather than by generation.

**Fix:** mark the clones as decorative instead of changing the animation. Replace line 1053 with a
clone that sets `aria-hidden="true"` on the duplicated container and downgrades the cloned `<h3>`
elements to `<p>` (or `<span>`), e.g. clone into a sibling wrapper div with `aria-hidden="true"` and
run `cloned.querySelectorAll('h3').forEach(h => { const p = document.createElement('p'); p.className
= 'rname'; p.textContent = h.textContent; h.replaceWith(p); })`. Cost is a few lines; the marquee
looks identical.

**Also:** `'mtrack'` in that same array matches no element — `grep -n "mtrack" index.html` returns only
line 1053. The `if (t)` guard makes it harmless dead code, presumably a renamed client-logo track.
Worth deleting, and worth checking whether the client-logo marquee was meant to loop and silently
does not.

---

### No pricing is stated anywhere, despite "fixed pricing" being the core promise

**Severity: High**

"Fixed pricing" is Exera's single most repeated differentiator. It appears in the `/exrp/` meta
description, as a feature card (*"Straightforward pricing with no hidden fees. Know exactly what
you'll pay every month and year. No surprises."*, `exrp/index.html:489`), in the Vision statement, in
the comparison grid as "Predictable costs", in both blog posts (*"Fair, predictable pricing: no
per-seat surprises or hidden fees"*), and in `terms.html` §4.

The only actual figures on the entire site are: a `Rs 1 Only!` badge on the Honey Maker (Invoicing)
module, and payment-processing costs (`Rs 0 Setup fee`, `Rs 0 Monthly fee`, `0.9% As low as`). No
module price, no plan price, no starting price, no range. The one place a price question is answered
is the FAQ schema, which is invisible (see the first finding): *"EXRP uses fixed, transparent pricing
with no hidden fees. Custom software is quoted per project after we understand your needs."*

Telling a visitor eleven times that your pricing is transparent and then not showing it is the one
genuine credibility contradiction on the site, and it is also why no AI assistant can answer
"how much does EXRP cost" with an Exera citation.

**Fix:** build `/exrp/pricing.html`. If per-client module bundling makes a full price list impossible,
publish the floor and the method: a starting price per module or per plan, what drives the number
(modules, users, migration scope), what is genuinely unlimited, and a worked example ("a retail shop
on Invoicing + Inventory + POS typically pays Rs X/month"). For custom software, publish a typical
project range and the quoting process. Add `Offer` schema with real `price`/`priceCurrency` —
`exrp/index.html` already carries a `SoftwareApplication` with an `Offer` node that can hold it. A
published range qualifies leads and costs less than the trust deficit.

---

### Six commercial-intent page types do not exist

**Severity: High**

The site has nine pages. Everything Exera sells is compressed into the homepage services block, where
five of six services get a heading and a single line of copy: *"Web Apps — Fast, modern & scalable."*
*"Mobile Apps — iOS & Android."* *"Integration — Make your tools talk."* *"Maintenance — Ongoing
support as you grow."* *"Consulting — Pick the right tech."* (`raw/text/home.txt`). Four to eight
words per service is not a page, and there is no URL to rank, link to, or cite for any of them.

Ranked by likely value:

1. **Pricing page** (`/exrp/pricing.html`) — highest value. Covered above. Highest-intent query class
   there is, the promise is already the brand's core claim, and the absence actively damages trust.
2. **Comparison pages** — `/exrp/vs-sage.html`, `/exrp/vs-odoo.html`, `/exrp/vs-quickbooks.html`.
   The content is already drafted: `exrp/index.html:538` runs a "vs SAP / Oracle / Odoo / Salesforce /
   Dynamics" grid with six comparison rows, and the Alfar Global case study *is* a Salesforce
   comparison with a real outcome. These are decision-stage queries, and Exera has something almost no
   competitor has — a named local customer who actually made the switch and gave a quotable number.
   Sage and Odoo first; both are well established in the Mauritian SME market. See the
   `seo-competitor-pages` sub-skill for the content standard these need to meet.
3. **Per-service pages** (6 pages, 800+ words each) — `/services/custom-software/`,
   `/services/web-applications/`, `/services/mobile-apps/`, `/services/integration/`,
   `/services/maintenance/`, `/services/consulting/`. This is the biggest structural gap by volume.
   Each needs process, deliverables, timelines, tech stack, a worked example from the existing client
   list, and an FAQ. Custom software and mobile apps first.
4. **Industry pages** — `/exrp/` already enumerates the audience: *"Retail Shops, Service Shops,
   Pharmacies, Optometrists, Doctors, SPAs, Food Processing SMEs"*, and the client list maps onto it
   (Kler Optics → optics, Patisserie du Nord → bakery, Mr Salami → food production, Optimum Line →
   freight). Three to four pages where a real client anchors the page: ERP for retail, for optics, for
   food production, for freight. Strong commercial intent and the proof already exists.
5. **A real `/mcp` endpoint page** — `/.well-known/mcp/server-card.json:10` advertises
   `"endpoint": "https://exera.mu/mcp"`. No `mcp` file or directory exists in the repository
   (`grep -rni "mcp"` outside the audit folder matches only that card, `_headers:14`, and the WebMCP
   block at `index.html:1074`). The site therefore publishes a discovery card pointing at a URL that
   does not resolve. Low traffic value, but it is a broken promise in a machine-readable file, which
   is worse than not making it: either build the endpoint or remove the `endpoint` key.
6. **Location pages** — lowest value here. Mauritius is small enough that national-level targeting on
   the homepage plus a strong `/contact.html` covers it. One well-built "software development company
   in Mauritius" landing experience beats several thin Ebene/Port Louis/Curepipe pages, which would
   risk being judged doorway pages. If pursued later, defer to the `seo-programmatic` sub-skill.

**Fix:** sequence as pricing → two comparison pages → custom software and mobile app service pages →
industry pages. Each new page should link back to `/exrp/` and to the relevant blog post, which also
repairs the thin internal link graph (`/blog/` currently links to only nine internal targets).

---

### AI citation readiness: answers are conversational rather than extractable

**Severity: Medium**

What is working: `llms.txt` is well built, with a `## Facts` block listing founding year, the eight
countries by name, certification detail and contact — this is close to ideal for machine extraction.
JSON-LD coverage is broad (five blocks on the homepage, `Organization`, `ProfessionalService`,
`Person` ×2, `WebSite`, `Service`/`OfferCatalog`, `FAQPage`, `SoftwareApplication` with
`AggregateRating` and `Review`). `index.md` gives a Markdown mirror of the homepage. Breadcrumbs on
six pages.

What blocks citation:

- **The nine best quotable answers are invisible** (first finding). This is the single largest lever.
- **Headings do not match question syntax.** *"Built different, built better."*, *"Powerful software
  that's easy on the planet."*, *"Meet EXRP, your hive of productivity."*, *"Built from zero."* are
  good brand headings and poor extraction anchors. By contrast the blog uses question-shaped headings
  well (*"4. You're about to deal with MRA e-invoicing by hand"*, *"What to look for in an ERP in
  Mauritius"*) — and the blog is consequently the most citable content on the site.
- **The best numeric claim is well attributed; most others are not.** *"cut costs nearly in half"* is
  properly sourced: it is a direct quote from Muhammad Siddick of Alfar Global Ltd, repeated in a
  `Review` node (`index.html:138`) and expanded into a full case study. That is the model. *"8+
  countries"*, *"40+ businesses"*, *"5.0 average client rating"*, *"80%+ local production"*, *"94%
  Efficiency"*, *"4.8k+ EXRP Users"* are stated flat, with no as-of date, no basis, and no source. The
  80%+ figure is the exception that nearly works — SGS and the AMM are named — but the certification
  is not linked.
- **Only one case study has numbers,** and even it has exactly one ("nearly half"). Nine other clients
  gave testimonials and none has an outcome figure attached.

**Fix:** (1) Render the FAQ. (2) Add a question-shaped `<h2>` to each major homepage section as a
sub-heading beneath the brand heading, so both audiences are served. (3) Attach an as-of date and a
basis to every statistic. (4) Convert two more testimonials into short case studies with at least one
number each — Abu's Tackle Shop (POS) and Kler Optics (built from scratch) are the obvious
candidates, both already gave enthusiastic on-record quotes. (5) Add `Offer` pricing to the EXRP
`SoftwareApplication` node once pricing is published.

---

### Last-mile draft scan: clean

**Severity: Info**

I scanned every `.html`, `.md`, `.txt`, `.json`, `.xml`, `.css` and `.js` file in the repository
(excluding `.git` and the audit folder) for invisible-character watermarks: U+200B/200C/200D zero-width
set, U+2060 word joiner, U+FEFF, U+00AD soft hyphen, U+200E/200F directional marks, U+2061–2064
invisible operators, U+180E, and U+00A0 non-breaking space.

**Zero matches.** The site also contains **no literal em dash (U+2014) or en dash (U+2013) anywhere** —
every dash in the copy is a hyphen or a comma, and `&nbsp;` is used as an HTML entity
(`index.html:607`) rather than a raw character. For a site of this size that is a deliberately clean
text layer.

The AI-phrasing scan (24 common tells: "in today's fast-paced", "digital landscape", "delve",
"seamless", "cutting-edge", "unlock the power", "leverage", "holistic", "comprehensive solution",
"tailored solutions", "that's where X comes in", "look no further", "it's important to note",
"moreover", "furthermore", and others) returned four matches across the whole site, and two of those
are inside quoted client testimonials and therefore not Exera's prose:

- `index.html:837` — *"robust automation"* — **client quote** (Oumayrah Polin, Kler Optics). Not a flag.
- `index.html:846` — *"has been a game changer"* — **client quote** (Naafeera Abdel Hassan). Not a flag.
- `exrp/index.html:517` — *"To revolutionise business operations in the cloud era ... so every business
  can thrive digitally"* — generic vision-statement register. Mild, and vision statements read this way
  whoever writes them.
- `exrp/index.html:759` — `<h2>Ready to elevate your business?</h2>` — stock CTA phrasing.

**Conclusion: I found no evidence that this content is AI-generated,** and the positive evidence runs
the other way. The founder bios contain specifics no model would invent (the childhood family PC, the
three years in retail, the neurodivergent-learning research, the CO₂ tracker origin story), the
"Built from zero" section gives a genuinely idiosyncratic etymology (*"'Xera' comes from zero"*, the
*".exe"* homage, the struck-through-infinity logo meaning *"nothing lasts forever"*), and the blog
posts contain lived detail (*"If you've ever argued with your own data about how much stock you really
have"*). Per the September 2025 QRG this is content demonstrating genuine first-hand experience,
and the generation method would be irrelevant even if it were assisted.

**Fix (optional polish):** reword `exrp/index.html:759` to something concrete — *"See EXRP on your own
numbers"* — and tighten the Vision statement at `:517` to name the actual outcome rather than
"thrive digitally". Neither is urgent.

---

## Priority order

| # | Finding | Severity | Effort |
|---|---|---|---|
| 1 | Render the nine FAQ answers as visible content | High | Low — text already written |
| 2 | Reconcile contradictory statistics (7 vs 8 countries, 99 vs 99.9%, 302g CO2, "10+ Years") | High | Low |
| 3 | Publish pricing | High | Medium — needs a business decision |
| 4 | Build per-service and comparison pages | High | High |
| 5 | Person-level author bylines on blog posts | Medium | Low |
| 6 | Promote "Why choose EXRP over the big names?" to H2 | Medium | Trivial |
| 7 | Add keywords to homepage and /exrp/ H1 or subtitle | Medium | Low |
| 8 | Founder photos, LinkedIn `sameAs`, credentials on /team.html | Medium | Low |
| 9 | Certifications page with outbound verification links | Medium | Medium |
| 10 | Expand /contact.html to 300–400 words, add the form | Medium | Low |
| 11 | Blog cadence and hub intro | Medium | Ongoing |
| 12 | Trim 4 over-length meta descriptions, rewrite contact title | Low | Trivial |
| 13 | `aria-hidden` on marquee clones; delete dead `mtrack` reference | Low | Trivial |
| 14 | Build or remove the advertised `/mcp` endpoint | Low | Varies |
