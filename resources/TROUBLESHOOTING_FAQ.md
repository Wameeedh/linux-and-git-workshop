# Troubleshooting & FAQ

Quick fixes for the most common issues workshop members hit during Linux, SSH, and Git sessions.

---

## Terminal & Filesystem

### `Permission denied` when running a script or command
- **If it's your script (`./script.sh`):** It doesn't have execute permission yet.
  ```bash
  chmod +x script.sh
  ./script.sh
  ```
- **If it's a system directory (`/etc`, `/usr`):** Prefix the command with `sudo` (only when you understand what it changes).

### `command not found`
- Check spelling and case (Linux commands are **case-sensitive**).
- Check if the program is installed: `which <command>`. If empty, install it with your package manager (`sudo apt install <pkg>` or `sudo pacman -S <pkg>`).

### Terminal looks frozen or stuck in a command
- Press `Ctrl+C` to interrupt the running command.
- If you are inside `less` or `man`, press `q` to quit.
- If you are stuck in `nano`, press `Ctrl+X`.

---

## Networking & SSH (Session 02)

### `ssh: connect to host <ip> port 22: Connection refused`
1. The OpenSSH server isn't running on the target machine:
   - Ubuntu/Debian: `sudo apt install -y openssh-server && sudo systemctl enable --now ssh`
   - Arch/CachyOS: `sudo pacman -S --needed openssh && sudo systemctl enable --now sshd`
2. Verify it's active: `sudo systemctl status ssh` (or `sshd`).

### `Connection timed out` when pinging or SSHing between laptop & phone
- Both devices must be on the **exact same Wi-Fi network or phone hotspot**.
- Some university/public Wi-Fi networks enable **AP/client isolation** (blocking device-to-device traffic). Switch to a phone hotspot to test.
- On Windows WSL2: WSL2 runs inside a virtual NAT network, so other devices on Wi-Fi cannot reach WSL2's IP directly without port forwarding.

### `python3 -m http.server 8000` says `Address already in use`
- Another server is already using port `8000`. Pick another port (e.g., `8080`):
  ```bash
  python3 -m http.server 8080
  ```

---

## Git & GitHub (Session 03)

### `git push` asks for a password and rejects my GitHub password
- GitHub no longer accepts account passwords for HTTPS Git operations.
- **Best fix:** Use **SSH** (`git@github.com:user/repo.git`) with an SSH key (`ssh-keygen -t ed25519`) added to your GitHub Settings → *SSH and GPG keys*.
- Alternatively, authenticate via GitHub CLI: `gh auth login`.

### `! [rejected] main -> main (non-fast-forward)`
- The remote branch on GitHub has commits you don't have locally yet.
- Pull first, then push:
  ```bash
  git pull origin main
  git push origin main
  ```

### Stuck in a merge conflict (`<<<<<<< HEAD`)
1. Run `git status` to see which files have conflicts (`both modified`).
2. Open the conflicted file, choose the code you want to keep, and **delete** the `<<<<<<<`, `=======`, and `>>>>>>>` marker lines.
3. Stage and commit the fix:
   ```bash
   git add <file>
   git commit -m "merge: resolve conflict in <file>"
   ```
