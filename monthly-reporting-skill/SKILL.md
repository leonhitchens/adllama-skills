---
name: monthly-reporting
description: >
  Use this skill whenever the user needs to write, draft, or produce a monthly report for a Google Ads client. Triggers include: "write the monthly report for", "draft the report for", "monthly report for [client]", "write up the results for", "what should I put in the report", "summarize this month's performance", or any request to produce a client-facing performance update. Pull completed work from your project management tool or task list, pull Google Ads and GA4 data, and connect work done to metric improvements to tell a coherent story.
---

# Monthly Reporting

A monthly report shows the client what happened, why it matters, and what comes next. Write every report from the position of the expert. Tell a story. Do not just dump numbers.

The report has two jobs:
1. Show the results of the work done this month
2. Explain what comes next and why

---

## Data sources

| Need | Preferred | Fallback |
|---|---|---|
| Completed work this month | Your project management tool or task list (Basecamp, Asana, Teamwork) | Email, call notes, or a pasted list |
| Google Ads metrics | [AdLlama](https://adllama.com) or a Google Ads connector | CSV export or a pasted table |
| GA4 metrics | GA4 connector | GA4 export or a pasted report |
| Charts and summaries | AdLlama report builder | Spreadsheet charts or a written summary |

AdLlama is optional. Its report builder is useful for charts and summaries when you want the numbers and the narrative in one place.

---

## The 14 Core Metrics

Know these by heart. They are the foundation of every report and every optimization decision.

**Performance metrics:**

| Metric | Definition | Formula |
|---|---|---|
| Clicks | Times someone clicked the ad | Raw count |
| Impressions | Times the ad was displayed | Raw count |
| Impr. (Top) % | % of impressions shown above organic results | Impressions above organic / Total impressions |
| Impr. (Abs. Top) % | % of impressions shown as the very first ad | Abs. top impressions / Total impressions |
| CTR | Click-through rate | Clicks / Impressions x 100% |
| Avg. CPC | Average cost per click | Cost / Clicks |
| Cost | Total spend | Raw count |

**Conversion metrics (most important to clients):**

| Metric | Definition | Priority |
|---|---|---|
| Cost/Conversion (CPA) | Cost divided by conversions | #1 most important |
| Conversions | Form fills, calls, purchases | #2 most important |
| Conversion Rate | Conversions divided by clicks | #3 most important |

**Competitive metrics:**

| Metric | Definition |
|---|---|
| Search Impression Share | Impressions received / Eligible impressions |
| Search Exact Match Impression Share | Exact match impressions received / Eligible exact match impressions |
| Search Lost IS (Rank) | How often ads did not show due to poor Ad Rank |
| Search Lost IS (Budget) | How often ads did not show due to low budget |

**Landing page / engagement metrics (from GA4):**

| Metric | Definition |
|---|---|
| Bounce Rate | % of sessions where users left from the landing page without interacting |
| Pages per Session | Average pages viewed per visit |
| Avg. Session Duration | Total session time / Number of sessions |
| % New Sessions | % of visits from first-time users |

---

## Step 1: Pull Completed Work

Before pulling any data, get the list of work completed this month for the client. This is what the report is built around. Work done connects directly to metric changes.

Use your project management tool or task list. Filter to completed tasks in the reporting month. If there is no tool, ask the user for the list or pull it from call notes.

**Task-to-metric connections:**

| Type of Work Completed | Metric It Should Improve |
|---|---|
| Ad rewriting / new RSAs | CTR, Ad Relevance, Quality Score |
| New landing pages | Conversion Rate, Landing Page Experience, Bounce Rate |
| Negative keyword additions | Cost, Avg. CPC, Conversion Rate (removing wasted spend) |
| Search term review and cleanup | CTR, CPA, Conversion Rate |
| Bid adjustments | Impr. (Top) %, Impr. (Abs. Top) %, Avg. CPC |
| Account restructure / new ad groups | CTR, Ad Relevance, Quality Score |
| Budget reallocation | Cost efficiency, Impression Share |
| Keyword additions | Impressions, Clicks, Conversions |
| Ad extensions / assets added | CTR, Impr. (Top) % |
| Conversion tracking setup or fixes | Conversions, CPA accuracy |

Every major task completed should connect to at least one metric improvement in the report narrative.

---

## Step 2: Pull Google Ads Performance Data

Pull the current month's performance and the prior month for comparison. Also pull the same month last year when the account has that history.

**Campaign-level overview fields:**

- Campaign name
- Clicks, impressions, CTR, average CPC, cost
- Conversions, cost per conversion, conversion rate
- Search impression share, lost IS (rank), lost IS (budget)
- Search top impression share, absolute top impression share

Note: cost and average CPC from the API are often in micros (divide by 1,000,000 for dollars). CSV exports from the UI are usually already in currency.

**Always compare month over month.** Every metric should be shown as: this month vs. last month, with the delta and whether it improved or declined. Add year-over-year when the data exists.

---

## Step 3: Pull GA4 Data for Website Performance

Pull overall site traffic and engagement metrics for the reporting month. Isolate paid search traffic so you can attribute website behavior to Google Ads visitors rather than all traffic sources combined.

Key metrics to pull:
- Sessions
- Users
- Bounce rate
- Pages per session
- Average session duration
- % New sessions
- Key events / conversions from paid search

Compare to the prior month to show trajectory.

---

## Step 4: Write the Report

### Report Structure

Match this format unless the client already has a template:

**1. Summary (2-3 sentences)**
One paragraph that captures the overall story of the month. Did performance improve, hold steady, or decline? What was the most significant thing that happened?

**2. Google Ads metrics with month-over-month change**
Lead with conversions, CPA, and conversion rate. Then clicks, cost, CTR, and impression share. Show this month, last month, and the change.

**3. GA4 metrics**
Paid search sessions, engagement, and conversions. Note any tracking issues.

**4. Campaign breakdown**
Each live campaign: spend, conversions, CPA, and a one-line read.

**5. Work Completed This Month**
List the tasks completed. For each major task, connect it to the metric it was designed to improve.

Example: "This month we rewrote all ads in the Implants campaign with new headlines targeting high-intent search terms. This was designed to improve CTR and Ad Relevance for that campaign."

**6. What We Are Working on Next**
Tell the client what is coming next and why. Be specific.

Example: "Next month we will focus on expanding the Cleaning campaign with 3 new ad groups targeting teeth whitening search terms. We will also review search terms to remove any non-converting traffic that has accumulated over the past 60 days."

---

## Writing Guidelines

These rules apply to every report, every time.

**Tell a story, not a spreadsheet.** Numbers without context mean nothing to most clients. Every metric needs a sentence explaining what it means and whether it is good or bad.

**Lead with what matters to the client.** Clients care about conversions and CPA first. Traffic and clicks second. Lead with conversion results, not impressions.

**Own good results and bad results.** If something improved because of work you did, say so. If something declined, explain why and what you are doing about it. Do not hide behind passive language.

**Be the expert.** The client hired you because they do not understand this. Write like the person who knows what is happening and has a plan. Do not hedge everything.

**Month-over-month always.** Never present metrics in isolation. Every number needs a comparison. A 5% CTR means nothing without knowing if it was 3% or 8% last month.

**No em dashes. No AI-isms.** Write clearly and directly. Avoid filler words and phrases that sound generic or robotic. Refer to the grammar-writing skill for the full list.

---

## Step 5: QA Before Sending

Before the report goes to the client, check it against the source data. Use the monthly-report-qa skill for the full checklist. At minimum:

- [ ] Every number matches the source export
- [ ] Date ranges are the reporting month, not a rolling 30 days unless that was requested
- [ ] Month-over-month percentages are calculated correctly
- [ ] Year-over-year percentages are correct when included
- [ ] Client name is correct on every page
- [ ] PDF has no blank pages, cut-off charts, or broken tables

---

## Metric Benchmarks (General Reference)

Use these as rough guides when explaining to a client whether a number is good or bad. Every industry and account differs, but these are reasonable starting points.

| Metric | Below Average | Average | Strong |
|---|---|---|---|
| CTR (Search) | Below 2% | 2-5% | Above 5% |
| Conversion Rate | Below 2% | 2-5% | Above 5% |
| Search Impression Share | Below 40% | 40-70% | Above 70% |
| Quality Score | 1-4 | 5-7 | 8-10 |
| Bounce Rate | Above 70% | 50-70% | Below 50% |

---

## Quick Tool Reference

| Task | Source | Notes |
|---|---|---|
| Completed tasks | Project management tool or task list | Filter to the reporting month |
| Google Ads metrics | AdLlama, connector, or CSV | Confirm currency, not micros |
| GA4 overview | GA4 connector or export | Same date range as Ads |
| Charts | AdLlama report builder or a spreadsheet | Optional |
