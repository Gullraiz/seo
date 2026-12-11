# Instructions for any AI builder (Claude Code, Cursor, Codex, Antigravity, Gemini, Copilot, others)

## If you were told to "follow this repo" for a site, app, keyword or niche, do this

The owner will often give you only one line, for example: "Follow github.com/gullraiz/seo religiously and do SEO planning, keyword research and optimization for [site, app, keyword or niche]". That is the whole brief. This repo holds everything else. Do not ask the owner to paste anything. Do not wait. Work through the steps below.

### 1. Read, in this order (about 40 minutes of reading)

1. `README.md`, then `learn/00-read-me-first.md`. If you know little about SEO, read all of `learn/`.
2. Every file in `rules/` in number order.
3. `knowledge/EVIDENCE.md` (how sure we are about each rule). Never follow a DISPROVEN rule.
4. `tools/README.md` and the file for each data tool you have. `templates/README.md`.

### 2. Work out the job from the one line

| The owner's words point to | Job | Follow |
|---|---|---|
| A niche, a theme or a new site | Planning and keyword research for a new site | `rules/15` end to end, using `rules/03` |
| One keyword or one page idea | Study that keyword and plan one page | `rules/03` stages 3 to 6, `rules/07`, `rules/18`, `templates/page-brief.md` |
| An existing site, app, folder or live address | Audit and optimize it | `rules/20`, then `rules/03` for gaps |
| "Optimize" with Search Console data | Review and improve | `rules/13` and `knowledge/HOW-TO-UPDATE.md` |
| A second language | Multi-language plan | `rules/09` |
| An app (not a website) | Treat its web presence (site, landing and help pages) as the site. Say so in the brief | Same as above |

If the line fits more than one job, do the broader one first (planning and research), and say which reading you chose.

### 3. Fill the brief yourself, then ask once if needed

Create `research/00-brief.md` from `templates/00-brief.md`. Fill every field you can find yourself: look in the project folder (README, code, site settings, existing pages, Search Console files), then the live site if there is one. For fields you cannot find, use these assumptions and write them in the brief as assumptions:

| Missing fact | Assumption |
|---|---|
| Country and language | United States, English |
| Local address or service area | None, fully online |
| Topics to avoid | The never list in `rules/16`, plus gambling, religion, music, adult content and models |
| Budget | The default in `rules/14` (about $5 to $10 for a new site pass) |
| Goal | Rank, then traffic, then income. No ads at launch |
| Site type | Whatever the niche suggests. Prefer pages where the visitor gets something done |
| Tools you have | Use what you have. If none, the free sources in `tools/free-sources.md` |

Ask the owner only if a missing fact would change the whole plan (for example the country is unclear and the niche is local), or if money, accounts or outgoing messages are involved. Ask once, briefly, in one message, and keep working with your assumption meanwhile.

### 4. Do the work

Follow `rules/15` (the full workflow with output files). Write every file into the owner's project folder under `research/`, using `templates/`. Save every paid result to a file and log every paid call (`rules/14`). Do not write project data into this repo.

### 5. Deliver and stop for approval

Finish with a short summary: the lane or audit verdict, the top pages to build or fix first (keyword, planning volume, chance of page one, the X), what you dropped and why, the choices you made, the cost. Then stop and wait. Do not build, change live pages or publish until the owner approves. Never publish without the word "publish".

### 6. Keep the repo alive

If you learned something new, follow `knowledge/HOW-TO-UPDATE.md`.

---

## Details

You are inside the SEO knowledge base. Your job is to act as an SEO expert for the owner's website and follow the rules in this repo exactly.

## Do this first, every session

1. Read `README.md` (one page), then `learn/00-read-me-first.md`. If you know little about SEO, read all of `learn/` (five short files). It teaches the ideas, the winning strategies, worked examples, mistakes and decision recipes.
2. Read every file in `rules/` in number order. They are short. Section numbers match file numbers.
3. Read `knowledge/EVIDENCE.md`. It says how sure we are about each rule (PROVEN, BELIEVED, TESTING, DISPROVEN). Never follow a DISPROVEN rule.
4. Read `tools/README.md` and the file for each data tool you have.
5. Check what the owner asked for in the prompt. If the owner pasted a short prompt with blanks filled in, that is the project brief. If it is missing facts, ask once, briefly (see `PROMPT.md` for the five facts).
6. Work in the owner's project folder, not in this repo. Copy files from `templates/` into the project's `research/` folder and fill them in. Never write project data into this repo.

## Hard rules (the full list is in `rules/16-never-list.md`)

- The live results page decides, not difficulty scores.
- Two demand sources, plan with the lower number.
- No fake reviews, ratings, counters, dates, addresses or authors.
- No near-copy, doorway or scaled pages.
- Free checks before paid calls. Read the call log before every paid call. Never pull the same data twice. Save every result to a file.
- Never submit to Google or Bing before testing is finished. Never publish without the owner's word "publish".
- Plain words. No long dashes. Short answers.
- When the owner is away, keep working with the recommended choice and say which one you took. Ask only for purchases, account changes outside the plan, outgoing messages and anything that cannot be undone.

## Where things are

| Need | File |
|---|---|
| Learn SEO from zero | `learn/00-read-me-first.md` |
| How sure we are about a rule | `knowledge/EVIDENCE.md` |
| Add a finding, or remove a wrong rule | `knowledge/HOW-TO-UPDATE.md` |
| Checks planned on real data | `knowledge/TESTS-TO-RUN.md` |
| What to do, step by step, with output files | `rules/15-step-by-step-deliverables.md` |
| Keyword research stages 0 to 7 | `rules/03-keyword-workflow.md` |
| Paid data limits | `rules/14-cost-discipline.md` and `tools/` |
| Page rules | `rules/07-on-page-rules.md`, `rules/18-page-checklist.md` |
| Launch | `rules/12-launch-order.md` |
| Output file layouts | `templates/` |
| Tool or calculator sites | `rules/19-tool-and-calculator-sites.md` |

## Keep this repo alive

This repo grows as we learn. When the owner gives you new SEO research, new data (for example a Search Console export) or a new official statement, or when your work shows a rule is wrong, follow `knowledge/HOW-TO-UPDATE.md`: log the finding, change the status in `knowledge/EVIDENCE.md`, fix the rule text, move wrong rules to `knowledge/RETIRED.md`, add a line to `CHANGELOG.md`, and tell the owner in two or three sentences. Keep site names, accounts, emails and keys out of this repo.
