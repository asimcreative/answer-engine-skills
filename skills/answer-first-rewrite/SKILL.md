---
name: answer-first-rewrite
description: Rewrites a page or section so the direct answer to the reader's question comes first, in one or two plain sentences that still make sense when quoted alone, followed by the detail, conditions and evidence. Use when someone asks "make this page answer-first", "rewrite for featured snippets", "write content AI can quote", "how to write for AI Overviews", "our answer is buried", "inverted pyramid", or has a page that ranks but is never quoted in AI answers.
license: MIT
---

# Answer-First Content Rewrite for AI Answers and Featured Snippets

An answer engine lifts a passage and shows it next to a link. It prefers a passage that answers the question on its own, without needing the paragraphs around it. Many pages open with history, a story or a sales pitch and reach the answer in paragraph five. This skill moves the answer to the top and makes each section quotable, without stripping out the nuance a careful reader needs.

The agent proposes the rewrite as a draft. It does not publish or overwrite live content without the user's OK.

## Before writing

- Which question does this page or section answer? Get it in the reader's words. If the page tries to answer five questions, ask whether to split it or give each its own heading.
- What is the true answer, and who confirmed it? The agent must not change facts, prices, limits or claims. Mark anything it is unsure of for the user to check.
- What conditions change the answer: region, plan, version, size, date? These must stay in the rewrite.
- Is there a legal or compliance review for this content? Some industries need sign-off on any wording change.

## The pattern

For each question the page answers:

1. **Heading that matches the question.** Use the reader's wording: "How long does a heat pump last?" not "Longevity".
2. **Answer sentence.** Give the answer in the first sentence under the heading. Name the subject, do not start with "It" or "This". A quoted sentence loses its context, so "A typical heat pump lasts [N] to [M] years", filled with the real figures from the user's sources, works where "It usually lasts a long time" does not.
3. **Key condition.** The one thing that most changes the answer: "Units in coastal areas often wear faster because of salt air."
4. **Detail.** Steps, table, examples, edge cases, evidence and sources.
5. **Next step.** What the reader should do, if anything.

Aim for the answer sentence plus condition to fit in about 40 to 60 words. That is a working target that keeps answers tight, not a rule any engine publishes.

## Worked example

Before:

```text
Our Story of Shipping
Since 2012 we have been passionate about getting products to our customers. We work with
several trusted carriers and are always looking for ways to improve. Most orders leave our
warehouse quickly, and depending on where you are, they usually arrive within a few days.
```

After:

```text
How long does delivery take?
Orders inside the country arrive in 2 to 4 working days, and international orders in 7 to 14
working days. Orders placed after 2 pm ship the next working day.

[Table: region, carrier, typical days, tracking yes/no]
```

The numbers in the example are hypothetical. Every real number must come from the user.

## Rules for quotable sentences

- One idea per sentence. Short sentences survive quoting.
- Put the number, the unit and the condition together: "up to 30 days for unused items", not "30 days" in one sentence and "unused" two sentences later.
- Remove references that break when lifted out: "as mentioned above", "see below", "this one".
- Define terms the first time: "A working day means Monday to Friday, not counting public holidays."
- State limits honestly. "Usually", "in most cases" and "depends on" are fine when true, as long as the main answer still comes first.
- Use lists for steps and tables for comparisons. Do not hide a list inside a paragraph.

## Traps

- **Cutting the nuance.** Answer-first does not mean answer-only. Keep the conditions and warnings, just after the answer.
- **Keyword stuffing the heading.** Write the question the way a person asks it, once.
- **Changing meaning while shortening.** Compare old and new side by side and list every factual change for the user.
- **Fake certainty.** If the honest answer is "it depends", say what it depends on in the first sentence.
- **Moving the brand pitch into every answer.** Engines skip promotional passages. Keep the selling in its own section.

## Hand over

Return the draft with a short change list: questions covered, headings changed, facts the user must confirm, and anything removed. After publishing, check the page in the raw HTML with `raw-html-visibility-check` and add any FAQ items with `faq-block-writer`.
