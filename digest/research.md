### agents/01-pick-the-job.md
- Map owner's words to job:
  - Niche/theme/new site → planning+keyword research for new site → `rules/15` end-to-end, using `rules/03`
  - One keyword/page idea → study keyword, plan one page → `rules/03` stages 3–6, `rules/07`, `rules/18`, `templates/page-brief.md`
  - Existing site/app/folder/live address → audit+optimize → `rules/20`, then `rules/03` for gaps
  - "Optimize" with Search Console data → review+improve → `rules/13`, `knowledge/HOW-TO-UPDATE.md`
  - Second language → multi-language plan → `rules/09`
  - App (not website) → treat web presence as site; say so in brief
- Multiple fits → do broader one first; state chosen reading

### rules/15-step-by-step-deliverables.md
- Step 1: Read file; ask owner only unclear: site goal, exclusions, language, local address, budget → `research/00-brief.md`
- Step 2: Pick+test lane (stage 0) → `research/00-lane.md`
- Step 3: Widen list from seeds, small winners, free sources (stage 1) → `research/01-candidates.csv`
- Step 4: Bulk filter with two volume sources (stage 2) → `research/02-filtered.csv`, `research/calls.md`
- Step 5: Read live results for survivors (stage 3) → `research/serp/<keyword>.md`
- Step 6: Cluster by shared top-10 results (stage 4) → `research/04-clusters.csv`
- Step 7: Hard gates, scoring, chance, expected visits (stages 5–6) → `research/06-scored.csv`
- Step 8: Wave plan one page; PAUSE: owner approves → `research/07-wave-plan.md`
- Step 9: Per page: rival study (match every useful rival feature, add one better), plan X, write to section 7 rules → page files
- Step 10: Build, test incl. wrong paths (section 11); PAUSE: owner checks preview → test report
- Step 11: Outside tester check, fix, re-test → `qa/outside-test.md`
- Step 12: Launch in strict order (section 12), on owner's word "publish" → launch log
- Step 13: After-launch checks (section 13) → `seo/after-launch-<date>.md`
- Owner away → keep working with recommended choices, say which; ask only for purchases, account changes outside plan, outgoing messages, irreversible actions
- Confidence marks: [Proven], [Consensus], [Our call]

### rules/03-keyword-workflow/README.md
- Stages in order, each ends with saved file; free checks before paid:
  - `stage-0-pick-the-lane.md` — choose theme, test lane
  - `stage-1-widen-the-list.md` — candidate list (1,000–5,000)
  - `stage-2-cheap-bulk-filter.md` — bulk volume filter, planning volume
  - `stage-3-read-the-results-page.md` — one live results page per survivor
  - `stage-4-cluster.md` — one page per search need
  - `stage-5-hard-gates.md` — gates every keyword must pass
  - `stage-6-score-and-choose.md` — score, chance of page one, hit rate goal
  - `stage-7-plan-the-waves.md` — plan wave 1, get approval

### rules/03-keyword-workflow/stage-0-pick-the-lane.md
- One theme, nameable in 3 words; start with 3–5 groups, not whole niche
- Skip excluded topics (ask owner; e.g., gambling, religion, adult); skip medical/money-advice unless low risk and factual
- Test lane before domain/building: ≥2 groups must show young or small winner sites on page one (stage 3)
- Check site type can win; local service without real local address cannot win map pack (section 4)
- Deliverable: `research/00-lane.md` (theme, groups, exclusions, lane test result)

### rules/03-keyword-workflow/stage-1-widen-the-list.md
- Aim 1,000–5,000 candidates
- 1. Seeds + modifiers: calculator, checker, test, generator, converter, maker, template, cost, near me (only if truly local), for [audience], online, free, service
- 2. Mine small winners: find small/young sites on page one, list keywords they rank top 10; most productive source
- 3. Free real-language sources (no credits): People Also Ask (logged out), Google autocomplete, Google Trends (5 years), Reddit/forum questions, YouTube suggestions, Bing Webmaster keyword research
- 4. Uncommon seeds: unusual words from small winners' keywords as new seeds
- 5. Keep trending terms at zero volume if real people ask; mark as bets (80% proven demand, 20% bets)
- Deliverable: `research/01-candidates.csv` with source column

### rules/03-keyword-workflow/stage-2-cheap-bulk-filter.md
- Aim ~300 survivors
- One bulk call per 700–1,000 keywords: volume, 12-month trend, difficulty, intent
- Drop: brand/navigational, other meanings, other languages (unless targeted), excluded topics, <~50 searches/month on both sources unless clear need
- Difficulty only to throw out worst (>~40); never use to pick
- Planning volume = lower of two sources (e.g., Google Ads volume and clickstream); look-alike wordings share one volume; never add
- Deliverable: `research/02-filtered.csv`

### rules/03-keyword-workflow/stage-3-read-the-results-page.md
- For each survivor, read one live results page; record:
  - Page types: ≥3 of top 10 match format you'll build; articles-only = risk
  - AI Overview/widget: none fully answers; if yes and satisfies, drop
  - SERP features: count ads, AI Overview, PAA, video, maps; more features = fewer clicks at same rank
  - Weak domains: ≥2 of top 10 weak (low backlink rank/few linking sites), ≤3 strong
  - Young winners: site ≤24 months old, ≤~300 linking sites, on page one
  - Exact-match count: few in title+URL = under-targeted
  - Quality: old, slow, ad-heavy, thin, useful part hidden
  - Forums/Reddit in top 5: weak spot unless people want many opinions
  - Local pack: see section 4 before going further
- Deliverable: one short note per cluster in `research/serp/<keyword>.md`

### rules/03-keyword-workflow/stage-4-cluster.md
- Group keywords sharing ≥4 top-10 results; check merges by eye
- Same kind of page ranks for two keywords → one page; different kinds → separate pages; never one page per wording
- Name page after clearest high-volume wording; others in "also called", headings, questions
- Modifier that doesn't change answer (device, city when answer same) never gets own page
- Deliverable: `research/04-clusters.csv` (cluster, main keyword, other wordings, planning volume, page type)

### rules/03-keyword-workflow/stage-5-hard-gates.md
- All must pass:
  1. Intent matches what page can deliver (do, check, buy, hire, compare), not just read
  2. No AI Overview/widget fully answers
  3. Not excluded or risky topic
  4. Can write one sentence: "Our page has X that the top three do not."
  5. Fits site's cost/tech limits (e.g., no paid API running on page)
  6. Not near-copy of existing page

### rules/03-keyword-workflow/stage-6-score-and-choose.md
- Weighted score /100 [Our call]:
  - Weak page one (weak domains, exact-match count, forums, thin pages): 25
  - Young/small winner on page one: 15
  - Quality gap + strong X: 15
  - Volume sources agree within ~2x: 15
  - Cluster planning volume: 10
  - Few SERP features, no AI Overview: 10
  - Trend flat/rising: 5
  - Difficulty 0–20: 5
- Chance of page one in ~9 months: start 8%, +4.5% per weak domain, −5% per extra strong domain, +7% per young winner, +5–10% if page one looks weak; clamp 8%–60%
- Expected visits = cluster volume × 3–7% CTR × chance
- Hit rate goal: ~60% chosen keywords reach page one (min 45%); >70% = filter too loose or biased sample

### rules/03-keyword-workflow/stage-7-plan-the-waves.md
- Wave 1: 8–12+ pages across easy and harder tiers, so Search Console shows real ceiling
- Build sibling pages together, link to each other before outside links
- Show owner one page with whole wave plan to approve before building
- Deliverable: `research/07-wave-plan.md` (page list, URL, main keyword, also-called wording, X, volume, chance, expected visits, links in/out)

### rules/04-intent-local-vs-organic.md
- Local intent ("near me", "[service] [city]", map pack/local listings) won with real verifiable local address + Google Business Profile; without, won't win map pack; never fake address/location/reviews
- No local address → can still win organic non-map spots: guides, tools, specialist pages, B2B, city pages with real local facts
- City pages allowed only with real, different local content per city (rules, fees, forms, offices, examples); name-swap only = doorway page; don't make
- Read results page to see intent Google believes: tool, service, article, shop, directory, map; build only page type Google rewards unless clear X
- Results mostly free templates/tools → paid service page won't rank; use keyword as supporting section
- Results mostly shops/marketplaces → state clearly what page is (e.g., "a design service") to avoid wrong-visitor bounce

### rules/05-near-copy-and-doorway.md
- Before planning page: "Does Google show same pages for both keywords?" If yes, one page
- Compare main text only for near-copies (not header, footer, tiles, side links)
- Never produce many pages differing only by city, device, brand, wording
- Never publish AI text unchecked; every sentence true, page-specific, useful
- Each page needs own X, own quick answer, own questions, own examples
- Page failing near-copy test → stop and drop; stopped page = good result

### tools/dataforseo.md
- Pay per call; cost rules matter; endpoint names differ API vs MCP; look up in tool list
- Jobs and cheap way:
  - Wide candidate list: keyword suggestions/ideas per seed group, volume floor + limit; one pull per group, sorted by volume
  - Bulk volume/trend/difficulty: keyword overview or Google Ads search volume, 700–1,000 keywords per call; never loop one at a time
  - Bulk difficulty: bulk keyword difficulty; only to throw out worst (>~40)
  - Intent: search intent endpoint, bulk; one call for whole filtered list
  - Live results page: organic live SERP, one per cluster, survivors only; one pull serves all sibling keywords; record AI answer, widgets, page types
  - Weak/strong domains: bulk backlink ranks, whois overview; only for domains on page one of survivors
  - Small winners: ranked keywords for small rival domain, or keywords for site; best source of new ideas
  - Second volume source: clickstream data (inside keyword overview); finalists only; plan with lower of Google Ads and clickstream
  - Locations: locations endpoints; find country code once, reuse
  - Trends: trends explore; only when free Google Trends insufficient
- Rules:
  1. Log every call in `research/calls.md` (endpoint, main input, date, rows, rough cost)
  2. Save answer to `research/data/<stage>-<topic>.csv` or `.json` before reading
  3. Filter on server: volume floor, limit ≤100 rows, sort by volume
  4. "May have already executed" call never retried; check saved file and log first
  5. Trial/small balance can go negative without warning; check balance before large call; stop and report at budget
  6. Helpers never call same thing; split keyword list before helpers start
  7. Don't run research round twice; refresh once per 6 months max
  8. YouTube search, transcripts, page parsing available; use for rival study only when needed

### tools/free-sources.md
- Use before any paid call:
  - Live results page: real test (page types, AI answer, widgets, weak sites); logged-out private window, target country/language
  - People Also Ask: real questions, headings; open and expand, note questions
  - Google autocomplete: real wordings; type seed, then each letter a–z after it
  - Google Trends: direction over 5 years, seasonal shape, compare two wordings; right country; rising/falling, not exact volume
  - Reddit/forums: real problems and words; note repeated questions
  - YouTube suggestions: real wordings, how-to demand; type seed in search box
  - Bing Webmaster Tools keyword research: second demand source, free with account; after site added
  - Google Search Console: best source after launch; queries report, positions 2–20 first
  - Rival pages: what one page allowed to rank for; read headings, tables, features; note what to match/beat
- No paid tools: run same stages with free sources; planning volume from Trends (relative) + number of questions/results; mark volume "unknown, relative only"; don't invent numbers
- Browser reading live results: use for stage 3; record page types/features in `research/serp/<keyword>.md`; if can't open live results, say so and mark keyword "not tested"

### knowledge/evidence/01-research-method.md
- Status key: P=PROVEN, B=BELIEVED, T=TESTING, D=DISPROVEN
- R1: Live results page decides, not difficulty scores | rules 01, 03 | P | 149 calculators: difficulty put 96% at 0–20, couldn't separate; experts agree | Compare difficulty with real positions after launch
- R2: Plan with lower of two volume sources | 03, 14 | P (gap), B (planning use) | Headline volume 3–60+× clickstream (e.g., 40,500 vs 673) | Compare planning volume with real impressions at week 12
- R3: Small/young winners on page one mean new site can win | 01, 03 | B | Sites registered 2026, 9–41 linking sites, held hundreds of page-one keywords (run 4) | Do our pages reach page one faster in tiers with young winners? (T1)
- R4: Cluster by ≥4 shared top 10 results | 03 | B | Google duplicates engineer: near-copies grouped; threshold 4 is ours | Check Search Console: merged pages get all wordings; any two pages compete for one query (T6)
- R5: Chance of page one formula (8% base, +4.5%/weak domain, etc.) | 03 | T | Own design, run 5; not checked vs outcomes | Predicted vs actual page one rate (T2)
- R6: 60% hit rate goal, 45% minimum | 03 | T | Run 4 held-out hit rate 57%; not checked on live pages | T1
- R7: Expected visits = volume × 3–7% CTR × chance | 03 | T | Own estimate | T3
- R8: Free sources first, then paid in fixed order | 14 | P | Followed on 3 sites; spend within budget; trial credits ran negative when ignored | None
- R9: One results page pull per cluster | 14 | P | Saved large share of calls, no info loss | None
- R10: Use keyword suggestions endpoint, not broad ideas, for narrow lane | tools/dataforseo | P | One ideas call returned generic head terms (BMI, GPA), wasted | Recheck if tool changes
- R11: Mine small winners' keywords | 03 | P | Most productive source in two runs | None
- R12: Second search engine's results are not Google's | learn/03 | B | Observed differences in one cross-check; not quantified | Compare once with Google check
- R13: Seasonal keywords need launch ahead of peak | learn/03 | B | Garden keywords peak Mar–Jun, fall 60–90% by Dec (Trends+volume) | Check actual ramp on our pages

### knowledge/evidence/02-search-behavior.md
- S1: AI answers cut clicks on simple questions | 02 | B | Studies: 35–61% click loss at position 1; numbers differ | Our CTR on pages with AI Overview (T4)
- S2: Do-something pages keep more clicks | 02, 19 | B | Ahrefs + 13-site dataset; not seen on our sites | T4
- S3: AI features use Google's normal ranking systems | 02 | P | Google statement 1 Dec 2026 (secondhand); Google AI optimization guide May 2026 | None
- S4: Ranking and AI citation are different jobs; cover fan-out questions | 02 | B | Mixed numbers; reasoned from fan-out | Check Search Console and Bing AI reports (T9)
- S5: Bing matters because ChatGPT uses Bing | 02, 12 | B | Semrush report; not independently checked | Bing AI query topics after launch (T9)
- S6: Structured data does not raise rankings or AI citations | 07 | P | Google guidance; Ahrefs test of 1,885 pages | None
- S7: FAQ rich results no longer shown | 07 | P | Google, May 2026 | None
- S8: Word count has almost no link to ranking or citation | 02, 06 | B | Ahrefs, 174,000 pages | Compare our short vs long pages (T5)
- S9: Mass-made and copied pages are harmful | 05 | P (duplicates), B (rest) | Google duplicates team; Sep 2026 spam update | None
- S10: First 100 words carry most AI citation weight | 07 | B | Vendor data (Surfer, 40%); method not shown | T5