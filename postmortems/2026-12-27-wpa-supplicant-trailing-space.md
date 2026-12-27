# Postmortem: wpa_supplicant Stuck in SCANNING Loop

**Date:** 2026-12-27  
**Host:** `dell-lab` (interface `wlp58s0`)

## Symptom
After installing Ubuntu Server, `wlp58s0` stayed stuck in `wpa_state=SCANNING` despite seeing the target network in `wpa_cli scan_results` with strong signal (`-29` / `-41` dBm) and a valid `/etc/netplan/01-wifi.yaml`.

## Investigation
1. Verified the loaded profile with `wpa_cli -i wlp58s0 list_networks` and `status` — network `0` was present, stuck in `SCANNING`.
2. Checked generated Netplan config with `sudo cat -A /run/netplan/wpa-wlp58s0.conf` — ruled out stray characters in the YAML file.
3. Forced connection attempts (`select_network 0`, locking to strongest BSSID, setting `key_mgmt=WPA-PSK` and `ieee80211w=0`) — still skipped.
4. Enabled debug logging (`sudo wpa_cli -i wlp58s0 log_level DEBUG`) and filtered logs:
   ```bash
   sudo journalctl -u netplan-wpa-wlp58s0 -n 200 --no-pager | grep -i skip
   ```

## Root Cause
`wpa_supplicant` logged **`SSID mismatch`** because the Deco mesh router was broadcasting an **invisible trailing space** at the end of the SSID string.

## Fix & Verification
1. Removed the trailing space from the SSID in the TP-Link Deco app.
2. Applied Netplan (`sudo netplan apply`) and reset `log_level INFO`.
3. Confirmed connection in Deco, verified LAN IP (`hostname -I`), reserved the IP in Deco, and confirmed SSH access from Mac.

## Takeaway
When a Wi-Fi client sees an AP but refuses to start a handshake, enable `wpa_cli log_level DEBUG` and check `journalctl` for `skip -` lines before rewriting Netplan files.
