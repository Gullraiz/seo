# Evidence: on-page and technical (P1 to P15)

"Where" names the file in `rules/` that states the rule. Status key: P = PROVEN, B = BELIEVED, T = TESTING, D = DISPROVEN (see [EVIDENCE.md](../EVIDENCE.md)).

| ID | Rule | Where | Status | Evidence | Next check |
|---|---|---|---|---|---|
| P1 | Main keyword in URL, title, H1, description, lead and one H2 | 07 | B | Consensus. Built into 250+ pages. No outcome data yet | T5 |
| P2 | Quick answer of 40 to 60 words near the top | 07 | B | Our design, from snippet and AI behavior | T5 |
| P3 | At least 3 natural links in and 3 out per page | 07 | B | Common advice, checked by script only | T7 |
| P4 | Hub pages must be real pages, not thin lists | 07 | B | Lesson from fixing thin hubs late. No outcome data | T7 |
| P5 | Title 60 characters or fewer, description 70 to 160 | 07 | B | Google snippet length behavior. Not a ranking factor | Rewrite tests via click gap (T8) |
| P6 | Meta keywords tag is useless | 07, 16 | P | Google says it never used it | None |
| P7 | Real lastmod and dates only | 07, 10 | P | Google ignores wrong lastmod. Bumping is manipulation | None |
| P8 | Missing pages return a real 404 | 07 | P | Google guidance | Check Search Console soft 404 report |
| P9 | One URL form, canonical, redirects for www and http | 07, 10 | P | Google guidance | None |
| P10 | LCP 2.5 s, INP 200 ms, CLS 0.1 | 08 | P | web.dev thresholds | Field data once traffic exists |
| P11 | Static HTML that works without scripts | 08 | B | Crawler safety. Lighthouse scores 96 to 100 on our sites | Check indexing speed (T10) |
| P12 | Pages stay noindex until launch, sitemap empty | 10 | B | Our design for avoiding early indexing of unfinished pages | None |
| P13 | Allow search and AI crawlers. Check host bot settings | 10 | P | Google says a bot challenge can merge pages. Hosts can switch blocking on by themselves | Re-check every 3 months |
| P14 | llms.txt gives almost nothing | 10 | B | Gotch, Ahrefs commentary. No data | None |
| P15 | Include a trust line and honest limits | 06 | B | E-E-A-T guidance. No outcome data | T5 |

---
Part of: [Evidence index](../EVIDENCE.md)
