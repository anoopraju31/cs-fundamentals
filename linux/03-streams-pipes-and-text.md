# 3. Streams, Pipes & Text

Linux's real superpower is combining small commands using **streams** and **pipes** so you can filter logs, inspect data, and automate tasks right from the terminal.

---

## The Three Standard Streams

Every running command has three default I/O channels:

| Stream | FD | Default target | Purpose |
| ------ | -- | -------------- | ------- |
| `stdin` | `0` | Keyboard | Input read by the command |
| `stdout` | `1` | Terminal screen | Normal output |
| `stderr` | `2` | Terminal screen | Error messages |

Because `stdout` and `stderr` are separate, you can save normal output without mixing in errors (or vice versa).

---

## Redirection (`>`, `>>`, `2>`, `&>`)

```bash
ls -la > files.txt            # Write stdout to files.txt (overwrites!)
echo "new line" >> files.txt  # Append stdout to files.txt

./run.sh 2> errors.log        # Redirect only stderr (FD 2)
./run.sh > out.log 2>&1       # Send both stdout and stderr to out.log
./run.sh &> all.log           # Bash/zsh shorthand for stdout + stderr
./noisy.sh > /dev/null 2>&1   # Silence all output completely
```

---

## Pipes (`|`)

`|` connects the **stdout** of the left command directly into the **stdin** of the right command.

```bash
cat access.log | grep "500" | wc -l
# Read log  ->  keep lines with "500"  ->  count matching lines
```

```bash
ps aux | grep nginx           # Find running nginx processes
ls -la | less                 # Scroll through a long directory listing
history | grep ssh            # Find past SSH commands you ran
```

---

## Searching Text with `grep`

`grep` searches inside files (or piped output) for lines matching a pattern.

```bash
grep "ERROR" app.log               # Lines containing ERROR
grep -i "error" app.log            # Case-insensitive (-i)
grep -rn "TODO" src/               # Recursive (-r) with line numbers (-n)
grep -v "^#" nginx.conf            # Invert match (-v): hide comment lines
grep -E "404|500" access.log       # Extended regex (-E): match 404 or 500
```

> **Shortcut:** On large codebases, modern alternatives like `rg` (ripgrep) work like `grep -rn` while automatically skipping `.git` and `node_modules`.

---

## Finding Files with `find`

While `grep` searches **inside** files, `find` searches for **files and directories themselves**.

```bash
find . -name "*.log"               # Find .log files under current directory
find /etc -iname "*nginx*"         # Case-insensitive name search
find . -type d -name "dist"        # Find directories (-type d) named dist
find /var/log -type f -size +100M  # Find files larger than 100 MB
find . -mtime -1                   # Modified in the last 24 hours
```

Run an action on every match:

```bash
find . -name "*.tmp" -delete       # Delete matching files (test without -delete first!)
```

---

## The 80/20 Text Manipulation Toolkit

Combine these with `|` to slice and summarize almost any log or CSV:

| Command | What it does | Example |
| ------- | ------------ | ------- |
| `wc -l` | Count lines | `cat users.csv \| wc -l` |
| `sort` | Sort lines alphabetically / numerically (`-n`), reverse (`-r`) | `sort -nr` |
| `uniq -c` | Collapse adjacent duplicates and count them (sort first!) | `sort \| uniq -c \| sort -nr` |
| `cut` | Extract columns by delimiter (`-d`) and field (`-f`) | `cut -d',' -f1,3 data.csv` |
| `awk` | Extract whitespace-delimited columns (`$1`, `$2`, `$NF` = last) | `awk '{print $1, $NF}'` |
| `sed` | Find-and-replace text in a stream | `sed 's/foo/bar/g'` |

### Real-World Example: Top 5 IPs hitting your server

```bash
awk '{print $1}' access.log | sort | uniq -c | sort -nr | head -n 5
```

1. `awk '{print $1}'` grabs the IP column.
2. `sort` groups identical IPs together.
3. `uniq -c` counts each IP.
4. `sort -nr` sorts highest count first.
5. `head -n 5` shows the top 5.

---

[← 2. Permissions & Users](./02-permissions-and-users.md) · [Home](./README.md) · [4. Processes & Services →](./04-processes-and-services.md)
