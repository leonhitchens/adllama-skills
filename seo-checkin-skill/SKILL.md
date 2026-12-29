---
name: seo-checkin
description: >
  Use this skill for bi-weekly SEO account check-ins (roughly twice a month). Triggers include: "seo check-in", "seo checkin", "do the seo check-in for", "seo review for", "check seo for", "how are rankings for", "seo performance for [client]", or any request to review organic search performance, ranking movement, or technical SEO health for a client. Uses rank tracking, site audit, Search Console, and GA4 when those sources exist. For Google Ads PPC check-ins use the account-checkin-weekly skill instead.
---

# SEO Bi-Weekly Check-In

The bi-weekly SEO check-in tracks ranking movement, organic traffic trends, technical health, and competitor activity. Unlike PPC which reacts daily, SEO moves in weeks and months. The goal each check-in is to confirm the work done is moving the needle and to identify the next highest-impact action.

**This check-in runs every two weeks, roughly twice a month.**

---

## Data sources

| Need | Preferred | Fallback |
|---|---|---|
| Rankings and domain metrics | Ahrefs Rank Tracker and Site Explorer | Search Console clicks and positions |
| Search Console | Search Console connector or UI | CSV export |
| Organic traffic and conversions | GA4 | GA4 export or a pasted report |
| Technical issues | Ahrefs Site Audit or another crawler | Manual checks of indexation, 404s, and titles |
| Completed work | Your project management tool or task list | Email, call notes, or a pasted list |
| Client baselines | The client's own KPI sheet or last check-in | Last report, or start a new baseline this period |

Do not depend on a shared master tracker or a specific workspace ID. Ask for the client's domain, Search Console property, and GA4 property if they are not already known.

---

## Before Starting: Client Lookup

Look up the client by domain or name. Both formats are valid.

1. Confirm the domain, Search Console property, and GA4 property.
2. Pull the last check-in or KPI baseline so this period has something to compare against.
3. Pull completed tasks for the past two weeks from your project management tool or task list.

If a baseline does not exist, record today's numbers as the new baseline and say so in the report.

---

## The 7 Steps of the SEO Check-In

Run all steps every check-in. Some pull data at the same time. Those are noted.

---

### Step 1: Domain Authority and Overall Organic Health

Get a snapshot of the client's current organic health. Compare to the previous check-in baseline.

If Ahrefs is available, pull Site Explorer metrics and Domain Rating. If it is not, use Search Console clicks, impressions, and average position as the health snapshot.

**Key fields:**

| Field | What It Measures | Direction You Want |
|---|---|---|
| Organic keywords | Total keywords ranking in top 100 | Up |
| Keywords in positions 1-3 | Keywords ranking in positions 1-3 | Up |
| Organic traffic | Estimated monthly organic visitors | Up |
| Organic traffic value | Estimated traffic value | Up |
| Domain Rating | Link-profile strength | Up over time |

Flag any significant drops in organic keywords, organic traffic, or Domain Rating since the last check-in. A sudden drop often signals a Google algorithm update, a technical issue, or a penalty.

---

### Step 2: Rank Tracker and Keyword Position Movement

This is the core of the bi-weekly check-in. Pull position data with a comparison date set to the previous check-in (14 days ago).

If Ahrefs Rank Tracker is available, use it. If it is not, use Search Console queries sorted by clicks and position change.

**Categorize results into four buckets:**

| Bucket | Definition | Action |
|---|---|---|
| Movers Up | Position improved (lower number = higher rank) | Document, connect to work done if applicable |
| Movers Down | Position declined | Investigate cause, prioritize recovery |
| New Rankings | Ranking now, not ranking last period | Note what content or change drove it |
| Lost Rankings | Ranking last period, gone now | Check whether the page dropped out of the top 100 |

**Positions to highlight specifically:**

- Keywords that moved into top 3 (positions 1-3): highest traffic impact
- Keywords in positions 4-10: close to page 1 dominance, worth targeting for quick wins
- Keywords that dropped from top 10 to 11+: these lose significant traffic and need attention

---

### Step 3: Search Console Performance

Pull Search Console for the last 14 days: clicks, impressions, CTR, and average position. Also pull top queries and top pages.

**What to look for:**

| Metric | Flag If |
|---|---|
| Clicks | Down more than 10% vs prior period |
| Impressions | Down significantly (may signal indexing issue) |
| CTR | Below 2% on keywords ranking in positions 1-5 (title tag or meta description may need work) |
| Avg. Position | Rising number = rankings slipping across the board |

Low CTR on high-impression keywords is an immediate action item. The page is visible but not compelling. Update the title tag and meta description.

---

### Step 4: GA4 Organic Traffic and Engagement

Pull GA4 for the 14-day window and isolate organic search.

**Metrics to compare bi-weekly:**

| Metric | What to Watch For |
|---|---|
| Organic sessions | Overall trend up or down |
| Organic users | New vs returning ratio |
| Bounce rate (organic) | Above 70% signals content-intent mismatch |
| Pages per session (organic) | Below 1.5 suggests visitors are not finding what they want |
| Avg. session duration | Sharp drops may signal slow pages or poor UX |
| Conversions from organic | The ultimate measure: is SEO traffic converting? |

Compare organic channel specifically against the previous 14-day period and flag any channel shift (for example, organic declining while direct is rising could signal brand search changing, not content issues).

---

### Step 5: Site Audit and Technical SEO Health

Run a crawl with Ahrefs Site Audit or another crawler. If no crawler is available, check Search Console coverage, a handful of key URLs, and the sitemap.

**Triage issues by importance:**

| Importance | Action |
|---|---|
| Error | Fix immediately. These actively hurt rankings or user experience. |
| Warning | Fix within the current check-in cycle. These suppress performance. |
| Notice | Log and address in a future cycle unless volume is high. |

**Priority issue categories to flag first:**

- **Indexability:** Noindexed pages that should be indexed, pages blocked by robots.txt
- **Links:** Broken internal links (4xx), redirect chains, orphaned pages
- **Content:** Duplicate title tags, missing meta descriptions, duplicate content, thin pages (under 300 words)
- **Usability and Performance:** Slow pages, non-mobile-friendly pages, Core Web Vitals failures
- **Redirects:** Redirect chains, redirect loops

Flag new issues that appeared since the last check-in. New issues mean something changed on the site.

---

### Step 6: Competitor Tracking and AI Search Visibility

**Competitor movement**

If rank tracking includes competitors, compare their positions on shared keywords. If it does not, search the client's main terms and note who is ranking and advertising.

For each competitor movement, ask:

- Did a competitor gain rankings on keywords where the client dropped? If yes, look at what they changed (new content, backlinks, page updates).
- Did a competitor lose rankings the client could now capture? Look for their weakening pages as targets.
- Are there keywords competitors rank for top 5 that the client has no content for at all?

**Gap analysis**

For the top 2-3 competitors, find keywords they rank in positions 1-10 where the client ranks 11+ or not at all. These become blog or landing page recommendations.

| Competitor Action | What It Means | Recommended Response |
|---|---|---|
| Competitor published new blog on X | They are targeting a keyword gap | Write a competing post targeting the same keyword with more depth |
| Competitor gained backlinks to a page | Their authority on that topic increased | Build backlinks to the client's competing page |
| Competitor improved position on a key term | Client may see traffic drop on that term | Update and strengthen the client's page targeting the same term |
| Competitor dropped significantly | Opportunity to capture their traffic | Optimize the client's page for that keyword and consider outreach |

**AI search visibility**

Check whether the client's key pages show up in AI Overviews and AI answers for the main queries. Search the primary keywords and note:

- Whether an AI Overview appears
- Whether the client's page is cited
- Whether a competitor is cited instead
- Whether the page answers the question in a clear, quotable way

If the client is missing from AI answers on queries they already rank for, recommend tightening the page: a direct answer near the top, clear headings, and facts that can be quoted.

---

### Step 7: Work Done and What Comes Next

**Connect work done to ranking changes**

Pull completed tasks for the past two weeks. Connect each major task to the metric it was designed to move:

| Work Completed | Metric to Check |
|---|---|
| Published new blog post | New keyword rankings, impressions |
| Updated existing page | Position movement on target keyword |
| Built backlinks | Domain Rating, rankings for linked page |
| Fixed technical issues from Site Audit | Crawl errors resolved, indexability restored |
| Updated title tags / meta descriptions | CTR improvement in Search Console |
| Added internal links | Traffic to linked pages, ranking improvements |
| Improved page speed | Bounce rate, session duration, Core Web Vitals |

**Identify next actions**

Based on all seven steps, determine the top 3 priorities for the next two weeks. Frame each as a specific action with a measurable expected outcome.

1. **Fix first:** any Error-level site audit issues and any page that dropped significantly in rankings
2. **Optimize second:** pages in positions 4-15 that are close to a ranking jump with a small improvement
3. **Create third:** new content targeting competitor keyword gaps identified in Step 6

---

## Report Structure

The bi-weekly check-in produces a written summary. A `.docx` is optional. Follow the same story-first approach as the monthly PPC report.

**Report sections:**

1. **Summary (2-3 sentences):** what happened this period, one sentence on the overall trend
2. **Work Completed:** tasks with metric connections
3. **Ranking Movement:** top movers up, top movers down, new and lost rankings
4. **Search Console Performance:** clicks, impressions, CTR, average position vs prior period
5. **Organic Traffic (GA4):** sessions, users, engagement, conversions from organic
6. **Technical Health:** new errors or warnings, issues resolved
7. **Competitor Movements and AI visibility:** what competitors did, whether key pages show in AI answers, and what we recommend
8. **Next Two Weeks:** top 3 priority actions with expected outcomes

**Writing guidelines:**

- No em dashes. No AI-isms. Refer to the grammar-writing skill.
- Lead with what moved and why. Do not just list metrics.
- Connect every significant metric change to a cause if possible.
- Frame competitor movements as opportunities, not threats.
- Be specific in next actions. "Optimize the dental implants page for 'affordable dental implants manhattan'" is useful. "Improve SEO content" is not.
- Bi-weekly comparisons always. Never present a number without context.

---

## Bi-Weekly SEO Check-In Checklist

- [ ] Client domain, Search Console property, and GA4 property confirmed
- [ ] Last check-in or KPI baseline reviewed, or a new baseline recorded
- [ ] Completed tasks pulled for the past 14 days
- [ ] Domain or Search Console health compared to last check-in
- [ ] Rank movement pulled with 14-day comparison
- [ ] Top movers up and down identified and categorized
- [ ] Keywords entering or exiting top 10 flagged
- [ ] Search Console performance pulled (clicks, impressions, CTR, avg position)
- [ ] Low CTR keywords on positions 1-5 identified for title/meta update
- [ ] GA4 organic traffic and engagement pulled and compared
- [ ] Organic conversion data reviewed
- [ ] Technical issues reviewed. Errors and new issues flagged.
- [ ] Competitor rank movements reviewed
- [ ] Competitor keyword gaps identified with specific recommendations
- [ ] AI Overview and AI answer visibility checked for the main queries
- [ ] Work done connected to metric changes
- [ ] Top 3 priority actions for next two weeks defined with expected outcomes
- [ ] Report written following the 8-section structure
