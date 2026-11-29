# Task 01 — Terminal Scavenger Hunt

> **Attempt independently first.** Try every step yourself before looking anything up — use `man <command>` or `<command> --help` if you forget a flag.

**Session:** 01 — Meet Linux · **Difficulty:** Beginner

---

## Goal

Build a structured workspace, inspect system details, search files, and use pipes and redirection — without touching a graphical file manager.

## Requirements

- Complete every part in order using only the terminal.
- Use `man` or `--help` to look up any flag you forget.
- Never use a GUI file manager.
- Verify your work using the **Verification Checklist** at the end.

---

## Part 1 — Build the Workspace

1. Print your current working directory and confirm you are in your home directory.

2. Create a directory called `wameedh-lab` inside `~`.

3. Inside `wameedh-lab`, create the following nested structure using **one** `mkdir -p` command:
   ```text
   wameedh-lab/
   ├── docs/
   ├── logs/
   └── src/
       └── utils/
   ```

4. Create these empty files using `touch`:
   - `~/wameedh-lab/docs/README.md`
   - `~/wameedh-lab/src/main.py`
   - `~/wameedh-lab/src/utils/helper.py`

---

## Part 2 — System & File Inspection

5. Save your system information into `~/wameedh-lab/docs/system_info.txt`:
   ```bash
   uname -srmo >> ~/wameedh-lab/docs/system_info.txt
   whoami      >> ~/wameedh-lab/docs/system_info.txt
   hostname    >> ~/wameedh-lab/docs/system_info.txt
   ```

6. Create a log file `~/wameedh-lab/logs/app.log` with at least 6 lines mixing `INFO`, `WARNING`, and `ERROR` entries:
   ```bash
   cat << 'EOF' > ~/wameedh-lab/logs/app.log
   INFO: System boot complete
   WARNING: High memory usage detected
   ERROR: Sensor timeout on /dev/ttyUSB0
   INFO: Retrying connection...
   ERROR: Failed to open config.yaml
   INFO: Shutdown sequence complete
   EOF
   ```

7. Use `grep` to extract only the `ERROR` lines and save them:
   ```bash
   grep "ERROR" ~/wameedh-lab/logs/app.log > ~/wameedh-lab/logs/errors_only.log
   ```

8. Copy `errors_only.log` to `docs/`, then rename it to `report.log`:
   ```bash
   cp ~/wameedh-lab/logs/errors_only.log ~/wameedh-lab/docs/latest_errors.log
   mv ~/wameedh-lab/docs/latest_errors.log ~/wameedh-lab/docs/report.log
   ```

---

## Part 3 — Pipes & Search

9. Count the total number of lines in `app.log`:
   ```bash
   wc -l ~/wameedh-lab/logs/app.log
   ```

10. Find all `.md` and `.py` files inside `wameedh-lab` using `find`:
    ```bash
    find ~/wameedh-lab -name "*.md" -o -name "*.py"
    ```

11. Create a hidden file and verify `ls` hides it while `ls -a` shows it:
    ```bash
    touch ~/wameedh-lab/.secret_note
    ls ~/wameedh-lab          # .secret_note should NOT appear
    ls -a ~/wameedh-lab       # .secret_note SHOULD appear
    ```

---

## Verification Checklist

Run each command and confirm the expected output:

| Check | Command | Expected Result |
| :--- | :--- | :--- |
| All files present | `find ~/wameedh-lab -type f` | Lists 7 files: README.md, system_info.txt, report.log, app.log, errors_only.log, main.py, helper.py |
| Errors extracted correctly | `cat ~/wameedh-lab/logs/errors_only.log` | Shows only lines containing `ERROR` |
| Error count is correct | `wc -l ~/wameedh-lab/logs/errors_only.log` | Returns `2` (or your exact count of ERROR lines) |
| Hidden file works | `ls -a ~/wameedh-lab` | Shows `.secret_note`; plain `ls` does not |

---

## Concepts Practiced

- `pwd`, `ls`, `ls -la`, `cd`
- `mkdir -p` for nested directories
- `touch` to create empty files
- `>` (overwrite) and `>>` (append) redirection
- `grep` for pattern search
- `cp`, `mv`, `wc -l`
- `find` with `-name` and `-o`
- Hidden files (dotfiles)

## Optional Challenge

Write a short `bash` script `cleanup.sh` that removes the entire `wameedh-lab` directory safely (checks it exists before deleting) and prints "Cleaned up." on success. Run it once you are done.
