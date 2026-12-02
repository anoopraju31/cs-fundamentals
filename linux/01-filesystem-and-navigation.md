# 1. Filesystem & Navigation

Linux has no drive letters (`C:\`, `D:\`). Everything lives in a single tree starting at `/` (the **root directory**).

---

## The Directories You Actually Need to Know

| Path | What lives here |
| ---- | --------------- |
| `/` | Root of the entire filesystem |
| `/home/<user>` (`~`) | Your personal files, configs, and workspace |
| `/root` | Home directory for the `root` (admin) user |
| `/etc` | System and app configuration files (e.g., `/etc/nginx/nginx.conf`) |
| `/var/log` | Log files written by the OS and services |
| `/tmp` | Temporary files (usually cleared on reboot) |
| `/usr/bin` & `/bin` | Standard user commands and installed binaries |
| `/usr/local/bin` | Custom binaries/scripts you install manually |
| `/dev` | Devices exposed as files (disks, `/dev/null` black hole) |

---

## Paths & Shortcuts

- **Absolute path:** starts from `/` (e.g., `/var/log/syslog`). Always works no matter where you are.
- **Relative path:** starts from your current directory (e.g., `logs/app.log`).

| Symbol | Meaning |
| ------ | ------- |
| `.` | Current directory |
| `..` | Parent directory |
| `~` | Your home directory (`/home/<user>`) |
| `-` | Previous directory (used with `cd -`) |
| `.name` | Hidden file or directory (starts with a dot) |

---

## Navigation & Listing

```bash
pwd                  # Print working directory (where am I?)
ls                   # List files
ls -la               # Long format (-l) including hidden files (-a)
ls -lh               # Human-readable file sizes (KB, MB, GB)
ls -lt               # Sort by most recently modified

cd /var/log          # Move to an absolute path
cd ..                # Go up one level
cd ~                 # Go home (or just: cd)
cd -                 # Toggle back to the previous directory
```

> **Tip:** Press `Tab` while typing any command or path to autocomplete. Press `Tab` twice to list options.

---

## Creating, Copying, Moving & Deleting

```bash
mkdir projects                # Create a directory
mkdir -p app/src/utils        # Create nested directories (-p = no error if exists)
touch notes.txt               # Create an empty file (or update timestamp)

cp a.txt b.txt                # Copy file
cp -r dir1/ dir2/             # Copy directory recursively (-r)

mv old.txt new.txt            # Rename a file
mv file.txt ~/archive/        # Move a file to another directory

rm file.txt                   # Delete a file (no Recycle Bin!)
rm -r folder/                 # Delete a directory and its contents
rm -rf folder/                # Force delete without confirmation prompts
```

> **Warning:** `rm` is permanent. Double-check the path before running `rm -rf`, and never run `rm -rf /` or `rm -rf *` carelessly.

---

## Reading Files

Pick the tool based on file size:

| Command | Best for |
| ------- | -------- |
| `cat file` | Short files (dumps entire file to terminal) |
| `less file` | Large files (scrollable; press `q` to quit, `/word` to search) |
| `head -n 20 file` | First 20 lines |
| `tail -n 50 file` | Last 50 lines |
| `tail -f app.log` | Watch a log file update in real time (`Ctrl+C` to stop) |

---

## Links (Shortcuts)

A **symbolic link (symlink)** is a pointer to another file or directory — heavily used for configs and versioning.

```bash
ln -s /path/to/target shortcut_name    # Create a symlink
ls -l shortcut_name                    # Shows: shortcut_name -> /path/to/target
```

Deleting the symlink (`rm shortcut_name`) removes only the pointer, not the target.

---

[← Home](./README.md) · [2. Permissions & Users →](./02-permissions-and-users.md)
