### rules/07-on-page-rules.md
- Title: plain, main keyword near start, ≤60 chars incl. site name. No stuffing.
- One H1 with main keyword. Lead 1–2 sentences naming other main wording naturally.
- Description: 70–160 chars, human-written, main keyword.
- URL: short, lowercase, hyphens, main keyword, never changes after launch. No dates, query strings, `.html`. Pick trailing slash or not once; canonical, sitemap, internal links use exact form.
- Canonical tag on every page, self-pointing, full final URL.
- Quick answer: 40–60 words, answers search directly, near top.
- Core thing first: tool/answer/offer on first phone screen, no popup/sign-up/ad in front.
- H2s follow Google questions (PAA, related searches). ≥3 H2s. Questions section with real questions, short direct answers.
- Keyword placement: main keyword in URL, title, H1, description, lead or quick answer, one H2. Other wordings once each naturally: heading, sentence, label, or question. No hidden text, keyword lists, keywords meta tag. Reword/drop odd keywords. Main keyword ≤ once per 60 words.
- ≥3 natural internal links in and 3 out per page, plain-word link text. Link related pages where mentioned. Hubs link all children; children link hub.
- Hub pages real: own title, own text, "which one do you need?" guide, links to every child, questions. Thin hubs are a mistake.
- External links to official sources for facts.
- Real dates: "Last updated" only with real date; change only when content changes. Sitemap lastmod same.
- JSON-LD valid, matches visible page: BreadcrumbList on inner pages, WebSite or Organization/Person on home, right type per page (Service, WebApplication, Article, Product, FAQPage if questions visible). Never fake ratings/addresses/business details. Structured data doesn't raise rankings or AI citations by itself; FAQ rich results no longer shown.
- Open Graph and share image per page.
- Images: real alt text, width/height set, modern formats, no giant files.
- Missing pages return real 404, never 200 "not found".
- www/non-www, http/https: one version only; others 301 redirect. Check each variant with `curl -I` before launch; 200 on any other variant is a bug. Cloudflare Workers/Pages don't add these redirects by default.
- Plain words. Short sentences. One idea per sentence. Name the thing, not "it"/"this". Numbers in tables.
- Confidence marks: [Proven], [Consensus], [Our call].

### rules/18-page-checklist.md
- One search need. Not near-copy of another page.
- Main keyword and cluster from saved research. Live results page read.
- Can state the X in one sentence.
- Title ≤60 chars, one H1, description 70–160, clean permanent URL, canonical.
- Quick answer 40–60 words near top. Core thing visible on first phone screen.
- H2s follow real questions. Questions section. ≥3 natural links in and out.
- Every fact/number checked against source. Real dates.
- JSON-LD valid and honest. Open Graph and share image.
- Fast: LCP ≤2.5 s, INP ≤200 ms, CLS ≤0.1. 360 px no sideways scroll. Touch targets ≥44 px. Inputs ≥16 px.
- Readable with scripts off. Wrong paths tested. No popups.
- Favicon: one icon, same on every page. Serve `/favicon.ico` (not 404) plus SVG and 48 px PNG linked in head. Check with `site:` search after launch.
- In sitemap with same URL form. Hreflang pairs if bilingual.
- Confidence marks: [Proven], [Consensus], [Our call].

### rules/06-people-first-eeat.md
- Experience: real use, real examples, real numbers, screenshots, measured results, limits found by trying.
- Expertise: real author/business with real About page. Explain who and why they know. Never invent a person.
- Authoritativeness/trust: link official sources (government, standards bodies, manufacturers). Working contact details. Clear privacy/terms pages. Honest corrections.
- Check every number against published source. Wrong number worse than no page.
- Write for visitor, not search engine. Visitor should need no other search.
- Say plainly what you cannot do. Honest limits build trust, good X.
- No made-up reviews, stars, awards, case studies, client names. Real only with permission. If none, leave slot and say so.
- YMYL (money/health) needs stronger sources, stricter care. Avoid unless clearly low risk.
- Confidence marks: [Proven], [Consensus], [Our call].

### rules/05-near-copy-and-doorway.md
- Before planning page: "Does Google show same pages for both keywords?" If yes, one page.
- Compare main text only for near-copies (not header, footer, tiles, side links).
- Never many pages differing only by city, device, brand, wording.
- Never publish AI text unchecked. Every sentence true, page-specific, useful.
- Each page needs own X, own quick answer, own questions, own examples.
- If page can't pass near-copy test, stop and drop it. Stopped page is good result.
- Confidence marks: [Proven], [Consensus], [Our call].

### rules/17-claims-to-doubt.md
- "Tools are AI-proof": true on today's samples; Google adds widgets; check each keyword.
- Exact click loss from AI Overviews (35%, 58%, 61%): different studies/dates.
- "AI trusts Reddit most": no data shown.
- "Brand mentions are ranking factors": opinion; Google hasn't said so.
- Vendor data on citation lift: method not shown.
- "Zero-volume pages get thousands of views": experience, no numbers shown.
- Keyword tool volumes: directional only; headline volume >60x clickstream on some terms.
- Any single expert or video: every source sells something; use method, not product.
- Confidence marks: [Proven], [Consensus], [Our call].

### templates/page-brief.md
- URL (permanent):
- Page type:
- Main keyword:
- Also called (up to 3 real names):
- Same-page keywords (each once):
- Questions from PAA (become H2s or questions):
- Rival features to match:
- The X (one sentence):
- Facts/numbers to check, with source each:
- Quick answer (40–60 words):
- Title (≤60 chars with site name):
- Description (70–160 chars):
- Links in (≥3, from which pages, link text):
- Links out (≥3, incl. official sources):
- Wrong-path tests to run:
- Real date for "last updated":

### knowledge/evidence/03-on-page-technical.md
- Status key: P=PROVEN, B=BELIEVED, T=TESTING, D=DISPROVEN.
- P1: Main keyword in URL, title, H1, description, lead, one H2 | 07 | B | Consensus; built into 250+ pages; no outcome data | T5
- P2: Quick answer 40–60 words near top | 07 | B | Our design from snippet/AI behavior | T5
- P3: ≥3 natural links in/out per page | 07 | B | Common advice; checked by script only | T7
- P4: Hub pages real, not thin lists | 07 | B | Lesson from fixing thin hubs late; no outcome data | T7
- P5: Title ≤60 chars, description 70–160 | 07 | B | Google snippet length; not ranking factor | Rewrite tests via click gap (T8)
- P6: Meta keywords tag useless | 07, 16 | P | Google says never used it | None
- P7: Real lastmod/dates only | 07, 10 | P | Google ignores wrong lastmod; bumping is manipulation | None
- P8: Missing pages return real 404 | 07 | P | Google guidance | Check Search Console soft 404 report
- P9: One URL form, canonical, redirects www/http | 07, 10 | P | Google guidance | None
- P10: LCP 2.5 s, INP 200 ms, CLS 0.1 | 08 | P | web.dev thresholds | Field data once traffic exists
- P11: Static HTML works without scripts | 08 | B | Crawler safety; Lighthouse 96–100 on our sites | Check indexing speed (T10)
- P12: Pages noindex until launch, sitemap empty | 10 | B | Our design to avoid early indexing | None
- P13: Allow search/AI crawlers; check host bot settings | 10 | P | Bot challenge can merge pages; hosts can switch blocking on | Re-check every 3 months
- P14: llms.txt gives almost nothing | 10 | B | Gotch, Ahrefs commentary; no data | None
- P15: Include trust line and honest limits | 06 | B | E-E-A-T guidance; no outcome data | T5