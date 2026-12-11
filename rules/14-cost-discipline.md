# 14. Cost discipline for paid data tools

Credits run out quietly. These are hard rules.

1. **Free first.** Do the free checks (People Also Ask, autocomplete, Trends, a look at the live results page) before any paid call. Skip paid calls for keywords that already fail a free check.
2. **Keep one call log** (`research/calls.md`): one line per call with the endpoint, the main input and the date. **Read it before every call. Never repeat a logged call.**
3. **Save every result to a file before using it** (`research/data/<stage>-<topic>.csv` or `.json`). Later work reads files, not the API.
4. **Bulk endpoints only for lists:** overview, difficulty and intent calls take 700 to 1,000 keywords at once. Never loop one keyword at a time.
5. **Filter on the server:** volume floor, rank 10 or better, 100 rows or fewer, sorted by volume.
6. **Fixed order, cheap to expensive:** suggestions, then bulk overview and difficulty, then live results pages (survivors only), then domain rank and whois (only for domains on page one of survivors), then clickstream (finalists only), then historical results pages (final 10 only).
7. **One results page pull per cluster,** not per keyword. One pull serves all sibling pages.
8. **Parallel helpers never call the same thing.** Split the list before helpers start. Each helper works its own slice and appends to the shared log.
9. **Use scraping tools (such as Apify) only when the main SEO data tool cannot do the job.** They are a second bill. Check the price first.
10. **Never retry a call that answered "may have already executed".** Check the saved file and the log first.
11. **Budget:** about $5 to $10 for the keyword pass of a whole new site, and about $0.20 per page for that page's own study. Stop and report before going past either.
12. **Do research rounds once and save them.** Refresh only every 6 months.
13. **No tools available?** Use the free sources (People Also Ask, autocomplete, Trends, Reddit, Search Console, Bing, a browser reading the live results). The method stays the same, only slower.
14. **Cross-check one tool with another** where possible (for example Google Ads volume against clickstream volume). Plan with the lower number.

---

---
Part of the SEO rules in this repo. Section numbers match file numbers in `rules/`. Confidence marks: [Proven], [Consensus], [Our call].
