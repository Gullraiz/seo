# Living knowledge

This folder keeps the repo honest. SEO changes and some of our beliefs will turn out wrong. The system below lets us add what we learn and remove what fails.

| File | Purpose |
|---|---|
| `EVIDENCE.md` | Every rule, with how sure we are (status), the evidence and the next check |
| `FINDINGS-LOG.md` | Dated list of new findings and what changed because of them |
| `TESTS-TO-RUN.md` | Planned checks against real data, such as the Search Console review of our own sites |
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
