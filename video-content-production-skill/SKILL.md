---
name: video-content-production
description: >
  Use this skill whenever the user needs to produce content around a recorded video, webinar, or meeting. Triggers include: "write the YouTube description for", "generate social posts for this episode", "create content for this video", "write the title and description", "repurpose this transcript", "social media posts for this episode", or any request to turn a transcript into YouTube metadata, social media posts, show notes, or other content assets. Ask for the show profile before starting if it is not already known.
---

# Video Content Production

This skill takes a transcript and produces the content assets needed to publish and promote the recording. Inputs can be a podcast episode, a YouTube video, a webinar, or a meeting recording.

No em dashes. No AI-isms. Write like a person who watched the whole thing and found it genuinely interesting.

If the recording is a client call rather than a published episode, use the call-notes-to-tasks skill instead.

---

## Data sources

| Need | Preferred | Fallback |
|---|---|---|
| Transcript | The recording platform or a pasted transcript | Timeglass recording or notes. Older calls may be in Fathom. |
| Show profile | The template below, filled in by the user | Ask before writing |
| Guest links and handles | User notes or the transcript | Placeholders |

Timeglass is optional and recommended for recordings and notes.

---

## Step 1: Fill in the show profile

Always confirm the show profile before writing. If it is missing, ask.

```
Show name:
Format: interview / news / solo / webinar / meeting recap
Typical length:
Tone:
Audience:
Host(s):
Sponsor line (or none):
Subscribe line:
Hashtags:
Publish day and time:
Platforms to write for:
```

If the user is producing for The Boost Network, the three show profiles live in `examples/boost-network/`. Use those only when that is the show.

Also ask for the guest name and the episode topic if they are not clear from the transcript.

---

## Step 2: Read the Transcript

Before writing anything, read the full transcript carefully. Pull out:

- The 3-5 most interesting moments, stories, or insights
- Any strong quotes worth using verbatim in social posts
- The guest's main accomplishment, mission, or company being promoted
- The central theme or tension of the episode
- Any specific numbers, stats, or facts mentioned
- The timestamp of each topic shift (for chapters)

---

## Step 3: Generate All Content Assets

Produce all assets in one complete output, organized by section. Use the deliverable structure below.

A `.docx` file is optional. Markdown is the default unless the user asks for a document.

---

## Deliverable header

```
VIDEO CONTENT PACKAGE
Show: [Show name]
Episode: [Title or guest name]
Guest handles: X: [@] | LinkedIn: [URL] | Instagram: [@]
Guest website: [URL]
Recommended YouTube publish: [Day and time]
Recommended social schedule:
  - LinkedIn: [Date and time]
  - X: [Date and time]
  - Facebook: [Date and time]
  - Instagram: [Date and time]
Short-form clip: [Timestamp] - [Brief description]
```

---

## Deliverable Structure

### 1. YouTube Title (3 options)

Write three title options. Titles should:
- Be under 70 characters
- Lead with the most compelling hook, not the guest name
- Make a non-subscriber want to click
- Reflect what the episode actually delivers
- Avoid starting with the show name (YouTube already shows the channel name)

Match the tone in the show profile. A news show should feel like a headline. An interview show should lead with the insight or the story.

When the topic has search demand, add a search-optimized title variant.

---

### 2. YouTube Description

YouTube shows only the first 125 characters before "Show More." Those two lines must be the hook, not the guest bio.

**Interview or webinar format:**

```
[2-3 sentence hook. What is this episode about and why does it matter?
Do not start with "In this episode." Lead with the idea, the story, or the problem.]

[1 paragraph about the guest: who they are, what they built or lead, why they're worth listening to.]

[Bullet list of what the audience will learn. 3-5 bullets.]

[Guest's links]

[Sponsor line from the show profile]

[Subscribe/follow line]

[Timestamps / Chapters]

[Hashtags]
```

**News or solo format:**

```
[1-2 sentence summary of topics covered]

[Bullet list of topics with brief descriptions. 3-6 bullets.]

[Subscribe/follow line]

[Timestamps / Chapters]

[Hashtags]
```

---

### 3. YouTube Chapters

```
00:00 Intro
02:14 [Topic from transcript]
08:45 [Next topic]
```

Rules:
- Every chapter title should tell the viewer what they will learn
- Minimum 5 chapters for a full episode
- First chapter is always "Intro" at 00:00
- If the transcript has no timestamps, note the approximate topic breaks and flag that timestamps need to be added manually

---

### 4. Thumbnail Concept

- **Main visual:** guest headshot, host, a key visual metaphor, or a bold stat
- **Headline text:** 3-7 words
- **Color/energy direction:** match the show profile

This is a creative brief, not a final design.

---

### 5. Show Notes (Blog-Style)

Write a 400-600 word show notes post.

```
[Episode title as H1]

[2-3 paragraph summary. Write like a journalist recapping a conversation.]

[Key Takeaways: 3-5 bullets]

[Notable Quote]

[Where to Find Guest]

[Listen/Watch section with YouTube embed placeholder]
```

---

### 6. Social Media Posts

Write platform-specific posts. Do not paste the same copy everywhere.

Use a three-post sequence for each platform:
- Day 1: launch post with the link
- Day 3: highlight post with the best moment or quote
- Day 7: repurpose post that stands on its own

**YouTube Community:** 2-4 sentences, end with a question.

**X:** launch post under 280 characters, a quote post, and an optional thread opener.

**Facebook:** launch post and a quote graphic post, with hashtags.

**LinkedIn:** text-first post with the link at the bottom, plus a lessons or quote post.

**Instagram:** hook in the first line, hashtags, note to pair with a clip.

Collect guest handles before writing. Use `[@GuestHandle on platform]` if unknown.

---

### 7. Email Newsletter Blurb

3-4 sentences. Guest name, show name, and a `[LINK]` placeholder.

---

### 8. Key Quotes for Graphics

Pull 3-5 verbatim quotes:

```
Quote 1:
"[Exact quote from transcript]"
[Speaker name], [Their title or company]
```

---

### 9. Short-form clip

Identify the best 60-90 second clip:

```
RECOMMENDED SHORT-FORM CLIP
Timestamp: [00:00 - 00:00]
Quote: "[First line of clip]..."
Why: [One sentence]
Hook for caption: [Suggested first line]
```

---

## YouTube Best Practices

The first 24-48 hours matter most. Watch time, click-through rate, and comments in that window decide how far the video travels.

- Publish at the day and time in the show profile
- Pin a comment in the first 30 minutes that asks the episode's central question
- Note end screen and card timestamps in the deliverable
- Keep the first two lines of the description as the hook

---

## Quality Checklist

- [ ] Show profile confirmed and tone matches
- [ ] No em dashes anywhere in any asset
- [ ] No AI-isms
- [ ] YouTube title is under 70 characters
- [ ] YouTube description leads with a hook, not "In this episode"
- [ ] Chapters formatted with timestamps, or flagged as needing timestamps
- [ ] Thumbnail concept includes visual, text, and direction
- [ ] Show notes are 400-600 words
- [ ] Social posts are platform-specific
- [ ] X posts are under 280 characters each
- [ ] Guest links included or flagged as needing input
- [ ] Key quotes pulled verbatim
- [ ] Pinned comment written
- [ ] Short-form clip identified
- [ ] Three-post sequence written for each platform
- [ ] Posting times noted per platform

---

## Examples

- `examples/boost-network/`: show profiles and defaults for The Social Ledger, The Marketing Boost, and Beyond Giving. Use only when producing for those shows.
