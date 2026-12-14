# Free link sources: the hidden and less used layer

Read 2026-12-14. Authority = DataForSEO backlink rank (0 to 1000, based on how many sites link to the domain; not Moz DA). Higher is stronger. Link type was read from the live page HTML where marked VERIFIED. Nothing here was submitted. Account creation and posting are a human job on every row.

Honest note: this layer is small. A second search pass hit credit limits and blocked hosts. We found 7 live free places worth a try and many leads still unread. Do not read this list as "hundreds of hidden sites". It is a short real list plus a method for finding more (see [05-rival-link-patterns.md](05-rival-link-patterns.md)).

## A. Read live and worth a try (VERIFIED)

| Place | URL | Rank | Link type | Fits | Route | Notes |
|---|---|---|---|---|---|---|
| Curlie (ex DMOZ) | https://curlie.org/docs/en/help/submit.html | 479 | listing rel not checked | all three | Human submits once to ONE deep category | Free, volunteer editors, slow, no express route. Suggest once only. |
| Maps Mania | https://googlemapsmania.blogspot.com/ | 366 | dofollow in post bodies (842 of 843 links) | MapHangar | Human email pitch, no form | Active (post 12 Dec 2026). Writes about new interactive map tools. Best single find for MapHangar. |
| OSM Wiki, List of OSM-based services | https://wiki.openstreetmap.org/wiki/List_of_OSM-based_services | 636 | nofollow (634 of 640) | MapHangar, only if a tool really uses OSM data | Free OSM account, human edit | Strong brand signal, no ranking credit. |
| We Are Founders Tools Directory | https://directory.wearefounders.uk/ | 202 | home page dofollow, listing page not checked | weak fit | Free line exists, hand reviewed, 55 percent rejected | Founder audience, so only a suite framing fits. |
| Branching Out Wood, handy calculators post | https://www.branchingoutwood.com/blog/material-planning-tools | 145 | dofollow (152 links) | MaterialHangar | Human email or comment | Shows the pattern: a hobby blog resource post that lists calculators. Find more like it. |
| UTK GIS libguide (OSM page) | https://libguides.utk.edu/gistraining/osm | 392 | dofollow (78 links) | MapHangar, weak | Human email to the librarian | Shows the pattern: university library guides use plain followed links. |
| awesome-hardware-testing-tools (kent688) | https://github.com/kent688/awesome-hardware-testing-tools | tiny repo | nofollow | TestHangar | Human opens an issue or PR | 1 star, last commit Feb 2026. Low value. |

## B. Read live and REJECTED (do not submit)

| Place | Why |
|---|---|
| osmlab/awesome-openstreetmap | AGENTS.md tells AI agents to stop and ask a human. Rejects closed source and basemap-only projects. nofollow. |
| sacridini/Awesome-Geospatial | Rejects games, single topic maps, projects under 6 months old. nofollow. |
| sshuair/awesome-gis | 161 open PRs, last merge 21 Jul 2026, weak fit. nofollow. |

## C. Leads NOT opened (UNVERIFIED, check rules and rel before any use)

| Place | URL | Rank | Fits | Why it is a lead |
|---|---|---|---|---|
| Free Technology for Teachers | https://www.freetech4teachers.com/ | 393 | MapHangar quizzes | Teacher blog that often features free geography tools. Scrape failed with an SSL error. |
| Educators Technology | https://www.educatorstechnology.com/ | 368 | MapHangar | Teacher tool roundups. From memory, not opened. |
| ICT Evangelist | https://ictevangelist.com/ | 283 | MapHangar | Teacher tool blog. From memory, not opened. |
| GIS Lounge | https://www.gislounge.com/ | 293 | MapHangar | GIS news site. Look for a tips or contact page. |
| Geoawesomeness | https://geoawesomeness.com/ | 280 | MapHangar | Geospatial news site. Look for a tips page. |
| LumberJocks | https://lumberjocks.com/ | 360 | MaterialHangar | Woodworking community. Read self promotion rules first. |
| Woodworking Talk | https://woodworkingtalk.com/ | 304 | MaterialHangar | Same. Likely bans self promotion. |
| Hackaday.io | https://hackaday.io/ | 527 | TestHangar, poor fit | Only as a build story, not a plain web tool. |
| Web Tools Weekly | https://webtoolsweekly.com/ | 327 | none likely | Front end developer newsletter. Probably no fit. |

## D. How the rest gets found (the method, because lists run out)

1. Open pages that already link to rivals (step 6 of the guide). Resource pages, teacher blogs, library guides and hobby blogs are the real "hidden" places, and each is a different site.
2. Search the web for the pattern, not the name: `"free calculators" resources contractor`, `geography games for students links`, `"hardware testing tools" list`. Read each hit's contact line.
3. Log every page in [../../templates/off-page-link-log.csv](../../templates/off-page-link-log.csv) with the real rel value.

---
Part of: [Link sources](README.md)
