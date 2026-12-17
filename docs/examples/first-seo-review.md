# Illustrative example. A first SEO review of a public open source site

Run on 16 December 2026 with the `seo-account-lead` agent from this plugin. It read nine public pages one at a time and had no Search Console, keyword tool or live search results. The site is a well known open source project chosen as a neutral public example. It is not a client and the project did not ask for this review. The output below is unedited.

The prompt asked for the top fixes, a first draft topical map of up to 12 rows starting from existing pages, and one content brief, in under 1,800 words.

---

# First SEO review: sqlite.org

**Conclusion:** sqlite.org has no crawl or index blockers I could see. It is a strong reference site. Its weak spot is the beginner: someone searching "how to install SQLite" or "SQLite tutorial" gets a short quick-start page, no install guide and no SQL basics. That leaves those searches to tutorial sites. The quickest technical win is an XML sitemap. The biggest content win is rebuilding the quick-start page.

**Brief as I understood it**
- **Site:** sqlite.org, the official home of the SQLite C library (public domain).
- **Business type:** an open-source project with paid support and consortium membership (`prosupport.html`).
- **Goal (my default):** developers find their answers on the official docs rather than on third-party tutorials, and the paid support page gets seen.
- **Data:** public pages only. I had no Search Console, keyword tool, live search results or backlink data.
- **Scope:** a first review, under 1,800 words, returned here with no files written.

**What I read, one page at a time:** the home page, `robots.txt`, `/sitemap.xml` (returned 404), `docs.html`, `quickstart.html`, `whentouse.html`, `about.html`, `download.html` and `lang_datefunc.html`. I read them myself without specialist agents, because nine fetches was smaller than a handoff.

**Not checked:**
- Exact `<title>` tags, meta descriptions and canonical tags. My fetch tool turns pages into text, so these need a check of the raw HTML.
- Redirects (http to https, www to no-www) and status codes beyond the sitemap 404.
- Page speed, mobile layout and structured data.
- Rankings, search volumes, index coverage and backlinks.

Any search phrase named below is my guess, not measured demand.

**Two findings I rejected after checking:**
- About page "248 bytes": this is 2⁴⁸ with the superscript lost when the page was converted to text. It is not a typo on the site.
- Download links all pointing to `hp1.html`: the real file links are built by a script from data in the page, and `hp1.html` is almost certainly a deliberate trap for robots. Leave it alone; download files don't need to rank.

---

## 1. Top fixes, ranked by impact and effort

| # | Fix | Evidence | Impact | Effort |
|---|---|---|---|---|
| 1 | **Rebuild `quickstart.html` as a real getting-started page.** Add a sample command-line session, `CREATE TABLE` / `INSERT` / `SELECT`, how to install on each operating system, and one short example in a popular language. | It is about 400 words. The only examples are Tcl and C, with no SQL basics and no Python. Compiling the C example is sent to another page, which breaks the "5 minutes" promise. | High | Medium |
| 2 | **Add install steps for Windows, macOS and Linux**, either on the quick-start page or as a short new page linked from the download page. | The download page has no install steps, only a macOS `xattr` note. Terms like "amalgamation" and "autoconf" aren't explained. There is no "which file do I need?" guidance. | High | Low–Medium |
| 3 | **Publish an XML sitemap with `lastmod` dates and add a `Sitemap:` line to `robots.txt`.** | `/sitemap.xml` returns 404 and `robots.txt` has no Sitemap line. The site has hundreds of deep reference pages (for example `c3ref/`), and pages already carry "last updated" stamps that could feed `lastmod`. | Medium | Low (the docs are generated, so a script can build it) |
| 4 | **Open key reference pages with a 2–3 sentence direct answer** before the table of contents, for snippets and AI answers. | `lang_datefunc.html` opens with "SQLite supports seven scalar date and time functions as follows:" and never summarises when to use which. The same pattern likely runs across the SQL reference pages, though I didn't check them. | Medium | Low per page, and it adds up across many pages |
| 5 | **Give the docs hub and home page real headings and a short intro.** | Home page: no H1 was found, and the only headings are navigation blocks ("Common Links" appears twice). Docs hub: about 110 links in 11 sections shown as expand/collapse items, with no intro and no "New to SQLite? Start here". | Medium | Low |
| 6 | **Remove outdated wording from current pages.** | `whentouse.html` was updated 2025-05-31 but still says "as of this writing (2015)". The docs hub lists one page twice and the Android bindings twice (once over http, once over https). | Low–Medium (trust) | Low |
| 7 | **Name the common alternatives in `whentouse.html`**, with one fair section covering PostgreSQL, MySQL and plain files. | The page compares SQLite with client/server databases only as a category, plus the "competes with fopen()" line. People probably search by name (my guess). | Medium | Low |
| 8 | **Check titles, meta descriptions and canonical tags across page types** (not checked, see above). | Visible page titles are short: "Date And Time Functions", "SQLite Download Page". Many reference pages may lack "SQLite" in the title. | Unknown until checked | Low to audit |
| 9 | Menu and Search use `javascript:void(0)`. | It's harmless for crawling because the same links appear as normal links elsewhere. It's an accessibility point, not an SEO one. | Low | Low |

I didn't recommend splitting the date-function page into one page per function. The single page is the authoritative source, and splitting it would scatter its signals.

---

## 2. First-draft topical map (12 rows)

It starts from existing pages. Search phrases are unverified guesses; check them against Search Console first.

| # | Topic | Existing page | Likely searches (guess) | Intent | Action | Priority |
|---|---|---|---|---|---|---|
| 1 | Getting started | `quickstart.html` | sqlite tutorial, how to use sqlite | Learn | **Rebuild** (see brief) | P1 |
| 2 | Install SQLite | `download.html` (+ new section or page) | install sqlite windows / mac / linux | Do | **New** install steps, linked from download | P1 |
| 3 | What SQLite is | `about.html` | what is sqlite, is sqlite free | Learn | Improve: direct answer up top, H2 sections | P2 |
| 4 | When to use SQLite / alternatives | `whentouse.html` | sqlite vs postgresql, is sqlite good for production | Compare | Improve: named-alternatives section, fix "2015" | P2 |
| 5 | Command-line tool | `cli.html` | sqlite3 command line, sqlite import csv | Do | Improve: task index at top | P2 |
| 6 | Locking and concurrency errors | `wal.html`, `rescode.html` | sqlite database is locked, sqlite concurrent writes | Fix | **New** troubleshooting page linking to WAL and busy-timeout docs | P2 |
| 7 | Date and time | `lang_datefunc.html` | sqlite date functions, sqlite current timestamp | Look up | Improve: direct-answer intro | P2 |
| 8 | Data types | `datatype3.html` | sqlite data types, sqlite boolean | Look up | Keep; add direct-answer intro | P3 |
| 9 | SQL syntax reference | `lang.html` and its pages | sqlite upsert, sqlite alter table | Look up | Keep; direct-answer intros on the top pages | P3 |
| 10 | JSON | `json1.html` | sqlite json | Look up | Keep | P3 |
| 11 | Full-text search | `fts5.html` | sqlite full text search | Look up | Keep | P3 |
| 12 | Limits and performance | `limits.html`, `fasterthanfs.html` | sqlite max database size, sqlite performance | Look up | Keep; add a link from `whentouse.html` | P3 |

**Suggested order:** rows 1–2, then the sitemap fix, then rows 4, 6 and 7, then direct-answer intros across rows 8–12.

---

## 3. Content brief: rebuilt `quickstart.html`

**Why this page:** it's the site's own entry point (linked from the home page as "Getting Started"). It targets the biggest beginner searches, and right now those visitors are sent to Tcl and C. Improving an existing page beats creating a new one because it keeps the URL and its existing links.

- **URL:** keep `https://sqlite.org/quickstart.html`. Don't rename it.
- **Target searches (unverified):** main: "sqlite tutorial", "how to use sqlite". Supporting: "sqlite getting started", "create sqlite database", "install sqlite".
- **Reader:** a developer new to SQLite who wants a working database in minutes. They may not know C.
- **Intent:** learn and do. Success means a database exists and a query runs.
- **Title (draft):** "SQLite Quick Start: Create Your First Database in 5 Minutes"
- **Meta description (draft):** "Install SQLite, create a database file, and run your first SQL queries from the command line, C, Tcl, or Python. The official getting-started guide."
- **H1:** "SQLite In 5 Minutes Or Less" (keep the brand line) or the title above. The owner picks.
- **Opening (2–3 sentences, direct answer):** SQLite is a library and a command-line tool that keeps a full SQL database in one file, with no server to set up. To start, get the `sqlite3` tool, run `sqlite3 test.db`, and type SQL.

**Outline (H2s):**
1. **Get SQLite.** Steps for Windows, macOS (including the existing `xattr` note) and Linux (package manager first, then the official zip), and a one-line "which download do I need?" with links to `download.html` and `howtocompile.html`.
2. **Create your first database.** A real session with prompts and output: `CREATE TABLE`, `INSERT`, `SELECT`, `.tables`, `.schema`, `.quit`. Mention the browser version (`/fiddle`) for zero install.
3. **Five SQL commands you'll use first.** A short table with one line each, linking to `lang.html` pages.
4. **Use SQLite from a program.** Keep the current Tcl and C examples and say how to compile the C one in a single line. Add a short Python `sqlite3` example (Python ships with SQLite) that links out to Python's own docs.
5. **Where to go next.** Links to `cli.html`, `whentouse.html`, `datatype3.html`, `lang_datefunc.html`, `wal.html` and `docs.html`.

**Facts to reuse from the site (don't invent new ones):** single-file database, zero setup, public domain, the cross-platform file format, and the current version and date from the home page.

**Internal links in:** home page "Getting Started", a "New to SQLite? Start here" line on the docs hub, a link near the top of `download.html`, and a link from `about.html`.

**Length:** about 1,000–1,400 words plus code. A complete answer matters more than hitting a word count.

**Avoid:**
- Claims about speed or popularity that aren't already on the site.
- Ranking promises.
- Language-specific detail beyond one example per language.
- Dropping the existing C and Tcl content.

**Done when:**
- A new user can copy every command and get the shown output on all three operating systems.
- Every SQL example runs on the current release.
- A "last updated" stamp shows.
- At least five internal links go out.
- The direct answer sits above the first H2.
- The project team has approved it. Nothing is published without them.

**Schema:** none needed. Google no longer shows how-to rich results, so I don't expect any special search result from this page.

---

## Open questions (recommended answer for each)

1. **Is the goal docs self-service, more paid support enquiries, or both?** This changes whether `prosupport.html` gets its own map row. *Recommended: both. Add a "Need help in production?" link on the troubleshooting and quick-start pages.*
2. **Will the project accept non-C examples (Python) on sqlite.org?** This decides how far fix #1 can go. *Recommended: yes, one short snippet that links to Python's own docs.*
3. **Is naming PostgreSQL and MySQL acceptable?** This affects fix #7 and row 4. *Recommended: one neutral section inside `whentouse.html`, not separate "vs" pages.*
4. **Can we get Search Console access, read-only?** This turns my guessed searches into real queries and confirms index coverage. *Recommended: yes, before any writing starts.*

**Stand-ins:** all search phrases and impact ratings are judgement, not measured data. **Open:** the title, meta and canonical audit, plus all four questions above.
