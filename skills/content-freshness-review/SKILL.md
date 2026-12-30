---
name: content-freshness-review
description: Runs a scheduled review of pages whose facts go out of date, such as prices, versions, laws, statistics and screenshots, updates them honestly with a visible date and change note, and sets dateModified only for real changes. Use when someone asks "update old blog posts", "content refresh plan", "content audit for outdated pages", "AI answers show our old prices", "when should I change dateModified", "content decay", or wants a repeatable process for keeping cited pages current.
license: MIT
---

# Content Refresh Plan: Keep Old Pages Accurate and Current

Answer engines that quote an old price, a retired feature or last year's rule send readers away annoyed, and the page that supplied the fact loses trust. Many engines also prefer recent sources for time-sensitive questions. This skill sets up a review cycle that finds stale facts before customers do, fixes them, and shows the update honestly.

Faking freshness, such as changing the date without changing the content, misleads readers and search engines. The agent never does it.

## Build the review list

Start with pages that carry facts that expire. Tag each page with what makes it go stale:

- **Prices and fees,** own and competitors'.
- **Product facts:** features, versions, compatibility, limits.
- **Rules:** laws, tax thresholds, platform policies. These change by country and date, and the page must say which country and which date it describes.
- **Statistics** with a year.
- **Screenshots and step-by-step instructions** for software that changes its interface.
- **People and contacts:** team pages, phone numbers, addresses.

Pick a review interval per tag. A pricing comparison may need monthly checks, an evergreen explainer once a year. Ask the user what fits their business; there is no universal schedule.

```text
URL | Stale-risk tags | Interval | Last reviewed | Next due | Owner | Source to check against
/pricing-vs-competitors | prices, features | monthly | 2025-05-02 | 2025-06-02 | Sam | each vendor's pricing page
```

## Review one page

1. Read the page as a new customer would today.
2. Check every number, name, date, link and screenshot against its source. Note the source and date checked.
3. Run a link check. Broken outbound links are a common sign of decay.
4. Look at search console queries for the page. New questions people ask may need a new section.
5. Ask the subject expert to confirm anything the agent could not verify.

## Decide the outcome

- **No change needed.** Record the review date in the sheet. Do not change the visible date or `dateModified`.
- **Small corrections** (a fixed link, a typo). Fix them and leave the visible "Updated" date and `dateModified` alone. Bumping the date for a typo tells readers and engines the facts changed when they did not.
- **Meaningful update** (new prices, changed steps, new section). Update the content, change the visible "Updated" date, update `dateModified` in the structured data, and add a one-line change note at the bottom: "Updated 2025-06-02: prices for plan B changed, step 4 now uses the new settings menu."
- **Outdated beyond repair.** Merge into a better page and redirect, or mark it clearly as archived with the date it describes. Ask the user before deleting or redirecting any page.

## Show dates the right way

- Show both "Published" and "Updated" dates on pages where time matters.
- Keep the URL stable. Do not put the year in the URL of a page that will be updated every year, unless each year is a separate edition that should stay online.
- The year in a title ("2025 guide") must be removed or changed when the content is no longer about that year.
- `datePublished` never changes. `dateModified` changes only with meaningful edits.

## Traps

- Updating the title year and nothing else. Readers notice and so do quality reviewers.
- Letting a CMS bump the modified date on every save. Check how the CMS sets it and fix the template if needed.
- Correcting a fact on one page while three other pages still state the old one. Search the site for the old value before closing the task.
- Removing old information that people still need, such as instructions for an older version many customers use. Label it instead.

## Hand over

After each cycle, give the user a short list: pages reviewed, pages changed with the change notes, pages proposed for merging or archiving (waiting for their OK), and the next due dates.
