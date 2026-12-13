# 2026-12-13. Favicon: blue default icon on the home result

- Source: Google search for `site:` on one of our tool sites, plus a live check of the pages (13 Dec 2026).
- Finding: every inner page showed our icon, but the home result showed Google's blue default icon under the plain `http://` address. All pages already linked the same SVG icon and `http://` already redirected to `https://`. The site had no `/favicon.ico` (it returned a 404). Google kept an old saved icon for the home address.
- Rules affected: 18 (page checklist), 12 (launch order).
- Change: added a favicon line to the page checklist. Serve `/favicon.ico` and a 48 px PNG from day one, and look at the `site:` result after launch, not just the browser tab.
- Confidence: one case. Whether the extra files make Google refresh the icon is not yet confirmed.
- Next check: `site:` search about 4 weeks after the fix goes live. Record whether the home icon changed.

---
Part of: [Findings log](../FINDINGS-LOG.md)
