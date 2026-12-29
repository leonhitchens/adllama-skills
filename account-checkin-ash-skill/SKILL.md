---
name: account-checkin-ash
description: >
  Use this skill when onboarding a new Google Ads client or performing a thorough top-to-bottom account review. Triggers include: "initial account check-in", "perform ash", "run ash", "do ash", "onboard this account", "new client setup", "audit this account from scratch", "first time reviewing this account", "full account audit", or any situation where a new account is being taken over or has not been reviewed in a long time (roughly a year or more). For recurring weekly check-ins use the account-checkin-weekly skill instead.
---

# Initial Account Check-In (ASH)

The initial check-in follows the ASH framework: Account Settings and History. The goal is to understand what existed before and build something solid from it.

**After completing ASH, the account is yours to manage. You are responsible for its success or failure.**

---

## Data sources

Use whatever tools you already have. Every step has a fallback.

| Need | Preferred | Fallback |
|---|---|---|
| Google Ads history, settings, keywords, ads | [AdLlama](https://adllama.com) or a Google Ads connector | CSV export from the Google Ads UI, or a pasted table |
| GA4 traffic and conversions | GA4 connector | GA4 export or a pasted report |
| Search Console | Search Console connector | CSV export |
| Client notes, proposals, past reports | Your project management tool (Basecamp, Asana, Teamwork) or the client's notes | Email, Drive, or a pasted summary |
| Client goals from calls | Timeglass recordings and notes | Transcript paste. Older calls may be in Fathom. |
| Site and SEO checks | PageSpeed Insights, a crawler, or Ahrefs | Manual page review |

AdLlama is optional. It is useful here for pulling account history, conversion setup, and search terms without a stack of CSV files.

---

## The 5 Things You Must Know Intimately

Before you touch anything in the account, you are trying to learn these five things about the client:

1. **Why** - Why are they paying for Google Ads? What is the business goal?
2. **Message** - What is the client trying to communicate to users?
3. **Measurements** - What does success look like? What conversions matter?
4. **Users** - Who are their customers? What are they searching for?
5. **Budget** - What is the monthly spend? How is it allocated?

Every step in ASH is feeding toward understanding these five things.

---

## The 10 Steps of ASH

### Step 1: Documentation and Change History

**What to do:**
Find the client's project in your project management tool, or gather the client's notes, proposals, and past monthly reports from email or Drive. If you have Timeglass, pull recent call notes for stated goals. Older recordings may be in Fathom.

Then review Google Ads Change History for the last 90 days. Change History shows every modification made to the account: who did it, when, where, and what changed. This is the account's story. Read it carefully.

**What you are looking for:**
- Why the client signed up and what their original goals were
- What strategies were tried previously and how they performed
- Any red flags in recent changes (budget cuts, paused campaigns, conversion tracking issues)
- The client's monthly budget

Write down every question you have after this step. You will answer them in Steps 4 and 5.

---

### Step 2: The Client's Website

**What to do:**
Go to every page of the client's website. Know every product, service, and location they offer. This directly informs which landing pages you send users to for each ad group.

Check:
- Page speed using Google PageSpeed Insights
- On-page SEO using a browser plugin or a crawler
- Whether all necessary landing pages exist for the campaigns you plan to run
- Whether contact forms, phone numbers, and emails work correctly
- Whether there are clear calls to action on each page
- Whether each landing page returns a normal load (HTTP 200) and the form or call tracking actually fires

**If the website has problems, you are responsible for flagging them.** Common issues and what to do:

| Problem | Action |
|---|---|
| Poor design | Show examples of better sites or provide your own mockup |
| Slow load speed | Use PageSpeed Insights to identify fixes and share with the client |
| Weak SEO / thin content | Tell the client which keywords each page should be targeting |
| Missing landing pages | Tell the client exactly which pages need to be created before campaigns launch |
| Weak CTAs | Tell the client what calls to action you want and where to place them |
| Broken destination | Flag it before spend continues. Google will disapprove ads for DESTINATION_NOT_WORKING. |

You are responsible for the success of the landing pages unless the client refuses to act on your recommendations. Document every recommendation you make.

---

### Step 3: Google Analytics and Tracking

**What to do:**
Pull site traffic data from GA4 for a 90-day window. Look at traffic by channel: paid search vs. organic vs. direct.

**What to verify:**
- Demographics and data collection are enabled
- The right conversion events are created (phone calls, form fills, purchases, downloads, subscriptions)
- GA4 is linked to Google Ads
- Conversion data is flowing correctly
- Google Tag Manager tags fire on the pages that matter
- Consent Mode is set if the site uses a consent banner
- Duplicate conversion tags are not counting the same lead twice

Conversions and cost-per-conversion are the only two metrics that matter to business owners. If conversions are not set up correctly, every optimization decision after this will be based on bad data. Do not skip this step. For a deeper tracking review, use the ga4-gtm-audit skill.

---

### Step 4 and 5: Talk to the Account Manager, Project Manager, and Previous Specialist

**What to do:**
Speak with the account manager and project manager about the client's objectives and account history. If accessible, speak with the previous account specialist. Call notes from Timeglass, or older notes from Fathom, can fill gaps when a live conversation is not possible.

Ask every question you need to manage the account well. Do not assume someone will volunteer information. It is your job to get what you need.

Bring the questions you wrote down in Step 1. Cover:
- What were the client's original goals?
- What has worked and what has not?
- Are there any client sensitivities or things to avoid?
- What is the client expecting in terms of deliverables?
- Are there any pending changes to the website, products, or services?

Quality people value their time. Be prepared, be thorough, and do not ask the same question twice.

---

### Step 6: Link All Accounts and Confirm Conversions

**What to verify in Google Ads Data Manager:**
- Google Analytics is linked
- Google Search Console is linked
- Google Merchant Center is linked (if running Shopping campaigns)
- YouTube is linked (if running video ads)

**Conversion setup checklist:**
- All conversion goals from Analytics are imported into Google Ads
- A "Call from Ads" conversion exists with these exact settings:
  - Conversion name: "Call from Ads" (capital A)
  - Count: One
  - Call length: 30 seconds
  - Attribution model: Position-based
- The Call from Ads conversion is connected to the call extension (not the default Google-created one)
- No duplicate conversion actions are counting the same event twice

You need two sets of conversions active: everything from Analytics, and Call from Ads. What gets measured gets managed.

---

### Step 7: Account Organization

Review or build the account structure using the noun/adjective framework. Campaigns are nouns (main services or products). Ad groups are adjectives (specific ways users search for those services).

Refer to the account-organization skill for the full framework including priority-based negative keyword setup.

A well-organized account saves time on every future check-in and makes bid adjustments far more effective.

---

### Step 8: Keywords and Negative Keywords

Review all keywords across every ad group, campaign, and the shared negative keyword library.

For each keyword ask:
- Is this the right keyword for the business?
- Is it in the correct match type?
- Is it in the correct ad group?

For negative keywords, ask these questions before accepting any existing list:
- Could any of these negatives block important search terms?
- Are the negative keyword lists too large to manage effectively?
- Could negatives be grouped or simplified?
- Are negatives placed at the right level (account, campaign, or ad group)?
- Are there duplicates that can be removed?
- Do any negatives conflict with keywords you still want to serve?

Bad negative keywords are more dangerous than bad keywords. A negative added for one bad search term can silently block dozens of good ones. Triple-check every negative.

---

### Step 9: Campaign Settings, Disapprovals, and Policy

Go through every campaign and verify these settings:

| Setting | Correct Value |
|---|---|
| Network | Search only OR Display only, never both |
| Campaign goal | None selected |
| Search partners | Disabled (unless budget is hard to spend) |
| Display expansion | Disabled |
| Bid strategy | Smart Bidding: Max Clicks to start, move to Max Conversions, then tCPA or tROAS (see smart bidding progression below) |
| Ad rotation | "Do not optimize" to control ad testing manually. Google defaults to "Optimize". Change this so all ads get served and you can apply the ad optimization framework properly. Note: only two options exist as of 2025: "Optimize" and "Do not optimize." |
| Bid strategy | Smart Bidding (see progression below). Never Manual CPC or Enhanced CPC. |
| Location options (targeted) | People in your targeted locations |
| Location options (excluded) | People in your excluded locations |
| Automatically created assets | Off |
| Language | Correct language(s) for the client's market |

**Disapprovals and policy:**
- List every disapproved ad, asset, and extension
- Note the policy reason (destination not working, restricted topic, trademark, healthcare, government documents)
- Confirm limited campaigns and paused campaigns that should be live
- Do not rewrite restricted-topic ads until you know the policy that blocked them

---

### Smart Bidding Progression

A common agency approach is Smart Bidding on all campaigns. Never set a campaign to Manual CPC or Enhanced CPC. The progression for a new campaign is:

| Stage | Strategy | When to Move |
|---|---|---|
| 1 | Max Clicks | Start here. Gets impressions and clicks flowing while Google learns the account. Move once the campaign is spending consistently. |
| 2 | Max Conversions | Move here once the campaign is spending and conversions are being recorded. Google needs roughly 30 conversions per month to optimize well. |
| 3 | tCPA or tROAS | Move here once Max Conversions is stable and you have enough conversion data to set a reliable target. tCPA for lead gen, tROAS for ecommerce. |

**If spend drops or delivery struggles at any stage:** Move back to Max Clicks and start the progression over. Do not try to push a struggling tCPA or tROAS campaign without enough conversion data. It will starve the campaign of impressions and waste time.

When reviewing a new account during ASH, check every campaign's current bid strategy and flag any that are misconfigured or stuck in the wrong stage.

Note: Enhanced CPC (eCPC) was deprecated by Google in March 2025. Any campaigns still showing eCPC have been automatically converted to Manual CPC. Flag these and move them to the appropriate Smart Bidding strategy immediately.

---

### Step 10: Account, Campaign, and Ad Group Checklists

Run through each checklist before signing off on the initial check-in.

**Account Checklist**

Conversions:
- [ ] Appropriate conversions created and imported to Google Ads
- [ ] Conversions are being tracked and recording data
- [ ] All conversion actions set to count "One"
- [ ] "Call from Ads" conversion exists and is connected to call extension
- [ ] No duplicate conversion tags counting the same event twice
- [ ] GTM tags and Consent Mode checked where they apply

Negative Keywords:
- [ ] Negative keyword lists exist
- [ ] Generic negative lists are added (irrelevant industries, job seekers, etc.)
- [ ] Negative keyword lists are applied to all appropriate campaigns
- [ ] No negatives are blocking converting search terms

Linked Accounts:
- [ ] Google Analytics linked
- [ ] Google Search Console linked
- [ ] Google Merchant Center linked (if applicable)
- [ ] YouTube linked (if applicable)

Policy:
- [ ] Disapproved ads and assets listed with the policy reason
- [ ] Limited or paused campaigns that should be live are flagged

**Campaign Checklist**

Budget:
- [ ] All campaign budgets are set
- [ ] Total daily budgets equal the desired daily spend
- [ ] Monthly budget math checks out (daily budget x 30.4 = monthly)

Conversions:
- [ ] Campaign has conversions assigned
- [ ] Conversions match the campaign's goals
- [ ] Conversion tracking is active

Locations:
- [ ] Correct locations are targeted
- [ ] Unwanted locations are excluded
- [ ] Location targeting options set correctly (people in, not interested in)

Bid Strategy:
- [ ] Smart Bidding strategy is set correctly for the campaign stage (Max Clicks, Max Conversions, tCPA, or tROAS)
- [ ] No automated bidding unless intentional and appropriate

Ad Settings:
- [ ] Ad rotation set to "Do not optimize" on all ad groups being actively tested
- [ ] Ad schedule set to desired times
- [ ] Automatically created assets turned off

Network:
- [ ] Search Partners disabled
- [ ] Display Expansion disabled

**Ad Group Checklist**

Ads:
- [ ] All ads are eligible and running
- [ ] No typos in headlines or descriptions
- [ ] All ads in the same ad group share the same landing page
- [ ] Ads are going to the correct landing pages
- [ ] Each RSA has a full set of headlines and descriptions, or the gap is flagged

Landing Pages:
- [ ] Conversions tracking correctly on each landing page
- [ ] Forms are working
- [ ] Phone numbers and emails are clickable
- [ ] Landing pages load (no DESTINATION_NOT_WORKING)

Keywords:
- [ ] Keywords are relevant to the ad group theme
- [ ] All keywords are approved and eligible
- [ ] No broad match keywords (pause any that exist)
- [ ] Keyword bids are set at reasonable levels

---

## Summary: What You Should Know After ASH

Once all 10 steps are complete, you should be able to answer all of the following without looking anything up:

- Why is this client running Google Ads?
- What does the client consider a conversion?
- What is the monthly budget and how is it split across campaigns?
- Who are the client's customers and what are they searching for?
- What has been tried before and what were the results?
- Is conversion tracking set up correctly?
- Is the account organized in a way that supports optimization?
- Are all campaign settings aligned with the client's goals?
- Are there live disapprovals or tracking breaks that block results?

If you cannot answer all of these, go back and complete the steps you skipped.
