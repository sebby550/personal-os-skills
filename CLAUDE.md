# CLAUDE.md

Public repository of Claude Code skills for Obsidian workflows.

## Project Overview

This repo is a **Claude Code skills marketplace** for Personal OS / Obsidian workflows. It contains reusable Claude Code skills that connect Claude to local tools like Granola, Wispr Flow, TaskNotes, NotebookLM, and Claude's own session history — all synced into an Obsidian vault.

**Tech stack:**
- Python 3.11+ (all scripts; no pip deps allowed — scripts must be self-contained)
- Shell/bash (sync-claude-sessions executable)
- Obsidian vault integrations (Dataview plugin, TaskNotes plugin)
- Local data sources: SQLite, JSON cache, JSONL (no external APIs where avoidable)
- QMD (`@tobilu/qmd`) for local BM25 search — requires Node >= 22 or Bun >= 1.0
- Optional: `networkx`, `pyvis` for graph visualization; `playwright` for NotebookLM

**Available skills:**
| Skill | Purpose |
|-------|---------|
| `granola` | Sync Granola meeting notes → Obsidian |
| `wispr-flow` | Analyze voice dictation stats from Wispr Flow SQLite DB |
| `tasknotes` | Manage Obsidian tasks via TaskNotes HTTP API (port 8080) |
| `notebooklm` | Import NotebookLM notebooks → Obsidian knowledge graph |
| `recall` | Load context from vault memory across sessions (temporal/topic/graph) |
| `sync-claude-sessions` | Export Claude Code conversations → Obsidian markdown |

## Style & Conventions

- **No external pip dependencies** in scripts — keep them self-contained
- **Auto-discover paths** — never hardcode absolute paths; resolve relative to home or env vars
- **Template-based output** — use `templates/` for Obsidian markdown with frontmatter
- **Wikilinks** for cross-referencing in vault output (`[[Note Name]]`)
- Skill names are **kebab-case** (e.g. `sync-claude-sessions`)
- Plugin entries in `marketplace.json` use the pattern `<skill-name>-skill`

## Running & Testing

There is no top-level test runner. Each skill's scripts are standalone. To test a script manually:

```bash
python3 skills/<skill-name>/scripts/<script>.py [args]
```

For `tasknotes`, ensure the TaskNotes Obsidian plugin is running with HTTP API enabled on `http://localhost:8080/api`.

For `recall` and `sync-claude-sessions`, QMD must be installed and collections configured per `docs/memory-skills-setup.md`.

---

## Repo Structure

```
personal-os-skills/
├── .claude-plugin/
│   └── marketplace.json    # Plugin registry
├── skills/
│   └── <skill-name>/       # One folder per skill
│       ├── SKILL.md        # Required
│       ├── scripts/        # Optional
│       └── templates/      # Optional
├── docs/
├── README.md
└── CLAUDE.md
```

## Skill Folder Format

Each skill folder must contain:

```
<skill-name>/
├── SKILL.md                # Required: frontmatter with name + description
├── scripts/                # Optional: Python/bash scripts
└── templates/              # Optional: output templates
```

**SKILL.md frontmatter:**
```yaml
---
name: <skill-name>
description: One-line description. Include trigger phrases.
---
```

## Publishing a Skill

**Procedure:**

1. Copy skill folder to `skills/`
   ```bash
   cp -r <source-path>/<skill-name> skills/
   ```

2. Add to `marketplace.json` plugins array:
   ```json
   {
     "name": "<skill-name>-skill",
     "description": "What this skill does",
     "source": "./",
     "strict": false,
     "skills": ["./skills/<skill-name>"]
   }
   ```

3. Add row to README.md skills table:
   ```markdown
   | [<skill-name>](skills/<skill-name>/) | Description | Resources |
   ```

4. Commit and push

## Checklist

Before committing, verify consistency:

- [ ] Skill folder exists in `skills/`
- [ ] SKILL.md has valid frontmatter (name, description)
- [ ] Scripts are self-contained (no external pip dependencies)
- [ ] Entry added to `marketplace.json` plugins array
- [ ] Row added to README.md skills table
- [ ] All three locations match (skills/, marketplace.json, README.md)
