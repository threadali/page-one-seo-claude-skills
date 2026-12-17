---
name: topic-research
description: Find, screen, score and shortlist topics worth writing about (articles, posts, videos) for a brand, with a plain reason on every keep and every drop. Use when asked to find hot or trending topics, build a topic list or content ideas, pick the next article, decide what to post about now, score or rank topic ideas, or expand a main topic into the real problems people have. Rules and numbers first, no AI in the pull, every pick traceable. Pairs with topic-sources (where to look).
metadata:
  version: 1.1.0
---

# Topic research

Turn a pile of raw candidates (keywords, threads, news items, competitor posts) into a short ranked list where every item has a reason to exist now and a reason it was kept. Nothing is posted or written here. The output is suggestions the owner confirms.

**Source.** Built from the field method of Ali Sheikh ([rankarrow.com](https://rankarrow.com)), refined on real client work.

## Before you start (restate in five lines)
1. Brand and what it sells, in one line.
2. Main topics (approved keywords). If none are approved, propose 5 to 10 as editable rows and mark them "suggested, not approved".
3. The reader per topic, if known.
4. Goal of the content (leads, trust, awareness). A topic with no path to the goal is rejected.
5. Output type, which is an article, a social post or a video. It changes the weights (see below).

Where to look is a separate skill, `topic-sources`.

## The method in seven steps
1. **Gather** candidates from sources. Keep only text, link, date and counts. Store no usernames or profiles.
2. **Drop noise first.** A maintenance notice ("scheduled maintenance", "maintenance window") is dropped as noise before anything else, and reported under that reason, not under "no main topic".
   **Then tie to a main topic.** A candidate is kept only if at least half of a main topic's distinctive words match its text (distinctive means stemmed words minus generic ones like "tool", "best", "guide"). A related word family match counts as a weaker match (0.6). No match means a drop with the reason "no main topic".
3. **Screen** with one plain rejection reason, first reason wins (`references/screening.md`). Left out by the owner, wrong audience, navigational or brand query, junk, already covered by an existing page, outside the niche, no path to the goal, maintenance notice.
4. **Give it a reason to exist now.** First true wins.
   - **Proven.** A competitor item whose views are above 1.5 times that competitor's median (needs at least 3 items with views).
   - **Hot.** Not a competitor item, at most 48 hours old, and in 2 or more sources for the same main topic, or heavy discussion (pull 0.3 or more).
   - **Problem.** A real question people ask, or a forum item whose title has a problem word (why, how, error, slow, fix, vs, alternative).
   An item with none of the three is dropped as "no reason to post now". An old status or outage notice counts only as hot, never as a problem.
5. **Score** from 0 to 100. Posts and videos use the fast formula. Articles use the nine signal formula (`references/scoring.md`).
6. **Diversify.** At most 3 per main topic, then cap the list (default 40 for posts, 15 for articles). For articles also add the best topic of each reader group so no group is empty. Merge near duplicates. Topics under one parent sharing at least half their key words become one, and the best scorer wins.
7. **Explain.** Each kept topic carries its title, link, main topic, theme, reader, reason (proven, hot, problem), proof line, score and breakdown.

## Fast formula (posts and videos)
`score = 0.35 x freshness + 0.30 x strength + 0.35 x min(1, topic share)`
- freshness = max(0, 1 - age_hours / 168). Undated items use 72 hours and can never be "hot".
- strength for proven = min(1, views / (3 x usual)), for hot = max(pull, min(1, sources / 4)), for problem = max(0.3, pull).
- pull = min(1, (points or score + 2 x (comments or answers)) / 200).
- topic share = how much of the main topic the text covers.
Proof text must read like a person wrote it, for example "Acme, 12,000 views, 3.2x their usual 3,700" or "12 h old, in 3 sources, discussion 0.40".

## Rules that matter
- A signal with no data is shown as "not counted" and the other weights are re-scaled. Never score missing data as zero.
- Too broad (breadth 0.7 or more) is rejected as "too broad for one piece". Score its narrower searches alone.
- Never bring back a topic the owner dismissed, finalised or already published. If you have no memory of past posts, say so and flag the list as unchecked.
- Do not fake a signal. If volume is unknown say "volume not counted".
- Suggestions only. Show the list as editable rows with "+" to add and the source of each. Nothing is accepted until the person confirms.
- Weights are first values awaiting the owner's judgement. Say so once, and offer to retune after real results.

## Output format
A table, best first, with rank, topic, main topic, theme or reader, reason, proof, score and source link. Under it the counts (read, kept, dropped by reason) and the sources you could not read. Pagination or grouping by theme or reader is a view, not a different list.

## Gaps to name honestly
End every answer with a "Limits" line, even when none bit. Matching is word based, not meaning based. "Proven" needs view counts, which only some platforms give. Past posted or rejected topics are not tracked unless the brand has a log. Say which of these applied.

## Related skills
`topic-sources` (where to find candidates), `keyword-research` (grouping searches by intent), `topical-map`, `content-brief` (after a topic is chosen), `content-refresh`.
