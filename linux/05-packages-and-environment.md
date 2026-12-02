# 5. Packages, Environment & Shell Basics

How software gets installed on Linux, how your shell knows where programs live, and how commands report success or failure.

---

## Installing Software with a Package Manager

On Linux, you rarely download installers from websites — you use the distro's **package manager**.

### Ubuntu / Debian (`apt`)

```bash
sudo apt update                # Refresh the list of available packages (run first!)
sudo apt install curl git      # Install packages
sudo apt upgrade               # Upgrade installed packages
sudo apt remove curl           # Uninstall a package (keeps configs)
sudo apt purge curl            # Uninstall package + configs
apt search ripgrep             # Search for a package
```

### Other Common Distros (Quick Reference)

| Distro family | Package manager | Install command |
| ------------- | --------------- | --------------- |
| Ubuntu / Debian | `apt` | `sudo apt install <pkg>` |
| Fedora / RHEL / Rocky | `dnf` | `sudo dnf install <pkg>` |
| Arch Linux | `pacman` | `sudo pacman -S <pkg>` |
| Alpine (Docker containers) | `apk` | `apk add <pkg>` |

---

## Environment Variables & `PATH`

Environment variables are key-value pairs passed to processes for configuration (API keys, editor choice, binary search paths).

```bash
env                            # Print all environment variables
echo $HOME                     # Print a single variable (prefix with $)
echo $PATH                     # Directories searched when you type a command
which python3                  # Show the exact executable path that runs for 'python3'
```

### How `PATH` works

When you type `git`, the shell checks each colon-separated directory in `$PATH` from left to right and runs the first `git` executable it finds.

If you see `command not found`, either:
1. The tool isn't installed, or
2. Its folder isn't in `$PATH`.

### Setting Variables

```bash
PORT=8080 ./server             # Set only for this single command
export NODE_ENV=production     # Set for the current shell and all child processes
export PATH="$HOME/.local/bin:$PATH"   # Prepend a custom bin folder to PATH
```

---

## Persisting Settings (`.bashrc` / `.zshrc`)

`export` only lasts until you close the terminal. To keep aliases, `PATH` updates, and environment variables permanently, add them to your shell's startup file:

| Shell | Startup file | Apply changes immediately |
| ----- | ------------ | ------------------------- |
| `bash` | `~/.bashrc` | `source ~/.bashrc` |
| `zsh` | `~/.zshrc` | `source ~/.zshrc` |

### Handy Aliases

```bash
# Add to ~/.bashrc or ~/.zshrc
alias ll="ls -lah"
alias gs="git status"
```

---

## Exit Codes & Chaining Commands (`&&`, `||`, `;`)

Every Linux command finishes with an integer **exit code** stored in `$?`:

- `0` = **success**
- `1–255` = **failure** (non-zero)

```bash
ls /does-not-exist
echo $?                        # Prints non-zero (e.g., 2)
```

Use exit codes to chain commands safely:

| Operator | Meaning | Example |
| -------- | ------- | ------- |
| `&&` | Run second command **only if** first succeeds | `mkdir build && cd build` |
| `\|\|` | Run second command **only if** first fails | `ping -c1 host \|\| echo "Down"` |
| `;` | Run second command regardless of result | `date; ls` |

---

## Quick Archives (`.tar.gz` & `.zip`)

You'll constantly download source archives and backups on Linux:

```bash
tar -xzvf archive.tar.gz       # Extract a .tar.gz (-x extract, -z gzip, -v verbose, -f file)
tar -czvf backup.tar.gz dir/   # Create a .tar.gz (-c create)
unzip archive.zip              # Extract a .zip file
```

---

[← 4. Processes & Services](./04-processes-and-services.md) · [Home](./README.md) · [6. Networking & SSH →](./06-networking-and-ssh.md)
