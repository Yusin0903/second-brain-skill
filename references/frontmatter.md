# Frontmatter Conventions

Frontmatter is YAML metadata at the top of every `.md` file. Obsidian, Dataview, and most static-site generators read it.

## Standard fields

### All notes

```yaml
---
tags: [topic1, topic2]      # Lowercase, hyphenated. Used for search and filtering.
updated: 2026-05-06         # ISO 8601 date. Updated on every edit.
---
```

### Brain notes (additional)

```yaml
---
tags: [kubernetes, debugging]
updated: 2026-05-06
created: 2026-04-15         # When the note was first written
status: active              # active | dormant | archived
project: v1-ti-ops          # If tied to a project (optional)
people: [alice, bob]        # If tied to specific colleagues (optional, private only)
---
```

### Daily notes

```yaml
---
tags: [daily]
updated: 2026-05-06
mood: focused               # Optional. Track your energy/state.
---
```

### Weekly reviews

```yaml
---
tags: [weekly-review]
week: 2026-W18
range: 2026-04-27 / 2026-05-03
updated: 2026-05-04
---
```

### Inbox / ingested

```yaml
---
source: https://example.com/post
author: Author Name
published: 2026-05-01
ingested_via: /ingest
tags: [topic]
updated: 2026-05-06
---
```

### Entity notes (Zettelkasten-style)

```yaml
---
tags: [tool, monitoring]
updated: 2026-05-06
type: tool                  # tool | concept | system | person
maturity: stable            # rough | refined | stable
---
```

### Project notes

```yaml
---
tags: [project, monitoring]
updated: 2026-05-06
status: active              # active | paused | done
started: 2026-03-15
---
```

## Tagging rules

- **Lowercase, hyphenated**: `kubernetes-operator`, not `KubernetesOperator` or `kubernetes_operator`
- **Match folder topic**: a note in `docs/aws/` should have `aws` in tags
- **Don't over-tag**: 2-5 tags per note is healthy
- **Hierarchical**: use `aws/iam`, `aws/lambda` if your tag tree benefits from nesting (Obsidian supports this)

## Auto-update behavior

The `updated:` field should reflect the last meaningful edit. The skill commands:

- `/today` → updates `updated:` to today on the daily file
- `/split` → updates `updated:` on each touched file
- `/ingest` → sets `updated:` to today on the new note
- `/lint` → flags `updated:` >30 days behind file mtime

## Why this matters

Frontmatter is your **query layer**. Tools that consume it:

- **Obsidian Dataview**: query notes by tags, dates, status (`TABLE FROM #monitoring WHERE status = "active"`)
- **Static site generators**: Docusaurus, Quartz, Hugo all use frontmatter for metadata
- **Custom scripts**: easy to grep `^tags:` to build a topic index

Skipping frontmatter means losing all of the above. `/lint` will nag you.
