### rules/08-speed-and-mobile.md
- Targets (field, mobile): LCP ≤2.5s, INP ≤200ms, CLS ≤0.1. Lighthouse mobile perf 90–100.
- Static HTML first; content readable by crawler without scripts. Script-dependent text = risk.
- Inline small critical CSS. Keep JS small, only on pages needing it. No big frameworks for simple pages.
- Fonts: system or few, preloaded, `font-display: swap`. Reserve space to prevent text jump.
- Images: set width/height, lazy load below fold, compress, WebP/AVIF. Never lazy load LCP image.
- Nothing moves after load (no late banners/ads/fonts shifting layout).
- No render-blocking third-party scripts, chat widgets, or slow trackers.
- CDN with caching + compression (Brotli/gzip). HTTP/2 or HTTP/3.
- Mobile first: design 360px width. Touch targets ≥44px. Input text ≥16px. No sideways scroll at 360px. Readable font without zoom. Main result/offer visible on first screen.
- No intrusive popups, full-screen interstitials, push prompts, fixed ads covering content.
- Accessibility basics: labels, contrast, focus, alt text, `aria-pressed` only on buttons.

### rules/11-build-quality.md
- Never lie: no setting shown but not applied; no stale result after reset/mode change/bad input; no unmeasured/unverified number. State plainly what page cannot measure.
- Test wrong paths: empty input, junk input, huge input, permission denied, offline, slow device, saved data blocked/corrupt.
- Device/browser API features (location, camera, mic, clipboard, storage, share) need clear message when missing/refused. No silent failures.
- Every link has real `href`. No duplicate HTML ids. Test Share, Copy, Print buttons on every page.
- Outside tester checks preview before launch. First site: outside testing found 19 real bugs after own tests passed.
- Write a script for any check done by hand twice (page check, SEO audit, link check, duplicate id check).
- One shared class name per job, chosen once, listed on parts page.
- Zero running cost where possible: static hosting, free tier, no paid API on page.