# 2. Permissions & Users

Linux is multi-user by design. Almost every `"Permission denied"` error comes down to **who owns the file** and **what mode bits are set**.

---

## Users, `root`, and `sudo`

- **Regular user:** Can modify files in `~` and `/tmp`, and run normal programs. Cannot alter system files.
- **`root` (UID 0):** The superuser with unrestricted access to everything.
- **`sudo`:** Temporarily runs a single command as `root`. Always prefer `sudo <cmd>` over logging in as `root`.

```bash
whoami               # Current username
id                   # Current user ID (uid), primary group (gid), and all groups
sudo apt update      # Run one command with admin privileges
```

---

## Reading `ls -l` Output

Run `ls -l` and look at the first column, owner, and group:

```text
-rwxr-xr-- 1 alice devs 2048 Dec  2 10:00 deploy.sh
│└─┬┘└─┬┘└─┬┘   │     │
│  │   │   │    │     └── Group owner (devs)
│  │   │   │    └──────── User owner (alice)
│  │   │   └───────────── Others (everyone else): r-- (read only)
│  │   └───────────────── Group: r-x (read + execute)
│  └───────────────────── Owner (user): rwx (read + write + execute)
└──────────────────────── File type: '-' = file, 'd' = directory, 'l' = symlink
```

### What `r`, `w`, `x` Mean

| Bit | Value | On a **file** | On a **directory** |
| --- | ----- | ------------- | ------------------ |
| `r` | `4` | Read contents | List filenames (`ls`) |
| `w` | `2` | Modify contents | Create, rename, or delete files inside it |
| `x` | `1` | Run as a program/script | Enter (`cd`) into it |

> A directory almost always needs `x` to be useful — without `x`, you can't `cd` into it or access files inside.

---

## Changing Permissions with `chmod`

You can use **symbolic** notation (quick edits) or **octal** numbers (setting all three groups at once).

### Symbolic (the easiest way for quick changes)

```bash
chmod +x deploy.sh       # Make a script executable for everyone
chmod u+x deploy.sh      # Executable for owner (u) only
chmod go-w secret.txt    # Remove write permission from group (g) and others (o)
```

### Numeric / Octal (sum of `r=4`, `w=2`, `x=1` per triplet)

| Number | Binary | Symbolic | Meaning |
| ------ | ------ | -------- | ------- |
| `7` | `111` | `rwx` | Read, write, execute |
| `6` | `110` | `rw-` | Read, write |
| `5` | `101` | `r-x` | Read, execute |
| `4` | `100` | `r--` | Read only |
| `0` | `000` | `---` | No access |

### The 4 Modes You Will Use 95% of the Time

| Mode | Meaning | Common use |
| ---- | ------- | ---------- |
| `644` | Owner `rw-`, everyone else `r--` | Normal files, configs, docs |
| `755` | Owner `rwx`, everyone else `r-x` | Executables, scripts, directories |
| `600` | Owner `rw-`, everyone else `---` | Private SSH keys (`~/.ssh/id_ed25519`), `.env` secrets |
| `700` | Owner `rwx`, everyone else `---` | Private directories (`~/.ssh`) |

```bash
chmod 644 config.yaml
chmod 755 build.sh
chmod 600 ~/.ssh/id_ed25519
```

> **Avoid `chmod 777`:** It lets every user and process on the machine edit and execute the file. Always fix ownership or grant minimal permissions instead.

---

## Changing Ownership with `chown`

```bash
sudo chown alice file.txt             # Change owner to alice
sudo chown alice:devs file.txt        # Change owner to alice and group to devs
sudo chown -R www-data:www-data /var/www/app   # Recursively change a directory
```

---

[← 1. Filesystem & Navigation](./01-filesystem-and-navigation.md) · [Home](./README.md) · [3. Streams, Pipes & Text →](./03-streams-pipes-and-text.md)
