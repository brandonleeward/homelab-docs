# Runbook: Minimal Dotfiles Baseline (`dell-lab`)

- **Date:** 2026-12-29
- **Host:** `dell-lab` (Ubuntu Server 26.04 LTS)
- **Repo:** `~/dotfiles` (local Git repo, `main` branch)

## What's Tracked
- `.bashrc` — copied from Ubuntu's default `~/.bashrc`
- `.tmux.conf` — mouse support, 1-based window/pane indexing, 10k scrollback
- `.vimrc` — line numbers, 2-space soft tabs (`expandtab`), smart case search, syntax highlighting

## Restore / Link Steps
```bash
ln -sf ~/dotfiles/.bashrc ~/.bashrc
ln -sf ~/dotfiles/.tmux.conf ~/.tmux.conf
ln -sf ~/dotfiles/.vimrc ~/.vimrc

