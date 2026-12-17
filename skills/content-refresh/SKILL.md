---
name: content-refresh
description: Find which published pages to update from Search Console and GA4 data and turn each problem into a refresh brief with evidence and a before and after measurement. Use when asked why traffic dropped on a page, to find content decay, striking distance or quick win keywords (positions 4 to 20), pages with low click through rate, keyword cannibalisation between your own pages, queries a page does not answer, outdated content to update, or to plan a content refresh or content pruning.
metadata:
  version: 1.0.0
---

# Content refresh

Published pages lose traffic over time. This skill finds the pages worth fixing, says exactly what to change and how to measure it. Nothing is rewritten or republished without the person's approval.

**Source.** Built from the field method of Ali Sheikh ([rankarrow.com](https://rankarrow.com)), refined on real client work.

## Data to pull
- **Search Console**, per page and per query. Clicks, impressions, click through rate, average position. The last 28 days ending three days ago (data lag), the 28 days before, and the same window last year for seasonal sites.
- **GA4**, for organic landing pages. Sessions, engaged sessions, engagement rate, key events.
With no data, ask for an export. Do not guess positions.

## What to look for
| Problem | Trigger |
|---|---|
| Decay | Page clicks down 20 percent or more against the previous window (or last year for seasonal sites) with at least 50 clicks before, or the main query down five positions or more |
| Striking distance | A query at average position 4 to 20 with at least 50 impressions. Positions 4 to 10 usually need a title and opening tune. Positions 11 to 20 usually need a new or better section |
| Low click through | Click through below 60 percent of what is normal for that position, with at least 200 impressions. Use the site's own curve from the last 90 days of non brand queries when there is enough data |
| Cannibalisation | Two or more of your URLs each take 20 percent or more of the impressions for one query |
| Unanswered query | A query with 30 or more impressions whose main words appear in no heading or paragraph |
| Outdated | Last update over 180 days ago, a year in the text two or more years old, a changed statistic or product name |

Check the results page before blaming the page. An AI answer box or a video pack lowers clicks without any page problem. GA4 is supporting evidence only. Low engagement hints at an intent mismatch. Key events decide which brief goes first.

## Turn each problem into a refresh brief
Problem, the evidence rows, the sections affected, the change (for example "add an H2 answering X", "rewrite the title for the query Y", "replace the 2023 figure in section 3"), and the measurement plan. The before window is the 28 days that triggered it. The after window is the same length and starts seven days after republishing, so recrawl noise is left out.

## Order of work
Factual or brand errors first, then decay on pages that drive key events, then striking distance, then low click through, then unanswered queries.

## Rules that matter
- Fix cannibalisation by merging, separating intent or repointing links. Never rewrite both pages at once.
- An unanswered query that fits the page's scope gets a section. One that does not gets a new page.
- One open change per page. Do not start a second refresh while the after window is open, unless it fixes a factual error.
- Change only the affected sections and keep the links, anchors and angle. The refreshed page goes through `content-qa` again.
- Record the result against a group of unchanged pages (won, neutral, lost) and date it in reporting.

## Output format
A table of refresh briefs, highest priority first. Page, problem, evidence, change, sections, priority, before window, after window starts. Then pages checked with no problem found.
