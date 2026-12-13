# Living knowledge

This folder keeps the repo honest. SEO changes and some of our beliefs will turn out wrong. The system below lets us add what we learn and remove what fails.

| File | Purpose |
|---|---|
| `EVIDENCE.md` | Index of `evidence/`: one file per topic, every rule with its status, evidence and next check |
| `FINDINGS-LOG.md` | Index of `findings/`: one file per dated finding |
| `TESTS-TO-RUN.md` | Index of `tests/`, plus the schedule: planned checks against real data |
| `REVIEW-SEARCH-CONSOLE.md` | The steps of the regular Search Console review |
| `WHERE-THINGS-GO.md` | Which file each kind of new thing goes in |
| `HOW-TO-UPDATE.md` | The exact process for adding a finding, changing a status or removing a rule |
| `RETIRED.md` | Rules proven wrong or no longer true, with the reason. Never delete without writing here |

## The four statuses

| Status | Meaning |
|---|---|
| PROVEN | Google said it in an official source, or our own measured data shows it with numbers, on enough cases |
| BELIEVED | Several sources agree, or it is our own design. Not yet checked against our own outcomes |
| TESTING | A check is planned or running. Listed in `TESTS-TO-RUN.md` |
| DISPROVEN | Data or an official source shows it is wrong. Moves to `RETIRED.md` |

Builders must follow PROVEN and BELIEVED rules. If a TESTING rule is in your way, follow it and note the doubt. Never follow a DISPROVEN rule.
