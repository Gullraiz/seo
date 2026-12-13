# How to check that off-page work is good

Quality beats count. Ten relevant links from real pages beat a hundred directory links. Check each month, per site, and write the numbers in the site's SEO report.

## What to look at, where to get it (all free)

| Check | Where | Good sign | Bad sign |
|---|---|---|---|
| Referring domains count | Search Console > Links > External links > Top linking sites | Rises each month, from different kinds of sites | Flat, or many from one network |
| Who links | Same report, read the domain names | Real sites on our topic: forums, teachers, DIY, hardware | Spammy, off-topic or foreign scraper domains |
| Which pages get links | Links > Top linked pages | Tool pages people want, spread across several | All links to the home page only, or one page |
| Rankings of linked pages | Search Console > Performance, page filter, before and after dates | Average position improves more than for unlinked pages | No difference after 4 to 8 weeks |
| Branded searches | Performance > queries containing the site or tool name | Rising impressions for the name | Zero after months |
| Referral visits | The site's own Cloudflare web analytics referrers, if on | Visits from the places we posted | None |
| Link survival | `scripts/links/links.py check` (maphangar repo) | Listings stay live and linked | Listings removed or links gone |
| Manual actions | Search Console > Security and manual actions | Nothing | Any notice: stop all link work |

## Rules for reading the numbers
- One link rarely proves anything. Compare linked pages with similar unlinked pages over the same weeks.
- Do not count nofollow links as ranking credit. Count them as discovery and visits.
- Do not report a rise without the before number and the date range.
- Do not use paid backlink APIs for this. Search Console is enough.

## Targets (our call, not forecasts)
| Time | Per site |
|---|---|
| Month 1 | 3 to 5 places done, 0 problems, listing log complete |
| Month 3 | 8 to 15 referring domains in Search Console, at least 3 of them relevant and followed, some branded impressions |
Judge the plan at month 3. If the numbers are far below, keep only the methods that produced a domain or visits.

---
Part of the [off-page index](README.md).
