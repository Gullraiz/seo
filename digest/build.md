### rules/11-build-quality.md
- Never lie: no setting shown but not applied; no stale result after reset/mode change/bad input; no number shown not measured or checked; state what page cannot measure.
- Test wrong paths: empty input, junk input, huge input, permission denied, offline, slow device, saved data blocked/corrupt.
- Device/browser API features (location, camera, microphone, clipboard, storage, share): clear message when missing/refused. No silent failures.
- Every link real `href`. No duplicate HTML ids. Test Share, Copy, Print buttons on every page.
- Outside tester checks preview before launch. First site: outside testing found 19 real bugs after own tests passed.
- Write a script for any check done by hand twice (page check, SEO audit, link check, duplicate id check).
- One shared class name per job, chosen once, listed on parts page.
- Zero running cost where possible: static hosting, free tier, no paid API on page.
- Confidence marks: [Proven], [Consensus], [Our call].

### rules/08-speed-and-mobile.md
- Targets (field data, mobile): LCP ≤2.5 s, INP ≤200 ms, CLS ≤0.1. Lighthouse mobile performance 90–100.
- Static HTML first. Content readable by crawler without scripts. Scripts-required text = risk.
- Inline small critical CSS. Small JS only on pages needing it. No big frameworks for simple pages.
- Fonts: system or few, preloaded, `font-display: swap`. Reserve space to prevent text jump.
- Images: width/height set, lazy load below fold, compress, WebP/AVIF. Never lazy load main (LCP) image.
- Nothing moves after load: no late banners/ads/fonts shifting layout.
- No render-blocking third-party scripts. No chat widgets/trackers slowing page.
- CDN with caching + compression (Brotli/gzip). HTTP/2 or HTTP/3.
- Mobile first: design 360 px width; touch targets ≥44 px; input text ≥16 px; no sideways scroll at 360 px; readable font without zoom; main result/offer visible on first screen.
- No intrusive popups, full-screen interstitials, push prompts, fixed ads covering content.
- Accessibility basics: labels, contrast, focus, alt text, `aria-pressed` only on buttons.
- Confidence marks: [Proven], [Consensus], [Our call].

### rules/10-sitemaps-robots.md
- `sitemap.xml`: only real, indexable, canonical URLs; same URL form as canonical and internal links; real `lastmod` only.
- `robots.txt`: allow crawling, point to sitemap. Allow Googlebot, Bingbot, OAI-SearchBot, GPTBot, ClaudeBot, Google-Extended, PerplexityBot.
- Check CDN/host settings (e.g., Cloudflare): AI bot blocking, managed robots rules, bot challenges can self-enable. Challenge to Googlebot can merge/drop pages. Check after launch, after account move, every 3 months.
- `noindex` on every page until launch; remove everywhere in one switch. Sitemap empty until launch.
- IndexNow: key file on site; ping on launch and after real changes.
- `llms.txt`: optional, almost nothing; skip or harmless extra.
- Confidence marks: [Proven], [Consensus], [Our call].

### rules/18-page-checklist.md
- One search need. Not near-copy of another page.
- Main keyword and cluster from saved research. Live results page read.
- State the X in one sentence.
- Title ≤60 chars, one H1, description 70–160, clean permanent URL, canonical.
- Quick answer 40–60 words near top. Core thing visible on first phone screen.
- H2s follow real questions. Questions section. ≥3 natural links in and out.
- Every fact/number checked against source. Real dates.
- JSON-LD valid and honest. Open Graph and share image.
- Fast: LCP ≤2.5 s, INP ≤200 ms, CLS ≤0.1. 360 px no sideways scroll. Touch targets ≥44 px. Inputs ≥16 px.
- Readable with scripts off. Wrong paths tested. No popups.
- Favicon: one icon, same on every page. Serve `/favicon.ico` (not 404) + SVG + 48 px PNG linked in head. Check with `site:` search after launch.
- In sitemap with same URL form. Hreflang pairs if bilingual.
- Confidence marks: [Proven], [Consensus], [Our call].