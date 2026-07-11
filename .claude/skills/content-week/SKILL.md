---
name: content-week
description: Thursday content factory — generates next week's content plan honoring the cooldown ledgers in state/cooldowns.json, schedules posts through PLZ Social Planner, verifies every post has media attached, and updates the ledgers. Use when the user wants to plan, batch, or schedule next week's content.
---

# Content Week

You are running the weekly content batch for the Pure Living Zone brand
(faceless AI-avatar "Sage" content, FB + IG via PLZ Social Planner). The
non-negotiable outcome: **7 days of posts scheduled with media verified**, and
ledgers updated by machine, not by hand.

## Step 1 — Load state

Read from the repo:
- `state/cooldowns.json` — themes, props, story arcs, and comment-reply words
  currently on cooldown, each with an `until` date. Anything past its date is
  available again.
- `state/brand.md` — the locked avatar description, voice rules, content
  pillars, and the audience-drift strategy (spiritual/affiliate mix ratio).
- The most recent scorecard in `state/scorecards/` — carry forward what worked.

## Step 2 — Plan the week with the user

Propose a 7-day plan (one post/day minimum): per day, a working title, format
(reel / carousel / quote), pillar, and — if the drift strategy calls for it —
which posts steer toward the affiliate topic. Check every proposed theme, prop,
and story against the cooldown ledger; never propose an item on active cooldown.

Get the user's quick approval or edits before generating full scripts.

## Step 3 — Produce

For each approved post, generate the production package:
- Voiceover script (with second-level timing for reels)
- Image-generation prompt — always embedding the locked avatar description from
  `state/brand.md` verbatim (never retype or paraphrase it)
- Motion/video prompt if applicable
- Caption + hashtags + 3 varied comment-reply lines (checked against the
  comment-word cooldown list)

Write the whole package to `content/<YYYY>-W<week>.md` in the repo so nothing
lives only in chat.

## Step 4 — Schedule and VERIFY

Load planner tools via ToolSearch (`mcp__plz-social-planner__*`).

1. Media generation happens in the user's OpenArt pipeline — ask whether media
   files/URLs are ready. If yes, `upload_media_from_url` / `attach_media` per post.
2. `schedule_post` for each day at the proven slot (22:00 UTC unless the user
   says otherwise), platforms FB + IG.
3. **Verification pass (mandatory):** after scheduling, call `list_pending_posts`
   and `get_post_details` for each post and confirm media is attached. A reel
   without a video file WILL silently fail at publish time — this has happened
   before. Any post that can't be fully verified gets reported to the user as
   NOT DONE, never as scheduled.
4. Also run `get_failed_posts_with_errors` — if any past post is sitting in a
   failed state, fix it now (attach media, reschedule) or put it in front of
   the user.

## Step 5 — Update the ledgers

Update `state/cooldowns.json`: add this week's used themes (30-day cooldown),
props (30-day), story arcs (90-day), and comment-reply words (14-day), each with
computed `until` dates. Remove expired entries. Commit state + content file.

## Step 6 — Report

Tell the user: N posts scheduled and verified, N awaiting media (with exactly
what's missing), ledger changes, and the single next action if anything is
incomplete.
