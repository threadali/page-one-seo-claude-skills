# Topic scoring detail

## Nine signals for article topics (0 to 100)
Weights are shares and only their ratio matters. A signal with no data is dropped and the rest re-scaled to add to 1.

| Signal | Weight | Plain rule |
|---|---|---|
| Trending angle | 0.16 | Community heat over threads that name the topic, divided by 12 for a full score, capped at 1. The angle matters, not just the keyword. |
| Volume | 0.12 | Mix of size (0.55), winnable (0.25), 12-month trend (0.20). Sweet spot 100 to 20,000 searches a month. Inside it 0.6 to 1.0 on a log scale, below it 0.15 to 0.6, above it falls with hardness. |
| Competitor gap | 0.14 | Half from how many rivals rank (3 or more is full), half from their best position (top 10 = 1.0, top 20 = 0.7, top 50 = 0.4, else 0.2). |
| Internal linking | 0.10 | How many existing pages can link to it (6 donors is full), their impressions, whether it has a parent page, how many pages can show. |
| Role | 0.08 | Pillar (3 or more searches with demand, 3 or fewer head words, no close existing post) 1.0 with parent else 0.85. Supporting 0.7 with a live parent, 0.55 weaker, 0.3 with none. |
| Topical authority | 0.14 | Is the map node still "to cover" (1 vs 0.5), conceptual-map demand, and how strong the neighbourhood (parent and siblings) is. |
| AI answers | 0.10 | Number of real questions (8 is full), share of high-grade questions, and whether an AI overview shows and does not cite the brand. |
| Lead value | 0.16 | Business fit (0.45), reader's lead fit (0.25), commercial value (0.15), page-type value (0.15). If the goal is leads, this is the most important signal. |
| Focus | 0.10 | 1 minus breadth. Too broad is rejected, not scored. |

Community heat decays with a half-life of 180 days and counts only threads that name the topic.

## Gap types (a topic can have several)
Commercial or transactional keyword gap, informational gap, topical-authority gap (parent has 500 or more impressions or 2 or more related pages, and competitors or conceptual demand exist), first-mover (trending score at least 0.35 and at most one proper article in the top 10, forums and videos ignored). If the search page was not checked, write "first-mover not yet checked".

## Decision record (needed before an article is written)
Primary keyword, target reader, intent type (informational, commercial investigation, transactional or tool use, navigational), page type, what it leads to (tool or service), main and supporting angles, questions to answer, sources. Fill it for every kept article topic.

## Re-weighting for posts
For social posts and video, freshness and speed of rise matter more than search volume. Use the fast formula in SKILL.md. Search demand can be added as a fourth reason (an open question, so ask before relying on it).

## Tuning
Weights were set by hand. After real results, compare posted topics' outcomes with their scores, retune, and record the change and the date.
