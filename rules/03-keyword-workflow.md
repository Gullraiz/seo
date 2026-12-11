# 3. Keyword research: the workflow

Work in stages. Each stage ends with a saved file. Free checks come before paid calls.

### Stage 0. Pick the lane

- One theme, nameable in three words. Start with 3 to 5 groups, not the whole niche.
- Skip topics you must not touch (ask the owner for the exclusion list; for example gambling, religion, adult content). Skip medical and money-advice topics unless the page is clearly low risk and factual.
- Test the lane before buying a domain or building: at least 2 of the groups must show young or small winner sites on page one (stage 3).
- Check whether the site type can win at all. Example: a local service without a real local address cannot win the map pack (see section 4).

**Deliverable:** `research/00-lane.md` (theme, groups, exclusions, lane test result).

### Stage 1. Widen the list (aim for 1,000 to 5,000 candidates)

1. **Seeds plus modifiers.** Seed nouns for each group, plus words that signal action: calculator, checker, test, generator, converter, maker, template, cost, near me (only if truly local), for [audience], online, free, service.
2. **Mine small winners.** Find small or young sites on page one, then list the keywords they rank in the top 10. This was our most productive source.
3. **Free real-language sources (no credits):** People Also Ask (logged out), Google autocomplete, Google Trends (5 years), Reddit and forum questions, YouTube suggestions, Bing Webmaster keyword research.
4. **Uncommon seeds:** take unusual words from small winners' keywords and use them as new seeds.
5. Keep trending terms even at zero volume if real people ask for them. Mark them as bets (rule of thumb: 80% proven demand, 20% bets).

**Deliverable:** `research/01-candidates.csv` with a column for source.

### Stage 2. Cheap bulk filter (aim for about 300)

- One bulk call per 700 to 1,000 keywords: volume, 12-month trend, difficulty, intent.
- Drop: brand and navigational terms, other meanings, other languages (unless you target them on purpose), excluded topics, and anything under about 50 searches a month on both sources unless it is a clear need.
- Use difficulty only to throw out the worst (above about 40). Never use it to pick.
- **Planning volume = the lower of two sources** (for example Google Ads volume and clickstream volume). Look-alike wordings ("cps test", "cps tester") share one volume in Google's data. Never add them up.

**Deliverable:** `research/02-filtered.csv`.

### Stage 3. Read the live results page (the real test)

For each survivor, read one live results page and record:

| Check | Good sign |
|---|---|
| Page types | At least 3 of the top 10 match the format you will build. Articles only is a chance if nobody has built a good version, but mark it as a risk |
| AI Overview or Google widget | None that fully answers the need. If one shows, ask: does it satisfy me? If yes, drop |
| SERP features | Count ads, AI Overview, People Also Ask, video, maps. More features means fewer clicks at the same rank |
| Weak domains | At least 2 of the top 10 are weak (low backlink rank or few linking sites), and no more than 3 are strong |
| Young winners | A site 24 months old or less, with about 300 or fewer linking sites, on page one |
| Exact-match count | How many of the top 10 have the exact keyword in title and URL. Few means under-targeted |
| Quality | Old, slow, ad-heavy, thin, or the useful part hidden below text |
| Forums or Reddit in the top 5 | A weak spot, unless people want many opinions |
| Local pack | If a map pack shows, see section 4 before going further |

**Deliverable:** one short note per cluster in `research/serp/<keyword>.md`.

### Stage 4. Cluster (one page per search need)

- Group keywords that share **4 or more top-10 results**. Check merges by eye.
- If the same kind of page ranks for two keywords, they share one page. If different kinds rank, they get separate pages. Never make one page per wording.
- Name the page after the clearest high-volume wording. The other wordings go in "also called", headings and questions.
- A modifier that does not change the answer (device, city when the answer is the same) never gets its own page.

**Deliverable:** `research/04-clusters.csv` (cluster, main keyword, other wordings, planning volume, page type).

### Stage 5. Hard gates (a keyword must pass all)

1. The intent matches what the page can deliver (do, check, buy, hire, compare), not just read.
2. No AI Overview or widget fully answers it.
3. Not an excluded or risky topic.
4. You can write one sentence: "Our page has X that the top three do not."
5. It fits the site's cost and tech limits (for example no paid API running on the page).
6. It is not a near-copy of a page you already have.

### Stage 6. Score and choose

Weighted score out of 100 [Our call]:

| Part | Points |
|---|---|
| Weak page one (weak domains, exact-match count, forums, thin pages) | 25 |
| Young or small winner on page one | 15 |
| Quality gap and a strong X | 15 |
| Volume sources agree within about 2 times | 15 |
| Cluster planning volume | 10 |
| Few SERP features, no AI Overview | 10 |
| Trend flat or rising | 5 |
| Difficulty 0 to 20 | 5 |

- **Chance of page one in about 9 months:** start at 8%, add 4.5% per weak domain, subtract 5% per extra strong domain, add 7% per young winner, add 5 to 10% if page one looks weak. Keep it between 8% and 60%.
- **Expected visits** = cluster volume x 3% to 7% click rate x that chance.
- **Hit rate goal:** about 60% of chosen keywords should reach page one (45% at the least). Above 70% means the filter is too loose or the sample is biased.

### Stage 7. Plan the waves

- Wave 1 covers 8 to 12 or more pages across easy and harder tiers, so Search Console shows the real ceiling.
- Build sibling pages together and link them to each other before chasing outside links.
- Show the owner one page with the whole wave plan to approve before building.

**Deliverable:** `research/07-wave-plan.md` (page list, URL, main keyword, also-called wording, X, volume, chance, expected visits, links in and out).

---

---
Part of the SEO rules in this repo. Section numbers match file numbers in `rules/`. Confidence marks: [Proven], [Consensus], [Our call].
