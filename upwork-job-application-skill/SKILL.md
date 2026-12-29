---
name: upwork-job-application
description: >
  Use this skill any time the user is deciding whether to apply to an Upwork job, drafting an Upwork proposal or cover letter, vetting an Upwork posting, or handling the client chat after a reply. Triggers include "should I apply to this Upwork job", "write an Upwork proposal", "draft an Upwork cover letter", "is this Upwork job a fit", "bid on this Upwork posting", "reply to this Upwork client", "book the Upwork call", or any pasted Upwork URL or job description. Use this skill even if the user just pastes a job posting without explicit instructions, since the implied request is almost always to screen this and write a proposal. For pre-call research, also use the client-research skill.
---

# Upwork Job Application

Screen the job, write the proposal, then run the chat if the client replies. Draft only. Never send a proposal or a chat message unless the user explicitly says to send.

Personal profiles and worked examples for specific freelancers live in `examples/`. Use those only when the user is that person. For everyone else, fill in the profile below.

---

## Your profile

If this is missing, ask before drafting:

```
Name:
Services you sell:
Services you do not take:
Rate or typical project range:
Proof you can cite (metrics, client types, certs):
Voice notes (greeting, formality, words to avoid):
Who signs the proposal:
```

Do not route work to a named person unless the user asked for that. If two people could bid, ask whose name goes on the proposal.

---

## Inputs you can expect

- A pasted Upwork job description
- An Upwork job URL (fetch it, then proceed)
- A loose description of the job
- A live client thread that needs a reply

If you only have a vague description, ask one tight question to nail down the work type. Do not invent details.

---

## Step 1: Screen the job

Run the job through the wheelhouse filter and the client filter. The full checklist is in `references/job-screening.md`.

**Wheelhouse fit.** The job must be a service the bidder actually delivers. If the post says "no agencies," skip unless the pay is unusually high. Same with "consultation only."

**Client filter.** Prefer payment verified clients with at least a 30% hire rate. Geography is not an automatic no, but flag rate risk.

**Counter-intuitive client read.** Very large spenders with high ratings reply at roughly half the rate of the middle market. The sweet spot is often $1k to $50k lifetime spend with 4.0 to 4.7 star feedback. Note this in the fit verdict if you can see it.

Output a verdict in this exact shape:

```
FIT: yes / no / maybe
BIDDER: [name from the profile, or ask]
WHY: one or two sentences
```

If the verdict is "no," stop and explain. Do not write a cover letter for a job that should be skipped.

Before a first reply or a call, run the client-research skill if you do not already know the person or company.

---

## Step 2: Draft the cover letter

The middle of the bell curve, 100 to 149 words, is the worst performing length in a large proposal dataset. Reply rate is a U-curve. Both tails win.

**Pick a length band on purpose, never in the middle.**

| Band | Word count | When to use |
|---|---|---|
| Short tail | Under 50 words | Default for quick-turnaround jobs. One credible sentence plus an opening question and a CTA. |
| Long tail | 200 to 400+ words | Use when the job wants a real pitch: strategy roles, monthly retainers, "tell us about your approach," requests for deliverables or samples. |

Never land in 100 to 149 words. If a draft comes in at 130, cut to 49 or expand past 200.

**Format rules:**

- Use the greeting in the user's profile. If none is set, use `Howdy,` with the comma.
- No em dashes.
- No "I am a [role] with X years of experience" opener.
- Open with a question that proves you read the post.
- Optional closer: "Any questions you may have?"
- Empathetic tone. Join a conversation. Do not lecture.
- Do not parrot the client's exact post wording back at them.
- Do not use banned phrases from the grammar skill or the cover letter playbook.
- Short to medium sentences. Fragments are fine.
- Sign off with the bidder's name on its own line.

**Short version (under 50 words):**
1. Question opener tied to a specific detail in the post.
2. One sentence of credibility, with one concrete proof point.
3. CTA.

**Long version (200 to 400+ words):**
1. Question opener tied to a specific detail in the post.
2. One short paragraph naming what you read in the brief and the read you have on it.
3. A short plan, 3 to 5 lines, for the first 30 days.
4. One paragraph of credibility with two or three specifics.
5. One paragraph on logistics.
6. Optional closer.
7. Sign off with name.

Read `references/cover-letter-playbook.md` for opener and closer notes. Read `examples/` only when those profiles match the bidder.

---

## Step 3: Suggest clarifying questions

Right after the cover letter, give 1 to 3 short questions the bidder can send. These should reveal scope creep risk, timeline, the decision maker, or what success looks like.

These are for the chat the cover letter is trying to start, not for the cover letter body.

---

## Step 4: Run the client chat

The proposal's only job is to start this conversation. Once the client replies, identify the stage and write for that stage only.

| Stage | Goal | You are done when |
|---|---|---|
| 1. Reply | Prove a human read it, ask the one question that matters most | They answer the question |
| 2. Qualify | Find scope, budget reality, timeline, and the decision maker | You know what "done" means and who signs off |
| 3. Frame | Show the shape of the work and where the risk actually is | They agree on the problem and the task |
| 4. Book | Move to a call, or to a written scope if they prefer async | Something is on the calendar or in writing |
| 5. Close | Price it, set the terms, start | Contract or a clear no |

Do not jump from stage 1 to stage 5. A price quoted before qualification is a guess.

**Reply fast.** Treat "can we talk" as the top of the inbox. A hot lead that waits a day often goes cold.

**Stage 1:** Answer what they asked in the first line. Add one line of the read you have on their situation. Ask the one question that unblocks the most. Keep it to three to six lines.

**Stage 2:** Learn scope, budget reality, timeline, and decision maker. Never ask for all four in one message.

**Stage 3:** Say the thing they have not considered. Ads cannot fix a page that does not convert. Rankings cannot fix a site with no tracking.

**Stage 4, booking:**
- Post the Upwork scheduler, or book the slot yourself.
- Never ask them to send an invite. Never ask for an email to send a calendar invite.
- If they offer windows, book inside one immediately. No counter-proposals.
- A meeting link pasted in chat is not a booking.
- Match the call date to the client's deadline.
- Never book a call before stage 2 is done, unless they sent an offer first.

**Stage 5:** Price after qualification. On rate pushback, re-scope rather than discount. Never offer free audits as a bidding tactic. Small paid audits under five hours are fine.

**If they ask for proof:** Answer in writing. Vertical, what was inherited, what changed, direction of movement over what period. Do not deflect every proof request to a call.

**If they ask about money:** Answer with a number or a range in the thread first. Then offer the call.

**Do not give the product away in writing.** Give the shape, not the substance. If the client could act on the message without hiring anyone, you gave the product away.

**If the client sends the offer first, accept it.** A client skipping to stage 5 is not a mistake to correct.

**After the call:** Leave owning the next step. If a deliverable would move it, build the deliverable rather than offering to.

**Follow-up:** One follow-up, three to four business days later, carrying something useful rather than a nudge. Then stop. Never batch follow-ups. Never send a rate-increase ultimatum to someone who has not signed.

**Ghosting and walk-away:** Walk away warm and short when the budget and deadline cannot both be true, they will not name a decision maker, they want a guaranteed number, or the scope keeps growing before anything is signed.

---

## Chat output format

```
STAGE: <1 reply | 2 qualify | 3 frame | 4 book | 5 close>
WHY: <one line>

CLIENT READ
<three lines max, or "not run">

DRAFT REPLY
<the message, ready to send>

WHY THIS
<one or two lines on what this message is trying to move>

WATCH FOR
<the thing in their next reply that changes the read, if any>
```

---

## Boundaries

- Never send. Draft only, unless the user explicitly says send.
- Never share or request contact details before a contract is signed.
- Never propose moving the conversation off-platform in a way that breaks Upwork's terms.
- Never promise a guaranteed ranking, ROAS, or any guaranteed number.
- Never invent a metric, a client name, or a case study.
- Check the name and the signature before handing back a draft.
- Flag money before the client finds it.
- A pause or stop-work agreement is a billing action. Confirm billing has stopped.

---

## Proposal output format

```
SCREEN
FIT: yes / no / maybe
BIDDER: [name]
WHY: one or two sentences

COVER LETTER (target X words)
[the cover letter]

CLARIFYING QUESTIONS
1. ...
2. ...
3. ...
```

If the verdict is "no," stop after SCREEN.

---

## Reference files

- `references/job-screening.md`: the filter checklist
- `references/cover-letter-playbook.md`: length bands, openers, closers, banned phrases
- `examples/`: personal profiles and worked cover letters. Use only when they match the bidder.
