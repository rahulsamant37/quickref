# Zsh Quickref

Use with: `qref zsh`

This page documents your customized interactive Zsh environment, shortcuts, aliases, and built-in functions.

---

## Navigation & Directory Operations

| Command / Alias | Action |
|---|---|
| `z <dir>` | Smart directory jumping using `zoxide` (replaces `cd`) |
| `..` | Go up one directory |
| `...` | Go up two directories |
| `....` | Go up three directories |
| `h` | Go to home directory (`cd ~`) |
| `mkcd <dir>` | Create directory and enter it (`mkdir -p dir && cd dir`) |

---

## Enhanced Command Aliases (Modern CLI Tools)

| Command / Alias | Replacement | Description |
|---|---|---|
| `ls` | `eza --icons --group-directories-first` | Modern file list with icons |
| `ll` | `eza -la --icons --group-directories-first` | Long format list with hidden files and icons |
| `tree` | `eza --tree --icons` | Directory tree layout with icons |
| `cat` | `bat --paging=never` | Syntax-highlighted view without paging |
| `help` | `bat --plain --language=help` | Pretty-printed command line help pages |
| `preview` | `fzf --preview "bat --color=always ... {}"` | Fuzzy file finder with syntax-highlighted preview |
| `b` | `btop` | Beautiful system monitor (replaces top/htop) |
| `c` | `clear` | Clear screen |
| `q` | `exit` | Quit shell session |
| `zj` | `zellij` | Start terminal multiplexer |

---

## Interactive Command Line Shortcuts

| Key | Action |
|---|---|
| `Up Arrow` / `Down Arrow` | Search history matching the typed prefix |
| `Ctrl + R` | Search command history interactively with fuzzy finder (`fzf`) |
| `Alt + B` / `Alt + F` | Move backward / forward by one word |
| `Ctrl + Left` / `Ctrl + Right` | Move backward / forward by one word |
| `Ctrl + W` | Delete previous word |
| `Ctrl + U` | Delete from cursor to start of line |
| `Ctrl + K` | Delete from cursor to end of line |
| `Ctrl + Y` | Paste deleted text (yank) |
| `Ctrl + A` / `Ctrl + E` | Jump to start / end of line |
| `Ctrl + X Ctrl + E` | Open current line in Neovim for multi-line editing |

---

## Custom Zsh Functions & Utilities

### Competitive Companion Target Directory (`cct`)
Allows mapping the automated competitive programming problem listener destination folder dynamically.
- `cct` or `cct here`: Set the Competitive Companion target directory to the current path.
- `cct <path>`: Set target directory to specified path.
- `cct pick [root]`: Pick an existing directory interactively using `fzf`.
- `cct show` or `cct status`: Show current active/pinned directory.
- `cct clear`: Remove the pinned target directory and fall back to default listener folder.

### Other Helpers
- `please`: Rerun the previous terminal command with `sudo` prefix.
- `hgrep <pattern>`: Search through commands history with ripgrep (case-insensitive).
- `qn <title>`: Create a new quickref note.
- `ref <query>` / `qref <query>`: Find and open markdown notes in this repository.

---

## Git Aliases
- `gs`: Short alias for `git status`
