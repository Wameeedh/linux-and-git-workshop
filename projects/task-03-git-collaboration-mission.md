# Task 03 — Git & GitHub Collaboration Mission

> **Attempt independently first.** Use `man git-<command>` or the [Session 03 Cheatsheet](../sessions/session-03-git-github/session03_commands_cheatsheet.txt) if you need a flag reminder.

**Session:** 03 — Git, GitHub & Collaborative Engineering · **Difficulty:** Beginner–Intermediate

---

## Goal

Practice the full Git lifecycle: local commits, `.gitignore`, branching, resolving a merge conflict, and opening a Pull Request on GitHub.

## Requirements

- Complete every part in order.
- Do not look at someone else's solution before finishing each part yourself.
- Verify your work using the **Verification Checklist** at the end.

---

## Part 1 — Identity & Local Repo

1. Confirm your Git identity is set:
   ```bash
   git config --global user.name
   git config --global user.email
   ```
   If either is empty, set it:
   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "you@example.com"
   git config --global init.defaultBranch main
   ```

2. Create a new project folder and initialize a Git repository:
   ```bash
   mkdir ~/git-mission && cd ~/git-mission
   git init
   ```

---

## Part 2 — `.gitignore` & First Commit

3. Create a `.gitignore` that ignores `*.log` and `.env`:
   ```bash
   echo "*.log" > .gitignore
   echo ".env" >> .gitignore
   ```

4. Create some files:
   ```bash
   touch app.py debug.log .env
   ```

5. Run `git status` and confirm `debug.log` and `.env` are **not** listed as untracked.

6. Stage and commit only the tracked files:
   ```bash
   git add .gitignore app.py
   git commit -m "feat: initialize project with gitignore"
   ```

---

## Part 3 — Branching & Merge Conflict

7. Create and switch to a new branch:
   ```bash
   git switch -c feature-greeting
   ```

8. Edit `app.py` — add this line and commit:
   ```bash
   echo 'print("Hello from feature-greeting")' > app.py
   git commit -am "feat: add greeting from feature branch"
   ```

9. Switch back to `main` and make a conflicting change:
   ```bash
   git switch main
   echo 'print("Hello from main")' > app.py
   git commit -am "feat: add greeting from main"
   ```

10. Merge `feature-greeting` into `main` — this will cause a conflict:
    ```bash
    git merge feature-greeting
    ```

11. Open `app.py`, resolve the conflict (remove the `<<<<<<<`, `=======`, `>>>>>>>` markers, keep the version you want), then:
    ```bash
    git add app.py
    git commit -m "merge: resolve greeting conflict"
    ```

12. Inspect your full history:
    ```bash
    git log --oneline --graph --all
    ```

---

## Part 4 — Push to GitHub & Pull Request

13. Create an empty repository on GitHub (e.g., `linux-workshop-mission`) with no README.

14. Link it and push:
    ```bash
    git remote add origin git@github.com:<your-username>/linux-workshop-mission.git
    git push -u origin main
    ```

15. Create a new branch, add a `README.md`, and open a Pull Request:
    ```bash
    git switch -c docs-readme
    echo "# Linux Workshop Mission" > README.md
    git add README.md
    git commit -m "docs: add project README"
    git push -u origin docs-readme
    ```
    Go to GitHub and open a PR from `docs-readme` → `main`, then merge it.

---

## Verification Checklist

| Check | Command | Expected Result |
| :--- | :--- | :--- |
| `.gitignore` works | `git status` | `debug.log` and `.env` not listed |
| Merge conflict resolved | `git log --oneline --graph --all` | Shows two branches merging into one |
| Repo on GitHub | Open in browser | All commits visible on GitHub |
| PR merged | GitHub PR page | PR shows "Merged" status |

---

## Concepts Practiced

- `git config --global`, `git init`
- `.gitignore` — ignoring files by pattern
- `git add`, `git commit`, `git status`, `git diff`
- `git switch -c` — creating and switching branches
- Merge conflicts — recognizing, resolving, and completing
- `git log --oneline --graph --all`
- `git remote add`, `git push -u`, Pull Requests on GitHub

## Optional Challenge

Add a `docs/` folder with a `notes.md` file to your repo, push it on a new branch, and practice requesting a code review from a partner before merging the PR.

See [docs/git-workflow-guide.md](../docs/git-workflow-guide.md) for commit message conventions and an undo-commands reference.
