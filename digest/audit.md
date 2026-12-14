### rules/20-optimize-existing-site.md
- Use when owner points to existing site and says "optimize it". Do not rebuild. Find wrong, fix safe, list rest for approval.
- Steps:
  1. Read site: pages, URLs, titles, headings, text, links, sitemap, robots.txt, structured data, speed. Read code if available; else browser/fetch.
  2. Inventory one row per page: URL, main keyword, title, H1, word count, links in/out, indexed (if Search Console), clicks/impressions (if available). Save `research/audit/pages.csv`.
  3. Find real searches: Search Console queries positions 2–20 per page first if data exists; else run `rules/03` for lane and compare.
  4. Check each page vs `rules/07` and `rules/18`. Record every failure in `research/audit/problems.md`: page, rule, severity (blocks indexing / hurts ranking / polish), fix.
  5. Check site whole: crawl access (`rules/10`), speed/mobile (`rules/08`), duplicate/near-copy (`rules/05`), thin hub pages, missing internal links, fake/unchecked facts (`rules/06`, `rules/11`), host bot blocking.
  6. Find gaps: search needs with no page; pages competing for one need (merge, keep one URL, 301 other).
  7. Plan fixes in three lists:
     - Safe now: titles, descriptions, headings, internal links, alt text, canonical, sitemap, speed fixes, broken links, dates only where content really changed.
     - Needs approval: changing/merging URLs (with 301s), deleting pages, rewriting large text, new pages.
     - Never: anything on never list (`rules/16`).
  8. Do safe list. Test each change. Keep every changed file in version control.
  9. Write `research/audit/plan.md` with needs-approval list and new page wave plan (`templates/07-wave-plan.md`). Stop and wait for owner.
- Change rules:
  - Live URL never changes unless unavoidable. If must: 301 old→new, update every link, canonical, sitemap entry.
  - Change one kind of thing at a time; note date in `knowledge/FINDINGS-LOG.md`.
  - Do not touch pages already ranking well for main keyword unless check fails or real fact wrong.
  - After changes, run checks again; save before/after results.
- Deliverables: `research/audit/pages.csv`, `research/audit/problems.md`, `research/audit/plan.md`, short summary: what wrong, fixed, needs approval, expected effect (range only, never promise).
- Index status/early Search Console: `rules/22-index-checks-and-early-data.md`.
- Confidence marks: [Proven], [Consensus], [Our call].

### rules/07-on-page-rules.md
- Every page:
  1. Title: plain, main keyword near start, ≤60 chars incl site name. No stuffing.
  2. One H1 with main keyword. Lead 1–2 sentences naming other main wording naturally.
  3. Description: 70–160 chars, human-written, main keyword.
  4. URL: short, lowercase, hyphens, main keyword, never changes after launch. No dates, query strings, `.html`. Choose trailing slash or not once; canonical, sitemap, internal links use exactly that form.
  5. Canonical tag on every page, self, full final URL.
  6. Quick answer: 40–60 words answering search directly, near top.
  7. Core thing first: tool/answer/offer on first phone screen; no popup, sign-up, ad in front.
  8. H2s follow Google questions (PAA, related searches) for main keyword. ≥3 H2s. Questions section with real questions, short direct answers.
  9. Keyword placement: main keyword in URL, title, H1, description, lead/quick answer, one H2. Other wordings once each naturally: heading, sentence, label, question. No hidden text, keyword lists, keywords meta. Reword/drop if odd. Main keyword ≤ ~1 per 60 words.
  10. ≥3 natural internal links in and 3 out per page, plain-word anchor text. Link related pages where mentioned. Hubs link all children; children link back.
  11. Hub pages real: own title, text, "which one do you need?" guide, links to every child, questions. Thin hubs are a mistake.
  12. External links to official sources for facts.
  13. Real dates: "Last updated" only with real date; change only when content really changes. Sitemap `lastmod` same.
  14. JSON-LD valid, matches visible page: BreadcrumbList on inner pages, WebSite/Organization/Person on home, right type per page (Service, WebApplication, Article, Product, FAQPage if questions visible). Never fake ratings/addresses/business details. Does not raise rankings/AI citations by itself; FAQ rich results no longer shown.
  15. Open Graph and share image per page.
  16. Images: real alt text, width/height set, modern formats, no giant files.
  17. Missing pages return real 404, never 200 "not found".
  18. www/non-www, http/https: one version only; others 301 to it. Check each variant with `curl -I` before launch; 200 on any other variant is a bug. Cloudflare Workers/Pages do not add these redirects by default.
  19. Plain words. Short sentences. One idea per sentence. Name the thing, not "it"/"this". Numbers in tables.
- Confidence marks: [Proven], [Consensus], [Our call].

### rules/18-page-checklist.md
- New page checklist:
  - One search need. Not near-copy of another page of ours.
  - Main keyword and cluster from saved research. Live results page read.
  - Can state the X in one sentence.
  - Title ≤60 chars, one H1, description 70–160, clean permanent URL, canonical.
  - Quick answer 40–60 words near top. Core thing visible first phone screen.
  - H2s follow real questions. Questions section. ≥3 natural links in/out.
  - Every fact/number checked against source. Real dates.
  - JSON-LD valid and honest. Open Graph and share image.
  - Fast: LCP ≤2.5 s, INP ≤200 ms, CLS ≤0.1. 360 px no sideways scroll. Touch targets ≥44 px. Inputs ≥16 px.
  - Readable with scripts off. Wrong paths tested. No popups.
  - Favicon: one icon, same every page. Serve `/favicon.ico` (not 404) plus SVG and 48 px PNG linked in head. Check with `site:` search after launch.
  - In sitemap with same URL form. Hreflang pairs if bilingual.
- Confidence marks: [Proven], [Consensus], [Our call].

### rules/08-speed-and-mobile.md
- Targets (field, mobile): LCP ≤2.5 s, INP ≤200 ms, CLS ≤0.1. Aim Lighthouse mobile performance 90–100.
- Static HTML first. Content readable by crawler without scripts. Scripts-required text is a risk.
- Inline small critical CSS. Keep JS small, only where needed. No big frameworks for simple pages.
- Fonts: system or few, preloaded, `font-display: swap`. Reserve space to prevent jump.
- Images: width/height set, lazy load below fold, compress, WebP/AVIF. Never lazy load main (LCP) image.
- Nothing moves after load (no late banners/ads/fonts shifting layout).
- No render-blocking third-party scripts. No chat widgets/trackers slowing page.
- CDN with caching and compression (Brotli/gzip). HTTP/2 or HTTP/3.
- Mobile first: design 360 px. Touch targets ≥44 px. Input text ≥16 px. No sideways scroll at 360 px. Readable font without zoom. Main result/offer visible first screen.
- No intrusive popups, full-screen interstitials, push prompts, fixed ads covering content.
- Accessibility basics (labels, contrast, focus, alt text, `aria-pressed` only on buttons) raise Lighthouse scores and quality.
- Confidence marks: [Proven], [Consensus], [Our call].