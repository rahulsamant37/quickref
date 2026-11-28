# Neovim Competitive Programming Cheatsheet

Quick reference for the Neovim Competitive Programming (`custom.cp`) workflows.

## Keybinds (C/C++ Buffers)

| Binding | Command | Action |
| --- | --- | --- |
| `<F5>`, `<leader>cr` | `:CPRun` | **Compile & Run**. Automatically pipes `input1.txt` and saves to `output.txt`. |
| `<F9>`, `<leader>cc` | `:CPCompile` | **Compile Only**. Useful to check for syntax errors. |
| `<F6>`, `<leader>ci` | N/A | **Custom Input**. Prompt for an inline string or file path to run the binary. |
| `<F7>`, `<leader>r` | `:CPRunInteractive` | **Interactive Run**. Compiles without `-DLOCAL` and drops into an interactive split terminal. |
| `<leader>t`, `<leader>ct` | `:CPTest` | **Test Files**. Creates/opens `input1.txt` and `output1.txt` in horizontal splits. |
| `<leader>cd` | `:CPDiff` | **Diff Output**. Compares your `output.txt` with `output1.txt` side-by-side. |
| `<leader>x` | `:CPClear` | **Clear Artifacts**. Deletes binaries, `input*.txt`, `output*.txt`, and `expected*.txt`. |
| `<leader>cn` | `:CPNew` | **New File**. Prompts for filename, creates it, and drops in a snippet trigger. |
| `<leader>cs` | `:CPStress` | **Stress Test**. See below. |
| `<leader>cm` | `:CPCycleMode` | **Cycle Mode**. Toggles between `fast` -> `debug` -> `submit`. |
| `<leader>cM` | `:CPMode` | **Mode Menu**. Prompts UI picker for compile mode. |

## Stress Testing

Compare a fast solution against a brute force solution.

You must have:
1. `solution.cpp` (current file, fast but wrong)
2. `brute.cpp` (slow but correct)
3. `gen.cpp` (generates random tests to stdout)

**Command:**
```vim
:CPStress gen.cpp brute.cpp 1000
```
- Stops on the first mismatch.
- Failing test case is saved in `input.txt`.

## Snippets

Snippets are loaded via `LuaSnip` (trigger in insert mode -> `<Tab>` or `<C-s>`).
- `cpbasic`: Standard `#include <bits/stdc++.h>` boilerplate.
- `cpa`: Minimal snippet.
- `cpfull` / `cpext`: Extended boilerplates with macros/RNG.

## Compile Modes

- **Fast** (`fast`): Default. Balanced compilation speed vs performance. Includes `-DLOCAL` and standard warnings.
- **Debug** (`debug`): Includes `-fsanitize=address,undefined` and `-g`. Excellent for catching segfaults or out-of-bounds array accesses.
- **Submit** (`submit`): Standard `-O3` compilation to simulate judging server performance.

*Note: You can view/edit these mode flags directly in `~/.config/nvim/lua/custom/cp/config.lua`.*
