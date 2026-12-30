---
name: citable-statistics-page
description: Turns a company's own data, survey or benchmark into an original research page others can cite, with one-sentence findings, a clear method, sample size, date range, limits, downloadable tables and Dataset markup, while protecting customer privacy. Use when someone asks "publish our survey results", "create a statistics page", "original research for backlinks and AI citations", "benchmark report page", "data study", "industry report", or wants numbers that journalists and answer engines can quote correctly.
license: MIT
---

# Original Research and Statistics Page That Others Can Cite

Answer engines and writers look for a source when they state a number. A page that gives a clear finding, says exactly how it was measured, and is easy to quote becomes that source. A page with a big headline number and no method gets ignored by careful writers, or quoted wrongly by careless ones. This skill builds the careful kind from data the user really has.

The agent never invents, rounds up or "improves" a number. Every figure on the page traces to the user's data, and the agent shows the calculation.

## Check the data before writing

Ask for the raw data or a summary table, and these facts:

- **What was measured** and how: survey, product usage logs, transactions, lab test.
- **Who is in it:** sample size, how they were selected, which countries, which customer types.
- **When:** exact date range of collection.
- **What is missing:** people who did not answer, accounts excluded, outliers removed and why.
- **Privacy:** is the data aggregated enough that no customer or person can be identified? Small groups (a handful of customers in one city) can identify people. Ask whether customers agreed to their data being used this way, and whether the privacy policy covers it. Data protection rules differ by country, so the user should confirm with whoever handles privacy.

If the sample is small or self-selected, say so on the page. A survey of 200 newsletter readers describes those readers, not "all businesses".

## Write findings that survive quoting

Each finding is one sentence that carries its own context:

- Weak: "62% said yes."
- Strong: "In a survey of 1,240 small online retailers in the UK and Ireland in March 2025, 62% said shipping cost was their biggest customer complaint."

(Those numbers illustrate the shape only.)

Show the calculation behind each finding, for the user and in the method notes: 769 of 1,240 respondents is 769 / 1,240 = 62.0%, which rounds to 62%. If only 1,100 of the 1,240 answered that question, the same 769 is 69.9% of those who answered, so the page must say which base it uses.

Rules:

- Population, place and date in the sentence or in the heading right above it.
- Say "said" for survey answers. A survey measures what people report, not what they do.
- Percent of what: of all respondents, or of those who answered that question?
- No causal words ("causes", "leads to") unless the method supports a causal claim.
- Round consistently and say how.

## Page layout

1. **Headline finding** in one sentence, then three to seven key findings as a list.
2. **Method box:** what, who, how many, when, how selected, who ran it. A margin of error only has its usual meaning for a random probability sample. For an opt-in, panel or newsletter survey, do not print one; say it is a non-random sample and describe who took part.
3. **Charts with text.** Every chart has a sentence stating its main point and an HTML table of the same numbers. Engines cannot read numbers inside an image reliably.
4. **Limits:** what the data cannot tell you.
5. **Download:** CSV of the aggregate tables, under a stated licence, and a suggested citation line.
6. **Changelog:** date of publication and any corrections.

Suggested citation format:

```text
Example Retail Co, "Shipping Complaints Survey 2025", published 2025-04-10, https://www.example.com/research/shipping-2025/
```

## Markup

Use Dataset markup for the downloadable data, with name, description, dates, licence, creator and the download URL. Validate it like any other structured data. Keep the Article or Report markup for the page itself if the site uses it.

```json
{
  "@context": "https://schema.org",
  "@type": "Dataset",
  "name": "Shipping Complaints Survey 2025",
  "description": "Aggregate answers from an online survey of small online retailers about customer complaints, collected in March 2025.",
  "creator": { "@type": "Organization", "name": "Example Retail Co", "url": "https://www.example.com/" },
  "license": "https://creativecommons.org/licenses/by/4.0/",
  "temporalCoverage": "2025-03-01/2025-03-31",
  "spatialCoverage": "United Kingdom and Ireland",
  "distribution": [
    {
      "@type": "DataDownload",
      "encodingFormat": "text/csv",
      "contentUrl": "https://www.example.com/research/shipping-2025/tables.csv"
    }
  ]
}
```

Every value is a placeholder. The licence is the user's choice; ask which one before filling it in.

## Traps

- Headline numbers that the method cannot support. The fastest way to be quoted wrongly.
- Mixing old and new survey waves without labelling them.
- Changing the numbers after publication without a visible correction note.
- Quoting other people's statistics on the page without linking the original source.
- Publishing the page under a vague URL. Use a stable URL with the year so later editions do not overwrite earlier ones.

## Before it goes live

Send the user the page draft, the calculations behind each finding, and the list of privacy checks. Publishing and any outreach to journalists about the data wait for their approval.
