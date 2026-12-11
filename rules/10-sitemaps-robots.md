# 10. Sitemaps, robots and crawling

- `sitemap.xml` lists only real, indexable, canonical URLs, in the same URL form as canonical and internal links. Real `lastmod` dates only.
- `robots.txt` allows crawling and points to the sitemap. Allow Googlebot, Bingbot, and the search and AI crawlers you want citations from (OAI-SearchBot, GPTBot, ClaudeBot, Google-Extended, PerplexityBot).
- **Check the CDN or host settings.** Some (for example Cloudflare) can turn on AI bot blocking, managed robots rules or bot challenges by themselves. A challenge shown to Googlebot can merge or drop pages. Check after launch, after any account move, and every 3 months.
- Use `noindex` on every page until launch, then remove it everywhere in one switch. Keep the sitemap empty until launch.
- IndexNow (Bing and others): put a key file on the site and ping on launch and after real changes.
- `llms.txt` is optional and gives almost nothing. Skip it or add it as a harmless extra.

---

---
Part of the SEO rules in this repo. Section numbers match file numbers in `rules/`. Confidence marks: [Proven], [Consensus], [Our call].
