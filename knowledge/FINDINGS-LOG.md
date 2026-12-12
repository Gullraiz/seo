# Findings log

Newest first. One entry per finding or change. Use the template at the bottom.

## 2026-12-12. First Search Console look at three new tool sites, 5 days after launch

- Source: Search Console, three tool sites (about 100, 69 and 65 pages), 7 to 10 Dec 2026 (4 days of data), plus Google URL Inspection and `site:` searches on 12 Dec.
- Finding: impressions 2,030 / 2,530 / 1,280, clicks 14 / 12 / 0, average position about 36 to 38. Most queries had under 10 impressions, so click rates mean nothing yet. Location "what ... am I in" pages and broad calculators (volume, area) showed at positions 4 to 14 within days. Pages for very competitive terms sat at 40 to 80. Long-tail, same-page keywords brought the first clicks. In all three sites the Pages (indexing) report said pages were "crawled, currently not indexed" (4 / 61 / 45, with "0 indexed" on two sites), while URL Inspection and `site:` searches showed the pages in Google, and impressions existed for them.
- Rules affected: none changed (see Change).
- Change: added a lesson that the Pages report is unreliable in the first weeks: verify with URL Inspection and a `site:` search before acting. Internal links were added to 2 pages with few links in as a watch item (observation, not proof).
- Confidence: observation, 3 sites, 4 days. Too early to judge titles, CTR or ranking.
- Next check: 4 weeks after launch (about 9 Jan 2027): CTR on pages at positions 4 to 15 with 50 or more impressions, queries with no page, two pages for one query, seasonal lift (home project tools peak March to June).

---

## 2026-12-11. Repo created

- Source: SEO playbook (11 Dec 2026), keyword rules version 3 (8 Dec 2026), lessons from three tool sites, 20 expert videos read on 8 Dec 2026, results page studies for 30 calculator keywords, and one local service study.
- Result: all rules entered in `EVIDENCE.md` with a status. Nothing was checked yet against our own ranking outcomes.
- Changed: initial version.

---

## 2026-12-12. Edge health check of three small static sites

- Source: Cloudflare analytics (5 to 7 days) and zone settings for three tool sites on the free plan.
- Finding: traffic came from 15+ countries, so the sites are served worldwide. About half of all requests were 404 or 403. Nearly all of those were bots probing for secret files (.env, wp-config, .git/config, wp-login). They find nothing and cost nothing, so they are not a site fault. Do not read raw 404 counts as broken pages. One site still allowed TLS 1.0 and was set to 1.2.
- Rules affected: none. Ops note only.
- Change: add "check minimum TLS is 1.2 and www to apex redirect exists" to the new-site setup. When judging 404s, filter to paths that look like real pages first.
- Confidence: observation, one week.
- Next check: after the next Search Console review, compare crawl errors with this list to confirm no real page returns 404.

---

## Entry template

```
## YYYY-MM-DD. Short title

- Source: where the finding came from (Search Console export of which site and dates, an official page with link, a test with files)
- Finding: what we saw, with numbers. Counts and dates, not feelings
- Rules affected: IDs from EVIDENCE.md
- Change: status changes, text changes, rules removed or added
- Confidence: how many cases, how long
- Next check: what would confirm or overturn this
```
