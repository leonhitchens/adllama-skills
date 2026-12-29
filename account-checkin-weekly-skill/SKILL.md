---
name: account-checkin-weekly
description: >
  Use this skill for recurring weekly Google Ads account check-ins. Triggers include: "weekly check-in", "weekly account review", "do the weekly check-in for", "ACE the account", "run ACE", "do ACE", "check in on this account", "weekly optimization", or any request to do a regular ongoing review of a Google Ads account. For a brand new account or one not reviewed in over a year, use the account-checkin-ash skill instead.
---

# Weekly Account Check-In (ACE)

The weekly check-in follows the ACE framework: Account, Competition, Edits and Expansion. The goal is to ACE the account every week. The heart of the account is always search terms and pairing a search term to an ad. Everything in ACE serves that core.

**Return to ASH steps 7 through 10 (Account Organization, Keywords, Campaign Settings, Checklists) once a year to make sure the account foundation is still solid.**

---

## Data sources

| Need | Preferred | Fallback |
|---|---|---|
| Google Ads spend, search terms, keywords, impression share | [AdLlama](https://adllama.com) or a Google Ads connector | CSV export from the Google Ads UI, or a pasted table |
| GA4 | GA4 connector | GA4 export or a pasted report |
| Competitor ads and keywords | Ahrefs, Auction Insights, or a live Google search | Manual search in the client's location |
| Client notes | Your project management tool or call notes | Timeglass, or a pasted transcript. Older calls may be in Fathom. |

AdLlama is optional. It is useful for weekly search term review, negative cleanup, and pacing.

---

## The 10 Metrics to Track Over Time

Every week these metrics should be moving in the right direction. Use these as your north star across every step.

| Metric | Direction You Want |
|---|---|
| Clicks | Up or stable |
| Cost | Stable |
| Conversions | Up |
| Cost per Conversion | Down |
| CTR | Up or stable |
| Conversion Rate | Up or stable |
| Avg. CPC | Down |
| Impr. (Top %) | Up |
| Search Impression Share Lost to Rank | Down |
| Search Impression Share Lost to Budget | Down or stable |

When a week looks odd, compare it against the prior 90 days before you change bids or budgets. One noisy week is not a trend.

---

## The 10 Steps of ACE

### Step 1: Billing, Notifications, Pacing, and Account Overview

**Billing check:**

Pull this month's total spend. Then apply the pacing formula:

**Expected Spend = (Monthly Budget x Today's Date) / Days in Month**

If actual spend is above expected: reduce budgets and bids.
If actual spend is below expected: increase bids only after you know the cause.

**Diagnosing underpacing:** Before increasing bids, check Step 5 (Impression Share) first.
- Underpacing AND losing impression share to budget: the campaign needs a higher budget.
- Underpacing AND losing impression share to rank: this is a Quality Score or bid problem, not a budget problem.
- Underpacing with healthy impression share: check bid strategy stage, disapprovals, and whether the campaign is limited.

Treating the wrong cause wastes time. For a dedicated pacing pass, use the budget-pacing skill.

If the credit card on file is not working, notify the manager and the client immediately and follow up daily until resolved.

**Health items to catch in this step:**
- New disapproved ads
- Limited campaigns
- Paused campaigns that should be live
- Campaigns that stopped spending

**Notifications:**
Review all Google Ads notifications (the bell icon). Act on anything sensible. Dismiss everything else. There should be zero unread notifications when you finish the check-in.

**Account overview graphs:**

Pull 30-day and 90-day trend data. Review these five metric pairs and check that each is moving in the right direction:

| Graph Pair | What to Look For |
|---|---|
| Clicks and Cost | Both stable or rising together, spending evenly |
| Conversions and Cost per Conversion | Conversions up, CPA down |
| CTR and Conversion Rate | Both stable or rising |
| Avg. CPC and Impr. (Top %) | CPC down, Top % up |
| Lost IS (Rank) and Lost IS (Budget) | Both trending down |

---

### Step 2: Recommendations Tab

Review every recommendation in the Google Ads Recommendations tab. Apply ones that make sense. Dismiss everything else via the three-dot menu. The tab refreshes weekly.

**Critical: Check Auto-Apply settings every single week.**

Google silently re-enables auto-apply settings without warning. The navigation location has also moved over time. As of late 2025 it sits just above the regular recommendations section. Check every week regardless of where it has moved.

Only one setting should ever be ON:

- "Remove Conflicting Negative Keywords": this automatically removes negative keywords that are blocking your own ads from showing, which is what you want.

Everything else must be OFF. This includes but is not limited to:
- Upgrade keywords to broad match
- Upgrade Smart Bidding strategy
- Set target CPA or target ROAS automatically
- Add new keywords
- Add responsive search ads
- Expand to Display Network
- Add callouts or sitelinks automatically
- Any audience or asset automation

Google uses auto-apply to optimize its own revenue, not yours. Bid strategy changes, keyword additions, and asset changes applied without review can undo weeks of optimization in a single day.

---

### Step 3: Search Terms

This is the most important step. Do it every single week without exception.

Pull search terms from the past 7 days. Include Microsoft Ads search terms if the client runs that platform too.

For every search term, make one of four decisions. Refer to the search-terms skill for the full decision framework.

| Decision | When |
|---|---|
| Add as exact match keyword | Good search term not yet in the account |
| Add negative keyword | Bad or irrelevant search term |
| Move to correct ad group | Good search term in the wrong ad group |
| Do nothing | Already a keyword or duplicate |

If you find no negative keywords to add from the search terms report, go to the master negatives list and upload additional negatives to the Shared Library. Clients should see negative keyword work happening every week.

Present proposed negatives for approval before any change is applied.

---

### Step 4: Keywords and Negative Keywords

Review all keywords across every ad group and campaign. For each keyword ask:
- Is this the right keyword for the business?
- Is it in the correct match type?
- Is it in the correct ad group?

Pull all active keywords with performance data for the last 30 days.

For negative keywords, ask:
- Could any of these negatives block important search terms?
- Are the negative lists too large to manage?
- Could negatives be grouped or simplified?
- Are they placed at the right level (account, campaign, or ad group)?
- Are there duplicates that can be removed?
- Are any negatives redundant, or in conflict with a keyword you still want to serve?

Bad negative keywords are more dangerous than bad keywords. Triple-check every one. For a dedicated cleanup, use the negative-keyword-cleanup skill.

---

### Step 5: Search Impression Share

Review Impression Share across every campaign for the last 30 days.

**How to interpret the results:**

| Metric | Target | Action if Off Target |
|---|---|---|
| Impr. (Top %) | Close to 100%. Below 90% needs work. | Improve Quality Scores, increase bids |
| Impr. (Abs. Top %) | Below 30% for non-branding campaigns | If too high, CPC is likely inflated |
| Lost IS (Rank) | As low as possible | Review Quality Scores in Step 6 |
| Lost IS (Budget) | Near zero | Reduce bids or request higher budget from client |

---

### Step 5b: Smart Bidding Health Check

After reviewing Impression Share, check the bid strategy on every campaign. A common agency approach is Smart Bidding on all campaigns. Manual CPC and Enhanced CPC are never used.

**The Smart Bidding progression:**

| Stage | Strategy | Status |
|---|---|---|
| 1 | Max Clicks | Starting point for new campaigns. Gets delivery going while Google learns. |
| 2 | Max Conversions | Move here once the campaign spends consistently and conversions are recording. Needs roughly 30 conversions per month to optimize well. |
| 3 | tCPA or tROAS | Move here once Max Conversions is stable with enough data to set a reliable target. tCPA for lead gen, tROAS for ecommerce. |

**Each week, ask these questions per campaign:**

- Is the campaign on the right strategy for where it is in the progression?
- Is a Max Clicks campaign spending well and recording conversions? If yes, consider moving to Max Conversions.
- Is a Max Conversions campaign hitting at least 30 conversions per month? If no, hold here longer before moving to tCPA/tROAS.
- Is a tCPA or tROAS campaign struggling to spend or losing conversion volume? If yes, step back to Max Conversions or Max Clicks and restart the progression.

Flag any campaign showing Manual CPC or Enhanced CPC as misconfigured.

---

### Step 6: Quality Scores

If Step 5 showed significant Lost IS due to rank, go through every keyword's Quality Score.

**What each component tells you and what to do:**

| Component | Below Average Fix |
|---|---|
| Expected CTR | Go to Step 7 and rewrite ads |
| Landing Page Experience | Find a better landing page, optimize the existing one, or propose a new one to the client |
| Ad Relevance | Change match type, add negative keywords, create a more specific ad group, write more relevant ads, or update landing page content to better match the search term |

---

### Step 7: Ads and Ad Assets

**First:** Check that all active ads are eligible. No disapprovals, no broken final URLs, no policy flags.

**Second:** Go through every ad group and evaluate ad performance using the ad-optimization skill. That skill contains the full three-factor framework: Enough Data check, Fair Comparison (position check), and the 2-Click Test. Run every ad through all three before deciding to pause it.

Prioritize ad groups where Expected CTR is Below Average from Step 6. For those ad groups:
- Rewrite the weakest ad using the google-ads-ad-writing skill for RSA standards
- Make sure the search term is matched in Headline 1
- Add more specific unique value propositions in Headlines 2 through 5
- Confirm the CTA is present in at least one description
- Flag ad groups with too few headlines or missing assets

**Ad Rotation note:** Campaigns using Smart Bidding (Max Clicks, Max Conversions, tCPA, tROAS) will have ad rotation automatically forced to "Optimize" by Google regardless of what you set. This is expected behavior. Set ad groups to "Do not optimize: Rotate indefinitely" only when you are running a deliberate A/B test and want equal exposure. For all evergreen ad groups, Optimize is fine since Smart Bidding is handling delivery.

**Third:** Check Account-Level Automated Assets every single week. Navigate to Campaigns > Assets > More > Account-level automated assets. Every toggle must be OFF. Google turns these back on without warning and they directly override your ad copy.

---

### Step 8: Competitor Research

Do competitor research any week where:
- Expected CTR came back Below Average in Step 6
- You are struggling to write better ads
- You want to find new keyword ideas

**How to research:**

If you have Ahrefs, identify the top competitors for the client's domain, then see what keywords competitors rank for and what pages they are bidding on.

If you do not have Ahrefs, use Auction Insights in Google Ads to see who is showing in the same auctions, then Google the main search terms in the client's target location. Look at every ad that shows up. Read the headlines, value propositions, and CTAs. What are competitors saying that you are not? What angles have they found that you can test?

Use what you find to:
- Write better ads with sharper UVPs
- Identify keywords worth adding to the account
- Spot gaps in your current coverage

---

### Step 9: GA4, Conversion Tracking, and Website Check

Every week, confirm both GA4 and the website are functioning correctly.

Pull GA4 for the past 7 days and confirm paid search traffic is showing up and conversion events are firing.

**What to look for in GA4:**
- No abnormal traffic spikes or drops
- Key conversion events are still recording
- Traffic sources look normal

**Conversion tracking check in Google Ads:**

Pull conversion data for the past 7 days. If conversions drop to zero or near zero for a campaign that normally converts, investigate immediately. Do not assume it is a slow period until you have ruled out a tracking break. Check the conversion actions in Google Ads, verify the tag is still firing in GA4, and test the form or phone number manually.

**Day-of-week and hour performance check (do this monthly or when diagnosing spend issues):**

Pull performance by day of week or hour. Look for:
- Days or hours with high spend but zero conversions (consider excluding from the ad schedule)
- Days or hours with strong conversion rates that could benefit from a bid uplift
- Service businesses in particular often waste budget on weekends or after hours when nobody answers the phone

**What to check on the website:**
- No broken pages or 404 errors
- Forms are submitting correctly
- Phone numbers and emails are clickable
- Website formatting is not broken on mobile

If you find an issue with GA4, conversion tracking, or the website, flag it immediately. Do not wait for the next check-in.

---

### Step 10: Deliverables

Every check-in ends with a written deliverable for next week. This is your accountability item.

After going through all nine steps you should have identified at least one thing to improve. Decide what you will work on next week and define exactly how you will measure whether it succeeded.

**Deliverable-to-metric connections:**

| Work Planned | Metric to Measure |
|---|---|
| Ad rewriting | CTR |
| Keyword bid adjustments | Cost per Conversion |
| New landing page | Conversion Rate, Bounce Rate |
| Search term cleanup | CTR, CPA, wasted spend |
| New ad groups | CTR, Ad Relevance |
| Negative keyword expansion | CPA, Conversion Rate |
| Budget reallocation | Impression Share, Conversions |

Write the deliverable down. Set a target. Check it at the start of next week's check-in before doing anything else. If you hit your target, you ACEd it.

---

## ACE Weekly Checklist

Run through this at the end of every check-in before closing the account:

- [ ] Budget pacing checked and the cause of any underpacing named (budget vs rank)
- [ ] Credit card confirmed working
- [ ] New disapprovals, limited campaigns, and paused campaigns that should be live reviewed
- [ ] All notifications reviewed and cleared
- [ ] Account overview graphs reviewed across all 5 metric pairs
- [ ] Odd weeks compared against the prior 90 days
- [ ] Recommendations tab reviewed and irrelevant ones dismissed
- [ ] Auto-apply settings verified (only "Remove Conflicting Negative Keywords" is ON)
- [ ] Search terms reviewed for the past 7 days
- [ ] New exact match keywords added for good search terms
- [ ] Proposed negatives listed for approval before any change
- [ ] Keywords reviewed for match type and placement
- [ ] Negative keywords audited for dangerous blocks, duplicates, and conflicts
- [ ] Impression Share reviewed across all campaigns
- [ ] Bid strategy checked per campaign (Max Clicks, Max Conversions, tCPA, or tROAS. No Manual CPC or Enhanced CPC)
- [ ] Campaigns on tCPA/tROAS confirmed to have 30+ conversions per month
- [ ] Any campaign struggling to spend stepped back to Max Clicks to restart progression
- [ ] Quality Scores reviewed (especially if Lost IS to Rank is high)
- [ ] All ads confirmed eligible with no disapprovals
- [ ] Ad performance evaluated using the 3-factor framework (see ad-optimization skill)
- [ ] Account-Level Automated Assets confirmed all OFF
- [ ] Competitor research done if CTR is Below Average
- [ ] GA4 checked for anomalies and conversion events still recording
- [ ] Conversion tracking verified in Google Ads (no unexplained drop to zero)
- [ ] Website checked for broken pages and form functionality
- [ ] Day-of-week performance reviewed if diagnosing spend issues or on monthly cadence
- [ ] Next week's deliverable written down with a measurable target
