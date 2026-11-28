# Zellij Quickref

Use with: `qref zellij`

Zellij is a terminal multiplexer (like tmux) with a friendly self-discoverable UI.

## Mode Switching

Zellij uses modes. To switch to a mode, use the following `Ctrl` shortcuts:

| Key | Mode / Action |
|---|---|
| `Ctrl + g` | Lock / Unlock (disables all other Zellij keybinds) |
| `Ctrl + p` | **Pane Mode** (manage panes) |
| `Ctrl + t` | **Tab Mode** (manage tabs) |
| `Ctrl + n` | **Resize Mode** (resize panes) |
| `Ctrl + h` | **Move Mode** (reposition panes) |
| `Ctrl + s` | **Scroll Mode** (search and scroll buffer) |
| `Ctrl + o` | **Session Mode** (detach, quit, manage sessions) |
| `Ctrl + q` | **Quit** Zellij immediately |
| `Esc` / `Enter` | Return to Normal Mode |

---

## Pane Mode (`Ctrl + p`)

First press `Ctrl + p`, then:

| Key | Action |
|---|---|
| `n` | Create new pane |
| `d` | Create new pane split down (horizontally) |
| `r` | Create new pane split right (vertically) |
| `s` | Create new pane split stacked |
| `x` | Close current pane |
| `f` | Toggle fullscreen for active pane |
| `w` | Toggle floating panes |
| `e` | Embed / float active pane |
| `h j k l` | Move focus (Left, Down, Up, Right) |
| `p` | Switch focus between panes |
| `z` | Toggle pane frames (hide/show borders) |
| `i` | Pin/unpin active pane |
| `c` | Rename active pane |

---

## Tab Mode (`Ctrl + t`)

First press `Ctrl + t`, then:

| Key | Action |
|---|---|
| `n` | Create new tab |
| `x` | Close current tab |
| `r` | Rename current tab |
| `h j k l` | Move between tabs (h/k = Prev, j/l = Next) |
| `1` to `9` | Go directly to tab 1-9 |
| `s` | Toggle active sync tab (type in all panes at once) |
| `[` | Break pane out to the left |
| `]` | Break pane out to the right |
| `b` | Break pane out into a new tab |
| `Tab` | Toggle between last active tab |

---

## Resize Mode (`Ctrl + n`)

First press `Ctrl + n`, then:

| Key | Action |
|---|---|
| `h j k l` | Increase size (Left, Down, Up, Right) |
| `H J K L` | Decrease size (Left, Down, Up, Right) |
| `+` / `=` | Increase overall size |
| `-` | Decrease overall size |

---

## Move Mode (`Ctrl + h`)

First press `Ctrl + h`, then:

| Key | Action |
|---|---|
| `h j k l` | Move pane position (Left, Down, Up, Right) |
| `n` | Move pane forward |
| `p` | Move pane backward |

---

## Scroll Mode (`Ctrl + s`)

First press `Ctrl + s`, then:

| Key | Action |
|---|---|
| `j` / `Down` | Scroll down |
| `k` / `Up` | Scroll up |
| `Ctrl + f` | Page down |
| `Ctrl + b` | Page up |
| `d` | Half page down |
| `u` | Half page up |
| `s` | Search text in scrollback history |
| `c` | Case-insensitive search toggle |
| `w` | Wrap search results toggle |
| `e` | Edit scrollback buffer in Neovim |

---

## Navigation & Quick Moves (Any Mode)

| Key | Action |
|---|---|
| `Alt + h j k l` | Move focus left/down/up/right |
| `Alt + [` / `Alt + ]` | Move focus to previous/next pane |
| `Alt + n` | Move focus to next pane |
| `Alt + i` | Move focus to previous pane |
| `Alt + +` / `Alt + -` | Adjust size |

---

## Session Mode (`Ctrl + o`)

First press `Ctrl + o`, then:

| Key | Action |
|---|---|
| `d` | Detach from session (leaves Zellij running in background) |
| `w` | Session manager (list and switch sessions) |
