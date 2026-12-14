### rules/08-speed-and-mobile.md
- Targets (field, mobile): LCP ≤2.5s, INP ≤200ms, CLS ≤0.1. Lighthouse mobile perf 90–100.
- Static HTML first; content readable without scripts. Script-dependent text = risk.
- Inline small critical CSS. Small JS, only where needed. No big frameworks for simple pages.
- Fonts: system or few, preloaded, `font-display: swap`. Reserve space.
- Images: width/height set, lazy-load below fold, compress, WebP/AVIF. Never lazy-load LCP image.
- Nothing moves after load (no late banners/ads/fonts).
- No render-blocking third-party scripts, chat widgets, or slow trackers.
- CDN with caching + compression (Brotli/gzip). HTTP/2 or HTTP/3.
- Mobile first: 360px design, touch targets ≥44px, input text ≥16px, no sideways scroll at 360px, readable font without zoom, main result/offer above fold.
- No intrusive popups, full-screen interstitials, push prompts, fixed ads covering content.
- Accessibility basics: labels, contrast, focus, alt text, `aria-pressed` only on buttons.

### rules/11-build-quality.md
- Never lie: no shown-but-unapplied setting, no stale result after reset/mode change/bad input, no unmeasured/unverified number. State what page cannot measure.
- Test wrong paths: empty/junk/huge input, permission denied, offline, slow device, blocked/corrupt saved data.
- Device/browser API features (location, camera, mic, clipboard, storage, share): clear message when missing/refused. No silent failures.
- Every link has real `href`. No duplicate HTML ids. Test Share/Copy/Print on every page.
- Outside tester checks preview before launch. (First site: 19 real bugs found after own tests passed.)
- Script any check done by hand twice (page check, SEO audit, link check, duplicate id check).
- One shared class name per job, chosen once, listed on parts page.
- Zero running cost where possible: static hosting, free tier, no paid API on page.