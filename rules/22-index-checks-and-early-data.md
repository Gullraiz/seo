# 22. Checking index status and reading early Search Console data

- Before you say a page is or is not indexed, check URL Inspection and a `site:` search. Report what each returned and the last crawl date. If they disagree, say so. [SC1, proven as a process rule]
- In the first weeks the Pages report may be wrong or behind. Do not change a site because of it without the two checks. [SC2, believed]
- Do not rewrite titles from under 4 weeks of data or under about 50 impressions per page. [SC3, believed]
- Open the example URLs of every "not indexed" reason before acting. Expected in week 1 to 3, no fix needed: www redirect, canonical alternate pages, "Crawled or Discovered, currently not indexed". Do not press Validate Fix for them. But a www or http row is only normal after `curl -I` shows a 301 for every variant (http, https, www, non-www). [SC8, believed]
- "Duplicate without user-selected canonical" on the homepage, or URL Inspection showing a Google-selected canonical on another host: the duplicate host is live. Add 301 redirects to the one chosen host, then Request indexing and Validate Fix. A canonical tag alone does not fix it. Cloudflare Workers static assets and Pages do not redirect www or http by default. [SC9, believed]
- A 404 for `/cdn-cgi/l/email-protection` comes from Cloudflare Email Obfuscation rewriting `mailto:` links. Harmless. Fix with `<!--email_off-->` around the page body or turn the feature off. [SC10, believed]
- Inline scripts: never write a slash-word or a page path with a bare query as one string literal (`'/12'`, `'/page?r='`). Google can list them as 404 or alternate URLs. Split the string or reword. Scan for them before launch. [SC7, believed]
- Record what you could not verify as "not verified". Never present a guess as a finding.

Evidence rows: SC1 to SC3, SC7 to SC10 in `knowledge/evidence/07-search-console-index.md`. Used by `rules/20-optimize-existing-site.md`.

---
Part of the SEO rules in this repo. Confidence marks: [Proven], [Consensus], [Our call].
- Many impressions but zero clicks in week 1 to 2: first break impressions down by day and by query. A head term at position 4 that fades within days is a new-site test slot or a list that no longer shows the page. Search the query by hand and see if the page is really in the normal list before touching titles. Do not edit titles on under 30 impressions. Re-check at day 12 and 15. [SC10, believed, 1 site]
