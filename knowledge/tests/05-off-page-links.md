# Tests: off-page and links (T15 to T18)

Run with the schedule in [TESTS-TO-RUN.md](../TESTS-TO-RUN.md). Record the answer in `knowledge/findings/` and update the rows in `evidence/09-off-page-links.md`.

| ID | Question | Data and measure | Pass sign | If it fails |
|---|---|---|---|---|
| T15 | Do a few real links change rank for long tail tool pages on a young site? | Search Console Links report weekly, plus position and impressions for the promoted pages against 5 similar pages with no outside links, week 4, 8, 12 | Promoted pages gain position or index faster than the comparison pages | Cut link work to listings only (OP17) |
| T16 | Which place types give visits, indexed links or both? | Link log: per place type, visits (Search Console referrers or analytics), whether the link was indexed, rel found | At least one place type gives followed or indexed links or visits above 20 | Stop the weakest place types (OP27) |
| T17 | Does an embed or cite box with a nofollow brand credit get used? | Count of placements found through the Links report and referrer data after 8 weeks, no more than one box per tool | Placements appear without any manual outreach | Remove the box (OP23) |
| T18 | Do junk links reach our sites, and do they matter? | Links report and Manual Actions at weeks 4, 8, 12 | Junk links appear and nothing bad happens | If a manual action appears, follow step 8b of the guide |

---
Part of: [Tests index](../TESTS-TO-RUN.md)
