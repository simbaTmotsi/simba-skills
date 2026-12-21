---
name: audit-claude-settings
description: Audit Claude Code permission settings for leaked credentials, stale temp-path rules, risky allow rules and rule pile-up, then clean up what you approve.
disable-model-invocation: true
---

# Audit Claude Settings

Every "Yes, and don't ask again" adds an exact command to an allow list. After a few months the list holds hundreds of one-off rules, and some of them carry whatever was on the command line: passwords, bearer tokens, database URLs, scripts in `/tmp`. This skill finds those rules, shows them to the user with secrets masked, and removes only what the user approves.

Nothing is changed without an explicit yes. Broadening a permission is never done here, only proposed.

## Files in scope

- `~/.claude/settings.json` (user)
- `.claude/settings.json` (project, usually committed to git)
- `.claude/settings.local.json` (project, personal, usually gitignored)

Ask which of these to audit; default to all that exist. Managed (enterprise) settings are out of scope: report them if found, never edit them.

Each file may hold `permissions.allow`, `permissions.ask`, `permissions.deny` and `permissions.additionalDirectories`. Audit all four.

## Tools

Everything below is done with `jq` and `sed`, one ordinary command at a time. Check `jq --version` first. If `jq` is missing, ask the user to install it (their package manager's `jq` package) before going on. Without it you may still list rules with `grep -n '"' <file>` piped through the mask below, but do not edit the file: removal waits for `jq`.

**The mask.** Every command that prints rule text ends with this `sed` filter (one command, split over lines for reading). It replaces each secret-shaped value with `<masked>`, using the patterns described in [CATEGORIES.md](CATEGORIES.md):

```bash
sed -E -e 's/([A-Za-z0-9_]*(PASSWORD|PASSWD|PWD|TOKEN|SECRET|API_?KEY|ACCESS_?KEY|password|passwd|token|secret|api_?key|access_?key)[A-Za-z0-9_]*[[:space:]]*=[[:space:]]*[\"]*)[^[:space:]"]+/\1<masked>/g' \
  -e 's/(--(password|passwd|token|api-key|apikey|secret)[= ][\"]*)[^[:space:]"]+/\1<masked>/g' \
  -e 's/((mysql|mariadb|mysqldump)[^|;&]*[[:space:]]-p)[^[:space:]"]+/\1<masked>/g' \
  -e 's/(([Aa]uthorization:[[:space:]]*([Bb]earer|[Bb]asic|[Tt]oken)|[Xx]-[Aa]pi-[Kk]ey:|[Pp]rivate-[Tt]oken:)[[:space:]]*)[^[:space:]"]+/\1<masked>/g' \
  -e 's/([[:space:]]-u[[:space:]]+[\"]*[^:[:space:]"]+:)[^[:space:]"@]+/\1<masked>/g' \
  -e 's#([a-z][a-z0-9+.-]*://[^:/[:space:]@"]+:)[^@[:space:]"]+@#\1<masked>@#g' \
  -e 's/(ghp_|gho_|ghs_|github_pat_|glpat-|sk-|xox[abpr]-|AKIA)[A-Za-z0-9_-]{8,}/\1<masked>/g' \
  -e 's#([=:][[:space:]]*[\"]*)[A-Za-z0-9+_-][A-Za-z0-9+/_-]{19,}=*#\1<masked>#g'
```

Below, `| <mask>` means "pipe through that exact command". The mask stops at whitespace, so a single-quoted value with a space in it (`PASSWORD='two words'`) is only partly masked: if text that looks like the rest of a value follows `<masked>`, treat that whole rule as a secret and describe it instead of quoting it.

## Rules for handling secrets

- **Never `cat`, `Read` or otherwise print a settings file whole,** and never print rule text without the mask. That copies every secret into the transcript.
- When you quote a rule, quote the masked form. Never echo a secret back, even to confirm it.
- Removal is by rule id (for example `allow:117`), so you never need to type the secret.

## Procedure

1. **Back up.** For each file in scope, copy it beside itself with a timestamp, keeping permissions:
   `cp -p settings.json settings.json.bak-$(date +%Y%m%d-%H%M%S)`
   Tell the user where the backups are. The backups contain the same secrets, so they get deleted (or kept off any shared disk) once the user is happy.
2. **List.** For each file, print the counts, then every rule with its id, masked:
   `jq '.permissions | map_values(length)' <file>`
   `jq -r '.permissions // {} | to_entries[] | select(.value | type == "array") | .key as $k | .value | to_entries[] | "\($k):\(.key)  \(.value | tostring | gsub("\n"; "\\n"))"' <file> | <mask>`
   Ids are `<list>:<index>`, for example `allow:117` or `additionalDirectories:0`. If `jq` reports invalid JSON, say so and stop for that file.
3. **Classify.** Read the masked list and sort each rule into the categories in [CATEGORIES.md](CATEGORIES.md), applying the detection rules there. Two checks need a command:
   - Stale paths: for the temp or scratchpad paths you saw, run `for p in <path> <path>; do [ -e "$p" ] || echo "gone: $p"; done`.
   - One-off pile-up: count exact `Bash(...)` rules by first word:
     `jq -r '.permissions.allow // [] | to_entries[] | select(.value | startswith("Bash(") and (contains("*") | not) and (length > 65 or test("&&|;|\\||<<|\n"))) | "allow:\(.key)  \(.value[5:] | split(" ")[0])"' <file> | <mask>`
   Drop obvious false positives (a rule that mentions `token` as a word, or a long build target masked by the opaque-string pattern) and say which you dropped and why.
4. **Present the report** grouped by category, most dangerous first:
   1. Credentials in rules
   2. Executes from a world-writable directory
   3. Over-broad `additionalDirectories`
   4. Temp or scratchpad paths that no longer exist
   5. One-off exact-command pile-up (counts per command, not every rule)

   For each group give the ids, masked rules and a one-line reason. End with totals: rules per file, flagged per category.
5. **Ask what to remove.** Offer sensible batches ("all credential rules", "all stale temp paths") and let the user strike individual ids. Wait for an explicit answer.
6. **Remove.** First re-print the chosen entries to confirm the ids still point at them: `jq -r '.permissions.allow[117,203]' <file> | <mask>`. Then write a copy beside the original (the `cp -p` keeps its permissions), validate it, and move it over:
   `cp -p <file> <file>.tmp-audit && jq 'del(.permissions.allow[117,203], .permissions.additionalDirectories[0])' <file> > <file>.tmp-audit && jq empty <file>.tmp-audit && mv <file>.tmp-audit <file>`
   Put every id for one file in a single `del(...)`, so earlier deletions do not shift later indexes. `jq` writes 2-space indentation: if the user's file used different formatting, say that the diff will show whitespace changes.
7. **Validate.** Run `jq empty <file>` and the counts command again: each list must have shrunk by exactly the number removed. Re-list (step 2) to confirm the removed rules are gone. If anything is off, restore from the backup and stop.
8. **Rotate.** If any credential rule was found, say plainly: **deleting the rule does not un-leak the secret.** It sat in plaintext on disk, possibly in backups, and possibly in session transcripts under `~/.claude/projects/`. Every such credential must be rotated at its source (new password, revoked token). List which services the user needs to rotate, by kind ("a database password", "an API token for the deploy service"), not by value.
9. **Check git.** If a flagged rule lived in a committed `.claude/settings.json`, run `git log -p --follow -- .claude/settings.json | <mask>` to see whether it was ever committed and pushed. If it was, rotation is mandatory and history rewriting is the user's decision.

## Optional: consolidation proposal

If the one-off pile-up is large, propose (do not apply) a handful of wildcard rules that would cover the read-only majority, for example `Bash(git log:*)` or `Bash(ls:*)`. State the trade-off: each wildcard grants more than the exact rules it replaces. Never propose wildcards for interpreters, shells, package managers that run scripts, `ssh`, `curl` to arbitrary hosts, or anything under `/tmp`. Only after the user picks specific wildcards, add those and remove the exact rules they cover, in one approved edit.

## Point out the other lists

Remind the user that settings also support `permissions.deny` (always blocked) and `permissions.ask` (always prompts). As far as the docs describe, deny is checked first, then ask, then allow. A good outcome of this audit is often a short deny list, for example reads of `.env` files or `Bash(rm -rf:*)`, rather than a longer allow list.

## Done when

- Backups exist and the user knows where.
- The user approved every removal, and each edited file parses.
- The rotation reminder was given for every credential found, even ones the user chose not to remove.
