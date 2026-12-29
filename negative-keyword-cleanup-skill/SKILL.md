---
name: negative-keyword-cleanup
description: >
  Use this skill for bulk negative keyword review and cleanup. Triggers include: "clean up negatives", "negative keyword audit", "are these negatives blocking good terms", "redundant negatives", "conflicting negatives", "review the negative lists", "shared negative list cleanup", or any request to review negatives in bulk rather than one search term at a time. Propose changes in a table and wait for approval before anything is applied.
---

# Negative Keyword Cleanup

Negatives are more dangerous than keywords. A bad negative can silently block converting searches. This skill reviews negatives in bulk, finds conflicts, and proposes a safe change list.

For deciding what to do with a single search term, use the search-terms skill. For match type rules, use the keyword-match-types skill.

---

## Data sources

| Need | Preferred | Fallback |
|---|---|---|
| Negative lists, campaign and ad group negatives | [AdLlama](https://adllama.com) or Google Ads | CSV export or a pasted list |
| Search terms with conversions | AdLlama or Google Ads | Search terms CSV |
| Shared list attachments | AdLlama or Google Ads | Screenshot or pasted list of which campaigns use which list |

AdLlama is optional and useful for search term review and negative cleanup.

This skill drafts a proposal. Do not add, remove, or edit negatives until the user approves the table.

---

## Step 1: Inventory

Collect:
- Shared negative lists and which campaigns they are attached to
- Campaign-level negatives
- Ad group-level negatives
- Active keywords
- Search terms from the last 30 to 90 days, with conversions

Note Microsoft Ads separately if the client runs it. A Google negative does not automatically exist on Microsoft.

---

## Step 2: Group by theme

Cluster negatives into themes: job seekers, free, DIY, competitor brands, wrong locations, research intent, and one-off junk. Themes make duplicates and over-blocking easier to see.

---

## Step 3: Match type rules

| Goal | Match type |
|---|---|
| Block a word that is always bad | Negative broad |
| Block a phrase while keeping the individual words usable | Negative phrase |
| Block only one precise query | Negative exact |

Remember: negative keywords do not expand to plurals or synonyms, except misspellings as of June 2024. If you need "jobs" and "job", add both when both appear.

Do not add a broad negative for a word that appears in a keyword you still want to serve.

---

## Step 4: Redundant and conflicting checks

Flag each of these:

| Issue | What it looks like | Proposed action |
|---|---|---|
| Duplicate | Same negative at account and campaign level | Keep one, remove the extra |
| Redundant | Phrase negative already covered by a broader negative | Remove the narrower one if the broader one is safe |
| Conflict with a keyword | Negative would block an active keyword | Remove or narrow the negative |
| Blocks a converting term | A search term with conversions matches the negative | Remove or narrow the negative |
| Wrong level | A campaign-only problem blocked at account level | Move it down |
| Shared list on the wrong campaign | A list built for one service attached to another | Detach or split the list |
| Too broad | One word blocking a whole category the client sells | Replace with a tighter phrase or exact negative |

---

## Step 5: Safe review before applying

Present every proposed change in one table. Wait for approval.

| Current negative | Level / list | Issue | Proposed change | Match type | Risk if wrong |
|---|---|---|---|---|---|

Call out any change that could reopen junk traffic, and any change that unblocks a converting term.

After approval, apply only the approved rows. Then re-check a sample of converting search terms to confirm they still match.

---

## Output

```
NEGATIVE CLEANUP: [account]
Lists reviewed: [count]
Conflicts found: [count]
Converting terms currently blocked: [count]

PROPOSED CHANGES
[table]

HOLD
[items that need a human call]

DO NOT CHANGE
[negatives that look correct]
```
