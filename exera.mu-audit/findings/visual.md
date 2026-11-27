# Visual & mobile QA

**Method.** Full-page and above-the-fold screenshots of all nine pages at desktop 1440x900 and iPhone 13 emulation, in headless Chromium. Screenshots are in `exera.mu-audit/screenshots/`. Horizontal-overflow and scroll-width checks were run on every page at both sizes.

## What works

- **No horizontal overflow on any page at 390 px.** `scrollWidth` equals `innerWidth` (390) on all nine mobile renders. Nothing is cut off sideways.
- **Desktop above-the-fold is strong.** The homepage hero states the offer ("Software that fits your growth perfectly"), explains the differentiator in one sentence ("We come on site..."), gives a primary and secondary CTA, and surrounds them with trust tiles: Made in Moris, green hosting, 10+/8+ stats, EXRP, and a rating card. A visitor knows what is sold and where within one screen.
- **The design is coherent and modern**, with real visual hierarchy and a consistent type system across all pages.
- **No broken images or failed same-origin requests** on any page. The only failed requests were two third-party scripts blocked by this sandbox.
- **A persistent WhatsApp floating button** is present on every page, which matches the stated "WhatsApp is the fastest way to reach us" strategy.

## Findings

### Mobile hero consumes the entire first screen, pushing all proof below the fold
**Severity: Medium**

On iPhone 13 (390x844), the above-the-fold area holds only the logo, hamburger, an eyebrow pill, the three-line H1, the intro paragraph, the primary CTA, and a clipped "See our work" button. Every trust element visible on desktop (Made in Moris, green hosting, the 10+/8+ stats, the 5.0 rating card, the client avatars) is below the fold, and the secondary CTA is cut by the viewport edge.

Evidence: `screenshots/home-mobile.png` against `screenshots/home-desktop.png`.

Mobile is where most Mauritian traffic will come from, and the hero currently spends the whole first screen on a headline. Reduce the mobile H1 size by roughly 20-25 %, tighten the paragraph, and lift one compact proof element (the star rating line or the Made in Moris badge) above the fold.

### The hero says "7 countries" while everything else says "8+ countries"
**Severity: Medium**

`index.html:607` renders "Loved by 40+ businesses across 7 countries" in the hero trust line. "8+ countries" appears at `index.html:11`, `:117`, `:815`, `:1113`, in `index.md:3`, `index.md:40` and in `llms.txt:3`, and the hero tile right beside it (`index.html:627`) reads "8+ Countries".

Two different numbers for the same claim sit roughly 20 px apart on the same screen. For a page whose credibility rests on verifiable claims, and which is explicitly written to be quoted by AI assistants, one of them is wrong. Pick the correct figure and make all seven places agree.

### "10+ Years" in the stats tile overstates a company founded in 2021
**Severity: Medium**

The hero tile (`index.html:627`) and the stats row read "10+ / Years" and "10+ / Years of experience". Elsewhere the same number is correctly qualified: "10+ years of combined experience" (`index.html:116`, `:1110`) and llms.txt says "founders bring 10+ years of combined software experience". Exera was founded in 2021, which the page itself states at `index.html:61` and `:117`.

Unqualified, "10+ Years of experience" reads as company age and is contradicted by the founding date on the same site. This is an E-E-A-T accuracy problem and the cheapest possible fix: change the tile label to "10+ Years combined experience" or switch to "Since 2021".

### Contact, terms and privacy pages drop the main navigation
**Severity: Low**

`contact.html` replaces the nav with a single "← Back to Exera" link; its only internal links are the homepage, `/#contact`, terms and privacy (confirmed in the crawl's link graph). `terms.html` and `privacy.html` behave the same. None of them link to `/exrp/` or `/blog/`.

These pages receive branded and navigational traffic. Dead-ending them wastes the link equity and gives a visitor who lands on Contact from a search no route to the product. Use the full site nav and footer on every page.

### Contact page has no map, no hours and no form
**Severity: Low**

`contact.html` shows four cards (WhatsApp, Email, Call, Office) and a CTA, and nothing else: 73 words total. There is no embedded map, no directions, no opening hours, and no form. Meanwhile the homepage's Organization schema declares `openingHoursSpecification` that appears on no visible page.

For a business with a real office that invites clients, add visible opening hours, a static map image or embedded map linking to the Google Business Profile, and directions.

### Decorative Made in Moris badge has an empty alt on /exrp/
**Severity: Low**

One `mim.png` instance on `/exrp/` has `alt=""`. If the badge is decorative beside adjacent text that already says "Made in Moris", an empty alt is correct. If it is the only expression of the certification at that spot, it needs real alt text. Check the surrounding markup and decide deliberately; right now the same image carries real alt text in two places and an empty one in a third, which suggests it was unintentional.
