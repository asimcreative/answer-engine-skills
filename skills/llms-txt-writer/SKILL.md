---
name: llms-txt-writer
description: Writes an llms.txt file for a website or documentation set, following the published llms.txt proposal, with a short summary, curated sections of links with notes, an Optional section, and clean Markdown copies of key pages where useful. Use when someone asks "create llms.txt", "what is llms.txt", "llms.txt example", "llms.txt generator", "llms-full.txt", "does llms.txt help SEO", "make our docs readable for AI agents", or wants a curated map of their site for language models and coding agents.
license: MIT
---

# How to Write an llms.txt File for Your Site or Docs

llms.txt is a proposed convention, published in 2024 at llmstxt.org, for a Markdown file at the root of a site that tells language models what the site is and where its most useful content lives. It is most useful for documentation, developer tools and reference sites, where an agent working on a task wants clean text instead of a navigation-heavy HTML page. It is not a standard, and it is not a ranking or citation switch. Whether a given answer engine reads it is up to that engine, so the agent must not promise the user any effect on citations. Check the current state before claiming any engine uses it.

## Decide if it is worth it

Good fit:

- Product or API documentation, SDK references, open-source projects.
- Knowledge bases and help centres with many articles.
- Sites where agents and developer tools are a real audience.

Weak fit:

- A five-page brochure site. A clear about page and good structured data do more.
- Sites whose owner wants to limit machine use. llms.txt invites it.

Tell the user which case they are in and let them decide.

## The format

The proposal sets this order:

1. An `# H1` with the name of the project or site. This is the only required part.
2. A `>` blockquote with a short summary that gives the key facts needed to understand the rest.
3. Optional paragraphs or lists with more context, such as important caveats. No headings here.
4. `## H2` sections, each a list of links in the form `- [Title](url): notes`.
5. A section named `## Optional` for links that can be skipped when context is short.

The proposal also suggests offering a clean Markdown version of a page at the same URL with `.md` added (`index.html.md` for a URL that ends in a folder). Some sites also publish an `llms-full.txt` with the full text of the docs in one file. That is a common practice, not part of the core proposal. Check llmstxt.org for the current wording before relying on any detail here.

## Example

```markdown
# Example Payments API

> Example Payments is a REST API for taking card and bank payments in online stores. All amounts are integers in the smallest currency unit. Test keys start with test_ and never move real money.

Requests need an API key in the Authorization header. Webhooks are signed; always verify the signature before trusting an event.

## Getting started

- [Quickstart](https://docs.example.com/quickstart.md): create a test key and take a first payment in a few steps
- [Authentication](https://docs.example.com/auth.md): key types, rotation and scopes

## Core guides

- [Payments](https://docs.example.com/payments.md): create, capture, refund
- [Webhooks](https://docs.example.com/webhooks.md): event types, retries, signature checks
- [Errors](https://docs.example.com/errors.md): every error code and what to do

## Optional

- [Changelog](https://docs.example.com/changelog.md): dated list of API changes
- [Migration from v1](https://docs.example.com/migrate-v1.md)
```

Everything in the example is made up to show the shape.

## How to write it well

- **Curate.** List the 10 to 40 pages that answer most real questions, not every URL. The sitemap already lists everything.
- **Notes that help choose.** "Webhooks: event types, retries, signature checks" tells an agent whether to open it. "Webhooks" alone does not.
- **Put warnings in the summary.** Units, test versus live, deprecated versions, safety limits. These are the facts an agent most often gets wrong.
- **Link to clean text.** If Markdown copies exist, link those. If not, link the HTML pages, and suggest generating Markdown copies as a later step.
- **Keep it true.** Every link must resolve. Remove pages that are retired.

## Generating and keeping it current

For a docs site built from Markdown, a small build step can write llms.txt from the navigation config, so it updates on every release. For a CMS, a scheduled export works. Either way, add a check that every link returns 200.

## Before publishing

Show the user the file and the list of pages left out, with the reason. Ask whether anything must not be listed, such as internal or customer-only docs. Publish at the site root as `/llms.txt` served as plain text only after their OK, then fetch it to confirm it loads and the links work.
