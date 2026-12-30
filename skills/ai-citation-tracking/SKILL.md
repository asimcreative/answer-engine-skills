---
name: ai-citation-tracking
description: Sets up a repeatable way to measure whether AI answer engines mention and cite a brand or website, using a fixed prompt set, scheduled sampling across engines, a results sheet and share-of-citation scores, with honest notes on how much answers vary. Use when someone asks "track AI citations", "does AI mention my brand", "are we mentioned in AI answers", "measure AI visibility", "AI share of voice", "LLM brand monitoring", "AEO reporting", or wants a baseline before and after content changes.
license: MIT
---

# AI Citation Tracking: Measure How Often AI Answers Mention Your Brand

Answer engines do not publish a ranking report. Answers change with wording, location, account history, model version and time. A single question asked once tells you very little. This skill builds a small, fixed sample that is asked the same way on a schedule, so changes over time mean something.

## Design the prompt set

Build 20 to 60 prompts from `question-demand-research`. Mix these kinds:

- **Category questions** where the brand should appear: "best accounting app for a small shop".
- **Problem questions** the content answers: "how do I record a refund in my books".
- **Comparison questions:** "A vs B for freelancers".
- **Brand questions:** "what is [brand]", "is [brand] good for X", "[brand] pricing". These check accuracy, not just presence.

Write each prompt as a customer would type it. Freeze the wording. Changing a prompt starts a new series.

## Decide how to sample

- **Engines:** the two to four the audience uses most. Ask the user.
- **Conditions:** logged out or a clean profile where possible, the same country setting, the same device type. Note the conditions in the sheet.
- **Repeats:** ask each prompt at least two or three times per round, because answers vary run to run.
- **Schedule:** every two to four weeks is enough for most sites. Weekly only around a big change.
- **Method:** manual asking is fine for a small set. Third-party tracking tools exist; if the user uses one, check its method and whether automated querying is allowed by the engine's terms. The agent does not run automated queries against a service whose terms forbid it.

## Record the results

```text
Date | Engine | Prompt id | Run | Brand mentioned (y/n) | Site cited as source (y/n) | Cited URL | Position of first mention | Competitors mentioned | Facts wrong (note) | Sentiment (pos/neutral/neg)
2025-06-03 | engine A | P07 | 1 | y | y | /guides/refunds | 2 | B, C | none | neutral
```

Save a copy or screenshot of each answer with the date. Answers cannot be fetched again later.

## Score it

- **Mention rate:** share of runs where the brand is named.
- **Citation rate:** share of runs where a page of the site is linked as a source.
- **Share of citation:** the site's citations divided by all citations to the brand and its named competitors in those runs.
- **Accuracy issues:** count of runs with a wrong fact. These go to `wrong-ai-answer-correction`.
- **Cited pages:** which URLs get cited. Pages that never appear for their target prompts are rewrite candidates.

With a small sample, a change of a few runs is noise. Report the counts next to the percentages, and do not claim a trend from one round.

Worked example with hypothetical numbers: 30 prompts, 3 runs each, on 2 engines gives 180 runs. The brand is named in 45 runs, so the mention rate is 45 / 180 = 25%. A page of the site is linked in 18 runs, so the citation rate is 18 / 180 = 10%. In those runs there were 60 citations to the brand and its named competitors, 18 of them to the site, so the share of citation is 18 / 60 = 30%. If next round the mention rate is 27% (49 of 180), that is 4 more runs, well within normal run-to-run variation. Repeated runs of the same prompt are not independent, so do not treat 180 runs as 180 separate samples when judging a change.

## Link to actions

- A prompt where competitors are cited and the site is not: compare the cited pages with the site's page for the same question. Look at answer placement, freshness, evidence and readability.
- Brand prompts with wrong facts: fix the source pages first, then track again.
- A page that is cited often: protect it. Review it in `content-freshness-review` and avoid changing its URL.

## Traps

- Asking from a logged-in account the brand team uses daily. Personalisation can bias results toward the brand.
- Counting a mention without a link as a citation. Track them separately.
- Changing prompts every round. Keep the core set fixed and add new prompts in a separate group.
- Promising the user a target citation rate. No one controls engine output; set goals around the changes the team makes and watch the direction over several rounds.

## Report

Each round, give the user the mention and citation rates with counts, a comparison to the last round, the three most notable answers (good and bad), any wrong facts, and suggested actions. Keep the raw sheet and saved answers together so the series can be checked later.
