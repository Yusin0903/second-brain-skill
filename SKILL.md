---
name: second-brain
description: Dual-vault Obsidian knowledge management system that splits content between a private "brain" vault (work logs, projects, raw notes) and a public "docs" vault (polished knowledge). Provides /split, /today, /weekly, /ingest, /lint commands. Use when the user wants to manage Obsidian notes, capture daily work logs, run weekly reviews, digest external articles into a knowledge base, or split current conversation context into structured notes.
---

# Second Brain — Obsidian Dual-Vault System

A knowledge management workflow that combines **PARA** (action-oriented) and **Zettelkasten** (insight-oriented) methods, splitting your second brain into two vaults:

- **Brain vault** (private): daily logs, project context, raw inbox, weekly reviews
- **Docs vault** (public): polished, evergreen knowledge organized by topic

## Quick start

When the user first invokes any command, check if `~/.config/second-brain/config.json` exists:

```json
{
  "brain_vault": "/absolute/path/to/private/vault",
  "docs_vault": "/absolute/path/to/public/vault",
  "language": "zh-TW",
  "docs_topics": ["aws", "kubernetes", "monitoring", "..."]
}
```

If config is missing or incomplete, run `/second-brain-setup` first.

## Commands

| Command | Purpose |
|---|---|
| `/second-brain-setup` | First-time setup. Asks for vault paths, generates config + CLAUDE.md |
| `/split [content]` | Routes content (or current conversation context) into brain/ or docs/ |
| `/today` | Append today's work log to brain/daily/ |
| `/weekly` | Generate weekly review from daily logs |
| `/ingest <url\|text>` | Digest external article into vault |
| `/lint` | Scan vault for orphan notes, stale inbox, missing frontmatter |

## Core philosophy

**Capture → Process → Retrieve** (the three-layer second brain):

1. **Capture** (frictionless inbox) — `/today`, `/ingest`, `/split` drop content fast
2. **Process** (weekly review transforms raw → usable) — `/weekly`, `/lint`
3. **Retrieve** (search + connections, not folders) — wikilinks, frontmatter tags

**Brain vs Docs decision rule** (used by `/split`):

- → **Brain** if: time-bound, project-specific, contains people/internal context, work-in-progress
- → **Docs** if: evergreen, generally applicable, polished, shareable publicly

When in doubt, write to `brain/inbox/` first. Promotion to `docs/` happens during `/weekly` review.

## Vault structure

See [references/vault-structure.md](references/vault-structure.md) for the full layout.

```
brain-vault/
├── inbox/      # Raw captures, < 14 days old
├── daily/      # YYYY-MM-DD.md work logs
├── projects/   # Per-project context
├── entities/   # Tools, systems, concepts
└── reviews/    # YYYY-WXX.md weekly reviews

docs-vault/
└── <topic>/    # User-defined topics (aws, kubernetes, ...)
```

## Frontmatter conventions

Every note in `brain/` should have:

```yaml
---
tags: [tag1, tag2]
updated: YYYY-MM-DD
---
```

Notes in `docs/` follow the existing convention of that vault. See [references/frontmatter.md](references/frontmatter.md).

## Language

All `brain/` notes use the user's preferred language (set in config). `docs/` notes preserve the existing language style of each file.

## Safety rules

- **Never delete existing notes** without explicit user confirmation
- **Never modify `docs/` content** unless user explicitly asks
- **Never overwrite a daily log** — append only
- Treat the user's vaults as sacred: write defensively

## Methodology references

- [references/methodology.md](references/methodology.md) — PARA + Zettelkasten integration
- [references/weekly-review.md](references/weekly-review.md) — Weekly review template
- [references/troubleshooting.md](references/troubleshooting.md) — Common gotchas

## Examples

See [examples/](examples/) for sample daily logs, weekly reviews, and ingested notes.
