# 2026-12-14. www and http versions served the site with no redirect, Google chose the www version as canonical

- Source: Search Console "Pages" report and URL Inspection for two service sites on Cloudflare (one on Workers static assets, one on Pages), 14 Dec 2026, about 10 days after launch. Each host variant checked with `curl -I`.
- Finding:
  - Service site A: `http://`, `https://`, `www` and non-www all returned 200. Nothing redirected. Search Console listed the homepage under "Duplicate without user-selected canonical" (2 URLs) and "Alternate page with proper canonical tag" (2 URLs). URL Inspection showed user-declared canonical `https://<apex>/` but Google-selected canonical `https://www.<apex>/`. Only 1 page counted as indexed.
  - Cause: Workers static assets and Pages custom domains do not redirect www or http by default. The canonical tag alone did not win against a live duplicate host.
  - Site B (Pages): `www` also returned 200 with no redirect. Not yet flagged in Search Console, same risk.
  - Fix: 301 from www and http to the https apex in code (Worker check at the top of fetch with `run_worker_first: true`; Pages `functions/_middleware.js`). Checked live: every variant now returns 301 to the apex.
  - Same day, 4 of 4 pages listed on site A as "Crawled, currently not indexed" and 1 on site B showed "URL is on Google" in URL Inspection. The Pages report was behind.
- Rules affected: SC8 (changed), SC9 (new), SC2 (more evidence), P9.
- Change: SC8 now says a www or http row is only normal after `curl -I` shows a 301 for each variant. New SC9 in `rules/22` and a host check line in `rules/07` item 18. SC2 evidence added. Mistake row added in `learn/04-mistakes-to-avoid/04-launch-and-accounts.md`.
- Confidence: 1 site with the Google-selected www canonical, seen directly in URL Inspection. Cause and fix are clear. Google says to use redirects for duplicate hosts.
- Next check: in 2 to 4 weeks, URL Inspection on the homepage should show the apex as Google-selected canonical and the validation should pass.

---
Part of: [Findings log](../FINDINGS-LOG.md)
