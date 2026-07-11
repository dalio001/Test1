---
name: funnel-audit
description: Monthly money-path check — walks the full funnel (content → follower → capture → email → offer → tracking) end-to-end, finds the first broken link, and turns it into one concrete fix. Use when the user asks to audit the funnel, check why there's no revenue, or review the money path.
---

# Funnel Audit

The business only earns if this chain is unbroken:

**Content → Reach → Capture → Email sequence → Offer click → Attribution**

Historically the chain has had silent breaks (a lead magnet with email
integration never wired up; posts failing to publish; ads optimizing for likes
instead of leads). Your job: walk the chain, find the FIRST broken link, and
make fixing it the only recommendation. One fix per audit — sequencing beats
lists.

## The checks, in order

1. **Content is publishing.** Planner: `get_failed_posts_with_errors` +
   calendar view for the past 30 days. Any gap > 2 days or unresolved failure =
   broken link.
2. **Reach effort points at the funnel.** Meta ads: are active campaigns using
   a traffic/leads/conversion objective, or engagement/likes? Is spend going to
   a campaign that can't deliver (no payment method, paused)? An engagement-only
   ad strategy counts as a weak link, not a broken one — note it, don't stop.
3. **Capture exists and works.** Is there a live lead magnet? Is its email
   integration actually connected (this was NOT set up in the past — verify,
   don't assume)? Ask the user to run — or walk them through — a live test:
   submit a test email, confirm it lands in the list. **A capture step that
   hasn't passed a live test is broken by definition.**
4. **The email sequence exists and sends.** Is there a welcome sequence?
   When did it last actually deliver to a new subscriber?
5. **Offers are reachable.** Do the affiliate links in the PDF/emails resolve
   (fetch them)? Are the redirect/short links alive?
6. **Attribution exists.** Can a sale be traced to a source (tracking IDs per
   placement)? If revenue is $0 this is academic — note it and move on.

## Output

Write `state/funnel-audits/<YYYY-MM>.md`:

```markdown
# Funnel Audit <month>

| Link | Status | Evidence |
|---|---|---|
| Content publishing | ✅/❌ | |
| Reach → funnel | ✅/⚠️/❌ | |
| Capture | ✅/❌ | |
| Email sequence | ✅/❌ | |
| Offer links | ✅/❌ | |
| Attribution | ✅/⚠️ | |

## First broken link: <name>
## The one fix: <concrete, small, this-week-sized action>
## Deferred (do NOT start these until the fix above is done):
```

Commit it. Report to the user: the chain diagram with the break marked, the
one fix, and an estimate of effort (most funnel fixes here are configuration,
not construction — say so when true, because the user's instinct is to build
a new tool instead).
