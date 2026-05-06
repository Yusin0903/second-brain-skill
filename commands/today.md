---
description: Append today's work log to brain/daily/YYYY-MM-DD.md.
---

# /today — Daily Work Log

Capture what you did, learned, and got stuck on today.

## Steps

### 1. Load config

Read `~/.config/second-brain/config.json`. If missing → `/second-brain-setup`.

### 2. Resolve today's date

`YYYY-MM-DD` in user's local timezone.

### 3. Open or create

Path: `<brain_vault>/daily/YYYY-MM-DD.md`

If the file exists → **append** to it. Never overwrite.

### 4. Gather content

If user provided text in the command, use it. Otherwise ask (in their language):

- 今天做了什麼？ / What did you work on today?
- 遇到什麼問題？怎麼解決的？ / Any blockers? How did you solve them?
- 學到什麼新東西？ / What did you learn?
- 有什麼還沒解決的？ / Any open loops?

### 5. Write log

Standard structure (create H1 if new file, otherwise append a `## ⏰ HH:MM` section):

```markdown
# YYYY-MM-DD (Day-of-week)

## 工作內容 / Work
- ...

## 問題 / 解法 / Problems & Solutions
- ...

## 學到的東西 / Learnings
- ...

## Open Loops
- [ ] ...
```

If appending mid-day:

```markdown
## ⏰ HH:MM
- additional notes
```

### 6. Update project context (optional)

If today's work touched a project tracked in `brain/projects/`:
- Show the user which projects were mentioned
- Ask whether to update the project's status in `brain/projects/<name>.md`
- If yes, append a dated entry to the project's "Recent activity" section

### 7. Frontmatter

Ensure the file has:

```yaml
---
tags: [daily]
updated: YYYY-MM-DD
---
```

### 8. Report

```
✅ Logged to brain/daily/YYYY-MM-DD.md (+N lines)

Open loops carried forward: 2
Projects touched: v1-ti-ops, vault-migration

Tomorrow: run `/today` again, or `/weekly` on Sunday to review.
```

## Open loops

When user adds an open loop (`- [ ]`), check whether the same loop already exists in:
- Yesterday's daily note
- Open loops from older notes (last 7 days)

If duplicate → mention it and ask if they want to consolidate.

## Privacy

Daily notes are **always private** — they go to `brain/`, never to `docs/`.
Names of colleagues, internal systems, JIRA tickets are fine here.
