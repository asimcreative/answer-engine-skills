---
name: ai-crawler-robots-rules
description: Writes and reviews robots.txt rules for AI crawlers, separating bots that train models from bots that fetch pages for AI search answers, and checks that firewall and CDN bot settings match the policy. Use when someone asks "should I block GPTBot", "how to block AI crawlers in robots.txt", "allow AI search but block training", "robots.txt for AI bots", "what is Google-Extended", "why can't Perplexity see my site", or wants a written crawler policy before changing anything.
license: MIT
---

# robots.txt for AI Crawlers: Allow AI Search, Block Training

Most AI vendors now run more than one bot. One kind collects pages to train models. Another kind builds a search index that answers are drawn from. A third kind fetches a page live because a user asked about it. Blocking all of them removes the site from AI answers. Allowing all of them may hand content to training the owner never agreed to. This skill turns the owner's choice into a short, tested robots.txt policy.

robots.txt is a public request, not a lock. Well-behaved crawlers follow it. Others do not. Anything private needs real access control.

## Decide the policy first

Ask the owner these, one at a time, and write the answers down:

1. Do you want to appear and be linked in AI search answers? (Usually yes for businesses that want traffic.)
2. Do you agree to your public pages being used to train models? (A business, rights or legal question. The agent explains, the owner decides.)
3. Are there sections that must never be fetched by any bot, such as internal search results, carts, account pages, staging copies?
4. Is any content licensed from others under terms that limit reuse?

From these, pick one of three postures: allow all, allow search and live fetch but refuse training, or refuse all AI bots. Record the posture and the date in a comment at the top of the file.

## Know the crawler tokens

Each vendor publishes its user-agent tokens and what each one does. These change, so the agent must read the current crawler documentation of each vendor before writing rules, and must not rely on memory. Examples of tokens that have been documented:

- `GPTBot`: a training crawler. `OAI-SearchBot`: a search crawler from the same vendor.
- `PerplexityBot`: a search index crawler.
- `Google-Extended`: a control token, not a separate crawler. It tells Google whether content fetched by its normal crawler may be used for its AI models. Google has said it does not change Search ranking or inclusion. AI answers inside Google Search are governed by the normal `Googlebot` rules and snippet controls.
- `Applebot-Extended`: a similar control token for model training at Apple. `Applebot` itself still crawls.
- `CCBot`: the Common Crawl crawler, whose public dataset is widely used for training.

Some vendors state that fetches triggered directly by a user may not follow robots.txt in the same way. Read what each vendor says and tell the owner plainly.

## Example: allow search, refuse training

```text
# Policy: allow AI search and live fetches, refuse model training.
# Decided by the site owner on <date>. Review every 6 months.

User-agent: GPTBot
Disallow: /

User-agent: CCBot
Disallow: /

User-agent: Google-Extended
Disallow: /

User-agent: Applebot-Extended
Disallow: /

User-agent: OAI-SearchBot
User-agent: PerplexityBot
Allow: /
Disallow: /account/
Disallow: /cart/

User-agent: *
Disallow: /account/
Disallow: /cart/
Disallow: /search

Sitemap: https://www.example.com/sitemap.xml
```

Live-fetch agents that have no group of their own fall under the `*` group here, so they may fetch everything except the private paths. Group rules matter. A crawler uses the most specific `User-agent` group that matches it and ignores the `*` group. So every named group must repeat the private paths, as above. People often forget this and accidentally open private paths to a named bot.

## Check that the server agrees

robots.txt is often fine while the server blocks the bot anyway. Check:

- CDN or host bot settings. Many have a one-click "block AI bots" switch that blocks those bots at the edge whatever robots.txt says. Some also offer a managed robots.txt that rewrites the served file, so the file in the code is not the file bots get.
- Web application firewall rules and rate limits that return 403 or 429 to unfamiliar agents.
- Bot challenge pages (a script or puzzle) that a crawler cannot pass.
- Server logs for each token: status codes over the last two weeks. See `ai-bot-log-analysis`.

## Traps

- Blocking `Googlebot` to stay out of AI answers removes the site from normal search too.
- A `Disallow: /` under `User-agent: *` blocks every bot without its own group, including new search crawlers.
- Blocking a page in robots.txt does not remove it from an index. Removal needs `noindex` on a crawlable page, or the engine's removal tool.
- Trailing slashes and case matter: `/Blog` and `/blog/` are different paths.
- Rules are prefix matches. `Disallow: /search` also blocks `/search-tips/` and `/searchlight.html`. Use `Disallow: /search/` or `Disallow: /search?` (or `$` to end a pattern, where the crawler supports it) when only the search results should be blocked.
- The served file must be at the root of each host. `https://shop.example.com/robots.txt` and `https://www.example.com/robots.txt` are separate files, and a robots.txt that returns 5xx can make some crawlers stop crawling the whole host for a while.
- Copying a long list of tokens from a blog post. Many lists include fake or retired names. Use vendor documents only.

## Before shipping

Show the owner the full new file and a plain list of what each group does. Get their OK before replacing the live file. After it goes live, fetch `/robots.txt` to confirm the served version, test a few URLs with a robots.txt testing tool, and check the logs again after a week.
