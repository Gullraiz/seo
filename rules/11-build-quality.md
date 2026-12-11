# 11. Build quality rules (so the site is trusted)

- **Never lie.** No setting shown but not applied. No stale result after a reset, mode change or bad input. No number shown that was not measured or checked against a source. Say plainly what the page cannot measure.
- Test the **wrong paths**, not only the happy path: empty input, junk input, huge input, permission denied, offline, slow device, saved data blocked or corrupt.
- Every feature that depends on a device or browser API (location, camera, microphone, clipboard, storage, share) needs a clear message when it is missing or refused. No silent failures.
- Every link has a real `href`. No duplicate HTML ids. Test Share, Copy and Print buttons on every page.
- **An outside tester checks the preview** before launch. In our first site, outside testing found 19 real bugs after our own tests passed.
- Write a script for any check you do by hand twice (page check, SEO audit, link check, duplicate id check).
- One shared class name per job, chosen once, listed on a parts page.
- Zero running cost where possible: static hosting, free tier, no paid API on the page.

---

---
Part of the SEO rules in this repo. Section numbers match file numbers in `rules/`. Confidence marks: [Proven], [Consensus], [Our call].
