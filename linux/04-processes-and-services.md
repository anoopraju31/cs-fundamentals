# 4. Processes, Resources & Services

A **process** is a running instance of a program, identified by a unique **PID** (Process ID). Understanding how to inspect, control, and stop processes — and manage background services — is essential for debugging any Linux machine.

---

## Viewing Running Processes

```bash
ps aux                  # Snapshot of all running processes (user, PID, %CPU, %MEM, command)
ps aux | grep python    # Filter for python processes
top                     # Live updating process viewer (press 'q' to quit)
htop                    # Friendlier interactive viewer (installable if missing)
```

---

## Checking Disk & Memory Usage

When a server slows down or fails to write files, check these three first:

```bash
df -h                   # Free disk space per mounted filesystem (-h = human-readable)
du -sh *                # Disk size of each item in current directory
free -h                 # RAM and swap usage
uptime                  # How long the system has been up + 1/5/15-min load averages
```

---

## Foreground & Background Jobs

| Action | Shortcut / Command |
| ------ | ------------------ |
| Interrupt / stop the current foreground command | `Ctrl+C` (sends `SIGINT`) |
| Pause the current foreground command | `Ctrl+Z` (sends `SIGTSTP`) |
| Resume the paused job in the background | `bg` |
| Bring a background job back to the foreground | `fg` |
| List paused/background jobs in this shell | `jobs` |
| Start a command directly in the background | `python server.py &` |
| Keep it running even after you log out | `nohup python server.py > app.log 2>&1 &` |

---

## Stopping Processes (`kill`)

`kill` sends a **signal** to a process by PID:

| Signal | Number | Behavior |
| ------ | ------ | -------- |
| `SIGTERM` | `15` (default) | Polite request: "clean up, close files, and exit" |
| `SIGKILL` | `9` | Immediate OS termination (cannot be ignored; no cleanup) |

```bash
kill 1234               # Polite stop (always try this first)
kill -9 1234            # Force kill if PID 1234 ignores SIGTERM
pkill -f "node app.js"  # Kill by matching command name/args
```

---

## Managing Services with `systemd`

Long-running background daemons (`nginx`, `docker`, `postgresql`, `ssh`) are managed by **systemd** using `systemctl`.

```bash
sudo systemctl status nginx      # Is it running? Shows recent log lines too
sudo systemctl start nginx       # Start now
sudo systemctl stop nginx        # Stop now
sudo systemctl restart nginx     # Stop and start (use after config edits)
sudo systemctl reload nginx      # Reload config without dropping connections (if supported)

sudo systemctl enable nginx      # Auto-start on boot
sudo systemctl disable nginx     # Do not auto-start on boot
```

### Reading Service Logs with `journalctl`

```bash
journalctl -u nginx              # All logs for the nginx service
journalctl -u nginx -f           # Follow live logs (like tail -f)
journalctl -u nginx -n 100       # Last 100 log lines
journalctl -u nginx --since "1 hour ago"
```

---

[← 3. Streams, Pipes & Text](./03-streams-pipes-and-text.md) · [Home](./README.md) · [5. Packages & Environment →](./05-packages-and-environment.md)
