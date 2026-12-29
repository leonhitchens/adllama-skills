---
name: wordpress-plugin-updates
description: >
  Use this skill for safe WordPress maintenance and plugin updates on client sites. Triggers include: "update the plugins", "WordPress maintenance", "update this site", "plugin updates", "is it safe to update", "the site broke after an update", or any request to update WordPress core, themes, builders, or plugins. Back up first, update one site at a time, verify the site loads, and stop on errors.
---

# WordPress Plugin Updates

A safe maintenance routine for agencies and freelancers who maintain client WordPress sites.

The goal is a working site after the update, plus a log of what changed. Speed is secondary.

---

## Rules that do not bend

1. **Back up before updating.** Files and database. Confirm the backup finished.
2. **Update one site at a time.** Finish verification before starting the next site.
3. **Update core frameworks and builders before add-ons.** WordPress core, then the theme or builder (for example Elementor or Kadence), then plugins that depend on them.
4. **Hold major core jumps for approval.** A major WordPress version change waits for a yes. Minor and security updates can proceed after the backup.
5. **Verify HTTP 200 after each update.** Homepage and a key inner page. Forms and login if those are in scope.
6. **Stop and report on errors.** Do not loop retries. Do not restore a backup unless the user asks.
7. **Log what changed.** Plugin, old version, new version, time, and the check result.

---

## Before you start

- Confirm you have admin access and a backup path
- List available updates: core, theme, builder, plugins
- Note any plugin that is custom, abandoned, or tied to checkout or forms
- If the site is mid-campaign or mid-checkout peak, ask before updating

If there is no backup, stop and say so. Do not update.

---

## Update order

1. Backup
2. WordPress core minor/security update, if available
3. Theme or builder
4. Plugins, one at a time or in a small related group if the host requires it
5. After each step, load the site and confirm HTTP 200
6. After the full set, test a form or checkout if the site depends on it

If a plugin update requires a builder update first, do the builder first.

---

## If something breaks

Stop. Report:
- Which update ran
- What URL failed
- The error or status code
- Whether the previous page load was fine

Do not keep updating other plugins. Do not restore the backup unless the user asks. Offer the restore as the next step and wait.

---

## Output

```
SITE: [domain]
BACKUP: done / missing
UPDATES
| Item | From | To | Result | HTTP check |

HELD FOR APPROVAL
- [major core jump or risky plugin]

STOPPED
- [error, if any]

LOG
[short note of what changed]
```
