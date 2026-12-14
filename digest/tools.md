### rules/19-tool-and-calculator-sites/README.md
- Use files 01–05 in addition to rules 1–18 when site offers tools (calculators, checkers, converters, generators, tests).
- Based on 3 tool sites, ~250 tools.

### rules/19-tool-and-calculator-sites/01-why-and-choosing-tools.md
- Why tools: searches requiring on-page action keep more clicks than plain answers; AI answers cannot do the work. [Consensus, recheck each keyword]
- Read results page for every keyword; drop if a Google widget fully answers the need.
- Pick tools where page one has ≥3 working tools, or nobody built a good one yet (mark as risk).
- Drop one-step conversions Google answers itself, unless your X is strong.
- Every tool needs an X: mode, table, measured result, download, unit option, waste/cost estimate, honest limits.
- Check near-copies at plan stage: "Does Google show the same pages for both keywords?" If yes → one tool. Planned tool failing this = good stop.
- Look-alike wordings share one volume in Google's data. Never add them up.
- Filter excluded topics before planning, not after.

### rules/19-tool-and-calculator-sites/02-page-order.md
- Page order for every tool page:
  1. Breadcrumb to group and home.
  2. One H1 with main keyword, then lead of 1–2 sentences.
  3. Tool, usable at once, result on first phone screen.
  4. Trust line ("Runs in your browser. Nothing is uploaded.") + Share button.
  5. Quick answer: 40–60 words.
  6. "On this page" jump links.
  7. Text: how it works, how to use it, what a good result is, tips, then questions. Headings follow questions Google shows.
  8. Real "Last updated" date + way to report problems.
  9. Similar tools: up to 6 closest + links to group and all tools.
- Group (hub) pages: real pages with own text, "which one do you need?" guide, links to every tool. Thin hubs = mistake.

### rules/19-tool-and-calculator-sites/03-tool-design-and-testing.md
- Same control bar on every tool: Start, Stop, Reset where tool runs; Check again and Copy where it reads out a value.
- Buttons ≥44 px, inputs ≥16 px, no sideways scroll at 360 px.
- Static HTML shows sensible default state; page reads without scripts.
- No full-page loading screen. Spinner only inside tool while waiting for something real.
- Never lie. Test on every tool:
  - Setting shown but not applied → change every setting, check result changes.
  - Old result stays after invalid input → enter junk, empty, huge values.
  - Stale result after reset/mode change → reset and switch modes, read screen.
  - Two numbers on one screen disagree → compare every number appearing twice.
  - Partial check gives "all clear" → finish only part of multi-step check.
  - Finishing early uses wrong time → stop early, check time used.
  - Wrong label on shared result → share each mode, read text.
  - Rounding changes answer → compare rounded vs unrounded paths.
  - Mixed units in one reading → check every unit label.
  - Impossible values for a moment → watch first frame after Start.
  - Text from old state stays → change state, reread all text.
- Every number shown must be checked against a published source (standard, manufacturer table, government page). Wrong number worse than no tool.
- Measure with real timestamps, never by counting events in fixed timer windows. Start clock on visitor's first action.
- Say plainly what a browser cannot measure.
- Every device feature (location, camera, microphone, clipboard, storage, share, sensors) needs clear message when missing/refused. Stop sound, camera, microphone when page hidden.
- Saved browser data can be blocked/corrupt. Read only through safe helpers.
- Test Share, Copy, Print on every page.

### rules/19-tool-and-calculator-sites/04-keeping-visitors-and-ads.md
- Allowed: personal best saved in visitor's browser, "you have done this N times", "try next" links, shareable result, challenge link, easy "again" button.
- Never: fake/estimated "people viewing" numbers, exit popups, back-button tricks, push prompts, auto-playing media, urgency timers. Real totals (e.g., "tests run today") only once measured.
- Ads: off at launch. Later: always labeled, never above/beside a tool, never closer than 150 px to it, never fixed to screen, never in popup. Turning ads on = settings change, not rebuild.

### rules/19-tool-and-calculator-sites/05-building-speed-and-goals.md
- Finish template standards (page width, control bar, hub pages, share images, audit scripts, launch switch) before tool 1. Fixing after 90 tools costs a day.
- Run keyword pass for whole site at once, save to files, then per-tool work from files + one rival study.
- Write a script for any check done by hand twice (page check, SEO audit, duplicate ids, link check).
- Parallel helpers: each tool in own files, each helper in own branch, helpers commit and never stash, ≤3 test runners on small machine, timing tests rerun before calling a bug.
- Always have outside tester check preview. Own tests passed; outside tester found 19 real bugs.
- Goals [Our call]: 60% hit rate (page one within ~9 months) = good, 45% = least, 80% = not realistic. ~1 in 3 of first 12 tools gets impressions within 4 months.

### knowledge/evidence/04-page-tool-design.md
- Status key: P = PROVEN, B = BELIEVED, T = TESTING, D = DISPROVEN.
- D1: Every page needs an X — rules 01, 05 — B — "Commodity content" warnings; our design — next check T1.
- D2: Tool or answer on first phone screen — rules 07, 19 — B — Google page experience and intent match advice — T10.
- D3: No popups, push prompts or fixed ads — rule 16 — P — Google intrusive interstitial rules — None.
- D4: Outside tester before launch — rule 11 — P — 19 real bugs found after own tests passed — None.
- D5: Test the wrong paths — rules 11, 19 — P — 19 bugs almost all wrong-path bugs — None.
- D6: Check every number against published source — rules 06, 19 — P — final audit found wrong capitals, wrong time zone count, wrong zip example — None.
- D7: Standards before tool 1 — rule 19 — P — upgrade pass later cost ~1 day and 22 helper batches — None.