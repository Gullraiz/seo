### rules/03-keyword-workflow/stage-4-cluster.md
- Group keywords sharing ≥4 top-10 results; check merges by eye.
- Same page type ranks for two keywords → one page; different types → separate pages. Never one page per wording.
- Name page after clearest high-volume wording; other wordings → "also called", headings, questions.
- Modifier not changing answer (device, city when answer same) never gets own page.
- Deliverable: `research/04-clusters.csv` (cluster, main keyword, other wordings, planning volume, page type).

### rules/03-keyword-workflow/stage-5-hard-gates.md
- Keyword must pass ALL:
  1. Intent matches page deliverable (do, check, buy, hire, compare), not just read.
  2. No AI Overview or widget fully answers it.
  3. Not excluded or risky topic.
  4. Can write: "Our page has X that the top three do not."
  5. Fits site cost/tech limits (e.g., no paid API on page).
  6. Not near-copy of existing page.

### rules/03-keyword-workflow/stage-6-score-and-choose.md
- Weighted score /100 [Our call]:
  - Weak page one (weak domains, exact-match count, forums, thin pages): 25
  - Young or small winner on page one: 15
  - Quality gap + strong X: 15
  - Volume sources agree within ~2x: 15
  - Cluster planning volume: 10
  - Few SERP features, no AI Overview: 10
  - Trend flat or rising: 5
  - Difficulty 0–20: 5
- Chance of page one in ~9 months: start 8%; +4.5% per weak domain; −5% per extra strong domain; +7% per young winner; +5–10% if page one looks weak. Clamp 8–60%.
- Expected visits = cluster volume × 3–7% CTR × chance.
- Hit rate goal: ~60% chosen keywords reach page one (≥45% minimum). >70% = filter too loose or biased sample.

### rules/03-keyword-workflow/stage-7-plan-the-waves.md
- Wave 1: 8–12+ pages across easy and harder tiers.
- Build sibling pages together; interlink before external links.
- Owner approves one page with whole wave plan before building.
- Deliverable: `research/07-wave-plan.md` (page list, URL, main keyword, also-called wording, X, volume, chance, expected visits, links in/out).

### rules/05-near-copy-and-doorway.md
- Before planning: "Does Google show same pages for both keywords?" If yes → one page.
- Compare main text only for near-copies (exclude header, footer, tiles, side links).
- Never produce many pages differing only by city, device, brand, wording.
- Never publish unchecked AI text; every sentence true, page-specific, useful.
- Each page needs own X, quick answer, questions, examples.
- If page fails near-copy test → stop and drop it. Stopped page = good result.
- Confidence marks: [Proven], [Consensus], [Our call].