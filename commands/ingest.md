---
description: Digest external content (URL, file, or pasted text) into the vault. Summarize, tag, link to existing notes.
---

# /ingest — Digest External Knowledge

Take an external source (article, video transcript, PDF, paper, blog post) and integrate it into your vault.

## Steps

### 1. Load config

Read `~/.config/second-brain/config.json`.

### 2. Acquire source

- **URL** → `WebFetch` (or `WebSearch` if needed)
- **File path** (`.md`, `.pdf`, `.txt`) → `Read` (use `pages:` for large PDFs)
- **Pasted text** → use directly

Capture metadata:
- Source URL
- Title
- Author (if known)
- Publication date

### 3. Classify

Decide where it should live:

**→ docs/** when:
- Maps to an existing `config.docs_topics`
- Evergreen, generally applicable
- User has signaled they want to publish this

**→ brain/entities/** when:
- About a specific tool, library, or system
- Reference material for ongoing work

**→ brain/inbox/** when:
- Mixed/unclear topic
- "Read this later" capture

Default: `brain/inbox/` if uncertain.

### 4. Synthesize note

Produce a note with this structure:

```markdown
---
source: https://...
author: ...
published: YYYY-MM-DD
tags: [topic1, topic2]
updated: YYYY-MM-DD
ingested_via: /ingest
---

# {Title}

> Source: [{title}]({url}) by {author}, {published}

## TL;DR
{1-2 sentence summary}

## Key takeaways
- {3-5 bullets, the genuinely new ideas only}
- ...

## Quotes worth keeping
> "..."

## Connections
- Related to [[existing-note]] because...
- Contradicts [[other-note]] which says...
- Extends the idea in [[concept-note]]

## My take
{Optional: user's own commentary if they provided one}
```

### 5. Find connections

**Critical step**: don't write the note in isolation. Before saving:

- `Grep` the vault for keywords from the article (titles, key terms)
- For each match, ask: "is this genuinely related?"
- If yes, add to `## Connections` section as `[[wikilink]]`

This is what makes the second brain valuable — surfacing non-obvious links.

### 6. Filename

For brain notes:
- `brain/inbox/YYYY-MM-DD-{slug}.md`
- `brain/entities/{slug}.md`

For docs:
- `docs/<topic>/{slug}.md`
- **Confirm with user before creating new docs/ files**

Slug = lowercase title, hyphens, max 50 chars.

### 7. Show plan

```
Source: https://example.com/post
Title: "Understanding VictoriaMetrics Remote Write"
Suggested location: docs/monitoring/victoriametrics-remote-write.md

Found 3 connections in your vault:
- brain/projects/v1-ti-ops.md
- docs/monitoring/vmauth-vs-nginx.md
- brain/entities/vmagent.md

Proceed? (y/edit-location/cancel)
```

### 8. Write and report

```
✅ Ingested to docs/monitoring/victoriametrics-remote-write.md
Linked from 3 existing notes:
  - brain/projects/v1-ti-ops.md (+1 backlink)
  - docs/monitoring/vmauth-vs-nginx.md (+1 backlink)
  - brain/entities/vmagent.md (+1 backlink)
```

When adding backlinks to existing notes, append a `## Related` section if it doesn't exist, or add to existing one. **Never modify the body of an existing note** — only add to a clearly marked section.

## Anti-patterns

- ❌ Don't paraphrase the entire article — capture only the surprising/novel parts
- ❌ Don't lose the source URL — always preserve provenance
- ❌ Don't auto-create new `docs/` topics without asking
- ❌ Don't ingest the same URL twice — `Grep` for the URL first, offer to update existing note instead

## Idempotency

Before writing, check if the source URL is already in any frontmatter:

```bash
grep -r "source: <url>" <brain_vault> <docs_vault>
```

If found → ask: update existing note, or create new variant?
