# 19. Extra rules for tool and calculator sites

Use this file in addition to rules 1 to 18 when the site offers tools (calculators, checkers, converters, generators, tests). These rules come from building three tool sites with about 250 tools.

## Why tools are a good lane [Consensus, recheck each keyword]

Searches where the visitor must do something on the page keep more clicks than plain answers, because AI answers cannot do the work. Google keeps adding its own widgets, so read the results page for every keyword and drop it if a widget fully answers the need.

## Choosing tools

- Pick tools where page one has at least 3 working tools, or where nobody has built a good one yet (mark that as a risk).
- Drop one-step conversions that Google answers itself, unless your X is strong.
- Every tool needs an X: a mode, a table, a measured result, a download, a unit option, a waste or cost estimate, honest limits.
- Check near-copies at the plan stage: "Does Google show the same pages for both keywords?" If yes, one tool. A planned tool that fails this is a good stop.
- Look-alike wordings share one volume in Google's data. Never add them up.
- Filter excluded topics before planning, not after.

## Page order for every tool page

1. Breadcrumb to the group and home.
2. One H1 with the main keyword, then a lead of one or two sentences.
3. The tool, usable at once, with the result on the first phone screen.
4. Trust line ("Runs in your browser. Nothing is uploaded.") and a Share button.
5. Quick answer of 40 to 60 words.
6. "On this page" jump links.
7. Text: how it works, how to use it, what a good result is, tips, then questions. Headings follow the questions Google shows.
8. Real "Last updated" date and a way to report problems.
9. Similar tools: up to 6 closest, plus links to the group and all tools.

Group (hub) pages are real pages with their own text, a "which one do you need?" guide and links to every tool. Thin hubs are a mistake.

## Tool design rules

- Same control bar on every tool (Start, Stop, Reset where the tool runs; Check again and Copy where it reads out a value). Buttons 44 px or more, inputs 16 px or more, no sideways scroll at 360 px.
- The static HTML shows a sensible default state, so the page reads without scripts.
- No full-page loading screen. A spinner only inside the tool while it waits for something real.
- Never lie. Test these on every tool:

| Pattern | Test |
|---|---|
| A setting is shown but not applied | Change every setting and check the result changes |
| Old result stays after invalid input | Enter junk, empty and huge values |
| Stale result after reset or mode change | Reset and switch modes, then read the screen |
| Two numbers on one screen disagree | Compare every number that appears twice |
| A partial check gives an "all clear" | Finish only part of a multi-step check |
| Finishing early uses the wrong time | Stop early and check the time used |
| Wrong label on a shared result | Share each mode and read the text |
| Rounding changes the answer | Compare rounded and unrounded paths |
| Mixed units in one reading | Check every unit label |
| Impossible values for a moment | Watch the first frame after Start |
| Text from the old state stays | Change state and reread all text |

- Every number a tool shows must be checked against a published source (a standard, a manufacturer table, a government page). A wrong number is worse than no tool.
- Measure with real timestamps, never by counting events in fixed timer windows. Start the clock on the visitor's first action.
- Say plainly what a browser cannot measure.
- Every device feature (location, camera, microphone, clipboard, storage, share, sensors) needs a clear message when missing or refused. Stop sound, camera and microphone when the page is hidden.
- Saved data in the browser can be blocked or corrupt. Read it only through safe helpers.
- Test Share, Copy and Print on every page.

## Keeping visitors honestly

Allowed: a personal best saved in the visitor's browser, "you have done this N times", "try next" links, a shareable result, a challenge link, an easy "again" button.

Never: fake or estimated "people viewing" numbers, exit popups, back-button tricks, push prompts, auto-playing media, timers that pretend urgency. Real totals (for example "tests run today") only once they are measured.

## Ads (later, never at launch)

Ads stay off at launch. When turned on later: always labeled, never above or beside a tool, never closer than 150 px to it, never fixed to the screen, never in a popup. Turning ads on must be a settings change, not a rebuild.

## Speed of building

- Finish the template standards (page width, control bar, hub pages, share images, audit scripts, launch switch) before tool 1. Fixing them after 90 tools costs a day.
- Run the keyword pass for the whole site at once, save it to files, then do per-tool work from the files plus one rival study.
- Write a script for any check done by hand twice (page check, SEO audit, duplicate ids, link check).
- Parallel helpers: each tool in its own files, each helper in its own branch, helpers commit and never stash, three test runners at most on a small machine, timing tests rerun before calling them a bug.
- Always have an outside tester check the preview. Our own tests passed while an outside tester found 19 real bugs.

## Realistic goals [Our call]

- A 60% hit rate (page one within about 9 months) is a good result, 45% the least. An 80% goal is not realistic.
- About 1 in 3 of the first 12 tools gets impressions within 4 months.
