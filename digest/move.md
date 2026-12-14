### rules/21-moving-site-between-hosts.md
- Only move with a plan; downtime costs crawler trust.
- Check domain registration first. Cloudflare Registrar: move between accounts only if domain >10 days old; move wipes old account settings. New domain may wait. [Proven: official docs]
- Build new setup fully before touching live: add site to new account, copy every DNS record (search console verification, mail, SPF, DKIM), redirect rules, TLS settings, mail forwarding; deploy site on test address.
- HARD RULE: never attach live hostnames to new account's Worker while old account still serves site. Attaching custom domain in one account re-points hostname for everyone, even when new zone "pending". Caused live site offline few minutes. Undo: attach hostname again in old account. [Proven: own incident, 13 Dec 2026]
- Keep old zone and Worker until new confirmed working. Delete old only after owner agrees.
- Keep URLs, redirects, robots.txt, sitemap, search console verification record identical. After move check: apex, www redirect, deep page, 404 page, sitemap, mail.
- Duplicate test address (e.g., workers.dev) can be crawled. Turn off when testing done.
- Evidence rows: HM1, HM2 in `knowledge/evidence/08-hosting-moves.md`. Launch order: `rules/12-launch-order.md`.
- Confidence marks: [Proven], [Consensus], [Our call].

### knowledge/evidence/08-hosting-moves.md
- Status key: P = PROVEN, B = BELIEVED, T = TESTING, D = DISPROVEN (see EVIDENCE.md).
- HM1 | Rule: Do not attach live hostnames to new account before final switch; keep old zone until new confirmed | Where: 12, 21 | Status: B | Evidence: Own incident 13 Dec 2026: attaching custom domains in second account (pending zone) took live site down few minutes until re-attached in old account | Next check: Re-check next account move
- HM2 | Rule: Cloudflare Registrar domains move between accounts only after 10 days; move wipes old settings | Where: 12, 21 | Status: P | Evidence: Official Cloudflare docs, read 13 Dec 2026; API field "domain_recently_registered" | Next check: Re-read docs before next move