# 20. Optimizing an existing site, app or page

Use this when the owner points you at a site that already exists (a folder, a repo or a live address) and says "optimize it". Do not rebuild. Find what is wrong, fix what is safe, and list the rest for approval.

## Steps

1. **Read the site.** Pages, URLs, titles, headings, text, links, sitemap, robots.txt, structured data, speed. If you have the code, read it. If only a live address, use a browser or fetch pages.
2. **Make an inventory.** One row per page: URL, main keyword it seems to target, title, H1, word count, links in, links out, indexed or not (if you have Search Console), clicks and impressions (if you have them). Save as `research/audit/pages.csv`.
3. **Find the real searches.** If Search Console data exists, it is the best keyword source: list queries at positions 2 to 20 per page first. If not, run the keyword workflow (`rules/03`) for the site's lane and compare with the inventory.
4. **Check each page against `rules/07` and `rules/18`.** Record every failure in `research/audit/problems.md` with page, rule, severity (blocks indexing, hurts ranking, polish) and the fix.
5. **Check the site as a whole:** crawl access (`rules/10`), speed and mobile (`rules/08`), duplicate or near-copy pages (`rules/05`), thin hub pages, missing internal links, fake or unchecked facts (`rules/06`, `rules/11`), host bot blocking.
6. **Find the gaps.** Search needs in the lane that have no page, and pages that compete for one need (merge them, keep one URL, 301 redirect the other).
7. **Plan the fixes in three lists:**
   - Safe now: titles, descriptions, headings, internal links, alt text, canonical, sitemap, speed fixes, broken links, dates only where content really changed.
   - Needs approval: changing or merging URLs (with 301 redirects), deleting pages, rewriting large text, new pages.
   - Never: anything on the never list (`rules/16`).
8. **Do the safe list.** Test each change. Keep every changed file in version control.
9. **Write `research/audit/plan.md`** with the needs-approval list and the new page wave plan (`templates/07-wave-plan.md`). Stop and wait for the owner.

## Rules for changes

- A live URL never changes unless unavoidable. If it must, 301 redirect old to new, and update every link, canonical and sitemap entry.
- Change one kind of thing at a time and note the date in `knowledge/FINDINGS-LOG.md`, so later results can be explained.
- Do not touch pages that already rank well for their main keyword, unless a check fails or a real fact is wrong.
- After the changes, run the checks again and save the before and after results.

## Deliverables

`research/audit/pages.csv`, `research/audit/problems.md`, `research/audit/plan.md`, and a short summary to the owner: what was wrong, what you fixed, what needs approval, expected effect (only as a range, never a promise).

## Checking index status and reading early Search Console data

- Before you say a page is or is not indexed, check URL Inspection and a `site:` search. Report what each returned and the last crawl date. If they disagree, say so. [SC1, proven as a process rule]
- In the first weeks the Pages report may be wrong or behind. Do not change a site because of it without the two checks. [SC2, believed]
- Do not rewrite titles from under 4 weeks of data or under about 50 impressions per page. [SC3, believed]
- Record what you could not verify as "not verified". Never present a guess as a finding.

