---
name: wrong-ai-answer-correction
description: Handles an AI assistant or answer engine stating something false about a business, product or person, by recording the answer, tracing the likely source, fixing the owner's own pages first, asking third parties for corrections, and using the engine's feedback channel. Use when someone says "AI says we closed down", "the assistant gives our old price", "AI confuses us with another company", "how to correct wrong information in AI answers", "AI Overview is wrong about my business", or wants a calm plan instead of a panic.
license: MIT
---

# Fix Wrong AI Answers About Your Business

An answer engine repeats what it found or learned. When it says the shop closed, quotes a price from three years ago, or mixes the business up with a namesake, there is usually a source behind the error: an old page, a stale listing, a forum post, a news story about a different company. Fixing the source is slow but lasting. Complaining to the engine alone is fast but often temporary. This skill does both, in the right order.

## Record the error

Before anything changes, capture evidence:

- The exact prompt, the engine, the date and time, the country setting and whether the user was logged in.
- The full answer text, saved as a copy and a screenshot.
- Any sources the answer linked to.
- Ask the same prompt two or three more times, and with slightly different wording. Note whether the error repeats every time or only sometimes.

Classify the error:

- **Stale fact:** was true once (old price, old address, former product).
- **Mixed identity:** facts from another business or person with a similar name.
- **Sourced falsehood:** a real page somewhere says the wrong thing.
- **Unsourced invention:** no source can be found; the engine filled a gap.
- **Harmful claim:** says the business is a scam, unsafe, under investigation, or makes claims about a named person. Escalate this one to the user immediately, and suggest they speak to a lawyer if it may be defamatory. The agent does not give legal advice.

## Trace the source

1. Open every source the answer linked to.
2. Search the web for the wrong fact in quotes, with and without the brand name.
3. Check the owner's own site, including old pages, PDFs, archived blog posts, and staging sites that are publicly reachable.
4. Check listings, directories, review sites, marketplaces and social profiles.
5. For mixed identity, find the other entity and note what distinguishes them.

## Fix in order

1. **Own site.** Correct or remove the wrong fact everywhere it appears. Add the right fact in a plain sentence on the most relevant page, such as "[Business] is open and has traded at [address] since [year]". For a former product, add a short page that says it was discontinued and what replaced it, rather than deleting all trace.
2. **Own profiles and listings.** Update them to match the fact sheet from `entity-identity-consistency`.
3. **Third-party sources.** Ask the site owner for a correction, briefly and politely, with evidence. Draft the message for the user to send. The agent does not send messages on the user's behalf without their OK.
4. **The engine.** Most assistants and search engines have a feedback button on each answer and some have a form for reporting legal issues. Use the feedback option with a short factual note and a link to the correct page.
5. **Mixed identity.** Make the about page state clearly what the business is and is not, add `alternateName` and `sameAs` in structured data, and consider a short "not to be confused with" line if the confusion is common.

## Message template for a third party

```text
Subject: Correction request: [business name] on your page [URL]

Hello,
Your page [URL] says [wrong fact]. The correct information is [right fact], as shown at [official URL].
Could you update it? Thank you for your help.
[Name, role, contact]
```

## Traps

- Flooding feedback channels or creating fake accounts to report the answer. It breaks terms of service and does not help.
- Publishing an angry page about the engine. Correct facts in neutral language instead.
- Deleting every old page at once. Old pages with redirects or clear "discontinued" notes explain history; sudden removal can leave the old fact only on third-party sites.
- Expecting an instant fix. Engines refresh sources on their own schedule. Track the prompt in `ai-citation-tracking` and check again after a few weeks.

## Report to the user

Give them the evidence file, the source found (or "no source found"), the fixes made or proposed, drafts of any messages waiting for approval, and the date to recheck.
