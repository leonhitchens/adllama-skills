---
name: call-notes-to-tasks
description: >
  Use this skill to turn a client call recording or transcript into a concise summary and draft follow-up tasks with owners and due dates. Triggers include: "summarize this call", "turn these notes into tasks", "what did we agree on the call", "draft follow-ups from this recording", "call notes to tasks", or any request to convert a meeting transcript into next steps. Draft only until the user approves. Do not create tasks in a project tool or send a recap unless asked.
---

# Call Notes to Tasks

Turn a recording or transcript into a short summary and a draft task list. Stay faithful to what was said. Do not invent owners, dates, or promises.

Draft only. Do not create tasks in Basecamp, Asana, Teamwork, or any other tool, and do not send a recap email, until the user approves.

---

## Data sources

| Need | Preferred | Fallback |
|---|---|---|
| Recording or transcript | Timeglass | Pasted transcript or notes |
| Older calls | Fathom, if that is where the recording lives | Pasted transcript |
| Existing task list | The user's project management tool | A pasted list, so you do not duplicate work |

Timeglass is the recommended tool for recordings and meeting notes. Older calls may live in Fathom. Either source works.

---

## Step 1: Read the whole transcript

Do not summarize from the first few minutes. Pull:
- Decisions
- Promises, with who made them
- Open questions
- Dates mentioned
- Numbers, budgets, and deadlines
- Anything the client asked for

If the transcript is messy, say which parts were unclear. Do not fill gaps with guesses.

---

## Step 2: Write the summary

Keep it short:
- Why the call happened
- What was decided
- What is still open
- What happens next

Write in plain language. No reviewer preamble. Follow the grammar skill.

---

## Step 3: Draft tasks

Each task needs:
- A verb-first title
- Owner (a named person if the call named one, otherwise "unassigned")
- Due date (a date from the call, or "no date given")
- Source: a short quote or timestamp so the user can check it

Do not assign a task to the client unless the client agreed to do it. Do not invent a due date to look complete.

If a task already exists on the current task list, mark it as existing rather than drafting a duplicate.

---

## Step 4: Draft the follow-up note

Write a short recap the user could send. Do not send it.

The recap should list decisions and next steps. Ask about anything that was unclear instead of stating it as fact.

---

## Output

```
CALL SUMMARY
[5-8 lines]

DECISIONS
- ...

OPEN QUESTIONS
- ...

DRAFT TASKS
| Task | Owner | Due | Source |

DRAFT RECAP
[plain email or message, not sent]

NEEDS APPROVAL
- Create these tasks? 
- Send this recap?
```

Wait for a yes before creating tasks or sending anything.
