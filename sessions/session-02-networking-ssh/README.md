# Session 02 — Networking, Remote SSH & Phone Missions

Infrastructure track covering Linux networking diagnostics, DNS resolution, local HTTP servers, and remote access via OpenSSH (including Android/Termux workflows).

## Materials

| Resource | Format | Link |
| :--- | :--- | :--- |
| Session Slides | PDF | [WAMEEDH_Meet_Linux_Session_02.pdf](WAMEEDH_Meet_Linux_Session_02.pdf) |
| Commands Cheatsheet | PDF | [WAMEEDH_Session_02_Cheatsheet.pdf](WAMEEDH_Session_02_Cheatsheet.pdf) |
| Commands Cheatsheet | TXT | [session02_commands_cheatsheet.txt](session02_commands_cheatsheet.txt) |

## Topics Covered

- **Network Inspection**: `ip a` and `ip route` to inspect interfaces, IP addresses, and the default gateway.
- **The Ping Ladder**: Step-by-step diagnostics (`127.0.0.1` → gateway → `8.8.8.8` → `google.com`).
- **DNS Resolution**: Querying nameservers with `nslookup` and `dig`.
- **Instant Local Web Server**: Serving files over LAN/hotspot with `python3 -m http.server 8000`.
- **Remote Access with SSH**: Installing and enabling `openssh-server` (Ubuntu/Debian & Arch/CachyOS), connecting from laptops or phones (Termux), and transferring files.
