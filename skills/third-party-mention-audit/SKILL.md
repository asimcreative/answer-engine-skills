---
name: third-party-mention-audit
description: Finds and reviews what other sites say about a brand, such as review sites, directories, comparison lists, forums, news and partner pages, which answer engines often cite instead of the brand's own site, then plans fair, consent-based fixes and earned mentions. Use when someone asks "what do other sites say about us", "AI cites review sites instead of us", "how to get listed in best-of lists", "off-site AEO", "brand mentions audit", "unlinked brand mentions", or wants to improve how the web describes them without spam.
license: MIT
---

# Brand Mentions Audit: What Review Sites, Lists and Forums Say About You

For questions like "is this company any good" or "best tools for X", answer engines often cite pages the brand does not own: reviews, roundups, forums, directories and news. The brand's own site matters, but the outside picture matters as much. This skill maps that picture, fixes what is wrong, and finds honest ways to be included where the brand belongs.

Everything here is done in the open. No fake reviews, no paid mentions without disclosure, no sock-puppet forum posts. These break platform rules and, in many countries, consumer protection law.

## Map the mentions

Run brand and category searches, and use the sources answer engines cited in `ai-citation-tracking`. Collect:

- **Review platforms:** rating, number of reviews, recent themes, whether the business has claimed its profile.
- **Directories and listings:** name, address, description, category, links. Check them against the fact sheet from `entity-identity-consistency`.
- **Roundups and "best of" lists** for the category: is the brand included, described correctly, current?
- **Forums and community threads:** recurring praise, complaints, questions left unanswered.
- **News and blogs:** factual accuracy, age of the article.
- **Partners, suppliers and integrations:** does their page about the brand use the current name and links?

```text
URL | Type | Cited by an engine? | Brand included? | Accuracy issues | Tone | Action | Owner
review-site.example/brand | reviews | yes | yes | old phone number | mixed | claim profile, update details, reply to recent reviews | Sam
```

## Decide the actions

Order by how often the page is cited and how wrong or missing the brand is:

1. **Wrong facts on pages that get cited.** Ask for correction with evidence. See `wrong-ai-answer-correction` for the message template.
2. **Unclaimed profiles.** Claim and complete them with accurate details, through the platform's official process.
3. **Unanswered questions and complaints.** Reply from an identified company account, politely, with real help. Do not argue in public.
4. **Missing from roundups where the brand truly fits.** Send the author a short, useful note: what the product does, who it suits, a link to evidence or a trial. Accept that they may say no.
5. **Thin review base.** Ask real customers for honest reviews through the platform's allowed method. Many platforms forbid paying or rewarding for reviews, or asking only happy customers. Read each platform's rules before planning the ask.

## Outreach rules

- Contact only people who publish a contact route for this, such as an editor email or a press form.
- One message, one polite follow-up at most. Respect a no.
- Anti-spam and data protection laws on email outreach differ by country. Use business contact routes, include who you are, and do not add people to mailing lists.
- Disclose any payment, affiliate deal, free product or relationship, and ask the publisher to disclose it too.
- The agent drafts messages and lists. The user sends them or approves each one before the agent sends anything.

## Traps

- Chasing high-authority sites that never get cited for this category. Use the citation data to choose targets.
- Replying to negative reviews with defensive copy-paste text. It reads badly when quoted.
- Writing "independent" reviews of your own product on other sites. It is deceptive.
- Ignoring old content that still ranks. A five-year-old roundup with a dead product line may be what engines quote.

## Report

Give the user the mention map, the top ten actions with owners, draft messages waiting for approval, and a date to rerun the audit, usually every quarter.
