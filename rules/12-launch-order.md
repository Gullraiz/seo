# 12. Launch order (strict)

Do these in exactly this order. Never submit a site that is not fully tested.

1. **Test everything.** Chrome, Firefox, Safari, Edge (use what is available and say what was not); phone widths down to 360 px with no sideways scroll; Lighthouse and PageSpeed (LCP, INP, CLS, accessibility, SEO); link check; schema and hreflang validators; forms and contact paths really deliver; every page readable without scripts; near-copy check; outside tester.
2. **Publish the site live** (remove `noindex`, fill the sitemap) only when the owner says "publish".
3. **Google Search Console:** add the property (domain property if possible), verify, submit `sitemap.xml`, request indexing for the key pages.
4. **Bing Webmaster Tools:** use **"Import from Google"** (not manual add with DNS verification), then submit the sitemap there too. Set up IndexNow.
5. **Contact email:** make sure the site's contact address really reaches the owner (forward it to their main inbox).
6. **Leave the site alone.** Do not keep editing live pages. Look at Search Console after 4 to 8 weeks.

"Submit to search console" always means Google AND Bing, both properties and both sitemaps.

## Moving a live site to another hosting account

Do this only with a plan. A move done badly causes downtime, and downtime in front of crawlers costs trust.

1. Check the domain registration first. With Cloudflare Registrar the registration can only be moved to another Cloudflare account when the domain is more than 10 days old, and the move wipes the old account's settings. A new domain may have to wait. [Proven: official docs]
2. Build the new setup completely before touching anything live: add the site to the new account, copy every DNS record (search console verification, mail, SPF, DKIM), the redirect rules, TLS settings and mail forwarding, and deploy the site on a test address.
3. **HARD RULE: never** attach the live hostnames to the new account's Worker while the old account still serves the site. Attaching a hostname as a custom domain in one account re-points that hostname for everyone, even when the new zone is still "pending". It took a live site offline for a few minutes on our test. Undo is to attach the hostname again in the old account. [Proven: our own incident, 13 Dec 2026]
4. Keep the old zone and Worker until the new one is confirmed working. Delete the old one only after the owner agrees.
5. Keep URLs, redirects, robots.txt, sitemap and the search console verification record identical. After the move, check the apex, the www redirect, a deep page, a 404 page, the sitemap, and mail.
6. A duplicate test address (such as a workers.dev address) can be crawled. Turn it off when testing is done.

---

---
Part of the SEO rules in this repo. Section numbers match file numbers in `rules/`. Confidence marks: [Proven], [Consensus], [Our call].
