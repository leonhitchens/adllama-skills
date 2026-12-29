---
name: budget-pacing
description: >
  Use this skill for mid-month and end-of-month Google Ads budget pacing checks. Triggers include: "are we on pace", "budget pacing", "underspending", "overspending", "will we hit the monthly budget", "daily run rate", "mid-month pacing", "end of month spend", or any request to compare month-to-date spend with the expected pace and recommend a safe adjustment. Draft recommendations. Do not change budgets unless the user asks.
---

# Budget Pacing

Compare month-to-date spend with the expected pace, find campaigns that are over or under, and say whether budget, rank, or bidding is the cause.

This skill drafts recommendations. Do not change budgets or bids unless the user asks.

For the full weekly account review, use the account-checkin-weekly skill.

---

## Data sources

| Need | Preferred | Fallback |
|---|---|---|
| Month-to-date spend by campaign | [AdLlama](https://adllama.com) or Google Ads | CSV export or a pasted table |
| Daily budgets and monthly budget | AdLlama or Google Ads | Campaign settings screenshot or pasted list |
| Impression share lost to budget and rank | AdLlama or Google Ads | Campaign report CSV |
| Bid strategy and limited status | AdLlama or Google Ads | Pasted campaign list |

AdLlama is optional. It is useful for pulling spend, budgets, and impression share in one pass.

---

## The math

**Days elapsed** = today's date (or the last complete day if today is partial)
**Days in month** = calendar days in the current month
**Expected spend** = Monthly budget x Days elapsed / Days in month
**Daily run rate** = Month-to-date spend / Days elapsed
**Projected month-end spend** = Daily run rate x Days in month
**Pace %** = Month-to-date spend / Expected spend

Do the same math per campaign when campaign budgets roll up to a monthly target.

Google daily budgets can spend up to 2x on a given day and still aim for the monthly total. Do not treat one high day as overspend by itself. Look at month-to-date.

---

## Flags

| Flag | Rule of thumb | What to check next |
|---|---|---|
| On pace | Within about 10% of expected spend | No budget change |
| Underspend | More than 10% below expected | Impression share, bid strategy, disapprovals, limited status |
| Overspend | More than 10% above expected | Daily budgets, shared budgets, new campaigns, bid strategy |
| End of month risk | Projected spend misses the target by more than 10% with 5 or fewer days left | Whether a catch-up or slowdown is still realistic |

Adjust the 10% band if the client has a tighter or looser target. Say which band you used.

---

## Diagnose underspend before raising bids

| Pattern | Likely cause | Safer move |
|---|---|---|
| Underspending and lost IS (budget) is high | Budget cap | Raise budget if the client approved the monthly number |
| Underspending and lost IS (rank) is high | Rank, Quality Score, or bids | Do not just raise budget. Fix rank or step the bid strategy back. |
| Underspending, impression share healthy | Bid strategy too tight, disapprovals, or low search volume | Check tCPA/tROAS, ads, and search volume |
| One campaign underspending, others on pace | Campaign budget or targeting | Reallocate only with approval |

## Diagnose overspend

| Pattern | Likely cause | Safer move |
|---|---|---|
| Overspending early in the month | Daily budgets too high vs monthly target | Lower daily budgets toward monthly / 30.4 |
| Overspending with weak conversions | Spend is not buying results | Cut waste (search terms, schedule) before cutting the whole budget |
| Shared budget draining one campaign | Shared budget settings | Split or recap the shared budget |

---

## Safe adjustment recommendations

- Recommend a specific daily budget or a specific campaign, not "adjust spend."
- Tie the change to the monthly target and the days left.
- Do not recommend a jump that would blow past the monthly budget in the remaining days.
- If the cause is rank, say so. A budget increase will not fix lost impression share to rank.
- If conversion tracking looks broken, fix tracking before you pace harder.

---

## Output

```
PACING: [account]
Month: [month]
Monthly budget: [amount]
Days elapsed / days in month: [x] / [y]
MTD spend: [amount]
Expected spend: [amount]
Pace: [percent]
Projected month-end: [amount]
Status: on pace / underspend / overspend

CAMPAIGNS
| Campaign | MTD spend | Daily budget | Pace | Lost IS budget | Lost IS rank | Cause | Recommendation |

ACCOUNT NOTE
[2-4 sentences the user can send or keep]
```
