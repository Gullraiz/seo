### rules/23-off-page-links.md
- Read full set in `off-page/README.md`; follow steps in `off-page/guide/README.md`
- Page quality, indexing, search fit first; links smaller signal (OP10, OP17)
- Never make links mainly to move rankings: no paid, traded, automated, mass directory, optimized anchor links (OP1)
- Google neutralizes most spam links; credit not returned (OP4)
- Most launch/directory links nofollow or ugc; use for discovery, verify real rel (OP26, OP29)
- Earn links by being shortcut for problem people already write about (OP19, OP20)
- Say site is yours; never ask for votes; separate account (OP40, OP42)
- Max 3 new places per site per week, logged in link log (OP41, OP43)
- Count referring domains in Search Console, not backlinks or third-party scores (OP12, OP45)
- Ignore junk links; disavow only after manual action (OP48, OP49)

### off-page/README.md
- Built 2026-12-13 from Google pages, practitioner write-ups, backlink data for 30+ rival sites in 3 lanes (device tests, location tools, home project calculators)
- Statuses: PROVEN, BELIEVED, TESTING, DISPROVEN (key in `../knowledge/EVIDENCE.md`); PROVEN = Google said it or dataset shows it; not shown to raise our rankings; sites days old
- Links smaller signal than before; correlate weakly with rank (OP10, OP11, OP17)
- Do page first: tool fits one search need, indexed, fast, clearly useful
- Never make links mainly to move rankings; paid, traded, automated, mass directory, optimized guest post, signature links = link spam (OP1)
- Google neutralizes most spam links; no credit back (OP4)
- Most launch/directory links nofollow or ugc; discovery + few visitors, not ranking credit (OP26)
- Small rivals rank page one with 90–160 referring domains, most junk (OP13, OP50); realistic first target 20–50 real domains per site over months
- Free tools earn links as shortcut for problem people already write about (OP19, OP20)
- Community posts: give value first, say tool is yours, never ask for votes (OP34–OP38)
- Count referring domains in Search Console, not backlinks or third-party scores (OP12, OP45)
- Ignore junk links; disavow only after manual action (OP48, OP49)
- Folders: `rules/` (rules by topic with status/sources), `competitors/` (backlink profiles by lane + gaps), `guide/` (8-step to-do), `sources.md`/`sources-2.md` (sources with date read), `research-limits.md` (unchecked items + next checks), `../templates/off-page-link-log.csv` (link log layout)
- Evidence register: `../knowledge/evidence/09-off-page-links.md`; planned checks T15–T18 in `../knowledge/tests/05-off-page-links.md`

### off-page/rules/README.md
- Status key: P=PROVEN, B=BELIEVED, T=TESTING, D=DISPROVEN; IDs stable; sources numbered in `../sources.md`
- Files: `01-safe-and-spam.md` OP1–OP9; `02-do-links-matter.md` OP10–OP18; `03-what-earns-links.md` OP19–OP25; `04-launch-places-and-directories.md` OP26–OP33; `05-communities.md` OP34–OP40; `06-pace-accounts-measure.md` OP41–OP47; `07-junk-links-and-disavow.md` OP48–OP52
- Add rule: next free ID in right file, add row to `../../knowledge/evidence/09-off-page-links.md`

### off-page/rules/01-safe-and-spam.md
- OP1 P: Links made mainly to change rankings = link spam; Google lists: buying/selling links, excessive link exchanges, automated link creation, required links in terms/contracts, advertorials/guest posts/press releases passing credit or optimized anchors, low-quality directory/bookmark links, optimized links in forum posts/signatures, keyword-rich widget links, widely spread footer links
- OP2 P: Paid/traded links allowed only with rel="sponsored" or rel="nofollow"; never accept/give unmarked one
- OP3 P: User-posted links (comments, forums) should be rel="ugc" or "nofollow"; Google treats as hints, not commands
- OP4 P: Google removes effect of spammy links; ranking benefit lost and "cannot be regained"; policy-breaking sites can rank lower or vanish
- OP5 P (statement): Google office hours Nov 2022: link building campaigns "essentially link spam", detected and nullified at scale; do not run campaigns; do single, human, justified placements
- OP6 P (statement): Do not make links yourself where page owner did not choose to link; Mueller 2021: "we don't count links like that"
- OP7 P: On own pages, nofollow only for untrusted sources, never on every outside link; mark paid links sponsored
- OP8 P: Manual action for unnatural links: remove or nofollow links first, disavow only what cannot remove, then review request with proof; mass disavow = "not a good-faith effort"
- OP9 B: Anchor text for own links: brand name, tool name, or plain URL; no exact keyword anchors; descriptive link text on own pages OK, optimized anchors in spam list

### off-page/rules/02-do-links-matter.md
- OP10 P (statement): Backlinks much weaker signal than at start (Google office hours Nov 2022); Mueller Apr 2024: don't focus on absolute count, over-focusing wastes time
- OP11 P (as correlation): Links correlate weakly with rank; Ahrefs top 1,000,000 US keywords Spearman: referring domains 0.255, backlinks 0.248, Domain Rating 0.131; correlation not cause; higher for high-volume, branded, local, informational queries
- OP12 P: Count referring domains, never raw backlinks; site-wide links inflate counts (one rival: 285,931 backlinks from 809 domains, 284,409 from one site)
- OP13 B: Page can reach page one with few links; small rival tool sites rank with ~90–160 referring domains; Ahrefs study of 44,589 keywords: only 1 SERP in 2,229 had link from trafficked page to every top result
- OP14 P: Links matter for discovery; Google finds most new pages through links from known pages; link from crawled page speeds finding new tool page
- OP15 B: Link value likely depends on relevance, country, freshness, source trust; 2024 leak shows attributes exist, not weights; don't build strategy on exact claims
- OP16 B: No sign natural-looking link pace judged "too fast" by Google; Mueller 2021: "We don't count links like that"; pace limits (OP41) are safety/effort, not Google limit
- OP17 B: Order of work: page quality and search fit first, indexing second, links third; new domain gets near zero organic traffic ~8 weeks regardless
- OP18 P (old data): Links take months; Ahrefs 2018: top-ranked pages gained ~5–14.5% more referring domains per month; plan in quarters

### off-page/rules/03-what-earns-links.md
- OP19 B: Online tools/calculators are link magnet type; Ahrefs examples: ABV calculator 2.3K links from 190+ domains, Adobe Shortcut Mapper 280+ links from 130+ domains; old, survivor bias; most tools earn little
- OP20 B: Tool earns links when shortcut for problem people already write about; find pages explaining manual formula/problem, offer tool as shortcut; do not mass mail
- OP21 P (one test), B for us: Outreach only works with something worth linking; Ahrefs test: 111 emails, 41% replied, 17% gave link, mostly known brand; no-name site expect far less; track replies, send few, personal, relevant
- OP22 B: Real high-authority links on rival tool pages from small business/hobby sites linking inside articles, footers, sidebars, or with image; seen on 6 of 8 rivals checked; make output easy to cite/embed with plain brand credit
- OP23 T (T17): Embed/share box with credit link pattern on rival sites, but Google lists keyword-rich widget links and widely spread footer links as spam; if offered: brand name anchor only, visitor chooses placement, credit link rel="nofollow" by default
- OP24 P (event): Press/journalist request sites not a plan; HARO shut by Cision April 2024 after AI spam pitches, replaced by paid product; do not plan on it
- OP25 B: Pitch people already linking to weaker pages on same topic, and resource lists on topic; do not pitch competitors' linkers in bulk; one short honest email, say what is different, accept no

### off-page/rules/04-launch-places-and-directories.md
- OP26 P (snapshot): Most launch/directory links pass little or no ranking credit; check 20 platforms 17–18 Sept 2026: dofollow = Dev.to in-article, PyPI project field, Substack, Blogspot, small niche blogs; nofollow = Hashnode, SaaSHub, AlternativeTo, Indie Hackers, Awwwards, Uneed; UGC = Product Hunt, HackerNoon, Dev.to profile field; policies change, check live link on day
- OP27 B (two small author-run tests): Directories bring breadth not weight; ~160 submissions: 171 sessions out of ~3,300 (5%), BetaList gave 94, DR 12; another: 200+ submitted, ~110 listed, 60+ dead/fake, 30+ paid despite saying free, DR 20–29 after 3 months, traffic flat
- OP28 B: 10–20 relevant listings beat 100 spam submissions; start with 5–10 in month one; before each check: site indexed, listings persist, link type verified, audience relevant, human reviews; three fails = skip
- OP29 B: After listing live, open it and check real rel value on link; log it; never assume dofollow
- OP30 B: Write different description for each place; do not paste one text everywhere
- OP31 B: Build target page before submitting; link tool page that fits place, not only home page
- OP32 B (also OP1): Skip: paid "featured" slots with no traffic proof, lists of 500+ sites sold as mass submission, anything needing link back, directories not updated since 2019, free tiers nofollow while "dofollow" paid
- OP33 B (one case): Search Console shows far more external links than third-party tools (56 vs 4 in one case); trust Links report, not tool scores

### off-page/rules/05-communities.md
- OP34 P: Show HN for things people can try; not allowed: landing pages, sign-up pages, blog posts; project must be non-trivial, built by you, work without sign-up; do not ask friends to upvote/comment
- OP35 P: Hacker News not for mainly promotion; do not solicit votes/comments; own work now and then fine
- OP36 P: Product Hunt: no asking for upvotes, no bots, no paid votes; profiles must show real person; breaking can remove post/account; website link rel="ugc"
- OP37 B (one write-up, Reddit unreachable): Reddit: ~90% real help to 10% promotion, ~2 weeks useful comments before any mention, never same comment twice, no links in comments unless rules allow, use weekly self-promo threads; 4 accounts banned for early links and copied comments; check each subreddit sidebar
- OP38 B: Link drops in unrelated communities ignored or removed
- OP39 B (one case): Build in public posts (DEV, Medium, Indie Hackers) + Product Hunt launch gave visits and links; Google indexed tool pages in ~3 weeks; first 8 weeks almost no search traffic
- OP40 P: Always say site is yours; never use second account to vote or praise; also platform rules

### off-page/rules/06-pace-accounts-measure.md
- OP41 B (own rule): Pace: max 3 new places per site per week, 6 per week over all sites, different days; directories in batches of 5–10; safety/effort limit, Google gives no number
- OP42 B (owner rule + S29): Use one separate email account for all link sign-ups; never owner's personal one; never type/store passwords in files; platforms want real person behind profile
- OP43 B: Keep link log: one row per place, date, our page, status, live URL, rel value found, account label, notes; never submit same place twice; layout: `templates/off-page-link-log.csv`
- OP44 B: Measure with Search Console Links report (free); track new referring domains per week; weekly check each logged link alive and rel value
- OP45 B: Judge by indexing speed, impressions, rank, clicks; DR, DA, Authority Score are third-party guesses, not Google metrics
- OP46 B: First review week 4–8, full link review week 12; do not judge link work before week 8 on new domain
- OP47 B: Do not copy rival's link count; their sites 3–6 years older; compare rank and page quality first

### off-page/rules/07-junk-links-and-disavow.md
- OP48 P (statements): Ignore spam links pointing at us; Mueller: most "do nothing", ignored for years (2023); jump 2,000→12,000 referring domains in a month: "do nothing" (2019); dropped links "generally" not counted against site they were dropped on (2021)
- OP49 P: Disavow only with manual action, or for links we paid for or made; misuse can harm; does not work on Domain properties in Search Console
- OP50 P (data, 2026-12-13): Junk links appear on rivals that rank; ~45 junk domains (.online, .shop, .click, casino, pharma, "backlink service" pages, spam score 60–90) link to unrelated sites in all three lanes at once; spam network, not earned; do not read as cause of rival's rank
- OP51 P (data) + OP1: Small rival sites show anchors that are literal ads: "Premium PBN Network Service", "Premium Guest Post Service ... Improve Google Rankings"; sold link blasts or negative SEO; never buy, never imitate
- OP52 P: Check Search Console for Manual Actions message after launch and after each month of link work; no message = nothing to fix

### off-page/research-limits.md
- Reddit blocked every tool (Claude browser, Chrome extension, Apify web browser actor, page fetch) on 2026-12-13; no first-hand Reddit stories; OP37 rests on one Indie Hackers write-up; next: owner reads subreddit rules and pastes them; retry paid Reddit scraper only if owner agrees to cost
- Hacker News search via Algolia API returned nothing; no HN case studies read; next: read specific Show HN threads by link
- Did not open pages linking to rivals; link types/positions from API fields, not reading pages; next: open 5 linking pages per rival lane before outreach (step 6)
- Backlink data on young domain thin; do not judge own links with DataForSEO; use Search Console; run weekly Links report
- Practitioner sources small single-author tests; OP27, OP39 BELIEVED only; tests T15, T16 on own link log
- Leak article is interpretation; OP15 BELIEVED only; do not build on it
- Rival pages that "rank because of links" cannot be proven from data; cannot separate links from page quality; T15 compares our rank growth with link growth at week 12
- Tool notes: DataForSEO backlink endpoints return very large JSON for intersection calls (100 KB for 40 rows); save file, read with script, set filter (rank above 150 or spam score below 30); Apify web browser actor returned empty text for Reddit, Quora, Quizlet (HTTP 403)

### knowledge/evidence/09-off-page-links.md
- Each rule, text, sources in `off-page/rules/`; status key P/B/T/D; none checked against our own ranking outcomes yet
- OP1–OP9: link spam/safe; P except OP9 (B); file 01-safe-and-spam.md; next: none, re-read Google pages each quarter
- OP10–OP18: how much links matter, how to count; P as statements/correlations, B rest; file 02-do-links-matter.md; next: T15 at week 12
- OP19–OP25: what earns links for tool sites; B, OP23 T; file 03-what-earns-links.md; next: T16, T17
- OP26–OP33: directories, launch sites; P for rel snapshot, B rest; file 04-launch-places-and-directories.md; next: T16
- OP34–OP40: HN, Product Hunt, Reddit, build posts; P for platform rules, B for Reddit/posts; file 05-communities.md; next: read rules again on the day
- OP41–OP47: pace, accounts, measuring; B; file 06-pace-accounts-measure.md; next: T15
- OP48–OP52: junk links, disavow; P; file 07-junk-links-and-disavow.md; next: T18
- Dated finding: `../findings/2026-12-13-off-page-link-research.md`