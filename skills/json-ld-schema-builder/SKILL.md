---
name: json-ld-schema-builder
description: Builds valid JSON-LD structured data for each page template (Article, BreadcrumbList, Organization, Person, Product, LocalBusiness, HowTo, FAQPage) as one connected graph with stable ids, matching what the page shows. Use when someone asks "add schema markup", "write JSON-LD for my blog", "schema markup generator", "structured data for articles", "fix schema errors in Search Console", "connect Organization and Article schema", or wants machines to read who wrote a page, when, and about what.
license: MIT
---

# JSON-LD Structured Data (Schema Markup) Builder

Structured data tells a machine what a page is about in fixed terms: this is an article, written by this person, published by this organization, on this date, about this product. Search engines use it for rich results and to understand pages, and answer engines that read the HTML can use it too. It works only when it is accurate, valid and consistent across the site. This skill designs markup per template, not per page, so it stays correct as content grows.

## Inventory first

- List the page templates: home, article, category, product, location, author, help article, landing page.
- For each, note which facts are visible on the page: headline, author, dates, price, rating, address, steps.
- Check existing markup. Themes, plugins and tag managers often add their own blocks, which leads to duplicates and contradictions. Fetch the raw HTML and count `application/ld+json` blocks.
- Ask which system will output the markup (theme template, plugin, CMS field, build step) so the agent writes it in a form that system can fill.

## Pick types that fit

- **Organization** (or a more specific type such as LocalBusiness) once, on the home or about page, with a stable `@id`.
- **WebSite** once, with the site name.
- **Article**, **BlogPosting** or **NewsArticle** for editorial pages, with `author`, `datePublished`, `dateModified`, `headline`, `image`.
- **Person** for authors, on author pages, with `sameAs` links to their real profiles.
- **Product** with `offers` for product pages. See `product-page-answer-readiness`.
- **BreadcrumbList** for the page's position in the site.
- **FAQPage** and **HowTo** only when the page truly is that content. In 2023 Google stopped showing HowTo rich results and limited FAQ rich results to a small group of authoritative sites, so do not add either for display alone. Check the current documentation before telling the user what will show.

Use a type only when the page is mainly about that thing. A blog post that mentions a product is not a Product page.

## One connected graph

Give each entity an `@id` (a URL with a fragment) and refer to it instead of repeating it. This keeps the organization and author identical on every page.

```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "Organization",
      "@id": "https://www.example.com/#org",
      "name": "Example Heating Co",
      "url": "https://www.example.com/",
      "logo": "https://www.example.com/logo.png",
      "sameAs": ["https://www.linkedin.com/company/example-heating"]
    },
    {
      "@type": "Person",
      "@id": "https://www.example.com/team/sara-khan/#person",
      "name": "Sara Khan",
      "jobTitle": "Lead Installer",
      "url": "https://www.example.com/team/sara-khan/",
      "worksFor": { "@id": "https://www.example.com/#org" }
    },
    {
      "@type": "BlogPosting",
      "@id": "https://www.example.com/guides/heat-pump-lifespan/#article",
      "headline": "How long does a heat pump last?",
      "datePublished": "2025-03-04",
      "dateModified": "2025-09-18",
      "author": { "@id": "https://www.example.com/team/sara-khan/#person" },
      "publisher": { "@id": "https://www.example.com/#org" },
      "mainEntityOfPage": "https://www.example.com/guides/heat-pump-lifespan/",
      "image": "https://www.example.com/img/heat-pump.jpg"
    },
    {
      "@type": "BreadcrumbList",
      "itemListElement": [
        { "@type": "ListItem", "position": 1, "name": "Guides", "item": "https://www.example.com/guides/" },
        { "@type": "ListItem", "position": 2, "name": "Heat pump lifespan" }
      ]
    }
  ]
}
```

All names, URLs and dates are placeholders for the shape only.

## Rules that keep markup honest

- Mark up only what a visitor can see on the page. Hidden reviews, prices or questions break search engine guidelines and can lead to manual actions.
- `dateModified` changes only when the content meaningfully changes, not on every deploy.
- Dates in ISO 8601 format. Prices as numbers with a separate currency code.
- Absolute URLs everywhere.
- One source for each entity. If a plugin already outputs Organization, either configure it or turn it off, do not add a second copy.

## Validate

1. Parse the JSON. A single trailing comma breaks the whole block.
2. Run the page through the schema.org validator for vocabulary errors and a search engine's rich results test for feature eligibility. They check different things.
3. Fetch the raw HTML and confirm the block is there without scripts running.
4. Spot-check three pages per template after deploy, because template variables can output empty strings.

## Before deploying

Show the user the markup for each template with the fields that will be filled dynamically marked. Template changes affect every page of that type, so get their OK and deploy to staging first if they have one.
