# Kitty Terminal Quickref

Use with: `qref kitty`

Config: `~/.config/kitty/kitty.conf` (stowed from `~/dotfiles/kitty`). `kitty_mod` = `ctrl+shift`.

---

## Keybindings

| Key | Action |
|---|---|
| `Shift + Insert` | Paste from the **system clipboard** (what `Ctrl+Shift+C` copied), not the primary selection |
| `Ctrl + Shift + Enter` | New tab with a fresh login zsh (`zsh -il`) in the current directory |
| `Ctrl + Shift + T` | New tab in the current directory |
| `Ctrl + Shift + C` / `V` | Copy / paste clipboard |

---

## Dark / Light Appearance

The whole desktop (GTK, Qt icons, fuzzel, kitty) switches with one script:

```bash
macos-appearance toggle   # switch dark <-> light
macos-appearance dark     # force dark
macos-appearance light    # force light
macos-appearance get      # print current mode
```

How kitty follows it:

| File | Purpose |
|---|---|
| `kitty.conf` | Tokyo Night (dark) colours, then `include current-theme.conf` at the end |
| `themes/dark.conf` | Empty override: keeps the Tokyo Night colours from `kitty.conf` |
| `themes/light.conf` | Tokyo Night Day colours |
| `current-theme.conf` | Symlink to `themes/dark.conf` or `themes/light.conf` (set by the script) |

The script re-links `current-theme.conf` and sends `SIGUSR1` to kitty, so every open window reloads its config instantly. Reload by hand with `pkill -USR1 -x kitty` or `Ctrl + Shift + F5`.

> Add per-mode colours to `themes/<mode>.conf`, not to the bottom of `kitty.conf`, or they will be overridden.
