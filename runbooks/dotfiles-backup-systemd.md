# Automated Dotfiles Backup (`systemd` Service & Timer)

**Host:** `dell-lab` (Ubuntu Server 26.04 LTS)  
**User:** `thewarden`  
**Schedule:** Daily at `00:00:00 UTC` (`Persistent=true`)

## Overview

Automates daily compressed backups of `~/dotfiles` into `~/backups/` using a standalone Bash script invoked by a paired `systemd` `.service` and `.timer` unit. Older archives are automatically pruned after 7 days.

## File Locations

* **Backup script:** `/home/thewarden/scripts/backup-dotfiles.sh`
* **Backup destination:** `/home/thewarden/backups/`
* **Service unit:** `/etc/systemd/system/dotfiles-backup.service`
* **Timer unit:** `/etc/systemd/system/dotfiles-backup.timer`

## Implementation

### 1. Backup Script (`backup-dotfiles.sh`)
* Uses strict mode (`set -euo pipefail`) to fail fast on errors, unset variables, or failed pipes.
* Archives `dotfiles` relative to `$HOME` (`tar -czf "$ARCHIVE" -C "$HOME" dotfiles`) for clean restores.
* Prunes archives older than 7 days (`find ... -mtime +7 -delete`).
* Marked executable with `chmod +x ~/scripts/backup-dotfiles.sh`.

### 2. `systemd` Units
* **`dotfiles-backup.service`:** `Type=oneshot`, runs as least-privilege user `thewarden` via `ExecStart=/home/thewarden/scripts/backup-dotfiles.sh`.
* **`dotfiles-backup.timer`:** `OnCalendar=daily`, `Persistent=true` (catches up if the server was offline), `WantedBy=timers.target`.

## Activation & Verification

```bash
# Validate unit syntax
sudo systemd-analyze verify /etc/systemd/system/dotfiles-backup.service /etc/systemd/system/dotfiles-backup.timer

# Reload systemd, enable boot persistence, and start timer
sudo systemctl daemon-reload
sudo systemctl enable --now dotfiles-backup.timer

# Confirm schedule and manually test service execution
systemctl status dotfiles-backup.timer
systemctl list-timers dotfiles-backup.timer
sudo systemctl start dotfiles-backup.service

# Verify run logs
journalctl -u dotfiles-backup.service -n 10 --no-pager

