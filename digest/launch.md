### rules/12-launch-order.md
- Order strict: 1 test everything → 2 publish live only on owner "publish" → 3 GSC → 4 Bing → 5 contact email → 6 leave alone.
- Test: Chrome, Firefox, Safari, Edge (state untested); 360px no sideways scroll; Lighthouse/PageSpeed (LCP, INP, CLS, accessibility, SEO); link check; schema/hreflang validators; forms/contact deliver; readable without scripts; near-copy check; outside tester.
- Publish: remove noindex, fill sitemap.
- GSC: add domain property if possible, verify, submit sitemap.xml, request indexing key pages.
- Bing: use "Import from Google" only, submit sitemap, set up IndexNow.
- Contact email must reach owner.
- Leave site alone; check Search Console after 4–8 weeks.
- "Submit to search console" = Google AND Bing, both properties, both sitemaps.
- Moving hosts: see rules/21-moving-site-between-hosts.md.
- Confidence: [Proven], [Consensus], [Our call].

### rules/10-sitemaps-robots.md
- sitemap.xml: only real, indexable, canonical URLs; same URL form as canonical/internal links; real lastmod only.
- robots.txt: allow crawling, point to sitemap; allow Googlebot, Bingbot, OAI-SearchBot, GPTBot, ClaudeBot, Google-Extended, PerplexityBot.
- Check CDN/host settings (e.g., Cloudflare) for AI bot blocking, managed robots rules, bot challenges; check after launch, after account move, every 3 months.
- noindex every page until launch; remove everywhere in one switch; sitemap empty until launch.
- IndexNow: key file on site; ping on launch and after real changes.
- llms.txt optional, skip or harmless extra.
- Confidence: [Proven], [Consensus], [Our call].

### rules/22-index-checks-and-early-data.md
- Before claiming indexed/not indexed: check URL Inspection + site: search; report both + last crawl date; state disagreement. [SC1, proven]
- First weeks Pages report may be wrong/behind; no changes without the two checks. [SC2, believed]
- No title rewrites under 4 weeks data or under ~50 impressions/page. [SC3, believed]
- Open example URLs of every "not indexed" reason before acting. Week 1–3 expected, no fix: www redirect, canonical alternate pages, "Crawled or Discovered, currently not indexed"; do not press Validate Fix. [SC8, believed]
- Inline scripts: never write slash-word or page path with bare query as one string literal (`'/12'`, `'/page?r='`); split or reword; scan before launch. [SC7, believed]
- Record unverifiable as "not verified"; never present guess as finding.
- Evidence rows: SC1–SC3, SC7, SC8 in knowledge/evidence/07-search-console-index.md; used by rules/20-optimize-existing-site.md.
- Confidence: [Proven], [Consensus], [Our call].