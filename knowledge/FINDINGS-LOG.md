# Findings log

Newest first. One entry per finding or change. Use the template at the bottom.

## 2026-12-13. Moving a site between hosting accounts: downtime incident

- Source: one move of a tool site between two Cloudflare accounts, 13 Dec 2026, Cloudflare docs and API.
- Finding: the registration could not move yet (domain 7 days old, rule is more than 10 days). Building the new zone, DNS, redirects, TLS and Worker in the new account and testing it on a test address caused no harm (107 pages checked, 404 correct). Attaching the real hostnames to the new account's Worker while the new zone was still pending re-pointed the hostname and the live site showed an error for about 2 to 3 minutes. Re-attaching in the old account fixed it at once. The apex and www redirect answered normally afterward.
- Checked afterward (13 Dec 2026, same day): Search Console showed no manual actions and no security issues. URL Inspection live test on the home page and one tool page: available to Google, can be indexed. The home page was still reported as on Google. A `site:` search still listed the pages. Crawl stats only covered up to 11 Dec, so the outage window itself could not be checked yet; look again after a few days.
- Rules affected: HM1, HM2 (new). Rule text added to `rules/12-launch-order.md`.
- Change: added the section "Moving a live site to another hosting account".
- Confidence: one case, but the cause is clear and repeatable. Impact on ranking: not measured, a few minutes of errors is unlikely to matter, but check Search Console crawl stats.
- Next check: crawl stats and coverage for the site in the week after the move.

---

## 2026-12-12. AdSense readiness audit of three tool sites (before applying)

- Source: Google's own help pages read on 12 Dec 2026 (AdSense eligibility, Google Publisher Policies, consent rules for the EEA, UK and Switzerland, privacy policy wording), plus a build-level audit of every page of three static tool sites (about 250 pages).
- Finding: the structure was already fine (footer links to About, Contact, Privacy, Terms on every page, one H1, canonical, no noindex, no broken internal links, 700+ words on every tool page). The gaps were small and about trust pages: a Contact page of 34 words, an About page with an empty "Where the data comes from" list (an empty array is truthy in the template), small group pages with only 230 to 350 words, and ad-on privacy text that did not name Google or give the opt-out links Google asks for.
- Facts to rely on: Google requires a Google-certified consent tool (TCF) for personalized ads in the EEA and UK (since 16 Jan 2024) and Switzerland (since 31 Jul 2024). Google's own Privacy and messaging message is certified, so no paid tool is needed. It shows a banner to those visitors, so the owner must agree first. AdSense eligibility pages give no traffic minimum and say nothing about About or Contact pages, but the policy rule on "low value content" and the privacy policy rule are the usual reasons for refusal.
- Rules affected: 18-page-checklist (add: check for empty lists that print a heading), 19-tool-and-calculator-sites.
- Change: status BELIEVED. Not yet tested against a real application result.
- Confidence: one audit, no application result yet.
- Next check: when the application is answered, record accept or refuse and the exact reason given, then keep or remove each item above.

---

## 2026-12-12. First Search Console look at three new tool sites, 5 days after launch

- Source: Search Console, three tool sites (about 100, 69 and 65 pages), 7 to 10 Dec 2026 (4 days of data), plus Google URL Inspection and `site:` searches on 12 Dec.
- Finding: impressions 2,030 / 2,530 / 1,280, clicks 14 / 12 / 0, average position about 36 to 38. Most queries had under 10 impressions, so click rates mean nothing yet. Location "what ... am I in" pages and broad calculators (volume, area) showed at positions 4 to 14 within days. Pages for very competitive terms sat at 40 to 80. Long-tail, same-page keywords brought the first clicks. In all three sites the Pages (indexing) report said pages were "crawled, currently not indexed" (4 / 61 / 45, with "0 indexed" on two sites), while URL Inspection and `site:` searches showed the pages in Google, and impressions existed for them.
- Rules affected: none changed (see Change).
- Change: added a lesson that the Pages report is unreliable in the first weeks: verify with URL Inspection and a `site:` search before acting. Internal links were added to 2 pages with few links in as a watch item (observation, not proof).
- Confidence: observation, 3 sites, 4 days. Too early to judge titles, CTR or ranking.
- Next check: 4 weeks after launch (about 9 Jan 2027): CTR on pages at positions 4 to 15 with 50 or more impressions, queries with no page, two pages for one query, seasonal lift (home project tools peak March to June).

---

## 2026-12-13. Favicon: blue default icon on the home result

- Source: Google search for `site:` on one of our tool sites, plus a live check of the pages (13 Dec 2026).
- Finding: every inner page showed our icon, but the home result showed Google's blue default icon under the plain `http://` address. All pages already linked the same SVG icon and `http://` already redirected to `https://`. The site had no `/favicon.ico` (it returned a 404). Google kept an old saved icon for the home address.
- Rules affected: 18 (page checklist), 12 (launch order).
- Change: added a favicon line to the page checklist. Serve `/favicon.ico` and a 48 px PNG from day one, and look at the `site:` result after launch, not just the browser tab.
- Confidence: one case. Whether the extra files make Google refresh the icon is not yet confirmed.
- Next check: `site:` search about 4 weeks after the fix goes live. Record whether the home icon changed.

---

## 2026-12-11. Repo created

- Source: SEO playbook (11 Dec 2026), keyword rules version 3 (8 Dec 2026), lessons from three tool sites, 20 expert videos read on 8 Dec 2026, results page studies for 30 calculator keywords, and one local service study.
- Result: all rules entered in `EVIDENCE.md` with a status. Nothing was checked yet against our own ranking outcomes.
- Changed: initial version.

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
