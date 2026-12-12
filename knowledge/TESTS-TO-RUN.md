# Tests to run against real data

Each test says what to measure, where the data comes from, when, and what result confirms or overturns the rule. Run them at the regular review (2 to 3 months after launch, then each quarter). Our own sites are the test bed: three tool sites with different lanes (device tests, location tools, home project calculators).

Record the answer in `FINDINGS-LOG.md` and update `EVIDENCE.md`.

| ID | Question | Data and measure | Pass sign | If it fails |
|---|---|---|---|---|
| T1 | Did our hit rate reach the goal, and were weak-page-one keywords the easy ones? | Search Console. Count pages with a main keyword at position 10 or better after about 9 months (use interim reads at weeks 8 and 12). Split by tier (easy, medium, harder) | 60% overall, easy tier clearly higher than the hard tier | Lower the goal. Re-weight the score toward the signal that predicted best |
| T2 | Does the chance of page one formula predict outcomes? | Predicted chance per page against actual page one result. Group by predicted band | Higher bands reach page one more often | Change the formula weights or retire it (R5) |
| T3 | Does planning volume (the lower of two sources) match impressions? | Search Console impressions for the main keyword against both volume sources | Impressions closer to the lower source than the headline source | Revisit how volumes are combined (R2) |
| T4 | Do tool pages keep clicks under an AI Overview? | CTR by position for pages with and without an AI Overview, from the live results page and Search Console | CTR on tool pages close to normal for the position | Mark S1 and S2 as DISPROVEN for that kind of page and revise the lane advice |
| T5 | Do quick answers, short pages and main keyword placement matter? | Compare pages with different quick answer styles, text lengths and title forms on position and CTR. Check which pages appear in AI answers | Pages that follow the rules rank and get quoted at least as well as pages that break them | Soften the rule or remove it (P1, P2, S8, S10, P15) |
| T6 | Did the cluster rule (4 shared results) work? | Search Console queries per page. Look for two of our pages competing for one query, or one page missing the wordings of its cluster | No competing pages. The merged page shows its wordings | Change the threshold or the merge checks (R4) |
| T7 | Do internal links and real hub pages help? | Compare indexing speed and position for pages with 3 or more links in against fewer. Compare hub pages that have full text against thin ones | Pages with more links and full hubs index faster and rank higher | Reduce the effort or change the link rule (P3, P4) |
| T8 | Do title rewrites lift CTR? | Before and after CTR for pages rewritten at the click gap, same position | A clear lift after 4 weeks | Stop rewriting for CTR (P5) |
| T9 | Do Bing and AI reports show our pages? | Bing Webmaster Tools AI query topics, Search Console AI feature report | Our tool pages appear. Note which structure is quoted | Adjust the fan-out advice (S4, S5) |
| T10 | Is the first screen and static HTML advantage real? | Indexed count at week 8. Field Core Web Vitals once traffic allows | At least half the pages indexed by week 8. Vitals pass | Fix quality before adding pages (D2, P11) |
| T11 | Do city pages with real local facts and service pages for weak page ones work? | Only when a local or service site exists. Impressions per city page, per service page | City pages with real facts get impressions. Pages that only swap the city do not | Update L2 and L3 |
| T12 | Do second language pages find a native-voice gap? | Impressions and position of second language pages against English | Positions better than the English page for the same need | Update L4 |
| T13 | Does leaving the site alone help? | Compare pages edited often against pages left alone after launch | No loss from leaving them | Revisit C4 |

## When to run them

| Time after launch | Run |
|---|---|
| Week 4 | T10 (indexing), a first look at T1 |
| Week 8 | T1, T6, T10 |
| Week 12 (2 to 3 months) | The full review: T1 to T9 |
| Every quarter after | T1, T4, T8, T9 and the decay check from `rules/13` |

## T7. Title change after 4 weeks (added 2026-12-12)

Measure: for pages with 50 or more impressions and under 2% CTR at week 4, change only the title, wait 4 weeks, compare CTR and position. Source: Search Console. Confirms SC3 if CTR rises with position unchanged. Overturned if no change or a drop.

