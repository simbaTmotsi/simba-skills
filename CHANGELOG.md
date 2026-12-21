# Changelog

## 0.3.5 (2026-12-21)

- Version number only. Same content as 0.3.1; versions 0.3.2 to 0.3.4 were test builds for the plugin directory's checks and were never released.

## 0.3.1 (2026-12-21)

Wording changes for the plugin directory's automatic policy check. No skill contacts a network or asks you to install anything.

- **server-maintenance**: the optional ntfy push alerts are gone. Failures and disk warnings go to the system log.
- **lint-project-skills**: drift checks use a full upstream checkout that you provide, instead of cloning one.
- **audit-claude-settings**: says it needs `jq` and stops if it is missing, instead of asking you to install it.
- **report-skill-failure**: asks whether your copy of the skill is the latest, without naming an update command.

## 0.3.0 (2026-12-21)

- **Skills ship no scripts.** The plugin directory counts scripts that a skill extracts and runs as local code, which only Verified publishers may ship, even when stored as Markdown. The seven helper scripts are gone:
  - **audit-claude-settings** scans and edits settings with short `jq` and `sed` commands, still masking secrets and removing rules by id.
  - **lint-project-skills** applies its checks with the agent's own tools, and classifies drifted copies with a few `git` commands.
  - **server-maintenance** is now a runbook. It inspects the server read-only and gives you the backup, restore test, disk alert and Docker cleanup commands and crontab lines to install yourself.
- `scripts/check.py` refuses `scripts/` folders in skills and any step that extracts code or makes it executable.

## 0.2.1 (2026-12-10)

- **report-skill-failure** no longer contacts GitHub. It stopped fetching upstream files and posting through `gh`: it writes the draft, and you check for duplicates and post it yourself. This follows the directory rule against pulling instructions from external sources.
- **lint-project-skills**: confirm the upstream URL before cloning it for drift checks, and treat the clone as data only.

## 0.2.0 (2026-11-14)

- **Layout:** the plugin now lives in `plugin/`, so the folder submitted to the Claude plugin directory holds only skills, docs and the manifest. Repo tooling stays at the root.
- **Helper scripts ship as Markdown.** The seven scripts used by `server-maintenance`, `audit-claude-settings` and `lint-project-skills` are now `scripts/<name>.md` files. Each skill extracts them byte for byte with one `awk` command into a directory the user owns (never `/tmp`) before running them, so you can read every line first. Behaviour is unchanged.
- CI checks that `plugin/` holds only allowed file types, and parses and shellchecks the embedded scripts.

## 0.1.1 (2026-11-13)

- **report-skill-failure**: quote the description so YAML parsers read it correctly.
- Contributor instructions moved to `AGENTS.md` (imported by `.claude/CLAUDE.md`), so the plugin root no longer ships a `CLAUDE.md`.
- CI now fails on unquoted frontmatter values that contain `: ` or ` #`.

## 0.1.0 (2026-11-13)

First release.

- **production-safe-loops**: checks what a test suite, repro loop, migration or import will write to, and refuses to run it against production.
- **lint-project-skills**: finds skills and subagents that never load, risky skills missing a manual-only guard, drifted copies of upstream skills, and name collisions.
- **report-skill-failure**: drafts compliant bug reports for mattpocock/skills, and never posts without the user's yes.
- **safe-deploy**: production deploys with pre-flight checks, a database backup, verification and a rollback note.
- **server-maintenance**: Postgres backups with restore tests, disk alerts, Docker cleanup and a hardening review.
- **audit-claude-settings**: finds credentials and risky rules in Claude Code permission settings, and removes the ones you approve.
- Eval suite in `evals/`, contribution rules, and CI checks for structure, hidden Unicode, download-and-run patterns, hard-coded URLs and leaked secrets.
