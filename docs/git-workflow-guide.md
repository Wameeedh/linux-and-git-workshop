# Git Workflow Guide

A practical guide to thinking in Git — how snapshots work, how to collaborate cleanly, and how to fix common mistakes.

---

## The Mental Model

Git does not store file diffs — it stores **snapshots** of your entire project at each commit. If a file did not change, Git just points to the previous snapshot. This is why Git is fast.

```text
Working Directory  ──git add──▶  Staging Area  ──git commit──▶  Repository
  (your files)                  (index / cache)                  (.git/ folder)
```

- **Working Directory** — where you edit files normally
- **Staging Area** — a draft of your next commit; you choose exactly what goes in
- **Repository** — the permanent record of all commits

---

## The Core Loop

```bash
# 1. See what has changed
git status

# 2. Stage the changes you want to commit
git add file.py           # stage one file
git add .                 # stage everything

# 3. Commit the snapshot with a clear message
git commit -m "feat: add temperature converter"

# 4. Push to GitHub
git push origin main
```

Repeat this loop often — small, frequent commits are easier to understand and easier to revert.

---

## Writing Good Commit Messages

A commit message should answer: **"What does applying this commit do?"**

**Format:**
```
type: short description in imperative mood (max 72 chars)
```

**Common types:**
| Type | Use for |
| :--- | :--- |
| `feat` | A new feature or capability |
| `fix` | A bug fix |
| `docs` | Documentation only changes |
| `refactor` | Code restructuring, no behavior change |
| `chore` | Build, config, dependency updates |

**Good examples:**
```
feat: add ping ladder diagnostic function
fix: handle empty input in grade calculator
docs: add SSH key setup section to guide
```

**Bad examples:**
```
update               ← too vague
fixed stuff          ← not specific, past tense
WIP                  ← never commit work-in-progress to main
```

---

## Branching

Create a branch whenever you work on something new — it keeps `main` stable.

```bash
git switch -c feature-ssh-guide      # create and switch to a new branch
git switch main                      # switch back to main
git branch                           # list all local branches
git branch -d feature-ssh-guide      # delete a branch after merging
```

**Merge a branch into main:**
```bash
git switch main
git merge feature-ssh-guide
```

---

## Resolving Merge Conflicts

When two branches edit the same part of a file, Git cannot decide which version to keep — it marks the conflict for you to resolve.

**A conflict looks like this inside the file:**
```text
<<<<<<< HEAD
print("Hello from main branch")
=======
print("Hello from feature branch")
>>>>>>> feature-greeting
```

**How to fix it:**
1. Open the file and decide which version (or combination) to keep.
2. Delete the `<<<<<<<`, `=======`, and `>>>>>>>` lines entirely.
3. Stage the fixed file: `git add <file>`
4. Complete the merge: `git commit -m "merge: resolve greeting conflict"`

---

## Working With Remotes

```bash
git remote -v                            # list remotes and their URLs
git remote add origin git@github.com:... # link a local repo to GitHub

git fetch origin                         # download changes without merging
git pull origin main                     # fetch + merge remote main into yours
git push origin main                     # upload your commits to GitHub
git push -u origin feature-branch        # push a new branch and track it
```

---

## Inspecting History

```bash
git log --oneline                       # compact one-line-per-commit view
git log --oneline --graph --all         # ASCII branch-and-merge tree
git show <commit-sha>                   # see the full diff of one commit
git diff                                # unstaged changes
git diff --staged                       # staged changes (what will be committed)
git blame file.py                       # see who last changed each line
```

---

## Undoing Things

| Situation | Command |
| :--- | :--- |
| Unstage a file (keep changes) | `git restore --staged file.py` |
| Discard all changes in a file | `git restore file.py` |
| Amend the last commit message | `git commit --amend -m "new message"` |
| Undo a commit but keep changes staged | `git reset --soft HEAD~1` |
| Revert a pushed commit safely | `git revert <commit-sha>` |

> **Never use `git reset --hard` on shared branches** — it rewrites history and breaks everyone else's copy.

---

## A Clean `.gitignore`

A `.gitignore` file tells Git which files to never track. Always create one at the start of a project.

**Common entries for Linux/programming projects:**
```gitignore
# Compiled outputs
*.o
*.out
a.out

# Python
__pycache__/
*.pyc
*.pyo
*.egg-info/
venv/

# Editor and OS files
.DS_Store
Thumbs.db
.vscode/
*.swp

# Secrets and environment
.env
*.key
*.pem
```

Generate a template automatically: https://www.toptal.com/developers/gitignore
