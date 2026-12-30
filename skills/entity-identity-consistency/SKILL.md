---
name: entity-identity-consistency
description: Makes a business or person easy for answer engines to identify by aligning the name, description, founders, address, logo and profile links across the website, structured data, business listings, social profiles and public knowledge bases. Use when someone asks "AI confuses us with another company", "our knowledge panel is wrong", "sameAs links", "brand entity SEO", "NAP consistency", "Organization schema for our brand", "make AI know who we are", or has inconsistent names and addresses across the web.
license: MIT
---

# Brand Entity Consistency for AI Answers and Knowledge Panels

Answer engines build a picture of a business or person from many sources. When the website says "Acme Heating Ltd", a directory says "Acme HVAC", the old address is still on a map listing and the social profile has a different founding year, the engine may merge the business with another one, or describe it wrongly. This skill finds every place the identity appears and brings them into line with one agreed fact sheet.

## Write the fact sheet first

Agree one version of each fact with the user before changing anything. The agent drafts, the user confirms.

```text
Legal name:
Trading name (the one used publicly):
Former names, with years:
One-sentence description (what it is, for whom, where):
Founded (year), founders:
Head office address and phone, exactly as written everywhere:
Service area or countries:
Website (canonical URL, with or without www):
Logo URL (a stable URL; check the search engine's current logo guidelines for size and format):
Official profiles: LinkedIn, social accounts, app store pages, code hosting, business listings
Key people and their roles:
```

Names of things that look similar but are different (another company with a close name, a product with the same name) go in a "not us" note. These help explain confusion later.

## Find every place the identity appears

- **Own site:** footer, about page, contact page, legal notices, author pages, press page.
- **Structured data:** Organization or LocalBusiness and Person markup. See `json-ld-schema-builder`.
- **Business listings:** map listings, local directories, industry associations, chamber of commerce entries.
- **Profiles:** professional networks, social accounts, review sites, app stores.
- **Public knowledge bases:** Wikidata and, where the subject is notable, Wikipedia.
- **Third-party descriptions:** partner pages, marketplaces, press articles. See `third-party-mention-audit`.

Record each place, the current values and the differences from the fact sheet in a table.

## Fix in this order

1. **The website.** It is the source the owner controls fully. Make the about page state every fact on the sheet in plain sentences, not only in a logo or image.
2. **Organization markup** with `name`, `alternateName` for former or short names, `url`, `logo`, `foundingDate`, `address`, and `sameAs` listing the official profiles. Only list profiles the business controls.
3. **Listings and profiles** the business owns. Update names, addresses, descriptions and links to match the sheet exactly.
4. **Public knowledge bases.** Wikidata allows editing by anyone, with sources. Wikipedia has conflict of interest rules that strongly discourage people from writing about their own company or themselves. Explain those rules to the user and suggest the talk page or an independent editor route rather than direct edits.
5. **Third parties.** Ask politely for corrections, with the fact sheet attached.

## Traps

- Changing the business name in one place only during a rebrand. Plan a rebrand as a checklist across every place in the table, and keep the old name in `alternateName` and on the about page ("formerly known as").
- Small address differences ("Suite 4" versus "Unit 4"). Pick one and use it everywhere.
- `sameAs` pointing to profiles the business does not own, such as a fan page or a news article. That confuses identity instead of confirming it.
- Several sites claiming to be official. Old microsites should redirect or say clearly that they are archived.
- Personal brands: keep private details (home address, family, personal phone) out of every public fact sheet.

## Permissions

Editing listings, profiles and public knowledge bases acts in the owner's name. The agent prepares the exact new text and the list of places to change, and gets the user's OK for each change. The agent does not log in to accounts or submit edits on its own unless the user explicitly asks it to and stays in control of the account.

## Check the result

After changes settle, which can take weeks for listings, ask several answer engines "What is [business]?" and "Who founded [business]?" and record the answers in the `ai-citation-tracking` sheet. Compare with the fact sheet and repeat the fixes where a wrong fact still shows.
