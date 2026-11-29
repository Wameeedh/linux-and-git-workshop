# Contributing

Thanks for helping improve the WAMEEDH Linux & Git Workshop. This guide keeps contributions consistent and beginner-friendly.

---

## Setup

1. Fork the repository and clone your fork:
   ```bash
   git clone git@github.com:<your-username>/linux-and-git-workshop.git
   cd linux-and-git-workshop
   ```

2. Create a branch for your work:
   ```bash
   git switch -c your-branch-name
   ```

3. Make your changes, commit, push, and open a Pull Request.

---

## What You Can Contribute

### Session Materials
Session slides and cheatsheets (PDF and TXT) live under `sessions/session-XX-*/`. If you update a slide deck, replace the PDF and update the corresponding TXT cheatsheet to match.

### Tasks & Projects
Task files live under `projects/`. Each task must follow this structure:

```text
# Task XX — Title

> Attempt independently first. ...

**Session:** XX · **Difficulty:** Beginner / Intermediate / Advanced

---

## Goal
## Requirements
## Part 1 — ...
## Verification Checklist
## Concepts Practiced
## Optional Challenge
```

- Keep **Verification Checklist** rows concrete: state the exact command and the exact expected output.
- **Never put the solution inside the task file.** Hints are allowed; worked answers are not.

### Documentation (`docs/`)
In-depth guides beyond the cheatsheets. Each guide should:
- Explain the *why*, not just the *what*.
- Include real command examples with expected output.
- Cover common errors and how to fix them.

### Resources (`resources/`)
- `LINUX_ROADMAP.md` — phase-based learning path
- `TROUBLESHOOTING_FAQ.md` — quick-fix entries following the pattern: **symptom → cause → fix**
- `RECOMMENDED_RESOURCES.md` — links must be free, stable, and directly relevant

---

## Style Guidelines

- Use standard Markdown. Render locally with any Markdown preview tool.
- Code blocks must specify the language: ` ```bash `, ` ```text `, ` ```python `.
- Command examples must be copy-pasteable — no placeholder values without clear annotation (e.g., `<your-ip>`).
- Keep line length reasonable; prefer clarity over brevity.
- Avoid jargon without explanation when writing for beginners.

---

## Commit Messages

Follow the same convention taught in Session 03:

```
type: short description in imperative mood
```

| Type | Use for |
| :--- | :--- |
| `feat` | New task, guide, or section |
| `fix` | Correction to an existing command or explanation |
| `docs` | README or guide updates |
| `chore` | File renames, folder restructuring |

**Examples:**
```
feat: add task 04 for shell scripting basics
fix: correct scp flag in task 02 verification table
docs: expand git-workflow-guide with rebase section
```

---

## Pull Request Checklist

Before opening a PR, confirm:

- [ ] All commands in your contribution are tested and produce the stated output.
- [ ] No solution code or worked answers inside task files.
- [ ] Commit messages follow the type-prefix convention.
- [ ] No build artifacts, compiled binaries, or large unrelated files committed.

Be respectful and constructive in reviews.
