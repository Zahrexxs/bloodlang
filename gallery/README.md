# Blood Gallery

A native GPU-rendered desktop app written in Blood with the `ui` toolkit: six
generative artworks painted on `ui.canvas`, a filterable collection browser,
likes, keyboard shortcuts, and a light/dark shell. No web view, no JS — the
window is a wgpu surface drawn from Blood code.

![Blood Gallery in dark mode](docs/screenshot-dark.png)

![Blood Gallery in light mode with the Geometry filter](docs/screenshot-light.png)

## Run

Linux builds need the wgpu-native v29 headers and library (tested with
v29.0.1.1) available to the C compiler through a wrapper that looks like a
toolchain prefix (`<prefix>/bin/cc`, `<prefix>/include/webgpu/*.h`,
`<prefix>/lib/libwgpu_native.so`). In this workspace that lives at
`~/.local/wgpu-prefix` with the wrapper linked as `~/.local/bin/wgpu-clang`.

```sh
cd gallery
PATH="$HOME/.blood/bin:$PATH" \
BLOOD_CC="$HOME/.local/bin/wgpu-clang" \
blood build gallery.main -o gallery-native
./gallery-native
```

Test and lint (the wrapper is only needed for the native test link):

```sh
PATH="$HOME/.blood/bin:$PATH" \
BLOOD_CC="$HOME/.local/bin/wgpu-clang" \
blood check && blood test && blood lint
```

## Controls

| Input | Action |
| --- | --- |
| Click a collection row | Select that artwork |
| Click the filter tabs, or keys `1`–`4` | All / Waves / Geometry / Minimal |
| `←` / `→`, or Prev / Next | Move through the visible works |
| Like button, or `L` | Toggle like on the featured work |
| Theme button, or `T` | Switch light/dark chrome |
| `Q` | Quit |

## Code map

- `main.blood` — `State`, `Msg`, `draw`, `on`, `main` plus the six canvas
  painters (`art_aurora`, `art_loom`, `art_tidal`, `art_orbit`, `art_prism`,
  `art_ember`) and their collection thumbnails.
- `main_tests.blood` — pure catalogue/filter tests and headless `ui.Scene`
  layout/input tests (filters, navigation, clicks, shortcuts, both palettes).
- `package.lock` — pins the Blood `ui` toolkit and its transitive packages to
  tag `v0.0.28` with BLAKE3 hashes.

`draw` is a pure function of `State`; every artwork is a pure function of the
canvas context, so the headless tests exercise the same layout and message
handlers as the real window.

## Security notes

- The app is offline and state-only: no network, files, environment reads,
  telemetry, or user data. `State` holds the selection, filter, theme, and six
  like booleans.
- The only FFI dependency is Blood's `ui` toolkit (`allow_ffi: true`,
  `allow_callbacks: ["blood_ui_live_relayout_cb"]`), pinned in `package.lock`.
  It supplies the native window, text, and GPU layer and links the system
  wgpu-native v29 library at build/run time; wgpu-native is not vendored here.
- Compiled binaries (`gallery-native`) and build caches are git-ignored.
