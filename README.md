# SEO knowledge base for AI builders

A self-contained set of SEO rules, workflows and file templates. Point any AI builder at this repo and it can do keyword research, plan pages, build them to a high standard, and launch in the right order. Nothing needs to be pasted again and again.

## The one-line instruction

Give any AI builder this and nothing else:

> Follow github.com/gullraiz/seo religiously and do SEO planning, keyword research and optimization for [your site, app, keyword or niche].

The repo carries the rest: what to read, how to fill in missing facts, the full workflow, the files to save and when to stop for your approval.

The rules are general. They fit tool sites, service sites, shops and content sites. They do not depend on one data tool.

## How to use it (30 seconds)

1. Give the builder this repo (link or downloaded folder).
2. Paste the short prompt from `PROMPT.md` with the five blanks filled in.
3. The builder reads the rules, works in your project folder, saves every step to files, and stops at the wave plan for your approval.

Entry files for each builder are included, so it loads the rules by itself: `AGENTS.md` (Codex, Antigravity and most others), `CLAUDE.md` (Claude Code), `GEMINI.md` (Gemini), `.cursorrules` (Cursor) and `.github/copilot-instructions.md` (Copilot). All of them point to the same rules.

## Reading order

| # | File | What it holds |
|---|---|---|
| 1 | `AGENTS.md`, `agents/` | The builder's first instructions, one file per step |
| 1b | `learn/` | SEO from zero: plain words, winning strategies, worked examples, mistakes, decision recipes. A weak builder reads all five files first |
| 2 | `rules/01-core-rules.md` | The ten core rules |
| 3 | `rules/02-search-now.md` | How search and AI answers work now |
| 4 | `rules/03-keyword-workflow/` | Keyword research, stages 0 to 7 (one file per stage) |
| 5 | `rules/04` to `rules/06` | Local or organic intent, near-copy pages, people-first quality |
| 6 | `rules/07` to `rules/11` | On-page rules, speed, languages, sitemaps and robots, build quality |
| 7 | `rules/12` and `rules/13` | Launch order and after-launch checks |
| 8 | `rules/14` | Cost discipline for paid data tools |
| 9 | `rules/15` | The whole job as one table with output files |
| 10 | `rules/16` to `rules/18` | Never list, claims to doubt, page checklist |
| 11 | `rules/19`, `rules/20` | Extra rules for tool and calculator sites (`rules/19-tool-and-calculator-sites/`), and for optimizing an existing site |
| 11b | `rules/21`, `rules/22` | Moving a live site to another host, and index checks with early Search Console data |
| 11c | `rules/23`, `off-page/` | Off-page SEO and links: rules with evidence status, rival backlink analysis, and an 8 step guide (`off-page/README.md`) |
| 12 | `tools/` | How to use DataForSEO, Ahrefs, Semrush, Apify and the free sources cheaply |
| 13 | `templates/` | Empty layouts for every output file |
| 14 | `knowledge/` | The living part: `evidence/` (status of every rule), `findings/` (one file per finding), `tests/` (planned checks), how to add findings and retire wrong rules |

## What the builder produces

In the project folder (not here), under `research/`: `00-brief.md`, `00-lane.md`, `01-candidates.csv`, `02-filtered.csv`, `serp/<keyword>.md`, `04-clusters.csv`, `06-scored.csv`, `07-wave-plan.md` and `calls.md`. Then a short summary and a pause for your approval. Layouts are in `templates/`.

## Pauses (the builder must stop here)

1. After the wave plan: you approve the pages to build.
2. After the build: you check the preview.
3. Before going live: nothing is published until you write "publish".

## Confidence marks used in the rules

- **[Proven]** Google said it, or measured data showed it.
- **[Consensus]** several independent sources agree.
- **[Our call]** a design choice, to be checked after launch.

## Keeping this repo current

This repo learns. Every rule has a status in `knowledge/EVIDENCE.md`. New research and our own Search Console results go in through `knowledge/HOW-TO-UPDATE.md`, and rules proven wrong move to `knowledge/RETIRED.md`.

- Rules change when search changes. Review every 6 months. Put the date and reason in `CHANGELOG.md`.
- Add a lesson only when it was real and general. Keep site-specific facts (names, accounts, keys, emails) out of this repo. Never put secrets here.
- Keep files short. One topic per file.

Version 1, 11 December 2026.
