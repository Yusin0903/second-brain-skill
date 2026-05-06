# Troubleshooting — Common Gotchas

Real issues encountered when using the second-brain skill.

## Setup issues

### "Config file not found"

Run `/second-brain-setup`. The skill writes to `~/.config/second-brain/config.json`. If you have a non-standard `XDG_CONFIG_HOME`, the skill respects it.

### "Vault path doesn't look like an Obsidian vault"

The skill checks for `.obsidian/` directory. To force-accept a path that isn't an Obsidian vault yet, the skill will offer to initialize it (creates an empty `.obsidian/` so Obsidian recognizes the folder).

### Brain and Docs are the same path

Allowed. The skill uses `brain/` and `docs/` as subfolders within the same vault. CLAUDE.md will be generated at the vault root.

## Command issues

### `/today` overwrote my morning notes

It shouldn't. `/today` always **appends**. If this happened, file a bug — and check whether you accidentally ran `/split` or wrote a fresh file via `Write` tool. The skill's `today.md` instructions explicitly say "If the file exists → append. Never overwrite."

**Recovery**: Obsidian has a file recovery feature. Check `Settings → File recovery` or restore from `.obsidian/backup/` if available.

### `/split` keeps putting everything in `brain/inbox/`

This is the **safe default**. If you want more aggressive routing, be more explicit:

- Mention the project name → routes to `projects/`
- Mention "this is general / evergreen" → suggests `docs/`
- Provide a URL → uses `/ingest`'s flow instead

### `/ingest` of the same URL twice creates duplicates

It shouldn't. The skill greps for `source: <url>` in frontmatter before writing. If you got a duplicate, the original may have been moved/renamed. Run `/lint` to detect duplicates.

### `/weekly` says "no daily logs found"

Check:
1. Is `brain_vault` path correct in config?
2. Are your daily files named `YYYY-MM-DD.md`? (Not `YYYY/MM/DD.md` or `2026-W18-Mon.md`)
3. Is the date range you're querying actually populated?

### `/lint` is slow

For vaults >500 notes, full lint can take minutes. Use:

- `/lint --quick` — skips broken-wikilink check (the slowest)
- `/lint --report-only` — no triage, just print

## Vault structure issues

### "I want a different folder structure"

The skill assumes `inbox/`, `daily/`, `projects/`, `entities/`, `reviews/`. If you want different names, edit the `vault_layout` section in your `~/.config/second-brain/config.json` (extend the schema yourself):

```json
{
  "vault_layout": {
    "inbox": "00-inbox",
    "daily": "01-daily",
    "projects": "02-projects",
    "entities": "03-entities",
    "reviews": "04-reviews"
  }
}
```

The skill commands read this and adjust paths.

### "I want to use Obsidian Templater"

Compatible. Templater syntax `<% tp.date.now() %>` won't conflict with the skill's commands. The skill produces literal markdown — your templater filters can post-process it.

### "I have multiple brain vaults (work, personal)"

The skill supports one config = one pair of vaults. To switch contexts, you can:

1. Maintain multiple configs: `~/.config/second-brain/work.json`, `~/.config/second-brain/personal.json`
2. Symlink the active one to `config.json`
3. Or set `SECOND_BRAIN_CONFIG=/path/to/profile.json` env var (the skill reads this if set)

## Privacy issues

### "I accidentally pushed brain/ to a public repo"

Stop. Immediately:

1. `git filter-repo --path brain --invert-paths` (or BFG Repo-Cleaner)
2. Force-push to remove from history
3. Rotate any secrets that were exposed
4. Add `brain/` to `.gitignore`

The skill's CLAUDE.md template includes `.gitignore` recommendations. Check that they're applied.

### "Should brain/ be encrypted at rest?"

Recommended for sensitive content. Options:

- macOS: store in encrypted disk image or FileVault-encrypted home
- Cross-platform: use [age](https://age-encryption.org/) for at-rest encryption of selected files
- Cloud sync: avoid syncing `brain/` to public cloud; use end-to-end encrypted sync (Obsidian Sync, Cryptomator, or self-hosted)

## Integration issues

### "Obsidian doesn't see my new notes"

Obsidian indexes on file watch. If you wrote files while Obsidian was closed, sometimes the index lags. Force re-index: `Settings → Files & Links → Reindex vault`.

### "Backlinks not showing in Obsidian"

Wikilinks (`[[name]]`) need exact filename match (without `.md`). Markdown links (`[text](path.md)`) need correct relative path. Obsidian's backlinks pane only shows wikilink-style links by default.

### "Git status shows .obsidian/workspace.json constantly changing"

Add to `.gitignore`:

```
.obsidian/workspace.json
.obsidian/workspace-mobile.json
.obsidian/cache
.DS_Store
```

The skill's setup will offer to add these.

## Reporting bugs

Issues, feature requests, or workflow ideas: file at the skill's GitHub repo. Include:

- Skill version (in `~/.config/second-brain/config.json` → `version`)
- Vault size: `find <brain_vault> -name "*.md" | wc -l`
- Command that failed
- Expected vs actual behavior
