---
name: answer-engine-audit
description: Audits a website for how likely AI answer engines are to read, understand and cite it, covering crawler access, raw HTML, answer-first writing, structured data, entity facts and freshness, then ranks the fixes by effort and impact. Use when someone asks "why does AI never cite my site", "audit my site for AI search", "AEO audit", "GEO audit", "AI SEO checklist", "how to get cited in AI Overviews", "are we ready for AI search", or wants a prioritized plan before rewriting pages.
license: MIT
---

# AEO Audit: Can AI Answer Engines Read and Cite Your Site?

An answer engine fetches pages, pulls out passages that answer a question, and shows a short answer with a few source links. A page gets cited when the engine can reach it, can read its text, finds a passage that answers the question cleanly, and trusts the source enough to name it. This skill checks each of those links in the chain in order, because a fix further down the chain is wasted while an earlier link is broken.

The audit is read-only. The agent reports findings and proposes changes. It does not edit robots.txt, templates or content without the user's OK.

## Questions to ask before starting

- Which site, and which 5 to 20 pages matter most (money pages, guides, product pages)?
- Which questions should the site be the cited source for? Ask for real customer wording, not keywords.
- Which answer engines matter to this audience? Search-engine answer panels, standalone assistants and in-app assistants behave differently.
- What access does the agent have: the public site only, the code, server logs, search console data, analytics?
- Has anyone deliberately blocked AI crawlers? Some owners block training on purpose. Respect that choice and audit around it.

## Order of checks

Work top to bottom. Stop and report early if a blocking problem shows up in steps 1 to 3.

1. **Reachable.** Read `/robots.txt`. List every rule that applies to search crawlers and to AI crawlers. Check that key pages return status 200 without a login, a cookie wall, or a bot challenge page. See the `ai-crawler-robots-rules` skill for the rule details.
2. **Readable in raw HTML.** Fetch each key page without running scripts and confirm the main answer text is in the response. Pages that render content only in the browser are often invisible to crawlers that do not execute scripts. See `raw-html-visibility-check`.
3. **Indexed and quotable.** For search-engine answer features, a page usually has to be in that engine's normal index and allowed to show a snippet. Check search console coverage for the key pages if the user can share it, and look for `noindex`, `nosnippet`, a small `max-snippet` value or `data-nosnippet` on the answer text. Each of these can stop the page from being quoted even when it ranks.
4. **Answerable.** For each target question, find the passage on the page that answers it. Score it: is there a direct answer in the first two sentences under a clear heading, or is the answer spread over several paragraphs?
5. **Structured.** Check JSON-LD on each template type. Is it valid, does it describe what is visible on the page, and does it name the organization and author consistently?
6. **Trusted.** Is there a clear author or organization, an about page, contact details, sources for claims, and a visible date for time-sensitive content?
7. **Current.** Are prices, versions, laws, statistics and screenshots up to date? Stale facts get a page passed over or, worse, quoted wrongly.
8. **Mentioned elsewhere.** Engines often cite third-party pages about a brand. Note whether review sites, directories and forums describe the business correctly.

## Scoring sheet

Use one row per key page. Keep the notes short and concrete.

```text
URL | Target question | Reachable | In raw HTML | Direct answer (0-2) | Schema valid | Author/date shown | Stale facts | Notes
/pricing | how much does X cost | yes | yes | 1 | no (Product missing offers) | n/a | 2025 prices | answer buried in table footnote
```

Direct answer score: 0 means no passage answers the question, 1 means the answer exists but is buried or hedged, 2 means a heading matches the question and the first sentence answers it.

## Traps

- **Chasing markup first.** Structured data helps an engine understand a page. It does not replace a readable answer. Fix steps 1 to 4 before polishing schema.
- **Testing by asking an assistant once.** Answers vary by wording, location, account and day. A single test proves little. Use the `ai-citation-tracking` skill for a repeatable sample.
- **Promising results.** No one controls which sources an engine cites. Present fixes as improving the odds, never as a guarantee.
- **Blocking by accident.** A security plugin, CDN bot setting or firewall rule often blocks crawlers that robots.txt allows. Check response codes, not just the robots file.
- **Duplicate answers.** Several near-identical pages answering the same question split the signal. Note candidates for merging, but let the user decide.
- **Treating every page the same.** A pricing page, a how-to guide and a glossary entry need different fixes. Group findings by template.

## Report format

Lead with the top three fixes, each with the reason, the pages affected and a rough effort (hours, days, a sprint). Then the full scoring sheet. Then a list of things that need the user's decision, such as whether to allow a training crawler, or whether to merge overlapping pages. Mark every proposed change to robots.txt, server rules or live content as needing the user's approval before anyone makes it.
