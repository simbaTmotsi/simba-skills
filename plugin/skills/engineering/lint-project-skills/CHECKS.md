# Checks and fixes

Each check: how to detect it with Glob, Read, Grep and `ls`, its severity, and the fix to suggest. Apply a fix only after the user approves it. Severities: high, medium, low, nit.

Skip entries whose name starts with `.`. A root's kind comes from its last path component (`skills`, `agents` or `commands`). Its level is **personal** if it is under `~/.claude/`, otherwise **project**.

## Reading frontmatter

The file must start with a `---` line and have a closing `---` line. Between them, each top-level line is `key: value`; indented lines continue the previous key (block scalars `>`, `|`, `>-`, `|-` fold into one value). Strip surrounding quotes from values. Blank lines and `#` comments are fine. Anything else, such as an unindented line with no `key:`, is a parse failure. Everything after the closing `---` is the **body**.

## loose-file (high, will not load)

Detect: a regular file ending in `.md` (any case) directly in a `skills/` root, for example `.claude/skills/deploy.md`. Claude Code only discovers skills as `<name>/SKILL.md`, so this file is ignored.

Fix:

```bash
mkdir -p .claude/skills/deploy
git mv .claude/skills/deploy.md .claude/skills/deploy/SKILL.md   # plain mv outside git
```

Then make sure it has frontmatter with `name: deploy` and a `description`. If the user meant it as a slash command rather than a skill, `.claude/commands/deploy.md` is the legacy alternative; ask which they want.

## missing-skill-md (high, will not load)

Detect: a folder in a `skills/` root with no file named exactly `SKILL.md`. Common causes: `skill.md` or `Skill.md` (wrong case; `ls` the folder, since a case-insensitive search may hide this), the file one level too deep, or a folder of reference files with no entry point.

Fix: rename to exactly `SKILL.md`, or move it up a level. If the folder is not a skill, suggest moving it out of the skills directory.

## bad-frontmatter (medium)

Detect: `SKILL.md` or an agent file fails the rules in "Reading frontmatter" (no opening `---`, no closing `---`, or an unparsed line). Fix the YAML; the commonest cause is an unquoted description containing `: `. Quote the value. Still run the remaining skill checks on whatever fields did parse.

## name-mismatch (low) / bad-name (nit)

Detect: frontmatter `name` is set and differs from the folder name (name-mismatch). The effective name (frontmatter `name`, else the folder name) does not match `^[a-z0-9]+(-[a-z0-9]+)*$` or is longer than 64 characters (bad-name).

A mismatch means the name the user types and the folder they edit disagree. Fix: change the frontmatter `name` to the folder name (renaming the folder instead changes how the skill is invoked: ask). For bad-name, suggest lowercase letters, digits and single hyphens.

## no-description (medium) / long-description (nit)

Detect: `description` missing or empty after folding block lines, or longer than 1024 characters.

The description is how the model decides to use a skill. Missing or empty means it is unlikely ever to be picked. Over 1024 characters exceeds the Agent Skills spec limit, and long descriptions may be cut short in the skill listing. Fix: propose a rewrite in the form "What it does. Use when ...", and let the user edit it.

## risky-no-guard (medium)

Detect: only for skills whose frontmatter lacks `disable-model-invocation: true`. Search the body case-insensitively (Grep with `-i` on the `SKILL.md`, then ignore hits inside the frontmatter) for each pattern below, and note which labels hit:

- deploy: `\bdeploy(s|ing|ment)?\b`
- production: `\bprod(uction)?\b`
- git push: `\bgit\s+push\b`, `\bpush\s+--force\b`, `--force-with-lease`
- publish: `\b(npm|pnpm|yarn|cargo|twine|gem|poetry)\s+publish\b`
- kubernetes write: `\bkubectl\s+(apply|delete|rollout|scale)\b`, `\bhelm\s+(upgrade|install|uninstall)\b`
- infra apply: `\bterraform\s+(apply|destroy)\b`, `\bpulumi\s+up\b`
- destructive SQL: `\bDROP\s+(TABLE|DATABASE|SCHEMA)\b`, `\bTRUNCATE\b`, `\bDELETE\s+FROM\b`
- rm -rf: `\brm\s+-[a-z]*r[a-z]*f`, `\brm\s+-[a-z]*f[a-z]*r`
- migration: `\bmigrat(e|ion)s?\b`
- sends outward: `\bsend(s|ing)?\s+(an?\s+)?(email|e-mail|message|slack|sms|notification)`, `\bwebhook\b`, `\bpost\s+to\s+slack\b`
- remote host: `\bssh\s+\S+@`, `\bscp\s`, `\brsync\s.*:`

A hit is only a candidate: read the skill and report it only if it really deploys, touches production, deletes or migrates data, pushes or force-pushes, publishes packages, sends email, chat messages or webhooks, or acts on a remote host. Without the guard the model may decide to run it on its own.

Fix: add the line to the frontmatter:

```yaml
---
name: deploy-prod
description: Deploy the app to production.
disable-model-invocation: true
---
```

Tell the user it will now run only when they type `/deploy-prod`. If the repo also ships `agents/openai.yaml` files, the matching setting there is `policy: allow_implicit_invocation: false`.

## name-collision (medium)

Detect: collect every name across all roots in scope: each skill's effective name (note `(symlink)` if the folder is a symlink), each legacy command's file name without `.md`, and each agent's frontmatter `name` (else its file name without `.md`). Agents form their own namespace; skills and commands share one. Any name seen more than once is a collision.

Report which one wins. Per the Claude Code docs: enterprise-managed beats personal, personal beats project, and a skill beats a legacy command of the same name. Plugin skills are namespaced and do not collide. Fix: rename the one the user wants to keep both of, or remove the shadowed duplicate (move it aside, do not delete).

## stale-copy / locally-edited

See [DRIFT.md](DRIFT.md). Fix for a stale copy: replace with the current upstream version, after showing the diff. For a locally edited copy: show the diff against upstream and let the user decide.

## agent-missing-fields (medium)

Detect: a `.md` file directly in an `agents/` root whose frontmatter lacks `name` or `description` (if the frontmatter does not parse, report bad-frontmatter instead). The description is what routes work to the agent. Fix: add the missing field; default `name` to the file name without `.md`.
