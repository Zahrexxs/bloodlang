# BloodLang

Small [Blood](https://github.com/anomalyco/blood) 0.0.28 experiments: a native GPU desktop app
painted from scratch, and a media inventory CLI.

| Project | What it is | Entry |
| --- | --- | --- |
| [`gallery/`](gallery/README.md) | **Blood Gallery** — native desktop app (wgpu via Blood `ui`): six generative canvas artworks, filters, likes, keyboard shortcuts, light/dark chrome | `gallery.main` |
| `media_index` (root) | **media-index** — CLI that inventories a folder as JSON/CSV and flags duplicate files by BLAKE2b-512 hash | `media_index.main` |

## Blood Gallery (native GUI)

![Blood Gallery, dark mode](gallery/docs/screenshot-dark.png)

See [`gallery/README.md`](gallery/README.md) for the build setup (Blood's `ui` toolkit needs
wgpu-native v29 and a `BLOOD_CC` wrapper that exposes its headers/libs as a toolchain prefix).

```sh
cd gallery
PATH="$HOME/.blood/bin:$PATH" BLOOD_CC="$HOME/.local/bin/wgpu-clang" \
  blood build gallery.main -o gallery-native
./gallery-native
```

Controls: `←`/`→` or Prev/Next browse, `1`–`4` filters (All / Waves / Geometry / Minimal),
`L` like, `T` light/dark, `Q` quit. See [`gallery/README.md`](gallery/README.md) for details and
tests.

## media-index (CLI)

A small CLI that scans a media folder, inventories files as JSON or CSV, and flags duplicate
files by content hash (BLAKE2b-512). Built with Blood 0.0.28.

### Usage

```sh
export PATH="$HOME/.blood/bin:$PATH"      # Blood 0.0.28 installed in ~/.blood

blood run -- <DIR>                       # pretty JSON to stdout
blood run -- <DIR> -f csv                # CSV to stdout
blood run -- <DIR> -f csv -o inv.csv     # write to a file
blood run -- --help                      # derived usage text
blood run -- --version
```

Or build a native binary (no GC runtime, links only libc):

```sh
blood build media_index.main -o media-index-native
./media-index-native /path/to/media -f csv
```

### Output

- JSON report: `root`, `files[]` (`path`, `name`, `ext`, `kind`, `size`, `digest`),
  `duplicates[]` (`digest`, `size`, `paths`), `skipped[]` (unreadable files or unlistable dirs).
- CSV: one row per file (`path,name,ext,kind,size,digest`), RFC 4180 quoting.
- `kind` is classified from the extension: `video`, `audio`, `image`, `subtitle`, or `other`.
- Symlinks are listed, never followed (`std.fs_ops.walk_dir_report`); walk order is deterministic.

### Blood features exercised

- `@derive(cli.Command)` with positional, flag, default, and `Option<str>` option fields (`cli.parse`, `cli.report`).
- `@derive(std.Json)` on structs + `std.json.encode_pretty`.
- Capability-bounded manifest: `caps: [.Fs, .Stdio, .Env]`.
- Effectful signatures: `needs { std.sys.Fs, std.sys.Stdio }`, `fails { std.sys.IoError, UnknownFormat }`.
- `provide { std.sys.MemFs }` in tests (no disk I/O), `std.Tape` seeded property tests (8 seeds by default),
  shrinking on failure.

### Tests

```sh
blood check
blood test
blood test -k csv_field --seeds 0:100
blood test --replay <token>              # replay a shrunk counterexample
blood test --fuzz 60s                    # timed search
blood lint
```

## Security notes

- Both projects are local tools: no network access, telemetry, credentials, or environment
  secrets. Blood's capability model keeps `media_index` to `.Fs, .Stdio, .Env` and pins
  `gallery` to the `ui` toolkit; its dependency lock is committed in `gallery/package.lock`.
- `gallery` declares `allow_ffi: true` and a single host callback
  (`blood_ui_live_relayout_cb`) solely for Blood's own `ui` package, which compiles its C
  window/text layer and renders through wgpu-native v29 (an external system library, not
  vendored here). The app source itself only paints canvases and handles UI messages.
- `media_index` reads only the directory passed on the command line, never follows symlinks,
  and writes its report to stdout or the `-o` path you give it.
- Compiled binaries (`*-native`) and build caches are git-ignored.
