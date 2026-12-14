### rules/11-build-quality.md
- Never lie: no setting shown but not applied; no stale result after reset/mode change/bad input; no number shown not measured or checked against a source; state plainly what page cannot measure.
- Test wrong paths: empty input, junk input, huge input, permission denied, offline, slow device, saved data blocked/corrupt.
- Device/browser API features (location, camera, microphone, clipboard, storage, share): clear message when missing/refused; no silent failures.
- Every link has real `href`; no duplicate HTML ids; test Share, Copy, Print buttons on every page.
- Outside tester checks preview before launch; first site: 19 real bugs found after own tests passed.
- Write a script for any check done by hand twice (page check, SEO audit, link check, duplicate id check).
- One shared class name per job, chosen once, listed on a parts page.
- Zero running cost where possible: static hosting, free tier, no paid API on page.
- Confidence marks: [Proven], [Consensus], [Our call].

### rules/08-speed-and-mobile.md
- Targets (field data, mobile): LCP ≤2.5s, INP ≤200ms, CLS ≤0.1; Lighthouse mobile performance 90–100.
- Static HTML first; content readable by crawler without scripts; scripts-required text = risk.
- Inline small critical CSS; keep JS small, only on pages that need it; no big frameworks for simple pages.
- Fonts: system or few, preloaded, `font-display: swap`; reserve space to prevent text jump.
- Images: set width/height, lazy load below fold, compress, WebP/AVIF; never lazy load main (LCP) image.
- Nothing moves after load: no late banners/ads/fonts that shift layout.
- No render-blocking third-party scripts; no chat widgets/trackers that slow page.
- CDN with caching and compression (Brotli/gzip); HTTP/2 or HTTP/3.
- Mobile first: design 360px width; touch targets ≥44px; input text ≥16px; no sideways scroll at 360px; readable font without zoom; main result/offer visible on first screen.
- No intrusive popups, full-screen interstitials, push prompts, fixed ads covering content.
- Accessibility basics: labels, contrast, focus, alt text, `aria-pressed` only on buttons.
- Confidence marks: [Proven], [Consensus], [Our call].

### rules/10-sitemaps-robots.md
- `sitemap.xml`: only real, indexable, canonical URLs; same URL form as canonical and internal links; real `lastmod` dates only.
- `robots.txt`: allows crawling, points to sitemap; allow Googlebot, Bingbot, OAI-SearchBot, GPTBot, ClaudeBot, Google-Extended, PerplexityBot.
- Check CDN/host settings (e.g., Cloudflare): AI bot blocking, managed robots rules, bot challenges can self-enable; challenge to Googlebot can merge/drop pages; check after launch, after account move, every 3 months.
- `noindex` on every page until launch; remove everywhere in one switch; keep sitemap empty until launch.
- IndexNow: key file on site; ping on launch and after real changes.
- `llms.txt` optional, gives almost nothing; skip or harmless extra.
- Confidence marks: [Proven], [Consensus], [Our call].

### rules/18-page-checklist.md
- One search need; not near-copy of another page of ours.
- Main keyword and cluster from saved research; live results page read.
- Can state the X in one sentence.
- Title ≤60 chars; one H1; description 70–160; clean permanent URL; canonical.
- Quick answer 40–60 words near top; core thing visible on first phone screen.
- H2s follow real questions; questions section; ≥3 natural links in and out.
- Every fact/number checked against a source; real dates.
- JSON-LD valid and honest; Open Graph and share image.
- Fast: LCP ≤2.5s, INP ≤200ms, CLS ≤0.1; 360px no sideways scroll; touch targets ≥44px; inputs ≥16px.
- Readable with scripts off; wrong paths tested; no popups.
- Favicon: one icon, same on every page; serve `/favicon.ico` (not 404) plus SVG and 48px PNG linked in head; check with `site:` search after launch.
- In sitemap with same URL form; hreflang pairs if bilingual.
- Confidence marks: [Proven], [Consensus], [Our call].