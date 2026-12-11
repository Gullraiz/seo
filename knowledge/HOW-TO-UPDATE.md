# How to add a finding or remove a rule

Do this whenever the owner shares new SEO research, new data (for example a Search Console export), a new official statement, or when your own work shows a rule fails. Keep it short. Do it in the same session you learn the thing.

## Step 1. Capture the finding

Write an entry at the top of `knowledge/FINDINGS-LOG.md` with the template. Include: source, numbers, dates, how many cases. If the source is private data (a Search Console export), store only the summary numbers, never raw exports or account details.

## Step 2. Find the rules it touches

Search `knowledge/EVIDENCE.md` for the related IDs. Also search `rules/` and `learn/` for the text that states it. If no rule covers it, add one (Step 6).

## Step 3. Decide the new status

| Move | Allowed when |
|---|---|
| to PROVEN | One of: (a) an official Google or Bing source states it, with link and date. (b) Our own data shows it on at least 3 separate pages or keywords over at least 8 weeks, with numbers written down. (c) A controlled before and after on one change with a clear effect and no other change at the same time |
| stay BELIEVED | Data is mixed, too small (fewer than 3 cases), too short (under 8 weeks), or only one source |
| to TESTING | A check is planned. Add it to `TESTS-TO-RUN.md` |
| to DISPROVEN | An official source contradicts it, or our data contradicts it on at least 3 cases, or a clear controlled test fails |

Be strict. One page behaving a certain way is an observation, not proof. Write "observation, 1 case" in the log and leave the status alone.

Remember that searches change. A PROVEN rule can fall back to BELIEVED if conditions change (for example Google adds a widget). Note the date of each change.

## Step 4. Update the rule text

- Strengthened rule: add the evidence and date to the row in `EVIDENCE.md`. Change the confidence mark in the `rules/` file if it has one.
- Changed rule: edit the sentence in `rules/` and every place that repeats it (`learn/`, `AGENTS.md`, `templates/`). Search for the old wording to find them all.
- Disproven rule: remove it from `rules/` and `learn/`. Copy it to `knowledge/RETIRED.md` with the reason, the evidence and the date. Change its row in `EVIDENCE.md` to DISPROVEN and point to RETIRED.
- New rule: add it to the right file in `rules/`, add a row with a new ID in `EVIDENCE.md` (status BELIEVED or TESTING unless Step 3 allows PROVEN).

Rules and evidence must never disagree. After every edit, check that the statuses in `EVIDENCE.md` match the marks in `rules/`.

## Step 5. Log it and tell the owner

- Add the "Change" line to the log entry.
- Add a line to `CHANGELOG.md` with the date and what changed.
- Tell the owner in two or three sentences: what we learned, which rule changed, what to do differently now.
- Commit with a clear message, for example "Findings 2026-03-10: Search Console review of site A and B".

## Step 6. Keep the repo general

- Keep out site names, accounts, emails and keys.
- Write "a calculator site" or "a tool site", with the numbers.
- If the finding is only true for one niche, say so in the rule ("for tool sites", "for local sites").

## The regular review: Search Console analysis of our own sites

When the owner says "review Search Console" (planned for 2 to 3 months after launch, then every quarter), run it like this.

1. Ask for exports for each site: Performance by query and by page (last 28 days and last 3 months), Pages indexed report, and the AI feature report if present. Also Bing Webmaster Tools data.
2. Work through `knowledge/TESTS-TO-RUN.md` one test at a time. Put each answer in the findings log.
3. For each page at positions 2 to 20, list the real queries to add. For each page with a click gap, write a new title and description.
4. Compare predictions with results: chance of page one against reality, planning volume against impressions, expected visits against clicks.
5. Update the statuses in `EVIDENCE.md`. Move wrong rules to `RETIRED.md`.
6. Update the numbers that depend on results (hit rate goals, budget, tier assumptions).
7. Write one summary for the owner: what was right, what was wrong, what to change in the next site.

## Keeping the repo tidy

- One topic per file. Keep each file under about 4 KB where possible. Split rather than grow.
- Plain words. No long dashes. Every file starts with a clear heading.
- Review the whole repo every 6 months, or after any big Google update.
