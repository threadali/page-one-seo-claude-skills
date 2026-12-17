# Query recipes

Replace <topic>, <site>, <unix>. All read-only, no key needed. Always check robots.txt for page fetches and keep to one request a second.

## DuckDuckGo
Python, with the `ddgs` package installed in the project's own environment.
```
from ddgs import DDGS
with DDGS() as d:
    web = d.text('site:news.ycombinator.com "<topic>"', max_results=10)
    news = d.news('<topic>', max_results=10, timelimit='w')   # d day, w week, m month
```
Query patterns that surface problems and demand.
- `"<topic>" "how do I" OR "why does" OR "is there a way"`
- `"<topic>" vs OR alternative OR "instead of"`
- `site:reddit.com "<topic>" "anyone else"`
- `intitle:"<topic>" inurl:forum`
- `"<topic>" "not working" OR error OR slow`
- `"<topic>" 2026` for what is new this year
Results are titles, links and snippets, which is enough to cluster and score. If the package is rate-limited, wait, lower the volume, or fall back to the HTML endpoint with one query at a time. It is an unofficial service, so never build a client product on it without a fallback.

## Autocomplete expansion
For each seed, request seed alone, seed plus each letter a to z, and seed plus why, how, can, is, vs, for, without. De-duplicate, keep question-shaped suggestions as "problem" candidates.

## Hacker News (Algolia)
`https://hn.algolia.com/api/v1/search?query=<topic>&tags=story&numericFilters=created_at_i>1760000000&hitsPerPage=10`
Fields are title, url, points, num_comments, created_at. Discussion pull = (points + 2 x comments) / 200, capped at 1.

## Stack Exchange
`https://api.stackexchange.com/2.3/search/advanced?order=desc&sort=votes&q=<topic>&site=serverfault&pagesize=10`
Fields are title, score, answer_count, creation_date, link. Question titles are problem candidates. Set `site` to the community that fits (superuser, serverfault, webmasters, stackoverflow, money).

## Dev.to, Lobsters
`https://dev.to/api/articles?tag=<tag>&per_page=8&top=7` and `https://lobste.rs/hottest.json`.

## Discourse
`<base>/latest.json` and `<base>/top.json?period=weekly`. A title that ends with "?" or starts with a question word and is over 20 characters is a question item. Others are trend items.

## RSS and Atom
Fetch the feed, take the newest 8 entries, use title, link, published date. An empty feed is an error, not a success.

## Wikipedia
Search with the Wikimedia REST search endpoint, 3 pages. Get traffic from the Wikimedia REST page-views endpoint for the last 30 days. Official API paths only.

## Competitor items
1. Find the blog feed or sitemap.
2. List the newest 20 items.
3. Get views where public (YouTube), or shares and comments.
4. Compute the competitor's median.
5. Flag items above 1.5 times it as proven. You need at least 3 items with views.

## Review sites
Search `site:<review site> "<product or category>"`, read public pages only, extract recurring complaints and the reasons people chose it. Quote nothing with names.

## Logging example
`{source, kind, read_at, requested, found, kept, outcome, reason}`
