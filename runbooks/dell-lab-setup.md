# dell-lab Initial Headless Setup

**Date:** 2026-12-27  
**Host:** Dell XPS 13 9360 — Ubuntu Server LTS (CLI-only)

## Network
- Connected to TP-Link Deco mesh Wi-Fi via Netplan (`/etc/netplan/01-wifi.yaml`).
- Static LAN IP assigned via Deco **Address Reservation** (bound to Wi-Fi MAC).
- SSH access verified from Mac over LAN.

## Power & Headless Lid-Close
Updated `/etc/systemd/logind.conf` (uncommented and set to `ignore`):
```ini
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
HandleLidSwitchDocked=ignore
```
Applied with:
```bash
sudo systemctl restart systemd-logind
```

## Thermals & Placement
- Positioned upright off the floor against a wall with exhaust vents clear.
- Installed `lm-sensors` (`sudo apt update && sudo apt install -y lm-sensors`).
- Baseline idle check (`sensors`): hottest reading `PCI adapter` at **+38°C**.
