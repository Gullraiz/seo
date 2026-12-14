### tools/apify.md
- Use only when main SEO data tool cannot do the job.
- Worth it when: scraping rival page list/directory no SEO tool covers; Google Maps listings for local research; reading many live pages for facts a source table lacks.
- Habits:
  1. Check actor price and run a 5–10 item test first.
  2. Set a spend limit on every run.
  3. Ask owner before any non-tiny run.
  4. Save dataset to `research/data/`; log run (actor, input, date, items, cost).
  5. Respect terms and robots rules. Never scrape personal data. Never use scraped text as own page text.
  6. Never repeat a logged run; read saved file instead.

### tools/free-sources.md
- Use before any paid call.
- Sources:
  - Live results page: real test (page types, AI answer, widgets, weak sites); search logged-out, private window, target country and language.
  - People Also Ask: real questions, headings; open and expand, note questions.
  - Google autocomplete: real wordings; type seed, then each letter a–z after it.
  - Google Trends: direction over 5 years, seasonal shape, compare two wordings; set correct country; use for rising/falling, not exact volume.
  - Reddit and forums: real problems and words; note repeated questions.
  - YouTube suggestions: real wordings, how-to demand; type seed in search box.
  - Bing Webmaster Tools keyword research: second demand source, free with account; use after site added.
  - Google Search Console: best source after launch; queries report, positions 2–20 first.
  - Rival pages: what one page may rank for; read headings, tables, features; note what to match and beat.
- No paid tools: run same stages; volume from Trends (relative) plus question/result counts; mark volume "unknown, relative only"; never invent numbers.
- Browser reading live results: use for stage 3; record page types and features in `research/serp/<keyword>.md`; if no browser, say so and mark keyword "not tested"; never guess.