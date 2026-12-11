# 8. Page speed, Core Web Vitals and mobile

Targets (field data, mobile): **LCP 2.5 s or less, INP 200 ms or less, CLS 0.1 or less.** Aim for Lighthouse mobile performance 90 to 100.

- Static HTML first. The content must be readable by a crawler without running scripts. If a page needs scripts to show its text, it is a risk.
- Inline the small critical CSS. Keep JavaScript small and only on pages that need it. No big frameworks for simple pages.
- Fonts: system fonts or few, preloaded, with `font-display: swap`. Reserve space so text does not jump.
- Images: set width and height, lazy load below the fold, compress, use WebP or AVIF. Never lazy load the main (LCP) image.
- Nothing may move after load (no late banners, no late ads, no late fonts that shift layout).
- No render-blocking third-party scripts. No chat widgets or trackers that slow the page.
- Use a CDN with caching and compression (Brotli or gzip). HTTP/2 or HTTP/3.
- **Mobile first.** Design for 360 px width. Touch targets at least 44 px. Input text at least 16 px (so phones do not zoom). No sideways scroll at 360 px. Readable font size without zooming. The main result or offer is visible on the first screen.
- **No intrusive popups,** no full-screen interstitials, no push prompts, no fixed ads that cover content. These hurt users and rankings.
- Accessibility basics (labels, contrast, focus, alt text, `aria-pressed` only on buttons) also raise Lighthouse scores and quality.

---

---
Part of the SEO rules in this repo. Section numbers match file numbers in `rules/`. Confidence marks: [Proven], [Consensus], [Our call].
