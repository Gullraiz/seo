# 7. On-page rules (every page)

1. **Title:** plain, the main keyword near the start, 60 characters or fewer including the site name. No stuffing.
2. **One H1** with the main keyword. A lead of one or two sentences that names the other main wording naturally.
3. **Description:** 70 to 160 characters, written for a human, with the main keyword.
4. **URL:** short, lowercase, hyphens, contains the main keyword, **never changes after launch**. No dates, no query strings, no `.html`. Choose trailing slash or no trailing slash once, and make canonical, sitemap and internal links use exactly that form.
5. **Canonical tag** on every page, pointing to itself with the full final URL.
6. **Quick answer:** 40 to 60 words that answer the search directly, near the top. This is what search and AI quote.
7. **The core thing first:** the tool, the answer or the offer is on the first phone screen, with no popup, sign-up or ad in front of it.
8. **Headings (H2) follow the questions Google shows** (People Also Ask, related searches) for the main keyword. At least 3 H2s. A questions section with real questions and short direct answers.
9. **Keyword placement:** main keyword in URL, title, H1, description, lead or quick answer, and one H2. The other wordings appear naturally once each: a heading, a sentence, a label or a question. No hidden text, no keyword lists, no keywords meta tag. If a keyword makes a sentence odd, reword or drop it. Do not repeat the main keyword more than about once per 60 words.
10. **At least 3 natural internal links in and 3 out** for every page, using plain words as the link text. Link to related pages where they are mentioned. Hub pages link to all their children, and children link back to the hub.
11. **Hub (group) pages are real pages:** own title, own text, a "which one do you need?" guide, links to every child, and questions. Thin hub pages are a mistake.
12. **External links** to official sources where facts come from.
13. **Real dates:** show "Last updated" only with a real date, and change it only when the content really changes. Sitemap `lastmod` the same.
14. **Structured data (JSON-LD),** valid and matching the visible page: BreadcrumbList on all inner pages, WebSite or Organization/Person on the home page, and the right type per page (Service, WebApplication, Article, Product, FAQPage if the questions are visible). Never add fake ratings, fake addresses or invented business details. Structured data helps Google understand the page. It does not raise rankings or AI citations by itself, and FAQ rich results are no longer shown.
15. **Open Graph and share image** per page, for sharing.
16. **Images:** real alt text, width and height set, modern formats, no giant files.
17. **Missing pages return a real 404 status,** never a 200 page that says "not found".
18. **www and non-www, http and https:** one version only, others 301 redirect to it. Check each variant with `curl -I` before launch: a 200 on any other variant is a bug. Cloudflare Workers and Pages do not add these redirects by default.
19. **Plain words.** Short sentences. One idea per sentence. Name the thing instead of "it" or "this". Numbers in tables.

---

---
Part of the SEO rules in this repo. Section numbers match file numbers in `rules/`. Confidence marks: [Proven], [Consensus], [Our call].
