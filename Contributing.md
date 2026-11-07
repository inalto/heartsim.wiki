# Contributing

The repository's [CLAUDE.md](https://github.com/inalto/heartsim/blob/master/CLAUDE.md) is the contributor guide for people and
for coding agents alike. The short version:

## Rules that are not negotiable

1. **Clean room.** heartsim is written from the published literature (`docs/research/`). Nothing is copied from any other
   simulator: no meshes, textures, parameter tables, texts, icons, sounds or code. Only CC BY / MIT / BSD / Apache assets ship.
2. **Determinism.** The engines in `heartsim-sim` are deterministic for a scenario and a seed, fixed-step, free of I/O and GPU
   calls. Rendering interpolates; it never drives the simulation.
3. **One source of truth.** Beat timing comes from the timing engine's events; the strip and the colours on the heart are both
   derived from engine state, so they cannot disagree.
4. **Layering.** `core → geometry → sim → ecg → render → ui → io → app/cli`. Lower crates never depend on higher ones, and
   `core`, `geometry`, `sim`, `ecg` compile without wgpu or egui and on `wasm32`.
5. **Units in names:** `_ms`, `_mv`, `_mm`, `_bpm`, `_m_s`. Heart coordinates are millimetres, +x patient's left, +y cranial,
   +z anterior.
6. **Tests before done.** `cargo xtask ci` (fmt, clippy with pedantic warnings as errors, tests, `cargo deny`, spell-check)
   must pass. Golden-ECG snapshots live in `crates/heartsim-ecg/tests/` and `crates/heartsim-sim/tests/`.

## Building

* Rust is pinned in `rust-toolchain.toml`; the MSRV is 1.95.
* Linux needs `libxkbcommon-dev libwayland-dev libasound2-dev`.
* `cargo test -p heartsim-core -p heartsim-geometry -p heartsim-sim -p heartsim-ecg` runs the pure crates in a minute; the GUI
  crates take several minutes to build cold.
* Without a GPU, GUI tests and screenshots run under `xvfb-run` with Mesa's lavapipe (`WGPU_BACKEND=vulkan`).
* The browser build: `trunk build --release` in `crates/heartsim-web`; the guide: `mdbook serve docs/book`.

## Adding content without code

* **A rhythm:** one RON file in `assets/scenarios/`, with its explanation, the rhythms it is confused with and references, then
  `heartsim-cli validate-scenarios` and a golden snapshot. See
  [Adding a scenario](https://inalto.github.io/heartsim/dev/adding-a-scenario.html).
* **A drug:** a row in the drug table. See [Adding a drug](https://inalto.github.io/heartsim/dev/adding-a-drug.html).
* **A tutorial or case:** `assets/tutorials/` and `assets/cases/`, checked by `heartsim-cli run-tutorial` and `validate-cases`
  (format in `docs/tutorials.md`).

## Conventions

Edition 2024; public items carry a doc comment that states the physiology or the invariant; interface strings go through
`t!()` and live in `assets/locales/<lang>/*.ftl`; Conventional Commits (`feat(sim): …`, `fix(ui): …`).

## Where to start

The [known issues](Known-issues) page lists what needs a check by someone with a GPU, a browser or a cardiology textbook. Open an
issue with what you found, or a pull request against `master`.
