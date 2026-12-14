### knowledge/HOW-TO-UPDATE.md
- Add finding/remove rule whenever owner shares new SEO research, data, official statement, or own work shows rule fails. Same session.
- Never add to catch-all file. Use routing table in `WHERE-THINGS-GO.md`.
- Step 1: Create `knowledge/findings/` file from `findings/_TEMPLATE.md`; add row at top of `knowledge/FINDINGS-LOG.md`. Include source, numbers, dates, case count. Private data: summary numbers only, never raw exports/account details.
- Step 2: Search `knowledge/evidence/` for related IDs; search `rules/` and `learn/` for text.
- Step 3: Status moves:
  - to PROVEN: official Google/Bing source with link+date; OR own data ≥3 pages/keywords over ≥8 weeks with numbers; OR controlled before/after, one change, clear effect, no other change.
  - stay BELIEVED: mixed data, <3 cases, <8 weeks, or one source.
  - to TESTING: check planned; add to `TESTS-TO-RUN.md`.
  - to DISPROVEN: official source contradicts; OR own data contradicts ≥3 cases; OR clear controlled test fails.
- Be strict: one page = observation, not proof. Log "observation, 1 case", leave status.
- PROVEN can fall back to BELIEVED if conditions change; note date.
- Step 4: Update rule text:
  - Strengthened: add evidence+date to `knowledge/evidence/` row; change confidence mark in `rules/`.
  - Changed: edit sentence in `rules/` and every repeat (`learn/`, `AGENTS.md`, `templates/`); search old wording.
  - Disproven: remove from `rules/` and `learn/`; copy to `knowledge/RETIRED.md` with reason, evidence, date; mark evidence row DISPROVEN, point to RETIRED.
  - New rule: add to right `rules/` file; add row with new ID in `knowledge/evidence/` (BELIEVED or TESTING unless Step 3 allows PROVEN).
- Rules and evidence never disagree; after every edit check statuses match marks.
- Step 5: Add "Change" line to finding file; add line to `CHANGELOG.md` with date+change; tell owner 2-3 sentences (what learned, which rule changed, what to do differently); commit clear message.
- Step 6: Keep repo general: no site names/accounts/emails/keys; write "a calculator site" with numbers; niche-specific rules say so ("for tool sites").
- Regular review: owner says "review Search Console" → follow `knowledge/REVIEW-SEARCH-CONSOLE.md`.
- Tidy: one topic per file, keep under ~4 KB; split into folder with `README.md` index, keep old number prefix. Every folder has index; update on add/split/rename. No duplicate rules; state once, link. Plain words, no long dashes, clear heading. Review whole repo every 6 months or after big Google update.

### knowledge/WHERE-THINGS-GO.md
- Never add to catch-all. Put each thing in topic file; if none fits, make new small file, add to folder index.
- Dated finding → new `knowledge/findings/YYYY-MM-DD-slug.md` from `findings/_TEMPLATE.md`; add row at top of `knowledge/FINDINGS-LOG.md`.
- Rule/status → row in matching `knowledge/evidence/` file; add ID to `knowledge/EVIDENCE.md` table if new file.
- Rule text → matching `rules/` file (keyword research in `rules/03-keyword-workflow/`, tool sites in `rules/19-tool-and-calculator-sites/`); new topic: new numbered file; add to `README.md` reading order.
- Mistake → row in matching `learn/04-mistakes-to-avoid/`.
- Strategy that worked → matching `learn/02-winning-strategies/`; keep S-numbers stable.
- Worked example with numbers → matching `learn/03-worked-examples/`.
- Planned check → row in matching `knowledge/tests/`; add to schedule in `knowledge/TESTS-TO-RUN.md`.
- Rule proven wrong → `knowledge/RETIRED.md` (Step 4); remove from `rules/` and `learn/`.
- Data tool tip → file for that tool in `tools/`.

### knowledge/findings/_TEMPLATE.md
- Copy into new file named `YYYY-MM-DD-short-slug.md` in this folder. One finding per file.
- Fields: `# YYYY-MM-DD. Short title`; `- Source:` where from (Search Console export site+dates, official page link, test files); `- Finding:` what saw with numbers, counts+dates not feelings; `- Rules affected:` IDs from `knowledge/evidence/`; `- Change:` status changes, text changes, rules removed/added; `- Confidence:` how many cases, how long; `- Next check:` what would confirm/overturn.