# Findings log (index)

Newest first. One finding per file in `findings/`, named `YYYY-MM-DD-short-slug.md`. Use `findings/_TEMPLATE.md` for a new one, then add a row at the top of the table below.

| Date | Finding |
|---|---|
| 2026-12-14 | [www and http versions not redirected, Google chose www as canonical](findings/2026-12-14-host-variants-not-redirected.md) |
| 2026-12-14 | [Cloudflare email obfuscation shows as a 404](findings/2026-12-14-cloudflare-email-protection-404.md) |
| 2026-12-14 | [Text inside inline scripts was read as links (junk 404 and canonical URLs)](findings/2026-12-14-script-text-read-as-links.md) |
| 2026-12-13 | [Off-page link research and rival backlink profiles](findings/2026-12-13-off-page-link-research.md) |
| 2026-12-13 | [Favicon: blue default icon on the home result](findings/2026-12-13-favicon-blue-default-icon.md) |
| 2026-12-13 | [Moving a site between hosting accounts: downtime incident](findings/2026-12-13-hosting-move-downtime-incident.md) |
| 2026-12-12 | [AdSense readiness audit of three tool sites (before applying)](findings/2026-12-12-adsense-readiness-audit.md) |
| 2026-12-12 | [First Search Console look at three new tool sites, 5 days after launch](findings/2026-12-12-first-search-console-look.md) |
| 2026-12-11 | [Repo created](findings/2026-12-11-repo-created.md) |## 2026-12-16. Account move finished: about 8 minutes of errors at the switch

- Source: second step of the hosting account move (see 13 Dec entry).
- Finding: the registration move took about 2 minutes once both accounts approved. Name servers at the registry changed at the same moment. The new zone stayed "pending" for about 8 minutes, during which the site returned connection errors. After activation, the apex, www redirect, trailing slash redirect, 404, favicon and 107-page sitemap all worked, and Search Console still showed the domain as verified. Mail records were identical, so no mail DNS change was needed, but mail routing had to be switched on in the new zone.
- Rules affected: HM1 (confirmed), new step 6 in `rules/12-launch-order.md`.
- Confidence: one case. Ranking effect not measured yet.
- Next check: Search Console crawl stats and coverage a week after the move.

---


