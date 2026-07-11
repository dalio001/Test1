# The Operating System

A weekly rhythm designed around the real constraints: business hours are
evenings after ~17:00 and weekends, energy is lowest at night, and a 4-day work
week starts in September. Total overhead: **~1h of steering per week**. Everything
else is production.

## The weekly rhythm

| When | Ritual | Duration | Tool |
|---|---|---|---|
| **Sunday evening** | Weekly review — scorecard, close/kill stale items, pick 3 priorities for the week | 30 min | `/weekly-review` |
| **Monday evening** | Chase check — any open loop waiting on someone else gets its next nudge | 10 min | `/follow-up` |
| **Thursday** (existing "Next week content" slot) | Content factory — generate, schedule, and *verify* next week's posts | 60–90 min | `/content-week` |
| **Thursday, after** | Second chase check | 5 min | `/follow-up` |
| **First Sunday of month** | Funnel audit — walk the money path, fix the first broken link | 30 min | `/funnel-audit` |

Everything else — actual building, deep work on the SaaS, funnel work — happens
in **one 2–3 hour deep block per free evening**, not in 30-minute slices.

## The five rules

### 1. WIP limit = 2
At most **two** active projects at any time (currently: Pure Living Zone funnel,
PLZ Social Planner). Starting anything new — a repo, a tool, a course, a Notion
system — requires finishing or explicitly killing one of the two first.
`/weekly-review` asks this question every week and records the answer.

### 2. Machines hold state, not prose
Cooldown ledgers, open loops, KPI history, contact addresses live in `state/`
as JSON/Markdown that skills read and write. Nothing is copied forward by hand
between weekly documents ever again.

### 3. Every outbound promise gets a date
Any email that requests something from someone else gets an entry in
`state/open-loops.json` with a `chase_after` date, created at send time.
`/follow-up` does the remembering and the drafting. Escalation is built in:
chaser 1 polite → chaser 2 firm → chaser 3 goes to the boss/alternative channel.

### 4. Nothing ships unverified
A post isn't "scheduled" until the skill has confirmed media is attached.
A funnel step isn't "done" until a test lead has flowed through it.
(This is the lesson of the two silently-failed reels and the never-wired
email capture.)

### 5. Deep blocks, not slices
Maximum 3 topics per day. Blocks of 2–3 hours for build work. One full rest
day per week — the April crash proved the alternative doesn't work. When the
4-day week starts in September, the freed day becomes **one** deep block +
the weekly review, not eight new 30-minute commitments.

## The scoreboard (what `/weekly-review` measures)

Written weekly to `state/scorecards/YYYY-WW.md`. Only six numbers:

1. Posts published / posts planned (consistency %)
2. Failed posts caught and fixed
3. Follower count (FB + IG, entered or fetched)
4. Email subscribers (once capture is live — currently the #1 broken link)
5. Affiliate clicks / revenue
6. Open loops waiting on others (should trend down)

Trends over 4+ weeks are what matter. A bad week is data, not a verdict —
the streak that matters is *reviews completed*, not perfect weeks.

## Automation roadmap (in order — each unlocks the next)

1. **Now**: run the five skills manually on the rhythm above.
2. **Next**: schedule the weekly review and follow-up checks as recurring Claude
   sessions (Routines) so they run even when you don't open a session.
3. **Then**: wire email capture (the funnel's missing middle) — this is a
   configuration task in existing tools, not a new build.
4. **Only after the funnel collects emails**: resume the comment-to-DM tool,
   because then it has a list to feed.
5. **September**: re-evaluate with 8+ weekly scorecards of real data.
