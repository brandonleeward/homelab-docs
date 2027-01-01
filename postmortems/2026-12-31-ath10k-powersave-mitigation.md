# Postmortem: `ath10k_pci` Wi-Fi Power-Save Crash Mitigation (`dell-lab`)

- **Date:** 2026-12-31
- **Host:** `dell-lab` (`192.168.68.107`, Ubuntu 26.04 LTS / `resolute`)
- **Interface:** `wlp58s0` (Qualcomm `ath10k_pci`)
- **Impact:** SSH connection hung after `Authenticator provider $SSH_SK_PROVIDER did not resolve; disabling`; local console showed repeating `ath10k` firmware errors.

## Root Cause
`wlp58s0` had Wi-Fi power saving enabled (`Power save: on`) by default. On idle headless laptop servers using `ath10k_pci`, entering and waking from low-power sleep states frequently triggers firmware crashes.

## Recovery
Reloaded the kernel module directly from the local console (no reboot required) and confirmed IPv4 lease recovery:
```bash
sudo modprobe -r ath10k_pci && sudo modprobe ath10k_pci
ip -4 addr
```
- Confirmed `wlp58s0` regained `192.168.68.107` and SSH from Mac reconnected cleanly.

## Permanent Mitigation
1. Identified interface and installed `iw`:
```bash
ip -br link
sudo apt install -y iw
```
2. Verified current state (`Power save: on`) and disabled power save live:
```bash
iw dev wlp58s0 get power_save
sudo iw dev wlp58s0 set power_save off
```
3. Persisted the setting across reboots with a `systemd` oneshot unit using the exact binary path (`which iw` -> `/usr/sbin/iw`):
```bash
sudo tee /etc/systemd/system/wifi-powersave-off.service > /dev/null <<'EOF'
[Unit]
Description=Disable Wi-Fi power save on wlp58s0 (ath10k_pci stability)
Wants=network-online.target
After=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/sbin/iw dev wlp58s0 set power_save off

[Install]
WantedBy=multi-user.target
EOF
```
4. Validated, enabled, and executed immediately:
```bash
sudo systemd-analyze verify /etc/systemd/system/wifi-powersave-off.service
sudo systemctl enable --now wifi-powersave-off.service
```

## Verification
```bash
systemctl status wifi-powersave-off.service --no-pager
iw dev wlp58s0 get power_save
```
- `wifi-powersave-off.service` reports `enabled` and `code=exited, status=0/SUCCESS`.
- `wlp58s0` reports `Power save: off`.
