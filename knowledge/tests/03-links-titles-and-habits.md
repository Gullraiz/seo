# Tests: links, titles and leaving the site alone (T7, T8, T13)

Each test says what to measure, where the data comes from, when, and what result confirms or overturns the rule. Record the answer in a new file in `knowledge/findings/` and update the evidence rows. Schedule: [TESTS-TO-RUN.md](../TESTS-TO-RUN.md).

| ID | Question | Data and measure | Pass sign | If it fails |
|---|---|---|---|---|
| T7 | Do internal links and real hub pages help? | Compare indexing speed and position for pages with 3 or more links in against fewer. Compare hub pages that have full text against thin ones | Pages with more links and full hubs index faster and rank higher | Reduce the effort or change the link rule (P3, P4) |
| T8 | Do title rewrites lift CTR? | Before and after CTR for pages rewritten at the click gap, same position | A clear lift after 4 weeks | Stop rewriting for CTR (P5) |
| T13 | Does leaving the site alone help? | Compare pages edited often against pages left alone after launch | No loss from leaving them | Revisit C4 |

## T7. Title change after 4 weeks (added 2026-12-12)

Measure: for pages with 50 or more impressions and under 2% CTR at week 4, change only the title, wait 4 weeks, compare CTR and position. Source: Search Console. Confirms SC3 if CTR rises with position unchanged. Overturned if no change or a drop.

Note: the ID T7 is used twice, once for internal links and hubs, once for the title change test (rule SC3). Keep both until the next review, then give the title test its own ID.

---
Part of: [Tests index](../TESTS-TO-RUN.md)
