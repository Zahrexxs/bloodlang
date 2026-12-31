# BloodLang

Small [Blood](https://github.com/anomalyco/blood) 0.0.28 experiments: a native GPU desktop app
painted from scratch, and a media inventory CLI.

| Project | What it is | Entry |
| --- | --- | --- |
| [`gallery/`](gallery/README.md) | **Blood Gallery** — native desktop app (wgpu via Blood `ui`): six generative canvas artworks, filters, likes, keyboard shortcuts, light/dark chrome | `gallery.main` |
| `media_index` (root) | **media-index** — CLI that inventories a folder as JSON/CSV/summary/table, filters by kind/extension/size, and flags duplicate files by BLAKE2b-512 hash | `media_index.main` |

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

A small CLI that scans a media folder, inventories files as JSON, CSV, summary, or table, and
flags duplicate files by content hash (BLAKE2b-512). Duplicate detection is two-pass: files are
sized from metadata first, and only same-size candidates are read and hashed, so unique-size
files are never opened. Built with Blood 0.0.28.

### Usage

```sh
export PATH="$HOME/.blood/bin:$PATH"      # Blood 0.0.28 installed in ~/.blood

blood run -- <DIR>                       # pretty JSON to stdout (default, script-friendly)
blood run -- <DIR> -f summary            # human summary + duplicate groups
blood run -- <DIR> -f table              # summary + aligned file table
blood run -- <DIR> -f csv -o inv.csv     # CSV written to a file

blood run -- <DIR> --kind video,audio --ext mp4,mkv --min-size 1M --max-size 100M
blood run -- <DIR> --min-dedup-size 1M   # skip hashing same-size files below 1 MiB
blood run -- <DIR> --size-only           # inventory only; never reads file contents
blood run -- <DIR> --sort size --top-wasted 10
blood run -- <DIR> --duplicates-only
blood run -- <DIR> --duplicates-only --fail-on-duplicates
blood run -- --help                      # derived usage text
blood run -- --version
```

Or build a native binary (no GC runtime, links only libc):

```sh
blood build media_index.main -o media-index-native
./media-index-native /path/to/media -f summary
```

### Options

| Option | Meaning |
| --- | --- |
| `-f, --format <FORMAT>` | `json` (default), `csv`, `summary`, or `table` |
| `-o, --out <FILE>` | Write the result to `FILE` instead of stdout |
| `--kind <LIST>` | Keep comma-separated kinds: `video,audio,image,subtitle,other` |
| `--ext <LIST>` | Keep comma-separated extensions (case-insensitive, leading dot optional) |
| `--min-size <SIZE>` | Keep only files at least this size (bytes or `1K`/`1M`/`1G`, `KiB/MiB/GiB`) |
| `--max-size <SIZE>` | Keep only files at most this size (same human size syntax) |
| `--min-dedup-size <SIZE>` | Only hash same-size candidates at least this size (default `0`) |
| `--duplicates-only` | Keep only files that belong to a duplicate group |
| `--size-only` | Skip content hashing; duplicate detection is disabled; files are never opened |
| `--fail-on-duplicates` | Exit with code `3` when duplicates are found (output is still written) |
| `--sort <FIELD>` | Sort files: `size` (largest first), `name`, `path`, or `kind` |
| `--top-wasted <N>` | Sort duplicate groups by wasted space and show only the top `N` |

`--size-only` cannot be combined with `--duplicates-only` or `--fail-on-duplicates`.
Sizes use binary units (`1K` = 1024 bytes, `1M` = 1048576 bytes).

### Output

- JSON report: `root`, `files[]` (`path`, `name`, `ext`, `kind`, `size`, `digest`),
  `duplicates[]` (`digest`, `size`, `paths`), `skipped[]` (symlinks, special files, unreadable
  files, or unlistable dirs).
- `digest` is a BLAKE2b-512 hex hash, or an empty string when the file was not hashed (unique
  size, below `--min-dedup-size`, or `--size-only`). Files with an empty digest never form
  duplicate groups.
- CSV: one row per file (`path,name,ext,kind,size,digest`), RFC 4180 quoting.
- `summary`: file count, total size, per-kind breakdown, duplicate groups, **wasted space**
  (extra copies beyond the first), and skipped paths.
- `table`: the summary line plus aligned `PATH`, `KIND`, `SIZE`, `DIGEST` rows (short digest).
- `kind` is classified from the extension: `video`, `audio`, `image`, `subtitle`, or `other`.
- Filters are applied before hashing and before output; duplicate groups are recomputed from the
  filtered files. `json` and `csv` keep their original schema, so scripts can opt into filters
  without changing parsers.
- `--top-wasted` limits the duplicate list in `summary` (totals stay complete) and the
  `duplicates[]` array in `json`; `table` and `csv` have no duplicate-group listing.
- Symlinks are never followed or hashed: they are listed under `skipped`. Walk order is
  deterministic; `--sort` is stable via path tie-breaking.

Example summary:

```text
Scanned: media
Files: 3 (16 B)
Kinds: video 2 (8 B), subtitle 1 (8 B)
Duplicates: 1 group(s), 2 file(s), 4 B wasted

Duplicate groups:
  1. 4 B x 2 (wasted 4 B) 3fe9202b3525
     - a.mp4
     - sub/b.mkv
Skipped: 0
```

Example table (`-f table`):

```text
Scanned: media - 3 file(s), 16 B, 1 duplicate group(s), 4 B wasted, 0 skipped

PATH       KIND      SIZE  DIGEST
a.mp4      video     4 B   3fe9202b3525
c.srt      subtitle  8 B   1c3a465c6a81
sub/b.mkv  video     4 B   3fe9202b3525
```

### Exit codes

| Code | Meaning |
| --- | --- |
| `0` | Scan completed (and no duplicates if `--fail-on-duplicates` was used) |
| `1` | Filesystem error, printed with the OS reason and path |
| `2` | Bad CLI usage, invalid format, or invalid filter value |
| `3` | `--fail-on-duplicates` found at least one duplicate group |

Clear error examples: `media-index: No such file or directory: /path` for a missing directory,
`media-index: Not a directory: README.md` for a file passed as the root, and unreadable files
are listed under `skipped` instead of aborting the whole scan.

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
