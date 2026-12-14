# 2026-12-14. Cloudflare email obfuscation shows as a 404 in Search Console

- Source: Search Console "Pages" report for a portfolio site behind Cloudflare, 14 Dec 2026.
- Finding: one "Not found (404)" URL, `/cdn-cgi/l/email-protection`. The site source has plain `mailto:` links. Cloudflare's Email Obfuscation rewrites them at the edge into links to that path, which returns 404 to Googlebot. 9 mailto links on 8 pages. Harmless to rankings, but it adds a 404 row.
- Rules affected: SC10 (new).
- Change: new rule SC10 in `rules/22`. Fix used: wrap page body in `<!--email_off-->` and `<!--email_on-->` (or turn off Email Obfuscation for the zone). Live check: the path no longer appears in the HTML.
- Confidence: 1 site. The cause is certain: the path is Cloudflare's documented obfuscation endpoint.
- Next check: the 404 row should clear after validation (2 to 4 weeks).

---
Part of: [Findings log](../FINDINGS-LOG.md)
