### tools/apify.md
- Use only when main SEO data tool cannot do the job.
- Worth it when: scraping rival's page list/directory no SEO tool covers; Google Maps listings for local research; reading many live pages for facts a source table lacks.
- Habits:
  1. Check actor's price and run a small test first (5–10 items).
  2. Set a spend limit on every run.
  3. Ask owner before any run that is not tiny.
  4. Save dataset to `research/data/` and log run (actor, input, date, items, cost).
  5. Respect site terms and robots rules. Never scrape personal data. Never use scraped text as own page text.
  6. Never repeat a logged run. Read saved file instead.

### tools/free-sources.md
- Use before any paid call.
- Sources:
  - Live results page: real test; page types, AI answer, widgets, weak sites. Search logged-out, private window, target country and language.
  - People Also Ask: real questions, headings. Open and expand; note questions.
  - Google autocomplete: real wordings. Type seed, then each letter a–z after it.
  - Google Trends: direction over 5 years, seasonal shape, compare two wordings. Set right country. Use for rising/falling, not exact volume.
  - Reddit and forums: real problems and words. Search topic; note repeated questions.
  - YouTube suggestions: real wordings, how-to demand. Type seed in search box.
  - Bing Webmaster Tools keyword research: second demand source, free with account. Use after site added.
  - Google Search Console: best source after launch. Queries report, positions 2–20 first.
  - Rival pages: what one page is allowed to rank for. Read headings, tables, features. Note what to match and beat.
- No paid tools: run same stages. Volume from Trends (relative) plus number of questions and results. Mark volume "unknown, relative only" in files. Do not invent numbers.
- Browser reading live results: use for stage 3. Record page types and features in `research/serp/<keyword>.md`. If cannot open live results, say so and mark keyword "not tested" instead of guessing.