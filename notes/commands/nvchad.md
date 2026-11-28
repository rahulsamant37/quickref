# NvChad Quickref

Use with: `qref nvchad`

A modern Neovim setup built on **NvChad**, featuring fast UI (`base46`), plugin ecosystem, and efficient workflows.

---

## Core Neovim & Navigation

| Key / Cmd           | Action                |
| ------------------- | --------------------- |
| `h j k l`           | Move cursor           |
| `w b e`             | Word motions          |
| `0 ^ $`             | Line navigation       |
| `gg G`              | Top / Bottom          |
| `i a o`             | Insert modes          |
| `dd yy p`           | Delete / Yank / Paste |
| `u` / `<C-r>`       | Undo / Redo           |
| `/text` `n` `N`     | Search                |
| `:w` / `:q` / `:wq` | Save / Quit           |
| `:q!`               | Force quit            |
| `<leader>/`         | Toggle comment        |
| `<leader>fm`        | Format file           |
| `<leader>qq`        | Diagnostics list      |

---

## NvChad Core Mappings

### General

| Key          | Action                 |
| ------------ | ---------------------- |
| `<leader>w`  | Save file              |
| `<leader>q`  | Quit                   |
| `<leader>h`  | Clear search highlight |
| `<leader>rn` | Rename symbol          |
| `<leader>ca` | Code actions           |

---

## File Explorer (NvimTree)

| Key         | Action               |
| ----------- | -------------------- |
| `<C-n>`     | Toggle file explorer |
| `<leader>e` | Focus explorer       |
| `a`         | Create file / folder |
| `d`         | Delete               |
| `r`         | Rename               |
| `c`         | Copy                 |
| `x`         | Cut                  |
| `p`         | Paste                |
| `Enter`     | Open file            |
| `Ctrl + ]`  | Change root          |
| `-`         | Go up directory      |

**Create folder:** `a` → `folder/`
**Create file:** `a` → `file.cpp`

---

## Buffers (Tabs)

| Key          | Action          |
| ------------ | --------------- |
| `<tab>`      | Next buffer     |
| `<S-tab>`    | Previous buffer |
| `<leader>bx` | Close buffer    |
| `<leader>be` | New buffer      |
| `<leader>bo` | Close others    |

---

## Window Management

| Key           | Action               |
| ------------- | -------------------- |
| `<leader>v`   | Vertical split       |
| `<leader>h`   | Horizontal split     |
| `<C-h/j/k/l>` | Move between windows |
| `<leader>sx`  | Close split          |

---

## Terminal

| Key          | Action              |
| ------------ | ------------------- |
| `<leader>ht` | Horizontal terminal |
| `<leader>vt` | Vertical terminal   |
| `Alt + i`    | Floating terminal   |
| `Alt + h`    | Toggle horizontal   |
| `Alt + v`    | Toggle vertical     |
| `<C-x>`      | Exit terminal mode  |

---

## Telescope (Search)

| Key          | Action           |
| ------------ | ---------------- |
| `<leader>ff` | Find files       |
| `<leader>fa` | Find all files   |
| `<leader>fw` | Live grep        |
| `<leader>fb` | Buffers          |
| `<leader>fh` | Help             |
| `<leader>fo` | Old files        |
| `<leader>fz` | Search in buffer |

---

## LSP (Language Server)

| Key          | Action                 |
| ------------ | ---------------------- |
| `gd`         | Go to definition       |
| `gD`         | Declaration            |
| `gi`         | Implementation         |
| `gr`         | References             |
| `K`          | Hover docs             |
| `<leader>rn` | Rename                 |
| `<leader>ca` | Code actions           |
| `[d` / `]d`  | Prev / Next diagnostic |

---

## UI & Themes

| Key          | Action             |
| ------------ | ------------------ |
| `<leader>Th` | Theme picker       |
| `<leader>ch` | Cheatsheet         |
| `<leader>ui` | Toggle UI elements |

---

## Useful Commands

| Command           | Action          |
| ----------------- | --------------- |
| `:NvimTreeToggle` | Toggle explorer |
| `:Telescope`      | Open Telescope  |
| `:Lazy`           | Plugin manager  |
| `:Mason`          | LSP installer   |
| `:checkhealth`    | Debug issues    |

---

## Discover Keybindings

| Command               | Action            |
| --------------------- | ----------------- |
| `<leader>wK`          | Show all mappings |
| `<leader>wk`          | Query mappings    |
| `:Telescope keymaps`  | Search keymaps    |
| `:Telescope commands` | Search commands   |
| `:verbose map <key>`  | Debug keybinding  |

---

## Workflow Tips

* File operations → **NvimTree (`Ctrl+n`)**
* Search → **Telescope**
* Code navigation → **LSP**
* Terminal → **Alt+i**
* Themes → `<leader>Th`

