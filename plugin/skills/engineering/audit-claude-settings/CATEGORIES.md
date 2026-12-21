# Finding categories

What to flag, how to recognise it in the masked list, why it matters, and what to recommend. A rule can land in more than one category; the report lists it under the most dangerous one and notes the others in brackets.

## credential

The rule text contains something that looks like a secret. In the masked list these show as `<masked>`; each pattern below is one expression of the mask in SKILL.md. A credential in any list (allow, ask, deny) counts.

- Assignments to a name containing `PASSWORD`, `PASSWD`, `PWD`, `TOKEN`, `SECRET`, `API_KEY`/`APIKEY` or `ACCESS_KEY` (either case): `PGPASSWORD=`, `MYSQL_PWD=`, `GH_TOKEN=`, `api_key=`
- `-p<password>` glued on in a `mysql`, `mariadb` or `mysqldump` command; `--password`, `--passwd`, `--token`, `--api-key`, `--apikey`, `--secret` followed by `=` or a space
- `Authorization: Bearer|Basic|Token ...`, `X-Api-Key: ...` and `Private-Token: ...` headers
- URLs with inline credentials: `scheme://user:password@host`
- `curl -u user:password`
- Well-known token prefixes followed by 8 or more token characters (`ghp_`, `gho_`, `ghs_`, `github_pat_`, `glpat-`, `sk-`, `xoxa-`, `xoxb-`, `xoxp-`, `xoxr-`, `AKIA`); the mask keeps the prefix, which names the kind of token
- Long opaque strings (20 or more base64 or URL-safe characters, not starting with `/`) following `=` or `:`. This pattern over-masks: a long word with no digits, such as a build target after `:`, is probably not a secret. Look at the rule's shape (`npm run build:<masked>`) and drop it as a false positive when the context makes clear it is a name, not a value.

Why it matters: the settings file is plaintext, often synced or backed up, and the project file may be committed. **Recommend removal and rotation.** If the user still needs the command, suggest moving the secret into an environment variable or a credentials file the tool already reads (for example `~/.pgpass`), so the rule no longer contains it.

## world-writable-exec

An allow rule lets Claude run something that lives in a world-writable directory: `/tmp`, `/private/tmp`, `/var/tmp`, `/dev/shm`, or a session scratchpad. Flag it when the temp path is the command itself (`Bash(/tmp/run:*)`) or follows an executor word: `bash`, `sh`, `zsh`, `python`, `python3`, `node`, `perl`, `ruby`, `source`, `.`, `exec`, or a `chmod` that marks it executable. Examples: `Bash(bash /tmp/fix.sh)`, `Bash(python3 /tmp/x.py)`, `Bash(cd /x && sh /tmp/y.sh)`. A command that only reads a temp file (`cat /tmp/x.log`) is not this category.

Why it matters: any local user or process can replace that file. An allow rule then runs the replacement without a prompt. **Recommend removal.** Scripts worth keeping belong in the project or `~/bin`.

## broad-directory

An `additionalDirectories` entry (after expanding `~` and dropping a trailing `/`) grants access to a whole shared or high-level tree: `/`, `/tmp`, `/private/tmp`, `/var/tmp`, `/dev/shm`, `/home`, `/Users`, the home directory itself, or a folder directly under home named `Documents`, `Desktop`, `Downloads`, `src`, `code` or `projects`.

Why it matters: Claude can read (and with edit permissions, write) everything under it, including other tools' temp files. **Recommend narrowing** to the specific project or scratch folder.

## stale-temp-path

The rule or directory mentions a temp or scratchpad path (`/tmp/...`, `/private/tmp/...`, `/var/tmp/...`, `/dev/shm/...`, `/var/folders/...`, `.../scratchpad...`) that no longer exists on disk. Take the path up to the first space, quote or `)`, strip trailing `*`, `:` and `/`, and check it with the `[ -e ]` loop in SKILL.md. The bare roots (`/tmp`, `/var/tmp` and so on) always exist and never count.

Why it matters: low direct risk, pure clutter, but a path that reappears later (same name, different content) gets the old permission. **Recommend removal.**

## one-off

An allow rule `Bash(...)` with no `*` whose command is longer than about 60 characters or contains `&&`, `;`, `|`, `<<` or a newline. The one-off command in SKILL.md lists exactly these. Group them by first command word and show counts plus the id list, not every rule. Only list a one-off individually if it also falls in a more dangerous category.

Why it matters: each one is harmless alone but they hide the dangerous rules and never match again. **Offer removal in bulk**, and optionally the consolidation proposal from SKILL.md.

## deny and ask entries

Not flagged as problems. The report prints their counts so the user can see whether they use them at all. A credential inside a deny or ask rule is still a credential: flag it.
