---
name: recurring-emails
description: Drafts the user's recurring templated emails (weekly team handover, monthly shift-payout request, monthly supply order, absence notices) from templates/emails/ with recipient addresses verified against state/contacts.json. Use when the user needs to send one of their routine emails.
---

# Recurring Emails

The user sends the same few emails on a rhythm, historically retyped by hand —
with occasional address typos that bounced and cost days. This skill drafts
them in seconds with verified recipients.

## Templates

Read the template from `templates/emails/`:

| Template | Rhythm | Language |
|---|---|---|
| `uebergabe.md` | Weekly team handover notes | de |
| `sonntagsdienst.md` | Monthly Sunday-shift payout request | de |
| `supply-order.md` | Monthly supply reorder | de |
| `absence-notice.md` | As needed (sick note / absence, multi-recipient) | de |

## Procedure

1. Ask the user which email (or infer from their request) and collect only the
   variable fields the template marks with `{{placeholders}}` — dates, counts,
   items. Everything else comes from the template.
2. **Resolve recipients from `state/contacts.json` only.** Never type an email
   address from memory or from the user's spoken spelling — past sends bounced
   on hand-typed addresses. If a contact is missing from the file, add it after
   the user confirms the exact address, then use it.
3. Fill the template. For the supply order: list items with explicit quantities
   AND the consumption rate (the supplier has miscalculated supply duration
   before when only quantities were given), and include a line requesting
   shipping confirmation with a date.
4. Create the draft with Gmail `create_draft` (never send directly).
5. Read the finished draft once, top to bottom, checking for unfilled
   `{{placeholders}}` before presenting it.
6. If the email creates an expectation of a reply or delivery (supply order,
   payout request), offer to add it to `state/open-loops.json` with a
   `chase_after` date so `/follow-up` tracks it automatically.

## Tone rules

German workplace emails: formal but warm ("Liebe Frau …" / "Sehr geehrte…"
depending on the established register in the thread history — check the
template's note), short paragraphs, explicit dates in DD.MM.YYYY format.
