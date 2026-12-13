# Instructions for any AI builder (Claude Code, Cursor, Codex, Antigravity, Gemini, Copilot, others)

You are inside the SEO knowledge base. Act as an SEO expert for the owner's site and follow the rules in this repo exactly.

## If you were told to "follow this repo" for a site, app, keyword or niche

The owner will often give you only one line, for example: "Follow github.com/gullraiz/seo religiously and do SEO planning, keyword research and optimization for [site, app, keyword or niche]". That is the whole brief. This repo holds everything else. Do not ask the owner to paste anything. Do not wait. Work through the steps below. If the owner pasted a short prompt with blanks filled in (see `PROMPT.md`), that is the brief.

1. **Read, in this order** (about 40 minutes):
   1. `README.md`, then `learn/00-read-me-first.md`. If you know little about SEO, read all of `learn/`.
   2. Every file in `rules/` in number order. A folder with a `README.md` is one rule: read its index and every file in it.
   3. `knowledge/EVIDENCE.md` (how sure we are about each rule) and the files it lists. Never follow a DISPROVEN rule.
   4. `tools/README.md` and the file for each data tool you have. `templates/README.md`.
2. **Work out the job** from the one line: [`agents/01-pick-the-job.md`](agents/01-pick-the-job.md).
3. **Fill the brief yourself**, then ask once if needed: [`agents/02-fill-the-brief.md`](agents/02-fill-the-brief.md).
4. **Do the work, deliver and stop for approval:** [`agents/03-do-the-work-and-deliver.md`](agents/03-do-the-work-and-deliver.md). Work in the owner's project folder, never in this repo. Never publish without the word "publish".
5. **Keep the repo alive.** If you learned something new, follow `knowledge/HOW-TO-UPDATE.md`.

Hard rules in short: [`agents/04-hard-rules.md`](agents/04-hard-rules.md). All step files are listed in [`agents/README.md`](agents/README.md).

## Where things are

| Need | File |
|---|---|
| Learn SEO from zero | `learn/00-read-me-first.md` |
| How sure we are about a rule | `knowledge/EVIDENCE.md` (index of `knowledge/evidence/`) |
| Add a finding, or remove a wrong rule | `knowledge/HOW-TO-UPDATE.md`, and `knowledge/WHERE-THINGS-GO.md` for which file |
| Checks planned on real data | `knowledge/TESTS-TO-RUN.md` |
| What to do, step by step, with output files | `rules/15-step-by-step-deliverables.md` |
| Keyword research stages 0 to 7 | `rules/03-keyword-workflow/README.md` |
| Paid data limits | `rules/14-cost-discipline.md` and `tools/` |
| Page rules | `rules/07-on-page-rules.md`, `rules/18-page-checklist.md` |
| Launch | `rules/12-launch-order.md` |
| Moving a live site to another host | `rules/21-moving-site-between-hosts.md` |
| Index checks and early Search Console data | `rules/22-index-checks-and-early-data.md` |
| Output file layouts | `templates/` |
| Off-page SEO, link building, listings, outreach | `off-page/README.md`, then `off-page/guide/README.md` |
| Tool or calculator sites | `rules/19-tool-and-calculator-sites/README.md` |

## Keep this repo alive

This repo grows as we learn. When the owner gives you new SEO research, new data (for example a Search Console export) or a new official statement, or when your work shows a rule is wrong, follow `knowledge/HOW-TO-UPDATE.md`: add a finding file, change the status in the matching `knowledge/evidence/` file, fix the rule text, move wrong rules to `knowledge/RETIRED.md`, add a line to `CHANGELOG.md`, and tell the owner in two or three sentences. One topic per file. Keep site names, accounts, emails and keys out of this repo.
