# Task 03 — Git & GitHub Collaboration Mission (Session 03)

**Goal:** Practice the full Git lifecycle: local commits, `.gitignore`, branching, resolving a merge conflict, and opening a Pull Request on GitHub.

---

## Part 1: Local Repo & `.gitignore`

1. Confirm your Git identity is set:
   ```bash
   git config --global user.name
   git config --global user.email
   ```
2. Create a new folder `~/git-mission`, initialize a repo (`git init`), and make sure your default branch is `main`.
3. Create a `.gitignore` file that ignores `*.log` and `.env`, then create `app.py`, `debug.log`, and `.env`.
4. Run `git status` — confirm `debug.log` and `.env` are **ignored** and do not show up as untracked.
5. Stage and commit `.gitignore` and `app.py`:
   ```bash
   git add .gitignore app.py
   git commit -m "feat: initialize project with gitignore"
   ```

## Part 2: Branching & Resolving a Merge Conflict

6. Create and switch to a branch `feature-greeting`:
   ```bash
   git switch -c feature-greeting
   ```
7. Edit line 1 of `app.py` to `print("Hello from feature-greeting")` and commit it.
8. Switch back to `main` (`git switch main`), edit line 1 of `app.py` to `print("Hello from main")`, and commit it.
9. Merge `feature-greeting` into `main`:
   ```bash
   git merge feature-greeting
   ```
10. Git will report a **merge conflict** in `app.py`. Open `app.py`, remove the conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`), keep the final version you want, then run:
    ```bash
    git add app.py
    git commit -m "merge: resolve greeting conflict"
    ```
11. Inspect your history with `git log --oneline --graph --all`.

## Part 3: Push to GitHub & Open a Pull Request

12. Create an empty repository on GitHub (e.g., `linux-workshop-mission`), link it as `origin`, and push `main`:
    ```bash
    git remote add origin <your-repo-url>
    git push -u origin main
    ```
13. Create a new branch `docs-readme`, add a `README.md`, commit, push (`git push -u origin docs-readme`), and open a **Pull Request** on GitHub, then merge it!

## Verification Checklist

- [ ] `git status` is clean and `debug.log` / `.env` were never committed.
- [ ] `git log --oneline --graph --all` shows the branch and merge resolution.
- [ ] Your repository and merged PR are visible on GitHub.
