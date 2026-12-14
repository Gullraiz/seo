### rules/12-launch-order.md
- Strict order, never submit untested site:
  1. Test everything: Chrome, Firefox, Safari, Edge (note untested); 360px widths no sideways scroll; Lighthouse/PageSpeed (LCP, INP, CLS, accessibility, SEO); link check; schema/hreflang validators; forms/contact deliver; pages readable without scripts; near-copy check; outside tester.
  2. Publish live only on owner "publish": remove `noindex`, fill sitemap.
  3. Google Search Console: add property (domain if possible), verify, submit `sitemap.xml`, request indexing key pages.
  4. Bing Webmaster Tools: use "Import from Google" (not manual DNS), submit sitemap, set up IndexNow.
  5. Contact email reaches owner (forward to main inbox).
  6. Leave site alone; check Search Console after 4–8 weeks.
- "Submit to search console" = Google AND Bing, both properties, both sitemaps.
- Moving live site to another host: see `rules/21-moving-site-between-hosts.md`.
- Confidence: [Proven], [Consensus], [Our call].

### rules/10-sitemaps-robots.md
- `sitemap.xml`: only real, indexable, canonical URLs; same URL form as canonical/internal links; real `lastmod` only.
- `robots.txt`: allow crawling, point to sitemap; allow Googlebot, Bingbot, OAI-SearchBot, GPTBot, ClaudeBot, Google-Extended, PerplexityBot.
- Check CDN/host settings (e.g., Cloudflare): AI bot blocking, managed robots rules, bot challenges can merge/drop pages; check after launch, after account move, every 3 months.
- `noindex` every page until launch; remove everywhere in one switch; sitemap empty until launch.
- IndexNow: key file on site; ping on launch and after real changes.
- `llms.txt`: optional, skip or harmless extra.
- Confidence: [Proven], [Consensus], [Our call].

### rules/22-index-checks-and-early-data.md
- Before claiming indexed/not indexed: check URL Inspection + `site:` search; report both + last crawl date; note disagreements. [SC1, proven]
- First weeks: Pages report may be wrong/behind; don't change site without the two checks. [SC2, believed]
- Don't rewrite titles under 4 weeks data or under ~50 impressions/page. [SC3, believed]
- Open example URLs of every "not indexed" reason before acting. Week 1–3 expected, no fix: www redirect, canonical alternate pages, "Crawled or Discovered, currently not indexed"; don't press Validate Fix. www/http row normal only after `curl -I` shows 301 for every variant (http, https, www, non-www). [SC8, believed]
- "Duplicate without user-selected canonical" on homepage or Google-selected canonical on another host: duplicate host live; add 301 redirects to chosen host, Request indexing + Validate Fix; canonical tag alone insufficient; Cloudflare Workers static assets/Pages don't redirect www/http by default. [SC9, believed]
- 404 for `/cdn-cgi/l/email-protection`: Cloudflare Email Obfuscation rewriting `mailto:`; harmless; fix with `<!--email_off-->` around body or disable feature. [SC10, believed]
- Inline scripts: never write slash-word or page path with bare query as one string literal (`'/12'`, `'/page?r='`); Google may list as 404/alternate URLs; split string or reword; scan before launch. [SC7, believed]
- Record unverifiable as "not verified"; never present guess as finding.
- Evidence: SC1–SC3, SC7–SC10 in `knowledge/evidence/07-search-console-index.md`; used by `rules/20-optimize-existing-site.md`.
- Confidence: [Proven], [Consensus], [Our call].