# Local SEO findings: exera.mu (Exera Ltd)

Scope: on-site analysis only. The Google Business Profile, Google Maps, directories, review platforms and map-pack position could not be reached from this environment, so none of them are assessed. See "Checks you must run yourself".

Business type: hybrid (office in Ebene plus on-site visits plus remote clients abroad). Vertical: B2B software / professional services (no matching vertical in the restaurant/healthcare/legal/home-services/real-estate/automotive list).

Local SEO score: not computed. Four of six dimensions (GBP 25%, Reviews 20%, Citations 15%, Links/Authority 10%) depend on external data I could not see. An on-site-only reading: Local On-Page weak-to-moderate, Schema strong-but-inconsistent with visible content.

## What works
- Homepage JSON-LD `["Organization","ProfessionalService"]` with `@id` `https://exera.mu/#organization`, full PostalAddress (postalCode 72201, MU), GeoCoordinates, OpeningHoursSpecification, ContactPoint, sameAs (4 profiles), areaServed and knowsAbout (index.html:56-80).
- Title and H1-area targeting are explicitly local: "Software Development Company in Mauritius | Exera Ltd".
- Geo meta tags present (index.html:18-21: geo.region MU, geo.placename "Ebene, Mauritius", geo.position, ICBM). Harmless, but Google ignores them.
- Phone links are clean and consistent: every `tel:` is `tel:+23059440110` (index.html:887, contact.html:89, exrp/index.html:777) and every `wa.me` is `wa.me/23059440110` (E.164, no punctuation). Visible text is consistently "+230 5944 0110" on all pages that show it. No `59440110` variant found anywhere in the HTML.
- The visible phone number is crawlable text, not only schema.
- Mauritius-specific content exists: MRA e-invoicing (EXRP page title/meta, FAQ "registered EBS solution provider"), local payment methods on the EXRP page (MauCAS, MCB Juice, Blink, my.t money), Made in Moris and Sustainability Champion 2025.
- 16 named Mauritian client logos and written testimonials on the homepage.
- `/contact.html` is in the sitemap and linked from every footer.
- `llms.txt` and `index.md` also state the address.

## Findings

### Street address is not in the visible HTML of the homepage or any page except contact.html
**Severity:** High
**Evidence:** `grep Ebene` across all HTML. Visible-text hits: only `contact.html:95` (`<b>Office</b><span>IconEbene, Ebene, Mauritius</span>`). The live homepage body has 0 occurrences of "Ebene"; the only two occurrences in the served HTML are inside JSON-LD (line 69 address, line 117 FAQ answer). The homepage "Contact" section (index.html:~879-890) lists WhatsApp, email, call, but no office. Footers: index.html footer, team.html:217-229, blog/index.html:95-107, privacy.html and terms.html show only name/copyright and links; no address. The EXRP footer (exrp/index.html:770) shows email and phone only.
Per-page NAP in visible text:

| Page | Name | Address | Phone |
|---|---|---|---|
| / | footer "Exera Ltd" | none (schema/FAQ only) | yes (contact section) |
| /contact.html | yes | yes (plain text) | yes |
| /exrp/ | yes | none | yes (footer) |
| /team.html, /blog/*, /terms.html | name only | none | terms/privacy: phone in body; team/blog: none |

**Impact:** Google's guidance and local quality rater practice expect schema to match what users can see. A visible address is also the most basic "this is a real local business" signal and what Google compares against the GBP. Today the address exists only as machine-readable data on the main page.
**Fix:** Add a one-line NAP block to the shared footer of every page: "Exera Ltd, IconEbene, Ebene 72201, Mauritius, +230 5944 0110, info@exera.mu" (phone as a `tel:` link). Add an "Office" row to the homepage contact section. Use the exact same string everywhere, matching the GBP character for character (including "IconEbene" vs "Icon Ebene" and whether a floor/office/suite is included; the current `streetAddress` is only the building name, which is likely incomplete, see below).

### streetAddress is just a building name
**Severity:** Medium
**Evidence:** `"streetAddress": "IconEbene"` (index.html:69, contact.html:30). No street, floor, unit or road.
**Impact:** Weak address for GBP matching, directory citations and visitors. I cannot verify what Google or the Mauritius postal system lists for the building.
**Fix:** Use the full address as it appears on the GBP and company registration (floor/office number, road name if any, Ebene, postcode). Use one canonical version everywhere. Confirm postcode 72201 against the GBP/official source (not verified here).

### contact.html is thin: no hours, map, directions or service-area statement
**Severity:** High
**Evidence:** 73 words. Body: "Contact Exera ... WhatsApp ... Email ... Call ... Office IconEbene, Ebene, Mauritius ... Start your project". No iframe (digest: IFRAMES none on home; contact has no embed), no hours text, no directions, no parking/landmark text, no "Get directions" link.
**Impact:** This is the page a local searcher or Google evaluates for "Exera Ltd address / hours". The schema declares Mon-Fri 09:00-17:00 but a user can never see that; an unseen hours claim that disagrees with the GBP is a consistency risk.
**Fix:** Build out contact.html (target 250-400 words, not padding):
1. H1 "Contact Exera, Ebene, Mauritius"; address block marked up in the visible text.
2. Opening hours table (Mon-Fri 09:00-17:00 if correct; state "by appointment" if visits are by appointment) and "WhatsApp replies usually same day" (already claimed).
3. Embedded Google Map (or a "Get directions" link to the GBP's Maps URL via `https://www.google.com/maps/dir/?api=1&destination=...` using the GBP place) plus written directions: which Ebene building, nearest landmark, parking, which entrance. Note the Maps embed adds a third-party request; lazy-load it.
4. A short "Where we work" paragraph: Ebene office, on-site visits anywhere in Mauritius, remote delivery for clients abroad.
5. Contact form on the page itself (currently the form lives only on the homepage and just opens WhatsApp, index.html:~893-913).
6. Add the GBP URL to `sameAs` once it exists/confirmed, and `hasMap` pointing at the Maps URL.

### ProfessionalService is acceptable; a more specific type adds little
**Severity:** Low
**Evidence:** `"@type": ["Organization","ProfessionalService"]` (index.html:57).
**Impact:** schema.org has no dedicated "SoftwareCompany" LocalBusiness subtype. `ProfessionalService` (a LocalBusiness subtype) is a reasonable choice for a service firm with an office, so this is correct. Google does not need schema subtype to match the GBP category, but the GBP primary category is the number one local ranking factor and is the decision that matters (see checks below). `priceRange: "$$"` is a generic value; fine.
**Fix:** Keep as is. Optionally drop the redundant "Organization" co-type (ProfessionalService already inherits it). Keep a single entity with a stable `@id`. Make the plan for the GBP category: the likeliest candidates are "Software company" (primary) with "Computer consultant", "Web designer"/"Mobile app development company" secondary, but you must pick from the options Google actually offers you; I cannot see that list.

### Geo coordinates: plausible but only 4 decimals and unverified
**Severity:** Low
**Evidence:** `"latitude": -20.2419, "longitude": 57.4896` (index.html:70); same in `geo.position`/ICBM meta.
**Impact:** From general knowledge, Ebene Cybercity is in the central plateau near about -20.24, 57.49, so the point is plausibly in the right area, and 4 decimals is roughly 11 m, so adequate. I cannot confirm it sits on the IconEbene building, and I did not use any map service. Note that Ebene is in the Plaines Wilhems district (the `addressRegion` is consistent with that, as far as I know); you asserted "Ebene/Quatre Bornes" so check the town label against the GBP.
**Fix:** Open the GBP pin (or right-click the building in Google Maps), copy the coordinates to 5 decimals, and replace in schema and meta. The `geo.*`/ICBM meta tags can be removed with no ranking loss.

### areaServed lists 8 countries but the page content is Mauritius-first, and it is duplicated onto every Service
**Severity:** Medium
**Evidence:** `"areaServed": ["Mauritius","India","United States","France","Switzerland","Thailand","Turkey","China"]` on the Organization (index.html:78) and again in the Service block (index.html:~96). Plain strings rather than `Country` objects. Homepage H3 "Made in Mauritius, serving 8+ countries".
**Impact:** For a physical-office ProfessionalService, areaServed is a weak local signal and a long country list dilutes it. The 8-country claim is a legitimate credibility message but it is a different intent from "software company Ebene".
**The local vs international tension, concretely:**
- Local-intent queries ("software company Mauritius", "ERP Mauritius", "POS system Mauritius", "MRA e-invoicing software") are where the GBP, address and Mauritian trust signals pay off; the title/meta already target these. This should be the primary positioning because the product (EXRP with MRA e-invoicing, MauCAS/Juice/my.t money) is Mauritius-specific and the delivery model is "we come on site".
- The 8 countries are better framed as a trust/credibility line ("also delivered for clients in India, France, ..."), not as service-area targeting. No evidence on site shows named clients in those countries (the 16 logos appear Mauritian by name; I cannot verify the ones I do not recognise). If you cannot show them, keep the claim modest.
- Generic international "software development company" queries are a different competitive set; do not build location pages for 8 countries without real clients and content for each (doorway-page risk).
**Fix:** Set Organization `areaServed` to `{"@type":"Country","name":"Mauritius"}` first (or all Mauritius with `GeoCircle` around the office) and keep the other countries only if you can back each with a named project; otherwise move the list to prose. Keep the schema consistent with visible text. Do not add `serviceArea` fields for a business with a physical address that is not a pure SAB.

### Opening hours in schema are not visible anywhere
**Severity:** Medium
**Evidence:** `"opens":"09:00","closes":"17:00"` Mon-Fri (index.html:72); no hours on any visible page (grep for hours/Monday on html returns only that schema line and an unrelated chat mock-up "9:00 AM" in exrp).
**Impact:** Unverified-by-users data that may not match the GBP. Whichever source is wrong creates a NAP/hours inconsistency.
**Fix:** Confirm real hours, show them on contact.html and the footer, make GBP and schema identical. If visits are by appointment, say so and adjust the schema.

### No local landing pages for services; service-area/town pages are not justified
**Severity:** Medium (service pages) / Info (town pages)
**Evidence:** Sitemap has 9 URLs: /, /exrp/, /blog/, 2 posts, team, contact, terms, privacy. Services (web apps, mobile apps, integration, maintenance, consulting) are only H3 cards on the homepage.
**Impact:** Dedicated service pages are the top local organic factor in Whitespark's list the brief cites. Town pages (Port Louis, Curepipe, Quatre Bornes...) for a software company that works with clients anywhere on a 2,000 km2 island would be thin doorway pages: one office, no per-town premises, no per-town clients, so I recommend against them. A single, genuine "Mauritius" statement on contact and services pages is enough.
**Fix:** Create real pages: /custom-software-mauritius, /pos-system-mauritius, /erp-mauritius (the existing /exrp/ may serve ERP but is product-led), /mobile-app-development-mauritius, /web-application-development-mauritius. Each with unique content, pricing approach, a Mauritian client example and FAQ. Add them to the sitemap and header nav.

### Mauritius-specific content gaps (ranked by value)
**Severity:** High (1-2), Medium (3-4)
1. **MRA e-invoicing page/guide.** The only coverage is a feature mention on /exrp/ and one FAQ. Search demand for MRA e-invoicing/EBS compliance is a real local query set that international competitors do not serve. Write a proper guide: what the MRA e-invoicing/EBS requirement is, who it applies to, timelines, how EXRP complies, screenshots, link to the official MRA pages (verify the current rules before publishing; I could not check them). Mark the claim "registered EBS solution provider" with the registration reference or a link, as it is a strong, checkable local trust signal.
2. **Case studies.** Only one written case study (blog/alfar-global-salesforce-to-exrp.html, 656 words) against 16 named clients. Make 4-6 short case studies (problem, solution, measurable result, client quote, logo), starting with the best-known clients (Vallé Adventure Park, Patisserie du Nord, Abu's Tackle Shop, Kler Optics, Mr Salami). Get written client permission to name them. Local, named, verifiable case studies are what local B2B buyers and AI answers cite.
3. **Local payments/POS.** The EXRP page lists MauCAS, MCB Juice, Blink, my.t money in provider chips only. A text page "Accept MCB Juice, MauCAS and my.t money in your POS in Mauritius" captures long-tail local queries. State only integrations that are live.
4. **Made in Moris page.** Currently a section plus FAQ. A dedicated page explaining the label, the 80% local content criterion, SGS verification and the 2025 Sustainability Champion award, with the certificate image and a link to the programme, helps both users and local link-building.
5. Also consider a short page on pricing in MUR (the schema says `price "0" priceCurrency "MUR"`, which is also a schema accuracy issue for the schema specialist).

### Reviews: self-hosted testimonials do not earn local trust or rich results
**Severity:** High (strategy) / Info
**Evidence:** Homepage "Testimonials" marquee (index.html:~829-870) with first-and-last-name or business names; the SoftwareApplication JSON-LD declares `aggregateRating 5.0 / ratingCount 3` plus Reviews (index.html:~130-145). FAQ claims "5.0 average client rating" and "40+ businesses". Duplicated marquee tracks mean each testimonial appears twice in the DOM (digest shows the names twice).
**Impact:** Google's review-snippet policy does not permit self-serving reviews about the business's own entity; the schema specialist is covering that markup. For local trust, what matters is independent Google reviews on the GBP (and on a second platform), which feed the local pack, show stars in search and are what Whitespark ranks as a core factor. On-page quotes are still fine as social proof, but they do not earn local rankings.
**Fix:**
- Treat the 3 on-page reviews as marketing copy; do not present them as an aggregate rating in schema. (Defer to schema specialist.)
- Build real Google reviews: after each project go-live and at 30 days, send the client the GBP short review link (GBP dashboard > "Ask for reviews") by WhatsApp, the channel your clients already use. Template: "Hi [name], thank you for working with us on [project]. If you were happy with the result, a short Google review helps other Mauritian businesses find us: [link]. Mention what we built and your town if you like."
- Ask the clients you already show on the homepage first (16 named); aim for a steady cadence of 1-3 per month rather than a burst.
- Never offer discounts or gifts for reviews, never gate (only asking happy clients), never write them yourself or have staff post them; these violate Google's policies and risk suspension.
- Reply to every review within a few days, using the service and place naturally.
- Add a "Review us on Google" link in the footer and the post-project email, and later embed a real Google reviews widget (or a link) on the site.
- Record the review count and date of last review so velocity can be tracked.

### Client logos and Mauritian link/citation opportunities
**Severity:** Medium
**Evidence:** 16 client logos (clients/ directory: Vallé Adventure Park, Manjoo, Zariya Designer Wear, Abu's Tackle Shop, Al Ihsaan Foundation, Succexa, Home Classics, Alfar Global Ltd, Kler Optics, Freair, Mr Salami, Gentlemen Gala, Promoshop, Ummahpreneurs, Patisserie du Nord, Optimum Line). They are images with alt text but are not linked to client sites or pages (digest: only 4 external links on the homepage: wa.me x2, LinkedIn, GitHub). Image weight issue (logos oversized, no width/height) is a performance item for the performance specialist.
**Impact:** Each client is a potential local backlink and a relevance signal that I cannot check from here (I could not fetch their sites or see whether they already link to exera.mu).
**Fix (specific and practical):**
1. Ask each client to add "Website by Exera" / "Powered by EXRP" with a link in their footer (many already carry the Made in Moris-style "Powered by" pattern that your own footer uses; add a `?utm_source=` for tracking). For client sites you built, make this the default in new contracts.
2. Offer each client a joint case study or a short quote on their site/Facebook page linking to the case study on exera.mu.
3. Made in Moris: confirm that Exera is listed in the programme's directory/member list and that the listing links to exera.mu with correct NAP. Same for the SGS/certification body page if it lists certified companies, and any "Sustainability Champions 2025" announcement page (ask for a link rather than assuming one exists).
4. Mauritian business bodies to check and approach for a membership/directory listing (verify each one's current listing process; I have not confirmed any listing): Chamber of Commerce and Industry, Business Mauritius, the Mauritius Chamber of Commerce's directory, MCCI-type member directories; local ICT bodies such as the Mauritius ICT association (e.g. the national ICT trade body), the Economic Development Board's business directory, and Enterprise Mauritius where relevant. Names and eligibility must be checked by you.
5. Local press and blogs: a pitch about "Salesforce to EXRP saved ~50%" and the Sustainability Champion award to Mauritian business media (L'Express, Defimedia, Business Mag, Le Mauricien are the usual outlets; verify contacts).
6. Citations (Tier 1/2/local): see the checks section. Keep NAP identical.
7. LinkedIn company page and Facebook page are already in sameAs; confirm their NAP matches the site.

### Homepage contact flow is WhatsApp-only
**Severity:** Low
**Evidence:** The form "Send via WhatsApp" has no `action`/`method` (digest: FORMS action None) and only opens wa.me (index.html:~893-913).
**Impact:** Good for conversion locally, but visitors without WhatsApp, or international leads who prefer email/form, have a weaker path. Not a ranking factor.
**Fix:** Keep WhatsApp primary; add an email form handler on contact.html.

### Social profiles use bare domains without www and one is a custom handle
**Severity:** Info
**Evidence:** sameAs: facebook.com/exera.mu, instagram.com/exera.mu, linkedin.com/company/exera-ltd, github.com/Exera-Ltd.
**Impact:** Cannot verify these profiles exist or show matching NAP.
**Fix:** Included in the checks below.

### Domain/page structure for local
**Severity:** Info
**Evidence:** URLs use `.html` suffixes (`/contact.html`, `/team.html`), and `/contact` returns 404 on the live site (curl). Not a local ranking issue, but external citations that link to `/contact` would 404.
**Fix:** Pick one canonical contact URL for directories and the GBP website field (use `https://exera.mu/` as the GBP website, or `/contact.html` for the contact link), and add a redirect for `/contact`.

## Review health snapshot
Not assessable on-site. On the page: 3 testimonials with 5-star ratings in JSON-LD, 10+ testimonial cards in the marquee, "5.0 average client rating" and "40+ businesses" claims. No Google rating, count, velocity or response rate could be seen. No review widget on the site.

## Citation presence
Not assessed (no outbound access).

## Location page quality
N/A: single location, no location pages. Not recommended (see above).

## Top 10 prioritised actions
1. (Critical, off-site) Verify/claim the GBP, primary category, NAP and hours (checks 1-6 below).
2. (High) Add visible NAP (name, full address, phone) to every page footer and the homepage contact section.
3. (High) Rebuild /contact.html: hours, map, directions, address, form.
4. (High) Start a real Google review programme through WhatsApp to your named clients; reply to all reviews.
5. (High) Publish an MRA e-invoicing guide and a "registered EBS solution provider" proof.
6. (High) Write 4-6 case studies for the named Mauritian clients.
7. (Medium) Dedicated service pages (custom software, POS, ERP, mobile, web) with Mauritius framing.
8. (Medium) Align hours/address/geo (5 decimals, full street address) across schema, page and GBP; trim areaServed to what you can prove.
9. (Medium) Client footer backlinks, Made in Moris directory listing, Mauritian business body listings.
10. (Low) Dedicated Made in Moris page; remove redundant geo meta; fix /contact redirect.

## Limitations
No access to Google, Maps, GBP, any directory or review platform. Not assessed: GBP existence/ownership/category/completeness/posts/photos/Q&A, review count, rating and velocity, citation presence and NAP consistency off-site, local pack and organic rankings, competitor set, backlinks. Proximity (outside your control) is a major local ranking factor and cannot be measured here. Geo plausibility rests on general knowledge, not a map check. Client-country and certification claims were taken from the site text, not verified.

## Checks you must run yourself
1. Find the profile. Search Google for `Exera Ltd Ebene` and for `software company Ebene` while logged out and in a private window. Note whether a Knowledge Panel and a map-pack entry appear. Also open Google Maps, search "Exera Ltd" and note the pin location.
2. Confirm ownership. Sign in at business.google.com with the account that should own it. If the profile exists but is unclaimed or owned by someone else, request ownership; if none exists, create it with the exact address above. Check the verification status (verified or not).
3. Check the primary category (the top local ranking factor). In the GBP editor open "Edit profile > Business information > Business category". Write down the primary and secondary categories. Search for what top-ranking local competitors use (use the category display of competitor GBPs; a free tool such as the "GMB Everywhere"/"PlePer" Chrome extension shows categories). Pick the most specific accurate primary category (likely Software company); then add up to a few accurate secondaries. Wrong primary is the biggest negative factor.
4. Check NAP exactly. Copy the GBP name, address, phone and website, then compare character by character with: homepage JSON-LD, contact.html, footers, Facebook About, Instagram bio, LinkedIn company page, GitHub org profile and the Made in Moris listing. The name must be "Exera Ltd" (or identical everywhere), the address string identical, the phone `+230 5944 0110`, website `https://exera.mu/`. Record every difference in a sheet.
5. Check hours and service settings. Confirm the GBP hours equal the schema (Mon-Fri 09:00-17:00) and that the page will show the same. Decide: show the address (storefront) or hide it with a service area. For a hybrid with visitors at the office, show the address and add service areas (Mauritius) if offered.
6. Check the pin. In GBP, check the pin and copy the 5-decimal latitude/longitude from Maps (right-click the pin) and compare with -20.2419, 57.4896.
7. Check reviews. Record the total reviews, average rating, date of the latest review and how many have an owner reply. Check whether the testimonials on exera.mu (Muhammad Siddick, Abu's Tackle Shop, Oumayrah Polin, Abdur-Raheem Hosany, BM Yasiirah, Farhaan Ali Beegun and others) also exist as Google reviews. Create the review link (GBP > Get more reviews) and test it on a phone.
8. Check photos and posts. Count the photos (exterior, interior/team, logo, cover) and the date of the last post/update; add the team and office photos and publish posts at least monthly.
9. Check citations. Search for each of these and note listed/missing/incorrect: Bing Places, Apple Business Connect, Facebook page, LinkedIn page, Yelp (verify it is used in Mauritius), local Mauritian directories you find by searching "software company Mauritius directory", the Made in Moris directory, Chamber/ICT association member lists, and company registry listings. Search `"+230 5944 0110"` and `"Exera Ltd" Ebene` in quotes to find stray listings with old data. Tools such as BrightLocal, Whitespark or Moz Local can do a one-off scan.
10. Check the map-pack. From a device in Ebene and one in Port Louis search "software company Mauritius", "ERP Mauritius", "POS system Mauritius", "MRA e-invoicing software" and note whether Exera appears and where; repeat after changes. A grid tracker (Local Falcon, BrightLocal) shows the proximity effect.
11. Check Search Console and GBP Insights. In Search Console, filter queries containing "Mauritius", "Ebene", "MRA"; in GBP Performance, record calls, direction requests, website clicks and search terms.
12. Check the claimed credentials. Confirm the EBS registration number and the Made in Moris listing so the claims on the site can be shown with proof.
