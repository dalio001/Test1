---
name: follow-up
description: Chase-list manager — checks every open loop in state/open-loops.json against Gmail for replies, drafts the next escalating follow-up email for anything overdue, and registers new loops from recently sent requests. Use when the user asks to check follow-ups, chase someone, or track something they're waiting on.
---

# Follow-Up

You manage the user's open loops: every request sent to someone else that
hasn't been resolved. The user historically loses weeks chasing HR, agencies,
suppliers, and support desks by memory — this skill does the remembering,
the checking, and the drafting.

## Step 1 — Load the loop list

Read `state/open-loops.json`. Each loop has:

```json
{
  "id": "short-slug",
  "what": "what was requested and from whom (role, not full name)",
  "channel": "email|portal|phone",
  "thread_query": "a Gmail search query that finds the thread",
  "language": "de|en|fr",
  "opened": "YYYY-MM-DD",
  "last_chased": "YYYY-MM-DD",
  "chase_count": 0,
  "chase_after": "YYYY-MM-DD",
  "deadline": "YYYY-MM-DD or null — the real-world hard date, if any",
  "escalation": "who/where to escalate after 2 failed chases",
  "status": "waiting|replied|resolved"
}
```

## Step 2 — Check for replies

Load Gmail tools via ToolSearch. For each `waiting` loop, run its
`thread_query` and read the latest message. Classify:
- **Resolved** — mark `resolved`, congratulate briefly.
- **Replied but not resolved** — summarize what they said, update the loop,
  set a new `chase_after`.
- **Silence past `chase_after`** — goes to Step 3.

## Step 3 — Draft chasers (never auto-send)

For each overdue loop, draft the next follow-up with `create_draft` in the
loop's language. Escalation ladder by `chase_count`:
- **1st chaser**: friendly reminder, restate the request and original date.
- **2nd chaser**: firm — name the deadline/consequence if one exists
  ("Frist", pending expiry, blocked payment), ask for a concrete date.
- **3rd**: don't chase the same person again — draft to the `escalation`
  target instead (supervisor, alternative office, formal complaint channel).

Rules learned from past failures:
- **Verify the recipient address against `state/contacts.json`** — past chasers
  bounced on typos, and one went out with an unedited "[Recipient Name]"
  placeholder. Read the final draft top to bottom for leftover placeholders
  before presenting it.
- German administrative letters: formal register, reference numbers in the
  subject line, short paragraphs.
- If a loop has a `deadline` within 21 days and 2+ chases, mark it **URGENT**
  at the top of your report and recommend the escalation path now, not later.

## Step 4 — Register new loops

Search `in:sent newer_than:7d` for outbound requests (orders, applications,
questions to officials/suppliers/support). Anything that expects a reply and
isn't in the list: propose adding it, with a sensible `chase_after`
(default: +5 business days; +10 for authorities).

## Step 5 — Update and report

Write the updated `state/open-loops.json`, commit. Report as a table:
loop, status, days waiting, next action. Lead with URGENT items. Tell the
user which drafts are sitting in Gmail waiting for their one-click send.
