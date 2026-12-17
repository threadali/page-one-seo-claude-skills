---
name: content-qa
description: Grade an SEO article or page before publishing, part by part with pass marks, check every claim against its proof, and judge honestly whether it beats the pages that rank, with the exact fix for each failure. Use when asked to review, proofread for SEO, quality check, grade or approve an article, blog post or landing page, check a draft before publishing, find why a draft is not ready, or audit an existing page's on-page SEO, headings, title, meta, links, images, schema and author details.
metadata:
  version: 2.0.0
---

# Content QA

QA is a set of graders, not a proofread. Each part of the page is graded on its own against written checks, every claim is matched to its proof, and the page is compared with the pages that rank. Whoever wrote a part never grades it.

**Source.** Built from the working method of Ali Sheikh ([rankarrow.com](https://rankarrow.com)) on client sites.

## Inputs
The draft and its brief. With no brief, grade against the defaults below and say "no brief, graded against defaults".

## 1. Grade each part
Each part has hard fails (any one fails it) and checks scored 0, 1 or 2. A part passes with no hard fail, no check at 0, and a total at or above its pass mark.

| Part | Checks | Hard fails | Pass |
|---|---|---|---|
| Intro | direct answer of 40 to 60 words, angle signalled, reader and scope clear, voice | invented fact, generic opener, no answer in the first 150 words | 8 of 10 |
| Each section | answers first, stands alone, a concrete example, adds something, clean prose | unsourced number, off topic section, copied wording | 10 of 12 |
| FAQ | real questions with a source, direct first sentence, no repeats of the body | invented question, contradicts the body, fewer than 3 or more than 12, a sales pitch as an answer | 8 of 10 |
| Table | earned by the content, units and dates in headers, specific cells | unsourced cell, unlabelled estimate, rows rigged for the product | 8 of 10 |
| Call to action | fits the stage, specific wording, proof nearby, honest limits | offer the business did not approve, hard sell in the intro, two competing actions, fake urgency | 8 of 10 |
| Title and meta | title 50 to 60 characters, meta 140 to 160, specific, clean URL | a promise the page does not keep, a duplicate of another page | 8 of 10 |
| Schema | right type, real author and publisher, true dates, matches the visible text | marks up content that is not visible, fake author or rating | 8 of 10 |

For each check return the score, the quoted line and the fix. No opinions.

## 2. Check the evidence
Match every checkable claim to its proof (raw data, a cited source with a year, an approved fact). All must pass. Fail on any unmatched claim, a percentage on fewer than 30 items, an estimate without the word estimate, someone else's finding worded as ours, or "we tested" with no data behind it.

## 3. On-page basics
One H1. Headings in a logical order. Every internal link from the brief is present, uses its planned anchor and returns 200 with no redirect. No generic anchors such as "click here". A named author with a bio page, never "Admin". Every image has a meaningful alt. Self canonical, indexable, in the sitemap.

## 4. Does it beat the pages that rank?
Compare with the three to five pages read for the brief, one row each. Intent and format fit, must cover points, questions answered, what we add, evidence, freshness, depth, useful extras, author, readability, title and links. Verdict per row is better, equal or worse, with quoted evidence. It passes with no "worse" on intent, must cover points or accuracy, and "better" on what we add plus at least two other rows. Then one honest line on what content cannot beat (their links, brand, age). Never write "this will rank".

## Verdict
- **Publish ready.** Every part passes, every claim is proven, it beats the ranking pages.
- **Return with fixes.** Listed fixes, then regrade only the failed parts.
- **Return now.** Any invented fact, missing author, or a page that loses on intent.
Publish ready is a recommendation. A named person approves, and approval never publishes by itself.

## Output format
One table per part (check, score, quoted line, fix), the evidence list, the comparison table, then the verdict in one line.

## After publishing
At about 90 days compare the verdict with real positions and note where the grading was wrong, so the checks get better. The page joins `content-refresh`.
