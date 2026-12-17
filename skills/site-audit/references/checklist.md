# Site audit checklist by layer

Mark each line pass, fail or not checked. A fail becomes a finding with evidence.

## 1. Architecture and structure
- Every money page answers a real search with demand and a clear intent.
- No orphan pages. Compare the sitemap with pages the crawl reached through links.
- Money pages sit three clicks or fewer from the home page.
- Breadcrumbs exist and are correct on deep pages.
- Links run down to child pages, up to parents, across to close siblings, and from guides to money pages.
- No two pages target or rank for the same query.

## 2. Crawl and index control
- No URL is both blocked in robots.txt and set to noindex.
- Every indexable page carries a canonical tag that points to itself.
- Sort, view, internal search, session, currency and tracking parameters are not indexable.
- Filter pages are indexable only when people search for that filter. Thin ones are noindex, follow.
- Tag, date and author archives are noindex unless they earn search traffic.
- The XML sitemap lists only pages that return 200, are canonical and are indexable. Split above 50,000 URLs or 50 MB.
- robots.txt does not block money pages, CSS or JavaScript.
- The Search Console indexing report shows no unexpected "crawled, not indexed", soft 404 or duplicate groups.
- No redirect chains or loops. No internal links to 4xx or 5xx pages.

## 3. On-page and content
- One H1 per page that names the page's main query.
- Title about 60 characters or fewer, unique, matching the H1 and the intent.
- Meta description about 155 characters, unique, with a reason to click.
- One main keyword and up to four close variants per page.
- Every money page has real content above the fold.
- No copied or overlapping text between sibling pages.
- The page matches the intent of the results that rank and covers the topic as well as they do.
- Images have descriptive file names and alt text, are compressed and sized to fit.

## 4. Technical and structured data
- Structured data fits the page type and passes a rich result test and a schema validator.
- Structured data matches the visible facts (price, stock, rating, dates).
- HTTPS everywhere, a valid certificate, no mixed content, one preferred host.
- Mobile and desktop show the same content and links.
- hreflang is correct and reciprocal on multi-language sites.
- Analytics and Search Console are installed and verified.
- Out of stock products stay live with an out of stock status. Removed pages redirect to the closest match or return 404 or 410.

## 5. Links and authority
- Referring domains are growing and relevant to the topic.
- Anchor text looks natural. Brand and plain URL anchors lead, exact match anchors stay rare.
- Spammy links are noted for a disavow decision, never disavowed by default.
- Name, address and phone match everywhere for a business with a location.
- Trust pages exist. About, Contact, Privacy, Terms, and returns or shipping for shops.

## 6. Page experience
- Field data passes at the 75th percentile. LCP 2.5 s or less, CLS 0.1 or less, INP 200 ms or less.
- Tap targets, viewport and no intrusive pop-ups on mobile.
- The conversion path works without friction.

## 7. AI answer readiness
- The key answer sits in the first one or two sentences of the page and of each section.
- Each section stands alone with its own heading and a complete answer.
- The page says plainly what or who it is about.
- Facts appear in tables, lists and definitions that are easy to lift.
- robots.txt and the firewall show which AI crawlers are allowed. Report it either way, as a block may be a deliberate choice.
- Important content is in the server HTML, because many AI crawlers do not run JavaScript.
- Author, expertise and last updated dates appear on pages about health, money or safety.
