[![livive.net](docs/assets/livive-banner.png)](https://www.livive.net/)

# wasm-fb-livive-net

A pure software-rendered WebAssembly framebuffer appliance (C11/Emscripten v1 and Rust `wasm32-unknown-unknown` v2) with a minimal HTML5 canvas shell, built-in desktop utilities, and native pixel-level tests.

- **Live App:** [wasm-fb.livive.net](https://wasm-fb.livive.net/)
- **Project Showcase:** [livive.net/#project=wasm-fb-livive-net](https://www.livive.net/#project=wasm-fb-livive-net)

[![wasm-fb live demo](docs/assets/demos/latest/demo.gif)](https://wasm-fb.livive.net/)

## Quick Start

```sh
# Build and run native pixel/unit tests
make test

# Build WASM (v1 + v2)
make all

# Containerized build & serve
docker compose up --build
```

Default run, server, and appliance settings live in [`config/default.toml`](config/default.toml).

## Subsystem Map

| Area | Documentation |
| :--- | :--- |
| Overview & Architecture | [`docs/ABOUT.md`](docs/ABOUT.md), [`docs/concept.md`](docs/concept.md) |
| v2 Rust Appliance & Input | [`docs/v2-appliance.md`](docs/v2-appliance.md), [`docs/v2-input.md`](docs/v2-input.md), [`docs/v2-smooth.md`](docs/v2-smooth.md), [`docs/v2-themes.md`](docs/v2-themes.md) |
| Built-in Apps | [`docs/clock.md`](docs/clock.md), [`docs/calc.md`](docs/calc.md), [`docs/code.md`](docs/code.md), [`docs/markdown.md`](docs/markdown.md) |
| Fonts & Glyphs | [`docs/fonts.md`](docs/fonts.md), [`docs/glyphs.md`](docs/glyphs.md) |
| Context, TTS & Capture | [`docs/context-and-tts.md`](docs/context-and-tts.md), [`docs/web-capture.md`](docs/web-capture.md) |
| Planning & Roadmap | [`docs/PLAN_GITHUB_AND_CONTEXT.md`](docs/PLAN_GITHUB_AND_CONTEXT.md), [`docs/PLAN_MULTI_VM_AUTOPILOT.md`](docs/PLAN_MULTI_VM_AUTOPILOT.md), [`docs/v3-entangled-hypervisors.md`](docs/v3-entangled-hypervisors.md) |

## Provenance

The Minesweeper AI-mode integration in `gh/mines-sm` / `gh/mines-livive-net` originates from the standalone Minesweeper AI-mode repository: [`jpeckenpaugh/mines-livive-net`](https://github.com/jpeckenpaugh/mines-livive-net) (`mine-sm`).

-----

[![Mapped by AI-Atlas](https://getaiatlas.com/api/badge/jpeckenpaugh/wasm-fb-livive-net)](https://getaiatlas.com/projects/jpeckenpaugh/wasm-fb-livive-net)
