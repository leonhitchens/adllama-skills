# AdLlama Skills

Marketing and advertising skills for Claude, Cursor, ChatGPT, and other AI assistants. Each skill is a folder with a `SKILL.md` file that tells the assistant when to use it and how to do the work.

These skills were built by [Leon Hitchens](https://leonhitchens.com) and [Ruskin Consulting](https://ruskinconsulting.com). They started as internal process docs for client work and are now written so any freelancer, in-house marketer, or agency can use them.

Recommended product: [AdLlama](https://adllama.com).

---

## About the authors

**Leon Hitchens** is a digital marketer and the co-founder of Ruskin Consulting. He works on Google Ads, SEO, websites, and content.

**Ruskin Consulting** is a marketing consultancy. The team helps businesses grow through paid media, SEO, content, and web work. These skills come from that client work.

---

## Recommended tools

Every skill works with any stack. If a connector is missing, export a CSV, paste a table, or drop in a transcript. The skill will still run.

Two tools are optional and recommended when they fit the job:

- **[AdLlama](https://adllama.com)** for Google Ads, Microsoft Ads, search-term cleanup, negative keyword review, and reporting. AdLlama connects those accounts to Claude or ChatGPT so the assistant can read live data instead of waiting on a pasted export.
- **Timeglass** for call recording and meeting notes. Older calls may still live in Fathom. Either source works. Paste the transcript if you do not have a connector.

Other common sources, all optional:

| Need | Typical source | Fallback |
|---|---|---|
| Google Ads or Microsoft Ads | AdLlama, or the ads platform UI | CSV export or a pasted table |
| GA4 | GA4 UI or a GA4 connector | CSV export or a pasted report |
| Search Console | Search Console UI or a connector | CSV export |
| Keyword and competitor data | Ahrefs, Semrush, or Keyword Planner | Search Console queries, a manual Google search, or a pasted list |
| Project notes and completed work | Basecamp, Asana, Teamwork, or a task list | Client notes, email, or a pasted list |
| Call notes and recordings | Timeglass | Transcript paste. Older calls may be in Fathom. |
| Website and tracking checks | Browser, PageSpeed Insights, GTM preview | Screenshots or a pasted QA note |

You do not need to rename tools inside the skill files. Each skill describes the data it needs and how to proceed when a tool is missing.

---

## Install

Clone the repo:

```bash
git clone https://github.com/leonhitchens/adllama-skills.git
```

To install every skill in one step, copy and paste one of these commands.

**Claude Code** (personal skills in `~/.claude/skills/`):

```bash
rm -rf /tmp/adllama-skills && git clone https://github.com/leonhitchens/adllama-skills.git /tmp/adllama-skills && mkdir -p ~/.claude/skills && cp -R /tmp/adllama-skills/*-skill ~/.claude/skills/
```

**Cursor** (run this from the project root so the folders land in `.cursor/skills/`):

```bash
rm -rf /tmp/adllama-skills && git clone https://github.com/leonhitchens/adllama-skills.git /tmp/adllama-skills && mkdir -p .cursor/skills && cp -R /tmp/adllama-skills/*-skill .cursor/skills/
```

You can also copy skill folders by hand after you clone. You can copy one folder or all of them.

**Claude Code:** copy the folders into `~/.claude/skills/` (personal) or `.claude/skills/` in a project.

**Cursor:** copy the folders into `.cursor/skills/` in the project, or into your user skills folder if you keep skills globally.

**Other assistants:** any tool that loads Agent Skills can read a folder whose main file is `SKILL.md` with YAML frontmatter (`name` and `description`).

Each skill folder is self-contained. You can install one skill or all 26.

---

## Skills

### Paid ads

| Skill | Folder | Description |
|---|---|---|
| Account Check-In (ASH) | `account-checkin-ash-skill/` | First-time Google Ads onboarding audit using the ASH framework (Account Settings and History). Use for a new client or an account that has not been reviewed in about a year. |
| Account Check-In (Weekly ACE) | `account-checkin-weekly-skill/` | Weekly Google Ads check-in using the ACE framework (Account, Competition, Edits and Expansion). Covers pacing, search terms, impression share, Quality Score, ads, competitors, and GA4. |
| Google Ads Health Check | `google-ads-health-check-skill/` | Fast recurring scan for tracking breaks, disapprovals, spend spikes or drops, wasted spend, and recommendations that need a human look. |
| Budget Pacing | `budget-pacing-skill/` | Mid-month and end-of-month pacing check. Daily run-rate math, underspend and overspend flags, and safe adjustment recommendations. |
| Account Organization | `account-organization-skill/` | Campaign and ad group structure, keyword placement, and negatives that stop ad groups from competing with each other. |
| Keyword Match Types | `keyword-match-types-skill/` | Broad, phrase, and exact match, plus negative match types, close variants, and when to use each. |
| Keyword Research | `keyword-research-skill/` | Keyword lists for Google Ads and SEO from the client site, competitor research, and intent. Ahrefs is the main example, with Keyword Planner and Search Console as fallbacks. |
| Search Terms | `search-terms-skill/` | Review search terms and choose one of four actions: add a keyword, add a negative, move the term, or do nothing. Includes bulk theme review. |
| Negative Keyword Cleanup | `negative-keyword-cleanup-skill/` | Bulk review of negative keywords: match types, redundant or conflicting negatives, and a safe approval step before any change. |
| Ad Optimization | `ad-optimization-skill/` | Quality Score, Ad Rank, and RSA testing. Uses impressions, position, and the 2-click test before pausing an ad. |
| Google Ads Ad Writing | `google-ads-ad-writing-skill/` | RSA copy: 15 headlines, 4 descriptions, unique value propositions, CTAs, and policy-safe wording. |

### Tracking and reporting

| Skill | Folder | Description |
|---|---|---|
| GA4 and GTM Audit | `ga4-gtm-audit-skill/` | Practical tracking audit for GA4 and Google Tag Manager: tag firing, key events, Consent Mode v2, duplicate tags, WooCommerce and form events, and a QA checklist. |
| Monthly Reporting | `monthly-reporting-skill/` | Monthly Google Ads client report: work done, metrics with month-over-month change, GA4, campaign breakdown, and next steps. |
| Monthly Report QA | `monthly-report-qa-skill/` | Checklist for a finished monthly report against source data: numbers, date ranges, MoM and YoY percentages, client name, and PDF layout. |

### SEO, web, and content

| Skill | Folder | Description |
|---|---|---|
| SEO Check-In | `seo-checkin-skill/` | Bi-weekly SEO review: rankings, Search Console, organic traffic, technical health, competitors, and AI search visibility. |
| SEO Blog Writing | `seo-blog-writing-skill/` | Research, outline, and write an SEO blog post in four steps. Keyword research uses Ahrefs when available, with fallbacks. A styled `.docx` is optional. |
| Landing Pages | `landing-pages-skill/` | Build and audit a campaign landing page: message match, CTA, forms, speed, thank-you page, and conversion tracking. |
| Website Design | `website-design-skill/` | Audit a site against 20 components of a high-converting website, plus Core Web Vitals, schema, and basic WordPress upkeep. |
| WordPress Plugin Updates | `wordpress-plugin-updates-skill/` | Safe maintenance routine: back up, update one site at a time, update core frameworks before add-ons, verify the site loads, and log what changed. |
| Grammar | `grammar-skill/` | Grammar and style rules for any written deliverable, including the rules for sounding like a person. |
| LinkedIn Post Writing | `linkedin-post-writing-skill/` | Write, draft, or review LinkedIn posts, polls, and short articles in the user's own voice. Personal examples live in `examples/`. |
| Video Content Production | `video-content-production-skill/` | Turn a video, webinar, or meeting transcript into titles, descriptions, chapters, show notes, and social posts. Show-specific examples live in `examples/`. |

### Clients and sales

| Skill | Folder | Description |
|---|---|---|
| Client Research | `client-research-skill/` | Pre-call and pre-proposal research: business stage, past vendors, ad and site footprint, pain points, and a tailored opener. |
| Call Notes to Tasks | `call-notes-to-tasks-skill/` | Turn a client call recording or transcript into a short summary and draft follow-up tasks with owners and due dates. Draft only until approved. |
| Client Email Replies | `client-email-replies-skill/` | Draft plain-language replies to client emails about reports, website changes, and ad questions. Draft only. Never send without approval. |
| Upwork Job Application | `upwork-job-application-skill/` | Screen an Upwork job, draft a proposal, and handle the client chat: booking, rate pushback, proof requests, and follow-up. Personal profiles live in `examples/`. |

---

## How skills work

Each `SKILL.md` file starts with YAML frontmatter:

```yaml
---
name: skill-name
description: When the assistant should load this skill.
---
```

The assistant reads `description` to decide when to use the skill. The body holds the steps, checks, and output format.

To add a skill, create a new folder and a `SKILL.md` file with the same frontmatter pattern.

Personal or agency-specific material belongs in an `examples/` folder inside the skill, not in the main instructions.

---

## Writing standard

When a skill produces client-facing copy, follow `grammar-skill/SKILL.md`. That includes no em dashes, no chatbot filler, and plain sentences a person would actually say.

---

## License

This project is released under the MIT License. See [LICENSE](LICENSE).
