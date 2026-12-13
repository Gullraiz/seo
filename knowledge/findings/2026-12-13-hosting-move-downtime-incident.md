# 2026-12-13. Moving a site between hosting accounts: downtime incident

- Source: one move of a tool site between two Cloudflare accounts, 13 Dec 2026, Cloudflare docs and API.
- Finding: the registration could not move yet (domain 7 days old, rule is more than 10 days). Building the new zone, DNS, redirects, TLS and Worker in the new account and testing it on a test address caused no harm (107 pages checked, 404 correct). Attaching the real hostnames to the new account's Worker while the new zone was still pending re-pointed the hostname and the live site showed an error for about 2 to 3 minutes. Re-attaching in the old account fixed it at once. The apex and www redirect answered normally afterward.
- Checked afterward (13 Dec 2026, same day): Search Console showed no manual actions and no security issues. URL Inspection live test on the home page and one tool page: available to Google, can be indexed. The home page was still reported as on Google. A `site:` search still listed the pages. Crawl stats only covered up to 11 Dec, so the outage window itself could not be checked yet; look again after a few days.
- Rules affected: HM1, HM2 (new). Rule text added (now in `rules/21-moving-site-between-hosts.md`).
- Change: added the section "Moving a live site to another hosting account".
- Confidence: one case, but the cause is clear and repeatable. Impact on ranking: not measured, a few minutes of errors is unlikely to matter, but check Search Console crawl stats.
- Next check: crawl stats and coverage for the site in the week after the move.

---
Part of: [Findings log](../FINDINGS-LOG.md)
