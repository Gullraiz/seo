# Tool design rules and the "never lie" tests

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

---
Part of: [Rules index](../../README.md)
