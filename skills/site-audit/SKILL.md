---
name: site-audit
description: Run a full SEO site audit and return a ranked findings table with evidence, severity, effort and the fix for each issue, plus an action plan. Use when asked to audit a website, run an SEO health check, find why a site does not rank, review a site before or after a migration or redesign, check a new client site, or produce an SEO audit report or deliverable. Works from a crawl export, Search Console data, a URL list or live pages. Covers architecture, crawl and index control, on-page, technical and schema, links, page experience and AI answer readiness.
metadata:
  version: 1.1.0
---

# Site audit

An audit finds the silent problems that hold a whole site back, then puts them in the order that unblocks the most pages first. The output is a findings table and an action plan the site owner can work through, not a data dump.

**Source.** Built from the field method of Ali Sheikh ([rankarrow.com](https://rankarrow.com)), refined on real client work.

## Before you start (restate in five lines)
1. Domain, live or staging, languages or regions.
2. Business type (shop, software, local service, publisher, portfolio of sites).
3. The money pages, the pages that earn leads or sales. Ask for them or propose them as "suggested, not confirmed".
4. Data you have. A crawl export, Search Console, analytics, a backlink export, or only live pages.
5. Baseline numbers to measure against later (clicks, impressions, indexed pages). If none, say the audit has no baseline.

## The method
1. **Gather.** Crawl the site with rendering on if you can, read the XML sitemaps, and pull the Search Console page indexing report. Compare four lists. Pages the crawl found, pages in the sitemap, pages Google indexed, pages that got traffic. Every mismatch is a lead.
2. **Audit the layers in order.** An early failure makes later checks pointless, so never polish copy on a page Google cannot index.
   1. Architecture and structure
   2. Crawl and index control
   3. On-page and content
   4. Technical and structured data
   5. Links and authority
   6. Page experience
   7. AI answer readiness
   The checks for each layer are in `references/checklist.md`.
3. **Check the rendered page, not just the source.** Canonicals, links and structured data added by scripts are what search engines see.
4. **Grade every finding.** Severity, impact from 1 to 5, pages affected, effort from 1 to 5, owner. Priority is impact times reach divided by effort.
5. **Write the deliverable.** A short summary first, then the findings table, then the plan in order of work.

## Severity
| Level | Meaning | Deadline |
|---|---|---|
| Blocker | Stops pages ranking or being indexed | Fix before launch or sign off |
| Major | Clearly caps results | Within a week |
| Minor | Polish | Backlog |

Always a blocker. Two pages competing for the same query, a money page with no internal links, a money page set to noindex or blocked in robots.txt, a broken or wrong canonical, a thin money page, structured data that disagrees with the visible page, a URL that is both blocked in robots.txt and set to noindex.

## Rules that matter
- Fix the one setting that unblocks five hundred pages before rewriting five hundred meta descriptions.
- A finding with no evidence, no fix and no owner is noise. Cut it.
- Judge page speed on field data from real users, not lab scores alone.
- Never promise rankings or rich results. Say what the fix makes possible.
- Data you do not have is listed as "not checked", never guessed. A partial audit says which layers it covered.
- Deep dives live in other skills. Crawl and index detail in `technical-seo`, structured data in `schema-markup`, links in `link-building`, internal links in `internal-linking`.

## Output format
1. Summary in five sentences or fewer. Health in one line, the three biggest problems, what fixing them unlocks.
2. Findings table, best priority first. Issue, evidence (URL count and examples), layer, severity, impact, effort, fix, owner.
3. Action plan grouped by week one, month one, later.
4. What was not checked and why.
5. The "Limits" line, always the last line of the audit.

## Limits
End every audit with a "Limits" line. Name the layers you could not check for lack of data, whether the crawl rendered scripts, and the date of the data.
