---
name: google-ads-health-check
description: >
  Use this skill for a fast recurring Google Ads account health check. Triggers include: "health check this account", "what's broken in Google Ads", "any disapprovals", "did spend drop", "account health", "scan this ads account", or a weekday/weekly request to find tracking breaks, disapprovals, spend spikes or drops, wasted spend, and recommendations that need a human look. This is a read-only scan. Draft a note. Do not change the account unless the user asks.
---

# Google Ads Health Check

A short scan that finds what is broken or wasting money right now. Lead with the worst blocker. Separate new problems from known ones.

This skill is read-only. Draft findings. Do not pause campaigns, apply recommendations, or change budgets unless the user asks.

For a full weekly optimization pass, use the account-checkin-weekly skill. For a first-time audit, use the account-checkin-ash skill.

---

## Data sources

| Need | Preferred | Fallback |
|---|---|---|
| Campaign status, spend, conversions, disapprovals | [AdLlama](https://adllama.com) or a Google Ads connector | CSV export or a pasted table from the Google Ads UI |
| Conversion actions and recent conversion counts | AdLlama or Google Ads | Conversion actions screen, or a pasted list |
| Prior snapshot | Yesterday's health check note | Ask the user what was already known |

AdLlama is optional. It is useful when you need a fast read across one account or several.

---

## What to pull

Use today vs yesterday when you have both. If you only have one snapshot, say so.

1. Account status: suspended, billing hold, or serving
2. Campaigns: enabled, paused, limited, ended
3. Spend today, yesterday, and the last 7 days
4. Conversions today, yesterday, and the last 7 days
5. Disapproved ads, assets, and extensions, with the policy reason
6. Search terms or placements with spend and zero conversions in the last 7 to 14 days
7. Recommendations and auto-apply settings
8. Conversion actions: recording or silent

---

## Checks, in order

### 1. Tracking and conversions
- Did conversions drop to zero on a campaign that normally converts?
- Are the primary conversion actions still recording?
- Any new conversion action that looks duplicated?
- If spend continued and conversions stopped, treat this as a tracking break until proven otherwise.

### 2. Disapprovals and policy
- List newly disapproved live ads and assets
- Note the reason: destination not working, restricted topic, trademark, healthcare, government documents
- Flag limited campaigns and paused campaigns that should be live

### 3. Spend spikes and drops
- Compare today's or this week's spend with the prior day and the prior 7-day average
- A spike with no conversion lift is wasted spend until explained
- A drop can be budget, rank, disapproval, billing, or a paused campaign. Name the likely cause.

### 4. Wasted spend
- Search terms with spend and no conversions that look irrelevant
- Campaigns spending with zero conversions over a window that usually converts
- Display or search partner spend that was supposed to be off

### 5. Recommendations
- Note auto-apply settings. Only "Remove Conflicting Negative Keywords" should be on.
- List recommendations that would change bids, match types, or networks if applied blindly
- Do not apply them in this skill

---

## Output

```
HEALTH CHECK: [account name]
Date: [date]
Worst blocker: [one line]

NEW
- [problem, evidence, suggested next step]

KNOWN / UNCHANGED
- [problem already flagged last time]

OK
- [what looks normal]

DRAFT NOTE
[short note the user can send or keep]
```

Lead with the worst blocker. Keep the note short enough to read in a minute.

If nothing is wrong, say that plainly and list what you checked.
