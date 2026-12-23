# Changelog

## 2026-12-11, version 1
First version. Built from the SEO playbook (sections 1 to 18) plus rules learned from building three tool sites: rules for tool and calculator sites (`rules/19`), tool guides (`tools/`) and output templates (`templates/`).

## 2026-12-11, version 1.1
Added `learn/` (SEO from zero, strategies, worked examples, mistakes, decision recipes) and `knowledge/` (evidence register, findings log, planned tests, update process, retired rules).

## 2026-12-11, version 1.2
One-line instruction: AGENTS.md now opens with the full "If you were told to follow this repo" section. Added `rules/20-optimize-existing-site.md`. Rewrote PROMPT.md around the one line.

## 2026-12-12, version 1.3
Added a mistakes log (reporting and analysis) to `learn/04`, new evidence rows SC1 to SC6, a section on index checks in `rules/20`, and a title-change test (now T14, renumbered 2026-12-13). Cause: a wrong guess about index status, caught by the owner.


## 2026-12-13, version 1.4
Added rules for moving a live site between hosting accounts (HM1, HM2) after a short outage during a test.

## 2026-12-13, version 1.5
Reorganized so each topic has its own file. Big files became folders with an index: `rules/03` (one file per stage), `rules/19`, `learn/01` to `learn/04`, `knowledge/evidence/`, `knowledge/findings/`, `knowledge/tests/` and `agents/`. Hosting-move rules moved to `rules/21`, index checks to `rules/22`. Added `knowledge/WHERE-THINGS-GO.md` and updated `knowledge/HOW-TO-UPDATE.md` so new material goes into the right topic file. No rule text or evidence status was changed.

Also 2026-12-13: hosting-move rows HM1 set to BELIEVED (one own incident) and HM2 to PROVEN (official docs); duplicate test ID T7 renumbered to T14.

## 2026-12-13, version 1.3
Added `off-page/` (52 link rules with evidence status, rival backlink analysis for three lanes, an 8 step guide), `rules/23-off-page-links.md`, evidence file 09, tests T15 to T18 and a link log template.

## 2026-12-14, version 1.6
From two Cloudflare service sites: SC8 changed (a www or http row is normal only after each variant returns a 301), new SC9 (a duplicate host returning 200 can win as Google-selected canonical; fix with 301s) and SC10 (Cloudflare email obfuscation 404 is harmless). SC2 got more evidence. Host check added to `rules/07` item 18, mistake row added to `learn/04`.

## 2026-12-23, version 1.7
New finding (observation only): two new tool sites lost nearly all impressions about 2 weeks after launch, inside Google's December core update, with no technical fault found. Process lessons added (final vs incomplete days, read the status dashboard directly, check index state with URL Inspection).
