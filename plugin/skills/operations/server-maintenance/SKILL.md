---
name: server-maintenance
description: Set up or review routine maintenance on a self-hosted Docker box (Postgres backups, disk alerts, Docker cleanup, hardening).
disable-model-invocation: true
---

# Server maintenance

A guided runbook for a single self-hosted Linux host running Docker: scheduled Postgres backups, a restore test, an hourly disk alert, weekly Docker cleanup, and a hardening review.

The agent inspects the host with read-only commands and tailors the advice. The **user** runs every command that changes something and installs every cron line. The agent never writes job scripts to disk, never makes a file executable, and never edits the crontab.

Per-job requirements, commands and crontab lines live in [references/maintenance-jobs.md](references/maintenance-jobs.md). The hardening review lives in [references/docker-hardening-checklist.md](references/docker-hardening-checklist.md).

## 1. Survey (read-only, run in parallel)

```bash
df -h; docker system df
docker ps --format '{{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}'
crontab -l 2>/dev/null; ls /etc/cron.d 2>/dev/null
systemctl list-timers --no-pager 2>/dev/null | head -20
docker version --format '{{.Server.Version}}'
cat /etc/docker/daemon.json 2>/dev/null
```

Look for existing backup, alert or cleanup jobs before proposing new ones. If something already covers a job, review it against the requirements in the reference file instead of duplicating it. Report what exists, what is missing, and what looks wrong.

## 2. Agree on locations

Agree with the user on a backup directory and a log directory. Prefer a backup location on a different disk from Docker's data; if there is only one disk, say so and recommend an off-host copy. Ask for an ntfy topic URL only if the user wants push alerts; never invent one.

## 3. Postgres backups

Read section 1 of the reference file. Then:

1. List the Postgres containers with the inspection command and agree which to back up.
2. Estimate the disk budget per container: latest dump size (or database size) times the number kept. Keep large databases shallow.
3. Give the user the setup command and the by-hand first run, filled in. Ask them to paste the output; check the file is there and verified.
4. Before the user installs the prune line, run the `ls -1t ... | tail` inspection and show which existing dumps it would delete.
5. Give the user the dump and prune crontab lines for each container, filled in.

Every safety rule in the requirements list must survive any adjustment you make: credentials read inside the container, no `docker exec -t`, verify with `gzip -t` and the completion marker before keeping, prune only after a verified dump, failure alerts.

## 4. Restore test

Read section 2 of the reference file. Give the user the commands, filled in with the newest dump and an image matching the server's major version, and interpret the output they paste back. A backup is not done until one restore test has passed.

## 5. Disk alert

Read section 3 of the reference file. Give the user one crontab line per mount that matters, and the optional ntfy addition if they want it. Walk them through the low-threshold test so they see an alert arrive.

## 6. Weekly Docker cleanup

Read section 4 of the reference file. Run the dry-run inspection and show what would be reclaimed. Give the user the crontab line. Offer volume pruning only if the survey showed Engine 23 or newer, and only as an explicit opt-in. Never suggest `docker system prune -a` or `docker volume prune --all`.

## 7. Installing the schedule

Show all the lines together, with times that avoid the host's busy windows and any jobs found in step 1. The user installs them with `crontab -e` and pastes `crontab -l` back so you can confirm nothing was clobbered.

## 8. Hardening review

Work through [references/docker-hardening-checklist.md](references/docker-hardening-checklist.md). Sections 0 and 7 are read-only. Anything that restarts the Docker daemon, recreates containers or truncates logs causes downtime or data loss: hand those commands to the user and say so.

## 9. Report

Finish with a short table: each job, its schedule, where it logs, the last result the user reported, and anything still open from the checklist's "Done when" list.
