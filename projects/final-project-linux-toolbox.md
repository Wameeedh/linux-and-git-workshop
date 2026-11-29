# Final Project — Personal Linux Toolbox Script

**Goal:** Combine everything from Sessions 01, 02, and 03 into a real, reusable Bash utility hosted on your own GitHub repository.

---

## What You Will Build

A command-line script `toolbox.sh` that can run quick diagnostics and backups from any terminal:

1. **System Summary:** Prints hostname, current user, kernel version (`uname -srmo`), uptime (`uptime -p`), and disk usage (`df -h /`).
2. **Network Check:** Shows your local IP (`ip -4 addr`), default gateway (`ip route`), and tests internet connectivity (`ping -c 2 8.8.8.8`) + DNS (`ping -c 2 google.com`).
3. **Quick Backup:** Accepts a target folder path and creates a timestamped `.tar.gz` archive inside `~/backups/`.

## Step-by-Step Requirements

1. Create a new Git repository `linux-toolbox` and initialize it with a `README.md` and `.gitignore` (ignore `*.tar.gz` and `*.log`).
2. Write `toolbox.sh` starting with `#!/usr/bin/env bash` and `set -euo pipefail`.
3. Add a menu or subcommand flags (`./toolbox.sh sys`, `./toolbox.sh net`, `./toolbox.sh backup <dir>`).
4. Make the script executable:
   ```bash
   chmod +x toolbox.sh
   ```
5. Build each feature on its own Git branch (`feature/sys-info`, `feature/net-check`, `feature/backup`), test it, and merge it into `main`.
6. Push the completed project to GitHub with a clear `README.md` showing installation and usage examples.

## Stretch Goals (Optional)

- Add colored output using ANSI escape codes.
- Log every backup run with a timestamp into `~/backups/backup.log`.
- Add `./toolbox.sh ports` using `ss -tulpn` to list listening ports.
