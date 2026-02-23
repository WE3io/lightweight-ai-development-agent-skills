# Installation Guide

This repository stores five canonical skills in `skills/` and mirrors them into tool-specific discovery paths.

## Canonical source

- `skills/` is the only source of truth.
- Each skill lives in its own directory with `SKILL.md`.
- Do not edit mirrored copies directly.

## Tool discovery paths

Mirror `skills/` into these repo-scoped paths:

- `.claude/skills/`
- `.codex/skills/`
- `.cursor/skills/`
- `.gemini/skills/`

User-scoped install targets:

- `~/.codex/skills/`
- `~/.claude/skills/`
- `~/.cursor/skills/`
- `~/.gemini/skills/`
- `~/.gemini/antigravity/skills/`

## Deployment approach (opt-in)

Installation is opt-in: run the script when you want to refresh mirrors — not automatically on clone, CI, or deploy.

If copying by hand instead of using the script:

1. Read from `skills/`.
2. Copy each skill directory into each discovery path.
3. Preserve directory names exactly.
4. Do not use symlinks.
5. Do not delete or mutate files that were not created by this mirror operation.

## Scripted install

Run from this repository:

```bash
scripts/install-skills.sh --target /path/to/target-repo
```

Optional:
- `--scope repo|user|both` selects repo-scoped, user-scoped, or both target sets.
- `--dry-run` previews target paths and copy actions.
- `--skip-existing` avoids writing into existing skill directories.
- `--overwrite` replaces existing skill directories only after an interactive confirmation prompt.

> **Note:** `--target` defaults to the current working directory when omitted. Run the script from the root of this repository, or always pass `--target` explicitly to avoid installing into the wrong location.

Examples:

```bash
# Repo-scoped install (default)
scripts/install-skills.sh --target /path/to/target-repo

# User-scoped install
scripts/install-skills.sh --scope user

# Install both repo and user targets
scripts/install-skills.sh --scope both --target /path/to/target-repo
```

## Smoke test

Run the non-interactive smoke test suite:

```bash
scripts/test-install-skills.sh
```

This validates argument handling, dry-run path expansion, repo/user installs, skip-existing behavior, and target deduplication for `--scope both`.

## Overwrite backups and restore

When `--overwrite` is used and existing skill directories are present:

- The script prompts for confirmation before replacing anything.
- Existing skill directories are backed up to a temporary directory.
- The script prints a one-line restore command at the end, for example:

```bash
cp -R "/tmp/skills-backup.xxxxxx/." "/path/to/target-repo/"
```
