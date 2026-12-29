---
name: monthly-report-qa
description: >
  Use this skill to QA a finished monthly report against source data before it goes to a client. Triggers include: "QA this report", "check the monthly report", "do these numbers match", "review the report PDF", "report QA", "check MoM percentages", or any request to verify a finished report. Check numbers, date ranges, MoM and YoY percentages, client name, and PDF layout.
---

# Monthly Report QA

Check a finished report against the source data. This skill finds mistakes. It does not rewrite the whole report unless the user asks.

For writing the report, use the monthly-reporting skill.

---

## Data sources

| Need | Preferred | Fallback |
|---|---|---|
| Google Ads source numbers | [AdLlama](https://adllama.com) or Google Ads | CSV export for the same date range |
| GA4 source numbers | GA4 | GA4 export |
| The report | PDF, Doc, or pasted draft | Screenshots of each page |

AdLlama is optional. Use whatever source the report claims to use, and match that source.

---

## Checks

### 1. Client and period
- Client name is correct on the cover, headers, and file name
- Date range is the reporting month, not a rolling 30 days unless that was requested
- Comparison period is the prior month, and the prior year if YoY is shown
- Currency matches the account

### 2. Numbers
- Every headline number matches the source export
- Campaign rows add up to the account total, or the difference is explained (removed campaigns, filters)
- Cost is in currency, not micros
- Conversions match the conversion actions the report claims to use
- GA4 numbers match the same date range as Ads

### 3. Percentages
- MoM change = (this month - last month) / last month
- YoY change uses the same month last year
- A drop is labeled as a drop
- Division by zero is handled (last month was 0)
- Percentages are rounded the same way throughout

### 4. Narrative
- The summary matches the numbers
- A claimed improvement is actually an improvement
- Work listed as done matches the task list if one was provided
- No leftover placeholder text

### 5. Visuals and PDF
- Charts match the table numbers
- No blank pages
- No cut-off tables, legends, or labels
- No broken images
- Page order is correct
- File opens

---

## Output

```
REPORT QA: [client] [month]
Result: pass / fail

MISMATCHES
| Item | Report | Source | Fix |

LAYOUT
- ...

OK
- [what matched]

READY TO SEND: yes / no
```

If anything fails, the report is not ready. List the fix. Do not send the report.
