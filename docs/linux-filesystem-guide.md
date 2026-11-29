# Linux Filesystem Guide

Understanding where everything lives on a Linux system — and why.

---

## The Filesystem Hierarchy Standard (FHS)

Linux organizes everything under a single tree rooted at `/` (called "root"). There are no drive letters like `C:\` — everything, including USB drives and network shares, is mounted somewhere inside this tree.

```text
/
├── bin/        → Essential binaries (ls, cp, mv, cat)
├── boot/       → Bootloader files and kernel image
├── dev/        → Device files (hard disks, USB, terminals)
├── etc/        → System-wide configuration files
├── home/       → Personal directories for each user (/home/ayoub)
├── lib/        → Shared libraries needed by /bin and /sbin
├── media/      → Automounted removable media (USB drives, DVDs)
├── mnt/        → Temporary manual mount points
├── opt/        → Optional third-party software
├── proc/       → Virtual filesystem: running processes & kernel info
├── root/       → Home directory of the root (admin) user
├── run/        → Runtime data (PIDs, sockets) — cleared on reboot
├── sbin/       → System binaries (for administration, e.g., fdisk)
├── srv/        → Data served by web/FTP servers
├── sys/        → Virtual filesystem: hardware and kernel state
├── tmp/        → Temporary files — usually cleared on reboot
├── usr/        → User programs and data (read-only after install)
│   ├── bin/    → Most user commands (python3, gcc, git)
│   ├── lib/    → Libraries for /usr/bin programs
│   └── share/  → Architecture-independent data, man pages
└── var/        → Variable data: logs, databases, mail spools
    └── log/    → System and application log files
```

---

## The Directories You Will Use Most

### `/home/<username>/`
Your personal workspace. All your files, config files (`.bashrc`, `.zshrc`), and projects live here. Abbreviated as `~`.

```bash
cd ~            # go home
ls -la ~        # list everything including hidden dotfiles
```

### `/etc/`
Read-only configuration for the whole system. Editing files here requires `sudo`.

```bash
cat /etc/hostname       # your machine's name
cat /etc/os-release     # your distro and version
ls /etc/                # browse all system config files
```

### `/var/log/`
Where services write their logs.

```bash
sudo tail -f /var/log/syslog        # live system log (Debian/Ubuntu)
sudo journalctl -f                  # live log via systemd (Arch, most modern distros)
```

### `/dev/`
Every hardware device appears here as a file.

```bash
ls /dev/sd*     # hard drives and USB drives
ls /dev/tty*    # terminal devices
ls /dev/null    # the "black hole" — anything written here disappears
```

### `/proc/`
A virtual filesystem updated in real time by the kernel.

```bash
cat /proc/cpuinfo       # CPU details
cat /proc/meminfo       # RAM details
cat /proc/uptime        # seconds since last boot
```

---

## Hidden Files & Dotfiles

Files and directories whose names start with `.` are hidden — `ls` skips them by default.

```bash
ls -a ~         # show hidden files too (-a = all)
ls -la ~        # long format with hidden files
```

Your shell config lives here:
- `~/.bashrc` — bash configuration (aliases, `PATH`, prompt)
- `~/.zshrc` — zsh configuration
- `~/.gitconfig` — your Git identity and settings
- `~/.ssh/` — SSH keys and known hosts

---

## File Permissions

Every file has three permission sets: **owner**, **group**, and **others**.

```bash
ls -l README.md
# -rw-r--r--  1  ayoub  ayoub  1234  Nov 29 00:30  README.md
#  │││││││││       │      │
#  │││││││││       │      └─ Group name
#  │││││││││       └─ Owner name
#  │││││││└┘─ Permissions for others (r--)
#  ││││└┘─── Permissions for group  (r--)
#  │└┘─────── Permissions for owner  (rw-)
#  └────────── File type (- = file, d = directory, l = symlink)
```

**Permission letters:** `r` = read, `w` = write, `x` = execute, `-` = no permission.

```bash
chmod +x script.sh          # add execute for owner
chmod 755 script.sh         # rwxr-xr-x  (owner: full, group+others: read+execute)
chmod 644 file.txt          # rw-r--r--  (owner: read+write, rest: read only)
sudo chown ayoub file.txt   # change owner
```

---

## Disk Usage

```bash
df -h           # disk space per partition (-h = human-readable: KB, MB, GB)
du -sh ~/       # total size of your home directory
du -sh *        # size of each item in the current directory
```
