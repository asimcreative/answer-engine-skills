---
name: faq-block-writer
description: Writes an FAQ section for a page from real customer questions, with short self-contained answers, sensible ordering, and FAQPage JSON-LD that matches the visible text word for word. Use when someone asks "add an FAQ to this page", "write FAQ schema", "FAQPage markup", "FAQ structured data example", "is FAQ schema still worth it", "People Also Ask content", or wants a page to answer the follow-up questions answer engines pick up.
license: MIT
---

# FAQ Section and FAQPage Schema Writer

A good FAQ block answers the follow-up questions a reader has after the main content: costs, limits, exceptions, what happens if. Each answer is short and stands alone, which makes it easy for an answer engine to lift. A bad FAQ block repeats the page, invents questions nobody asks, or hides sales copy behind question marks. This skill writes the good kind and marks it up honestly.

## Gather first

- The page URL and its main topic.
- Real questions for this topic from `question-demand-research`, support tickets or sales notes. If there are none, ask the user for the five questions customers ask most.
- The approved answers. The agent may draft wording, but every fact comes from the user or their documentation.
- Whether the same question is already answered elsewhere on the site. An FAQ should link to the full page instead of copying it.

## Choosing questions

- Four to ten questions per block. More than that usually means the page needs splitting.
- Only questions this page is the right home for.
- No questions the page body already answers in the same words.
- Order by what the reader needs first: eligibility and cost before edge cases.
- Write questions in the customer's words, as full questions ending with a question mark.

## Writing answers

- First sentence answers the question directly, naming the subject.
- One to three sentences for most answers. Link to a full page when more is needed.
- Include the condition that most changes the answer ("for orders over 50 in the home country").
- No "Great question!", no sales pitch, no "contact us" as the whole answer.
- If the answer differs by region or plan, say so and say where to check.

## Markup

FAQPage structured data must describe questions and answers that are visible on the page. Copy the exact visible text into the markup. Do not add questions to the markup that are not on the page.

```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    {
      "@type": "Question",
      "name": "Can I return an item I have already opened?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "Yes. Opened items can be returned within 30 days if they are undamaged and include all parts. Items marked final sale cannot be returned."
      }
    },
    {
      "@type": "Question",
      "name": "Who pays for return shipping?",
      "acceptedAnswer": {
        "@type": "Answer",
        "text": "We pay return shipping when the item is faulty or we sent the wrong item. For other returns the customer pays, and the cost is shown before you print the label."
      }
    }
  ]
}
```

The policy text is a hypothetical example. Put the block in a `<script type="application/ld+json">` tag in the server-rendered HTML.

Set expectations with the user: in August 2023 Google said it would show FAQ rich results mainly for well-known, authoritative government and health sites, so most sites will not see the expandable FAQ display. The markup can still help machines read the page, but the visible, well-written answers matter more. Check the current search engine documentation before promising any display.

## Visible HTML

Use real headings or a description list so the text is in the HTML. A collapsible accordion is fine if the answer text is in the page source, not fetched on click.

```html
<section id="faq">
  <h2>Questions about returns</h2>
  <h3>Can I return an item I have already opened?</h3>
  <p>Yes. Opened items can be returned within 30 days if they are undamaged and include all parts. Items marked final sale cannot be returned.</p>
</section>
```

## Checks before publishing

- Every question in the JSON-LD appears on the page with the same answer text.
- The JSON parses and passes a structured data validator.
- Only one FAQPage block per page.
- The same FAQ is not pasted onto dozens of pages. Shared questions belong on one help page.
- Facts match the live policy, price list or documentation today.

Show the user the questions, answers and markup together. Publish only after they approve.
