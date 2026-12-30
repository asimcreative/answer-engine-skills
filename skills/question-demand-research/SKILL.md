---
name: question-demand-research
description: Collects the real questions customers ask, from search console queries, support tickets, sales calls, site search, forums and search suggestions, then clusters them and maps each cluster to one page that should answer it. Use when someone asks "what questions should our content answer", "find questions people ask about X", "People Also Ask research", "question keyword research", "build a question list for AEO", "what do customers ask before buying", or wants a content plan for answer engines grounded in evidence.
license: MIT
---

# Customer Question Research for AEO Content Planning

People type full questions into answer engines: "is a heat pump worth it in a cold climate", not "heat pump cost". Pages that answer those questions in the same words are easier for an engine to match. This skill builds a list of real questions from evidence the business already has, groups them, and assigns each group to one page.

## Sources, in order of value

Start with sources that come from real customers. Use public tools last, because they show what anyone asks, not what your buyers ask.

1. **Support tickets and chat logs.** The most honest source. Ask the user for an export with personal data removed, or a summary from the support lead.
2. **Sales and onboarding calls.** Ask the sales team for the ten questions they hear every week, word for word.
3. **Site search logs.** What visitors type into the search box on the site. Queries with no result are content gaps.
4. **Search console queries.** Filter for queries that start with or contain who, what, when, where, why, how, can, does, is, should, vs, best, cost. Many search consoles accept a regular expression in the query filter, for example `^(who|what|when|where|why|how|can|does|is|should)\b` for queries that start with a question word; check the tool's regex syntax. Long queries with impressions but few clicks often mean the page ranks but does not answer, or that the answer is already shown on the results page. Very rare queries may be hidden from the report for privacy, so the list undercounts long questions.
5. **Reviews of your product and competitors.** Complaints and confusions show what buyers wanted to know.
6. **Public forums and Q&A sites** in the niche. Read threads, do not scrape against site terms.
7. **Search suggestions and related questions** shown by search engines.
8. **Asking answer engines** what people want to know about a topic. Useful for ideas, but treat the output as a guess, not evidence.

Never collect or keep customer names, emails or other personal details in the question list.

## Clean and cluster

- Keep the customer's wording. Fix spelling only.
- Merge questions that need the same answer: "how long does delivery take" and "when will my order arrive" are one cluster.
- Split questions that look alike but need different answers: "cost to install" versus "cost to run".
- Tag each cluster with the stage: learning, comparing, deciding, using, fixing.
- Count how often each cluster appears across sources. Frequency across several sources beats volume from one tool.

## Map clusters to pages

Each cluster gets exactly one home. Decide for each:

- **Existing page answers it well.** Note the URL. Check the answer is near the top.
- **Existing page answers it badly.** Plan a rewrite with the `answer-first-rewrite` skill.
- **Small question tied to a bigger topic.** Add it to that page's FAQ block with `faq-block-writer`.
- **Big question with no page.** Plan a new page. If it compares options, use `comparison-page-writer`.
- **Question the business should not answer,** such as medical, legal or tax advice outside its expertise. Flag it for the user.

## Output template

```text
Cluster: delivery time
Questions (customer wording): "how long does shipping take", "when will my order come", "do you ship on weekends"
Sources: support (34 tickets), site search (12), sales (yes)
Stage: deciding
Home page: /shipping (exists, answer is in paragraph 4)
Action: rewrite top of page so the first sentence gives the delivery range by region
Owner / date:
```

## Traps

- Starting from keyword tool volumes. Many valuable questions show tiny or zero volume in tools because people phrase them in endless ways.
- One page per question. Thin pages that each answer one sentence are weak. Group related questions on a solid page.
- Inventing questions that sound good. Every question on the list should trace back to a source.
- Ignoring the "fixing" stage. Post-purchase questions are cited often and build trust.

## Finish

Give the user the cluster list sorted by frequency and business value, the page map, and the top ten actions. Ask which actions to start with before writing any content.
