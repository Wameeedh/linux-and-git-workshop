# Linux & Git Learning Roadmap

A structured, practical path to go from opening the terminal for the first time to using Linux and Git confidently in real engineering projects.

> **Rule of thumb:** Don't memorize commands by reading — learn them by solving small tasks in a real terminal. Use `man <command>` or `<command> --help` whenever you forget a flag.

---

## Phase 1 — Terminal & Filesystem Foundations
**Goal:** Navigate any Linux machine without needing a graphical file manager.

- [ ] **Understand the environment:** What the Linux kernel, shell (`bash`/`zsh`), and terminal emulator each do.
- [ ] **Navigate confidently:** `pwd`, `ls -la`, `cd`, relative vs. absolute paths (`/etc` vs. `./config`).
- [ ] **Know the Filesystem Hierarchy (FHS):** What lives in `/`, `/home`, `/etc`, `/var`, `/usr`, `/bin`, `/tmp`, and `/dev`.
- [ ] **Create, move, copy, delete:** `touch`, `mkdir -p`, `cp -r`, `mv`, `rm` (and why `rm -rf` deserves respect).
- [ ] **Read & inspect files:** `cat`, `less`, `head`, `tail -f`, `wc -l`.

*Workshop alignment:* [Session 01 — Meet Linux](../sessions/session-01-meet-linux/)

---

## Phase 2 — Text Processing, Permissions & Processes
**Goal:** Control who can run what, chain commands together, and inspect running programs.

- [ ] **Pipes & Redirection:** `>`, `>>`, `<`, `|` (stdout, stderr, stdin).
- [ ] **Search & filter:** `grep -rn`, `find`, `sort`, `uniq`, `cut`.
- [ ] **Users & Permissions:** `chmod` (e.g., `chmod +x script.sh`, `755`, `644`), `chown`, `sudo`, and reading `ls -l` permission strings (`rwxr-xr-x`).
- [ ] **Process Management:** `ps aux`, `top` / `htop`, `kill`, `Ctrl+C`, `Ctrl+Z`, `fg` / `bg`.
- [ ] **Package Management:** Installing and updating software with your distro's package manager (`apt` on Ubuntu/Debian, `pacman` on Arch, `dnf` on Fedora).
- [ ] **Basic Shell Scripting:** Writing a `#!/usr/bin/env bash` script with variables, conditionals, loops, and exit codes.

---

## Phase 3 — Networking, Services & Remote Machines
**Goal:** Diagnose network issues and work comfortably on remote servers, Raspberry Pis, or another PC over SSH.

- [ ] **Inspect Interfaces & Routes:** `ip a`, `ip route`, `ss -tulpn` (check listening ports).
- [ ] **The Ping Ladder:** Test `127.0.0.1` → local gateway → `8.8.8.8` → domain name (`google.com`) to isolate where a connection fails.
- [ ] **DNS & HTTP Tools:** `dig`, `nslookup`, `curl -I`, `wget`, `python3 -m http.server`.
- [ ] **SSH & File Transfer:** `ssh user@host`, SSH key pairs (`ssh-keygen`, `ssh-copy-id`), `scp` / `rsync`.
- [ ] **System Services (`systemd`):** `systemctl status`, `start`, `stop`, `enable`, and viewing logs with `journalctl -u <service>`.

*Workshop alignment:* [Session 02 — Networking & SSH](../sessions/session-02-networking-ssh/)

---

## Phase 4 — Git, GitHub & Team Workflows
**Goal:** Track every change cleanly, collaborate without overwriting teammates' work, and contribute to open-source or club projects.

- [ ] **Local Snapshots:** `git init`, `git status`, `git add`, `git commit`, `git diff`, `git log --oneline --graph`.
- [ ] **Ignore Unwanted Files:** Writing a clean `.gitignore` (build artifacts, `.env` secrets, `node_modules/`, `__pycache__/`).
- [ ] **Branching & Merging:** `git switch -c <branch>`, `git merge`, and resolving merge conflicts calmly.
- [ ] **Remote Collaboration:** `git clone`, `git remote -v`, `git push`, `git pull`, `git fetch`.
- [ ] **GitHub Workflow:** Forking a repo, opening a clean Pull Request (PR), and reviewing code.

*Workshop alignment:* [Session 03 — Git & GitHub](../sessions/session-03-git-github/)

---

## Phase 5 — Next Steps (Where to Go After the Workshop)
Once you are comfortable with Phases 1–4, pick the track that matches your interests:

- **Systems & DevOps:** Docker & containers, CI/CD with GitHub Actions, Nginx reverse proxies, firewalling (`ufw` / `nftables`).
- **Embedded & Robotics:** Cross-compiling, serial consoles (`minicom` / `picocom`), `udev` rules, ROS 2 on Ubuntu, Embedded Linux (Yocto / Buildroot).
- **Development Productivity:** Mastering a terminal editor (`vim`/`neovim` or `nano`), `tmux` for persistent sessions, and customizing your `.bashrc` / `.zshrc`.

---

## Recommended Practice Resources

| Resource | Best For | Link |
| :--- | :--- | :--- |
| **OverTheWire: Bandit** | Learning Linux commands through hands-on SSH wargame levels | https://overthewire.org/wargames/bandit/ |
| **Linux Journey** | Bite-sized interactive reading from basics to networking | https://linuxjourney.com/ |
| **Learn Git Branching** | Visual, interactive sandbox for mastering Git branches & rebasing | https://learngitbranching.js.org/ |
| **The Missing Semester (MIT)** | Shell tools, Vim, Git, debugging, and developer workflows | https://missing.csail.mit.edu/ |
| **ExplainShell** | Paste any complex Linux command to see every flag explained | https://explainshell.com/ |
