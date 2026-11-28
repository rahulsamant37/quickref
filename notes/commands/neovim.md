# Neovim Quickref

Use with: `qref neovim`

This is a single integrated Neovim environment combining your **Kickstart** defaults with **NvChad** UI, theming (`base46`), and custom configurations for **Competitive Programming** and **Rust**.

---

## Core Neovim & Navigation

| Key / Cmd | Action |
|---|---|
| `h j k l` | Move cursor |
| `w b e` | Word motions (forward, backward, end of word) |
| `0 ^ $` | Start of line, first non-blank, end of line |
| `gg G` | Top and bottom of file |
| `i a o` | Insert mode (before, after, new line below) |
| `dd yy p` | Cut (delete), copy (yank), paste |
| `u` / `Ctrl + R` | Undo / Redo |
| `/text` `n` `N` | Search forward, next match, previous match |
| `:w` / `:q` / `:wq` | Save, Quit, Save & Quit |
| `:q!` | Force quit without saving |
| `<C-_>` / `<C-/>` | Toggle comment (Kickstart) |
| `<leader>/` | Toggle comment (NvChad style) |
| `<leader>fm` | Format current buffer (Conform) |
| `<leader>qq` | Open diagnostic [Q]uickfix list |

---

## NvChad Integrated Mappings

### Buffer Tabs (`tabufline`)
| Key | Action |
|---|---|
| `<tab>` | Go to next buffer tab |
| `<S-tab>` | Go to previous buffer tab |
| `<leader>be` | Open a new empty buffer tab (Kickstart) |
| `<leader>bx` | Close current buffer tab |

### NvimTree File Explorer
| Key | Action |
|---|---|
| `<C-n>` | Toggle NvimTree file explorer |
| `<leader>e` | Focus NvimTree explorer |
| `<leader>-` | Toggle NvimTree file explorer (mapped to leader minus) |

### Terminal Management
| Key | Action |
|---|---|
| `<leader>ht` | New horizontal terminal |
| `<leader>vt` | New vertical terminal |
| `Alt + h` | Toggle horizontal terminal |
| `Alt + v` | Toggle vertical terminal |
| `Alt + i` | Toggle floating terminal |
| `<C-x>` | Escape terminal insert mode |

### UI & Themes
| Key | Action |
|---|---|
| `<leader>Th` | NvChad theme picker popup (capital T) |
| `<leader>ch` | NvChad cheatsheet picker |

---

## Telescope Mappings

| Key | Action |
|---|---|
| `<leader>ff` | [F]ind [F]iles |
| `<leader>fa` | [F]ind [A]ll files (including hidden/ignored) |
| `<leader>fw` | Find text with live grep |
| `<leader>fb` | [F]ind [B]uffers |
| `<leader>fh` | [F]ind [H]elp |
| `<leader>fo` | [F]ind [O]ld files |
| `<leader>fz` | Find in current buffer fuzzy |
| `<leader>cm` | Show Git commits |
| `<leader>gt` | Show Git status |

---

## Competitive Programming (CP) Keybinds
Active on C/C++ files. Autosets template and creates `input1.txt` / `output1.txt` upon file creation.

| Key / Command | Action |
|---|---|
| `<F5>` / `<leader>cr` | Compile and run (executes `:CPRun` or `:R`) |
| `<F9>` / `<leader>cc` | Compile check only (`:CPCompile` or `:RCompile`) |
| `<F6>` / `<leader>ci` | Run with custom input (`input1.txt`) |
| `<F7>` / `<leader>r` | Run interactively (prompts for input) |
| `<leader>t` | Create/open test files |
| `<leader>cd` | Compare output with expected |
| `<leader>x` | Delete CP generated artifacts (`input*`, `output*`, `expected*`, binaries) |
| `<leader>cs` | Trigger CP stress test |
| `<leader>cn` | Create new CP file from template |
| `<leader>cm` | Cycle compile mode (`fast` -> `debug` -> `submit`) |
| `<leader>cM` | Pick compile mode via UI popup |
| `:CPMode <mode>` | Directly set compile mode (`fast`, `debug`, `submit`) |

---

## Rust Keybinds
Active on Rust files.

| Key | Action |
|---|---|
| `<F5>` / `<leader>cr` | Compile and run (automatically uses `cargo run`) |
| `<F9>` / `<leader>cc` | Cargo check |
| `<leader>cv` | Crates: Show versions popup (in `Cargo.toml`) |
| `<leader>cf` | Crates: Show features popup (in `Cargo.toml`) |
| `<leader>cd` | Crates: Show dependencies popup (in `Cargo.toml`) |
| `<leader>cu` | Crates: Update selected/current crate |
| `<leader>ca` | Crates: Update all crates |
| `<leader>cU` | Crates: Upgrade selected/current crate |
| `<leader>cA` | Crates: Upgrade all crates |

---

## Quickref Mappings
Directly access and manage this quickref knowledge base.

| Key | Action |
|---|---|
| `<leader>sq` | Search/find files in quickref repository |
| `<leader>sQ` | Grep/search text in quickref repository |
| `<leader>qo` | Open the quickref README index file |
| `<leader>qn` | Create a new quickref note (prompts for title) |

---

## Discovering Commands & Keybinds

| Command | Action |
|---|---|
| `:Telescope keymaps` | List and search all active keymaps interactively |
| `:Telescope commands` | List and search all user-defined commands |
| `:verbose nmap <keys>` | Show where a keybinding was defined |
| `<leader>wK` | WhichKey list all keymaps |
| `<leader>wk` | WhichKey query lookup |