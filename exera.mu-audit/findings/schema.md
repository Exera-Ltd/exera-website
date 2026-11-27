# Schema / Structured Data Audit: https://exera.mu

Date: 2026-11-27. Method: manual review of the 17 extracted JSON-LD blocks and the source HTML. **No external validator was reachable** (no Google Rich Results Test, no validator.schema.org). Every "valid" verdict below is my reading against Schema.org and Google's documented requirements. It is not a validator result. All 17 blocks parse as JSON (checked locally with Python `json`). Run the Rich Results Test after deploying fixes.

## Summary table

| URL | Block | Type | Verdict |
|---|---|---|---|
| / | home-0 | Organization + ProfessionalService | valid-with-warnings (hours not visible on page, `areaServed` as text, duplicate persons without @id) |
| / | home-1 | WebSite | valid-with-warnings (thin; no alternateName) |
| / | home-2 | Service + OfferCatalog | valid-with-warnings (no rich result exists; offers are name-only; no @id) |
| / | home-3 | FAQPage | policy-risk (no rich result; **Q&A not visible on page**) |
| / | home-4 | SoftwareApplication + AggregateRating + Review x2 | **policy-risk** (self-serving ratings; price 0; duplicate of /exrp/) |
| /exrp/ | exrp-0 | SoftwareApplication + AggregateRating + Review x2 | **policy-risk** (same issues, duplicate) |
| /exrp/ | exrp-1 | BreadcrumbList | valid |
| /blog/ | blog-0 | Blog + 2 BlogPosting | valid-with-warnings (nested posts lack image/dateModified; no Person author) |
| /blog/ | blog-1 | BreadcrumbList | valid |
| /blog/alfar-global-salesforce-to-exrp.html | -0 | BlogPosting (+ inline WebPage in mainEntityOfPage, about SoftwareApplication) | valid-with-warnings |
| same | -1 | BreadcrumbList | valid |
| /blog/signs-your-business-needs-an-erp.html | -0 | BlogPosting | valid-with-warnings |
| same | -1 | BreadcrumbList | valid |
| /team.html | -0 | AboutPage + 2 Person | valid-with-warnings |
| /team.html | -1 | BreadcrumbList | valid |
| /contact.html | -0 | ContactPage + Organization + PostalAddress | valid-with-warnings (duplicate Organization without @id) |
| /contact.html | -1 | BreadcrumbList | valid |
| /terms.html, /privacy.html | none | none | missing (Low) |

Corrections to the brief: posts have no standalone WebPage block (it is only the inline `mainEntityOfPage`). The brief says all FAQ rich results were retired in Aug 2023. The current position is that Google retired FAQ rich results for all sites on 2026-05-07 (the Aug 2023 step restricted them to gov/health sites).

## Global checks (block 1 of the brief)

- Syntax: all 17 blocks parse. `@context` is `"https://schema.org"` (https) everywhere. Pass.
- `@id` usage: defined only on home-0 (`https://exera.mu/#organization`), home-1 (`#website`), blog-0 (`/blog/#blog`) and the two Persons on team.html. Referenced via `{"@id": ...}` from: WebSite.publisher, Service.provider, SoftwareApplication.provider (home), Blog.publisher, BlogPosting.publisher (posts), AboutPage.about, Person.worksFor.
- Cross-page `@id` references do not resolve for consumers. On the posts, `publisher: {"@id": ".../#organization"}` points at a node defined only on the homepage. Google parses each page on its own, so the publisher is an empty reference there. Same for `team.html` (`about`, `worksFor`). Fix: on each page repeat a minimal inline `{"@type":"Organization","@id":"https://exera.mu/#organization","name":"Exera Ltd","url":"https://exera.mu/","logo":...}`.
- Orphan entities without `@id`: SoftwareApplication (x2), Service, ContactPage's Organization, the founder Persons on the homepage (the team.html Persons do have `@id`; the homepage ones only use `url` fragments).
- URL normalisation: Organization `url` is `https://exera.mu` (no slash) while `@id` and breadcrumb use `https://exera.mu/`. Pick one (use the trailing slash).
- URL style is mixed (`/exrp/` and `/blog/` directories vs `team.html`, `contact.html`, `*.html` posts). Consistent with canonicals, but keep the schema URLs identical to each page's `<link rel="canonical">`.
- `sameAs`/`logo`/`image`: home-0 has 4 sameAs profiles (Facebook, Instagram, LinkedIn, GitHub), `logo` (logo.webp, 1024x312 per the WebP header; WebP is a supported format, above the 112px minimum) and `image`. No Wikidata/Crunchbase/Google Business Profile URL. `logo` is a plain URL string, which is valid; `ImageObject` is preferable. The logo is not repeated on other pages (see cross-page note).

---

### 1. Self-serving AggregateRating and Review on SoftwareApplication (home-4 and exrp-0)
**Severity: High (policy / manual-action risk, not a parse error)**

Evidence (identical on `/` and `/exrp/`):
```json
"aggregateRating": {"@type":"AggregateRating","ratingValue":"5.0","bestRating":"5","ratingCount":"3"},
"review": [
 {"@type":"Review","author":{"@type":"Person","name":"Muhammad Siddick"},"reviewRating":{"@type":"Rating","ratingValue":"5","bestRating":"5"},"reviewBody":"We switched from Salesforce to EXRP ..."},
 {"@type":"Review","author":{"@type":"Organization","name":"The Beauty Hub"},"reviewRating":{"@type":"Rating","ratingValue":"5","bestRating":"5"},"reviewBody":"Implementing EXRP has greatly enhanced our operations ..."}]
```

Assessment per instance (4 Review items + 2 AggregateRating; each pair is the same data repeated on two URLs):
- **Self-serving: yes, all of it.** The vendor (Exera) hand-picks testimonials, hosts them on its own domain and marks them up as ratings of its own product (`provider` = Exera). Nothing on the page links to an independent source (Google Business Profile, Clutch, G2, Capterra, Trustpilot). Google's review-snippet guidelines explicitly bar self-serving reviews for LocalBusiness/Organization entities. The entity here is typed Organization/ProfessionalService on the same page (home), and the product is sold by the same entity. Google's general rules also require that ratings be sourced from users and reflect visible content, and that markup not mislead. Whether SoftwareApplication stars would be shown for a vendor-curated set is at Google's discretion. Treat it as ineligible.
- **Numbers are not consistent or verifiable.**
  - `ratingCount: 3` but only 2 `Review` objects are marked up, and 9 testimonials are shown visibly on the homepage (index.html ~lines 835-845). The count matches neither.
  - A perfect `5.0` over 3 ratings, while the page shows "5.0 rating / Real client reviews" and "Loved by 40+ businesses". The sample is tiny and uniform (all 5s), the typical pattern of curated testimonials.
  - Google's AggregateRating requires `ratingValue` plus `ratingCount` or `reviewCount`. They are present, but the values do not trace to a verifiable population.
  - `ratingValue` is a string `"5.0"`; numbers are preferred (`5`).
- **Individual Review quality:** both have `author` (name) and `reviewBody`, and `reviewRating`. **Neither has `datePublished`** (recommended by Google). One author is typed `Organization` (The Beauty Hub), which is acceptable for Google (name required) but weaker than a named person. `reviewBody` is an abridged excerpt of the visible text (Alfar's visible text continues "We can now build custom features..."), so the markup text does not exactly match what users see.
- **Scope mismatch:** several visible testimonials are about bespoke work (Kler Optics, Green Life Gardening) not EXRP. Only the two marked-up ones are EXRP-related, which is fine; do not add the others to the EXRP rating.
- **Risk:** a "Spammy structured data" manual action against the site. Effect: loss of all rich-result eligibility sitewide (including BreadcrumbList). It does not remove pages from the index or reduce organic rank directly. Note also that the Alfar Global quote is mirrored by an Exera-authored case study.
- **Interaction:** Google's software-app rich result requires `aggregateRating` or `review`, so this markup exists only to chase stars. That is exactly the pattern the policy targets.

**Action: remove `aggregateRating` and `review` from both blocks.** Keep the testimonials as visible HTML only. Only re-add rating markup if the numbers come from an independent platform, the rating and count are shown on the page, and the page names the source. Then use a real `reviewCount` and per-review `datePublished`.

### 2. Price 0 on a paid product (home-4, exrp-0)
**Severity: High**

```json
"offers": {"@type":"Offer","price":"0","priceCurrency":"MUR"}
```
The page copy says "Fixed pricing ... Know exactly what you'll pay every month and year" (exrp/index.html ~line 489), so EXRP is paid, but the markup declares it free (price 0). That is misleading structured data (Offer.price mismatches visible content). The only "Rs 0" on the page is the payments-module setup/monthly fee, and "Rs 1 Only!" is a single module promo, not the product price. No public price list exists on the site. `priceCurrency: MUR` is a valid ISO 4217 code.

Fix: drop `offers` until a real public price exists (price is only required for the Google software-app rich result, which this page is not eligible for anyway; see finding 1). If a public tariff is published, add an Offer with the real number, e.g. `"offers":{"@type":"Offer","price":"<real amount>","priceCurrency":"MUR","availability":"https://schema.org/InStock","url":"https://exera.mu/exrp/"}`. If there is a free tier, say so with a separate Offer named for that tier.

### 3. Same product marked up twice (home-4 vs exrp-0)
**Severity: Medium**

Same `name`, `url`, `offers`, `aggregateRating` and `review` on two URLs, with different `description` text and different `provider` shapes (inline Organization on /exrp/, `@id` ref on /). No `@id` on either. Not a hard conflict, but it duplicates the rating data (doubling the policy exposure) and gives two descriptions for one entity. Define EXRP once, on `/exrp/` (its canonical page), with `@id`. On the homepage reference it by `@id` only, or remove it.

Corrected `/exrp/` block (price omitted as no real public price exists; ratings removed):
```json
{
  "@context": "https://schema.org",
  "@type": "SoftwareApplication",
  "@id": "https://exera.mu/exrp/#software",
  "name": "EXRP",
  "alternateName": "EXRP Cloud ERP",
  "url": "https://exera.mu/exrp/",
  "applicationCategory": "BusinessApplication",
  "operatingSystem": "Web browser, iOS, Android",
  "description": "Cloud-based ERP for startups and SMEs with unlimited invoices, products and transactions. Fixed pricing, MRA E-Invoicing compliant, Made in Moris certified.",
  "provider": {"@type": "Organization", "@id": "https://exera.mu/#organization", "name": "Exera Ltd", "url": "https://exera.mu/"},
  "image": "https://exera.mu/og-image.png"
}
```
Homepage replacement for home-4: `{"@context":"https://schema.org","@id":"https://exera.mu/exrp/#software","@type":"SoftwareApplication","name":"EXRP","url":"https://exera.mu/exrp/"}`. `applicationCategory` BusinessApplication and a text `operatingSystem` are valid today; no problem found there.

### 4. FAQPage (home-3)
**Severity: Info (Medium for the content-mismatch)**

9 Question/Answer pairs, structurally valid (`mainEntity` of `Question` with `acceptedAnswer.text`).
- Worth now: **no Google SERP value.** Google retired FAQ rich results for all sites (7 May 2026, after the Aug 2023 gov/health restriction). Any AI/GEO benefit is unconfirmed.
- **Content mismatch:** `grep` finds the question text only inside the JSON-LD; I found no `<details>`/FAQ section in the visible homepage. Markup for content not visible to users violates Google's structured-data general guidelines, independent of the FAQ feature. It also repeats the "5.0 average client rating" claim.
- Inconsistency: answers say "8+ countries" (list of 7 named) while the visible page says "7 countries". Reconcile.
- Recommendation: **remove it**, or keep only if you add a visible FAQ section with the same text and accept there is no SERP benefit. If Q&A is genuine user-submitted, use QAPage; this is not.

### 5. Organization + ProfessionalService (home-0)
**Severity: Low-Medium**

Valid multi-typing (ProfessionalService is a LocalBusiness subtype, which makes `address` effectively required for local-business results). Present: name, url, logo, image, description, address, geo, telephone, email, priceRange, openingHoursSpecification, contactPoint, sameAs, areaServed, founder, foundingDate, award.
- Address: complete (street, locality, region, postalCode 72201, country MU). `streetAddress: "IconEbene"` is a building name only. Add the street/floor/block if known (not guessable from the site, so I have not invented one).
- Geo: `-20.2419, 57.4896` falls inside Ebene, roughly at the Ebene CyberCity cluster. Plausible and within a few hundred metres, but I could not check it against a map here; confirm against the Google Business Profile pin.
- `openingHoursSpecification` format is correct (HH:MM, dayOfWeek full names). **Hours (Mon-Fri 09:00-17:00) are not shown anywhere on contact.html or the homepage** in my search, so markup does not match visible content. Show the hours or remove them. The contact copy is WhatsApp "same day" based.
- Telephone `+230-5944-0110`: acceptable (Google accepts international format with separators). The visible page uses `+230 5944 0110`; consider `+230 5944 0110` for exact consistency. It is a mobile/WhatsApp number; fine for `contactPoint` `contactType: "sales"`.
- `priceRange: "$$"` is valid but of low meaning for bespoke B2B software; consider removing.
- `areaServed`: eight plain country strings (Mauritius, India, United States, France, Switzerland, Thailand, Turkey, China). Valid, but the form is ambiguous; use `Country` objects. It also claims customers served ("served clients in 8+") rather than where you operate. The visible page says 7 countries. Align the count. The same list is repeated in Service (home-2).
- No `@id` on the founders; point them to the team.html Person `@id`s (`https://exera.mu/team.html#bilaal` / `#naailah`) to unify the entities.
- Missing recommended (Organization): `legalName` ("Exera Ltd"), `numberOfEmployees` optional, `vatID`/`taxID` optional, identifiers (Mauritius business registration number, if public).
- Missing sameAs candidates: Google Business Profile, Clutch/Crunchbase/Wikidata if they exist.

Suggested edit snippet:
```json
"founder": [{"@id":"https://exera.mu/team.html#bilaal"},{"@id":"https://exera.mu/team.html#naailah"}],
"areaServed": [
  {"@type":"Country","name":"Mauritius"},{"@type":"Country","name":"India"},{"@type":"Country","name":"United States"},
  {"@type":"Country","name":"France"},{"@type":"Country","name":"Switzerland"},{"@type":"Country","name":"Thailand"},
  {"@type":"Country","name":"Turkey"},{"@type":"Country","name":"China"}],
"logo": {"@type":"ImageObject","url":"https://exera.mu/logo.webp","width":1024,"height":312}
```
Only keep `openingHoursSpecification` if hours are published on the page.

### 6. WebSite (home-1) and Service (home-2)
**Severity: Low / Info**

- WebSite: `name`, `url`, `inLanguage`, `publisher` are fine. Add `alternateName: "Exera"` for site-name consideration. Do not add a SearchAction (sitelinks search box was retired and the site has no search).
- Service: valid Schema.org. There is no Google rich result for Service. `hasOfferCatalog` items are name-only Offers with no price/URL, so they carry little information. The Service is one block for six services; each should ideally have its own URL (see opportunities). Add `@id`.

### 7. BlogPosting (post pages and blog index)
**Severity: Low-Medium**

Evidence: `"author":{"@type":"Organization","name":"Exera Ltd","url":"https://exera.mu"}`.
- **Author** is the Organization, not a Person. Valid for Google (Organization or Person, `name` required), but a named Person (e.g. Bilaal Abdel Hassan, who has a team.html entity) strengthens E-E-A-T and links the article to a real author page. The visible byline reads "By Exera Ltd", so changing the markup also means changing the byline.
- **Dates:** `datePublished` and `dateModified` both `2026-10-30`, ISO 8601 date-only (valid; Google recommends a timezone offset, e.g. `2026-10-30T09:00:00+04:00`). They match the visible "30 October 2026" and `article:published_time`. Pass. The blog index BlogPostings omit `dateModified` and `image`; not required.
- **Image:** `https://exera.mu/og-image.png` (1200x630) is the same generic image for every post and for the Organization. Valid, but Google recommends unique images and multiple aspect ratios (16:9, 4:3, 1:1). Use a per-post image.
- **Publisher:** only an `@id` reference to a node that is not on that page (see global checks); Google's Article docs do not require `publisher`, but when present it should resolve. No `publisher.logo`. Make it inline.
- Required for Article rich results: none strictly; recommended present: headline, image, datePublished, dateModified, author. Missing recommended: author `url` as a Person page, unique image(s).
- `mainEntityOfPage` inline WebPage with `@id` is valid. `about` SoftwareApplication has no `@id`; use `https://exera.mu/exrp/#software`.

Corrected publisher/author fragment for the posts:
```json
"author": {"@type":"Person","@id":"https://exera.mu/team.html#bilaal","name":"Bilaal Abdel Hassan","url":"https://exera.mu/team.html#bilaal"},
"publisher": {"@type":"Organization","@id":"https://exera.mu/#organization","name":"Exera Ltd","url":"https://exera.mu/",
  "logo":{"@type":"ImageObject","url":"https://exera.mu/logo.webp"}},
"about": {"@id":"https://exera.mu/exrp/#software"}
```
(Use the Person author only if the byline is changed to match and that person actually wrote it; otherwise keep the Organization.)

### 8. BreadcrumbList (exrp, blog, both posts, team, contact)
**Severity: Pass / Info**

All six are valid: `position` is sequential from 1, `name` and absolute `item` are present on every entry. Hierarchy is consistent with the real URLs (Home > Blog > Post; Home > EXRP; Home > Team; Home > Contact). Notes: the last item includes `item`, which is allowed. Breadcrumb names are shortened versions of the page title ("Alfar Global case study"), acceptable. Ensure on-page breadcrumb nav exists matching these (not checked here). Only structural gaps: terms.html and privacy.html have no breadcrumbs.

### 9. AboutPage / Person (team.html) and ContactPage (contact.html)
**Severity: Low**

- team.html: valid. Persons have `@id`, `name`, `jobTitle`, `worksFor`, `description`. Missing recommended: `url`, `image`, `sameAs` (e.g. LinkedIn). `nationality: "Mauritian"` is plain text; Schema.org expects a `Country`; use `{"@type":"Country","name":"Mauritius"}`. `worksFor` and `about` are cross-page `@id` refs that do not resolve (see global checks).
- contact.html: `ContactPage` with an inline `Organization` that has no `@id`, so it is a second, separate Organization from the homepage one (duplicate entity). Use `{"@id":"https://exera.mu/#organization"}` plus the inline minimal node as described above. Address/phone are consistent with home-0. `name` on the ContactPage is missing (recommended).

Corrected contact block:
```json
{
  "@context": "https://schema.org",
  "@type": "ContactPage",
  "@id": "https://exera.mu/contact.html#webpage",
  "url": "https://exera.mu/contact.html",
  "name": "Contact Exera Ltd",
  "mainEntity": {
    "@type": "Organization",
    "@id": "https://exera.mu/#organization",
    "name": "Exera Ltd",
    "url": "https://exera.mu/",
    "telephone": "+230-5944-0110",
    "email": "info@exera.mu"
  }
}
```

---

## Missing opportunities (ranked, only where the site has content)

1. **Remove/repair the risky markup first** (findings 1-4). Highest value; protects rich-result eligibility.
2. **Per-page Organization stub with `logo`** on every page that references the publisher (posts, team, contact). Makes Organization/publisher resolvable. Medium impact for entity clarity.
3. **WebPage markup on terms.html and privacy.html** (Low). They have no structured data. Add a simple `WebPage` with `name`, `url`, `isPartOf` (`WebSite` `@id`), `dateModified` (only if a real last-updated date is shown) and a BreadcrumbList. No rich result; consistency only.
```json
{"@context":"https://schema.org","@type":"WebPage","@id":"https://exera.mu/privacy.html#webpage","url":"https://exera.mu/privacy.html","name":"Privacy Policy | Exera Ltd","isPartOf":{"@type":"WebSite","@id":"https://exera.mu/#website","url":"https://exera.mu/","name":"Exera Ltd"},"publisher":{"@type":"Organization","@id":"https://exera.mu/#organization","name":"Exera Ltd"}}
```
(Same for terms.html with its own URL/name.)
4. **Service pages (Medium, conditional):** the six services have no individual URLs; add dedicated pages first, then a `Service` block per page with `provider` and `areaServed`. Do not add Service markup for pages that do not exist.
5. **Product/Offer with real pricing (conditional):** only if EXRP publishes a public price list. Without a published price, do not add it (see finding 2).
6. **Founder Person enrichment** (Low): `image`, `sameAs` LinkedIn on team.html.
7. **Not recommended / no content:** VideoObject (no video content found), Event (no events), HowTo (deprecated, never add), SpecialAnnouncement (deprecated), new FAQPage (no SERP benefit; see finding 4), LocalBusiness review/rating markup (self-serving).

## Notes on tooling

- No external validator was reachable; no Rich Results Test or validator.schema.org result is claimed.
- The bundled claude-seo fetchers were not used (per the environment note), so no browser sandbox status applies.
- Items I could not verify: geo accuracy against a map, whether on-page breadcrumb navigation exists, logo suitability beyond its pixel size.
