# Agent Readiness Audit: exera.mu (checked 2026-11-27)

Method: curl against the live site, source review of /home/user/exera-website, and the existing render data in exera.mu-audit/raw/render-all.json. The claude-seo fetchers and Lighthouse could not run here, so no Lighthouse fraction and no Agent-UX 0-100 score are reported. I did not render the page myself, so the browser-sandbox note does not apply.

## What works
- **llms.txt** is live (200, text/plain) with a summary, page list, services and contact details.
- **Markdown homepage** at /index.md returns 200 with `content-type: text/markdown`.
- **Content negotiation** works: `Accept: text/markdown` on `/` returns the same bytes as /index.md, and `Vary: Accept` is set.
- **HTML alternates** are declared in `<head>` (index.html:45-46) for the Markdown page and for llms.txt.
- **Server-rendered static site.** All content is in the initial HTML (about 101 KB). One h1, a sensible h2/h3 outline, `<html lang="en">`, and every `<img>` has an `alt`.
- **Landmarks:** `<nav id="nav">`, `<main id="main">` (line 583), 7 `<section id>` blocks and a `<footer>`.
- **Form labels:** all 4 contact-form fields have real `<label for>` elements (lines 896-904), the submit control is a real `<button type="submit">`, and the name field has `required`.
- **Interactive controls:** the menu toggle is a `<button>` with `aria-label` and `aria-expanded`, the scroll-to-top is a `<button aria-label>`, and the social and WhatsApp links have `aria-label`s. Decorative elements (cursor ring, aurora) are `aria-hidden`.
- **robots.txt** is open, has a sitemap, and carries `Content-Signal: search=yes, ai-input=yes, ai-train=no` (a Cloudflare proposal, not a ratified standard). The sitemap lists 9 URLs.
- **WebMCP is implemented in the page** and registration is correctly guarded (details below).
- **Server card** is valid JSON, served as application/json.
- **Custom 404** page has `noindex`.

## Access policy lines (from robots.txt)
- Training: signalled disallowed through `ai-train=no`. The Content-Signal line is advisory only and there are no per-agent Disallow rules, so nothing is technically enforced.
- Search: allowed (`search=yes`, `Allow: /`).
- User-triggered agents / AI input: allowed (`ai-input=yes`, `Allow: /`).
- I did not run a user-agent matrix test.

## Findings

### Server card advertises a remote MCP endpoint that returns 404
**Severity:** High (agent-facing correctness; no effect on human visitors)

Evidence:
```
$ curl -si https://exera.mu/mcp
HTTP/2 404  content-type: text/html   (body: the HTML 404 page)
```
`/.well-known/mcp/server-card.json` declares `"endpoint": "https://exera.mu/mcp"`, `"transport": "streamable-http"` and `"capabilities": {"tools": true}`. Its description says "A hosted remote MCP endpoint is advertised below."

What an agent experiences: it reads the card, trusts the endpoint, and sends an MCP `initialize` POST. It gets an HTML 404 instead of JSON-RPC. A well-behaved client marks the server broken. A naive one may retry or show an error to its user. Either way the two tools are unreachable through the card, although they do exist in the browser. The card makes one promise the site does not keep, and that erodes trust in the other agent signals. I could not validate the card's `$schema` URL from here, and the card format is a draft.

Fix, option A (recommended for a static site): remove `endpoint` and `transport`, and say plainly that the tools are in-browser only.
```json
{
  "name": "Exera Ltd",
  "description": "Discovery card for Exera Ltd. Tools are exposed in-browser via WebMCP (navigator.modelContext) on https://exera.mu/. No remote MCP endpoint is offered.",
  "documentation": "https://exera.mu/llms.txt"
}
```
The current closing sentence of the description is false today and must change. Keep the `tools` array only if you annotate each tool as browser-only, using whatever field the card format allows.

Fix, option B: implement the endpoint. A static Hostinger site cannot host it. It needs a small serverless function (Cloudflare Worker or similar) that speaks streamable-HTTP JSON-RPC (`initialize`, `tools/list`, `tools/call`). `get_exera_info` is trivial. `contact_exera` should return a wa.me link and must not claim to have contacted anyone. Route `/mcp` to the function and test it with an MCP inspector from a machine with internet access. This is real effort for a 9-page marketing site, with speculative payoff.

### WebMCP registration exists and is sound, with a few caveats
**Severity:** Low

Evidence (index.html:1074-1119):
- Guard: `var mc = navigator.modelContext; if (!mc || typeof mc.registerTool !== 'function') return;`, all inside try/catch. Browsers without WebMCP are unaffected. Correct.
- `contact_exera`: `inputSchema` is an object with `name`, `business`, `need`, `message` (all strings) and `required: ["name"]`. `execute` returns `{content:[{type:"text",...}]}`.
- `get_exera_info`: empty-properties object schema, returns static text.
- The form also carries declarative attributes (index.html:893): `toolname="contact_exera" tooldescription="..."`.

Card versus code:
- Tool names match exactly (`contact_exera`, `get_exera_info`).
- The card has no input schemas, so schemas cannot be compared. Descriptions are worded differently but mean the same.
- **Name collision risk:** `contact_exera` is registered imperatively and also declared on the form. Two registrations under one name may conflict or be rejected, depending on the implementation. Use one mechanism, or rename one.
- The declarative form has no `toolparamdescription` attributes and its inputs have no `name` attributes, so agents would get no useful parameter names from it. The imperative registration is the better one; drop `toolname` from the form.
- `contact_exera` calls `window.open` from an async tool call with no user gesture, so popup blockers will usually block it. The tool still returns the wa.me URL in its result text, so an agent can hand it to the user.
- WebMCP is a draft proposal with limited, early browser support. I did not read the vendor-matrix reference in this pass, so I give no check date; look it up before quoting status. Treat it as an opportunity, not a requirement.

### Malformed Link header (escaped quotes)
**Severity:** Medium

Evidence, on every response:
```
link: </llms.txt>; rel=\"llms-txt\", </index.md>; rel=\"alternate\"; type=\"text/markdown\"
```
The backslashes are literal. Under RFC 8288, parameter values are tokens or quoted-strings, and `\"` outside a quoted-string is not valid, so a strict parser will not recognise `llms-txt` or `alternate`. The header is effectively invisible to agents that use it. The `<link>` tags in `<head>` still work, so discovery is degraded, not lost. The `_headers` file has the correct unescaped form, but Hostinger/Apache reads .htaccess (another agent covers that fix). One valid form: `Header set Link '</llms.txt>; rel="llms-txt", </index.md>; rel="alternate"; type="text/markdown"'`.

RFC 8288 scoping point: an `alternate` link on every URL pointing at /index.md is only correct on the homepage. On /exrp/, /blog/ and the other pages it says the Markdown version of that page is the homepage. Scope it to `/`. Also, `llms-txt` is not an IANA-registered relation type; it is a convention that few clients read.

### Markdown delivery is faithful but covers only the homepage
**Severity:** Low (opportunity)

Evidence: /index.md was last modified 2026-10-30, index.html on 2026-11-24. The Markdown covers services, green servers, Made in Moris, EXRP, clients, stats and contact, and I found nothing contradicting the HTML. It omits the testimonials and the founders/story section, which looks deliberate and is acceptable. There is no build step keeping the two in sync, so re-check after copy edits.

Per-page alternates: `/exrp/index.md`, `/exrp.md`, `/contact.md` and `/blog.md` all return 404. Worth adding in this order: EXRP (the product page), then the two blog posts, then contact. Contact is largely redundant with llms.txt and index.md. If you add them, extend the .htaccess rewrite, which only matches `/` and `/index.html`, and add per-page `<link rel="alternate" type="text/markdown">` tags.

### Accessibility tree: mostly good, with specific gaps
**Severity:** Medium

- **Skip link** (index.html:561): `<a href="#main" style="position:absolute;left:-9999px;">`. It exists and targets `#main`, but has no `:focus` style, so a keyboard user focusing it stays off-screen (WCAG 2.4.1 weakness). Fix: move to CSS with `.skip:focus{left:8px;top:8px;z-index:9999}`.
- **Testimonials are a marquee, not a carousel.** CSS-animated infinite scroll (60s/72s, paused on hover only). No carousel roles, no pause button, no keyboard pause (WCAG 2.2.2). `prefers-reduced-motion` is handled (line 545). For agents the bigger issue is that JS clones the track (`t.innerHTML += t.innerHTML`, index.html:1053), so the rendered accessibility tree lists every review twice (the render's heading list shows each reviewer twice). Clones are not `aria-hidden`. Fix: mark the clones `aria-hidden="true"` and `inert`. Also, "★★★★★" is read as characters; add `aria-label="5 out of 5"`.
- **Form submission.** `<form id="leadForm">` has no `action` or `method`. The submit handler calls `preventDefault()`, builds a message from the four fields, and runs `open('https://wa.me/23059440110?text=...','_blank')`. Nothing goes to a server. Without JS the form would submit as a GET to the same URL and reload. An agent filling the form ends up on WhatsApp needing a human session. The email alternative (`#lf-email`) is an `href="#"` link with a click handler; give it a real `mailto:` href so it works without JS and is discoverable.
- **Field attributes:** the inputs have `id`s but no `name` and no `autocomplete`. Add both (for example `name="name" autocomplete="name"`, `autocomplete="organization"`).
- **Buttons vs divs:** my grep found no `div onclick` or fake-button patterns. Interactive elements are real `<a>` and `<button>` elements.
- **Map:** `<div id="amap">` is a lazy-loaded canvas with no text alternative. The country data exists elsewhere in the text, so add `role="img" aria-label="Map of countries served"`.
- Failed third-party requests in the render (metricool, amcharts) are sandbox artefacts, not site defects.

### No-JavaScript behaviour
**Severity:** Info

`curl -s https://exera.mu/` returns the full page (101,331 bytes), including testimonial text (grep finds "Salesforce"), headings and the form markup. All content is server-rendered. JS adds only the map, review duplication, the form handler, the menu toggle and WebMCP registration. An agent without JS would miss: the map visual (data is available elsewhere), the WebMCP tools, and working form submission.

CSS caveat: `.reveal` elements start at `opacity:0` and become visible only when an IntersectionObserver adds `.in` (index.html:498-510, 978). The hero is exempt (line 501). Without JS, everything below the hero is in the DOM but visually blank. That does not affect text-reading agents but does affect screenshot-based ones. One-line fix: `<noscript><style>.reveal{opacity:1;transform:none;filter:none}</style></noscript>`.

### Discovery files: what is worth adding
**Severity:** Info

- **/.well-known/security.txt (404):** worth adding. It is a published RFC (9116) with real consumers and takes five minutes: `Contact:` (the site's public contact address as a mailto), `Expires:` (a date within a year), `Preferred-Languages: en`, `Canonical: https://exera.mu/.well-known/security.txt`.
- **/favicon.ico (404):** worth adding. Browsers, crawlers and link-preview tools request it by default regardless of the `<link rel="icon">` tag, and the 404s clutter logs.
- **/ai-catalog.json (404):** skip for now. It is an early proposal and I cannot confirm any consumers. llms.txt, the sitemap and a corrected server card already cover discovery for a 9-page site. Revisit if a major agent vendor documents support (check the vendor matrix for the date).
- **Web Bot Auth and other `.well-known` documents:** not relevant to a read-only marketing site.
- **Per-agent robots rules:** `Content-Signal` is read by few crawlers. A real no-training policy would need explicit `User-agent` groups for training crawlers. That is a policy choice for the owner; I am not recommending it.

Actually does something today: llms.txt and Markdown negotiation (used by some agents and tools), the sitemap, semantic HTML and labels, and a correct Link header once fixed. Speculative: ai-catalog.json, WebMCP (draft), Content-Signal enforcement, and the card's `endpoint`.

### Lighthouse Agentic Browsing (concept only, no score)
**Severity:** Info

I cannot compute it: Lighthouse is not installed and cannot reach the site from here. Report any future result as `X/N` with the Lighthouse version and form factor, never as a percentage, and never assume N. I did not read the seo-agentic reference for the exact audit list, so the mapping below is provisional and based only on my measurements.

The concept: a fraction of agent-readiness audits that apply to the page, counting only applicable ones (some count only when a feature such as WebMCP is present). From what I measured, the site would likely:
- pass: server-rendered content, labelled form controls, real buttons and links, semantic landmarks, image alts;
- be at risk: anything checking for a keyboard-visible skip link, duplicated or non-hidden content in the tree (cloned reviews), and form fields without `name`/`autocomplete`;
- count WebMCP audits only if tooling detects `navigator.modelContext` tools, and the double `contact_exera` registration could be flagged.

## Priority summary
1. P1: fix or remove the dead `/mcp` endpoint in the server card.
2. P2: fix the malformed Link header and scope `alternate` to `/`.
3. P2: `aria-hidden`/`inert` on cloned reviews, visible skip-link focus style, resolve the `contact_exera` double registration.
4. P3: `.md` alternates for /exrp/ and blog posts, security.txt, favicon.ico, noscript reveal fallback, form `name`/`autocomplete`, real `mailto:` href.
5. P3: skip ai-catalog.json for now.
