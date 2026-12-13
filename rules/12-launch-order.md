# 12. Launch order (strict)

Do these in exactly this order. Never submit a site that is not fully tested.

1. **Test everything.** Chrome, Firefox, Safari, Edge (use what is available and say what was not); phone widths down to 360 px with no sideways scroll; Lighthouse and PageSpeed (LCP, INP, CLS, accessibility, SEO); link check; schema and hreflang validators; forms and contact paths really deliver; every page readable without scripts; near-copy check; outside tester.
2. **Publish the site live** (remove `noindex`, fill the sitemap) only when the owner says "publish".
3. **Google Search Console:** add the property (domain property if possible), verify, submit `sitemap.xml`, request indexing for the key pages.
4. **Bing Webmaster Tools:** use **"Import from Google"** (not manual add with DNS verification), then submit the sitemap there too. Set up IndexNow.
5. **Contact email:** make sure the site's contact address really reaches the owner (forward it to their main inbox).
6. **Leave the site alone.** Do not keep editing live pages. Look at Search Console after 4 to 8 weeks.

"Submit to search console" always means Google AND Bing, both properties and both sitemaps.

Moving a live site to another hosting account is a separate job: see `rules/21-moving-site-between-hosts.md`.

---
Part of the SEO rules in this repo. Section numbers match file numbers in `rules/`. Confidence marks: [Proven], [Consensus], [Our call].
