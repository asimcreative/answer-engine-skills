---
name: ai-referral-analytics
description: Sets up web analytics to separate visits that come from AI assistants and answer engines, using referrer and UTM rules in a custom channel group, and explains what the numbers can and cannot show, including hidden referrers and AI answers inside search results. Use when someone asks "track traffic from AI", "AI referral traffic in GA4", "custom channel group for AI assistants", "how many visitors come from Perplexity", "regex for AI referrers", or needs to report the value of answer engine work.
license: MIT
---

# AI Referral Traffic Tracking in Web Analytics

When a reader clicks a source link in an assistant's answer, the visit often arrives with a referrer from the assistant's domain, and some assistants also add a `utm_source` parameter that names them. Grouping these into one channel lets the owner see how much traffic answer engines send, which pages they send it to, and whether those visitors convert. This skill sets that up and keeps the report honest about its blind spots.

Analytics changes affect reports other people rely on. The agent proposes the rules and gets the user's OK before editing analytics settings or tag configuration.

## Find the real sources first

Do not start from a list in a blog post. Start from the data:

1. Open the referral report for the last 90 days and list every referrer domain. Mark the ones that belong to assistants and answer engines, such as `perplexity.ai`.
2. Open the landing page report filtered by `utm_source` and list values that name an assistant.
3. Check each domain against the vendor's own site to confirm it is the assistant and not a lookalike.
4. Ask the user which assistants their audience uses, and look for those domains specifically.

Write the confirmed list down with the date. New assistants appear, and domains change, so review the list every quarter.

## Build the channel

Most analytics tools allow a custom channel group or segment based on source rules. Channels are usually checked from top to bottom and a visit goes to the first match, so put the AI rule above the default "Referral" rule, or the visits will be counted there first. A new channel group often applies only to reports from now on, or reprocesses history only in some tools; check the tool's documentation and tell the user before they compare months.

A source rule is usually a regular expression. Build it from the confirmed list:

```text
Channel name: AI assistants
Condition: session source matches regex
  ^(.*\.)?(perplexity\.ai|assistant-one\.example|assistant-two\.example)$
OR session source matches regex
  ^(perplexity|assistant-one|assistant-two)$
```

The `example` domains are placeholders for the domains found in step 1. In many tools the session source already holds the `utm_source` value when one is present, otherwise the referrer domain, so one field covers both. Some tools match regex against the whole value and some against any part of it; keep the `^` and `$` anchors either way. Test the regex on the real source list before saving it.

For sites that log visits on the server, the same rule can run there. A small function keeps the logic in one place:

```js
const AI_SOURCES = ['perplexity.ai'];

export function isAiReferral(referrer, utmSource) {
  let host = '';
  try { host = new URL(referrer).hostname.toLowerCase(); } catch { host = ''; }
  const utm = String(utmSource ?? '').toLowerCase();
  const byHost = AI_SOURCES.some((d) => host === d || host.endsWith(`.${d}`));
  const byUtm = AI_SOURCES.some((d) => utm === d || utm === d.split('.')[0]);
  return byHost || byUtm;
}
```

It matches `www.perplexity.ai` but not `notperplexity.ai`, and it does not crash on an empty referrer or a missing `utm_source`. Exact matching on the UTM value avoids counting a campaign such as `perplexity-newsletter` as assistant traffic.

## What the report will miss

Say these plainly to the user every time the numbers are shown:

- **Hidden referrers.** Some apps and browsers strip the referrer. Those visits appear as direct traffic. AI traffic is therefore undercounted.
- **AI answers inside search results.** Clicks from AI answer panels inside a search engine are usually reported as that engine's organic traffic, not as a separate source. Check the search engine's current console documentation for any separate reporting.
- **Influence without clicks.** Many people read the answer and never click. A brand mention can lead to a later direct or branded search visit. Track branded search volume alongside the channel.
- **Small numbers.** Early on, AI referrals may be a tiny share. Report counts, not just percentages.

## Useful reports

- AI assistant sessions per week, with counts.
- Top landing pages from the AI channel. Compare with the pages cited in `ai-citation-tracking`.
- Conversion rate and engagement for AI visitors versus organic search visitors.
- New landing pages that appear in the AI channel. They show which content engines started citing.

## Traps

- Putting the rule below the default referral rule, so it never matches.
- A regex without anchors that matches unrelated domains containing the same letters.
- Mixing bots and humans. Crawler hits belong in server log analysis (see `ai-bot-log-analysis`), not in visitor analytics.
- Collecting more personal data than needed. Keep the channel at the source level, and follow the site's consent setup and privacy policy.

## Hand over

Give the user the confirmed source list, the exact rule text, where to add it, a test plan (click a known source link and check it lands in the channel), and the list of blind spots to show beside the numbers.
