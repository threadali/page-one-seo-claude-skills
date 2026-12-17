---
name: technical-seo
description: Diagnose and fix crawl and index problems so search engines can find, read and keep the right pages. Use when pages are not indexed, Search Console shows "crawled, currently not indexed", "discovered, not indexed", soft 404 or duplicate without canonical, when checking robots.txt, noindex, canonical tags, XML sitemaps, redirects, status codes, faceted navigation, URL parameters, pagination, JavaScript rendering, HTTPS and host settings, crawl budget, log files, IndexNow or a site migration.
metadata:
  version: 1.0.0
---

# Technical SEO

Make sure every page that should rank can be crawled, rendered and kept in the index, and every page that should not is kept out cleanly. Start from what Google actually did (the Search Console indexing report), not from theory.

**Source.** Built from the field method of Ali Sheikh ([rankarrow.com](https://rankarrow.com)), refined on real client work.

## The method
1. **robots.txt.** It exists, returns 200, does not block the whole site, CSS or JavaScript. Each Disallow blocks only waste, never a page that needs its noindex read.
2. **Indexing baseline.** From Search Console note indexed, submitted and excluded counts, plus the top exclusion reasons. These scope the work.
3. **Render one page of each template** (home, category, detail, article). Compare the raw HTML with the rendered HTML. Main content and links must exist without user action.
4. **Sitemaps.** Only 200, canonical, indexable URLs. Under 50,000 URLs and 50 MB per file, listed in a sitemap index, submitted, and named in robots.txt. Compare the sitemap with indexed pages.
5. **Index control sweep.** Put every crawled URL in one bucket. Indexable with a self canonical, noindex, canonicalised to another URL, or blocked. Flag any URL that sends mixed signals (table below).
6. **Parameters and filters.** For each parameter choose one. Indexable (people search for it), noindex follow (thin), or blocked (pure waste such as session ids, sort order, tracking).
7. **Redirects and status codes.** Collapse chains to one hop, fix loops, repoint redirects that land on 404. Find soft 404s, thin or empty pages that return 200.
8. **Host hygiene.** One host (www or not), HTTPS everywhere, HTTP to HTTPS 301, one trailing slash style.
9. **Logs** if available. Which URLs Googlebot fetches, how often, and whether it wastes visits on parameters.
10. **Bots and IndexNow.** Note AI crawler rules in robots.txt. Set up IndexNow pings on publish, update and delete for Bing and other engines that use it.
11. **Ask for recrawl** of fixed high value URLs and resubmit sitemaps.

## Decisions
| Goal | Do this |
|---|---|
| Keep a page out of the index | Let it be crawled and serve noindex |
| Stop crawling of pure waste | Disallow in robots.txt (it may still show as a bare URL) |
| One page copies another | Canonical to the main version |
| Moved for good | 301 or 308, one hop |
| Moved for now | 302 or 307 |
| Gone, may return | 404 |
| Gone for good | 410 |
| Product out of stock for now | Keep it live, 200, mark it out of stock |
| Product discontinued | 301 to the closest page if it has links or traffic, else 404 or 410 |
| Paginated list | Each page self canonical and indexable, plain links to items, page one in the sitemap |
| Content appears only after scripts | Server render or prerender if the page must rank |

## Mixed signals that must never ship
| Conflict | Fix |
|---|---|
| Disallow and noindex together | Allow the crawl, keep the noindex |
| noindex with a canonical to another URL | Pick one goal per URL |
| In the sitemap and noindex | Remove it from the sitemap |
| In the sitemap and canonicalised away | List only the canonical |
| Canonical points to a redirect or a 404 | Point it to a live 200 page |

## Rules that matter
- Crawl budget matters only for large or fast changing sites, or when "discovered, not indexed" is large. Do not sell crawl budget work to a fifty page site.
- Keep each HTML file and each resource under 2 MB.
- Links must be plain `<a href>` elements. Click handlers without an href are not followed.
- Test before you claim. Show the URL, the setting found and the rendered evidence for each finding.

## Output format
A findings table. URL or pattern, what was found, why it matters, the fix, severity. Then the list of URLs to recrawl and the date to recheck the indexing report (two to four weeks).

## Limits
Say whether you saw rendered HTML, logs and Search Console, or only raw pages.
