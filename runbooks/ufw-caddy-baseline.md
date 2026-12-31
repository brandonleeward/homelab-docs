# Runbook: `ufw` Firewall & Caddy 2.11.9 Baseline (`dell-lab`)

- **Date:** 2026-12-31
- **Host:** `dell-lab` (`192.168.68.107`, Ubuntu 26.04 LTS / `resolute`)
- **Objective:** Lock down incoming traffic with `ufw` and deploy Caddy from the official APT repository as the LAN reverse proxy baseline.

## 1. Pre-Flight Socket Audit
```bash
ss -tlnp
```
- Confirmed `sshd` listening on `0.0.0.0:22` and `[::]:22`.
- Confirmed `systemd-resolved` DNS stub listener on `127.0.0.53%lo:53` and `127.0.0.54:53` *(note: will need to be accounted for before deploying Pi-hole or AdGuard Home on port `53`)*.
- Confirmed ports `80` and `443` were free.

## 2. Firewall Configuration (`ufw`)
Allowed SSH *before* enabling the firewall to prevent lockout, then opened standard web ports:
```bash
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
sudo ufw status verbose
```
- Default policy: `deny (incoming)`, `allow (outgoing)`.
- Open ports (IPv4 & IPv6): `22/tcp` (SSH), `80/tcp` (HTTP), `443/tcp` (HTTPS).

## 3. Install Caddy 2.11.9 (Official APT Repo)
`apt-cache policy caddy` showed Ubuntu `universe` offering older `2.6.2-14` (Oct 2022). Installed current `2.11.9` from Cloudsmith with GPG verification:
```bash
sudo apt install -y ca-certificates curl gpg
curl -1sLf '[https://dl.cloudsmith.io/public/caddy/stable/gpg.key](https://dl.cloudsmith.io/public/caddy/stable/gpg.key)' | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf '[https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt](https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt)' | sudo tee /etc/apt/sources.list.d/caddy-stable.list
sudo apt update
sudo apt install -y caddy
```
Verified service and listening socket:
```bash
systemctl status caddy --no-pager
sudo ss -tlnp
```
- Confirmed `caddy` service `active (running)` and `enabled` on boot.
- Confirmed `caddy` bound to `*:80`.

## 4. Config Backup, Update & Zero-Downtime Reload
Backed up the default config, swapped in a minimal `:80` verification handler, validated syntax, and reloaded cleanly:
```bash
sudo cp /etc/caddy/Caddyfile /etc/caddy/Caddyfile.bak
sudo tee /etc/caddy/Caddyfile > /dev/null <<'EOF'
:80 {
	respond "dell-lab reverse proxy is live" 200
}
EOF
sudo caddy validate --config /etc/caddy/Caddyfile
sudo systemctl reload caddy
```

## 5. Verification
From `dell-lab` (application layer) and from the Mac over LAN (full path through Wi-Fi + `ufw`):
```bash
# On dell-lab
curl -vI http://localhost

# On Mac
curl -I [http://192.168.68.107](http://192.168.68.107)
curl [http://192.168.68.107](http://192.168.68.107)
```
- Confirmed `HTTP/1.1 200 OK`, `Server: Caddy`, and response body `dell-lab reverse proxy is live`.
