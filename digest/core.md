### agents/04-hard-rules.md
- Live results page decides, not difficulty scores.
- Two demand sources: plan with lower number.
- No fake reviews, ratings, counters, dates, addresses, authors.
- No near-copy, doorway, scaled pages.
- Free checks before paid calls. Read call log before every paid call. Never pull same data twice. Save every result to file.
- Never submit to Google/Bing before testing finished. Never publish without owner's word "publish".
- Plain words. No long dashes. Short answers.
- Owner away: keep working with recommended choice, say which one taken. Ask only for purchases, account changes outside plan, outgoing messages, irreversible actions.

### rules/16-never-list.md
- No fake/paid reviews, ratings, stars, awards, case studies, authors, counters, "people viewing" numbers, urgency timers.
- No bumped dates or "last updated" with no real change.
- No keyword stuffing, hidden text, keyword lists, keywords meta tag.
- No near-copy, doorway, scaled pages. No city/device/wording pages with same answer.
- No unchecked AI text. No wrong/unsourced numbers.
- No popups, exit popups, full-screen interstitials, push prompts, back-button tricks, auto-playing media, fixed ads.
- No ads above/beside main content or at launch. Ads later, labeled, never close to main tool/content.
- No made-up address, location, business listing, fake Google Business Profile.
- No link schemes, bought links, self-inserted listicles, undisclosed forum seeding.
- No submitting to Google/Bing before testing finished. No publishing without owner's word.
- No changing live URL. If unavoidable: 301 redirect old→new, update every link and sitemap entry.
- No picking keywords by volume/difficulty alone. No AI guessing difficulty/ranking chances: AI has no live data; use only to group, edit, spot gaps.
- No paid APIs/AI costs on site when plan says zero cost.
- No topics owner excluded.
- Confidence marks: [Proven], [Consensus], [Our call].

### rules/14-cost-discipline.md
1. Free first: PAA, autocomplete, Trends, live results page before any paid call. Skip paid for keywords failing free check.
2. One call log `research/calls.md`: one line per call with endpoint, main input, date. Read before every call. Never repeat logged call.
3. Save every result to file before using: `research/data/<stage>-<topic>.csv` or `.json`. Later work reads files, not API.
4. Bulk endpoints only for lists: overview, difficulty, intent take 700–1,000 keywords at once. Never loop one keyword at a time.
5. Filter on server: volume floor, rank 10 or better, 100 rows or fewer, sorted by volume.
6. Fixed order cheap→expensive: suggestions → bulk overview+difficulty → live results pages (survivors only) → domain rank+whois (only domains on page one of survivors) → clickstream (finalists only) → historical results pages (final 10 only).
7. One results page pull per cluster, not per keyword. One pull serves all sibling pages.
8. Parallel helpers never call same thing. Split list before helpers start. Each helper works own slice, appends to shared log.
9. Scraping tools (Apify) only when main SEO data tool cannot do job. Second bill. Check price first.
10. Never retry call that answered "may have already executed". Check saved file and log first.
11. Budget: ~$5–$10 for keyword pass of whole new site; ~$0.20 per page for that page's own study. Stop and report before going past either.
12. Research rounds once, save. Refresh only every 6 months.
13. No tools available: use free sources (PAA, autocomplete, Trends, Reddit, Search Console, Bing, browser reading live results). Method same, slower.
14. Cross-check one tool with another where possible (e.g., Google Ads volume vs clickstream volume). Plan with lower number.

### knowledge/EVIDENCE.md
- Last review: 2026-12-11. One row per rule in topic files. "Where" names file in `rules/`.
- Honesty note: three sites days old. No rule checked against own ranking outcomes. "PROVEN" = Google said it or own data analysis showed it, not shown to raise rankings on own sites. Ranking-outcome checks in `TESTS-TO-RUN.md`.
- Status key: P=PROVEN, B=BELIEVED, T=TESTING, D=DISPROVEN.
- Topic files:
  - `evidence/01-research-method.md`: R1–R13, how to research keywords
  - `evidence/02-search-behavior.md`: S1–S10, search/AI answers/clicks behavior
  - `evidence/03-on-page-technical.md`: P1–P15, on-page and technical
  - `evidence/04-page-tool-design.md`: D1–D7, page and tool design
  - `evidence/05-local-service-language.md`: L1–L5, local/service/second-language sites
  - `evidence/06-process-cost.md`: C1–C6, process/cost/launch habits
  - `evidence/07-search-console-index.md`: SC1–SC8, Search Console and index checks
  - `evidence/08-hosting-moves.md`: HM1, HM2, moving site between hosting accounts
  - `evidence/09-off-page-links.md`: OP1–OP52, off-page and links
- Adding rule: add row to topic file, next free ID in prefix. If no file fits, start new `evidence/NN-topic.md`, new ID prefix, add line to table. Keep each file under ~4 KB. See `HOW-TO-UPDATE.md`.

### knowledge/RETIRED.md
- Never delete a rule without writing it here first.
- Table: Date | Rule | Why retired | Evidence | Replaced by. Currently (none yet).
- Entry format: date, old rule in original words, evidence that killed it (numbers or link), what to do instead. Also note weak outside rules tested, so no builder tries again.