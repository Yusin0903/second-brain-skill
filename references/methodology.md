# Methodology — PARA + Zettelkasten

This skill blends two well-known knowledge management methods.

## PARA (Tiago Forte)

**P**rojects · **A**reas · **R**esources · **A**rchive

Action-oriented. Organizes information by **how soon you'll act on it**.

| PARA | Maps to in this skill |
|---|---|
| **Projects** (active, time-bound goals) | `brain/projects/` |
| **Areas** (ongoing responsibilities) | `brain/entities/` (when an entity represents an area), implicit in tags |
| **Resources** (reference material) | `docs/`, `brain/entities/`, ingested inbox |
| **Archive** (finished projects, dormant areas) | `brain/archive/` (user-managed, not auto-created) |

PARA's strength: **clear actionability**. You always know what's "live" vs "reference".

## Zettelkasten (Niklas Luhmann)

Atomic notes (one idea per note) connected via dense bidirectional links. Insight-oriented.

| Zettelkasten | Maps to in this skill |
|---|---|
| **Fleeting notes** (raw thoughts) | `brain/inbox/`, `brain/daily/` |
| **Literature notes** (notes on what you read) | `brain/inbox/`, ingested via `/ingest` |
| **Permanent notes** (your refined ideas, atomic) | `brain/entities/`, polished `docs/` |

Zettelkasten's strength: **emergent insight** through linking.

## How they combine

PARA tells you **where to put the work**. Zettelkasten tells you **how to think about ideas**.

- A `brain/projects/v1-ti-ops.md` note (PARA) links out to many `brain/entities/*.md` notes (Zettelkasten atoms).
- An `entities/` note can be referenced from multiple projects — a single source of truth.
- When a project finishes, its links to entities/docs remain valuable as reference.

## The three-layer second brain (CODE)

Tiago Forte's CODE method:

1. **Capture** — frictionless intake (`/today`, `/ingest`, `/split`)
2. **Organize** (CODE → "O") — sort by actionability (PARA, our folder split)
3. **Distill** — progressive summarization (`/weekly` review)
4. **Express** — output in the world (your `docs/` vault becomes a public site)

This skill optimizes for **frictionless capture** and **scheduled distillation**, which are the two most-skipped steps in practice.

## Why "two vaults" specifically

The dual-vault design is deliberate. It enforces a hard psychological boundary:

| | Brain vault | Docs vault |
|---|---|---|
| **Audience** | Future-me (and Claude) | Anyone, including strangers |
| **Tone** | Stream-of-consciousness OK | Polished prose required |
| **Sensitivity** | Internal context, names, JIRA IDs | None — assume Google indexes it |
| **Lifecycle** | Heavy churn | Mostly grows |
| **Backup** | Private encrypted | Public git repo |

Without the boundary, people either:
- Self-censor everywhere (lose value of capture), or
- Accidentally publish private context.

## Anti-methodology

What this skill is **not**:

- ❌ Not a task manager. Use Todoist/Things/Linear for tasks.
- ❌ Not a calendar. Daily logs are retrospective, not prospective.
- ❌ Not a CRM. `entities/` for people is OK but kept light.
- ❌ Not opinionated about your `docs/` topic structure — that's yours.

## Recommended reading

- *Building a Second Brain* — Tiago Forte (PARA, CODE)
- *How to Take Smart Notes* — Sönke Ahrens (Zettelkasten in Obsidian-friendly form)
- *A System for Writing* — Bob Doto (modern Zettelkasten practice)
