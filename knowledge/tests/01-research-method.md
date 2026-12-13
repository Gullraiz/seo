# Tests: research method (T1, T2, T3, T6)

Each test says what to measure, where the data comes from, when, and what result confirms or overturns the rule. Record the answer in a new file in `knowledge/findings/` and update the evidence rows. Schedule: [TESTS-TO-RUN.md](../TESTS-TO-RUN.md).

| ID | Question | Data and measure | Pass sign | If it fails |
|---|---|---|---|---|
| T1 | Did our hit rate reach the goal, and were weak-page-one keywords the easy ones? | Search Console. Count pages with a main keyword at position 10 or better after about 9 months (use interim reads at weeks 8 and 12). Split by tier (easy, medium, harder) | 60% overall, easy tier clearly higher than the hard tier | Lower the goal. Re-weight the score toward the signal that predicted best |
| T2 | Does the chance of page one formula predict outcomes? | Predicted chance per page against actual page one result. Group by predicted band | Higher bands reach page one more often | Change the formula weights or retire it (R5) |
| T3 | Does planning volume (the lower of two sources) match impressions? | Search Console impressions for the main keyword against both volume sources | Impressions closer to the lower source than the headline source | Revisit how volumes are combined (R2) |
| T6 | Did the cluster rule (4 shared results) work? | Search Console queries per page. Look for two of our pages competing for one query, or one page missing the wordings of its cluster | No competing pages. The merged page shows its wordings | Change the threshold or the merge checks (R4) |

---
Part of: [Tests index](../TESTS-TO-RUN.md)
