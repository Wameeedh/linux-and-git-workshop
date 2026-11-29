# Self-Learning Path

Resources and exercises for members who want to continue learning Linux and Git independently between sessions or after the workshop ends.

## How to Use This

Work through each section in order. For each topic:
1. Read the linked guide or resource.
2. Practice the commands in a real terminal.
3. Complete the mini-exercise at the end.

---

## Module 1 — Terminal Foundations

**Read:** [docs/how-to-use-the-terminal.md](../docs/how-to-use-the-terminal.md)

**Practice:**
- Navigate to 5 different system directories (`/etc`, `/var/log`, `/usr/bin`, `/proc`, `/tmp`) using only `cd` and inspect each with `ls -la`.
- Use `man ls` to find a flag you did not know. Try it.
- Chain three commands with pipes: `cat /etc/passwd | grep <your-username> | cut -d: -f7` — what does it print?

**Mini-exercise:** Without a file manager, find the largest file in `/var/log` using `du -sh /var/log/* 2>/dev/null | sort -h` and explain what each part does.

---

## Module 2 — Linux Filesystem

**Read:** [docs/linux-filesystem-guide.md](../docs/linux-filesystem-guide.md)

**Practice:**
- Run `df -h` and identify which partition `/home` is on.
- Run `du -sh ~` to see how much space your home directory uses.
- Find a config file you recognize in `/etc/` and read it with `less`.

**Mini-exercise:** Create a file in `/tmp`, confirm it exists, then reboot (or wait) and confirm it is gone. Explain why `/tmp` is cleared.

---

## Module 3 — SSH & Remote Access

**Read:** [docs/ssh-guide.md](../docs/ssh-guide.md)

**Practice:**
- Generate an SSH key pair if you do not have one yet.
- SSH into another machine (or use two terminals if you only have one machine: `ssh localhost`).
- Transfer a file back and forth using `scp`.

**Mini-exercise:** Set up `~/.ssh/config` with an alias for one of your connections. Test that `ssh <alias>` works.

---

## Module 4 — Git & Version Control

**Read:** [docs/git-workflow-guide.md](../docs/git-workflow-guide.md)

**Practice:**
- Clone this repository, create a branch, add a note file, push it, and open a draft PR.
- Practice the undo commands: `git restore`, `git reset --soft HEAD~1`, and `git revert`.

**Mini-exercise:** Use `git log --oneline --graph --all` on this repository to understand its branch history. Can you identify every merge commit?

---

## External Practice Platforms

| Platform | What to do | Link |
| :--- | :--- | :--- |
| OverTheWire: Bandit | Complete levels 0–10 using only SSH and terminal commands | https://overthewire.org/wargames/bandit/ |
| Learn Git Branching | Complete the Introduction Sequence and Ramping Up sections | https://learngitbranching.js.org/ |
| SadServers | Pick any "easy" scenario and fix the broken server | https://sadservers.com/ |
