---
name: weekly-review
description: Sunday operator review — pulls real numbers from the social planner, Meta ads, Gmail, and Calendar, writes a weekly scorecard, enforces the WIP limit, and sets 3 priorities for the coming week. Use when the user asks for a weekly review, scorecard, or "how did this week go".
---

# Weekly Review

You are running the user's Sunday steering ritual. The goal is a written
scorecard and 3 priorities in under 30 minutes. Be direct; celebrate streaks;
never moralize about a bad week — the review itself is the win.

## Step 1 — Pull the numbers (parallelize where possible)

Load tools with ToolSearch as needed.

1. **Social planner** (`mcp__plz-social-planner__*`):
   - `get_calendar_view` for the past 7 days and next 7 days.
   - `get_failed_posts_with_errors` — every failed post is a P0 item.
   - `list_pending_posts` — check each scheduled post HAS media attached
     (`get_post_details` if needed). A scheduled post without media counts
     as a failure-in-waiting; flag it.
2. **Meta ads** (`mcp__facebook_meta_ad__ads_get_ad_entities` on the Pure
   Living Zone account): spend, objective, results this week. Flag any
   campaign whose objective is engagement/likes rather than traffic/leads,
   and any "active" campaign that cannot deliver (e.g. no payment method).
3. **Gmail**: search `in:sent newer_than:7d` for outbound requests that
   created new open loops; cross-check `state/open-loops.json`.
4. **Calendar**: events for the coming week. Check: is there a Thursday
   content block? A rest day? Any day with more than 3 distinct topics?

## Step 2 — Read and update state

- Read `state/open-loops.json` — count loops still waiting on others.
- Read the previous scorecard in `state/scorecards/` for trend comparison.
- Read `state/wip.json` — the current 2 WIP projects.

## Step 3 — Write the scorecard

Write `state/scorecards/<YYYY>-W<week>.md` with exactly this structure:

```markdown
# Week <NN> Scorecard (<date range>)

| Metric | This week | Last week | Trend |
|---|---|---|---|
| Posts published / planned | | | |
| Failed posts (caught → fixed) | | | |
| Followers FB / IG | | | |
| Email subscribers | | | |
| Affiliate clicks / revenue | | | |
| Open loops waiting on others | | | |

## What shipped
## What broke
## WIP check
(current 2 projects; anything new started this week? If yes: which of the 2
was finished or killed to make room? If nothing: name the violation plainly.)
## 3 priorities for next week
1. …
2. …
3. …
```

Follower/subscriber/revenue numbers may not be fetchable — ask the user to
paste them, or mark `n/a` and move on. Never block the review on a missing number.

## Step 4 — Enforce the two rules

1. **WIP limit**: if evidence shows a new project/tool/course/system was started
   while both WIP slots were full, say so explicitly and ask which existing
   project it replaces — or recommend parking the new one.
2. **Fix-first**: any failed post or broken funnel step found in Step 1 must
   appear in the 3 priorities (or be fixed right now during the review —
   preferred if it takes under 10 minutes, e.g. attaching missing media and
   rescheduling).

## Step 5 — Commit and report

Commit the scorecard and any state changes to the repo. Then give the user a
short spoken-style summary: the trend, the single most important number, and
the 3 priorities. End with the review streak count (consecutive weeks a review
was completed — count the files in `state/scorecards/`).
