# AGENTS.md — Orientation & Grounding Map (`wasm-fb`)

Read this first to orient yourself in 30 seconds before touching code or launching subagents.

---

## 1. What This Project Is
**Test Appliance Orchestration Console (`wasm-fb`)** is a 100% client-side WebAssembly hypervisor and deterministic bare-metal framebuffer appliance, auto-deployed from `main` to static GitHub Pages (`https://wasm-fb.livive.net/`).

- **The Core Boundary (Host vs. Guest):**
  - **Guest (`v2/src/`, `#![no_std]` Rust → `.wasm`):** A pure, deterministic state machine with no DOM, no OS, no networking. It renders pixels into linear memory (`RGBA8888`), exposes TX/RX mailboxes for 2P games, and embeds its own `CARGO_PKG_VERSION` + `Source FNV-1a` checksum.
  - **Host (`web/`):** Browser-side hypervisor shell (`host.js`), Launchpad, AutoPilot trajectory runner, Multi-Res Snapshot Matrix (7 graphical viewports), and in-browser SQLite Match Broker (`Mode: Local`).
  - **Keep domains separate:** Guest build labels in `web/registry.json` describe *guest capabilities only*—never leak Host UI/UX changes into guest build metadata.

---

## 2. The Orientation Ladder (Where You Sit)
Do not get lost in the recursion ("hypervisor", "VM", "AutoPilot", "Minimax"):

1. **Jarad (Human in the Loop)** — Intent, architectural taste, final convergence.
2. **Project Manager / Main Orchestrator (You)** — Holds context, scopes work, enforces boundaries, mediates between Jarad and subagents.
3. **Subagents** —
   - *Browser QA Subagent:* Operates the live `<canvas>` UI and reports UX/telemetry.
   - *Engineer Subagent:* Always bootstrap in **read-only introspection mode** first (inspect files/tooling → reflect back open questions → converge with Jarad → green-light execution).
4. **Hypervisor & Orchestration Layer (`web/host.js`, AutoPilot, Broker)** — Runs statically in the browser (or with optional local sidecars).
5. **Appliance Inhabitants (`#![no_std]` Rust/Wasm)** — Deterministic state machines + Minimax AI inside a transparent glass box.

---

## 3. Generations, Routes & Versioning (`v0.x` SemVer)
| Route | Stack | Role |
| :--- | :--- | :--- |
| `/v1/` | C99 + Emscripten (~17.8 MiB) | Original media browser & utility kiosk (Clock, Calc, Calendar, Files, Preview) |
| `/v2/` | `#![no_std]` Rust (~157 KiB) | Frozen `v0.2.0` Window Manager baseline |
| `/` (Root) | `#![no_std]` Rust (~600 KiB) | Active v3 console: Build Registry, Checkers, Chess, 2P Minesweeper, AutoPilot, Multi-Res Matrix |

**Immutable Build Registry (`web/registry.json`):**
- `build-01 · v0.2.0` (`7ac8a67`) — Frozen 1P baseline (`web/builds/appliance-v2-7ac8a67.wasm`)
- `build-02 · v0.3.0+a` (`aea4b4b`) — 2P Mines + MP mailbox ABI (version-string backport: `appliance-v0.3.0a-aea4b4b.wasm`)
- `build-03 · v0.3.2+a` (`1634f51`) — Chess + Checkers + Minimax + 2P Broker (version-string backport: `appliance-v0.3.2a-1634f51.wasm`)
- `build-06 · v0.3.4+a` (`HEAD`) — Current guest (`web/build/appliance.wasm`, `v2/Cargo.toml` = `0.3.4+a`); game engines and FiveSeven glyph data now come from published crates
- `build-05 · v0.3.4` — Frozen previous guest (`web/builds/appliance-v0.3.4-0ec9994.wasm`)
- `build-04 · v0.3.3` — Frozen previous guest (`web/builds/appliance-v0.3.3-2eacacc.wasm`)

*(Note: URL-safe filenames omit `+`, while `Cargo.toml` uses SemVer build metadata `+a` so `System → About` matches truthfully.)*

**Published guest crates (crates.io, all 0.1.0):**
- `ldlt-mines` — Minesweeper state machine
- `ldlt-chess` — Chess rules and AI
- `ldlt-checkers` — Checkers rules and AI
- `ldlt-fiveseven` — FiveSeven glyph tables, Unicode lookup, and smooth coverage masks

Layout metrics/drawing (`font.rs`), icon tables/adapters (`glyph.rs`, `icon.rs`), the framebuffer (`fb.rs`), theme (`theme.rs`), UI (`ui.rs`), window manager (`wm.rs`), and apps remain local to `v2/`.

---

## 4. Local Dev & Optional Sidecars
- **Launch local console + LAN SSE Match Broker:**
  ```bash
  make serve-relay   # http://localhost:8080/ (also serves /v1/ and /v2/)
  ```
- **Rebuild Rust Wasm guest:**
  ```bash
  make v2            # compiles v2/ -> web/build/appliance.wasm (~3s)
  ```
- **Production (`wasm-fb.livive.net`) is 100% static:** Neither `services/broker/server.mjs` (LAN SSE relay) nor `services/web-capture` (`127.0.0.1:8787` Playwright sidecar) runs on GitHub Pages. Production automatically uses `Mode: Local` (in-browser broker) and pre-baked `web://` snapshots.
- **CI Note:** `.github/workflows/pages.yml` runs `test -s` existence checks on `site/builds/*.wasm`—update it whenever frozen binaries change.

---

## 5. Working Norms with Jarad
- **Introspection before mutation:** For non-trivial changes, inspect first, surface open questions/trade-offs, and converge before editing.
- **Test locally before committing:** Never `git commit` or `git push` until Jarad has tested locally on `http://localhost:8080/` and given the go-ahead.
- **Push back honestly:** If a trade-off has a real downside (e.g., provenance vs. convenience), state it clearly and quantify the cost.

---

## 6. Next Horizon (Where the Spiral Is Heading)
Pixels are a human-bandwidth codec; forcing GUIs into tiny viewports (`360×240`, `192×128`) or making AI agents OCR pixels is wasted bandwidth. Future work (`v0.4.x+`) builds on **Law 3 (Orthogonal Perspective Projection)** in `docs/v3-entangled-hypervisors.md`—keeping the `#![no_std]` Rust state machine pure while adding **parallel projections**:
1. **RGBA8888 Framebuffer** — 7 graphical viewports (Desktop/HD + Mobile) for humans.
2. **`80×24` Character TTY Buffer** — Dense operator/fleet view.
3. **Semantic Sidecar JSON** — Structured screen state + legal actions/moves for AI agents (zero OCR, zero coordinate math).
4. **Reproducible Provenance** — Pinned `rust-toolchain.toml` + `sha256` artifact verification in `registry.json` / CI.
