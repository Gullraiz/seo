# Evidence: Search Console and index checks (SC1 to SC10)

"Where" names the file in `rules/` that states the rule. Status key: P = PROVEN, B = BELIEVED, T = TESTING, D = DISPROVEN (see [EVIDENCE.md](../EVIDENCE.md)).

| ID | Rule | Where | Status | Evidence | Next check |
|---|---|---|---|---|---|
| SC1 | Before stating index status, check URL Inspection and a `site:` search, and say what each returned | 20, 22, learn/04 | P (as a process rule) | Owner's standing rule after a wrong guess on 2026-12-12. Not a claim about Google | None |
| SC2 | In the first weeks the Pages (indexing) report can list pages as "crawled, currently not indexed" or show 0 indexed while URL Inspection and `site:` show them in Google | 20, 22 | B | 3 sites on 2026-12-12 (4, 61 and 45 pages listed). Observation, 3 sites, 4 days. 2026-12-14: 2 more sites, 5 pages listed as "crawled, currently not indexed" all showed "URL is on Google". We do not know which view is right in every case | Re-check at weeks 4 and 8: does the report catch up? |
| SC3 | Do not rewrite titles from under about 4 weeks of data or under about 50 impressions per page | 20, 22 | B | 14, 12 and 0 clicks in 4 days. Common practice, no outcome data of our own | Test one title change at week 4 on a page with 50+ impressions and under 2% CTR (T14) |
| SC4 | New pages with the exact question as the title ("what X am I in") reach positions 4 to 14 within days | 19 | B | Observation on one site, about 6 pages, 4 days. Positions may move | Re-check at week 8 |
| SC5 | Very competitive head terms sit at positions 40 to 80 on a new domain for weeks | 19 | B | Observation on three sites, 4 days | Re-check at week 12 |
| SC6 | First clicks on a new site come from long-tail, same-page keywords | 19 | B | Observation: most first clicks came from long, specific queries, 3 sites, 4 days | Re-check at week 8 |
| SC7 | Google reads path-like text inside inline scripts (`'/12'`, `'/div'`, `'/page?x='`) as crawl candidates and lists them as 404 or "alternate page" URLs | 19, 22 | B | One incident, 3 sites, every example URL matched a string in the code. Google has not said this | After the fix, see whether those URLs stop appearing in new emails |
| SC8 | In week 1 to 3 these reasons are normal and need no fix: www redirect, canonical alternates, "Crawled or Discovered, currently not indexed" | 22 | B | 3 sites, one week. Do not press Validate Fix for them. 2026-12-14 change: only after `curl -I` shows a 301 for each host variant (see SC9) | Re-check at week 4 |
| SC9 | A duplicate host that returns 200 (www or http) can win as Google-selected canonical over the declared canonical. Fix with 301s, not the tag alone | 07, 22 | B | 1 site, seen in URL Inspection 2026-12-14, all 4 variants returned 200. Google guidance says redirect duplicate hosts (see P9) | After the 301 fix, URL Inspection should show the apex as Google-selected canonical in 2 to 4 weeks |
| SC10 | `/cdn-cgi/l/email-protection` 404 rows come from Cloudflare Email Obfuscation, harmless | 22 | B | 1 site, 2026-12-14. Path is the Cloudflare obfuscation endpoint | Row should clear after validation |

---
Part of: [Evidence index](../EVIDENCE.md)
