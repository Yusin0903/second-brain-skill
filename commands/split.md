---
description: Route content (provided or from current conversation context) into brain/ private or docs/ public vault.
---

# /split — Route Content to Brain or Docs

The **core verb** of the second-brain system. Decides whether content belongs in your private brain (work-in-progress, time-bound) or your public docs (evergreen, polished).

## Two entry points

### A. With argument: `/split <text or URL>`

User provides content directly (paste a chunk of text, a URL, or a file path).

### B. Without argument: `/split`

Analyze the **current conversation context** and extract the valuable parts. Useful at the end of a learning session ("I just spent an hour exploring X — capture it").

## Steps

### 1. Load config

Read `~/.config/second-brain/config.json`. If missing → run `/second-brain-setup` first.

### 2. Gather content

- **If argument provided**:
  - URL → use WebFetch to retrieve and convert to markdown
  - File path → Read the file
  - Plain text → use as-is
- **If no argument**:
  - Scan recent conversation messages
  - Identify discrete topics, decisions, learnings
  - Bundle into 1-N candidate notes (don't force everything into one note)

### 3. Classify each piece

For each candidate note, decide **brain** vs **docs** using these signals:

**→ Brain** (private):
- Mentions specific projects, people, internal systems, JIRA tickets
- Time-bound: "today I…", "this week we…", "this incident…"
- Work-in-progress, half-formed thoughts
- Personal reflections or feelings
- Context that only matters for ongoing work

**→ Docs** (public):
- Generally applicable knowledge (works for anyone)
- Evergreen: still true in 1 year
- No internal context needed to understand it
- Polished enough that you'd be comfortable showing it publicly
- Maps to an existing topic in `config.docs_topics`

**When unclear**: default to `brain/inbox/` and let `/weekly` promote it later.

### 4. Within brain, pick subfolder

| Subfolder | When |
|---|---|
| `daily/` | Today's work log → use `/today` instead |
| `projects/` | Tied to an ongoing project (ask user which one if ambiguous) |
| `entities/` | A tool, system, person, or concept worth its own page |
| `inbox/` | Raw capture, not yet processed |
| `reviews/` | Weekly review → use `/weekly` instead |

### 5. Within docs, pick topic

Match against `config.docs_topics`. If no match:
- Ask user to confirm a new topic, or
- Place in `brain/inbox/` for later processing

**Never create new docs/ files without explicit user confirmation.**

### 6. Show plan, get confirmation

Before writing, present a plan:

```
Found 3 pieces to split:

1. → brain/projects/v1-ti-ops.md (append)
   "VictoriaMetrics remote-write debugging notes from this session"

2. → brain/entities/vmagent.md (new)
   "Notes on vmagent's relabeling config"

3. → docs/monitoring/victoriametrics-remote-write.md (suggest new)
   "How VictoriaMetrics remote-write protocol works"
   ⚠️  Would create a new docs file — confirm?

Proceed? (y/edit/cancel)
```

### 7. Write notes

For each note:
- **Brain**: write or append with frontmatter (tags, updated)
- **Docs new file**: ONLY with explicit user confirmation, follow vault's existing conventions
- **Docs existing file**: only append at end with a clearly marked section, ask first

Always use wikilinks `[[entity-name]]` to connect related notes.

### 8. Report

List every file touched:

```
✅ Split complete:

Modified:
  brain/projects/v1-ti-ops.md (+24 lines)
Created:
  brain/entities/vmagent.md (1 new file)

Suggested for later (not written):
  docs/monitoring/victoriametrics-remote-write.md
  → run `/ingest` later if you want to formalize this
```

## Frontmatter for new brain notes

```yaml
---
tags: [topic1, topic2]
updated: YYYY-MM-DD
source: <url if from web>
project: <project name if from projects/>
---
```

## Anti-patterns

- ❌ Don't dump entire conversation into one giant inbox note — break into discrete topics
- ❌ Don't auto-create docs/ files — always confirm
- ❌ Don't lose source URLs when ingesting from the web
- ❌ Don't write to `daily/` or `reviews/` from `/split` — those have dedicated commands
