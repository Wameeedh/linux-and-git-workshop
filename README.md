# WAMEEDH Linux & Git Workshop

Welcome to the official repository for the **WAMEEDH Linux & Git Workshop** — a hands-on series taking you from your first terminal commands to networking, remote SSH access, and collaborative engineering with Git & GitHub.

---

## Quick Start

1. **Set up your environment** → Read [getting-started/PREREQUISITES.md](getting-started/PREREQUISITES.md) (works on any Linux distro or Windows via WSL).
2. **Follow the sessions** → Download the **Slides (PDF)** and keep the **Commands Cheatsheet (PDF / TXT)** open while practicing.
3. **Complete the hands-on tasks** → Test your skills with the exercises in [projects/](projects/).
4. **Go deeper** → Read the [Deep Guides](docs/) and work through the [Self-Learning Path](self-learning/).
5. **Keep learning** → Follow the [Detailed Linux & Git Learning Roadmap](resources/LINUX_ROADMAP.md).

---

## Workshop Sessions

| Session | Topic | Slides | Commands (PDF) | Commands (TXT) | Hands-On Task |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Session 01** | [Meet Linux: Architecture & Terminal Mastery](sessions/session-01-meet-linux/) | [PDF](sessions/session-01-meet-linux/WAMEEDH_Meet_Linux_Session_01.pdf) | [PDF](sessions/session-01-meet-linux/WAMEEDH_Session_01_Cheatsheet.pdf) | [TXT](sessions/session-01-meet-linux/session01_commands_cheatsheet.txt) | [Task 01](projects/task-01-terminal-scavenger-hunt.md) |
| **Session 02** | [Networking, Remote SSH & Phone Missions](sessions/session-02-networking-ssh/) | [PDF](sessions/session-02-networking-ssh/WAMEEDH_Meet_Linux_Session_02.pdf) | [PDF](sessions/session-02-networking-ssh/WAMEEDH_Session_02_Cheatsheet.pdf) | [TXT](sessions/session-02-networking-ssh/session02_commands_cheatsheet.txt) | [Task 02](projects/task-02-network-and-ssh-mission.md) |
| **Session 03** | [Git, GitHub & Collaborative Engineering](sessions/session-03-git-github/) | [PDF](sessions/session-03-git-github/WAMEEDH_Meet_Linux_Session_03.pdf) | [PDF](sessions/session-03-git-github/WAMEEDH_Session_03_Cheatsheet.pdf) | [TXT](sessions/session-03-git-github/session03_commands_cheatsheet.txt) | [Task 03](projects/task-03-git-collaboration-mission.md) |

> **Capstone Mini-Project:** Build your own [Personal Linux Toolbox Script](projects/final-project-linux-toolbox.md) combining Bash scripting, permissions, networking, and Git.

---

## Deep Guides

Detailed reference documents that go far beyond the session slides — read them alongside the tasks or whenever you get stuck.

| Guide | What you'll learn |
| :--- | :--- |
| [How to Use the Terminal](docs/how-to-use-the-terminal.md) | Command anatomy, `man` pages, navigation, pipes, keyboard shortcuts, getting help |
| [Linux Filesystem](docs/linux-filesystem-guide.md) | Full FHS directory tree, hidden files, permissions (`chmod` / `chown`), disk usage |
| [SSH Guide](docs/ssh-guide.md) | Server setup, key-based auth (`ssh-keygen`, `ssh-copy-id`), `scp` / `rsync`, `~/.ssh/config` |
| [Git Workflow Guide](docs/git-workflow-guide.md) | Core loop, commit conventions, branching, merge conflicts, remotes, undoing things |

---

## Self-Learning Path

Can't attend a session or want to go further on your own? Work through the structured modules in [self-learning/](self-learning/) — each module has a reading link, hands-on exercises, and a mini-project to prove you've got it.

---

## Roadmap & Resources

- **[Detailed Linux & Git Learning Roadmap](resources/LINUX_ROADMAP.md)** — 7-phase path (Environment → Terminal → Permissions & Processes → Bash Scripting → Networking & SSH → Git & GitHub → Specialization Tracks) with milestone checks.
- **[Combined Commands Cheatsheet (TXT)](resources/ALL_COMMANDS_CHEATSHEET.txt)** — Every command from Sessions 01–03 in one plain-text file.
- **[Troubleshooting & FAQ](resources/TROUBLESHOOTING_FAQ.md)** — Quick fixes for `Permission denied`, SSH connection errors, WSL networking, and Git merge conflicts.
- **[Recommended Learning Resources](resources/RECOMMENDED_RESOURCES.md)** — Curated interactive labs (OverTheWire Bandit, Learn Git Branching, SadServers), books, and tools.

---

## Repository Structure

```text
linux-and-git-workshop/
├── getting-started/           # Prerequisites & environment setup (Linux / WSL)
├── sessions/                  # Slides, cheatsheets (PDF & TXT), and session guides
│   ├── session-01-meet-linux/
│   ├── session-02-networking-ssh/
│   └── session-03-git-github/
├── docs/                      # Deep reference guides (terminal, filesystem, SSH, Git)
├── projects/                  # Hands-on session tasks & capstone mini-project
├── self-learning/             # Independent study modules with exercises
├── resources/                 # Detailed roadmap, combined cheatsheet, FAQ & links
├── CONTRIBUTING.md            # How to contribute and improve the resources
└── LICENSE                    # Usage and distribution permissions
```

---

## Contributing & License

Found a typo, want to add an exercise, or improve a guide? See [CONTRIBUTING.md](CONTRIBUTING.md).  
Licensed under the terms in [LICENSE](LICENSE).
