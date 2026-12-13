# Tests: page design, AI answers and indexing (T4, T5, T9, T10)

Each test says what to measure, where the data comes from, when, and what result confirms or overturns the rule. Record the answer in a new file in `knowledge/findings/` and update the evidence rows. Schedule: [TESTS-TO-RUN.md](../TESTS-TO-RUN.md).

| ID | Question | Data and measure | Pass sign | If it fails |
|---|---|---|---|---|
| T4 | Do tool pages keep clicks under an AI Overview? | CTR by position for pages with and without an AI Overview, from the live results page and Search Console | CTR on tool pages close to normal for the position | Mark S1 and S2 as DISPROVEN for that kind of page and revise the lane advice |
| T5 | Do quick answers, short pages and main keyword placement matter? | Compare pages with different quick answer styles, text lengths and title forms on position and CTR. Check which pages appear in AI answers | Pages that follow the rules rank and get quoted at least as well as pages that break them | Soften the rule or remove it (P1, P2, S8, S10, P15) |
| T9 | Do Bing and AI reports show our pages? | Bing Webmaster Tools AI query topics, Search Console AI feature report | Our tool pages appear. Note which structure is quoted | Adjust the fan-out advice (S4, S5) |
| T10 | Is the first screen and static HTML advantage real? | Indexed count at week 8. Field Core Web Vitals once traffic allows | At least half the pages indexed by week 8. Vitals pass | Fix quality before adding pages (D2, P11) |

---
Part of: [Tests index](../TESTS-TO-RUN.md)
