# 21. Moving a live site to another hosting account

Do this only with a plan. A move done badly causes downtime, and downtime in front of crawlers costs trust.

1. Check the domain registration first. With Cloudflare Registrar the registration can only be moved to another Cloudflare account when the domain is more than 10 days old, and the move wipes the old account's settings. A new domain may have to wait. [Proven: official docs]
2. Build the new setup completely before touching anything live: add the site to the new account, copy every DNS record (search console verification, mail, SPF, DKIM), the redirect rules, TLS settings and mail forwarding, and deploy the site on a test address.
3. **HARD RULE: never** attach the live hostnames to the new account's Worker while the old account still serves the site. Attaching a hostname as a custom domain in one account re-points that hostname for everyone, even when the new zone is still "pending". It took a live site offline for a few minutes on our test. Undo is to attach the hostname again in the old account. [Proven: our own incident, 13 Dec 2026]
4. Keep the old zone and Worker until the new one is confirmed working. Delete the old one only after the owner agrees.
5. Keep URLs, redirects, robots.txt, sitemap and the search console verification record identical. After the move, check the apex, the www redirect, a deep page, a 404 page, the sitemap, and mail.
6. A duplicate test address (such as a workers.dev address) can be crawled. Turn it off when testing is done.

Evidence rows: HM1 and HM2 in `knowledge/evidence/08-hosting-moves.md`. Launch order is in `rules/12-launch-order.md`.

---
Part of the SEO rules in this repo. Confidence marks: [Proven], [Consensus], [Our call].
