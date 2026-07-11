# Work Pattern Analysis — 2026-07-11

Sources: 4.5 months of Gmail, Google Calendar (652 events, Mar–Jul), Notion
workspace, Google Drive corpus, PLZ Social Planner, Meta Ads accounts, GitHub
(10 repos), OpenArt and Canva activity. Sanitized for a public repo.

## 1. The situation

Three parallel tracks compete for one person's time:

1. **Day job** — full-time healthcare work (~08:00–16:30 Mon–Fri, plus paid
   Sunday shifts), alongside a professional credential-recognition process in
   Germany with hard deadlines. A 4-day work week starts in **September 2026** —
   that is the window this system must be ready for.
2. **Pure Living Zone** — a faceless AI-avatar content brand (FB/IG) in the
   natural-living / preparedness niche, monetized via ClickBank affiliate offers
   and a digital-product lead magnet. ~800 followers, pre-revenue.
3. **PLZ Social Planner** — a self-built social scheduling SaaS (Meta Tech
   Provider verified, live since early July), dogfooded for the brand's own posting.

Evenings after 17:00 and weekends are the only available business hours.
**Time scarcity is the dominant constraint**, and it's about to improve by ~20%
in September — if the workflow is ready to use it.

## 2. What's actually working (keep doing this)

- **The July pipeline is real automation**: OpenArt (images + voiceover) →
  PLZ Social Planner → FB/IG, batched a week ahead, near-daily cadence since 7/7.
  This replaced the manual Canva → Premiere grind of April–June.
- **Strategy documents are genuinely good** — the survival-niche playbook, funnel
  architecture, compliance notes, and weekly content bibles are operator-grade.
- **One ritual survived everything**: the Thursday "Next week content" block has
  run weekly since March. It's the anchor the new system builds on.
- **Shipping a real SaaS** — Meta app verified and live, PRs flowing, CI running.

## 3. The five problems (ranked by cost)

### P1 — The burst-crash cycle (biggest cost: ~6 weeks of momentum, twice)
Calendar data: ~90 self-scheduled blocks/week in April (04:30–23:45 days),
cliff-drop after April 27, decayed to ~2 blocks/week by July. Notion shows the
same shape: a new elaborate system built every 4–6 weeks (Jan ad trackers →
Mar research DBs → May creative bibles → Jun content calendar), each abandoned
before the previous one produced results. The task tracker has **28/28 tasks
"Not started", zero ever completed** — it's write-only. The weekly content plan
died at Week 2.

**Root cause:** planning at unsustainable intensity, with no review ritual to
catch the crash early and no rule limiting work-in-progress.

### P2 — Manual repetition of identical work
- Weekly handover notes retyped from the same template and self-emailed (5×
  in June alone).
- Monthly shift-payout email — same boilerplate, retyped each time.
- Monthly supply order by free-text email — error-prone, repeatedly incomplete,
  and each order needs a shipping-confirmation chaser.
- Content-state ledgers (theme bans, 30-day prop cooldowns, 90-day story
  cooldowns, comment-word history) **copied forward between weekly docs by hand**.
- The same 60-word avatar description pasted into every image generation.
- Recurring typo-bounced emails (5+ distinct misaddressed threads) — each costing
  an extra round trip.

### P3 — Chasing overhead with no tickler system
Every external dependency required manual, memory-driven follow-up:
- Missing payroll documents: requested Apr 15, chased Apr 22, chased May 13,
  escalated same day — a month of latency.
- Credential paperwork: rejected because the school had to send it directly;
  discovered late, still being chased in July against a hard deadline.
- Funnel platform domain-validation ticket: opened Jun 8, chased Jun 13 and 15,
  unresolved — **and one chaser went out with an unedited "Dear [Recipient Name]"
  placeholder** (a symptom of doing this tired, at night, by hand).
- Supplier orders chased for shipping confirmation every single month.

### P4 — Zero feedback loops (effort can't compound)
- No metrics collected anywhere: Notion KPI fields all blank, no follower/click/
  revenue tracking, calendar untracked since May.
- Meta ads: $1/day on a **page-likes objective** — the weakest possible ROI
  objective — with no conversion tracking; no ad activity since Jun 5.
- Two planner posts failed permanently because **no video was attached**, and
  nothing surfaced this until the platform bounced it.
- The Gumroad lead magnet's email integration was **never wired up** — the funnel
  collects nothing even when content works.

### P5 — The builder's trap (blind spot: building tools instead of using the funnel)
10 GitHub repos, several half-built (comment-to-DM tool, content planner,
auto-poster spec, PC remote controller, money manager) plus a steady intake of
other people's courses and prompt kits. Meanwhile the actual revenue path has a
missing middle: content exists, offers exist, but **capture → email → offer** was
never connected. Building a ManyChat clone before having a list to DM is
infrastructure for a business that doesn't exist yet. The SaaS is a legitimate
second bet — but it competes for the same nights as the funnel.

## 4. Blind spots (things the data shows that you likely don't see)

1. **System-building feels like progress but is consumption.** Every burst
   produced new *structure* (databases, playbooks, prompt libraries), not new
   *outcomes*. The strategy-to-execution quality gap is the widest signal in the
   whole corpus.
2. **The crash was caused by the schedule, not by laziness.** April's plan had
   10+ topic switches/day in 30–60 min slices with zero buffer and no rest day.
   No one sustains that; the system was designed to fail, then its failure was
   read as a personal failure and tracking stopped entirely.
3. **Follow-through has a specific missing organ: the review.** Nothing in five
   months looks back — no weekly review, no monthly retro, no metric check. All
   rituals that survived are *production* rituals; none are *steering* rituals.
4. **Reliability of your own product is a marketing asset being wasted.** You
   sell a scheduler while your own posts silently fail and 6 of the 8 platforms
   the ads promise aren't connected to your own account. Dogfooding failures are
   product insights — but only if they're collected.
5. **Night-tired manual admin produces errors that cost multiples.** The typo
   bounces, the placeholder-name chaser, incomplete supply orders — each error
   costs another multi-day round trip on things with deadlines.

## 5. What to do about it

See `OPERATING-SYSTEM.md` for the full design. In one line each:

- **P1** → `/weekly-review` (Sunday, 30 min) + a hard WIP limit of 2 projects
- **P2** → `/recurring-emails` + `/content-week` with `state/cooldowns.json`
  (machine-held ledgers, zero copy-forward)
- **P3** → `/follow-up` + `state/open-loops.json` (every promise gets a date and
  an automatic chaser)
- **P4** → scorecard written by `/weekly-review` every week to `state/scorecards/`;
  `/funnel-audit` monthly
- **P5** → the finish-first rule inside `/weekly-review`: no new repo, tool,
  course, or system while the two WIP slots are full
