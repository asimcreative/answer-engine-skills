# Answer Engine Skills: 18 agent skills for answer engine optimization (AEO) and getting your site cited in AI search, with answer-first pages, FAQ schema, JSON-LD, llms.txt and AI crawler rules

**Answer Engine Skills is a free, open-source collection of 18 agent skills for answer engine optimization (AEO), also called generative engine optimization (GEO): getting a website read, understood and cited in AI search answers. Each skill is a SKILL.md file that walks an agent through one real job, from robots.txt rules for AI crawlers and answer-first rewrites to JSON-LD schema markup, llms.txt and AI citation tracking. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/answer-engine-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/answer-engine-skills/actions/workflows/ci.yml) [![Skills: 18](https://img.shields.io/badge/skills-18-0c6b4e.svg)](#all-18-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/answer-engine-skills/)**

If these skills save you time, a ⭐ star on GitHub helps other people find them.

## Install

Choose skills from a list, for any supported agent (needs Node.js 22 or newer):

```bash
npx skills add asimcreative/answer-engine-skills
```

Install one skill by name:

```bash
npx skills add asimcreative/answer-engine-skills --skill answer-engine-audit
```

In Claude Code, add the marketplace once, then install the plugin:

```text
/plugin marketplace add asimcreative/answer-engine-skills
/plugin install answer-engine-skills@answer-engine-skills
```

To install by hand, copy a folder from `skills/` into your agent's skills folder, for example `.claude/skills/`.

## All 18 skills

| Skill | What it does |
| --- | --- |
| [ai-bot-log-analysis](skills/ai-bot-log-analysis/SKILL.md) | Reads web server or CDN access logs to see which AI crawlers and search bots visit, which pages they fetch, what status codes they get, and whether each visitor is a real bot or a fake using its name. |
| [ai-citation-tracking](skills/ai-citation-tracking/SKILL.md) | Sets up a repeatable way to measure whether AI answer engines mention and cite a brand or website, using a fixed prompt set, scheduled sampling across engines, a results sheet and share-of-citation scores, with honest notes on how much answers vary. |
| [ai-crawler-robots-rules](skills/ai-crawler-robots-rules/SKILL.md) | Writes and reviews robots.txt rules for AI crawlers, separating bots that train models from bots that fetch pages for AI search answers, and checks that firewall and CDN bot settings match the policy. |
| [ai-referral-analytics](skills/ai-referral-analytics/SKILL.md) | Sets up web analytics to separate visits that come from AI assistants and answer engines, using referrer and UTM rules in a custom channel group, and explains what the numbers can and cannot show, including hidden referrers and AI answers inside search results. |
| [answer-engine-audit](skills/answer-engine-audit/SKILL.md) | Audits a website for how likely AI answer engines are to read, understand and cite it, covering crawler access, raw HTML, answer-first writing, structured data, entity facts and freshness, then ranks the fixes by effort and impact. |
| [answer-first-rewrite](skills/answer-first-rewrite/SKILL.md) | Rewrites a page or section so the direct answer to the reader's question comes first, in one or two plain sentences that still make sense when quoted alone, followed by the detail, conditions and evidence. |
| [citable-statistics-page](skills/citable-statistics-page/SKILL.md) | Turns a company's own data, survey or benchmark into an original research page others can cite, with one-sentence findings, a clear method, sample size, date range, limits, downloadable tables and Dataset markup, while protecting customer privacy. |
| [comparison-page-writer](skills/comparison-page-writer/SKILL.md) | Plans and drafts fair comparison and "X vs Y" pages, "best tools for" pages and "alternatives to" pages that open with a direct verdict per use case, use a sourced comparison table, and state when each option is the better choice, including competitors. |
| [content-freshness-review](skills/content-freshness-review/SKILL.md) | Runs a scheduled review of pages whose facts go out of date, such as prices, versions, laws, statistics and screenshots, updates them honestly with a visible date and change note, and sets dateModified only for real changes. |
| [entity-identity-consistency](skills/entity-identity-consistency/SKILL.md) | Makes a business or person easy for answer engines to identify by aligning the name, description, founders, address, logo and profile links across the website, structured data, business listings, social profiles and public knowledge bases. |
| [faq-block-writer](skills/faq-block-writer/SKILL.md) | Writes an FAQ section for a page from real customer questions, with short self-contained answers, sensible ordering, and FAQPage JSON-LD that matches the visible text word for word. |
| [json-ld-schema-builder](skills/json-ld-schema-builder/SKILL.md) | Builds valid JSON-LD structured data for each page template (Article, BreadcrumbList, Organization, Person, Product, LocalBusiness, HowTo, FAQPage) as one connected graph with stable ids, matching what the page shows. |
| [llms-txt-writer](skills/llms-txt-writer/SKILL.md) | Writes an llms.txt file for a website or documentation set, following the published llms.txt proposal, with a short summary, curated sections of links with notes, an Optional section, and clean Markdown copies of key pages where useful. |
| [product-page-answer-readiness](skills/product-page-answer-readiness/SKILL.md) | Prepares e-commerce and SaaS product pages so answer engines can state the product's price, key specs, who it suits, availability, shipping and return terms correctly, using a plain-text summary, a specification table and Product JSON-LD with offers that match the page. |
| [question-demand-research](skills/question-demand-research/SKILL.md) | Collects the real questions customers ask, from search console queries, support tickets, sales calls, site search, forums and search suggestions, then clusters them and maps each cluster to one page that should answer it. |
| [raw-html-visibility-check](skills/raw-html-visibility-check/SKILL.md) | Checks whether a page's main text, headings, FAQ answers and JSON-LD are present in the raw HTML a crawler receives, before any script runs, and suggests rendering fixes for single-page apps and client-side frameworks. |
| [third-party-mention-audit](skills/third-party-mention-audit/SKILL.md) | Finds and reviews what other sites say about a brand, such as review sites, directories, comparison lists, forums, news and partner pages, which answer engines often cite instead of the brand's own site, then plans fair, consent-based fixes and earned mentions. |
| [wrong-ai-answer-correction](skills/wrong-ai-answer-correction/SKILL.md) | Handles an AI assistant or answer engine stating something false about a business, product or person, by recording the answer, tracing the likely source, fixing the owner's own pages first, asking third parties for corrections, and using the engine's feedback channel. |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| AI assistants never mention or cite my site, and I do not know where to start | [answer-engine-audit](skills/answer-engine-audit/SKILL.md) |
| I want my site in AI search answers but not used to train AI models | [ai-crawler-robots-rules](skills/ai-crawler-robots-rules/SKILL.md) |
| Our page ranks, but the answer is buried and nobody quotes it | [answer-first-rewrite](skills/answer-first-rewrite/SKILL.md) |
| An assistant keeps telling people our old price | [wrong-ai-answer-correction](skills/wrong-ai-answer-correction/SKILL.md) |
| I need FAQ schema that matches the page and does not break the rules | [faq-block-writer](skills/faq-block-writer/SKILL.md) |
| My boss wants a number for how often AI mentions us | [ai-citation-tracking](skills/ai-citation-tracking/SKILL.md) |

## Who it is for

For marketers, content writers, SEO specialists, developers and small business owners who want AI assistants and search answer panels to quote their pages correctly. You get step-by-step methods for checking crawler access, rewriting pages so the answer comes first, writing honest FAQ blocks and structured data, fixing wrong AI answers about your business, and measuring citations without fooling yourself with one-off tests.

## How a skill works

1. The agent sees only the name and description of each installed skill.
2. When your request matches a description, the agent loads the full instructions.
3. The agent follows the steps, checks the result, and tells you what it did and what it could not check.

You can also name a skill yourself: "Use the answer-engine-audit skill."

## What is in each skill

- **A clear trigger:** the situations and the words people use when they need it.
- **The order of work:** what to find out first and what to do next.
- **Known traps:** the mistakes that cause real problems.
- **Proof:** how to check that the result is right.
- **Limits:** what needs your decision or approval, and what the agent must not guess.

## Quality checks

`npm test` runs on every change. It checks the format of every skill, every relative link, the syntax of code samples, filler wording and promises that cannot be kept, and how much text any two skills share. It cannot prove that advice fits your situation, so review what your agent does.

## FAQ

### What is answer engine optimization (AEO)?

Answer engine optimization (AEO) is the work of making pages easy for AI assistants and search answer panels to find, read, quote and cite. It builds on normal SEO: crawlable pages, clear answers near the top, accurate structured data, a consistent brand identity and up-to-date facts.

### What is the difference between AEO, GEO and SEO?

SEO is the wider work of getting pages found and ranked in search engines. AEO and GEO (generative engine optimization) are newer names, often used for the same thing, for the part that focuses on being quoted and cited in AI-generated answers. Most of the work overlaps, and none of it replaces a crawlable, accurate site.

### How do I get my website cited by AI search engines?

Make sure AI search crawlers are allowed and not blocked by a firewall, put the main text in the raw HTML, answer each question in the first sentence under a matching heading, and keep facts consistent across your site and the pages others write about you. No one can guarantee a citation, so measure with a fixed prompt set over time.

### Should I block AI crawlers in robots.txt?

It depends on what you want. Many vendors run separate bots for model training and for search answers, so you can often refuse training while still allowing search. Check each vendor's current crawler documentation before writing rules, and remember that blocking a search crawler removes you from that engine's answers.

### Does llms.txt help my site get cited by AI?

Nobody can promise that. llms.txt is a proposed convention, not a standard, and each answer engine decides whether to read it. It is most useful for documentation and developer sites, where agents benefit from a curated list of clean pages.

### Is FAQ schema still worth adding?

In 2023 Google limited FAQ rich results mainly to well-known government and health sites, so most sites will not see the expandable display. Accurate FAQPage markup that matches the visible questions can still help machines read the page, but the visible answers matter more than the markup.

### What are agent skills?

An agent skill is a folder with a SKILL.md file: a short description that says when it applies, and instructions for doing one kind of task well. The agent reads the full instructions only when your request matches the description.

### Which tools can use these skills?

Any agent that supports the open Agent Skills format, including Claude Code, Codex, Cursor and GitHub Copilot. The files are plain Markdown, so you can also paste one into any chat assistant.

### Are these skills free for commercial work?

Yes. The MIT license covers personal, client and commercial use.

### Can I suggest or fix a skill?

Yes. Open an issue or a pull request at https://github.com/asimcreative/answer-engine-skills. Corrections with a source are the most welcome.

## See also

- [web-dev-skills](https://github.com/asimcreative/web-dev-skills): 410 agent skills for web developers
- [More open-source projects by the author](https://github.com/asimcreative)

If a skill saved you time, a star helps other people find it.

## License and author

[MIT](LICENSE). Made by [Muhammad Asim Saleem](https://www.asimsaleem.dev), a full-stack developer from Karachi, Pakistan.
