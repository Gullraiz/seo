# 2026-12-23. Two new tool sites lost nearly all impressions after about 2 weeks

- Source: Search Console (three tool sites and one portfolio site, days up to 21 Dec), URL Inspection, Page indexing lists, live fetches, Cloudflare Googlebot request counts, Google Search Status Dashboard.
- Finding (observation, 2 sites, 1 event):
  - Two tool sites launched 8 Dec. Both lost nearly all impressions on 15 to 16 Dec (one from 1,369 a day to 3, the other from 826 on 13 Dec to 39 on 16 Dec). A third tool site launched earlier stayed flat (380 to 600 a day).
  - No manual action, no security issue, sitemap read, robots allows all, no noindex, canonicals correct, Googlebot got 200 on about 95% of requests every day. Nothing broke on our side.
  - Index state differs. Site A: 25 indexed, 57 "Crawled - currently not indexed". Its top page (1,021 impressions) is now in the second state, last crawled the day before the drop, fetch fine. Site B: 78 of 80 pages still indexed, so its fall is in ranking.
  - Before the drop, site A had 7.4K impressions across 75 pages at average position 34, so most were deep, unstable results.
  - No difference between indexed and not indexed pages in text length (median about 1,100 words each), link count or crawl date.
  - Google's December core update ran 2 to 18 Dec. Both drops fall inside it. The January core update was only preannounced on 16 Dec.
  - Pages Google crawled after 14 Dec: 7 of 7 are not indexed. Pages in the index: 0 of 25 crawled after 10 Dec. The 25 may simply not be re-checked yet.
  - Near-copy check on all 79 pages: no pair overlaps more than 14%, typical 6 to 9%. Not-indexed pages are slightly more unique. The thin or copied page guess is not supported.
  - Most Googlebot 404 and 403 hits were fake bots probing secret files, not Google.
  - 30 Dec re-check: site A indexed fell from 25 to 7 and "crawled, not indexed" rose from 57 to 74, as predicted. Both sites still near zero (0 to 4 a day). Site B index stable (77 of 80). The older third site kept growing (384 to 895 a day, 108 indexed).
- Rules affected: SC6 (first impressions on a new site). No status changed.
- Change: new mistakes recorded in `learn/04`. No rule changed.
- Confidence: 2 sites, 1 event. The core update as cause is a guess, because the third site did not move.
- Next check: after the next review, compare indexed counts and impressions on both sites. Look at whether the two sites that fell share a trait the third lacks (a thin template, near-similar page sets, a very large number of pages at once).

## Lessons (process, proven by our own mistakes)
1. Search Console days that stay unchanged for 2 days are final. "Incomplete last day" does not explain a drop that is still there two days later.
2. Read the status dashboard entry itself, not news summaries. A preannounced update is not a rollout. Check start and end dates.
3. "Impressions at 0" can mean near 0. Read the daily table.
4. Check three things before calling it a penalty: manual actions, security issues, and URL Inspection of the top page. A page moved to "Crawled - currently not indexed" while fetch and canonical are fine is Google's choice, not a technical fault.
5. A `site:` search only lists a few pages and cannot show index size. Use the Page indexing report.
6. Early impressions at deep positions (about 30 or lower) on a new site are test exposure and can vanish. Do not plan on them.

---
Part of: [Findings log](../FINDINGS-LOG.md)
