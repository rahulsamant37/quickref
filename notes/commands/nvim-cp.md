# Neovim Competitive Programming Cheatsheet

Use with: `qref nvim-cp`

Quick reference for the Neovim Competitive Programming (`custom.cp`) workflow.
Config lives in `~/.config/nvim/lua/custom/cp/` (edit the plugin with `<leader>cp`).

---

## Run & Test (C/C++ Buffers)

| Binding | Command | Action |
| --- | --- | --- |
| `<F5>`, `<leader>cr` | `:CPRun [n\|file]` | **Compile & Run** the lowest-numbered test (`input1.txt`) → `output.txt`. `:CPRun 2` uses `input2.txt`; `:CPRun my.txt` uses any file. |
| `<F8>`, `<leader>ta` | `:CPRunAll` / `:CPTestAll` | **Run & Compare ALL tests**. Compiles once, runs every `inputN.txt`, checks against `outputN.txt`, shows a results popup. |
| `<F9>`, `<leader>cc` | `:CPCompile` | **Compile Only**. Check for errors. |
| `<F6>`, `<leader>ci` | — | **Custom Input**. Prompt accepts a test number (`2` → `input2.txt`), a file path, or raw inline input. |
| `<F7>`, `<leader>r` | `:CPRunInteractive` | **Interactive Run** in a split terminal (does not read `input1.txt`). |
| `<leader>t`, `<leader>ct` | `:CPTest [n]` | **Test Files**. Opens `input1.txt` + `output1.txt` (or `inputN`/`outputN` with `:CPTest 3`). |
| — | `:CPDiff [n]` | **Diff** `output.txt` against `output1.txt` (or `outputN.txt`). |
| `<leader>x` | `:CPClear` | **Clear**. Deletes binary, `input*`/`output*`/`expected*` files and problem metadata (`.problem_url`, `.problem-url`, `.problem_data.json`). |
| `<leader>cn` | `:CPNew` | **New File** from a template snippet. |
| `<leader>cs` | `:CPStress` | **Stress Test** (see below). |
| `<leader>cm` / `<leader>cM` | `:CPCycleMode` / `:CPMode <m>` | Cycle / pick compile mode (`fast` → `debug` → `submit`). |

> ⚠️ `<leader>cd` is mapped twice in `cp.lua`; the later **Debug Print** macro wins in C/C++ buffers. Use **`:CPDiff`** to diff output.

### `<F8>` Results Popup

```
  Test Results: a-watermelon.cpp  [Fast]
  ────────────────────────────────────────
  Summary: 2/3 Passed (66%)  •  Total Time: 12 ms

  ✔ Test #1 (input1.txt) ........ PASSED (4 ms)
  ✘ Test #2 (input2.txt) ........ FAILED (Wrong Answer) (4 ms)
      --- Expected ---
      --- Actual Got ---
  ✔ Test #3 (input3.txt) ........ PASSED (4 ms)
```

- Verdicts: `PASSED`, `FAILED (Wrong Answer)`, `TLE (> 5000 ms)`, `RTE (Exit N)` (shows stderr), `RAN (No expected output)`.
- Comparison ignores trailing whitespace and trailing blank lines.
- Shows up to 10 lines of expected/actual for failures.
- Close with **`<Enter>`, `<Esc>`, `q`, `<Space>` or `<BS>`** (one press).
- Falls back to `input.txt` vs `output1.txt`/`expected.txt` if no numbered tests exist.
- Afterwards `input.txt` is restored to the primary test.

---

## Competitive Companion & Auto-Submit

Neovim runs a listener on port **`27121`** automatically (stopped on exit).

| Binding | Command | Action |
| --- | --- | --- |
| — | `:CPCompanionStart [port]` | Start the listener (default `27121`). |
| — | `:CPCompanionStop` | Stop the listener. |
| — | `:CPCompanionStatus` | Show whether it is running and on which port. |
| `<leader>cb` | `:CPSubmit` | **Submit** via the CPH Submit browser extension. |
| `<leader>ca` | — | Copy whole file to system clipboard (`:%y+`). Works in any buffer. |

**Receive a problem:** click the Competitive Companion button in the browser →
Neovim creates `<letter>-<name>.cpp` (e.g. `a-watermelon.cpp`) in the cwd, writes `inputN.txt` / `outputN.txt`, saves the URL, opens the file, puts the cursor on the solution line in insert mode.

- If `~/.cp/listener.py` (port `10042`, `CC_LISTENER_PORT`) is running and targets the same directory, it writes the files and Neovim only opens them.
- A buffer with unsaved changes is never overwritten — save (`:w`) or discard (`:e!`) and fetch again.

**Submit (`<leader>cb`):** saves the file, copies it to clipboard, then finds the problem URL in this order:
1. `b:cp_problem_url` (set when the problem was received)
2. A URL in the first 35 lines of the file
3. `.problem_url` in the file's directory
4. Prompt (answer is saved to `.problem_url`)

If the extension does not pick up the solution within ~7 s you get an error: restart Neovim and reload the CPH Submit extension.

---

## Fast Editing Macros (Normal Mode, C/C++)

| Key | Inserts / Does |
| --- | --- |
| `<leader>fl` | `for (int i = 0; i < n; i++) { }` below, cursor inside |
| `<leader>fL` | `for (int i = 1; i <= n; i++) { }` |
| `<leader>cv` | `vector<int> a(n);` + read loop |
| `<leader>cd` | `db(word);` debug print of word under cursor |
| `<leader>cw` | On `a` in `a, b` → `swap(a, b);` |
| `<leader>cS` | `sort(a.begin(), a.end());` |
| `<leader>cR` | `reverse(a.begin(), a.end());` |
| `<leader>cD` | Wrap current line in `#ifdef LOCAL` … `#endif` |
| `<leader>cT` | Chrono timing block around current line (prints `Time: X ms` to stderr) |
| `<leader>rn` | Rename word under cursor: `*Ncgn`, then `.` to repeat on next match |

### Preset Registers (Macros)

| Macro | Action |
| --- | --- |
| `@d` | Duplicate line, comment the old one, cursor on the copy (try a new formula, keep the old). |
| `@t` | Duplicate the current paragraph (copy a test case in an input file). |

Record your own: `qa` … `q`, replay with `@a`, repeat with `10@a`, last macro again with `@@`.

---

## Snippets

Trigger in insert mode → `<Tab>` or `<C-s>` (expand / jump).
C++ snippets are now split into `lua/snippets/cpp/cp.lua` and `lua/snippets/cpp/dev.lua`. The author/date header is removed from all templates.

**Templates**

| Trigger | Template |
| --- | --- |
| `cpfull` | Full template: typedefs, debug helpers, math, graphs, DSU, segment tree |
| `cpbasic` | Minimal template with `solve()` + test-case loop |
| `cpa` | `main()` only, no test loop |
| `cpinter` | Interactive problems (query/answer helpers, flushing) |
| `cpext` | Extended: math utils + DSU |
| `cpmin` | Bare-bones includes + `main` (was `basiccpp`) |
| `cppdev` | Plain `<iostream>` program for learning/testing (non-CP) |

**Small snippets**

| Trigger | Expands to |
| --- | --- |
| `fastio` | `ios_base::sync_with_stdio(false); cin.tie(NULL);` |
| `for` | `for (int i = 0; i < n; i++) { }` (loop var mirrored) |
| `vi` | `vector<int> a(n);` |
| `vin` | `vector<int> a(n);` + read loop |
| `vvi` | `vector<vector<int>> adj(n, vector<int>(m));` |
| `dbg` | `cerr << "var: " << var << '\n';` |
| `yes` / `no` | `cout << "YES\n";` / `cout << "NO\n";` |
| `yano` | `cout << (cond ? "YES\n" : "NO\n");` |
| `all` | `all(a)` |
| `sort` | `sort(a.begin(), a.end());` |
| `bfs` | Full BFS over `adj` with `vis` array |

---

## Stress Testing

Compare a fast solution against a brute force one. Needs:
1. Current file (fast, maybe wrong)
2. `brute.cpp` (slow but correct)
3. `gen.cpp` (prints a random test to stdout)

```vim
:CPStress gen.cpp brute.cpp 1000
```
- Stops on the first mismatch; failing case is left in `input.txt`.

---

## Compile Modes

- **Fast** (`fast`): Default. `-DLOCAL` + standard warnings.
- **Debug** (`debug`): `-fsanitize=address,undefined -g`. Catches segfaults / out-of-bounds.
- **Submit** (`submit`): `-O3`, like the judge.

Flags live in `~/.config/nvim/lua/custom/cp/config.lua`.
clangd now runs with `--function-arg-placeholders=0` (completion inserts only the function name, no argument placeholders).

---

## Tips

- `<leader>t`, `<leader>r` now share prefixes with `<leader>ta`, `<leader>tm`, `<leader>rn`, so Neovim waits for `timeoutlen` before running them. Press quickly or use the `<F*>` keys.
- `:CPRun 3` + `:CPDiff 3` = debug one specific failing test after `<F8>`.
