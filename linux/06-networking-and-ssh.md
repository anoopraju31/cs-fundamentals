# 6. Networking & SSH

Most Linux servers don't have a monitor or desktop GUI — you connect to them over the network with **SSH**, inspect listening ports, and test HTTP/DNS endpoints from the terminal.

---

## Inspecting Interfaces, Ports & DNS

```bash
ip addr                  # Show network interfaces and IP addresses (replaces old ifconfig)
ip route                 # Show routing table and default gateway

ss -tulpn                # Show all listening TCP/UDP ports + which process owns each
# -t TCP, -u UDP, -l listening, -p process/PID (use sudo to see all), -n numeric ports
```

### Testing Connectivity & HTTP

```bash
ping -c 4 1.1.1.1        # Send 4 ICMP packets to test basic reachability
dig example.com +short   # Look up DNS A record for a domain
curl -I https://example.com        # Fetch HTTP response headers only
curl -sS https://api.example.com   # Fetch body (-s silent, -S still show errors)
```

> **Quick debugging flow:** If a web app isn't reachable:
> 1. `ss -tulpn | grep 8080` — is the app actually listening on the expected IP/port (`0.0.0.0` vs `127.0.0.1`)?
> 2. `curl -I http://localhost:8080` — does it respond locally on the server?
> 3. If local works but remote fails, check your firewall (`sudo ufw status` or cloud security group).

---

## Connecting Remotely with `ssh`

**SSH (Secure Shell)** opens an encrypted terminal session on another machine (default **port 22**).

```bash
ssh alice@203.0.113.10             # Connect as alice
ssh -p 2222 alice@server.com       # Connect on a custom port
```

---

## Key-Based Authentication (Do This Instead of Passwords)

Password logins are slower and vulnerable to brute force. SSH keys are faster and far more secure.

```bash
# 1. Generate an Ed25519 key pair on your local machine
ssh-keygen -t ed25519 -C "you@example.com"
# Creates:
#   ~/.ssh/id_ed25519      (PRIVATE key — never share this!)
#   ~/.ssh/id_ed25519.pub  (PUBLIC key — safe to copy to servers)

# 2. Copy your public key to the remote server
ssh-copy-id alice@203.0.113.10
```

### Simplify Logins with `~/.ssh/config`

Instead of typing long IPs and usernames, add shortcuts to `~/.ssh/config` (with `chmod 600 ~/.ssh/config`):

```text
Host prod
    HostName 203.0.113.10
    User alice
    IdentityFile ~/.ssh/id_ed25519
```

Now you can simply run:

```bash
ssh prod
```

---

## Copying Files Between Machines (`scp` & `rsync`)

### `scp` (Quick single-file or folder copy)

```bash
scp app.tar.gz prod:/tmp/          # Upload local file to remote /tmp/
scp prod:/var/log/app.log ./       # Download remote file to current directory
scp -r dist/ prod:/var/www/app/    # Copy a directory recursively
```

### `rsync` (Better for large directories & repeated syncs)

`rsync` only transfers the **differences**, making deploys and backups much faster:

```bash
rsync -avz --progress dist/ prod:/var/www/app/
# -a archive (preserves permissions/timestamps), -v verbose, -z compress in transit
```

---

## Port Forwarding (SSH Tunnels)

Access a remote service (like a database bound only to `127.0.0.1` on the server) securely through SSH:

```bash
ssh -L 5432:localhost:5432 prod
# Connects your local port 5432 -> remote server's localhost:5432
```

---

[← 5. Packages & Environment](./05-packages-and-environment.md) · [Home](./README.md)
