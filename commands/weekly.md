---
description: Generate a weekly review from daily logs and project notes. Surface forgotten ideas and promote knowledge to docs.
---

# /weekly — Weekly Review

The **processing layer** of the second brain. Transforms raw capture into refined knowledge.

> "A weekly review is the heartbeat of any second-brain system." — Tiago Forte

## Steps

### 1. Load config

Read `~/.config/second-brain/config.json`.

### 2. Resolve week range

- Determine ISO week number: `YYYY-Www` (e.g. `2026-W18`)
- Compute Monday and Sunday of the current/target week
- If user passed an argument like `/weekly 2026-W17`, use that week instead

### 3. Read inputs

Gather (using `find` and Read):

1. **Daily logs**: `brain/daily/*.md` from Monday to Sunday of target week
2. **Active projects**: every file under `brain/projects/` (filter by `updated:` frontmatter within the week if too many)
3. **Inbox items**: `brain/inbox/*.md` created this week
4. **New/modified docs**: `docs/**/*.md` with mtime in this week's range
   ```bash
   find <docs_vault> -name "*.md" -newermt "<monday>" ! -newermt "<sunday+1>"
   ```
5. **Last week's review** (if exists): `brain/reviews/<last-week>.md` for unfinished items

### 4. Synthesize

Produce these sections:

**🎯 Wins this week** — concrete completions
**📚 Learnings** — what new knowledge was acquired (candidates for `/ingest` to docs/)
**📝 Notes written** — list new/modified `docs/` files with title + 1-line summary
**🔄 Open loops** — unresolved problems, age-tagged
**⏭️ Next week priorities** — derived from open loops + project status
**🌱 Promotion candidates** — inbox items > 7 days old that should move to projects/entities or docs

### 5. Write review

Path: `<brain_vault>/reviews/YYYY-Www.md`

If exists → ask whether to overwrite or merge.

Template:

```markdown
---
tags: [weekly-review]
week: 2026-W18
range: 2026-04-27 / 2026-05-03
updated: YYYY-MM-DD
---

# Week 2026-W18 Review

## 🎯 Wins
- ...

## 📚 Learnings
- ...

## 📝 Notes written this week
- [Title](relative/path.md) — 1-line summary
- ...

## 🔄 Open loops
- [ ] (3 days old) ...
- [ ] (5 days old) ...

## ⏭️ Next week
- ...

## 🌱 Promotion candidates
The following inbox items are >7 days old. Consider:
- `inbox/2026-04-25-vmagent-debug.md` → entities/vmagent.md or docs/monitoring/?
- ...
```

### 6. Offer follow-up actions

After writing, ask:

```
Weekly review written to brain/reviews/2026-W18.md.

Suggested follow-ups:
  1. Promote 2 inbox items → run `/split` for each
  2. 3 learnings could become docs/ pages → run `/ingest`
  3. Update project status in brain/projects/v1-ti-ops.md

Run any? (1/2/3/all/none)
```

### 7. Report

```
✅ Week 2026-W18 reviewed.
Daily logs: 5
Open loops: 4 (1 resolved this week)
Notes written: 3 in docs/, 7 in brain/
```

## Recurrence pattern

Weekly reviews are most valuable when consistent. Suggest the user:
- Schedule a recurring time (Sunday evening or Monday morning)
- Use `/loop` skill if they want Claude to remind them

## Forgotten-idea surfacing

The most underrated benefit of weekly review is **finding ideas you forgot**. When scanning daily logs, actively look for:
- Throwaway "this would be cool" lines
- Half-formed observations
- Bug reports without follow-up

Promote any of these into `brain/projects/` or `brain/entities/` if they're worth keeping alive.
