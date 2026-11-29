# How to Use the Terminal

A practical guide to thinking in the terminal — how to read commands, navigate safely, and build good habits from day one.

---

## The Anatomy of a Command

Every Linux command follows the same pattern:

```text
command  [options]  [arguments]
  │          │          │
  │          │          └─ What to act on (file, directory, address...)
  │          └─ How to act (flags that change behavior)
  └─ What to run
```

**Example:**
```bash
ls    -lh    /etc
 │      │      │
 │      │      └─ Argument: the directory to list
 │      └─ Options: -l (long format) + -h (human-readable sizes)
 └─ Command: list directory contents
```

Options (flags) starting with `-` are single letters; `--` introduces a long-form name:

```bash
ls -a           # short flag
ls --all        # same thing, long form
ls -l -a -h     # three separate flags
ls -lah         # three flags combined into one
```

---

## Reading Man Pages

Every standard command has a built-in manual:

```bash
man ls          # open the manual for ls
```

Inside `man`:
- Press `Space` or `f` → scroll forward one page
- Press `b` → scroll back one page
- Press `/pattern` + Enter → search for text
- Press `n` → jump to next match
- Press `q` → quit

For a quicker summary, use:
```bash
ls --help       # short help text
```

---

## Navigating the Filesystem

Think of the Linux filesystem as a single tree rooted at `/`. You are always "inside" one directory — your **working directory**.

```bash
pwd             # print working directory (where am I right now?)
ls              # list what's here
ls -la          # long listing including hidden files (starting with .)
cd /etc         # jump to an absolute path (from root)
cd documents    # jump to a relative path (from current dir)
cd ..           # go up one level to the parent directory
cd ~            # go to your home directory (/home/username)
cd -            # go back to the previous directory
```

**Relative vs Absolute paths:**
- Absolute: always starts with `/` → `/home/ayoub/projects`
- Relative: starts from where you are → `../projects` or `./scripts`

---

## Safe File Operations

Always confirm where you are before destructive operations:

```bash
pwd                         # verify location
ls                          # verify contents

# SAFE — targeted removal
rm file.txt                 # delete one file
rm -r myfolder/             # delete a folder and all its contents

# DANGEROUS — only run when you are 100% certain
rm -rf /path/to/something   # recursive force delete, no confirmation
```

> **Never run `rm -rf` with a path you are not certain about.** There is no recycle bin on the Linux command line.

The pattern `cp` (copy) before `rm` (remove) gives you a safety net:
```bash
cp important.conf important.conf.bak   # backup first
rm important.conf                      # then delete
```

---

## Reading Output & Error Messages

Linux commands follow a convention:
- **stdout** (standard output) — normal results, printed to the terminal
- **stderr** (standard error) — error messages, also printed to the terminal but a separate stream
- **exit code** — `0` means success; any non-zero value means failure

```bash
ls /nonexistent
# ls: cannot access '/nonexistent': No such file or directory  ← this goes to stderr

echo $?         # print the exit code of the last command
# 2             ← non-zero = failure
```

---

## Tab Completion & History

The terminal does a lot of work for you:

| Shortcut | What it does |
| :--- | :--- |
| `Tab` | Autocomplete a command, path, or filename |
| `Tab Tab` | Show all possible completions |
| `↑` / `↓` | Scroll through command history |
| `Ctrl+R` | Reverse-search your history by typing |
| `Ctrl+C` | Kill the running command |
| `Ctrl+L` | Clear the screen (same as `clear`) |
| `Ctrl+A` | Jump to start of line |
| `Ctrl+E` | Jump to end of line |

**Use Tab constantly.** It prevents typos in paths and confirms that the file actually exists.

---

## Pipes & Redirection

Linux tools are designed to be chained together — the output of one becomes the input of the next:

```bash
# Pipe: send output of left command into right command
cat /etc/passwd | grep ayoub | cut -d: -f1

# Redirect output to a file (overwrite)
ls -la > listing.txt

# Redirect output to a file (append)
echo "new line" >> listing.txt

# Redirect errors to a file
gcc program.c 2> errors.log

# Redirect both stdout and stderr
./script.sh > output.log 2>&1
```

---

## Getting Help Without Leaving the Terminal

```bash
man ls                  # full manual
ls --help               # quick summary
type ls                 # what kind of thing is 'ls'? (alias, builtin, file)
which python3           # where is the python3 binary?
info grep               # alternative to man, sometimes more detailed
```
