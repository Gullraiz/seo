# Link tactics: Linkable assets for tools sites

Part of the expert tactics study of 2026-12-14. Status key: PROVEN (Google statement, official doc, or measured data with method), BELIEVED (practitioner claim or single case), CLAIMED (blog or vendor claim, no method). Read the index: [README.md](README.md).


### 1.1 What Google officially says about widgets and embeds

| Claim | Status | Source and date |
|---|---|---|
| Google lists "Keyword-rich, hidden, or low-quality links embedded in widgets that are distributed across various sites" and "Widely distributed links in the footers or templates of various sites" as link spam examples. | PROVEN | https://developers.google.com/search/docs/essentials/spam-policies (read 2026-12-14) |
| Google reminded webmasters in 2016: links embedded in widgets distributed across sites are an unnatural link pattern. Fix is rel="nofollow" on widget links or remove them. | PROVEN | https://developers.google.com/search/blog/2016/09/a-reminder-about-widget-links (Sept 2016) |
| Mueller (Feb 2015 hangout): asked about widgets with keyword rich follow backlinks, "This is something I try to avoid." Earlier he had said you can make it easy for people to link to you with a widget. | PROVEN (as a statement, old) | https://www.seroundtable.com/google-widget-link-rules-update-19922.html (26 Feb 2015) |
| Cutts 2013 advised nofollow on widget links to be safe. | PROVEN (as a statement, old) | linked inside the 2015 article above |
| Barry Schwartz summary: Google mostly ignores widget links and is unlikely to penalize for them. Headline only seen, post body not read. | CLAIMED | https://www.facebook.com/barryschwartz/posts/google-mostly-just-ignores-widget-links-and-does-not-count-them-google-is-unlike/10159489460030783/ |
| Required link in a ToS or contract without letting the content owner qualify the link is link spam. So an embed license that says "you must keep the link" with a follow link is risky. | PROVEN | spam policy URL above |

What this means for a tools site (our reading, not Google's words):
- The risk is a keyword anchor, hidden link, or a link that is forced and follow, spread over many unrelated sites.
- A visible credit line "Calculator by MaterialHangar" with the brand as anchor and rel="nofollow" is the safe version. You lose ranking credit but keep referral traffic and discovery. Builds on OP23.
- A live example of the tactic: reaction-time-test.io offers embed code and says "The code includes a small credit link back to us." https://www.reaction-time-test.io/ (seen 2026-12-14). Whether that link is follow was not checked.

### 1.2 How the embed and credit link tactic really performs

| Finding | Status | Source |
|---|---|---|
| No controlled data found on embed credit links for a new site. All "every embed is a backlink" claims come from agency blogs. | CLAIMED | https://www.frac.tl/interactive-tools-link-building/ (agency blog, no numbers) |
| Calculators "build links passively" because people link to them from articles that are not about the calculator. Two examples with numbers: a hiking time calculator (Naismith's rule) with links from over 100 referring domains including the New York Times, and a wallpaper calculator with 99 referring domains to its calculators section, per Semrush. Speaker admits "terms and conditions apply" and survivor bias. | BELIEVED | https://www.staceymacnaught.co.uk/calculators-link-building-assets/ (transcript, 2024) |
| Ahrefs examples: ABV calculator, 2.3K links from 190+ domains. Already in OP19 as survivor bias. | BELIEVED | already in repo |
| An unnamed "retirement calculator earned 1,200 backlinks in year one". No company, no method. | CLAIMED | https://brimcove.com/link-building-case-study/ |

### 1.3 Asset types and honest rating for our three lanes

| Asset | Fits | Why it can earn links | Risk | Status |
|---|---|---|---|---|
| The tool itself, with a clean, shareable result URL | all | People cite it inside how-to posts (Macnaught examples) | none | BELIEVED |
| Free statistics page with own anonymous data (averages, distributions, by country or device) | TestHangar, MapHangar | Others cite one number. Example: a reaction time page says "the average (median) reaction time is 273 milliseconds, according to the data collected so far" and links its statistics page. https://humanbenchmark.com/tests/reactiontime (seen 2026-12-14) | Only publish real measured data (CLAUDE.md rule: never show an unmeasured number). A new site has no data for months | BELIEVED |
| Printable chart or cheat sheet (coverage per bag, paint per square metre, stair rise and run table, US states and capitals map) | MaterialHangar, MapHangar | Teachers, DIY bloggers and forum posters link to a printable page. No numbers found, so rating is from practitioner talk only | Must be accurate, dated and sourced. Not a duplicate of any rival | BELIEVED |
| Embeddable widget | MaterialHangar, MapHangar | See 1.1 | Link spam rules. Works against our Cloudflare free tier only if static | BELIEVED |
| Original research study with press push | all | Practitioner surveys call data-led content the main digital PR tactic (95.9 percent of surveyed digital PRs, BuzzStream state of digital PR, quoted by BuzzStream stats page). https://www.buzzstream.com/blog/link-building-statistics/ | Needs real data and real journalists. Published successes are over-represented | BELIEVED |
| Stats page of other people's numbers | any | Ahrefs' own test: statistics page, 515 emails, 36 backlinks from 32 sites, ranked #1. Ahrefs says that result used its brand. https://ahrefs.com/blog/link-building-case-study/ and https://ahrefs.com/blog/link-outreach/ (2020 and Feb 2025) | Near-copy risk, and Ahrefs is a big brand | BELIEVED |

Note on the "stats page" idea: linkyjuice reports a statistics microsite with 694 referring domains on a DR 0 domain, and BuzzStream's page at 224. Secondary source, not checked. CLAIMED. https://www.linkyjuice.com/blog/link-building-statistics

---
Part of: [Link sources](README.md)
