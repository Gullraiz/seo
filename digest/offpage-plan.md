### off-page/guide/README.md
- 8 steps, in order. Each cites rules in ../rules/. Do not skip step 1 or 8.
- Step 1: before-you-start → go/no go, accounts, log.
- Step 2: make-pages-linkable → pages worth linking to.
- Step 3: listing-pack → one pack of texts for all forms.
- Step 4: first-30-days-listings → 10–20 vetted listings.
- Step 5: own-posts-and-launches → build in public, Show HN, Product Hunt.
- Step 6: earn-links → link requests that fit the page.
- Step 7: communities → honest answers in forums/Reddit.
- Step 8: measure-and-protect → weekly checks, reviews, clean up.
- Owner stops: plan from step 4, every community post in step 7, every paid thing (never), any sign-up needing owner's separate email.
- Weak model: do only what step says; open live page same day when rule says check; if tool blocked, say so and ask; never invent a number.

### off-page/guide/step-01-before-you-start.md
- Links are smaller signal; page must come first (OP10, OP17).
- 1. Confirm site live and indexed: Search Console URL Inspection + `site:` search for ≥5 tool pages; say what each returned. If most not indexed, fix first.
- 2. Confirm each page to promote meets page checklist (rules/18-page-checklist.md): result on first screen, works on phone, no sign-up, real text.
- 3. Open Search Console: Manual Actions report, Links report. Save starting counts in link log (OP52, OP44).
- 4. Ask owner for separate email account for all sign-ups. Not owner's personal email. No password storage. Wait (OP42).
- 5. Create `off-page-link-log.csv` from `templates/off-page-link-log.csv`. One row per place (OP43).
- 6. Write list of 5–10 best tool pages to promote: one line each — search need it answers, why a person would link.
- Stop and ask if site <2 weeks old and no impressions: do steps 2–4 only (prepare), no posting.
- Output: `link-log.csv` (empty rows), `pages-to-promote.md`.

### off-page/guide/step-02-make-pages-linkable.md
- Tools earn links as shortcut for a problem people write about (OP19, OP20).
- 1. Per page to promote, write: "People who write about X link here because Y." If cannot, page not ready.
- 2. Check: stable clean URL, visible brand name, About and Contact page, real "last updated" date.
- 3. Add Share button with result text and link back (template has it). No popups.
- 4. Optional, test only (T17): "embed or cite this result" box. Plain brand name link as credit, rel="nofollow" default, visitor chooses placement (OP23). No keyword-rich credit lines.
- 5. Put plain helpful quotable text on each page: formula, typical numbers, steps.
- 6. Internal links: ≥3 links in and out of each page, natural words (OP14).
- Output: edits via normal build/preview flow. Do not publish until owner says "publish".

### off-page/guide/step-03-listing-pack.md
- Write once, reuse for forms (OP30).
- One file per site: `listing-pack/<site>.md` with:
  - One line <100 chars: what it is, who for. Plain words.
  - 60-word and 150-word description.
  - Three feature bullets, real features only. No unshowable claims.
  - Best page to link per place kind (OP31).
  - Category names, logo files (≥200×200), 3 screenshots.
  - Line: site is free, no sign-up, runs in browser.
- Text rules: no fake ratings, no "number one", no keyword lists, no long dashes. Rewrite per place so no two texts match word for word.
- Output: `listing-pack/<site>.md`.

### off-page/guide/step-04-first-30-days-listings.md
- Listings give discovery, early visits, few followed links; not ranking credit (OP26, OP27).
- 1. Candidate list of 30 places fitting site type: tool/product directories, launch sites, niche lists, open source lists. Use live web, not memory.
- 2. Per candidate, open live rules page same day, run five checks (OP28): indexed, listings persist, link type verified, audience fits, human reviews. Three fails = skip. Skip anything charging, wanting link back, or unchanged since 2019 (OP32).
- 3. Keep best 10–20. Write plan: place, page to link, exact text, rules checked on (date). Show owner. Wait for "go".
- 4. After go: ≤3 places per site per week; 5–10 per day only for batch-submission sites (OP41). Fill forms by hand. Owner types passwords, solves captchas.
- 5. After each listing live: open it, read real rel value on our link, log it (OP29). Nofollow is fine; note it.
- Never: bulk/scripted submission, paying for listings, owner's personal email, second account to vote.
- Output: filled `link-log.csv`, `listing-plan.md`.

### off-page/guide/step-05-own-posts-and-launches.md
- Real posts on build-in-public sites give chosen links, some followed (OP26, OP39).
- 1. Write 1–2 honest posts per site for DEV/Medium/Indie Hackers style: how tool works, formula/method, what was hard, real numbers from own testing. Link matching tool page once, brand name anchor. Say site is yours.
- 2. Show HN: only if tool tryable at once without sign-up and non-trivial (OP34). Post yourself, one time, plain title. Never ask friends to vote (OP35, OP40). Answer for first hours. Owner approves.
- 3. Product Hunt: real person profile, no vote requests, no bots (OP36). No ranking credit expected; link is ugc. Visit spike + one indexed page.
- 4. Do not launch same site on two big places same day. Space ≥1 week.
- 5. After each post: log it, check rel value on live link, check post indexing.
- Expected: ~3 weeks until pages indexed, ~8 weeks of very little search traffic (OP39, OP17). Do not judge before.
- Output: post drafts in `drafts/`, log rows.

### off-page/guide/step-06-earn-links.md
- Link from page already covering topic = rivals' best links (OP22, OP25).
- 1. For one tool page, search live web for pages explaining the problem: formula, how-to-check steps, buyer guides, roundups.
- 2. Keep only real, recent, person/business, not link farm. Check page has traffic or is indexed.
- 3. Per page, one short note: who you are (say site is yours), page you saw, what tool adds that page lacks, the link. No template spam. ≤10 notes/week for all sites; only after owner approves first 5 (OP41).
- 4. Expect low reply rates. Known brand got 17% links from 111 emails (OP21). Plan for much less.
- 5. If someone links, thank them. Never offer money, goods, or link swap (OP1).
- 6. Skip HARO style plans (OP24).
- Output: `outreach-log.csv` (page, contact, date, reply, link yes/no, rel).

### off-page/guide/step-07-communities.md
- Honest answers earn visits, sometimes links; spam earns bans (OP37, OP38).
- 1. Separate account looking like real person (OP36, OP42). ~2 weeks helping with no links first. Read each community's rules.
- 2. Find real questions a tool answers (e.g., "how do I check for dead pixels"). Save question link + draft answer in `drafts/`. Owner approves each draft.
- 3. Answer fully in text. Mention tool as one option, say it is yours, link only where rules allow. If tool not needed for answer, do not mention.
- 4. ~1 in 10 posts may mention our tool (OP37). Never post same text twice. Never ask for votes.
- 5. Reddit could not be opened from our tools. Owner pastes drafts, or builder reads rules page first through owner.
- 6. If post removed, do not repost. Read removal note, fix habit.
- Output: `drafts/` with question link, answer, date.

### off-page/guide/step-08-measure-and-protect.md
- Cannot improve what you do not check; junk links will appear (OP44, OP48).
- Weekly (15 min):
  1. Export "Top linking sites" from Search Console Links report. Note new domains (OP44).
  2. Check every logged link alive + rel. Update log.
  3. Look at Manual Actions (OP52). Message = stop link work, follow step 8b.
- Month 1, 2, 3 checkpoints (OP46):
  - Count real referring domains, new indexed pages, impressions, clicks, positions for promoted pages. Compare with step 1.
  - Write result in project notes. If place type gave nothing after 8 weeks, stop that type.
  - Record new facts in `knowledge/findings/` (see HOW-TO-UPDATE).
- Junk links: do nothing (OP48). Do not disavow (OP49).
- 8b. Manual action for unnatural links: list links, ask removal or nofollow, disavow only what cannot be removed, ask review with proof (OP8). Tell owner at once.
- Stop link work when: pages not ranking due to page quality, or site not indexed. Fix first (OP17).
- Output: weekly line in `link-log.csv`, short month 1/2/3 note.

### off-page/competitors/README.md
- Pulled 2026-12-13 with DataForSEO Backlinks (bulk ranks, bulk referring domains, bulk page summary, referring domains, anchors, domain intersection). ~25 calls, <$1. Raw numbers in owner's project folder. Rivals public; own sites excluded.
- Files: 01-numbers-by-lane.md (RD, nofollow share, size classes); 02-device-tests-lane.md; 03-location-tools-lane.md; 04-home-calculators-lane.md; 05-junk-network.md; 06-gaps-and-realistic-links.md.
- Repeat for new site (~10 calls):
  1. List 10–15 domains from live results pages of keywords (step 3 of keyword workflow). Add 2–3 big names.
  2. One `bulk_ranks` + one `bulk_referring_domains` for all. Save both. Own domain as zero line.
  3. One `bulk_pages_summary` for small/mid rivals. Read: RD, nofollow share, TLD mix, platform types, link positions, spam score, broken backlinks.
  4. For 2–3 small rivals that rank: `referring_domains` sorted by rank with floor (rank >150), `anchors` sorted by backlinks. Real brand/page titles = earned; ad text = bought.
  5. One `domain_intersection` of 3 rivals same lane. Domains linking all three, not junk = real prospects.
  6. Log every call in project call log first (read before calling). Backlink data thin for domains <6 months; do not judge.
- Limit: DataForSEO sees only crawled links. Own domains showed 0 RD on 2026-12-13; Search Console is truth for own links.

### off-page/competitors/01-numbers-by-lane.md
- RD = referring domains. NF = share nofollow only. Rank = DataForSEO 0–1000.
- Tests: zoomtest.com 23/97/14%; spacebarcounter.net 88/160/18%; mouse-test.com 190/114/19%; testmyscreen.com 120/317/46%; deadpixeltest.org 194/602/55%; clickspeedtester.com 185/809/46%; gamepad-tester.com 264/825/42%; cpstest.org 245/1469/65%; keyboardtester.com 287/1157/46%; testufo.com 368/2786/34%.
- Map: whatsmyzip.com 51/100/13%; gps-coordinates.org 250/960/40%; findlatitudeandlongitude.com 251/1247/51%; mapdevelopers.com 344/1695/41%; latlong.net 399/6358/34%; seterra.com 375/7326/11%.
- Calc: handycraftshub.com 111/88/19%; concretecalculatormax.com 87/101/12%; howmuchconcrete.io 99/112/13%; calculatorplustools.com 175/127/29%; wowa.ca 335/4398/30%; quikrete.com 386/3705/21%; calculatorsoup.com 415/10177/39%; inchcalculator.com 472/11606/17%; calculator.net 433/22822/30%; omnicalculator.com 479/24150/30%.
- Size classes on page one: small (<200 RD), mid (300–2000), big (3000+). Most page-one long-tail tool results are small or mid. Source D1. "Small sites can rank": BELIEVED (OP13).

### off-page/competitors/02-device-tests-lane.md
- Rivals: cpstest.org, clickspeedtester.com, mouse-test.com, deadpixeltest.org, testmyscreen.com, spacebarcounter.net, zoomtest.com, keyboardtester.com, onlinemictest.com, mictests.com, hardwaretester.com, testufo.com, gamepad-tester.com, monitortests.com.
- D1 2026-12-13:
  - Mid rivals (300–1500 RD) mostly blogs/CMS/small org. cpstest.org: blogs 451, org 435, CMS 388, news 84, message boards 18, wikis 6. ~65% of linking pages nofollow.
  - Links in article body: deadpixeltest.org 562/1103 linking pages inside article; few footers.
  - TLDs mostly .com + long tail .xyz, .online, .site, blogspot, .fr, .ru, .cn. Many low value.
  - cpstest.org and deadpixeltest.org have no linking domain rank >150. Whole profile = small sites. Page one reached without strong links.
  - clickspeedtester.com: 285,931 backlinks; 284,409 from one Canadian site; 285,439 broken. Real strength = 809 domains.
  - Very small rivals (zoomtest.com, spacebarcounter.net, mouse-test.com): 100–160 domains, spam score 38–61, mostly junk network (05).
- Reading: people write how-to/gear posts, link test page inside text. Fits "how to test your mouse" / "check dead pixels". Status: BELIEVED, from link position data, not from opening pages.

### off-page/competitors/03-location-tools-lane.md
- Rivals: gps-coordinates.org, latlong.net, findlatitudeandlongitude.com, mapdevelopers.com, freemaptools.com, distance.to, mapchart.net, seterra.com, whatsmyzip.com.
- D1 2026-12-13:
  - gps-coordinates.org (960 RD, since 2019): blogs 888, CMS 844, org 620 linking pages. 139 links from .org.ph, 84 from pages.dev, 31 from web.app. Only 3 linking domains rank >150, all sitewide/footer.
  - findlatitudeandlongitude.com (1247 RD): blogspot 425, blogs 1703, nav links 318 (sitewide). Old blogroll style.
  - mapdevelopers.com (1695 RD, 13,076 backlinks): 3,085 links from one .org (ham radio, tool linked from pages); image links from event/party sites (kiddyskingdom.com 276, phillipsweddings.com 225, in articles); footers 714. Spam score 13. Tool people embed/cite.
  - seterra.com (7326 RD): 11% nofollow. Quiz site; teachers/schools link, mostly dofollow.
  - whatsmyzip.com: ~100 RD, mostly junk.
- Reading: location tools get links from small business/hobby sites using tool for own users (events, ham radio, real estate). Quiz/map games get school/teacher links. Status: BELIEVED, from link types/positions, not from opening pages.

### off-page/competitors/04-home-calculators-lane.md
- Rivals: concretecalculatormax.com, howmuchconcrete.io, handycraftshub.com, calculatorplustools.com, wowa.ca, quikrete.com, calculatorsoup.com, inchcalculator.com, calculator.net, omnicalculator.com.
- D1 2026-12-13:
  - Small calculator sites on page one: 88–127 RD, spam score 19–48. Anchors include "High Quality Dofollow Backlinks DA 50 PA 40 Premium PBN Network Service concretecalculatormax.com ..." (36 links), "Premium Guest Post Service ... Improve Google Rankings" (35+7). Sold/spam links. Earned part small: ~40 links from one US article site, brand anchor, 40/41 nofollow, plus few contractor/niche sites.
  - inchcalculator.com (11,606 RD, spam score 9): 313,843 backlinks. Top sources: sitewide footers 29,451, sidebars 16,589, image links 37,243, blogs/web.app/blogspot. .edu.pe 1,916 links. 17% domains nofollow.
  - wowa.ca (4,398 RD): mostly Canadian real estate/finance sitewide links.
  - Most high-rank linkers across rivals link sitewide from footer/sidebar/image of small business sites. Useful tool gets placed on their site.
  - calculator.net, omnicalculator.com (22k–24k RD) out of reach. Path = long tail pages where small sites already rank.
- Reading: for new calculator site, handful of real links from home project blogs, contractor sites, DIY forums is honest goal. Status: BELIEVED.

### off-page/competitors/05-junk-network.md
- Test 1: domain intersection of 3 small rivals different lanes (zoomtest.com, whatsmyzip.com, concretecalculatormax.com). 46 domains link to all three.
- Test 2: 3 mid rivals per lane (cpstest/clickspeedtester/deadpixeltest; gps-coordinates/mapdevelopers/findlatitudeandlongitude; inchcalculator/calculatorsoup/wowa). Hundreds shared domains each; same names recur.
- Facts (D1 2026-12-13):
  - Same junk domains (wioutlet.com, totoonepick.com, teaserspublichouse.com, prepaidgiftbalance.online, onlinegamblingbonus.online, demirlaw.com, leaptimes.com, etc.) link to unrelated sites in 3 lanes. First seen mostly last 3 months.
  - Features: rank 0, spam score 60–90, TLDs .online .shop .click .site .cyou .xyz, topics casino/pharma/loans/sports betting/"backlink service". Dofollow, no rel.
  - Same junk on sites ranked for years. Does not explain rank; Google likely ignores (OP48).
  - Honest shared real linkers: siteprice.org, statpit.com, gaugius.com — all nofollow. Appear once site has traffic. No action.
- Rule: do not buy, copy, or react (OP50, OP51). Site with only junk links worse than none; manual action possible (S7).

### off-page/competitors/06-gaps-and-realistic-links.md
- New site has no links; every rival link type is a gap. Which can be closed honestly/free:
  - Blog/CMS posts mentioning tool inside article: Yes, slowly. Be useful tool for posts people already write. Find pages, send one short note. Status B.
  - Small business/hobby/event sites using tool for own users: Yes, slowly. Tools fitting their users + optional embed/credit (OP23). Status T.
  - Sitewide footer/sidebar links: No, do not seek. Google lists as spam (OP1). Come when owner chooses. n/a.
  - Teacher/school links for quizzes: Yes. Quiz/map game pages, no sign-up, listed on teacher resource pages. Not verified, test. Status T.
  - Free directory/launch listings: Yes, but nofollow. Visits/discovery, not credit (OP26). Status P.
  - Dev/build-in-public posts (DEV, Medium, Indie Hackers, Hashnode): Yes. Real posts. DEV/Medium in-article can be dofollow; Hashnode/Indie Hackers nofollow (OP26, OP39). Status B.
  - Press/expert quote requests: Weak. HARO gone (OP24). Status P.
  - Sold PBN/guest post links: Never. OP1, OP51. Status P.
  - Edu/gov links: Only if earned. Do not buy/beg. School/city page may list useful tool. Status B.
- Planning target for new tool site (estimate, not data): 20–50 real RD by month 6. Small rivals rank at 90–160 total, mostly junk; clean 20–50 realistic for long tail. Check at week 12 (T15).

### off-page/sources.md
- All read 2026-12-13.
- Google primary: S1 spam policies link spam; S2 qualify outbound links; S3 spam updates/SpamBrain; S6 links and anchor text best practices; S7 manual actions unnatural links; S11 SEO starter guide promoting your site; S18 disavow tool.
- Google staff statements (via news): S4 office hours Nov 2022 (SEJ) link signal impact; S5 Mueller Apr 2021 links too fast (SER); S8 Mueller Apr 2024 over-focusing on links (SEJ); S15 Mueller Apr 2023 most such links do nothing (SER); S16 Mueller Jun 2021 bad links ignored (SER); S17 Mueller Feb 2019 backlink bombing (SEJ); S12 2024 leak link takeaways (SEL, interpretation not Google).
- More: sources-2.md.

### off-page/sources-2.md
- All read 2026-12-13.
- Studies/write-ups: S9 Ahrefs links matter less but still matter (1M keywords); S10 Ahrefs links from pages with traffic; S14 Ahrefs backlink growth of top pages (2018); S19 Ahrefs linkable assets (2018/2020); S20 Ahrefs 111 outreach emails; S21 Ahrefs HARO shut down; S22 HackerNoon rel check on 20 platforms (Sept 2026); S23 Indie Hackers 160 directory submissions; S24 DEV 3-month directory journey 5 sites; S25 DEV where to list/what to skip; S26 DEV week 5 backlinks and Search Console counts; S13 Indie Hackers first 1,000 visitors free tool site; S30 Indie Hackers 4 Reddit accounts banned; S31 Bruce Clay 17 ways link building goes wrong.
- Platform rules: S27 Show HN; S28 HN guidelines; S29 Product Hunt community guidelines.
- Data: D1 DataForSEO Backlinks API pulls 2026-12-13 (~25 calls, 26 rival domains). Summary tables in competitors/. Raw files in owner's project folder.
- Caution: Indie Hackers/DEV posts single-author small samples; leak article interpretation; Ahrefs studies correlations; vendor blogs sell link tools. Weigh accordingly.