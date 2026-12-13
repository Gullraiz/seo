# What we could not check, and what to do next

| Limit | Effect | Next step |
|---|---|---|
| Reddit blocked every tool we have (Claude browser, Chrome through the extension, the Apify web browser actor, page fetch) on 2026-12-13 | No Reddit success or failure stories were read first hand. OP37 rests on one Indie Hackers write-up | Owner reads a subreddit's rules and pastes them. Retry with a paid Reddit scraper actor only if the owner agrees to the cost |
| Hacker News search through the Algolia API returned nothing | No HN case studies read | Read specific Show HN threads by link |
| We did not open the pages that link to rivals | Link types and positions come from the API fields, not from reading the pages | Open 5 linking pages per rival lane before outreach (step 6) |
| Backlink data on a young domain is thin | Do not judge our own links with DataForSEO. Use Search Console | Run the weekly Links report |
| Practitioner sources are small single-author tests | OP27, OP39 are BELIEVED only | Tests T15 and T16 on our own link log |
| The leak article is an interpretation | OP15 is BELIEVED only | Do not build on it |
| Rival pages that "rank because of links" cannot be proven from this data | We cannot separate links from page quality | T15 compares our rank growth with link growth at week 12 |

Tool notes for builders: DataForSEO backlink endpoints return very large JSON for intersection calls (100 KB for 40 rows). Save the file, read it with a script, and set a filter such as rank above 150 or spam score below 30. Apify's web browser actor returned empty text for Reddit, Quora and Quizlet (HTTP 403).

---
Part of: [Off-page SEO](README.md)
