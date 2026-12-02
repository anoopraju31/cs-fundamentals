# Getting Started with Linux (80/20 Guide)

You don't need to memorize hundreds of commands to be productive in Linux. Roughly **20% of Linux concepts and commands handle 80% of everyday work** — navigating servers, managing files and permissions, chaining commands, debugging processes, installing software, and connecting over SSH.

---

## Core Mental Model

Before touching commands, keep these four ideas in mind:

1. **Kernel vs. Shell vs. Terminal**
   - **Kernel:** The core OS that talks to hardware (CPU, memory, disk, network).
   - **Shell:** The program that interprets your commands (usually `bash` or `zsh`).
   - **Terminal:** The window/app that displays the shell.
2. **Everything is a file**
   - Regular files, directories, hardware devices, and even running process info are exposed through a single unified directory tree starting at `/`.
3. **Case-sensitive & extension-agnostic**
   - `Notes.txt` and `notes.txt` are two different files. File extensions (`.txt`, `.sh`) are mostly for humans; Linux checks file headers and permissions to know what a file does.
4. **Small tools, composed together**
   - Instead of one giant command for everything, Linux prefers small single-purpose commands connected with pipes (`|`).

---

## Sections

| # | Section | What you'll learn (the 20% that matters) |
| - | ------- | ---------------------------------------- |
| 1 | [Filesystem & Navigation](./01-filesystem-and-navigation.md) | Directory tree (`/etc`, `/var`, `/home`), paths, `ls`, `cd`, `cp`, `mv`, `rm`, viewing files |
| 2 | [Permissions & Users](./02-permissions-and-users.md) | `root`, `sudo`, reading `rwx`, `chmod` (`755` / `644`), `chown` |
| 3 | [Streams, Pipes & Text](./03-streams-pipes-and-text.md) | `stdin`/`stdout`/`stderr`, redirection (`>`, `>>`), pipes (`\|`), `grep`, `find` |
| 4 | [Processes & Services](./04-processes-and-services.md) | `ps`, `top`/`htop`, `df`/`du`, background jobs, `kill`, `systemd` (`systemctl`, `journalctl`) |
| 5 | [Packages & Environment](./05-packages-and-environment.md) | `apt`, `PATH`, environment variables, `.bashrc`, exit codes (`$?`, `&&`) |
| 6 | [Networking & SSH](./06-networking-and-ssh.md) | `ip`, `curl`, `ss`, `ssh`, SSH keys, `scp`/`rsync` |

---

## 60-Second Cheat Sheet

| Goal | Command |
| ---- | ------- |
| Where am I? | `pwd` |
| List all files with details | `ls -la` |
| Move into a directory / go home | `cd dir/` / `cd ~` |
| Read a file / follow live logs | `less file` / `tail -f app.log` |
| Search text inside files | `grep -rn "pattern" .` |
| Find files by name | `find . -name "*.log"` |
| Make a script executable | `chmod +x script.sh` |
| Run as admin | `sudo <command>` |
| Check running processes / disk | `htop` (or `top`) / `df -h` |
| Kill a stuck process | `kill <PID>` (or `kill -9 <PID>`) |
| Check a service status & logs | `systemctl status nginx` / `journalctl -u nginx` |
| Connect to a remote server | `ssh user@host` |
| Built-in manual for any command | `man <command>` or `<command> --help` |

---

**Start here:** [1. Filesystem & Navigation →](./01-filesystem-and-navigation.md)
