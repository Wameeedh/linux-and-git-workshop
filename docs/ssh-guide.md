# SSH & Remote Access Guide

A practical guide to connecting securely to remote machines over SSH, transferring files, and setting up key-based authentication.

---

## What SSH Is

**SSH (Secure Shell)** is a protocol that lets you open an encrypted terminal session on a remote machine over any network. Once connected, you work in that machine's terminal exactly as if you were sitting in front of it.

```text
Your laptop  ──SSH──▶  Remote machine (server / Raspberry Pi / phone)
  (client)                    (server — runs sshd)
```

---

## Connecting to a Machine

```bash
ssh username@host
```

- `username` — your account name on the remote machine
- `host` — an IP address (`192.168.1.42`) or a hostname (`myserver.local`)

**Examples:**
```bash
ssh ayoub@192.168.43.50       # connect to a laptop on your hotspot
ssh pi@raspberrypi.local      # connect to a Raspberry Pi by hostname
ssh ayoub@myserver.com        # connect to a remote server
```

The first time you connect to a new host, SSH shows its fingerprint and asks you to confirm. Type `yes` and press Enter — it stores the fingerprint in `~/.ssh/known_hosts` so you are warned if it ever changes.

---

## Setting Up the SSH Server

### Ubuntu / Debian
```bash
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
sudo systemctl status ssh
```

### Arch / CachyOS
```bash
sudo pacman -S --needed openssh
sudo systemctl enable --now sshd
sudo systemctl status sshd
```

### Termux (Android Phone)
```bash
pkg install openssh
sshd            # start the server (runs on port 8022)
whoami          # note your username — it's often 'u0_a...' or 'user'
```
To connect to Termux from your laptop:
```bash
ssh -p 8022 user@<phone-ip>
```

---

## SSH Key Authentication (No More Passwords)

Passwords are inconvenient and weaker than key pairs. Set up key authentication once and you will never type a password for SSH again.

### Step 1 — Generate a key pair on your laptop
```bash
ssh-keygen -t ed25519 -C "your@email.com"
```
- Press Enter to accept the default path (`~/.ssh/id_ed25519`)
- Optionally set a passphrase for extra security

This creates two files:
- `~/.ssh/id_ed25519` — **private key** (never share this)
- `~/.ssh/id_ed25519.pub` — **public key** (safe to share)

### Step 2 — Copy your public key to the remote machine
```bash
ssh-copy-id username@remote-host
```

Or manually:
```bash
cat ~/.ssh/id_ed25519.pub | ssh username@host "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"
```

### Step 3 — Connect without a password
```bash
ssh username@host          # logs in automatically using your key
```

---

## Transferring Files

### `scp` — Secure Copy (simple, one-shot)
```bash
# Copy a file FROM your laptop TO a remote machine
scp report.pdf ayoub@192.168.43.50:~/documents/

# Copy a file FROM a remote machine TO your laptop
scp ayoub@192.168.43.50:~/data.csv ./local-copy.csv

# Copy an entire folder (-r = recursive)
scp -r myproject/ ayoub@192.168.43.50:~/
```

### `rsync` — Efficient Sync (skips unchanged files)
```bash
# Sync a local folder to a remote machine
rsync -avz myproject/ ayoub@192.168.43.50:~/myproject/

# Flags: -a = archive (preserve permissions, timestamps), -v = verbose, -z = compress
```

---

## Common SSH Problems & Fixes

| Error | Cause | Fix |
| :--- | :--- | :--- |
| `Connection refused` | sshd not running | `sudo systemctl start ssh` on the remote machine |
| `Connection timed out` | Different network, firewall, or wrong IP | Confirm both devices are on the same Wi-Fi / hotspot; check `ip a` |
| `Host key verification failed` | Machine's fingerprint changed | Edit `~/.ssh/known_hosts` and remove the stale line for that host |
| `Permission denied (publickey)` | Key not on remote machine | Run `ssh-copy-id` again or check `~/.ssh/authorized_keys` on remote |
| `WARNING: UNPROTECTED PRIVATE KEY FILE!` | Private key permissions too open | `chmod 600 ~/.ssh/id_ed25519` |

---

## Useful SSH Config (`~/.ssh/config`)

Avoid typing long `ssh username@192.168.43.50 -p 2222` commands every time:

```
Host mypi
    HostName 192.168.43.50
    User pi
    Port 22
    IdentityFile ~/.ssh/id_ed25519
```

Then connect with just:
```bash
ssh mypi
scp file.txt mypi:~/
```
