### agents/01-pick-the-job.md
- Map owner's words to job:
  - Niche/theme/new site → `rules/15` end-to-end, using `rules/03`
  - One keyword/page idea → `rules/03` stages 3–6, `rules/07`, `rules/18`, `templates/page-brief.md`
  - Existing site/app/folder/address → `rules/20`, then `rules/03` for gaps
  - "Optimize" with Search Console data → `rules/13`, `knowledge/HOW-TO-UPDATE.md`
  - Second language → `rules/09`
  - App (not website) → treat web presence as site; say so in brief
- Multiple fits → do broader one first; state chosen reading.

### rules/15-step-by-step-deliverables.md
- Steps 1–13 with deliverables:
  1. Read file; ask only unclear: goal, exclusions, language, local address, budget → `research/00-brief.md`
  2. Pick/test lane (stage 0) → `research/00-lane.md`
  3. Widen list (stage 1) → `research/01-candidates.csv`
  4. Bulk filter, two volume sources (stage 2) → `research/02-filtered.csv`, `research/calls.md`
  5. Read live results (stage 3) → `research/serp/<keyword>.md`
  6. Cluster by shared top-10 (stage 4) → `research/04-clusters.csv`
  7. Hard gates, scoring, chance, expected visits (stages 5–6) → `research/06-scored.csv`
  8. Wave plan; **pause: owner approves** → `research/07-wave-plan.md`
  9. Per page: rival study, plan X, write to section 7 rules → page files
  10. Build, test wrong paths (section 11); **pause: owner checks preview** → test report
  11. Outside tester, fix, re-test → `qa/outside-test.md`
  12. Launch in strict order (section 12), on owner's word "publish" → launch log
  13. After-launch checks (section 13) → `seo/after-launch-<date>.md`
- Owner away → keep working with recommended choices; say which. Ask only for purchases, account changes outside plan, outgoing messages, irreversible actions.
- Confidence marks: [Proven], [Consensus], [Our call].

### rules/03-keyword-workflow/README.md
- Stages in order, each ends with saved file:
  - `stage-0-pick-the-lane.md` — theme, test lane
  - `stage-1-widen-the-list.md` — candidates (1,000–5,000)
  - `stage-2-cheap-bulk-filter.md` — bulk volume filter, planning volume
  - `stage-3-read-the-results-page.md` — one live SERP per survivor
  - `stage-4-cluster.md` — one page per search need
  - `stage-5-hard-gates.md` — gates every keyword must pass
  - `stage-6-score-and-choose.md` — score, chance, hit rate goal
  - `stage-7-plan-the-waves.md` — wave 1 plan, approval

### rules/03-keyword-workflow/stage-0-pick-the-lane.md
- One theme, nameable in 3 words; start with 3–5 groups.
- Skip excluded topics (ask owner); skip medical/money-advice unless low-risk factual.
- Test lane before domain/build: ≥2 groups must show young or small winner sites on page one (stage 3).
- Check site type can win (e.g., local service without real address cannot win map pack).
- Deliverable: `research/00-lane.md` (theme, groups, exclusions, lane test result).

### rules/03-keyword-workflow/stage-1-widen-the-list.md
- Aim 1,000–5,000 candidates.
- Sources:
  1. Seeds + modifiers: calculator, checker, test, generator, converter, maker, template, cost, near me (only if truly local), for [audience], online, free, service
  2. Mine small winners: small/young sites on page one; list their top-10 keywords (most productive source)
  3. Free real-language: People Also Ask (logged out), Google autocomplete, Google Trends (5 years), Reddit/forums, YouTube suggestions, Bing Webmaster keyword research
  4. Uncommon seeds from small winners' keywords
  5. Keep trending zero-volume terms if real people ask; mark as bets (80% proven / 20% bets)
- Deliverable: `research/01-candidates.csv` with source column.

### rules/03-keyword-workflow/stage-2-cheap-bulk-filter.md
- Aim ~300 survivors.
- One bulk call per 700–1,000 keywords: volume, 12-month trend, difficulty, intent.
- Drop: brand/navigational, other meanings, other languages (unless targeted), excluded topics, <~50 searches/month on both sources unless clear need.
- Difficulty only to throw out worst (>~40); never to pick.
- Planning volume = lower of two sources (e.g., Google Ads vs clickstream). Look-alike wordings share one volume; never add.
- Deliverable: `research/02-filtered.csv`.

### rules/03-keyword-workflow/stage-3-read-the-results-page.md
- Per survivor, read one live SERP; record:
  - Page types: ≥3 of top 10 match your format; articles-only = risk
  - AI Overview/widget: none fully answers; if yes and satisfies, drop
  - SERP features: count ads, AI Overview, PAA, video, maps; more = fewer clicks
  - Weak domains: ≥2 of top 10 weak (low backlink rank/few linking sites); ≤3 strong
  - Young winners: site ≤24 months old, ≤~300 linking sites, on page one
  - Exact-match count: few in title+URL = under-targeted
  - Quality: old, slow, ad-heavy, thin, useful part buried
  - Forums/Reddit in top 5: weak spot unless people want many opinions
  - Local pack: see section 4 before proceeding
- Deliverable: one short note per cluster in `research/serp/<keyword>.md`.

### rules/03-keyword-workflow/stage-4-cluster.md
- Group keywords sharing ≥4 top-10 results; check merges by eye.
- Same page type ranks for two keywords → one page; different types → separate pages. Never one page per wording.
- Name page after clearest high-volume wording; others in "also called", headings, questions.
- Modifier not changing answer (device, city when same answer) never gets own page.
- Deliverable: `research/04-clusters.csv` (cluster, main keyword, other wordings, planning volume, page type).

### rules/03-keyword-workflow/stage-5-hard-gates.md
- Must pass all:
  1. Intent matches deliverable (do, check, buy, hire, compare), not just read
  2. No AI Overview/widget fully answers
  3. Not excluded/risky topic
  4. Can write: "Our page has X that the top three do not."
  5. Fits cost/tech limits (e.g., no paid API on page)
  6. Not near-copy of existing page

### rules/03-keyword-workflow/stage-6-score-and-choose.md
- Weighted score /100 [Our call]:
  - Weak page one: 25
  - Young/small winner on page one: 15
  - Quality gap + strong X: 15
  - Volume sources agree within ~2x: 15
  - Cluster planning volume: 10
  - Few SERP features, no AI Overview: 10
  - Trend flat/rising: 5
  - Difficulty 0–20: 5
- Chance of page one in ~9 months: start 8%; +4.5% per weak domain; −5% per extra strong domain; +7% per young winner; +5–10% if page one looks weak. Clamp 8–60%.
- Expected visits = cluster volume × 3–7% CTR × chance.
- Hit rate goal: ~60% chosen keywords reach page one (min 45%). >70% = filter too loose or biased sample.

### rules/03-keyword-workflow/stage-7-plan-the-waves.md
- Wave 1: 8–12+ pages across easy and harder tiers.
- Build sibling pages together; link to each other before outside links.
- Show owner one page with whole wave plan; approve before building.
- Deliverable: `research/07-wave-plan.md` (page list, URL, main keyword, also-called, X, volume, chance, expected visits, links in/out).

### rules/04-intent-local-vs-organic.md
- Local intent won with real verifiable local address + Google Business Profile; no fake address/location/reviews.
- No local address → can still win organic non-map spots: guides, tools, specialist, B2B, city pages with real local facts.
- City pages allowed only with real, different local content per city; name-swap only = doorway page; do not make.
- Read SERP to see intent Google believes: tool, service, article, shop, directory, map. Build only rewarded type unless clear X.
- Free templates/tools dominate → paid service page won't rank; use as supporting section.
- Shops/marketplaces dominate → state clearly what your page is to avoid wrong-visitor bounce.

### rules/05-near-copy-and-doorway.md
- Before planning: "Does Google show same pages for both keywords?" If yes, one page.
- Compare main text only (not header/footer/tiles/side links).
- Never many pages differing only by city, device, brand, wording.
- Never publish unchecked AI text; every sentence true, specific, useful.
- Each page needs own X, quick answer, questions, examples.
- Cannot pass near-copy test → stop and drop; stopped page = good result.

### tools/dataforseo.md
- Pay per call; MCP/API endpoint names differ; look up in tool list.
- Jobs and cheap methods:
  - Wide candidates: keyword suggestions/ideas per seed group, volume floor, limit
  - Bulk volume/trend/difficulty: keyword overview or Google Ads volume, 700–1,000 per call; never loop one at a time
  - Bulk difficulty: bulk keyword difficulty; only to discard >~40
  - Intent: search intent endpoint, bulk, one call for whole filtered list
  - Live SERP: organic live SERP, one per cluster, survivors only; record AI answer, widgets, page types
  - Weak/strong domains: bulk backlink ranks, whois overview; only page-one domains of survivors
  - Small winners: ranked keywords for small rival domain / keywords for site; best source
  - Second volume source: clickstream inside keyword overview; finalists only; plan with lower of Google Ads vs clickstream
  - Locations: locations endpoints; find country code once, reuse
  - Trends: trends explore; only when free Google Trends insufficient
- Rules:
  1. Log every call in `research/calls.md` (endpoint, main input, date, rows, rough cost)
  2. Save answer to `research/data/<stage>-<topic>.csv`/`.json` before reading
  3. Filter on server: volume floor, limit ≤100 rows, sort by volume
  4. "May have already executed" → never retry; check saved file and log first
  5. Trial/small balance can go negative without warning; check balance before large call; stop and report at budget
  6. Helpers never call same thing; split keyword list before helpers start
  7. No research round twice; refresh ≤once per 6 months
  8. YouTube search, transcripts, page parsing available for rival study only when needed

### tools/free-sources.md
- Use before any paid call:
  - Live results page: real test; logged-out private window, target country/language
  - People Also Ask: real questions, headings; open and expand
  - Google autocomplete: seed + each letter a–z
  - Google Trends: 5-year direction, seasonal shape, compare wordings; right country; relative not exact
  - Reddit/forums: real problems, words; note repeated questions
  - YouTube suggestions: real wordings, how-to demand
  - Bing Webmaster Tools keyword research: second demand source, free with account, after site added
  - Google Search Console: best post-launch; queries report, positions 2–20 first
  - Rival pages: what one page ranks for; headings, tables, features; match/beat
- No paid tools: same stages with free sources; planning volume from Trends (relative) + question/result counts; mark "unknown, relative only"; never invent numbers.
- Browser available → use for stage 3; record in `research/serp/<keyword>.md`. No browser → say so, mark "not tested", never guess.

### knowledge/evidence/01-research-method.md
- Status: P=PROVEN, B=BELIEVED, T=TESTING, D=DISPROVEN.
- R1: Live SERP decides, not difficulty scores — 01, 03 — P — 149 calculators: difficulty put 96% at 0–20, couldn't separate; experts agree — compare difficulty vs real positions after launch
- R2: Plan with lower of two volume sources — 03, 14 — P (gap), B (planning use) — headline 3–60+× clickstream (e.g., 40,500 vs 673) — compare planning volume vs real impressions week 12
- R3: Small/young winners on page one → new site can win — 01, 03 — B — 2026-registered sites, 9–41 linking sites, hundreds of page-one keywords (run 4) — T1
- R4: Cluster by ≥4 shared top-10 results — 03 — B — Google duplicates engineer; threshold 4 is ours — T6
- R5: Chance formula (8% base, +4.5%/weak domain, etc.) — 03 — T — own design, run 5, unchecked — T2
- R6: 60% hit rate goal, 45% min — 03 — T — run 4 held-out 57% — T1
- R7: Expected visits = volume × 3–7% CTR × chance — 03 — T — own estimate — T3
- R8: Free sources first, paid in fixed order — 14 — P — three sites, budget kept; trial credits ran negative when ignored — none
- R9: One SERP pull per cluster — 14 — P — saved calls, no info loss — none
- R10: Keyword suggestions endpoint, not broad ideas, for narrow lane — tools/dataforseo — P — ideas call returned generic head terms (BMI, GPA), wasted — recheck if tool changes
- R11: Mine small winners' keywords — 03 — P — most productive source in two runs — none
- R12: Second engine's results ≠ Google's — learn/03 — B — observed differences, not quantified — compare once with Google check
- R13: Seasonal keywords need launch ahead of peak — learn/03 — B — garden keywords peak Mar–Jun, fall 60–90% by Dec — check actual ramp

### knowledge/evidence/02-search-behavior.md
- S1: AI answers cut clicks on simple questions — 02 — B — studies: 35–61% click loss at position 1 — T4
- S2: Do-something pages keep more clicks — 02, 19 — B — Ahrefs + 13-site dataset — T4
- S3: AI features use Google's normal ranking systems — 02 — P — Google statement 1 Dec 2026; AI optimization guide May 2026 — none
- S4: Ranking and AI citation are different jobs; cover fan-out questions — 02 — B — reasoned from fan-out — T9
- S5: Bing matters because ChatGPT uses Bing — 02, 12 — B — Semrush report, not independently checked — T9
- S6: Structured data does not raise rankings or AI citations — 07 — P — Google guidance; Ahrefs 1,885-page test — none
- S7: FAQ rich results no longer shown — 07 — P — Google, May 2026 — none
- S8: Word count has almost no link to ranking or citation — 02, 06 — B — Ahrefs 174,000 pages — T5
- S9: Mass-made and copied pages harmful — 05 — P (duplicates), B (rest) — Google duplicates team; Sep 2026 spam update — none
- S10: First 100 words carry most AI citation weight — 07 — B — Surfer 40%, method not shown — T5