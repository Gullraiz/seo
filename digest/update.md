### knowledge/HOW-TO-UPDATE.md
- Add/remove rule whenever owner shares new research, data, official statement, or own work shows rule fails. Same session.
- Never add to catch-all file. Use routing table in `WHERE-THINGS-GO.md`.
- Step 1: Create `knowledge/findings/` file from `findings/_TEMPLATE.md`; add row at top of `knowledge/FINDINGS-LOG.md`. Include source, numbers, dates, case count. Private data: summary numbers only, never raw exports/accounts.
- Step 2: Search `knowledge/evidence/` for related IDs; search `rules/` and `learn/` for text. No rule covers it → Step 4 new rule.
- Step 3 status moves:
  - to PROVEN: (a) official Google/Bing source with link+date, or (b) own data ≥3 separate pages/keywords over ≥8 weeks with numbers, or (c) controlled before/after one change, clear effect, no other change.
  - stay BELIEVED: mixed data, <3 cases, <8 weeks, or one source.
  - to TESTING: check planned; add to `TESTS-TO-RUN.md`.
  - to DISPROVEN: official source contradicts, or own data contradicts ≥3 cases, or controlled test fails.
- Be strict. One page = observation, not proof. Log "observation, 1 case"; leave status.
- PROVEN can fall back to BELIEVED if conditions change. Note date.
- Step 4 updates:
  - Strengthened: add evidence+date to `knowledge/evidence/` row; change confidence mark in `rules/`.
  - Changed: edit sentence in `rules/` and every repeat (`learn/`, `AGENTS.md`, `templates/`). Search old wording.
  - Disproven: remove from `rules/` and `learn/`; copy to `knowledge/RETIRED.md` with reason, evidence, date; set evidence row DISPROVEN, point to RETIRED.
  - New: add to right `rules/` file; add row with new ID in matching `knowledge/evidence/` file (BELIEVED or TESTING unless Step 3 allows PROVEN).
- Rules and evidence never disagree. After edit, check statuses match marks.
- Step 5: Add "Change" line to finding file. Add line to `CHANGELOG.md` with date+change. Tell owner 2–3 sentences: learned, rule changed, do differently. Commit clear message.
- Step 6: Keep out site names, accounts, emails, keys. Write "a calculator site"/"a tool site" with numbers. Niche-specific → say in rule ("for tool sites", "for local sites").
- Regular review: owner says "review Search Console" → follow `knowledge/REVIEW-SEARCH-CONSOLE.md`.
- Tidy: one topic per file, <4 KB; split into folder with `README.md` index, keep old number prefix. Every folder has index; update on add/split/rename. No duplicate rules; state once, link. Plain words, no long dashes, clear heading. Review whole repo every 6 months or after big Google update.

### knowledge/WHERE-THINGS-GO.md
- Never add to catch-all. One topic per file; new small file if none fits, add to folder index.
- Dated finding → `knowledge/findings/YYYY-MM-DD-slug.md` from `findings/_TEMPLATE.md`; add row top of `knowledge/FINDINGS-LOG.md`.
- Rule/status → row in matching `knowledge/evidence/` file; add ID to `knowledge/EVIDENCE.md` table if new file.
- Rule text → matching `rules/` file (keyword research `rules/03-keyword-workflow/`, tool sites `rules/19-tool-and-calculator-sites/`); new topic new numbered file; add to `README.md` reading order.
- Mistake → row in matching `learn/04-mistakes-to-avoid/`.
- Strategy that worked → matching `learn/02-winning-strategies/`; keep S-numbers stable.
- Worked example with numbers → matching `learn/03-worked-examples/`.
- Planned check → row in matching `knowledge/tests/`; add to schedule in `knowledge/TESTS-TO-RUN.md`.
- Rule proven wrong → `knowledge/RETIRED.md`; remove from `rules/` and `learn/`.
- Data tool tip → file for that tool in `tools/`.

### knowledge/findings/_TEMPLATE.md
- Copy into new file `YYYY-MM-DD-short-slug.md` in findings folder. One finding per file.
- Fields: `# YYYY-MM-DD. Short title`; Source (where from, with site/dates/link/test files); Finding (what saw, numbers, counts+dates not feelings); Rules affected (IDs from `knowledge/evidence/`); Change (status/text changes, rules removed/added); Confidence (case count, duration); Next check (what confirms/overturns).