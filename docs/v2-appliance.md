# Appliance v2: Minimalist `no_std` Rust Wasm Window Manager & Appliance

`v2/` represents the next-generation evolution of the `wasm-fb` project. While v1 established the host/guest framebuffer contract in C with compiled-in assets, v2 re-architects the guest as a **~150 KiB `#![no_std]` Rust appliance and window manager** with zero baked-in assets, on-demand host staging, a 5x7 bitmap font with Native/Smooth render modes, ten color themes, and built-in system attestation.

```
Browser Host (web/v2/host.js)
  ├── PNG / XML / Text Upstream Decoder (DOMParser, ImageDecoder, Web Speech API)
  ├── Optional Web Capture Upstream (web://; headless Chromium outside the guest)
  ├── Staging Bridge (RGBA8888, UTF-8 text, KEY=VALUE\n context wire buffer)
  └── Single-threaded Rust Wasm Guest (v2/src/lib.rs)
        ├── Dynamic linear memory paging (__heap_base -> FB + Staging)
        ├── 32px Title Bar + App Home menu/drawer (wm.rs)
        ├── Input/result contract (input.rs), responsive size classes (layout.rs)
        ├── Semantic palette and shared chrome widgets (theme.rs, ui.rs, fmt.rs)
        ├── Zero-allocation 2D Software Rasterizer & Font Engine (fb.rs, font.rs, ldlt-fiveseven)
        └── Bundled Applications:
              ├── System (system.rs): FNV-1a build attestation, telemetry, test patterns
              ├── Calculator (calc.rs): Desk calculator with formatted numeric display
              ├── Minesweeper (mines.rs, ldlt-mines): 8x8 bitboard state machine
              └── Files & Preview (files.rs, code.rs): Two-panel finder, code syntax highlighting,
                  enriched context sidecars, captured web:// snapshots, and TTS readback
```

---

## 1. Architectural Highlights

### 1.1 Pure `#![no_std]` on `wasm32-unknown-unknown`
- Zero external runtime dependencies, zero standard library (`no_std`), and panic = abort.
- Compiles down to **~150 KiB** of Wasm bytecode (154,225 B locally; 156,187 B in the pinned Docker build).
- Linear memory is dynamically grown via `memory_grow` above `__heap_base` in `app_init(width, height)` to support dynamic resolutions ranging from mobile (`360x800`) to 1080p (`1920x1080`).

### 1.2 Upstream Host Decoding vs. Zero Static Bloat
- In v1, the Wasm binary was ~17.8 MiB because raw RGBA pixels were compiled in.
- In v2, no images, source samples, or documentation strings are baked into the Wasm binary.
- The JS hypervisor (`web/v2/host.js`) decodes PNGs into raw RGBA8888, parses XML, and fetches UTF-8 source code, staging them into designated guest linear memory buffers only when selected.
- Optional `web://` snapshots use a local capture service to load a page in headless Chromium and return raw source, post-load DOM, screenshot, text, and diagnostics. The guest still only receives text and RGBA8888; see [web-capture.md](web-capture.md).

### 1.3 Appliance Window Manager (`wm.rs`)
- **32px Title Bar**: `Home` (`[≡]`) and active-app menus, status, session clock.
- **App Home Drawer**: The `Home` menu's dropdown, using 1/10th scale preview tiles (`128x72`) plus a compact `Test Pattern` action that overlay the active surface without displacing client windows and close when an app launches.
- **Flat Maximized Surface**: Zero nested frame borders or redundant window chrome.

### 1.4 Deterministic Attestation (`build.rs`)
- At compile time, `v2/build.rs` computes an FNV-1a 64-bit digest across the entire `v2` source tree.
- Surfaced via the **System** app alongside target architecture, compiler version, and profile.

### 1.5 Standardized UI Core
- `theme.rs`: runtime semantic palette with ten built-in themes; apps draw sentinel tokens resolved by the framebuffer.
- `layout.rs`: shared `Rect`, `SizeClass` (`Compact` / `Medium` / `Full`), and metrics helpers.
- `ui.rs`: panel, toolbar, button, dock-tile, separator, and key/value-row widgets.
- `font.rs`: drawing API and scale/layout metrics for one font (`FiveSeven`, 5x7) with `Native` and `Smooth` render modes. Glyph tables, Unicode lookup, and smooth coverage masks come from the published `ldlt-fiveseven` 0.1.0 crate; scale is absolute (1x is the 5x7 base in both), and the smooth mask is generated lazily at the same physical size and cached in guest memory.
- `fmt.rs`: the single allocation-free numeric / date / size / title formatter.
- `input.rs`: `Key`, `Mods`, and `InputResult` (`0` noop, `1` changed, `2` snapshot, `3` TTS, `4` handled); the host only prevents browser defaults for consumed keys.
- `wm.rs` menu labels map to `Command` values, and `WmLayout` is shared by drawing and hit testing.
- Mouse and keyboard share one `Focus` state for the menu bar, dropdowns, Home drawer, and client controls; `hover` is pointer-only preview. See [v2-input.md](v2-input.md).
- Full-frame FNV hashing is on demand; the host samples telemetry hashes every 10 frames and always requests a fresh hash for snapshots.

---

## 2. Bundled Applications

| Application | Modules | Description |
|---|---|---|
| **System** | `system.rs` | System overview, hardware/build attestation, performance telemetry, a Fonts page with a 1x-8x selectable specimen and style ladder, icon galleries, the Theme page, and test patterns. |
| **Calculator** | `calc.rs` | Interactive desk calculator with integer/decimal entry, thousands grouping, and keyboard entry. |
| **Minesweeper** | `mines.rs` + `ldlt-mines` 0.1.0 | High-performance 8×8 bitboard engine (`u64` bitmasks for mines, flags, reveals) with SplitMix64 PRNG, RL observation tensor exports (`[f32; 64]`), and Classic/Shielded strike rules. |
| **Files & Preview** | `files.rs`, `code.rs` | Two-panel explorer (left folder navigation, right live preview) supporting wallpapers, general code samples, nested GitHub repo mounts (`gh://<owner>/<repo>/`), captured web snapshots (`web://<site>/`, four configured sites), syntax highlighting, context metadata, TTS, and host-mediated **Open in Browser** live tabs for `web://` and `gh://`. |
