# Detailed Linux & Git Learning Roadmap

A complete, step-by-step roadmap to go from opening a terminal for the first time to using Linux, networking, and Git confidently in real engineering, robotics, and software projects.

> **How to use this roadmap:**
> - Follow the phases in order; check off each item as you practice it in a real terminal.
> - Use `man <command>` or `<command> --help` instead of memorizing flags.
> - Pair each phase with the corresponding **Workshop Session** and **Hands-On Task**.

---

## Phase 0 — Environment & Mindset (Day 0)
**Goal:** Have a working Linux environment and know how to ask the system for help.

- [ ] **Choose your setup:** Native Linux (Ubuntu, Fedora, Arch/CachyOS), Virtual Machine, or Windows Subsystem for Linux (WSL2). See [Prerequisites](../getting-started/PREREQUISITES.md).
- [ ] **Understand the layers:** Hardware → Linux Kernel → GNU/Userland Tools → Shell (`bash`/`zsh`) → Terminal Emulator.
- [ ] **Learn built-in help:**
  - `man <command>` (manual pages — press `q` to quit, `/` to search)
  - `<command> --help` (quick flag summary)
  - `which <command>` and `type <command>` (where a command lives)

**Milestone check:** You can open a terminal, check `uname -srmo`, and look up any flag using `man` without leaving the terminal.

---

## Phase 1 — Terminal & Filesystem Mastery (Week 1)
**Goal:** Navigate and manipulate files anywhere in the system without a GUI file manager.

*Workshop link:* [Session 01](../sessions/session-01-meet-linux/) · *Practice:* [Task 01 — Terminal Scavenger Hunt](../projects/task-01-terminal-scavenger-hunt.md)

- [ ] **Paths & Navigation:**
  - Absolute paths (`/home/user/docs`) vs. relative paths (`./docs`, `../logs`).
  - `pwd`, `ls` (`-l`, `-a`, `-lh`), `cd` (`~`, `..`, `-`).
- [ ] **Linux Filesystem Hierarchy (FHS):**
  - `/` (root), `/home` (user files), `/etc` (system configs), `/var` (logs & variable data), `/usr` & `/bin` (programs), `/tmp` (temporary files), `/dev` (hardware devices).
- [ ] **File & Directory Operations:**
  - Create: `touch`, `mkdir`, `mkdir -p`
  - Copy & Move/Rename: `cp`, `cp -r`, `mv`
  - Delete safely: `rm`, `rm -r` (always verify `pwd` before `rm -rf`)
- [ ] **Reading & Searching Files:**
  - `cat`, `less`, `head`, `tail -f`, `wc -l`
  - `find <path> -name "*.py"` and `grep -rn "pattern" <path>`
- [ ] **Terminal Shortcuts:** `Tab` (autocomplete), `Ctrl+C` (interrupt), `Ctrl+L` (clear), `↑`/`↓` or `Ctrl+R` (history search).

**Milestone check:** You can create a multi-level project folder, inspect logs with `grep`, and find any file by name from the terminal.

---

## Phase 2 — Permissions, Users, Processes & Packages (Week 2)
**Goal:** Understand Linux security boundaries, manage running programs, and install software cleanly.

- [ ] **Users & Root Privilege:**
  - `whoami`, `id`, `sudo <command>` (why you should not run everything as `root`).
- [ ] **File Permissions:**
  - Reading `ls -l` output (`-rwxr-xr-x` → owner, group, others).
  - Changing permissions with `chmod` (`chmod +x script.sh`, `chmod 755`, `chmod 644`) and ownership with `chown`.
- [ ] **Process Management:**
  - Inspect running processes: `ps aux`, `top` / `htop`.
  - Control jobs & signals: `Ctrl+C` (`SIGINT`), `Ctrl+Z` (pause), `fg`, `bg`, `kill <PID>`, `kill -9 <PID>`.
- [ ] **Package Management (use your distro's tool):**
  - Ubuntu / Debian: `sudo apt update && sudo apt install <pkg>`
  - Arch / CachyOS: `sudo pacman -Syu` / `sudo pacman -S <pkg>`
  - Fedora: `sudo dnf install <pkg>`
- [ ] **Disk & Storage Checks:** `df -h` (disk free) and `du -sh <dir>` (folder size).

**Milestone check:** You can make a script executable with `chmod +x`, find a frozen process in `ps aux` or `htop`, and stop it cleanly.

---

## Phase 3 — Pipes, Text Processing & Bash Scripting (Week 3)
**Goal:** Automate repetitive tasks by chaining small Linux tools together.

*Practice:* [Final Project — Linux Toolbox Script](../projects/final-project-linux-toolbox.md)

- [ ] **Standard Streams & Redirection:**
  - `stdin` (0), `stdout` (1), `stderr` (2).
  - `>` (overwrite), `>>` (append), `2>&1` (redirect errors), `|` (pipe output of one command into another).
- [ ] **Text Filtering & Transformation:**
  - `grep`, `sort`, `uniq`, `cut`, `tr`, `wc`.
- [ ] **Archives & Compression:**
  - Create & extract `.tar.gz`: `tar -czvf archive.tar.gz <dir>` and `tar -xzvf archive.tar.gz`.
- [ ] **Bash Scripting Basics:**
  - Shebang (`#!/usr/bin/env bash`) and safety flags (`set -euo pipefail`).
  - Variables, `$1`/`$2` arguments, `if/else`, `for` loops, and exit codes (`$?`).

**Milestone check:** You have written a working `.sh` script that takes an argument, runs commands, checks for errors, and logs output.

---

## Phase 4 — Networking, Services & Remote SSH (Week 4)
**Goal:** Troubleshoot network issues systematically and work on remote machines or phones over SSH.

*Workshop link:* [Session 02](../sessions/session-02-networking-ssh/) · *Practice:* [Task 02 — Network & SSH Mission](../projects/task-02-network-and-ssh-mission.md)

- [ ] **Interfaces, IPs & Ports:**
  - `ip a` (IP addresses & link state), `ip route` (default gateway), `ss -tulpn` (listening TCP/UDP ports).
- [ ] **The Ping Ladder (Layered Diagnostics):**
  1. `ping -c 3 127.0.0.1` (local TCP/IP stack)
  2. `ping -c 3 <gateway>` (local router / hotspot)
  3. `ping -c 3 8.8.8.8` (internet routing)
  4. `ping -c 3 google.com` (DNS resolution)
- [ ] **DNS & HTTP Tools:**
  - `nslookup`, `dig`, `curl -I <url>`, `wget <url>`, `python3 -m http.server 8000`.
- [ ] **SSH & Remote File Transfer:**
  - Install/enable `openssh-server`, connect with `ssh user@host`.
  - Generate & use SSH keys (`ssh-keygen -t ed25519`, `ssh-copy-id user@host`) instead of passwords.
  - Copy files over SSH with `scp` and `rsync -avz`.
- [ ] **Services & Logs (`systemd`):**
  - `systemctl status|start|stop|enable <service>` and `journalctl -u <service> -n 50`.

**Milestone check:** You can diagnose where a broken connection fails using the Ping Ladder, SSH into another machine using keys, and transfer files with `scp`.

---

## Phase 5 — Git, GitHub & Collaborative Engineering (Week 5)
**Goal:** Version-control every project cleanly and collaborate with a team without losing code.

*Workshop link:* [Session 03](../sessions/session-03-git-github/) · *Practice:* [Task 03 — Git & GitHub Mission](../projects/task-03-git-collaboration-mission.md)

- [ ] **Identity & Setup:**
  - `git config --global user.name`, `user.email`, `init.defaultBranch main`.
  - Add your SSH key to GitHub so `git push` never asks for passwords.
- [ ] **Core Snapshot Loop:**
  - `git init`, `git status`, `git add`, `git commit -m "..."`, `git diff`, `git log --oneline --graph --all`.
- [ ] **Clean Repositories:**
  - Write a `.gitignore` for build outputs, `.env` secrets, `__pycache__/`, `node_modules/`.
- [ ] **Branching & Merging:**
  - `git switch -c <branch>`, `git merge <branch>`, and resolving merge conflicts cleanly.
- [ ] **Remote & Team Workflow:**
  - `git clone`, `git remote -v`, `git fetch`, `git pull`, `git push -u origin <branch>`.
  - Forking, opening Pull Requests (PRs), and reviewing diffs on GitHub.

**Milestone check:** You can create a feature branch, resolve a merge conflict, push to GitHub, and merge a Pull Request.

---

## Phase 6 — Choose Your Next Track (Beyond the Workshop)
Once Phases 1–5 feel natural, pick the path that matches what you want to build:

| Track | Key Topics to Learn Next |
| :--- | :--- |
| **Systems & DevOps** | Docker & Docker Compose, Nginx reverse proxies, `ufw` firewall, GitHub Actions CI/CD, Linux VMs/cloud servers |
| **Embedded & Robotics** | Serial consoles (`picocom`/`minicom`), `udev` device rules, cross-compilation, ROS 2 on Ubuntu, Embedded Linux (Yocto / Buildroot) |
| **Developer Productivity** | Terminal multiplexer (`tmux`), modal editing (`vim` / `neovim`), shell customization (`.bashrc` / `.zshrc`), managing dotfiles with Git |
