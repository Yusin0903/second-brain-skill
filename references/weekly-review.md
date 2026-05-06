# Weekly Review — Deep Dive

The weekly review is the single highest-leverage activity in a second-brain system. This document explains why and how to make yours stick.

## Why weekly?

- **Daily is too short** — you can't see patterns
- **Monthly is too long** — open loops rot, ideas evaporate
- **Weekly matches work cycles** — most workplaces operate in 7-day rhythms

Tiago Forte: *"The weekly review is the heartbeat of any second-brain system."*

## When to do it

Pick a fixed slot and protect it. Common choices:

- **Sunday evening** — frame the week ahead
- **Monday morning** — process while context is fresh
- **Friday afternoon** — close the week before disconnecting

The skill's `/weekly` command works for any of these. Pick one and use `/loop` skill to remind yourself.

## What `/weekly` does

1. Reads `brain/daily/` (this week's logs)
2. Reads `brain/projects/` (active projects)
3. Reads `brain/inbox/` (this week's captures)
4. Reads `docs/**/*.md` (modified this week, via mtime)
5. Reads last week's review (carries forward unfinished open loops)
6. Synthesizes: wins, learnings, notes, open loops, next week, promotion candidates

## The "promotion candidates" mechanism

This is the **key insight** of the weekly review.

When you capture into `inbox/` quickly, most of it should eventually become:

- `entities/` (a permanent reference note), or
- `docs/` (a polished public note), or
- Get archived (no longer relevant)

Without a regular promotion ritual, your `inbox/` becomes a graveyard. The weekly review surfaces inbox items >7 days old and asks: **promote, archive, or keep waiting?**

## Forgotten-idea surfacing

The most underrated benefit. Scan daily logs for:

- One-line throwaways: *"this would be cool if..."*
- Bug observations without follow-up
- "TODO: investigate X" — was it ever investigated?

These ideas evaporate without weekly retrieval. The review brings them back into working memory.

## Open loop hygiene

`- [ ]` items that appear in daily logs and never get checked.

The skill tracks:

- **First seen** (which daily log mentioned it first)
- **Age** (days since first seen)
- **Last referenced** (most recent daily log that mentions a similar topic)

After 7 days, an open loop should either:

1. **Resolve** — close the loop, write the resolution as a learning
2. **Promote** — turn into a `projects/` entry if it's bigger than expected
3. **Drop** — explicitly say "not doing this", move on

Open loops you avoid acknowledging silently steal mental bandwidth.

## Sample template

```markdown
---
tags: [weekly-review]
week: 2026-W18
range: 2026-04-27 / 2026-05-03
updated: 2026-05-04
---

# Week 2026-W18 Review

## 🎯 Wins
- Shipped vmagent NLB rollout to staging
- Wrote up [[victoriametrics-remote-write]] doc

## 📚 Learnings
- VictoriaMetrics' relabel_configs run before remote_write — affects how to drop metrics
- NLB target groups don't support cross-zone load balancing by default (gotcha)

## 📝 Notes written this week
- [VictoriaMetrics remote write](docs/monitoring/victoriametrics-remote-write.md) — How rw protocol works
- [vmagent operator](brain/entities/vmagent.md) — Internal notes on relabeling

## 🔄 Open loops
- [ ] (5 days) Investigate VPC peering between us-east-1 and ap-northeast-1
- [ ] (3 days) Decide on Helm vs Operator for VictoriaMetrics
- [ ] (8 days) Backfill alerts for new metrics — promote to project?

## ⏭️ Next week
- Decision on Helm vs Operator (8 days old, need to close)
- Start NLB rollout to prod (gated on staging stability)

## 🌱 Promotion candidates
- inbox/2026-04-22-rust-async.md → entities/rust.md? (orphan inbox, 12d)
- inbox/2026-04-25-vpc-peering-ssl.md → docs/aws/vpc-peering.md? (looks polished)
```

## Failure modes

- **Skipping weeks** → first week skipped costs nothing, third week costs continuity. Use a recurring reminder.
- **Too long** → if writing a review takes >30 min, scope is wrong. The skill should do most of the synthesis; you just curate.
- **Read-only** → if you never act on promotion candidates, the inbox grows unbounded. Always do at least one promotion per review.
