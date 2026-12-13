# Evidence: moving a site between hosting accounts (HM1, HM2)

"Where" names the file in `rules/` that states the rule. Status key: P = PROVEN, B = BELIEVED, T = TESTING, D = DISPROVEN (see [EVIDENCE.md](../EVIDENCE.md)).

| ID | Rule | Where | Status | Evidence | Next check |
|---|---|---|---|---|---|
| HM1 | Do not attach live hostnames to a new account before the final switch; keep the old zone until the new one is confirmed | 12, 21 | B | Own incident 13 Dec 2026: attaching custom domains in a second account (pending zone) took the live site down for a few minutes until re-attached in the old account | Re-check next account move |
| HM2 | Cloudflare Registrar domains can move between accounts only after 10 days, and the move wipes old settings | 12, 21 | P | Official Cloudflare docs, read 13 Dec 2026, and API field showing "domain_recently_registered" | Re-read docs before the next move |

---
Part of: [Evidence index](../EVIDENCE.md)
