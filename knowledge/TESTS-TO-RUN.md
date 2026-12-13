# Tests to run against real data (index)

Each test says what to measure, where the data comes from, when, and what result confirms or overturns the rule. Run them at the regular review (2 to 3 months after launch, then each quarter). Our own sites are the test bed: three tool sites with different lanes (device tests, location tools, home project calculators).

Record the answer in a new file in `findings/` (see `FINDINGS-LOG.md`) and update the rows in `evidence/` (see `EVIDENCE.md`).

## The test files

| File | Tests | Topic |
|---|---|---|
| [`tests/01-research-method.md`](tests/01-research-method.md) | T1, T2, T3, T6 | Hit rate, chance of page one, planning volume, clusters |
| [`tests/02-page-design-and-ai.md`](tests/02-page-design-and-ai.md) | T4, T5, T9, T10 | AI Overview clicks, quick answers, Bing and AI reports, first screen and static HTML |
| [`tests/03-links-titles-and-habits.md`](tests/03-links-titles-and-habits.md) | T7, T8, T13, T14 | Internal links and hubs, title rewrites, leaving the site alone |
| [`../off-page/05-tests.md`](../off-page/05-tests.md) | T15 | Off-page SEO tests, kept in its own section |
| [`tests/04-local-and-language.md`](tests/04-local-and-language.md) | T11, T12 | City pages, service pages, second language |

New test: add it to the file for its topic with the next free ID (T15, T16 and so on), then add the row to the schedule below.

## When to run them

| Time after launch | Run |
|---|---|
| Week 4 | T10 (indexing), a first look at T1, T14 (title change) |
| Week 8 | T1, T6, T10 |
| Week 12 (2 to 3 months) | The full review: T1 to T9, and T15 (links) |
| Every quarter after | T1, T4, T8, T9 and the decay check from `rules/13` |
