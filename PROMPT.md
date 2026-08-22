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

## Runtime tools

The server expects three external tools on `$PATH` (resolved at runtime):

- **`java`** — for SANY and TLC. Resolved via `$JAVA` → `PATH` → `tlc`/`pcal` wrapper introspection.
- **`tla2tools.jar`** — bundles SANY (parser/semantic analyzer) and TLC (model checker). Resolved via `$TLA_TOOLS_JAR` → `tlc`/`pcal`/`tlapm` wrapper introspection → `/usr/local/share/java`, `/usr/share/java`, `/opt/tlaplus`.
- **`tlapm`** — for TLAPS proof verification. Resolved by the OS via `$PATH`. If absent, the prove commands surface a `window/showMessage` error and degrade gracefully — every other feature still works. (On NixOS: `nix-shell -p tlaps` provides it.)

## Stack

- `tower-lsp = "0.20"` over `tokio` (`features = ["full"]`), stdio transport
- `dashmap = "6"` for the document store
- `regex` + `once_cell` for parsers
- `serde` (with `derive`) + `serde_json` for the custom-notification payload
- `tempfile`, `anyhow`, `tracing` + `tracing-subscriber` (env-filter, log to stderr so `:LspLog` captures)

## Memory / allocation discipline

The server keeps **at most one heap copy of any document text, ever**. Lean on the borrow checker; share via `Arc` only at storage boundaries. Concretely:

- **`Document.text` is `Arc<str>`**, not `String`. The DashMap entry, the debounced SANY task, and every rename/reference scan hold refcounts on one allocation. `did_open`/`did_change`/`did_save` convert the incoming `String` into the `Arc` once and hand out clones (atomic refcount bumps — `store()` returns the `Arc<str>` it inserted). The text is immutable; since sync is FULL, an edit swaps in a whole new `Arc`, so in-flight tasks keep a consistent snapshot of the old revision (RCU-style — no locks, readers never block writers).
- **The line-offset table is `Vec<u32>`**, not `Vec<usize>` (TLA+ sources are nowhere near 4 GB).
- **Symbols borrow.** `Symbol<'a>` holds `name: &'a str` sliced from the scanned text. The extractor is a callback-driven `fn scan<'a>(text: &'a str, f: impl FnMut(Symbol<'a>) -> ControlFlow<()>)` so `find_definition` early-exits at the first match without materializing anything; `collect` is a thin Vec-building wrapper over `scan`. Owned `String`s appear only at the LSP boundary (`DocumentSymbol`, `CompletionItem`), where the protocol types force them.
- **Completion dedups on `HashSet<&str>`** — builtins are `'static`, buffer symbols borrow the text; no per-candidate `String`.
- **`OpenTexts` snapshot:** rename and references take a one-shot snapshot of open buffers keyed by canonical path (`HashMap<PathBuf, Arc<str>>`), taken once per request so the workspace file loop doesn't re-canonicalize every open doc for every file on disk. Per-file text comes back as a `FileText` enum — `Open(Arc<str>)` (refcount bump) or `Disk(String)` (the single `String` the read produced) — implementing `Deref<Target = str>`. Never convert a disk `String` into an `Arc` (that's an extra copy).
- **SANY output parsing takes a line iterator**, not a concatenated string: feed `stdout.lines()`, then one empty seam line iff stdout ends with `\n` (reproducing what `format!("{stdout}\n{stderr}")` would have produced at the boundary), then `stderr.lines()`. The temp-path `.replace()` in diagnostic messages only runs when the message actually contains the path; block flushing iterates `drain(..)` directly with no intermediate `Vec`.
- **Notification `kind` fields are `Cow<'static, str>`** in `TlcOutputParams`/`TlapsEventParams`, so the per-line stream events (`"stdout"`/`"stderr"`) serialize their static tags without a heap alloc each.
- **General rule:** never `.to_string()`/`.clone()` buffer-sized data. Inside a handler with no `.await` between lookup and use, hold the DashMap guard and borrow straight from it (hover does this — one map lookup, everything borrowed). Copy only cursor-word-sized strings out of guards when the guard must be dropped before workspace iteration (deadlock hygiene). Don't box enum variants just to appease clippy's `large_enum_variant` when the variant is a transient stack value — boxing would *add* an allocation (`FeedResult` in `tlaps.rs` carries an `#[allow]`-worthy warning on purpose).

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
    │   ├── document.rs        # Arc<str> text + u32 line offsets + word_at(Position) (ASCII-only is fine for v1)
    │   ├── sany.rs            # SANY subprocess + output → Diagnostic parser
    │   ├── tla_jar.rs         # resolve_jar() + resolve_java()
    │   ├── workspace.rs       # walk EXTENDS chains across .tla files
    │   ├── symbols.rs         # regex-based symbol extraction + find_definition
    │   ├── builtins.rs        # static hover docs for built-in operators
    │   ├── completion.rs      # built-ins + keywords + in-buffer symbols
    │   ├── references.rs      # textDocument/references (workspace-wide; reuses rename's scanner)
    │   ├── rename.rs          # prepareRename + rename (cross-file, comment/string aware)
    │   ├── tlc.rs             # TLC subprocess + custom `tla/tlcOutput` notification
    │   └── tlaps.rs           # tlapm subprocess + toolbox-mode parser + `tla/tlapsObligation`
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
references_provider: true
execute_command_provider: { commands: ["tla.runTLC", "tla.cancelTLC", "tla.proveModule", "tla.proveAtCursor", "tla.cancelTLAPS"] }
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

### 5b. References (`textDocument/references`)

`references_provider: true`. For the symbol under the cursor, walk every `*.tla` file under the workspace root using the same comment/string-aware identifier scanner the rename feature uses, and return all occurrences as `Location`s. Refuse short identifiers (length < 2) and reserved keywords up front so `gr` doesn't dump every occurrence of `i` or `LET` in a project.

Honor `params.context.includeDeclaration`: when false, drop any location whose range matches the declaration's selection range in its own file. The declaration may live in a different module than the cursor, so this is per-file: compute `symbols::find_definition` for each file **during the main occurrence pass, while that file's text is already in hand** — never re-read files in a second pass.

The helpers `find_identifier_occurrences`, `find_tla_files`, `canon`, and the `OpenTexts`/`FileText` machinery are shared with `rename.rs`; expose them as `pub(crate)` rather than duplicating the logic.

Unit-test the `includeDeclaration` behavior (tempdir + one module: 3 hits with the declaration, 2 without, and the dropped one is the decl site).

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

### 7c. Cancellation for long-running TLC and TLAPS

Both runners can take minutes-to-hours; users need a way out short of `:LspRestart`. Define:

```rust
pub type CancelSlot = Arc<Mutex<Option<oneshot::Sender<()>>>>;
```

Backend holds two slots: `cancel_tlc` and `cancel_tlaps`. At the top of each runner, call:

```rust
async fn install_cancel(slot: &CancelSlot) -> oneshot::Receiver<()> {
    let (tx, rx) = oneshot::channel();
    let mut guard = slot.lock().await;
    if let Some(prev) = guard.take() { let _ = prev.send(()); }
    *guard = Some(tx);
    rx
}
```

…which both **cancels any in-flight run** for that tool (so launching a new `:TlaCheck` while one is running aborts the old one cleanly) and returns the receiver the new run uses. Then in the runner:

```rust
tokio::select! {
    _ = cancel_rx => {
        let _ = child.start_kill();
        let status = child.wait().await?;
        cancelled = true;
        exit_code = status.code().unwrap_or(-1);  // -1 on signal
    }
    result = child.wait() => {
        let status = result?;
        cancelled = false;
        exit_code = status.code().unwrap_or(-1);
    }
}
```

Send `kind: "cancelled"` (instead of `"finished"`) on the existing notification stream so the editor renders it distinctly. Two new LSP commands trigger cancellation:

- **`tla.cancelTLC`** — `tx.send(())` on `cancel_tlc`'s slot. Returns nothing; sends a `window/showMessage INFO` toast `"TLC: cancel signalled"` (or `"TLC: nothing running"` if the slot is empty / its receiver was dropped).
- **`tla.cancelTLAPS`** — same shape on `cancel_tlaps`.

In Neovim: register `:TlaCheckStop` and `:TlaProveStop` user commands wired to those workspace commands, plus `<leader>tx` for stop-the-prove (TLC stop has no shortcut by default — feels destructive enough to warrant the explicit command).

In both `tla/tlcOutput` and `tla/tlapsObligation` handlers, add a `cancelled` event branch that appends `── ⊘ TLC cancelled (exit N) ──` (or TLAPS) to the buffer and emits `vim.notify(..., vim.log.levels.WARN)`.

### 7b. TLAPS proof runner (`workspace/executeCommand` + custom notification)

Two LSP commands:

- **`tla.proveModule`** — verify every obligation in a module. Argument: a path (string) or `{ "path": "..." }`. Runs `tlapm --toolbox 0 0 -I <dir> <module>.tla`.
- **`tla.proveAtCursor`** — verify just the obligation under the user's cursor. Argument: `{ "path": "...", "line": <0-indexed> }`. Runs `tlapm --toolbox <line+1> <line+1> -I <dir> <module>.tla` (1-indexed for tlapm's CLI).

Both commands `tokio::spawn` a runner so the executeCommand request returns immediately. The runner spawns `tlapm` with `current_dir = <module's dir>`, `stdout` and `stderr` piped.

**Critical:** in tlapm 1.4.5, the structured toolbox markers (`@!!BEGIN ... @!!END`) are emitted on **stderr**, not stdout. Stdout carries only an informational banner and fingerprint-cache notes. Parse stderr for events; forward stdout as raw lines.

The toolbox protocol: each event is a block opened by a line `@!!BEGIN`, closed by `@!!END`, with `@!!key:value` lines in between. Two event types matter:

- `@!!type:obligation` — fields: `id` (int), `loc` (line:col:line:col, 1-indexed), `status` (`to be proved` | `being proved` | `proved` | `failed` | `trivial`), `prover` (e.g. `smt`, `zenon`, `isabelle`), `meth`, `reason` (only on failed: `timeout`, `false`, etc.), `already` (`true` if loaded from cache instead of freshly proved), and an optional `@!!obl:` block whose value continues on subsequent lines until `@!!END`.
- `@!!type:obligationsnumber` — total count of obligations to verify (`@!!count:N`).

A single obligation typically produces 2–4 events as tlapm cycles through backends: `to be proved` → `being proved [smt]` → `proved [smt]` (or → `failed [smt]` → `being proved [zenon]` → … → `failed [isabelle]`).

Stream them via a custom notification:

```rust
#[derive(Default, Serialize, Deserialize, Clone)]
#[serde(rename_all = "camelCase")]
pub struct TlapsEventParams {
    pub kind: Cow<'static, str>,     // "started" | "count" | "obligation" | "stdout" | "stderr" | "finished"
    pub spec: Option<String>,
    pub spec_dir: Option<String>,
    pub total: Option<u32>,          // count
    pub id: Option<u32>,             // obligation
    pub range: Option<Range>,        // obligation
    pub status: Option<String>,
    pub prover: Option<String>,
    pub method: Option<String>,
    pub reason: Option<String>,
    pub already: Option<bool>,       // true = from fingerprint cache
    pub obl: Option<String>,         // obligation text
    pub line: Option<String>,        // stdout/stderr passthrough
    pub exit_code: Option<i32>,      // finished
}
pub enum TlapsObligationNotification {}
impl tower_lsp::lsp_types::notification::Notification for TlapsObligationNotification {
    type Params = TlapsEventParams;
    const METHOD: &'static str = "tla/tlapsObligation";
}
```

**Incremental verification (the "fun" part) comes for free**: tlapm caches fingerprinted obligation results in `<spec_dir>/.tlaps/`. Re-running on a slightly-edited file completes in milliseconds for unchanged obligations and emits `proved` events with `already:true`. The editor uses that flag to render cached vs. freshly-proved obligations differently (see Neovim integration below).

Unit-test the parser against four fixtures: a simple obligation event, a count event, an obligation with a multi-line `@!!obl:` body, and a full proof session (multiple obligations, mixed proved/failed, with cache hits).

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
    pub kind: Cow<'static, str>, // "started" | "stdout" | "stderr" | "finished"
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

### a2) TLAPS proof streaming + inline status marks

Register `vim.lsp.handlers['tla/tlapsObligation']`. Maintain two namespaces: `mark_ns = nvim_create_namespace('tlaps_obligations')` for inline virtual-text and `diag_ns = nvim_create_namespace('tlaps_diagnostics')` for failed-obligation diagnostics (using its own namespace means TLAPS diagnostics don't clobber SANY's).

Behavior per event kind:

- `started`: ensure a `TLAPS Output` scratch buffer in a `botright 15split`, clear it, clear any previous extmarks/diagnostics from the spec buffer.
- `count`: append `  N obligations to verify` to the proof buffer.
- `obligation`: replace the line's existing extmark with new virtual text reflecting the latest status. Suggested rendering:
  - `proved` + `already=false` → `✓ proved [smt]` in `DiagnosticOk`
  - `proved` + `already=true`  → `✓ cached` in `Comment` (visually quieter — these are instant cache hits)
  - `failed` → `✗ failed [isabelle]` in `DiagnosticError` + push a `vim.diagnostic` entry into `diag_ns` with severity Error, source `tlaps`, message `proof failed (prover=…, reason=…)`
  - `being proved` → `⟳ proving [zenon]` in `DiagnosticInfo`
  - `to be proved` → `⋯ pending` in `Comment`
  - `trivial` → `· trivial` in `Comment`

  Always `del_extmark` any previous mark on that line first so the inline annotation always shows the *latest* status, not the whole sequence.
- `stdout`: append the line to the proof buffer.
- `stderr`: filter out toolbox markers (`@!!`-prefixed) and append unstructured warnings/errors with a `!! ` prefix.
- `finished`: append a footer, `vim.notify` success or "N failed obligation(s)".

Buffer-local commands on `tla` filetype:
- `:TlaProve`   → `tla.proveModule` for the current buffer
- `:TlaProveAt` → `tla.proveAtCursor` with `{ path, line = cursor_row - 1 }` (LSP convention is 0-indexed; vim's `nvim_win_get_cursor` is 1-indexed).

### b) `lspconfig.tla_lsp` registration

Custom server (lspconfig has no upstream definition): `cmd = { '/home/tombert/tla_lsp/release/target/release/tla_lsp' }`, `filetypes = { 'tla' }`, `root_dir = lspconfig.util.root_pattern('.git', '*.tla')`, `single_file_support = true`. Plug in `cmp_nvim_lsp.default_capabilities()` if available.

### c) `on_attach` keymaps and `:TlaCheck` command

Buffer-local on `tla` files:

| Map / Command | Action |
|---|---|
| `K` | `vim.lsp.buf.hover` |
| `gd` | `vim.lsp.buf.definition` |
| `gr` | `vim.lsp.buf.references` (workspace-wide) |
| `<leader>rn` | `vim.lsp.buf.rename` |
| `<leader>ca` | `vim.lsp.buf.code_action` |
| `[d` / `]d` | `vim.diagnostic.goto_prev` / `goto_next` |
| `<leader>tc` | `:TlaCheck`   (TLC) |
| `<leader>tp` | `:TlaProve`   (TLAPS, whole module) |
| `<leader>tt` | `:TlaProveAt` (TLAPS, single obligation at cursor) |
| `<leader>tx` | `:TlaProveStop` (TLAPS cancel) |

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
- Read the version from `Cargo.toml` and stage artifacts as `release/dist/tla_lsp-<version>-<triple>.tar.gz`. **Each binary archive contains exactly one file**: the binary, renamed to the simple `tla_lsp` (or `tla_lsp.exe` for Windows targets) with no nested directory, so users can `tar -xzf` and drop the binary straight onto `$PATH`. No source, no deps, no debug symbols.
- Also build a **source archive** `tla_lsp-<version>-source.tar.gz` containing a buildable copy of the tree under a top-level dir `tla_lsp-<version>-source/`. Include `Cargo.toml`, `Cargo.lock`, `src/`, `tests/`, `examples/`, `scripts/`, `.github/`, `README.md`, `.gitignore`. **Exclude** `target/`, `dist/`, `.claude/`, and any other build/IDE ephemera. The archive must `cargo check`/`cargo build --release` cleanly after extraction with no further setup.
- After all builds, write a `release/dist/SHA256SUMS` file alongside the tarballs (`sha256sum tla_lsp-*.tar.gz > SHA256SUMS`).

The script must `set -euo pipefail` and live at `release/scripts/build-all.sh` with executable bit set.

### b) CI: `release/.github/workflows/release.yml`

A GitHub Actions workflow that builds **natively on each runner** (no cross-compile gymnastics) and attaches the binaries to a release. Triggers: pushing a `v*` tag, or manual `workflow_dispatch`.

Matrix:
- `ubuntu-latest` → `x86_64-unknown-linux-gnu`
- `macos-14` → `aarch64-apple-darwin`
- `macos-13` → `x86_64-apple-darwin`
- `windows-latest` → `x86_64-pc-windows-msvc` (MSVC toolchain — easier than `-gnu` on the GHA Windows runner)

Steps per matrix entry: checkout, install rust + target via `dtolnay/rust-toolchain@stable`, cache via `Swatinem/rust-cache@v2`, `cargo build --release --target <triple>`, then **package the binary as `tla_lsp-<version>-<triple>.tar.gz`** with the same flat layout the local script produces (binary alone, renamed to `tla_lsp`/`tla_lsp.exe`), then `upload-artifact`.

A separate `source` job (one ubuntu runner, no matrix) checks out and bundles the source archive `tla_lsp-<version>-source.tar.gz` exactly the way the local script does it, then uploads as its own artifact.

Final `release` job (depends on both `build` and `source`, only on tag push, `permissions: contents: write`): download all artifacts, generate `SHA256SUMS` from the tarballs, push them all to a GitHub Release via `softprops/action-gh-release@v2` with `generate_release_notes: true`.

Add `/dist` to `release/.gitignore`.

## Testing requirements

Before declaring done:

1. `cargo build --release` succeeds (no warnings expected; suppress unavoidable `#[deprecated]` from lsp_types' DocumentSymbol via `#[allow(deprecated)]`)
2. `cargo test` — unit tests pass:
   - SANY parser: 4 cases (message-then-location, location-then-message, inline-point, multi-error)
   - Symbol extractor: 3 cases
   - Rename scanner: word boundaries, line comments, block comments, nested block comments, strings, module-decl detection, identifier validation
   - References: `includeDeclaration` true/false against a tempdir module (declaration site dropped when false)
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
- Don't implement workspace symbols, formatting, semantic tokens, or PlusCal round-trip — leave them as TODOs in the README. (References and TLC/TLAPS cancellation *are* in scope; see §5b and §7c.)
- Follow the **Memory / allocation discipline** section throughout: it is a requirement of the build, not an optional optimization pass.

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
- `:TlaProve` on a small module with one provable theorem (`THEOREM Easy == \A n \in Nat : n + 0 = n  OBVIOUS`) and one bogus theorem (`THEOREM Bogus == \A n \in Nat : n + 1 = n  OBVIOUS`) produces a `✓ proved [smt]` extmark next to `Easy` and a `✗ failed [isabelle]` extmark + diagnostic next to `Bogus`. Re-running `:TlaProve` immediately afterward completes in well under a second with a `✓ cached` extmark next to `Easy` (proving that fingerprint-cache incrementality is wired through to the editor).
- `:TlaProveAt` with the cursor inside a single proof step verifies just that obligation (uses tlapm's `--toolbox <line> <line>`), so a focused step in a long proof file doesn't have to re-check every other obligation.
- `:TlaProveStop` (mapped to `<leader>tx`) sent during a long-running proof: the tlapm subprocess is SIGKILLed within ~50 ms, the proof buffer footer reads `── ⊘ TLAPS cancelled (exit -1) ──`, and a `WARN` toast pops. `:TlaCheckStop` works the same for TLC.
- `gr` on a top-level operator surfaces every usage across every `*.tla` file in the workspace — including cross-module references (e.g. `gr` on `Procs` defined in `Bakery.tla` finds the call sites in `MCBakery.tla` too). When `includeDeclaration=false`, the declaration site is filtered out; with the default `true`, it's included.

And running `release/scripts/build-all.sh` produces five release tarballs plus a `SHA256SUMS` file in `release/dist/`:

- `tla_lsp-<version>-x86_64-unknown-linux-gnu.tar.gz`  → contains `tla_lsp` (ELF)
- `tla_lsp-<version>-x86_64-pc-windows-gnu.tar.gz`     → contains `tla_lsp.exe` (PE32+)
- `tla_lsp-<version>-aarch64-apple-darwin.tar.gz`      → contains `tla_lsp` (Mach-O arm64)
- `tla_lsp-<version>-x86_64-apple-darwin.tar.gz`       → contains `tla_lsp` (Mach-O x86_64)
- `tla_lsp-<version>-source.tar.gz`                    → contains the buildable source tree under `tla_lsp-<version>-source/` — `cargo build --release` after extraction must succeed with no further setup

Binary tarballs are ~1.7–1.9 MB each (single-file flat layout); the source tarball is ~30 KB. All ready to drag into a GitHub Release.
