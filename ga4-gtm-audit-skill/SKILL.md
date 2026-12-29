---
name: ga4-gtm-audit
description: >
  Use this skill for a practical GA4 and Google Tag Manager tracking audit. Triggers include: "audit tracking", "GA4 audit", "GTM audit", "are conversions firing", "check Tag Manager", "Consent Mode", "duplicate tags", "WooCommerce events", "form tracking", "is GA4 set up correctly", or any request to verify that tags, key events, and conversions actually work. Draft findings. Do not publish GTM changes unless the user asks.
---

# GA4 and GTM Tracking Audit

Confirm that the events the business cares about actually fire, that Google Ads is importing the right conversions, and that duplicate or missing tags are not lying to the reports.

This skill drafts findings. Do not publish a GTM container or change conversion settings unless the user asks.

---

## Data sources

| Need | Preferred | Fallback |
|---|---|---|
| GA4 events, key events, DebugView | GA4 UI or a GA4 connector | Screenshots or a pasted event list |
| GTM tags, triggers, variables | GTM preview | Container export JSON or screenshots |
| Google Ads conversion import | Google Ads conversions screen, or AdLlama | Pasted conversion action list |
| Live form or purchase test | Browser | User-run test with a screenshot |

A pasted export is enough to start. A live preview test is required before you call tracking healthy.

---

## Step 1: Inventory

List:
- GA4 property ID and web stream
- GTM container ID
- Google Ads conversion actions, including imported GA4 events
- Key events / conversions in GA4
- Consent banner and whether Consent Mode is in use
- Ecommerce platform (WooCommerce, Shopify, custom) and form tools

---

## Step 2: Tag firing

In GTM preview, load the homepage, a key landing page, a form page, and the thank-you page.

Check:
- GA4 config tag fires on every page
- Google Ads conversion linker fires
- No tag fires twice on the same page view
- Old Universal Analytics tags are gone or intentionally left
- Hard-coded gtag snippets are not duplicating the GTM tags
- Triggers match the real thank-you URL or the real form success event, not a guessed URL

---

## Step 3: Key events and conversions

For each conversion the business cares about (form fill, call, purchase, booking):

- The GA4 event name is consistent
- The event is marked as a key event if it should be
- Google Ads is importing that event, or has its own conversion, but not both counting the same lead as two conversions unless that is intentional
- Count is set correctly (one vs every)
- A test submission actually creates the event in DebugView or the conversion screen

If Ads conversions and GA4 key events disagree, say which source you trust and why.

---

## Step 4: Consent Mode v2

If the site uses a consent banner:
- Consent Mode v2 signals are present (`ad_storage`, `analytics_storage`, `ad_user_data`, `ad_personalization`)
- Tags respect consent. They should not fire marketing cookies before consent where the law requires a wait.
- After accept, tags fire
- After reject, marketing tags stay blocked
- The default state is set before tags fire, not after

If there is no banner and the site serves regions that require one, flag it. Do not invent a legal opinion. Flag the gap.

---

## Step 5: Duplicate tags

Look for:
- GA4 installed in GTM and also hard-coded in the theme
- Two GTM containers on the same site
- A plugin firing the same purchase or form event that GTM also fires
- Google Ads conversion tag plus an imported GA4 event for the same action, both marked primary

Duplicate tags inflate conversions and wreck bidding.

---

## Step 6: WooCommerce and form events

**WooCommerce or other stores:**
- `purchase` fires once on the thank-you page, with value and currency
- `add_to_cart` and `begin_checkout` fire if the client uses them
- Refreshing the thank-you page does not fire a second purchase
- Test orders are excluded or clearly labeled

**Forms:**
- The event fires on success, not on button click
- Multi-step forms fire on the final submit
- Embedded forms (HubSpot, Gravity Forms, WPForms, Typeform) are tested live
- AJAX forms that never load a thank-you URL still fire an event

---

## QA checklist

- [ ] GA4 config fires once per page
- [ ] No duplicate GTM containers or hard-coded duplicate tags
- [ ] Each key conversion fires on a live test
- [ ] Google Ads imports or records the same conversions the business cares about
- [ ] No double-counting of the same lead as two primary conversions
- [ ] Consent Mode v2 checked if a banner exists
- [ ] WooCommerce purchase fires once, with value and currency
- [ ] Form events fire on success, not on click
- [ ] Thank-you pages load
- [ ] Findings drafted. No container published unless asked.

---

## Output

```
TRACKING AUDIT: [site]
GA4: [property]
GTM: [container]
Ads conversions: [summary]

WORKING
- ...

BROKEN OR RISKY
- [issue, evidence, fix]

DUPLICATES
- ...

CONSENT
- ...

NEXT TEST
- [the one live test still needed]
```
