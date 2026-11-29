# Task 02 — Network & SSH Mission

> **Attempt independently first.** Use `man <command>` or the [Session 02 Cheatsheet](../sessions/session-02-networking-ssh/session02_commands_cheatsheet.txt) if you need a flag reminder.

**Session:** 02 — Networking, Remote SSH & Phone Missions · **Difficulty:** Beginner–Intermediate

---

## Goal

Diagnose your network connection layer by layer, serve files over your local network, and connect remotely to another machine via SSH.

## Requirements

- Complete every part in order.
- Both devices (laptop + partner's laptop or phone) must be on the **same Wi-Fi or phone hotspot**.
- Verify your work using the **Verification Checklist** at the end.

---

## Part 1 — Network Inspection

1. Display all your network interfaces and find your active one (e.g., `wlan0`, `eth0`):
   ```bash
   ip a
   ```
   Note your **local IPv4 address** (the number after `inet`, e.g., `192.168.x.x`).

2. Display the routing table and find your **default gateway** (the IP after `default via`):
   ```bash
   ip route
   ```

---

## Part 2 — The Ping Ladder

Run these four steps in order. Each one tests a deeper layer of connectivity:

| Step | Command | Tests |
| :--- | :--- | :--- |
| 1 — Loopback | `ping -c 3 127.0.0.1` | Your local TCP/IP stack |
| 2 — Gateway | `ping -c 3 <your-gateway-ip>` | Your router / phone hotspot |
| 3 — Internet IP | `ping -c 3 8.8.8.8` | Internet routing without DNS |
| 4 — DNS + Internet | `ping -c 3 google.com` | Full end-to-end including DNS |

If any step fails, the layer it tests is broken — you do not need to run the remaining steps.

Also query DNS directly:
```bash
nslookup github.com
dig github.com
```

---

## Part 3 — Instant Local Web Server

3. Create a small folder with a test page:
   ```bash
   mkdir -p ~/web-mission
   echo "<h1>Hello from $(hostname)</h1>" > ~/web-mission/index.html
   ```

4. Start the Python HTTP server:
   ```bash
   cd ~/web-mission && python3 -m http.server 8000
   ```

5. Open `http://localhost:8000` in your browser and confirm you see the page.

6. Connect your phone (or a partner's laptop) to the **same network** and open `http://<your-laptop-ip>:8000` from their browser.

7. Stop the server with `Ctrl+C`.

---

## Part 4 — SSH Setup & Remote Access

8. Install and start the OpenSSH server:

   **Ubuntu / Debian:**
   ```bash
   sudo apt install -y openssh-server
   sudo systemctl enable --now ssh
   sudo systemctl status ssh
   ```
   **Arch / CachyOS:**
   ```bash
   sudo pacman -S --needed openssh
   sudo systemctl enable --now sshd
   sudo systemctl status sshd
   ```

9. Connect from another terminal, a partner's laptop, or your phone (Termux):
   ```bash
   ssh <your-username>@<your-laptop-ip>
   ```
   Type `exit` to disconnect.

10. Transfer a test file using `scp`:
    ```bash
    echo "transfer test" > transfer_test.txt
    scp transfer_test.txt <username>@<target-ip>:~/
    ```

---

## Verification Checklist

| Check | Expected Result |
| :--- | :--- |
| All 4 ping ladder steps complete | No packet loss on each step |
| `nslookup github.com` returns an IP | At least one IP address shown |
| Browser shows page from `python3 -m http.server 8000` | `<h1>Hello from <hostname></h1>` visible |
| Another device accessed your server over the network | Page loads from `http://<your-ip>:8000` |
| `ssh` connection to your machine succeeded | Remote shell prompt appeared |
| `scp` file transfer completed | File appears in destination's `~/` |

---

## Concepts Practiced

- `ip a`, `ip route` — interface and routing inspection
- `ping -c 3`, `nslookup`, `dig` — connectivity and DNS diagnostics
- `python3 -m http.server` — instant local HTTP server
- OpenSSH server installation and `systemctl` service management
- `ssh user@host` — remote login
- `scp` — secure file transfer

## Optional Challenge

Set up **SSH key authentication** so you can connect without a password:
```bash
ssh-keygen -t ed25519
ssh-copy-id <username>@<target-ip>
ssh <username>@<target-ip>   # should log in without asking for a password
```
See [docs/ssh-guide.md](../docs/ssh-guide.md) for the full walkthrough.
