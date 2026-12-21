# Maintenance jobs: requirements and commands

Each job below lists what it must do, the safety rules it must keep, and the individual commands and crontab lines for the user to run or install. The agent fills in the placeholders from the survey and hands the result to the user. The agent never writes these to a file, never makes anything executable and never edits the crontab itself.

Placeholders: `<db-container>` (a Postgres container name), `<backup-dir>` (for example a `backups/postgres` folder the user owns), `<log-dir>`, `<keep+1>` (the number of dumps to keep, plus one), `<ntfy-url>` (optional, the user's own ntfy topic URL).

Cron runs lines with `/bin/sh`, and in a crontab every `%` must be written as `\%`. When the user tests a line by hand in a shell, they type the same command with plain `%`.

## 1. Postgres backups

### Requirements

- Dump with `pg_dumpall`, so every database plus roles and globals are captured.
- Read the credentials inside the container (`POSTGRES_USER`, `POSTGRES_PASSWORD`). Never put a password in the crontab, the host process list or a log.
- Never use `docker exec -t` when piping a dump: a pseudo-TTY mangles the output and can truncate large dumps.
- Write to a temporary `.partial` name. Keep the dump only after it passes `gzip -t` **and** ends with pg_dumpall's completion marker (`database cluster dump complete`), which proves the dump was not cut short. On failure, delete the partial file and raise an alert, because cron discards exit codes.
- Prune only after a verified dump exists: keep the newest N per container and never prune a container whose latest run failed.
- Retention is a disk budget, not a time window: a 10 GB dump kept 7 deep costs 70 GB. Keep large databases shallow.
- Dumps contain password hashes: keep the backup directory private (mode 700, files created with `umask 077`).
- Skip metric exporter containers whose image name happens to contain `postgres`.

### Inspection (agent may run)

```bash
docker ps --format '{{.Names}}\t{{.Image}}' | grep -Ei 'postgres|pgvector|postgis|timescale' | grep -vi exporter
ls -la <backup-dir>/<db-container>/ 2>/dev/null
du -sh <backup-dir>/*/ 2>/dev/null; df -h <backup-dir>
ls -1t <backup-dir>/<db-container>/*.sql.gz 2>/dev/null | tail -n +<keep+1>
```

The last line lists exactly the files the prune line would delete. Show it to the user before they install the prune line.

### One-time setup (user runs)

```bash
mkdir -p <backup-dir>/<db-container> <log-dir> && chmod 700 <backup-dir>
```

### First run by hand (user runs)

```bash
umask 077; f=<backup-dir>/<db-container>/<db-container>-$(date +%Y%m%d-%H%M%S).sql.gz
docker exec <db-container> sh -c 'PGPASSWORD="${POSTGRES_PASSWORD:-}" pg_dumpall -U "${POSTGRES_USER:-postgres}" -w' | gzip > "$f.partial"
gzip -t "$f.partial" && gzip -dc "$f.partial" | tail -n 5 | grep -q 'cluster dump complete' && mv "$f.partial" "$f" && ls -la "$f"
```

If the third line prints nothing, the dump is bad: remove the `.partial` file and read the error from the second line.

### Crontab lines (user installs, one pair per container)

Dump and verify, at a quiet time:

```cron
30 2 * * * umask 077; f=<backup-dir>/<db-container>/<db-container>-$(date +\%Y\%m\%d-\%H\%M\%S).sql.gz; docker exec <db-container> sh -c 'PGPASSWORD="${POSTGRES_PASSWORD:-}" pg_dumpall -U "${POSTGRES_USER:-postgres}" -w' 2>>"<log-dir>/pg-backup.log" | gzip > "$f.partial" && gzip -t "$f.partial" && gzip -dc "$f.partial" | tail -n 5 | grep -q 'cluster dump complete' && mv "$f.partial" "$f" || { rm -f "$f.partial"; logger -t pg-backup "backup FAILED for <db-container>"; }
```

Optional failure alert: inside the braces, after the `logger` call, add `curl -fsS -d "backup FAILED for <db-container> on $(hostname)" <ntfy-url> >/dev/null;`.

Prune, late enough that the dump has finished. It runs only when a verified dump from the last 24 hours exists, and it never sees `.partial` files:

```cron
0 4 * * * find <backup-dir>/<db-container> -name '*.sql.gz' -mtime -1 | grep -q . && ls -1t <backup-dir>/<db-container>/*.sql.gz | tail -n +<keep+1> | xargs -r rm -f
```

When the user adds a new Postgres stack, it needs its own pair of lines: nothing picks it up automatically. Compare the inspection list with `crontab -l` during each review.

## 2. Restore test (user runs, by hand)

### Requirements

- Prove a dump restores, not just that it decompresses.
- Use a throwaway container: no published ports, no named volume, removed afterwards (with `-v`, so its anonymous data volume goes too), even if the test fails.
- Use an image matching the source server's major version (for example `postgres:16` or `pgvector/pgvector:pg16`).
- Pass only if at least one user table (or the expected number) is restored. A few `already exists` errors are normal: a pg_dumpall file recreates the `postgres` role.

### Commands

```bash
gzip -t <dump.sql.gz>
docker run -d --name pg-restore-test -e POSTGRES_HOST_AUTH_METHOD=trust <postgres-image>
docker exec pg-restore-test pg_isready -U postgres
gzip -dc <dump.sql.gz> | docker exec -i pg-restore-test psql -U postgres -q -o /dev/null 2>&1 | grep -v 'already exists' | head -20
docker exec pg-restore-test psql -U postgres -Atc "select datname from pg_database where not datistemplate and datname <> 'postgres'"
docker exec pg-restore-test psql -U postgres -d <database> -Atc "select count(*) from information_schema.tables where table_schema not in ('pg_catalog','information_schema')"
docker rm -f -v pg-restore-test
```

Repeat `pg_isready` until it reports `accepting connections` before loading. Run the count line for each database the previous line lists. Always run the last line, whatever happened before it.

## 3. Disk alert

### Requirements

- Silent below the threshold (default 80%); above it, log a timestamped warning.
- Optional push alert to the user's own ntfy topic; a failed push must not break the job.
- One check per mount point that matters (`/`, a data disk, the backup disk).

### Crontab line (user installs, one per mount)

```cron
0 * * * * use=$(df --output=pcent / | tail -1 | tr -dc 0-9); [ "$use" -ge 80 ] && echo "$(date '+\%F \%T') DISK WARNING on $(hostname): / is ${use}\% full" >> <log-dir>/disk-alert.log
```

Optional push: append `&& curl -fsS -H "Title: $(hostname) disk ${use}\%" -d "/ is ${use}\% full" <ntfy-url> >/dev/null`.

To test, the user installs it once with the threshold set to `1`, waits for the next hour (or runs the line by hand with plain `%`), sees the warning arrive, then sets it back.

### When it fires (read-only)

Container logs are the usual culprit. The first line needs `sudo`, so the user runs it if the agent cannot:

```bash
sudo du -h /var/lib/docker/containers/*/*-json.log 2>/dev/null | sort -rh | head -5
docker system df
```

## 4. Weekly Docker cleanup

### Requirements

- Remove only what no container references: build cache unused for a week, and dangling (untagged) images.
- Never `docker system prune -a`, `docker image prune -a` or `docker volume prune --all`: they remove tagged rollback images and named data volumes.
- Volumes are not pruned by default. Add `docker volume prune -f` only if the user opts in **and** the survey shows Docker Engine 23 or newer, where it removes anonymous volumes only. On older engines it removes named volumes too: never add it there.
- Log disk usage before and after.

### Dry run (agent may run)

```bash
docker system df
docker images -f dangling=true
docker volume ls -f dangling=true
```

### Crontab line (user installs)

```cron
0 4 * * 0 { date; df -h /; docker builder prune -f --filter until=168h; docker image prune -f; df -h /; } >> <log-dir>/docker-maintenance.log 2>&1
```

Opt-in volume pruning (Engine 23+ only): add `docker volume prune -f;` before the second `df -h /`.

## Installing the lines (user does this)

The user runs `crontab -e`, pastes the lines under a `# server-maintenance` comment without removing existing entries, saves, then runs `crontab -l` to confirm. Pick times that avoid the host's busy windows and any app jobs found in the survey.
