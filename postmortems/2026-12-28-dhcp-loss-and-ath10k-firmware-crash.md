# Postmortem: SSH Timeout, DHCP Lease Loss & ath10k_pci Firmware Crash

- **Date:** 2026-12-28
- **Host:** `dell-lab` (Dell XPS 13 9360, Ubuntu Server 26.04 LTS)
- **Impact:** Loss of SSH connectivity (twice during maintenance)

## Incident 1: SSH Timeout After Wi-Fi SSID Change
- **Symptom:** `ssh` hung and timed out on port 22. `ping` failed (100% packet loss).
- **Diagnostics:**
  - `systemctl status ssh` was active; `ufw` was inactive.
  - `ip route` was empty; `ip -br a` showed Wi-Fi `UP` with only an IPv6 link-local (`fe80::/64`) address.
  - `networkctl status wlp*` showed `degraded` / `configured` with `DHCP lease lost`.
- **Root Cause:** Removing the trailing space in the TP-Link Deco SSID restarted the router broadcast. `dell-lab` dropped its DHCP lease and failed to re-acquire an IPv4 address.
- **Resolution:** `sudo netplan apply` forced `systemd-networkd` and `wpa_supplicant` to re-associate and pull a fresh DHCP lease.

## Incident 2: `Host is down` After Kernel Upgrade Reboot
- **Symptom:** After upgrading 68 packages (including kernel `7.0.0-48` → `7.0.0-56`) and running `sudo reboot`, SSH returned `Host is down`.
- **Root Cause:** Local console showed `ath10k_pci 0000:3a:00.0: firmware crashed!` (Qualcomm/Killer Wi-Fi driver firmware hung on boot).
- **Resolution:** Reloaded the kernel driver in place without rebooting:
  `sudo modprobe -r ath10k_pci && sudo modprobe ath10k_pci`

## Follow-Up / Lessons Learned
- Debug bottom-up: interface state (`ip -br a`) → routes (`ip route`) → service status (`networkctl status`).
- Keep `homelab-docs` on the workstation Mac + GitHub, never solely on the server.
- Future hardware improvement: consider a USB-to-Ethernet adapter to avoid Wi-Fi driver/DHCP drops.
