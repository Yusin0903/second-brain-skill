---
description: Scan vault for orphan notes, stale inbox, missing frontmatter, and unresolved open loops.
---

# /lint — Vault Health Check

Find rot in your second brain before it spreads.

## Steps

### 1. Load config

Read `~/.config/second-brain/config.json`.

### 2. Run all checks in parallel

#### Check A: Stale inbox (>14 days)

```bash
find <brain_vault>/inbox -name "*.md" -mtime +14
```

For each → suggest: promote to entities/projects/docs, or archive.

#### Check B: Orphan notes

A note is **orphan** if no other note links to it via `[[wikilink]]` or `[markdown](link)`.

```bash
# For each .md in brain/entities and brain/projects:
#   grep -r "[[<filename-without-ext>]]" <brain_vault> <docs_vault>
#   if no match → orphan
```

Daily notes and inbox notes are exempt (they're terminal by design).

#### Check C: Missing frontmatter

Every note in `brain/` should have `tags:` and `updated:`. Scan the first 10 lines of each `.md` for `---` block. Flag missing ones.

#### Check D: Stale open loops

In `brain/daily/`, find `- [ ]` items that:
- First appeared >7 days ago
- Are not present in any note newer than 3 days

These are "dropped balls". Surface them.

#### Check E: Broken wikilinks

For every `[[link]]` in the vault, check whether the target exists. Report broken ones.

#### Check F: Update-time drift

Notes where the `updated:` frontmatter is more than 30 days behind the file's mtime — frontmatter is lying about when it was last touched. Suggest fix.

#### Check G: Duplicate titles

Two notes with the same H1 title in different paths — possibly accidental fork.

### 3. Produce report

```markdown
# 🩺 Vault Health Report — YYYY-MM-DD

## ⚠️ Stale inbox (>14 days) — 3 items
- `inbox/2026-04-10-rust-async.md` (26d) → suggest entities/rust.md?
- ...

## 🌑 Orphan notes — 5
Notes nobody references. Either link them in or archive:
- `entities/some-tool.md` (12d untouched)
- ...

## 📭 Missing frontmatter — 2
- `projects/legacy-migration.md`
- `entities/foo.md`

## 🪂 Dropped open loops (>7d, no follow-up) — 4
- "Investigate VPC peering issue" (daily/2026-04-20.md, 13d)
- ...

## 💔 Broken wikilinks — 1
- `daily/2026-05-01.md` references `[[deleted-note]]`

## 🕰️ Stale frontmatter — 0
## 👯 Duplicate titles — 0

## Summary
Total notes scanned: 142
Issues found: 15
Health score: 89/100
```

### 4. Offer triage

Ask the user:

```
Triage what?
  1. Stale inbox items (interactive — one by one)
  2. Orphan notes (suggest links to add)
  3. Add missing frontmatter (auto-fix)
  4. Drop or carry forward open loops
  5. Fix broken wikilinks (ask for replacement target)
  6. All
  7. Skip — just show report
```

For each interactive triage, show context and propose specific actions. Apply only with confirmation.

### 5. Auto-fix safety

Auto-fixable without confirmation:
- ✅ Adding default frontmatter (`tags: []`, `updated: <today>`) to notes that have NO frontmatter at all

Requires confirmation:
- ❌ Anything else (moving files, deleting, modifying body)

## Output options

`/lint --report-only` — just print the report, don't offer triage
`/lint --quick` — skip Check E (broken wikilinks) which is slow on large vaults
`/lint --fix-frontmatter` — auto-add default frontmatter to all notes that lack it

## Performance

For vaults > 500 notes, processing all checks may be slow. Consider:
- Run checks one at a time
- Cache results in `~/.cache/second-brain/lint-<date>.json` for incremental re-runs
