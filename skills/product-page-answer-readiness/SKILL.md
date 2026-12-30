---
name: product-page-answer-readiness
description: Prepares e-commerce and SaaS product pages so answer engines can state the product's price, key specs, who it suits, availability, shipping and return terms correctly, using a plain-text summary, a specification table and Product JSON-LD with offers that match the page. Use when someone asks "make product pages show in AI shopping answers", "Product schema markup", "AI says the wrong price", "optimize product page for AI search", "ecommerce AEO", or sells products that assistants recommend or compare.
license: MIT
---

# Product Page Optimization for AI Shopping Answers

When someone asks an assistant "what is a good quiet dishwasher under a certain budget", the answer is built from product facts the engine could read: name, price, key specs, who it suits, ratings and stock. Product pages often hide those facts in images, tabs that load on click, or scripts. This skill puts the facts in readable text and in matching structured data, so the engine can state them correctly.

## Collect the facts

Ask the user for the source of truth for each, usually the product database or feed:

- Exact product name, brand, model number, and GTIN or other identifiers if the product has them.
- Price, currency, and whether tax is included. Sale prices with end dates.
- Availability and stock status, and how often it updates.
- Key specifications buyers compare on. Ask the sales team which five specs decide most purchases.
- Shipping cost and time by region, and return terms.
- Who the product suits and who it does not suit.
- Ratings and reviews, only if they come from real customers through a genuine process.

## Page content

Add, near the top and in the server-rendered HTML:

1. **One-paragraph summary** that names the product and states what it is, who it is for, the main spec and the price. Example shape: "The [model] is a 45 dB built-in dishwasher for kitchens with standard 60 cm units. It costs [price] including tax and ships in [n] days." Fill every bracket from the user's data.
2. **Specification table** in HTML, not an image. Units in every cell.
3. **"Good for / not ideal for"** lists. Honest limits help engines match the product to the right question.
4. **Shipping and returns** in one or two sentences, linking to the full policy.
5. **Product FAQ** for real pre-purchase questions, with `faq-block-writer`.

## Product markup

```json
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": "Example Quiet Dishwasher DW45",
  "brand": { "@type": "Brand", "name": "Example" },
  "sku": "DW45-WHT",
  "gtin13": "0000000000000",
  "description": "Built-in dishwasher for standard 60 cm units, rated at 45 dB.",
  "image": "https://www.example.com/img/dw45.jpg",
  "offers": {
    "@type": "Offer",
    "url": "https://www.example.com/dishwashers/dw45/",
    "price": 499.00,
    "priceCurrency": "EUR",
    "availability": "https://schema.org/InStock",
    "itemCondition": "https://schema.org/NewCondition"
  }
}
```

The product, identifiers and price are placeholders. Generate this block from the same data that fills the visible page, so they can never disagree. Write the price with a dot as the decimal separator and no currency symbol or thousands separator, and use a three-letter ISO 4217 currency code. Never put a made-up GTIN in real markup: leave the property out if the product has none. Search engines also support return policy and shipping details in markup; check their current documentation for the exact properties before adding them.

## Consistency checks

- The price in the markup, the visible price, the shopping feed and the checkout must agree. Mismatches are a common reason product data gets rejected or quoted wrongly.
- Out-of-stock products show and mark up their real status. Do not leave `InStock` on a sold-out item.
- Variants (sizes, colours) either each have their own URL and markup, or use the variant markup the search engines document. Ask which the platform supports.
- Ratings markup only for reviews shown on the page and collected from real customers. Fake or bought reviews are illegal in many countries and break platform rules.
- If the product is sold through marketplaces too, check that the name and key specs match there.

## Traps

- Spec sheet as a PDF or image only. Engines may not read it. Put the key specs in HTML too.
- Marketing names instead of measurable specs ("whisper quiet" instead of the decibel rating).
- Hiding the price behind "contact us" when it is public elsewhere. If prices truly vary, say what they depend on and give a range if the user approves.
- Template defaults that output a price of 0 or an empty currency on some products.

## Rollout

Show the user the summary, table and markup for one product first. After their OK, apply the pattern to the template, then check a sample of products across categories in the raw HTML and a structured data validator. Template changes affect the whole catalogue, so they need the user's approval and ideally a staging test.
