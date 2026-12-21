**Red K1 0.1 is a preview.** The terminal and desktop apps share one K1 editor. The goal is to match what people see, type and save in [Rust Red at `705bf1bd`](https://github.com/codersauce/red/tree/705bf1bd203f49d99aeedd9468bad19a1ffa54bd). Each result below covers the named scenarios and revision.

[Port plan](https://github.com/fcoury/red-k1/blob/main/docs/port-plan.md) · [Current limits](https://github.com/fcoury/red-k1/blob/main/docs/compatibility.md) · [How to run the comparisons](https://github.com/fcoury/red-k1/blob/main/tests/parity/README.md)

## 20 December 2026

### Markdown in split windows

Two panes can show the same Markdown file differently. One can reveal the source while the other aligns a table or displays a formula. Clicking a rendered character takes you back to its position in the source.

- [Tables at `e14cdfd`](https://github.com/fcoury/red-k1/commit/e14cdfd7f2e3b0a7efcb16278d1b815d145f2063) matched Rust across 22 Markdown states and 13 narrow table screens, including caret positions.
- [Frontmatter and formulas](https://github.com/fcoury/red-k1/commit/88dc0cd7b8dd9d5477b9d360c11242a8a8223885) use the same per-pane controls. Tests check that changing the display leaves the file intact.
- [Block rendering at `c85c9c5`](https://github.com/fcoury/red-k1/commit/c85c9c5c96e13ea78a0ba6ca30a9afad050858a2) matched 17 full screens at different widths. These covered frontmatter, math, display toggles and sample Mermaid diagrams. Graphs with cycles or edges that skip a level show their source.

These [comparisons](https://github.com/fcoury/red-k1/blob/1ebf1f2c8ce085220aa10d526b011e72959112b2/tests/parity/evidence.json) ran on Apple Silicon. Image protocols, additional diagrams and some styling still need work.

### Why the first K1 check took 7.87 seconds

[Issue #5](https://github.com/fcoury/red-k1/issues/5) asked how much time K1 spent checking the source. The first run included native setup. In a separate fresh build, setup alone took **6.75 seconds**.

At [`8998cbe`](https://github.com/fcoury/red-k1/commit/8998cbeade2df6cef171ddf4974ef8eb19ac9689), the project had 41,121 lines of K1 and 3,636 lines of C and Objective-C, including tests, comments and blank lines. On an Apple M5 Max with K1 v2026.12.02, five uncached runs per command gave these median times **after setup**.

| Target | Full check | Check including test code, skipping runtime tests |
| --- | ---: | ---: |
| Terminal | 200 ms | 161 ms |
| Desktop | 190 ms | 183 ms |

**Keep embedded assets in the app.** Moving them into a submodule changed the median after a one-line edit from 140 ms to 136 ms across seven pairs. The ranges overlapped. More importantly, a cached check missed an invalid asset manifest. The [field log](https://github.com/fcoury/red-k1/blob/718ff2446749f8e19d5157b0b580239eededf99e/meta/k1_fieldlog) records the method, build times and repeat runs.

### What changed in the K1 code

| Issue | Decision | Example |
| --- | --- | --- |
| [#1 · Wishlist](https://github.com/fcoury/red-k1/issues/1) | Keep [concrete requests](https://github.com/fcoury/red-k1/blob/main/meta/k1_wishlist.md) for the language, standard library and third-party packages. | Track files read at compile time so editing a listed asset invalidates the cache. |
| [#2 · K1 features](https://github.com/fcoury/red-k1/issues/2) | Review compile-time values, generated code, expression macros and abilities at each milestone. | The [palette](https://github.com/fcoury/red-k1/blob/main/screen/palette.k1) computes all 256 sRGB channel values at compile time. |
| [#3 · Field log](https://github.com/fcoury/red-k1/issues/3) | Record wins, costs, differences from Rust, line counts and timings in the [field log](https://github.com/fcoury/red-k1/blob/main/meta/k1_fieldlog). | Separate the first build from unchanged runs and runs after an edit. |
| [#4 · Native code](https://github.com/fcoury/red-k1/issues/4) | [Call C directly from K1](https://github.com/fcoury/red-k1/blob/main/docs/architecture.md#where-k1-calls-native-code) when the types and lifetimes are clear. | K1 passes Lua strings with explicit lengths and closes the VM. C still handles callbacks, allocation and protected calls. |

### What matched Rust and where K1 differs

- **Editing.** At [`5637fac`](https://github.com/fcoury/red-k1/commit/5637facd5cebd49a8c0ae33ff353543358cfc217), 1,200 default per-key states matched Rust. Another 63 matched with `vim_register_prefix = false`. All 29 split-window grids matched, including cursor positions. A separate [panel comparison](https://github.com/fcoury/red-k1/blob/main/tests/parity/panels.py) matched all 16 NeoTree positions and preference snapshots.
- **Helix and plugins.** All 240 Helix scenarios matched across 5,556 key events. The [plugin comparison](https://github.com/fcoury/red-k1/blob/main/docs/testing.md#compare-plugin-runs) ran 39 bundled tests and compared scripted sessions for all 13 packages. The full plugin API remains open.
- **Vim registers.** K1 keeps register prefixes on by default. Typing `"ap` pastes from register `a`. The pinned Rust version appends a literal `p`. Set `vim_register_prefix = false` for [Rust behavior](https://github.com/codersauce/red/issues/533).
- **Guided tour.** [18 of 20 checkpoints matched](https://github.com/fcoury/red-k1/blob/main/tests/parity/README.md#compare-a-fresh-installation). K1 advances after Undo and after closing the theme picker. Rust stays on each step.

### Platforms and services

- **Linux.** At [`5421d01`](https://github.com/fcoury/red-k1/commit/5421d0194a4c6ea07c763e370b6e1156fc28036f), 148 runtime tests passed in each of the ordinary, optimized and sanitized builds. The build and installed package passed 234 process tests and 51 terminal replays.
- **Windows and Intel Macs.** The Windows x64 smoke test passed under Wine. Intel Mac packages passed static checks. Both still need native launch and input tests.
- **Copilot.** Both editors used a local provider to compare saved choices, device confirmation, displayed suggestions and accepted edits. Live sign-in still needs testing.
- **Remaining gaps.** Other provider tests also used local fixtures. SSH, the full agent conversation pane and some desktop features remain open.

### Earlier milestones

- **Style review.** The [review](https://github.com/fcoury/red-k1/blob/main/docs/style-review.md) covered all 89 original K1 files. Apple Silicon and Linux x86-64 passed the before-and-after checks. The recorded terminal output and caret positions matched.
- **Memory ownership.** The [arena migration](https://github.com/fcoury/red-k1/blob/main/docs/arena-review.md) grouped data by how long the editor needs it and removed 44 manual heap frees. After typing 256 bytes, committing the edit returned pending undo storage from 904 used bytes to zero.