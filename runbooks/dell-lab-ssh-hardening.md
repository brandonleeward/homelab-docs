# dell-lab SSH Key Hardening

**Date:** 2026-12-27  
**Host:** `dell-lab` (Dell XPS 13 9360, Ubuntu Server LTS)

## Steps Applied
1. Generated a passphrase-protected `ed25519` keypair on Mac mini and stored the passphrase in macOS Keychain (`ssh-add --apple-use-keychain ~/.ssh/id_ed25519`).
2. Copied the public key to `dell-lab` via `ssh-copy-id -i ~/.ssh/id_ed25519.pub thewarden@<dell-ip>`.
3. Created `/etc/ssh/sshd_config.d/99-hardening.conf`:
   ```ini
   PasswordAuthentication no
   KbdInteractiveAuthentication no
   PermitRootLogin no
   PubkeyAuthentication yes
   ```
4. Updated `/etc/ssh/sshd_config.d/50-cloud-init.conf` from `PasswordAuthentication yes` to `no` so it does not override `99-hardening.conf` (OpenSSH honors the first matching value it reads).
5. Validated and reloaded SSH:
   ```bash
   sudo sshd -t && sudo systemctl reload ssh
   ```

## Verification
- Confirmed effective settings via `sudo sshd -T | grep -E '^(passwordauthentication|kbdinteractiveauthentication|permitrootlogin|pubkeyauthentication) '`.
- Confirmed password-only auth fails with `Permission denied (publickey)` using `ssh -o PubkeyAuthentication=no thewarden@<dell-ip>`.
- Confirmed key-based login succeeds cleanly from a separate session.
