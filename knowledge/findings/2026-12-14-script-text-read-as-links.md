# 2026-12-14. Text inside inline scripts was read as links (junk 404 and canonical URLs)

- Source: Search Console "Pages" reports and 5 "New reasons prevent pages from being indexed" emails for three tool sites, 14 Dec 2026, about one week after launch. Example URLs read in each report and compared with the site code.
- Finding:
  - Site A: 2 "Not found (404)" URLs, `/12` and `/div`. No page links to them. The code only had the strings `'/12'` (roof pitch label) and `'/div'` (oscilloscope label) inside inline scripts. Google appears to treat slash-words in script text as crawl candidates. This is the best explanation, supported by a perfect code match, not proven by Google.
  - Site B: 6 "Alternate page with proper canonical tag" URLs such as `/great-circle-map?r=` and `/zip-code-radius?zip=`. The scripts held strings like `'/great-circle-map?r='` that the visitor's choice is added to. Google found the bare strings. The canonical did its job: only the clean page stays.
  - All three sites: "Page with redirect" for `http(s)://www.<site>/`. This is the planned www to apex 301. Not a problem.
  - Site B also had "Crawled, currently not indexed" (3: a data JSON, a legal page, one tool page) and "Discovered, currently not indexed" (1). Normal in week 1 to 2 of a new site.
- Rules affected: SC1, SC2, SC7, SC8 in `knowledge/evidence/07-search-console-index.md`.
- Change: new rules SC7 and SC8. Mistake row added in `learn/04-mistakes-to-avoid/03-build-and-qa.md`. Rule text added in `rules/22-index-checks-and-early-data.md`.
- Confidence: 3 sites, one week. The cause is likely for the 404 and canonical URLs, because every example matches a literal string in the code.
- Next check: after the fix is live and recrawled (2 to 4 weeks), the 404 and `?r=` URLs should stop appearing in new emails. If they come back, the cause is wrong.

---
Part of: [Findings log](../FINDINGS-LOG.md)
