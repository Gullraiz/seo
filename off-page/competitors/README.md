# Competitor backlink analysis (index)

Pulled 2026-12-13 with DataForSEO Backlinks (bulk ranks, bulk referring domains, bulk page summary, referring domains, anchors, domain intersection). About 25 calls, well under one dollar. Raw numbers are in the owner's project folder, not here. Rivals are public sites. Our own sites are left out of this repo on purpose.

| File | What it holds |
|---|---|
| [01-numbers-by-lane.md](01-numbers-by-lane.md) | Referring domains, nofollow share, size classes |
| [02-device-tests-lane.md](02-device-tests-lane.md) | Click speed, mouse, keyboard, dead pixel, mic and screen test rivals |
| [03-location-tools-lane.md](03-location-tools-lane.md) | Coordinates, maps, zip, distance and quiz rivals |
| [04-home-calculators-lane.md](04-home-calculators-lane.md) | Concrete, gravel, tile, deck and other calculator rivals |
| [05-junk-network.md](05-junk-network.md) | The spam network that links to every site |
| [06-gaps-and-realistic-links.md](06-gaps-and-realistic-links.md) | What we can honestly get, and what we cannot copy |

## How to repeat this for a new site (about 10 calls)

1. List 10 to 15 domains from the live results pages of your keywords (step 3 of the keyword workflow). Add 2 or 3 big names.
2. One `bulk_ranks` call and one `bulk_referring_domains` call for all of them. Save both. Our own domain goes in too, as the zero line.
3. One `bulk_pages_summary` call for the small and mid rivals. Read: referring domains, nofollow share, TLD mix, platform types, link positions, spam score, broken backlinks.
4. For two or three small rivals that rank: `referring_domains` sorted by rank with a floor (rank above 150), and `anchors` sorted by backlinks. Read the anchors: real brand and page titles are earned, ad text is bought.
5. One `domain_intersection` of three rivals in the same lane. Domains that link to all three and are not junk are real prospects.
6. Log every call in the project call log first (read it before calling). Backlink data is thin for new domains, so do not use it to judge a site younger than 6 months.

Limit: DataForSEO sees only the links it crawled. Our own domains showed 0 referring domains on 2026-12-13, while Search Console is the truth for our own links.

---
Part of: [Off-page SEO](../README.md)
