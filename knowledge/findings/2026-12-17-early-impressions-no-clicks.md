# 2026-12-17. Early impressions with zero clicks (new calculator site, day 9)

- Source: Search Console, 28 day view, 8 days of data, one new tool site (calculators); live results checked in the same browser. Report is in that site's repo.
- Finding: 4.1K impressions, 0 clicks, average position 34. Two head queries made 31 percent of impressions at position 4 to 5 for four days (all desktop, US), then fell out of the visible results by day 8. Position 4 with zero clicks is not a CTR problem: the page was not in a normal result list when checked. Everything else was position 30 or worse, or 10 to 25 with under 30 impressions.
- Rules affected: rules/22 (early data), SC2.
- Change: added a "what to check first" line to rules/22 (see below). No rule removed. Cause of the early top slot is NOT proven (AI Overview link, new page test slot and rank tools are all guesses).
- Confidence: one site, 8 days. Low.
- Next check: same views on day 12 and day 15. If the head queries stay near zero, the early slot was temporary.

Mistake to avoid: scripted Google result fetches (about 30 requests in 2 minutes from the owner's Chrome) triggered a "unusual traffic" captcha and stopped the check. Check at most a handful of queries by hand, or use a paid results API. Never try to pass the captcha.
