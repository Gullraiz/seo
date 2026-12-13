# Where does each kind of thing go? (one topic per file)

Never add text to a big catch-all file. Put each thing in the file for its topic. If no file fits, make a new small file and add it to that folder's index.

| What you learned | Put it here | Then |
|---|---|---|
| A dated finding (a data look, an audit, an incident, a statement) | New file `knowledge/findings/YYYY-MM-DD-slug.md` from `findings/_TEMPLATE.md` | Add a row at the top of `knowledge/FINDINGS-LOG.md` |
| A rule or its status | Row in the matching file in `knowledge/evidence/` | Add the ID to the table in `knowledge/EVIDENCE.md` if you made a new file |
| The rule text itself | The matching file in `rules/` (keyword research in `rules/03-keyword-workflow/`, tool sites in `rules/19-tool-and-calculator-sites/`). New topic: new numbered file | Add it to `README.md` reading order |
| A mistake that happened | Row in the matching file in `learn/04-mistakes-to-avoid/` | None |
| A strategy that worked | The matching file in `learn/02-winning-strategies/` | Keep S-numbers stable |
| A worked example with numbers | The matching file in `learn/03-worked-examples/` | None |
| A planned check on real data | Row in the matching file in `knowledge/tests/` | Add to the schedule in `knowledge/TESTS-TO-RUN.md` |
| A rule proven wrong | `knowledge/RETIRED.md` (Step 4) | Remove from `rules/` and `learn/` |
| Anything about links, listings, mentions or other off-page work (rule, evidence, test, lesson, how to measure) | The matching file in `off-page/` (see its README) | None |
| A data tool tip | The file for that tool in `tools/` | None |

---
Part of: [How to update](HOW-TO-UPDATE.md)
