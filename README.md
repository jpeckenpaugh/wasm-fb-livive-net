<p align="center">
  <a href="https://www.livive.net/">
    <img src="docs/assets/livive-banner.png" alt="Livive — interactive portfolio of games, AI/ML, vision, language, and dev tools" width="100%">
  </a>
</p>

# wasm-fb-livive-net

A 100% client-side WebAssembly hypervisor for a deterministic bare-metal
framebuffer appliance — a `#![no_std]` Rust guest that draws every pixel into
linear memory, plus the browser shell that boots, drives, and records it.

[![CI](https://github.com/jpeckenpaugh/wasm-fb-livive-net/actions/workflows/ci.yml/badge.svg)](https://github.com/jpeckenpaugh/wasm-fb-livive-net/actions/workflows/ci.yml)
[![Pages](https://github.com/jpeckenpaugh/wasm-fb-livive-net/actions/workflows/pages.yml/badge.svg)](https://wasm-fb.livive.net/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](#license)

**▶ [Boot the console in your browser](https://wasm-fb.livive.net/)** — load a
build, open the Launchpad, watch AutoPilot fly a trajectory, and inspect the
multi-resolution snapshot matrix.

<p align="center">
  <a href="https://wasm-fb.livive.net/">
    <img src="docs/assets/demos/latest/demo.gif" alt="wasm-fb console demo: guest framebuffer, Launchpad, window manager, built-in apps, and AutoPilot trajectories" width="100%">
  </a>
</p>
<p align="center"><sub>Console demo · <a href="https://wasm-fb.livive.net/">Boot live</a> · <a href="https://www.livive.net/p/wasm-fb-livive-net/">Livive project page</a></sub></p>

## What it is

- **Pure software rendering.** The guest owns an `RGBA8888` framebuffer in
  linear memory; the host only forwards input and blits raw frames to Canvas.
  No WebGL, no DOM, no OS calls inside the appliance.
- **A real hypervisor shell.** `web/host.js` provides the Launchpad, build
  registry, `v0.x` SemVer routing (`/`, `/v1/`, `/v2/`), AutoPilot trajectory
  runner, and an in-browser SQLite match broker (`Mode: Local`).
- **Two guest generations.** A C11/Emscripten media-kiosk (`/v1/`, Clock, Calc,
  Calendar, Files, Preview) and a ~157 KiB `#![no_std]` Rust window manager
  (`/v2/`) with ten themes, smooth 2x–8x font upscaling, and system attestation.
- **Games and AI in the guest.** Chess, checkers, and 2P Minesweeper with
  mailbox ABI run on published `ldlt-chess`, `ldlt-checkers`, and `ldlt-mines`
  crates; FiveSeven glyph data comes from `ldlt-fiveseven`. All deterministic
  state machines with reproducible build provenance in `web/registry.json`.
- **Pixel-level tests.** Native C test binaries (`make test`) gate the Wasm v1
  artifacts, with Rust tests covering the v2 appliance; CI builds and smoke-tests
  the served site before Pages deploys.

## Quick start

```sh
# Native pixel + unit tests (no emsdk required)
make test

# Build both Wasm guests (v1 C11 via emcc, v2 Rust via wasm32-unknown-unknown)
make all

# Canonical containerized build and serve -> http://localhost:8080/
make serve
```

For fast local iteration on the static console and LAN relay:

```sh
make serve-relay   # http://localhost:8080/ serves /, /v1/, and /v2/
```

Default run, server, and appliance settings live in
[`config/default.toml`](config/default.toml).

## Documentation

| Doc | Contents |
| --- | --- |
| [Overview & architecture](docs/ABOUT.md) | guest/host boundary, orchestration console, build provenance |
| [Concept](docs/concept.md) | the framebuffer-in-Wasm premise and host contract |
| [v2 appliance](docs/v2-appliance.md) | `no_std` Rust window manager, host staging, attestation |
| [v2 input](docs/v2-input.md) | shared mouse/keyboard focus model and menu paths |
| [v2 smooth scaling](docs/v2-smooth.md) | 2x–8x coverage-mask upscaling ladder |
| [v2 themes](docs/v2-themes.md) | the ten runtime color themes |
| [Clock overlay](docs/clock.md) | seven-segment LCD clock, plus [calc](docs/calc.md), [code viewer](docs/code.md), [markdown](docs/markdown.md) |
| [Fonts](docs/fonts.md) | text renderers and coverage masks ([glyphs](docs/glyphs.md): FiveSeven, Icons32) |
| [Context, TTS & capture](docs/context-and-tts.md) | GitHub mounts, `.context.xml`, Web Speech bridge ([web capture](docs/web-capture.md)) |
| [Entangled hypervisors](docs/v3-entangled-hypervisors.md) | trajectory branching and multi-instance protocol manifesto |
| [Roadmaps](docs/PLAN_MULTI_VM_AUTOPILOT.md) | AutoPilot actor matrix ([GitHub/context plan](docs/PLAN_GITHUB_AND_CONTEXT.md)) |

## Project layout

```
src/        v1 C11 guest (framebuffer, LCD, apps, fonts)
v2/         v2 #![no_std] Rust appliance, Icons32 art, build script, ldlt-* crate dependencies
web/        browser hypervisor shell, registry, builds, themes
docs/       architecture notes, plans, and demo assets
assets/     baked-in gallery images for the v1 kiosk
demo/       sample source files embedded by the code viewer
gh/         vendored GitHub context mounts (mines, checkers, games)
services/   LAN SSE match broker + Playwright web-capture sidecar
tools/      asset, font, glyph, and demo generation scripts
tests/      native C test suites (pixels, LCD, clock, calc, code)
docker/     build and serve images
config/     default server and appliance settings
rendered/   checked-in framebuffer reference renders
```

## License

Licensed under the [MIT License](LICENSE).

-----

[![Mapped by AI-Atlas](https://getaiatlas.com/api/badge/jpeckenpaugh/wasm-fb-livive-net)](https://getaiatlas.com/projects/jpeckenpaugh/wasm-fb-livive-net)
