# Build and QA mistakes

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
| Wrote slash-words or links with an empty query as one string in a tool script (`'/12'`, `'/div'`, `'/page?r='`). Google listed them as junk 404 and canonical URLs | Split the string (`'/page' + '?r='`) or reword the label. Run a script that scans inline scripts for these before launch (our `scripts/qa/script_urls.py`). Read the example URLs of every Search Console reason before changing anything |

---
Part of: [Learn index](../00-read-me-first.md)
