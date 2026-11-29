# Task 02 — Network & SSH Mission (Session 02)

**Goal:** Diagnose your network connection layer by layer, serve files over your local network, and connect remotely using SSH.

---

## Part 1: Network Inspection & The Ping Ladder

1. Run `ip a` and identify:
   - Your active network interface (e.g., `wlan0`, `eth0`, `enp...`).
   - Your local IPv4 address (e.g., `192.168.x.x`).
2. Run `ip route` and find your **default gateway** IP (the address right after `default via`).
3. Execute the **4-step Ping Ladder**:
   - Step 1 (Loopback): `ping -c 3 127.0.0.1`
   - Step 2 (Gateway): `ping -c 3 <your-gateway-ip>`
   - Step 3 (Internet IP): `ping -c 3 8.8.8.8`
   - Step 4 (DNS + Internet): `ping -c 3 google.com`
4. Query DNS directly for `github.com` using `nslookup github.com` and `dig github.com`.

## Part 2: Instant Local Web Server

5. Create a folder `~/web-mission` with a simple `index.html` file:
   ```bash
   mkdir -p ~/web-mission
   echo "<h1>Hello from $(hostname)</h1>" > ~/web-mission/index.html
   cd ~/web-mission && python3 -m http.server 8000
   ```
6. Open `http://localhost:8000` in your browser.
7. Connect your phone (or a teammate's laptop) to the **same Wi-Fi / hotspot** and open `http://<your-laptop-ip>:8000`.
8. Stop the server with `Ctrl+C`.

## Part 3: Remote SSH & File Transfer

9. Install and start OpenSSH server on your Linux machine (see [Session 02 Cheatsheet](../sessions/session-02-networking-ssh/session02_commands_cheatsheet.txt) for Ubuntu/Debian vs. Arch).
10. Verify it is running: `sudo systemctl status ssh` (or `sshd`).
11. Connect to your machine from another terminal, a teammate's laptop, or your phone (using **Termux**):
    ```bash
    ssh <username>@<laptop-ip>
    ```
12. Transfer a test file from one machine to the other using `scp`:
    ```bash
    scp test.txt <username>@<laptop-ip>:~/
    ```

## Verification Checklist

- [ ] You can explain what each step of the Ping Ladder tests if it fails.
- [ ] You accessed your `python3 -m http.server` page from another device on the same network.
- [ ] You logged into your machine over `ssh` and transferred a file with `scp`.
