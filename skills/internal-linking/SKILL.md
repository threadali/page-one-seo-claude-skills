---
name: internal-linking
description: Plan and audit internal links so authority flows to the pages that matter, with anchors, placement and link counts per page. Use when asked to add internal links, build an internal linking plan or strategy, find orphan pages, fix click depth, choose anchor text, link a topic cluster or pillar page, audit internal links, or decide how many links a page should have.
metadata:
  version: 2.1.0
---

# Internal linking

An internal link tells readers and search engines that two pages are related, what the target is about (the anchor) and which page matters more (the direction). A few links in the right places do more than many scattered ones.

**Source.** Built from the working method of Ali Sheikh ([rankarrow.com](https://rankarrow.com)) on client sites.

## Inputs
The live sitemap or a crawl export with pages and their links. A topical map if there is one. Without a sitemap or crawl, still deliver the full plan using clear placeholders (pillar, post 1 to post 14) and ask for the URL list to fill them in. Never guess or build a URL by hand.

## The method
1. **Take targets from the live site only.** Fetch the sitemap now. Every link target must be a live URL that answers 200 with no redirect and no noindex.
2. **Rank the targets.** Product and money pages first, then the other high value pages (pillars, pages that convert), then supporting content.
3. **One anchor per target.** Each target gets one anchor that says what the page is about, used everywhere. Never the same anchor for two different targets.
4. **Plan the links for each page.**
   - At least one link up to its parent or pillar.
   - Pillars link down to each of their supporting pages.
   - One link across to the closest related page. Ask what the reader wants next.
   - Link to a `#section` when the answer is one section, not the whole page.
5. **Place each link in a section that already talks about the target.** The most important link goes early in the page.
6. **Stay in budget.** About two to five links in the body per thousand words. Trim the weakest first (vague anchors, links to low value pages).
7. **Log every link.** Source, section, anchor, target, type, status.
8. **Audit on a schedule.** Monthly for active sites. Orphans, broken targets, internal links that hit a redirect (point them at the final URL), empty or generic anchors, anchor conflicts, pages deeper than three clicks.

## Rules that matter
- No orphans. A page with no links in may never be crawled.
- Pages that matter sit three clicks or fewer from the home page.
- No generic anchors such as "click here", "read more" or "our guide", and no links with no anchor text.
- Links must be plain `<a href>` elements that work without a click handler.
- External citations go to the original source, as plain citations, never to competitors.
- Present new links as suggestions the person confirms before any page is edited.

## Output format
1. The anchor list. Target URL, its one anchor, its rank (money, high value, supporting).
2. A link plan table. Source page, section, anchor, target, type.
3. An audit table. Orphans, links to redirects or errors, pages deeper than three clicks, pages over or under budget, anchor conflicts.

## Related skills
`topical-map` before, `site-audit` and `technical-seo` for crawl depth and redirects.
