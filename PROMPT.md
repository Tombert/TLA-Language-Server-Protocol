# Prompt: build a TLA+ Language Server in Rust, integrated with Neovim

Build me a complete Language Server Protocol implementation for TLA+, written in **Rust**, that targets **Neovim** as the editor. Shelling out to the Java tools bundled in `tla2tools.jar` (SANY for parsing/semantic analysis, TLC for model checking) is expected and encouraged — do not try to reimplement them.

When you're done, the project at `/home/tombert/tla_lsp/release/` should compile to a single release binary at `release/target/release/tla_lsp` that speaks LSP over stdio, and the user's `init.vim` at `/home/tombert/.config/nvim/init.vim` should be patched to register and use it.

## Repo layout convention

The top of the repo has only `PROMPT.md`, `README.md`, and `.gitignore` (the `release/` directory is gitignored). All generated source — Cargo manifest, `src/`, `tests/`, `examples/`, build scripts, CI — lives under `release/`. The convention is: **`PROMPT.md` is the source of truth**, and `release/` is regenerated from it. Pre-built binaries are uploaded as GitHub Release assets manually.

The top-level `README.md` should briefly explain this workflow and tell people to grab the binary from Releases (or run `cd release && cargo build --release`).

## Environment notes (NixOS)

- `tla2tools.jar` lives at a Nix store path that **rotates on channel updates**, so don't hard-code it. Resolve at runtime by checking, in order:
  1. `$TLA_TOOLS_JAR`
  2. Parsing the `tlc` / `pcal` / `tlapm` shell wrappers (they `exec java -cp <path-to-jar> ...`) — split on whitespace/`:`/quote chars and pick whatever ends in `tla2tools.jar`
  3. A short list of common system locations (`/usr/local/share/java/tla2tools.jar`, `/usr/share/java/tla2tools.jar`, `/opt/tlaplus/tla2tools.jar`)
- Resolve `java` similarly: `$JAVA` → `java` from `PATH` → introspect the `tlc` wrapper for the JRE it embeds.
- The bundled SANY on this machine is **2.1**, which:
  - Doesn't accept `-I <dir>` (newer SANY does — don't assume it)
  - **Does** accept `-DTLA-Library=<dir>` as a Java system property — use that to point SANY at the original file's directory so `EXTENDS` resolves
  - Splits diagnostic output across blank-line-separated stanzas: location on its own line, blank, then message. Older format puts them in one stanza. Handle both.
- Java 8 is what `tlc` uses but anything modern works for SANY/TLC invocation.

## Stack

- `tower-lsp = "0.20"` over `tokio` (`features = ["full"]`), stdio transport
- `dashmap = "6"` for the document store
- `regex` + `once_cell` for parsers
- `serde` (with `derive`) + `serde_json` for the custom-notification payload
- `tempfile`, `anyhow`, `tracing` + `tracing-subscriber` (env-filter, log to stderr so `:LspLog` captures)

## Project layout

```
tla_lsp/                       # repo root
├── PROMPT.md                  # this file (committed)
├── README.md                  # one-pager: "binaries in Releases; source generated from PROMPT.md"
├── .gitignore                 # ignores release/ and .claude/
└── release/                   # generated from PROMPT.md (gitignored)
    ├── Cargo.toml
    ├── README.md              # build instructions + Neovim setup snippet
    ├── examples/
    │   ├── Counter.tla        # clean module — no SANY diagnostics
    │   └── Broken.tla         # references undefined operator — must produce diagnostic
    ├── src/
    │   ├── main.rs            # tokio + tower_lsp::Server::new(...).serve(service)
    │   ├── server.rs          # LanguageServer impl, capability advertisement, debounced diagnostics
    │   ├── document.rs        # text + line offsets + word_at(Position) (ASCII-only is fine for v1)
    │   ├── sany.rs            # SANY subprocess + output → Diagnostic parser
    │   ├── tla_jar.rs         # resolve_jar() + resolve_java()
    │   ├── workspace.rs       # walk EXTENDS chains across .tla files
    │   ├── symbols.rs         # regex-based symbol extraction + find_definition
    │   ├── builtins.rs        # static hover docs for built-in operators
    │   ├── completion.rs      # built-ins + keywords + in-buffer symbols
    │   ├── rename.rs          # prepareRename + rename (cross-file, comment/string aware)
    │   └── tlc.rs             # TLC subprocess + custom `tla/tlcOutput` notification
    ├── tests/
    │   └── sany_smoke.rs      # actually shells out to SANY; skips if unavailable
    ├── scripts/
    │   └── build-all.sh       # builds linux/windows/mac binaries into release/dist/
    └── .github/workflows/
        └── release.yml        # GHA: native build per OS, attaches to GH Release on `v*` tag
```

## Capabilities to advertise in `initialize`

```rust
text_document_sync: FULL
hover_provider: true
completion_provider: { trigger_characters: ["!", "/", "\\", "."] }
document_symbol_provider: true
definition_provider: true
rename_provider: { prepare_provider: true }
execute_command_provider: { commands: ["tla.runTLC"] }
```

Capture the workspace root from `initialize`'s `workspace_folders[0]` (or fall back to `root_uri`); store it in `Backend` behind a `tokio::sync::RwLock<Option<PathBuf>>` so cross-file rename and workspace search can read it.

## Feature requirements

### 1. Diagnostics via SANY

- Triggered on `did_open` (no delay), `did_change` (debounced ~400 ms), `did_save` (no delay)
- Cancel any pending diagnostic task for that URI before scheduling a new one
- Implementation: write the buffer's text to `<tempdir>/<ModuleName>.tla` (where `ModuleName` is the file's stem from the URI), then run:
  ```
  java -XX:+UseParallelGC -DTLA-Library=<orig_parent_dir> -cp <jar> tla2sany.SANY <tempfile>
  ```
- Parse SANY's stdout/stderr:
  - Sections begin with `***` headers (`*** Errors:`, `*** Errors: 1`, `*** Parse Error ***`, `*** Abort messages: 1`, `*** Warning ...`)
  - Within a section, blocks are separated by blank lines
  - A "location-only" block matches `^line N, col M (to line N, col M)?( of module X)?\.?$` — pair it with the next non-location block as a single diagnostic
  - Otherwise, extract any embedded `line N, col M ...` from the block's text
  - Skip noise: `Residual stack trace`, `tla2sany.…` (Java FQNs), `Fatal errors while parsing`, lines starting with `at `
  - Replace the temp-file path in the message with `<buffer>` for cleanliness
  - Output LSP `Diagnostic` with `source = "sany"`; severity Warning for the `Warning` section, Error otherwise

Unit-test the parser against three fixtures: message-then-location, location-then-message (the SANY 2.1 format), and inline `at line N, column M`. Also include a smoke test that actually runs SANY against `examples/Broken.tla` and `examples/Counter.tla`, gracefully skipping if neither tool resolves.

### 2. Hover

- For built-in operators (SUBSET, UNION, DOMAIN, CHOOSE, ENABLED, UNCHANGED, Nat, Int, Real, Seq, Len, Head, Tail, Append, SubSeq, Cardinality, IsFiniteSet, Bags primitives, TLC primitives, language keywords) — show a static markdown blurb explaining the operator
- For user-defined names — fall back to showing the first line of the operator's definition fenced as TLA+ markdown

### 3. Document symbols

Regex-extract on each line:
- `^-+\s*MODULE\s+(\w+)\s*-+` → SymbolKind::MODULE
- `^\s*(LOCAL|THEOREM|AXIOM|LEMMA|COROLLARY|PROPOSITION)?\s*(\w+)\s*(\(.*\)|\[.*\])?\s*==` → SymbolKind::FUNCTION (skip if name is a TLA+ reserved word)
- `^\s*VARIABLES?\s+(.*)$` → split on commas → SymbolKind::VARIABLE
- `^\s*CONSTANTS?\s+(.*)$` → split on commas → SymbolKind::CONSTANT

`selection_range` should point at the identifier; `range` covers the whole line.

### 4. Go-to-definition (cross-file via EXTENDS)

In-file resolution comes free from the symbol extractor. For cross-file:

- Parse `^\s*EXTENDS\s+(.+)$` from the current file (strip inline `\* ...` comments before splitting on commas)
- For each module name, search `<orig_dir>` and any `$TLA_LIBRARY` (colon-separated) directories for `<Name>.tla`
- Skip standard-library modules (Naturals, Integers, Reals, Sequences, FiniteSets, Bags, TLC, RealTime, Randomization, TLAPS, Functions, FiniteSetTheorems, SequenceTheorems, NaturalsInduction, WellFoundedInduction) — they live inside the jar
- Read the file, run the same `find_definition` against it; recurse with a visited-set guard against EXTENDS cycles

### 5. Completion

Returned for every `textDocument/completion` request:
- Built-in operator names (with hover markdown attached as `Documentation`)
- Language keywords
- Every symbol the regex extractor found in the open buffer

Dedupe by name.

### 6. Rename (`textDocument/rename` + `textDocument/prepareRename`)

`prepareRename` returns the precise range of the identifier under the cursor and **refuses** keywords/reserved words plus anything that doesn't look like a valid TLA+ identifier (`[A-Za-z_][A-Za-z0-9_]*`).

`rename` builds a `WorkspaceEdit` that:

- Walks every `*.tla` file under the workspace root recursively (skip hidden dirs and `target`/`node_modules`/`states`); falls back to just the open buffer when no workspace root is set
- For files that are also currently open, **uses the open buffer's text**, not disk text (so unsaved edits don't get clobbered)
- Finds occurrences of the old name with a hand-rolled state-machine scanner that tracks:
  - Line comments (`\* ... \n`)
  - Block comments (`(* ... *)`) with **nesting** (TLA+ allows nested block comments)
  - Double-quoted string literals with `\` escape handling
  - ASCII identifier word boundaries (`[A-Za-z0-9_]`)
- Emits `TextEdit`s per file as a `WorkspaceEdit::document_changes`
- **Module-name special case:** if the cursor sits on the name in `---- MODULE Foo ----` AND the file's basename is `Foo.tla`, append a `RenameFile` resource operation (`old_uri` → `new_uri = same dir + new_name + ".tla"`) so the file is renamed in the same atomic apply. This requires the client to advertise `workspace.workspaceEdit.resourceOperations: ["rename", ...]`. Neovim does this by default; nothing extra needed on the editor side.

Unit-test the occurrence scanner: word-boundary discipline (`Foo` should not match inside `FooBar`), line comment skipping, block comment skipping, nested block comments, and string-literal skipping.

### 7. TLC runner (`workspace/executeCommand` + custom notification)

Register the LSP command `tla.runTLC`. Argument forms accepted (parsed from the `arguments` array's first entry):

- A bare string: path to the spec
- An object: `{ "spec": "...", "config": "...", "extra": ["-deadlock", ...] }`

Auto-discover the config when not explicit:
- If the input is a `.cfg`, find `<stem>.tla` next to it
- If the input is a `.tla`, look for `<stem>.cfg` then `MC<stem>.cfg` next to it; bail with a clear error if neither exists

Spawn:
```
java -XX:+UseParallelGC -DTLA-Library=<spec_dir> -cp <jar> tlc2.TLC \
     -workers auto -config <cfg_path> [<extra args>] <module_stem>
```
…with `current_dir = <spec_dir>` and stdout/stderr piped.

**Stream output via a custom LSP notification** named `tla/tlcOutput`. Define it in Rust as:

```rust
#[derive(Serialize, Deserialize, Clone, Default)]
#[serde(rename_all = "camelCase")]
pub struct TlcOutputParams {
    pub kind: String,            // "started" | "stdout" | "stderr" | "finished"
    pub spec: Option<String>,    // module name; sent on started + finished
    pub spec_dir: Option<String>,// dir containing the spec; for resolving trace modules
    pub line: Option<String>,    // present on stdout / stderr
    pub exit_code: Option<i32>,  // present on finished
}
pub enum TlcOutputNotification {}
impl tower_lsp::lsp_types::notification::Notification for TlcOutputNotification {
    type Params = TlcOutputParams;
    const METHOD: &'static str = "tla/tlcOutput";
}
```

Send `started` before spawning, one `stdout`/`stderr` per line as they come, then `finished` with the exit code. **Don't** spam `window/logMessage` with per-line content — keep that channel for one-line audit messages only ("launching TLC on …", "TLC finished with …").

The `executeCommand` handler should `tokio::spawn` the run so the request returns immediately; surface any failure via `window/showMessage` of severity Error.

## Neovim integration (`init.vim`)

The user's existing `init.vim` already has nvim-lspconfig, nvim-cmp, cmp_nvim_lsp, and a `tla` filetype + tree-sitter highlighting set up. **Append** (don't replace) the following sections at the end:

### a) TLC output buffer + trace-to-quickfix handler

Register `vim.lsp.handlers['tla/tlcOutput']` **before** the `lspconfig.tla_lsp.setup` call. Behavior:

- On `started`: ensure a scratch buffer named `TLC Output` exists (`buftype=nofile`, `bufhidden=hide`, `swapfile=false`, `filetype=tla-tlc`). Ensure it's visible in a `botright 15split` (don't steal focus from the current window). Reset its lines to a single header `── TLC starting on <spec> ──`. Reset the per-run accumulator.
- On `stdout`: append the line to the buffer; also push it into an in-memory `stdout_buf` table for trace parsing later. Auto-scroll the TLC window to the new last line.
- On `stderr`: append with a `!! ` prefix.
- On `finished`:
  - Append a footer `── OK — TLC exit 0 ──` or `── FAIL — TLC exit N ──`
  - On non-zero exit, parse `stdout_buf`:
    - Lines matching `^State (%d+):%s*<([%w_]+) line (%d+), col (%d+) to line (%d+), col (%d+) of module (%S+)>` become quickfix entries pointing at `<specDir>/<module>.tla:<l1>:<c1>` with text `State N: ActionName (in Module)`
    - Lines matching `^Error:%s+(.+)$` (excluding `The behavior up to ...`) become locationless quickfix entries
  - If any qf entries: `setqflist({}, ' ', { title='TLC trace', items=qf })`, `:copen`, and `vim.notify` an error summary
  - On exit 0: `vim.notify('TLC succeeded')`

### b) `lspconfig.tla_lsp` registration

Custom server (lspconfig has no upstream definition): `cmd = { '/home/tombert/tla_lsp/release/target/release/tla_lsp' }`, `filetypes = { 'tla' }`, `root_dir = lspconfig.util.root_pattern('.git', '*.tla')`, `single_file_support = true`. Plug in `cmp_nvim_lsp.default_capabilities()` if available.

### c) `on_attach` keymaps and `:TlaCheck` command

Buffer-local on `tla` files:

| Map / Command | Action |
|---|---|
| `K` | `vim.lsp.buf.hover` |
| `gd` | `vim.lsp.buf.definition` |
| `gr` | `vim.lsp.buf.references` |
| `<leader>rn` | `vim.lsp.buf.rename` |
| `<leader>ca` | `vim.lsp.buf.code_action` |
| `[d` / `]d` | `vim.diagnostic.goto_prev` / `goto_next` |
| `<leader>tc` | `:TlaCheck` |

`:TlaCheck` is a buffer-local user command (`nargs='*'`, `complete='file'`):
- 0 args → run on current buffer
- 1 arg → run on that path (auto-discover config)
- 2 args → first is spec, second is explicit config
- Calls `client.request('workspace/executeCommand', { command='tla.runTLC', arguments={arg} }, nil, bufnr)` — does **not** print anything to messages (the streaming buffer handles user feedback)

## Cross-platform release builds

The user ships pre-built binaries via GitHub Releases (manually for now). Provide **two paths** for producing them:

### a) Local: `release/scripts/build-all.sh`

A bash script that builds for all four target triples and stages the artifacts in `release/dist/`:

| Triple                          | How it builds       |
|---------------------------------|---------------------|
| `x86_64-unknown-linux-gnu`      | native `cargo build` (assume the host is Linux) |
| `x86_64-pc-windows-gnu`         | `cargo zigbuild` (zig as the linker, no mingw needed) |
| `aarch64-apple-darwin`          | `cargo zigbuild` (zig ships a libSystem stub, no Xcode SDK needed) |
| `x86_64-apple-darwin`           | `cargo zigbuild` (same) |

Behavior:
- `rustup target add` each triple before building.
- Detect whether `zig` and `cargo-zigbuild` are on `$PATH`. If not, wrap each cross-build invocation in `nix-shell -p zig cargo-zigbuild --run "..."` so it works out-of-the-box on NixOS without polluting the user's profile.
- macOS builds will print `warning: invoking "xcrun" ...: No such file or directory` — that's expected when no Xcode SDK is present. The binary still links against zig's libSystem stub and runs fine for a stdio Rust binary that only uses std + tokio + spawning subprocesses. Don't fail the build on this warning.
- Read the version from `Cargo.toml` and stage artifacts as `release/dist/tla_lsp-<version>-<triple>{,.exe}`.

The script must `set -euo pipefail` and live at `release/scripts/build-all.sh` with executable bit set.

### b) CI: `release/.github/workflows/release.yml`

A GitHub Actions workflow that builds **natively on each runner** (no cross-compile gymnastics) and attaches the binaries to a release. Triggers: pushing a `v*` tag, or manual `workflow_dispatch`.

Matrix:
- `ubuntu-latest` → `x86_64-unknown-linux-gnu`
- `macos-14` → `aarch64-apple-darwin`
- `macos-13` → `x86_64-apple-darwin`
- `windows-latest` → `x86_64-pc-windows-msvc` (MSVC toolchain — easier than `-gnu` on the GHA Windows runner)

Steps per matrix entry: checkout, install rust + target via `dtolnay/rust-toolchain@stable`, cache via `Swatinem/rust-cache@v2`, `cargo build --release --target <triple>`, copy/rename the binary into `dist/`, upload-artifact.

Final `release` job (only on tag push, with `permissions: contents: write`): download all artifacts, push them to a GitHub Release via `softprops/action-gh-release@v2` with `generate_release_notes: true`.

Add `/dist` to `release/.gitignore`.

## Testing requirements

Before declaring done:

1. `cargo build --release` succeeds (no warnings expected; suppress unavoidable `#[deprecated]` from lsp_types' DocumentSymbol via `#[allow(deprecated)]`)
2. `cargo test` — unit tests pass:
   - SANY parser: 4 cases (message-then-location, location-then-message, inline-point, multi-error)
   - Symbol extractor: 3 cases
   - Rename scanner: word boundaries, line comments, block comments, nested block comments, strings, module-decl detection, identifier validation
3. `cargo test --test sany_smoke` — actually runs SANY against `examples/Broken.tla` (must yield "Unknown operator: `NotDefined'" diagnostic) and `examples/Counter.tla` (must be clean). Tests skip cleanly if `tla2tools.jar`/`java` cannot be resolved.
4. End-to-end LSP smoke test (Python over stdio is fine):
   - `initialize` returns the right capabilities
   - `didOpen` of `examples/Broken.tla` produces a `publishDiagnostics` with `range.start.line=8, character=13` and message containing `NotDefined`
   - `textDocument/definition` from a cross-file reference jumps into the correct sibling `.tla` file
   - `textDocument/rename` on a `MODULE` name returns a `WorkspaceEdit` whose `documentChanges` includes a `RenameFile` op
   - `workspace/executeCommand tla.runTLC` against a clean spec emits a `started`, many `stdout`s, and a `finished` with `exitCode=0`; on a deliberately broken model emits non-zero and `State` markers parseable into a quickfix list

## Style / scope

- Default to no comments; only add a comment when the *why* is non-obvious (e.g., why `-DTLA-Library` instead of `-I`, why we pair location-only stanzas with the next block, why we need `DeserializeOwned` on the notification params even though we never deserialize them — `lsp_types::notification::Notification` requires it).
- Don't add error handling for impossible cases; do bail with a useful message at every system boundary (process spawn, file IO, jar resolution).
- Unicode columns are out of scope: column counters can treat byte offsets as UTF-16 code units (TLA+ source is ASCII in practice).
- Don't implement workspace symbols, references, formatting, semantic tokens, PlusCal round-trip, or TLC cancellation in this pass — leave them as TODOs in the README.

## Memory / preferences to know about this user

- Strong preference for **Rust over Node.js** for systems-style projects.
- Targets **Neovim only** — don't add VSCode-specific glue.
- Comfortable with shelling out to JVM tools.
- Runs NixOS, so resolve tool paths at runtime; never assume a stable absolute install location.
- Wants real working software, not stubs or mocks.

## Acceptance criteria

After you've built and tested everything: the user opens `~/bakery/MCBakery.tla` in Neovim and:

- `gd` on `Procs` jumps into `~/bakery/Bakery.tla` at the `Procs ==` definition
- `K` over `SUBSET` shows the markdown hover blurb
- `<leader>rn` on `MaxOther` renames it across the file (no false-positives in `MCBakery.tla`); `<leader>rn` on `Bakery` in the `MODULE` line of `Bakery.tla` renames the module **and** the file simultaneously
- `:TlaCheck` opens a bottom split, streams TLC's output line-by-line, ends with `── OK — TLC exit 0 ──`
- Pointing `:TlaCheck` at a deliberately broken model produces a quickfix list of trace states that `:cnext` walks through, with each entry jumping to the right `(line, col)` in the underlying `.tla` file

And running `release/scripts/build-all.sh` produces four binaries in `release/dist/`:

- `tla_lsp-<version>-x86_64-unknown-linux-gnu` (ELF)
- `tla_lsp-<version>-x86_64-pc-windows-gnu.exe` (PE32+)
- `tla_lsp-<version>-aarch64-apple-darwin` (Mach-O arm64)
- `tla_lsp-<version>-x86_64-apple-darwin` (Mach-O x86_64)

…each ~4–5 MB, ready to drag into a GitHub Release.
