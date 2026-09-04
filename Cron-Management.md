# Cron Management

**English** | [[Deutsch|DE - Cron-Verwaltung]]

## Section start

![Cron management section menu](images/cron-menu.png)

## Inventory

**[25] Cron / Scheduled Tasks** reads user crontabs, `/etc/crontab`, existing `/etc/cron.d/*` files and periodic script directories. Entries are classified as:

- `S2S`: managed metadata block
- `EXTERNAL`: active entry not owned by the manager
- `POSSIBLE`: commented text that becomes syntactically plausible cron after removing one comment marker

Ordinary prose comments and Debian's example header are not treated as jobs.

![Cron overview with simulated managed and external jobs](images/cron-overview.png)

## Managed format

```cron
# S2S-JOB: Database backup
# S2S-ENABLED: yes
# S2S-READABLE: Every day at 03:30
30 3 * * * /usr/local/bin/backup-db
```

Disabled jobs remain recognizable:

```cron
# S2S-JOB: Database backup
# S2S-ENABLED: no
# S2S-READABLE: Every day at 03:30
# S2S-DISABLED: 30 3 * * * /usr/local/bin/backup-db
```

The cron expression is authoritative. If a software update improves the readable description, the overview warns about the old comment; editing the job while keeping its schedule regenerates it without enabling the job.

## Weekdays

Cron accepts `0` or `7` for Sunday, `1` for Monday through `6` for Saturday. The guided form displays and accepts the English names `MON`/`MONDAY` through `SUN`/`SUNDAY`, without case sensitivity. Comma lists may contain spaces, duplicates are removed, and ascending ranges such as `MON-FRI` are normalized.

## External jobs and take-over

External jobs remain untouched until explicitly taken over. A plausible commented entry receives an extra warning because it may be documentation rather than a disabled job. Taking it over keeps it disabled initially.

The first manager write adds the exact source marker:

```text
# S2S-MANAGER-CRON-FILE: 1
```

Unrelated variables, comments and jobs outside contiguous S2S blocks are preserved. Duplicate, damaged or unsupported markers and malformed blocks stop writes for that source.

## Add, edit and move

The wizard collects name, schedule, command, logging behavior, execution user and initial status. Root is the default, but another existing user can be selected. Moving a managed per-user job installs the target copy first and rolls it back if removing the original fails.

### Add a managed job

![Cron name, schedule, command and logging steps](images/cron-add.png)

After the schedule, enter the command, choose its output handling and confirm the execution user and initial status:

![Cron command, logging, user and status steps](images/cron-command.png)

The command shown in the final preview already contains the selected logging redirection. Verify it as one complete shell command before saving.

![Cron job preview and backup location](images/cron-preview.png)

## Run now and verify cron

Manual execution requires typing `RUN`, shows output, exit code and runtime, and does not enable a disabled job. It proves the command can execute, not that cron scheduled it. Confirm actual cron execution through diagnostics or:

```bash
journalctl -u cron --since "today" --no-pager
```

Cron normally mails command output to the job owner. Without a configured local MTA it may be discarded. Redirect important output to an explicit log file.

## Backups and concurrent edits

Every write backs up the complete source under `/root/s2s-manager/cron/backups/`. Immediately before installation the manager compares the current source hash with the selected version. If `crontab -e` or another process changed it, the write is aborted.
