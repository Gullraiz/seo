# 2026-12-12. AdSense readiness audit of three tool sites (before applying)

- Source: Google's own help pages read on 12 Dec 2026 (AdSense eligibility, Google Publisher Policies, consent rules for the EEA, UK and Switzerland, privacy policy wording), plus a build-level audit of every page of three static tool sites (about 250 pages).
- Finding: the structure was already fine (footer links to About, Contact, Privacy, Terms on every page, one H1, canonical, no noindex, no broken internal links, 700+ words on every tool page). The gaps were small and about trust pages: a Contact page of 34 words, an About page with an empty "Where the data comes from" list (an empty array is truthy in the template), small group pages with only 230 to 350 words, and ad-on privacy text that did not name Google or give the opt-out links Google asks for.
- Facts to rely on: Google requires a Google-certified consent tool (TCF) for personalized ads in the EEA and UK (since 16 Jan 2024) and Switzerland (since 31 Jul 2024). Google's own Privacy and messaging message is certified, so no paid tool is needed. It shows a banner to those visitors, so the owner must agree first. AdSense eligibility pages give no traffic minimum and say nothing about About or Contact pages, but the policy rule on "low value content" and the privacy policy rule are the usual reasons for refusal.
- Rules affected: 18-page-checklist (add: check for empty lists that print a heading), 19-tool-and-calculator-sites.
- Change: status BELIEVED. Not yet tested against a real application result.
- Confidence: one audit, no application result yet.
- Next check: when the application is answered, record accept or refuse and the exact reason given, then keep or remove each item above.

---
Part of: [Findings log](../FINDINGS-LOG.md)
