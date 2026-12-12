# Mistakes to avoid (all of these really happened)

## Research mistakes

| Mistake | What to do instead |
|---|---|
| Picking keywords by difficulty score or volume alone | Read the live results page. Scores could not tell good targets from bad on 149 calculators (96 percent scored 0 to 20) |
| Trusting one tool's volume | Use two sources and plan with the lower |
| Adding up volumes of look-alike wordings | They share one volume in Google's data. Never add them |
| Over-trimming the list with hard filters | Filter smartly, then cross-check. Strict cut-offs threw away good keywords |
| Asking for the same data twice, in different sessions | Save every pull to a file. Read the call log first |
| Letting AI guess difficulty or ranking chances | AI has no live data. Use AI only to group, edit and spot gaps |
| Skipping free checks | People Also Ask, autocomplete, Trends and a look at the live page come first |
| Using a generic ideas endpoint on a narrow lane | Use specific suggestion seeds |
| Retrying a call that said "may have already executed" | Check the file and the log. Never retry blindly |
| Filtering out excluded topics late | Filter them before planning |
| Reading one results page and assuming it holds forever | Results change. Recheck every 6 months and when clicks fall |
| Looking at another search engine and calling it Google | Mark it and confirm on Google |
| Trusting a parsing result that looks odd (the same site in all 10 places) | Check by eye. Flag it as "check before trusting" |

## Page mistakes

| Mistake | What to do instead |
|---|---|
| One page per wording, city or device | One page per search need. Check the shared results |
| Thin group pages | Real hub pages with text, a guide and links to every child |
| Long padded text | Say what is needed. Word count does not win |
| Hiding the tool below a wall of text | The tool or answer on the first phone screen |
| Template text left on live pages ("Hidden once launched") | Read every page as a stranger would |
| Duplicate HTML ids, links with no real address | Run a script. Every link needs a real href |
| Fake ratings or invented numbers in structured data | Never. It also earns no rich result |
| Health or money advice on a tool page | Plain facts only. No medical claims |
| Different page widths on different pages | One width setting for the whole site |
| A status line that changes length, making the page jump | Reserve space |
| A page that scrolls by itself | Never. Ignore auto scroll until the visitor has touched the page |
| A layer that guesses the visitor's location on load and overwrites shared links | Fill only an answer card, label it rough, never save or share it |
| A map or heavy asset loading on a timer that wrecks the speed test | Load on a gate that starts at page load, with a long backstop |

## Build and QA mistakes

| Mistake | What to do instead |
|---|---|
| Testing only the happy path | Test the wrong paths: empty, junk, huge, denied, offline, blocked storage |
| A setting is shown but not applied | Change every setting and check the result |
| Old result stays after reset, mode change or bad input | Clear and reread the screen |
| Rounded numbers feed the next sum | Keep the exact value and round only for display |
| Counting events in fixed timer windows | Divide by real time from event timestamps |
| Wrong number, never checked against a source | Check every number against a published source and name it |
| Standards added after 90 tools | Finish the template (width, controls, hubs, share images, audit scripts, launch switch) before tool one |
| A shared class name used for two jobs | One name per job, listed on a parts page |
| Helpers editing the same file | One tool, one set of files. Helpers never touch shared files |
| Helpers stashing changes | Commit, never stash |
| Committing a node_modules link | Ignore `node_modules` with no trailing slash |
| Tests that depend on the time of day | Fix the clock in the test |
| Running too many test runners on a small machine | Three at most. Rerun timing tests before calling a bug |

## Launch and account mistakes

| Mistake | What to do instead |
|---|---|
| Submitting to Google or Bing before testing | Strict order: test, publish, Google, Bing import, sitemaps, email, leave alone |
| Putting the domain or repo in the wrong account | Create both in the owner's own accounts from the start |
| Buying old expired domains for backlinks | Dropped: hassle, niche mismatch, no guarantee. A fresh domain on the right niche worked |
| Host settings that block crawlers by themselves (AI bot blocking, bot challenges) | Check after launch, after any account move, and every 3 months |
| Forgetting the contact email | Confirm it reaches the owner before launch |
| Editing live pages all the time | Leave the site alone. Look again at weeks 4, 8 and 12 |
| Unrealistic goals (80 percent hit rate) | 60 percent is good, 45 the least |
| Keeping a long chat going | New chat per site or big job. Keep the repo and files as memory |
| Usage limits stopping helpers mid-task | Commit in small steps and keep a status file |

## Reporting and analysis mistakes (kept up to date, newest first)

| Date | Mistake | What to do instead |
|---|---|---|
| 2026-12-12 | Said "the report just lags" about pages the Pages report listed as not indexed, before checking. The statement was a guess and the owner caught it | Never state index status from one screen. Check URL Inspection and a `site:` search for the page, then say what each one showed and the crawl date. If they disagree, say so and say which you trust and why |
| 2026-12-12 | Said a page was fixed or fine after one check | Name the check, the date and what it returned. A claim without the check is a guess and must be worded as a guess |
| 2026-12-12 | Clicked Request indexing with no confirmation shown and nearly reported it as done | Say "clicked, no confirmation shown". Do not report an action as done until the page confirms it |
| 2026-12-12 | Tried to read the live site from a shell with a limited network | Use the owner's browser to read live pages. Test from where a visitor would |

Rule behind all four: an answer to "is it indexed or fixed" names the check, the result and the date. Mark guesses as guesses.
