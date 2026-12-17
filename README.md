# Page One · Claude SEO Skills and Agents

Get to page one with Claude SEO skills and agents for technical audits, content briefs, topic clusters, schema, local SEO and reporting. Install once and ask Claude Code to audit, plan or write.

[![License MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-orange.svg)](#quick-start)

## Quick start

In Claude Code run

```
/plugin marketplace add threadali/page-one-seo-claude-skills
/plugin install page-one-seo@page-one-seo
```

Then just ask. "Audit example.com", "Build a topical map for home solar in Texas" or "Write a brief for how long do solar panels last". Claude picks the right skill by itself.

## What you get

Fifteen skills that follow one method from research to reporting, and a team of eight agents that run them like an agency.

```mermaid
flowchart LR
  A[Audit] --> B[Plan]
  B --> C[Write]
  C --> D[Measure]
  D --> C
```

| Skill | Ask it to |
|---|---|
| `site-audit` | Audit a whole site and rank every fix by impact and effort |
| `technical-seo` | Fix crawling, indexing, canonicals, sitemaps, redirects and rendering |
| `keyword-research` | Map searches by intent so every group gets exactly one page |
| `topical-map` | Plan pillar and supporting pages with parents, links and a publish order |
| `topic-research` | Find and score topics worth writing about now, with a reason for each |
| `topic-sources` | Read free sources for ideas without paid APIs or breaking site rules |
| `content-brief` | Write a brief a writer can follow without guessing |
| `seo-article-writing` | Turn a brief into an article that answers first and reads like a person |
| `content-qa` | Check a draft against its brief, pass or fail, before it goes live |
| `content-refresh` | Find decaying pages and quick wins in Search Console and plan the fix |
| `internal-linking` | Plan links and anchors so authority reaches the pages that matter |
| `schema-markup` | Write and check JSON-LD that matches the page |
| `local-seo` | Get a local business into the map pack |
| `link-building` | Earn links and check every prospect before outreach |
| `seo-reporting` | Report outcomes, explain every rise and drop, set next steps |

### The agent team

Talk to `seo-account-lead`. It plans the job and hands parts to the strategist, technical auditor, content strategist, writer, link builder, local specialist and reporting analyst, then checks their work and gives you one answer. More in [docs/agent-team.md](docs/agent-team.md).

## How it behaves

Every skill restates your brief, works from your data, and marks anything it could not check as not checked instead of guessing. Suggestions stay suggestions until you confirm them. Nothing is published, posted or sent for you.

## Why I built this

I run an SEO agency and these are the methods my team uses on client sites every week. I wanted Claude to work the same way we do, with the same checks, so the output is something you can ship.

## Contributing

Ideas and fixes are welcome as issues or pull requests. Please follow the [Contributor Covenant](https://www.contributor-covenant.org/). Report security problems privately through GitHub security advisories.

## Credits

Made by Ali Sheikh. [Rank Arrow](https://rankarrow.com) · [LinkedIn](https://www.linkedin.com/in/thread-ali/) · [YouTube](https://www.youtube.com/@AliSheikhSEO) · [Facebook](https://www.facebook.com/AliSheikhSEO/)

**License** [MIT](LICENSE)
