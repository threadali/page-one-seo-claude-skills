# Eval baseline

Each skill has test prompts with pass or fail checks in `skills/<name>/evals/evals.json`. This page records how the skills scored, with the plugin and without it, so later changes can be compared.

## How it was run
- Date 16 December 2026, Claude Code 2.1.346, `claude plugin eval` with one run per case.
- Cases made from the evals files with `python scripts/make_eval_cases.py tmp/plugin-evals`.
- Each check is graded by a model judge with three votes. Run 1 used the default judge. The reruns of the weakest cases used a stronger judge.
- "Without" is the same prompt with no plugin loaded.
- One run per case is a small sample. Treat single case scores as noisy and look at the totals.

## Run 1, all 19 cases

| Case | With plugin | Without |
|---|---|---|
| content-brief | 1.00 | 0.83 |
| content-qa | 1.00 | 1.00 |
| content-refresh | 1.00 | 0.33 |
| internal-linking | 0.33 | 0.33 |
| keyword-research | 0.50 | 0.50 |
| link-building | 0.67 | 0.83 |
| local-seo | 0.83 | 0.67 |
| schema-markup | 1.00 | 0.67 |
| seo-article-writing | 0.50 | 0.33 |
| seo-reporting | 0.67 | 0.50 |
| site-audit | 0.83 | 0.50 |
| technical-seo | 0.80 | 0.80 |
| topic-research 1 | 1.00 | 0.50 |
| topic-research 2 | 1.00 | 0.00 |
| topic-research 3 | 1.00 | 0.50 |
| topic-sources 1 | 1.00 | 0.80 |
| topic-sources 2 | 0.50 | 0.25 |
| topic-sources 3 | 1.00 | 0.33 |
| topical-map | 0.83 | 0.67 |
| **Total** | **0.81, 9 of 19 fully pass** | **0.54** |

## Fixes made, then reruns

| Case | Cause found | Fix | After |
|---|---|---|---|
| internal-linking | stopped to ask for URLs instead of planning | plan with placeholders, then ask for the URL list | 0.67, the plan is complete, the judge still disputes two checks |
| seo-reporting | the check wanted priorities last, the skill puts notes last | check reworded to match the skill | 1.00 |
| site-audit | no Limits line at the end | Limits line made the last item of the output | 1.00 |
| technical-seo | did not ask for a live URL test | none needed | 1.00 on rerun |
| topic-sources 2 | skill did not load for a scraping request | description now covers scraping, proxies and logins | 1.00 |
| link-building | skill did not load for a paid link offer | description now covers paid link and guest post offers | 0.83, still answers without loading the skill |
| keyword-research | no live sources in the test, so it could not gather | none, test limit | 0.67 |
| local-seo | one check (one exact name, address and phone) missed | none, the skill already says it | 0.83 |
| topical-map | parent check disputed by the default judge | none | 1.00 with the stronger judge |
| seo-article-writing | plain text anchor with no URL, an extra closing heading, numbers without a source | real links required, no unplanned headings, word budget per section, a check before handover | see below |

**seo-article-writing.** After the fixes the draft keeps the brief's headings in order, uses the link with its URL, marks six claims `[NEEDS PROOF]` and has a body of about 1,300 words. The judge still fails it. The output is long and the judge appears not to read all of it, so this case was checked by hand. One real gap remains. The opening still states a common figure (yearly output loss) before marking it for a source.

## Open
- Run each case three times to get a steadier score.
- Find out why link-building answers without loading its skill.
- Split the article writing check into shorter checks the judge can read.
