# Task 01 — Terminal Scavenger Hunt (Session 01)

**Goal:** Build a structured workspace, inspect system details, search files, and use pipes/redirection without touching a graphical file manager.

---

## Part 1: Build the Workspace

1. Open your terminal and print your current working directory (`pwd`).
2. Create a directory called `wameedh-lab` inside your home directory (`~`).
3. Inside `wameedh-lab`, create the following nested structure using **one** `mkdir -p` command:
   ```text
   wameedh-lab/
   ├── docs/
   ├── logs/
   └── src/
       └── utils/
   ```
4. Create empty files `README.md` in `docs/`, `main.py` in `src/`, and `helper.py` in `src/utils/` using `touch`.

## Part 2: System & File Inspection

5. Save your system information (`uname -srmo`), username (`whoami`), and hostname (`hostname`) into `wameedh-lab/docs/system_info.txt` using output redirection (`>` and `>>`).
6. Create a log file `wameedh-lab/logs/app.log` with at least 6 lines (mix `INFO`, `WARNING`, and `ERROR` lines). Example:
   ```bash
   cat << 'EOF' > ~/wameedh-lab/logs/app.log
   INFO: System boot complete
   WARNING: High memory usage
   ERROR: Sensor timeout on /dev/ttyUSB0
   INFO: Retrying connection
   ERROR: Failed to open config.yaml
   INFO: Shutdown clean
   EOF
   ```
7. Use `grep` to find all `ERROR` lines in `app.log` and save them to `wameedh-lab/logs/errors_only.log`.
8. Copy `errors_only.log` to `wameedh-lab/docs/latest_errors.log`, then rename it to `report.log` using `mv`.

## Part 3: Verification Checklist

Run these commands and confirm the output matches:

- [ ] `find ~/wameedh-lab -type f` lists `README.md`, `system_info.txt`, `report.log`, `app.log`, `errors_only.log`, `main.py`, and `helper.py`.
- [ ] `cat ~/wameedh-lab/logs/errors_only.log` shows only the `ERROR` lines.
- [ ] `wc -l ~/wameedh-lab/logs/errors_only.log` returns `2` (or your exact count of `ERROR` lines).

## Bonus Challenge

- Make a hidden file `.secret_note` inside `~/wameedh-lab` and verify that `ls` hides it while `ls -a` reveals it.
- Clean up the entire `~/wameedh-lab` directory safely when you are done (`rm -r ~/wameedh-lab`).
