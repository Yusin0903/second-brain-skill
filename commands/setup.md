---
description: First-time setup for the second-brain skill. Configure vault paths and generate CLAUDE.md.
---

# /second-brain-setup — First-Time Setup

Initialize the second-brain skill by collecting vault paths and writing config.

## Steps

### 1. Welcome message

Print (in user's preferred language, default 中文 if locale is zh-*):

```
🧠 Second Brain Setup

This skill manages two Obsidian vaults:
- Brain vault (private): daily logs, projects, raw notes
- Docs vault (public): polished knowledge

Before continuing, please create two empty Obsidian vaults
(or use existing ones) and have their absolute paths ready.
```

### 2. Collect paths via AskUserQuestion

Ask the user for:

1. **Brain vault path** (private notes)
2. **Docs vault path** (public knowledge)
3. **Preferred language** for brain notes (zh-TW / zh-CN / en / ja)
4. **Existing docs/ topics** (optional, comma-separated, e.g. `aws,kubernetes,monitoring`)

If the user doesn't have a docs vault yet, allow them to set the same path as brain or skip — they can configure it later.

### 3. Validate paths

For each path:
- Check it exists and is a directory
- Check it looks like an Obsidian vault (has `.obsidian/` folder OR is empty/new)
- If invalid, ask again

### 4. Create vault structure

In **brain vault**, create (only if not exists):

```
brain/
├── inbox/         # with .gitkeep
├── daily/         # with .gitkeep
├── projects/      # with .gitkeep
├── entities/      # with .gitkeep
└── reviews/       # with .gitkeep
```

**Note**: If user's brain vault is itself the root (no `brain/` subfolder), skip the `brain/` prefix and create the subdirectories directly. Detect by checking whether the user's path ends in `brain` or contains `brain/`.

### 5. Write config file

Write to `~/.config/second-brain/config.json`:

```json
{
  "brain_vault": "/abs/path/to/brain",
  "docs_vault": "/abs/path/to/docs",
  "language": "zh-TW",
  "docs_topics": ["aws", "kubernetes"],
  "setup_date": "YYYY-MM-DD",
  "version": "1.0.0"
}
```

Create `~/.config/second-brain/` if it doesn't exist.

### 6. Generate CLAUDE.md in brain vault

Write to `<brain_vault>/CLAUDE.md` (only if not exists, otherwise ask before overwriting):

Use the template at `templates/CLAUDE.md.template` in this skill, substituting:
- `{{LANGUAGE}}` → user's chosen language
- `{{BRAIN_VAULT}}` → brain vault absolute path
- `{{DOCS_VAULT}}` → docs vault absolute path
- `{{DOCS_TOPICS}}` → comma-separated topics

### 7. Confirm

Print summary:

```
✅ Setup complete!

Brain vault:  /path/to/brain
Docs vault:   /path/to/docs
Language:     zh-TW
Topics:       aws, kubernetes, monitoring

Created files:
- ~/.config/second-brain/config.json
- /path/to/brain/CLAUDE.md
- /path/to/brain/{inbox,daily,projects,entities,reviews}/

Try these commands next:
  /today           Record today's work log
  /split           Route content to brain or docs
  /ingest <url>    Digest an article into your vault

Run /second-brain-setup again any time to reconfigure.
```

## Re-running setup

If config already exists, ask:
- Reconfigure paths (overwrites config)
- Update topics only
- Cancel

Never delete or modify existing vault content during reconfiguration.
