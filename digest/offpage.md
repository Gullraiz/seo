### rules/23-off-page-links.md
- Read `off-page/README.md`; follow `off-page/guide/README.md`.
- Page quality, indexing, search fit first; links smaller signal (OP10, OP17).
- Never make links mainly to move rankings: no paid, traded, automated, mass directory, optimized anchor links (OP1).
- Google neutralizes most spam links, no credit returned (OP4).
- Most launch/directory links nofollow or ugc; use for discovery, verify real rel (OP26, OP29).
- Earn links by being shortcut for problem people already write about (OP19, OP20).
- Say site is yours; never ask for votes; separate account (OP40, OP42).
- Max 3 new places/site/week, logged in link log (OP41, OP43).
- Count referring domains in Search Console, not backlinks/third-party scores (OP12, OP45).
- Ignore junk links; disavow only after manual action (OP48, OP49).

### off-page/README.md
- Statuses: PROVEN, BELIEVED, TESTING, DISPROVEN (key in `../knowledge/EVIDENCE.md`). PROVEN = Google said it or dataset shows it; not proven to raise our rankings.
- 10 lines:
  1. Links smaller signal; weak rank correlation (OP10, OP11, OP17).
  2. Page first: fits one search need, indexed, fast, useful.
  3. Never links mainly for rankings: paid, traded, automated, mass directory, optimized guest post, signature links = spam (OP1).
  4. Google neutralizes spam links, no credit back (OP4).
  5. Most launch/directory links nofollow/ugc; discovery + few visitors, not credit (OP26).
  6. Small rivals rank page one with 90–160 referring domains, mostly junk (OP13, OP50). First target: 20–50 real domains/site over months.
  7. Free tools earn links as shortcut for problem people write about (OP19, OP20).
  8. Community posts: give value first, say tool is yours, never ask for votes (OP34–OP38).
  9. Count referring domains in Search Console, not backlinks/third-party scores (OP12, OP45).
  10. Ignore junk links; disavow only after manual action (OP48, OP49).
- Folders: `rules/`, `competitors/`, `guide/` (8 steps), `sources.md`, `sources-2.md`, `research-limits.md`, `../templates/off-page-link-log.csv`.
- Evidence register: `../knowledge/evidence/09-off-page-links.md`. Planned checks T15–T18 in `../knowledge/tests/05-off-page-links.md`.

### off-page/rules/README.md
- Status key: P=PROVEN, B=BELIEVED, T=TESTING, D=DISPROVEN. IDs stable. Sources numbered in `../sources.md`.
- Files: 01-safe-and-spam (OP1–OP9), 02-do-links-matter (OP10–OP18), 03-what-earns-links (OP19–OP25), 04-launch-places-and-directories (OP26–OP33), 05-communities (OP34–OP40), 06-pace-accounts-measure (OP41–OP47), 07-junk-links-and-disavow (OP48–OP52).
- Add rule: next free ID in file, add row to `../../knowledge/evidence/09-off-page-links.md`.

### off-page/rules/01-safe-and-spam.md
- OP1 P: Links made mainly to change rankings = link spam. Google lists: buying/selling links, excessive exchanges, automated creation, required links in terms/contracts, advertorials/guest posts/press releases passing credit or optimized anchors, low quality directory/bookmark links, optimized forum/signature links, keyword-rich widget links, widely spread footer links.
- OP2 P: Paid/traded links only with rel="sponsored" or rel="nofollow". Never accept/give unmarked.
- OP3 P: User-posted links (comments, forums) rel="ugc" or "nofollow". Hints, not commands.
- OP4 P: Google removes effect of spammy links; benefit lost, "cannot be regained". Sites can rank lower or vanish.
- OP5 P (statement): Nov 2022 office hours: link building campaigns "essentially link spam", detected/nullified at scale. No campaigns; single, human, justified placements.
- OP6 P (statement): Don't make links yourself where page owner didn't choose to link. Mueller 2021: "we don't count links like that".
- OP7 P: Own pages: nofollow only for untrusted sources, never every outside link. Mark paid links sponsored.
- OP8 P: Manual action: remove/nofollow links first, disavow only what can't remove, then review with proof. Mass disavow = "not a good-faith effort".
- OP9 B: Anchor text for own links: brand, tool name, or plain URL. No exact keyword anchors.

### off-page/rules/02-do-links-matter.md
- OP10 P (statement): Backlinks much weaker signal than at start (Nov 2022). Mueller Apr 2024: don't focus on absolute count; over-focusing wastes time.
- OP11 P (correlation): Links correlate weakly with rank. Ahrefs top 1M US keywords: referring domains 0.255, backlinks 0.248, DR 0.131 (Spearman). Higher for high volume, branded, local, informational.
- OP12 P: Count referring domains, never raw backlinks. Example: 285,931 backlinks from 809 domains; 284,409 from one site.
- OP13 B: Page one possible with few links. Small rivals: ~90–160 referring domains. Ahrefs 44,589 keywords: only 1 SERP in 2,229 had link from trafficked page to every top result.
- OP14 P: Links matter for discovery. Google finds most new pages via links from known pages.
- OP15 B: Link value likely depends on relevance, country, freshness, source trust. 2024 leak shows attributes exist, not weights. Don't build on exact claims.
- OP16 B: No sign Google judges natural pace as "too fast". Mueller 2021: "We don't count links like that". OP41 pace = safety/effort, not Google limit.
- OP17 B: Order: page quality/search fit first, indexing second, links third. New domain ~8 weeks near zero organic traffic.
- OP18 P (old data): Links take months. Ahrefs 2018: top pages gained ~5–14.5% more referring domains/month. Plan in quarters.

### off-page/rules/03-what-earns-links.md
- OP19 B: Tools/calculators are link magnet type. Ahrefs examples: ABV calculator 2.3K links/190+ domains, Adobe Shortcut Mapper 280+ links/130+ domains. Survivor bias; most tools earn little.
- OP20 B: Tool earns links as shortcut for problem people already write about. Find pages explaining manual formula/problem; offer tool as shortcut. No mass mail.
- OP21 P (one test), B for us: Outreach only works with something worth linking. Ahrefs test: 111 emails, 41% replied, 17% linked, mostly known brand. No-name site: expect far less. Track replies; few, personal, relevant.
- OP22 B: Real high-authority links on rival tool pages from small business/hobby sites linking in articles, footers, sidebars, images. Seen on 6 of 8 rivals. Make output easy to cite/embed with plain brand credit.
- OP23 T (T17): Embed/share box with credit link pattern on rivals, but keyword-rich widget links and widely spread footer links = spam. If offered: brand anchor only, visitor chooses, credit link rel="nofollow" by default.
- OP24 P (event): HARO shut by Cision April 2024 after AI spam; replaced by paid product. Don't plan on it.
- OP25 B: Pitch people linking to weaker pages on same topic; pitch resource lists. Not competitors' linkers in bulk. One short honest email, say what's different, accept no.

### off-page/rules/04-launch-places-and-directories.md
- OP26 P (snapshot): Most launch/directory links pass little/no credit. Check 17–18 Sept 2026, 20 platforms: dofollow = Dev.to in-article, PyPI project field, Substack, Blogspot, small niche blogs. Nofollow = Hashnode, SaaSHub, AlternativeTo, Indie Hackers, Awwwards, Uneed. UGC = Product Hunt, HackerNoon, Dev.to profile. Check live link on day.
- OP27 B (two small tests): Directories bring breadth not weight. ~160 submissions: 171 sessions/~3,300 (5%), BetaList gave 94, DR 12. Another: 200+ submitted, ~110 listed, 60+ dead/fake, 30+ paid despite free, DR 20–29 after 3 months, traffic flat.
- OP28 B: 10–20 relevant listings beat 100 spam. Start 5–10 in month one. Before each: site indexed, listings persist, link type verified, audience relevant, human reviews. Three fails = skip.
- OP29 B: After listing live, open it, check real rel value on link. Log it. Never assume dofollow.
- OP30 B: Different description per place. No pasting one text everywhere.
- OP31 B: Build target page before submitting; link tool page that fits place, not only home page.
- OP32 B (also OP1): Skip: paid "featured" slots without traffic proof, lists of 500+ sites sold as mass submission, anything needing link back, directories not updated since 2019, free tiers nofollow while "dofollow" paid.
- OP33 B (one case): Search Console shows far more external links than third-party tools (56 vs 4). Trust Links report, not tool scores.

### off-page/rules/05-communities.md
- OP34 P: Show HN for things people can try. Not allowed: landing pages, sign-up pages, blog posts. Must be non-trivial, built by you, works without sign-up. Don't ask friends to upvote/comment.
- OP35 P: HN not for mainly promotion. No soliciting votes/comments. Own work now and then fine.
- OP36 P: Product Hunt: no asking for upvotes, no bots, no paid votes. Profiles show real person. Breaking can remove post/account. Website link rel="ugc".
- OP37 B (one write-up, Reddit unreachable): Reddit: ~90% real help to 10% promotion, ~2 weeks useful comments before mention, never same comment twice, no links in comments unless rules allow, use weekly self-promo threads. Four accounts banned for early links/copied comments. Check each subreddit sidebar.
- OP38 B: Link drops in unrelated communities ignored or removed.
- OP39 B (one case): Build in public posts (DEV, Medium, Indie Hackers) + Product Hunt launch gave visits/links. Google indexed tool pages ~3 weeks. First 8 weeks almost no search traffic.
- OP40 P: Always say site is yours. Never second account to vote/praise. Platform rules say same.

### off-page/rules/06-pace-accounts-measure.md
- OP41 B (own rule): Max 3 new places/site/week, 6/week all sites, different days. Directories in batches of 5–10. Safety/effort limit; Google gives no number.
- OP42 B (owner rule + S29): One separate email account for all link sign-ups. Never owner's personal one. Never type/store passwords in files. Platforms want real person behind profile.
- OP43 B: Link log: one row per place, date, our page, status, live URL, rel value found, account label, notes. Never submit same place twice. Layout: `templates/off-page-link-log.csv`.
- OP44 B: Measure with Search Console Links report (free). Track new referring domains/week. Weekly check each logged link alive and rel.
- OP45 B: Judge by indexing speed, impressions, rank, clicks. DR, DA, Authority Score = third-party guesses, not Google metrics.
- OP46 B: First review week 4–8, full link review week 12. Don't judge link work before week 8 on new domain.
- OP47 B: Don't copy rival's link count. Their sites 3–6 years older. Compare rank and page quality first.

### off-page/rules/07-junk-links-and-disavow.md
- OP48 P (statements): Ignore spam links pointing at us. Mueller: most "do nothing", ignored for years (2023). Jump 2,000→12,000 referring domains/month: "do nothing" (2019). Dropped links "generally" not counted against target (2021).
- OP49 P: Disavow only with manual action, or for links we paid for/made. Misuse can harm. Doesn't work on Domain properties in Search Console.
- OP50 P (data, 2026-12-13): Junk links on ranking rivals. ~45 junk domains (.online, .shop, .click, casino, pharma, "backlink service" pages, spam score 60–90) link to unrelated sites in all three lanes at once = spam network, not earned. Not cause of rival rank.
- OP51 P (data) + OP1: Small rival anchors literal ads: "Premium PBN Network Service", "Premium Guest Post Service ... Improve Google Rankings". Sold link blasts or negative SEO. Never buy, never imitate.
- OP52 P: Check Search Console Manual Actions after launch and after each month of link work. No message = nothing to fix.

### off-page/research-limits.md
- Reddit blocked all tools 2026-12-13 → OP37 rests on one Indie Hackers write-up. Next: owner reads subreddit rules, pastes them; paid Reddit scraper only if owner agrees to cost.
- HN search via Algolia API returned nothing → no HN case studies read. Next: read specific Show HN threads by link.
- Didn't open pages linking to rivals → link types/positions from API fields only. Next: open 5 linking pages per rival lane before outreach (step 6).
- Backlink data on young domain thin → don't judge own links with DataForSEO; use Search Console weekly Links report.
- Practitioner sources small single-author tests → OP27, OP39 BELIEVED only. Tests T15, T16 on own link log.
- Leak article interpretation → OP15 BELIEVED only. Don't build on it.
- Rival pages "rank because of links" unprovable → can't separate links from page quality. T15 compares our rank growth vs link growth at week 12.
- Tool notes: DataForSEO backlink intersection calls return very large JSON (100 KB for 40 rows); save file, read with script, filter rank >150 or spam score <30. Apify web browser actor returned empty text for Reddit, Quora, Quizlet (HTTP 403).

### knowledge/evidence/09-off-page-links.md
- Status key: P=PROVEN, B=BELIEVED, T=TESTING, D=DISPROVEN. None checked against our own ranking outcomes yet.
- OP1–OP9: P except OP9 (B). File 01. Next: re-read Google pages each quarter.
- OP10–OP18: P as statements/correlations, B rest. File 02. Next: T15 at week 12.
- OP19–OP25: B, OP23 T. File 03. Next: T16, T17.
- OP26–OP33: P for rel snapshot, B rest. File 04. Next: T16.
- OP34–OP40: P platform rules, B Reddit/posts. File 05. Next: read rules again on day.
- OP41–OP47: B. File 06. Next: T15.
- OP48–OP52: P. File 07. Next: T18.
- Dated finding: `../findings/2026-12-13-off-page-link-research.md`.