# Evidence register

Last review: 2026-12-11. One row per rule. "Where" names the file in `rules/` that states the rule.

Important honesty note: our three sites are days old at the time of writing. No rule here has been checked against our own ranking outcomes yet. "PROVEN" below means Google said it, or our data analysis showed it (for example how volume numbers behave), not that it has been shown to raise rankings on our sites. Ranking-outcome checks are listed in `TESTS-TO-RUN.md`.

Status key: P = PROVEN, B = BELIEVED, T = TESTING, D = DISPROVEN.

## Research method

| ID | Rule | Where | Status | Evidence | Next check |
|---|---|---|---|---|---|
| R1 | The live results page decides, not difficulty scores | 01, 03 | P | On 149 calculators, difficulty put 96% at 0 to 20 and could not separate good from bad targets. Several experts agree | Compare difficulty with real positions after launch |
| R2 | Plan with the lower of two volume sources | 03, 14 | P (for the gap), B (for the planning use) | Headline volume was 3 to 60+ times clickstream on many terms (for example 40,500 vs 673) | Compare planning volume with real impressions at week 12 |
| R3 | Small or young winners on page one mean a new site can win | 01, 03 | B | Sites registered in 2026 with 9 to 41 linking sites held hundreds of page-one keywords (run 4) | Do our own pages reach page one in tiers with young winners faster? (T1) |
| R4 | Cluster by 4 or more shared top 10 results | 03 | B | Google's duplicates engineer says near-copies are grouped. The threshold of 4 is our own | Check in Search Console whether pages we merged get all the wordings. Check whether any two of our pages compete for one query (T6) |
| R5 | Chance of page one formula (8% base, +4.5% per weak domain, and so on) | 03 | T | Our own design, run 5. Not yet checked against outcomes | Predicted chance against actual page one rate (T2) |
| R6 | A 60% hit rate is the goal, 45% the minimum | 03 | T | Run 4 held-out hit rate 57%. Not checked on live pages | T1 |
| R7 | Expected visits = volume x 3 to 7% CTR x chance | 03 | T | Our own estimate | T3 |
| R8 | Free sources first, then paid in a fixed order | 14 | P | Followed on three sites. Spend stayed within budget. Trial credits once ran negative when this was ignored | None |
| R9 | One results page pull per cluster | 14 | P | Saved a large share of calls with no loss of information | None |
| R10 | Use the keyword suggestions endpoint, not broad ideas, for a narrow lane | tools/dataforseo | P | One ideas call returned generic head terms (BMI, GPA) and was wasted | Recheck if the tool changes |
| R11 | Mine small winners' keywords | 03 | P | Our most productive source in two runs | None |
| R12 | A second search engine's results are not Google's | learn/03 | B | Observed differences in one cross-check. Not quantified | Compare once with a Google check |
| R13 | Seasonal keywords need launch ahead of the peak | learn/03 | B | Garden keywords peak March to June and fall 60 to 90% by December (Trends and volume data) | Check the actual ramp on our pages |

## Search behavior

| ID | Rule | Where | Status | Evidence | Next check |
|---|---|---|---|---|---|
| S1 | AI answers cut clicks on simple questions | 02 | B | Studies report 35 to 61% click loss at position 1. Numbers differ by study | Our own CTR on pages with an AI Overview (T4) |
| S2 | Do-something pages keep more clicks | 02, 19 | B | Ahrefs and a data set of 13 sites. Not yet seen on our sites | T4 |
| S3 | AI features use Google's normal ranking systems | 02 | P | Google statement, 1 Dec 2026 (read secondhand). Also Google's AI optimization guide (May 2026) | None |
| S4 | Ranking and AI citation are different jobs. Cover the fan-out questions | 02 | B | Mixed numbers. Reasoned from how fan-out works | Check Search Console and Bing AI reports (T9) |
| S5 | Bing matters because ChatGPT uses Bing | 02, 12 | B | Reported by Semrush. Not independently checked | Bing AI query topics after launch (T9) |
| S6 | Structured data does not raise rankings or AI citations | 07 | P | Google guidance. Ahrefs test of 1,885 pages | None |
| S7 | FAQ rich results are no longer shown | 07 | P | Google, May 2026 | None |
| S8 | Word count has almost no link to ranking or citation | 02, 06 | B | Ahrefs, 174,000 pages | Compare our short and long pages (T5) |
| S9 | Mass-made and copied pages are harmful | 05 | P (duplicates), B (the rest) | Google duplicates team. September 2026 spam update | None |
| S10 | The first 100 words carry the most AI citation weight | 07 | B | Vendor data (Surfer, 40%). Method not shown | T5 |

## On-page and technical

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

## Page and tool design

| ID | Rule | Where | Status | Evidence | Next check |
|---|---|---|---|---|---|
| D1 | Every page needs an X | 01, 05 | B | "Commodity content" warnings. Our design | T1 |
| D2 | Tool or answer on the first phone screen | 07, 19 | B | Google page experience and intent match advice | T10 |
| D3 | No popups, push prompts or fixed ads | 16 | P | Google intrusive interstitial rules | None |
| D4 | Outside tester before launch | 11 | P | 19 real bugs found after our own tests passed | None |
| D5 | Test the wrong paths | 11, 19 | P | The 19 bugs were almost all wrong-path bugs | None |
| D6 | Check every number against a published source | 06, 19 | P | The final audit found wrong capitals, a wrong time zone count and a wrong zip example | None |
| D7 | Standards before tool 1 | 19 | P | The upgrade pass later cost about a day and 22 helper batches | None |

## Local, service and language

| ID | Rule | Where | Status | Evidence | Next check |
|---|---|---|---|---|---|
| L1 | No map pack win without a real local address | 04 | B | Google Business Profile rules, plus what we saw in results (map packs full of local shops). Not tested by us | None unless a local site is built |
| L2 | City pages only with real different local content | 04, 05 | P (doorway rule), B (that real content wins) | Google doorway page policy. Some forum voices say a strong city page followed by locality pages works. Not tested | T11 |
| L3 | If page one is free templates or free tools, a paid service page will not rank | 04 | B | Observed on one sign mockup results page | T11 |
| L4 | Second language results pages are mostly translated English | 09 | B | Seen on one Spanish check | T12 |
| L5 | Machine translation must be checked by a native speaker | 09 | P | Google quality guidance on auto translated content | None |

## Process and cost

| ID | Rule | Where | Status | Evidence | Next check |
|---|---|---|---|---|---|
| C1 | Keep a call log. Read it before every call | 14 | P | Prevented repeated pulls. Trial once went negative | None |
| C2 | Budget about $5 to $10 for the site keyword pass | 14 | B | Our spend was below this in two runs | Update after each new site |
| C3 | Launch order: test, publish, Google, Bing import, sitemaps, email, leave alone | 12 | B | Owner's decision after an order was broken once | None |
| C4 | Leave the site alone after launch | 12, 13 | B | Common advice. No outcome data | T13 |
| C5 | Never publish without the owner's word | 12, 16 | P | Owner's standing rule | None |
| C6 | Wave 1 holds 8 to 25 pages across tiers | 03 | B | Our design | T1 |

## Search Console and index checks

| ID | Rule | Where | Status | Evidence | Next check |
|---|---|---|---|---|---|
| SC1 | Before stating index status, check URL Inspection and a `site:` search, and say what each returned | 20, learn/04 | P (as a process rule) | Owner's standing rule after a wrong guess on 2026-12-12. Not a claim about Google | None |
| SC2 | In the first weeks the Pages (indexing) report can list pages as "crawled, currently not indexed" or show 0 indexed while URL Inspection and `site:` show them in Google | 20 | B | 3 sites on 2026-12-12 (4, 61 and 45 pages listed). Observation, 3 sites, 4 days. We do not know which view is right in every case | Re-check at weeks 4 and 8: does the report catch up? |
| SC3 | Do not rewrite titles from under about 4 weeks of data or under about 50 impressions per page | 20 | B | 14, 12 and 0 clicks in 4 days. Common practice, no outcome data of our own | Test one title change at week 4 on a page with 50+ impressions and under 2% CTR (T7) |
| SC4 | New pages with the exact question as the title ("what X am I in") reach positions 4 to 14 within days | 19 | B | Observation on one site, about 6 pages, 4 days. Positions may move | Re-check at week 8 |
| SC5 | Very competitive head terms sit at positions 40 to 80 on a new domain for weeks | 19 | B | Observation on three sites, 4 days | Re-check at week 12 |
| SC6 | First clicks on a new site come from long-tail, same-page keywords | 19 | B | Observation: most first clicks came from long, specific queries, 3 sites, 4 days | Re-check at week 8 |
| HM1 | Do not attach live hostnames to a new account before the final switch; keep the old zone until the new one is confirmed | 12 | A | Own incident 13 Dec 2026: attaching custom domains in a second account (pending zone) took the live site down for a few minutes until re-attached in the old account | Re-check next account move |
| HM2 | Cloudflare Registrar domains can move between accounts only after 10 days, and the move wipes old settings | 12 | A | Official Cloudflare docs, read 13 Dec 2026, and API field showing "domain_recently_registered" | Re-read docs before the next move |
