### rules/13-after-launch.md
- Check at weeks 4, 8, 12, then monthly.
- Pages at positions 2–20: add real Search Console query wording to the ranking page.
- Click gap: impressions >500 and CTR <3% at positions 3–5, <2% at 6–10, <1.5% beyond. Rewrite title and description.
- Decay check every 3 months: clicks down 20%, or impressions steady while clicks fall. Often AI Overview or new Google widget.
- Read Search Console AI feature reports and Bing AI query topics.
- If <50% pages indexed by week 8, fix quality before adding pages.
- Add new pages from real queries, not new keyword pulls. Link new pages from existing ones.
- Update a page only for a real change, then update its date.
- Confidence marks: [Proven], [Consensus], [Our call].

### rules/22-index-checks-and-early-data.md
- Before stating index status, check URL Inspection and `site:` search. Report each result and last crawl date. If they disagree, say so. [SC1, proven as process rule]
- First weeks: Pages report may be wrong/behind. Do not change site based on it without the two checks. [SC2, believed]
- Do not rewrite titles with <4 weeks of data or <~50 impressions per page. [SC3, believed]
- Open example URLs of every "not indexed" reason before acting. Normal in weeks 1–3, no fix: www redirect, canonical alternate pages, "Crawled or Discovered, currently not indexed". Do not press Validate Fix for them. www/http row normal only after `curl -I` shows 301 for every variant (http, https, www, non-www). [SC8, believed]
- "Duplicate without user-selected canonical" on homepage, or URL Inspection showing Google-selected canonical on another host: duplicate host is live. Add 301 redirects to chosen host, then Request indexing and Validate Fix. Canonical tag alone does not fix. Cloudflare Workers static assets and Pages do not redirect www or http by default. [SC9, believed]
- 404 for `/cdn-cgi/l/email-protection` from Cloudflare Email Obfuscation rewriting `mailto:` links. Harmless. Fix with `<!--email_off-->` around page body or turn feature off. [SC10, believed]
- Inline scripts: never write slash-word or page path with bare query as one string literal (`'/12'`, `'/page?r='`). Google can list as 404 or alternate URLs. Split string or reword. Scan before launch. [SC7, believed]
- Record unverifiable items as "not verified". Never present a guess as a finding.
- Evidence rows: SC1–SC3, SC7–SC10 in `knowledge/evidence/07-search-console-index.md`. Used by `rules/20-optimize-existing-site.md`.

### knowledge/REVIEW-SEARCH-CONSOLE.md
- Run when owner says "review Search Console" (2–3 months after launch, then quarterly).
1. Ask for exports per site: Performance by query and page (last 28 days and last 3 months), Pages indexed report, AI feature report if present, Bing Webmaster Tools data.
2. Work through `knowledge/TESTS-TO-RUN.md` (files in `knowledge/tests/`) one test at a time. Put each answer in new file in `knowledge/findings/`.
3. For each page at positions 2–20, list real queries to add. For each click gap page, write new title and description.
4. Compare predictions vs results: chance of page one vs reality, planning volume vs impressions, expected visits vs clicks.
5. Update statuses in `knowledge/evidence/`. Move wrong rules to `RETIRED.md`.
6. Update numbers depending on results (hit rate goals, budget, tier assumptions).
7. Write one owner summary: what was right, wrong, what to change next site.

### knowledge/evidence/07-search-console-index.md
- Status key: P = PROVEN, B = BELIEVED, T = TESTING, D = DISPROVEN.
- SC1: Before stating index status, check URL Inspection and `site:` search, say what each returned. Where: 20, 22, learn/04. Status: P (process rule). Evidence: owner's standing rule after wrong guess 2026-12-12. Not a claim about Google. Next check: None.
- SC2: First weeks Pages report can list "crawled, currently not indexed" or 0 indexed while URL Inspection and `site:` show in Google. Where: 20, 22. Status: B. Evidence: 3 sites 2026-12-12 (4, 61, 45 pages listed). 2026-12-14: 2 more sites, 5 pages "crawled, currently not indexed" all showed "URL is on Google". Unknown which view right. Next check: weeks 4 and 8 — does report catch up?
- SC3: Do not rewrite titles from <~4 weeks data or <~50 impressions/page. Where: 20, 22. Status: B. Evidence: 14, 12, 0 clicks in 4 days. Common practice, no own outcome data. Next check: test one title change at week 4 on page with 50+ impressions and <2% CTR (T14).
- SC4: New pages with exact question as title ("what X am I in") reach positions 4–14 within days. Where: 19. Status: B. Evidence: one site, ~6 pages, 4 days. Positions may move. Next check: week 8.
- SC5: Very competitive head terms sit at positions 40–80 on new domain for weeks. Where: 19. Status: B. Evidence: three sites, 4 days. Next check: week 12.
- SC6: First clicks on new site come from long-tail, same-page keywords. Where: 19. Status: B. Evidence: most first clicks from long specific queries, 3 sites, 4 days. Next check: week 8.
- SC7: Google reads path-like text inside inline scripts (`'/12'`, `'/div'`, `'/page?x='`) as crawl candidates, lists as 404 or "alternate page" URLs. Where: 19, 22. Status: B. Evidence: one incident, 3 sites, every example URL matched code string. Google has not said this. Next check: after fix, see if URLs stop appearing in new emails.
- SC8: Weeks 1–3 normal, no fix: www redirect, canonical alternates, "Crawled or Discovered, currently not indexed". Where: 22. Status: B. Evidence: 3 sites, one week. Do not press Validate Fix. 2026-12-14 change: only after `curl -I` shows 301 for each host variant (see SC9). Next check: week 4.
- SC9: Duplicate host returning 200 (www or http) can win as Google-selected canonical over declared canonical. Fix with 301s, not tag alone. Where: 07, 22. Status: B. Evidence: 1 site, URL Inspection 2026-12-14, all 4 variants returned 200. Google guidance says redirect duplicate hosts (see P9). Next check: after 301 fix, URL Inspection should show apex as Google-selected canonical in 2–4 weeks.
- SC10: `/cdn-cgi/l/email-protection` 404 rows from Cloudflare Email Obfuscation, harmless. Where: 22. Status: B. Evidence: 1 site, 2026-12-14. Path is Cloudflare obfuscation endpoint. Next check: row should clear after validation.