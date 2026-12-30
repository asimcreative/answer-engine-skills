---
name: raw-html-visibility-check
description: Checks whether a page's main text, headings, FAQ answers and JSON-LD are present in the raw HTML a crawler receives, before any script runs, and suggests rendering fixes for single-page apps and client-side frameworks. Use when someone asks "can AI bots read my React site", "do AI crawlers run JavaScript", "is my content visible without JavaScript", "why is my page empty to crawlers", "server-side rendering for SEO", or sees AI answers ignore content that loads with scripts.
license: MIT
---

# Can AI Crawlers See Your Content? Raw HTML and JavaScript Check

A browser runs scripts and then shows the page. Many crawlers do not. Google's main crawler renders scripts, often with a delay, but crawlers that feed other answer engines have been reported to read only the HTML the server sends. The safe assumption is that any text missing from the raw HTML may be invisible to some engine. This skill tests that and points to the cheapest fix.

## Find out first

- The framework and how pages are served: static files, server rendering, static generation at build time, or client-side rendering only.
- Which parts load late: product details from an API, reviews from a widget, FAQ text inside tabs or accordions, prices from a script.
- Whether the user can change the build, or only the content.

## Fetch what a crawler gets

Fetch the page without a browser. Send a plain user agent and no cookies:

```bash
curl -sL -A "Mozilla/5.0 (compatible; raw-check/1.0)" "https://www.example.com/page" -o raw.html
wc -c raw.html
grep -o "<h2" raw.html | wc -l
```

Use `grep -o ... | wc -l` rather than `grep -c`: `grep -c` counts matching lines, and minified HTML is often one long line, so it would report 1 however many headings there are.

Then check for the exact sentences that matter. Pick the first sentence of the main answer, one FAQ answer, the price, and the author name:

```bash
for phrase in "The short answer is" "Free shipping over" "Written by"; do
  if grep -qF "$phrase" raw.html; then echo "found: $phrase"; else echo "MISSING: $phrase"; fi
done
```

Also check:

- `<title>`, meta description and canonical link are in the raw HTML, not set by script.
- JSON-LD `<script type="application/ld+json">` blocks are in the raw HTML. Markup injected later by a tag manager may never be seen by some crawlers.
- Internal links are real `<a href>` elements. Links that only work through click handlers are not followed.
- The response is the page, not a bot challenge, cookie wall or "enable JavaScript" message.
- The status code is 200. Run `curl -sL -o /dev/null -w "%{http_code} %{url_effective}\n" URL` to see the final code and where redirects end. Without `-L` you see only the first response, which may be a 301.

A quick comparison: save the rendered HTML from the browser's developer tools and compare word counts. If the rendered page has far more words than `raw.html`, content depends on scripts.

## Fixes, cheapest first

1. **Move the answer into the template.** If only a widget or tab loads late, put the key text in the server-rendered markup and enhance it with scripts afterwards. Collapsed accordions are fine when the text is in the HTML.
2. **Static generation for content pages.** Guides, docs and blog posts rarely need client rendering. Most frameworks can pre-render them at build time.
3. **Server rendering for dynamic pages.** Product and listing pages can render on the server and hydrate in the browser.
4. **Pre-rendering service.** A last resort that serves a snapshot to bots. It adds a moving part and can drift from what users see. Serving bots different content from users can break search engine rules, so the snapshot must match the user page.

Recommend one fix with the reason. Changes to the build or hosting need the user's OK and usually a developer.

## Traps

- Testing logged in or with cookies. Use a clean request.
- Trusting a "view source" in the browser after a client-side route change. Load the URL fresh.
- Lazy-loaded text that appears only on scroll. Crawlers do not scroll.
- Geolocation or A/B testing that serves crawlers a different version. Check from more than one region if the site does this.
- Images of text, such as a pricing table saved as a picture. Engines cannot quote it reliably. Use real HTML tables.
- False "MISSING" results. The raw HTML may encode characters (`&amp;`, `&#39;`, `&nbsp;`) or split a sentence across tags, so an exact phrase search fails even though the text is there. Search for a shorter run of plain words before reporting a gap.

## Report

For each page: status code, raw HTML size, which key phrases were found or missing, whether JSON-LD is present raw, and the recommended fix. Retest after the fix ships.
