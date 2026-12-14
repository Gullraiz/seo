### rules/13-after-launch.md
- Check at weeks 4, 8, 12, then monthly.
- Pages at positions 2–20: add real Search Console query wording to the ranking page.
- Click gap: impressions >500 and CTR <3% at positions 3–5, <2% at 6–10, <1.5% beyond → rewrite title and description.
- Decay check every 3 months: clicks down 20%, or impressions steady while clicks fall.
- Read Search Console AI feature reports and Bing AI query topics.
- If <50% pages indexed by week 8, fix quality before adding pages.
- Add new pages from real queries only, not new keyword pulls. Link new pages from existing ones.
- Update a page only for a real change, then update its date.
- Confidence marks: [Proven], [Consensus], [Our call].

### rules/22-index-checks-and-early-data.md
- Before stating index status, check URL Inspection and `site:` search. Report each result and last crawl date. If they disagree, say so. [SC1, proven as process rule]
- First weeks: Pages report may be wrong/behind. Do not change site based on it without the two checks. [SC2, believed]
- Do not rewrite titles with <4 weeks of data or <~50 impressions per page. [SC3, believed]
- Open example URLs of every "not indexed" reason before acting. Expected weeks 1–3, no fix: www redirect, canonical alternate pages, "Crawled or Discovered, currently not indexed". Do not press Validate Fix for them. [SC8, believed]
- Inline scripts: never write slash-word or page path with bare query as one string literal (`'/12'`, `'/page?r='`). Split string or reword. Scan before launch. [SC7, believed]
- Record unverifiable items as "not verified". Never present a guess as a finding.
- Evidence rows: SC1–SC3, SC7, SC8 in `knowledge/evidence/07-search-console-index.md`. Used by `rules/20-optimize-existing-site.md`.

### knowledge/REVIEW-SEARCH-CONSOLE.md
- Run at 2–3 months post-launch, then quarterly.
1. Ask for exports per site: Performance by query and page (last 28 days and last 3 months), Pages indexed report, AI feature report if present, Bing Webmaster Tools data.
2. Work through `knowledge/TESTS-TO-RUN.md` (`knowledge/tests/`) one test at a time. Put each answer in a new file in `knowledge/findings/`.
3. For each page at positions 2–20, list real queries to add. For each click-gap page, write new title and description.
4. Compare predictions vs results: page-one chance vs reality, planning volume vs impressions, expected visits vs clicks.
5. Update statuses in `knowledge/evidence/`. Move wrong rules to `RETIRED.md`.
6. Update result-dependent numbers (hit rate goals, budget, tier assumptions).
7. Write one owner summary: what was right, wrong, what to change next site.

### knowledge/evidence/07-search-console-index.md
- Status key: P=PROVEN, B=BELIEVED, T=TESTING, D=DISPROVEN.
- SC1: Before stating index status, check URL Inspection and `site:` search, report both. Where: 20, 22, learn/04. P (process rule). Owner's standing rule after wrong guess 2026-12-12. Not a claim about Google. Next check: None.
- SC2: First weeks Pages report may list "crawled, currently not indexed" or 0 indexed while URL Inspection and `site:` show indexed. Where: 20, 22. B. 3 sites 2026-12-12 (4, 61, 45 pages). Observation, 3 sites, 4 days. Unknown which view is right. Next: re-check weeks 4 and 8.
- SC3: Do not rewrite titles from <~4 weeks data or <~50 impressions/page. Where: 20, 22. B. 14, 12, 0 clicks in 4 days. Common practice, no own outcome data. Next: test one title change at week 4 on page with 50+ impressions and <2% CTR (T14).
- SC4: New pages with exact question as title reach positions 4–14 within days. Where: 19. B. One site, ~6 pages, 4 days. Positions may move. Next: re-check week 8.
- SC5: Very competitive head terms sit at positions 40–80 on new domain for weeks. Where: 19. B. Three sites, 4 days. Next: re-check week 12.
- SC6: First clicks on new site come from long-tail, same-page keywords. Where: 19. B. Most first clicks from long, specific queries, 3 sites, 4 days. Next: re-check week 8.
- SC7: Google reads path-like text in inline scripts (`'/12'`, `'/div'`, `'/page?x='`) as crawl candidates, lists as 404 or "alternate page". Where: 19, 22. B. One incident, 3 sites, every example URL matched code string. Google has not said this. Next: after fix, see if URLs stop appearing in new emails.
- SC8: Weeks 1–3 normal, no fix: www redirect, canonical alternates, "Crawled or Discovered, currently not indexed". Where: 22. B. 3 sites, one week. Do not press Validate Fix. Next: re-check week 4.