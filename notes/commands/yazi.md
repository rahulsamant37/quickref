# Yazi Quickref

Use with: `qref yazi`

Yazi is a fast terminal file manager written in Rust, using GPU-accelerated terminal image previews.

> [!NOTE]
> In your configuration, arrow keys, PageUp/PageDown, and Home/End are **disabled** to enforce Vim motion key usage.

## Navigation & Movement

| Key | Action |
|---|---|
| `k` | Move up |
| `j` | Move down |
| `h` | Go to parent directory |
| `l` | Enter directory / Open file |
| `g g` | Jump to the top of list |
| `G` | Jump to the bottom of list |
| `Ctrl + u` | Scroll up half a page |
| `Ctrl + d` | Scroll down half a page |
| `Ctrl + b` | Scroll up a full page |
| `Ctrl + f` | Scroll down a full page |
| `~` | Toggle help / keybinds menu |

---

## File Operations

| Key | Action |
|---|---|
| `a` | Create new file or directory (append `/` for directory) |
| `r` | Rename file/directory |
| `d` | Cut selected items (yank to cut) |
| `y` | Copy selected items (yank to copy) |
| `p` | Paste copied/cut items |
| `P` | Paste link (symlink/hardlink) |
| `D` | Trash / Delete items permanently |
| `Space` | Select/deselect current item |
| `v` | Visual selection mode |
| `V` | Clear selection |
| `Ctrl + a` | Select all items |

---

## Tabs

| Key | Action |
|---|---|
| `t` | Create a new tab (pointing to current directory) |
| `Ctrl + w` | Close current tab |
| `[` | Switch to previous tab |
| `]` | Switch to next tab |
| `1` to `9` | Go directly to tab 1-9 |

---

## Finding & Searching

| Key | Action |
|---|---|
| `/` | Filter items in current directory (interactive search) |
| `f` | Find files using `fd` |
| `s` | Search text within files using `ripgrep` |
| `z` | Jump to a directory using `zoxide` fuzzy finder |

---

## Layout & Previews

| Key | Action |
|---|---|
| `Esc` | Cancel filter/search/selection |
| `.` | Toggle showing hidden files |
| `q` | Quit Yazi |
