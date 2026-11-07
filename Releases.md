# Releases

Installers for every version are on the [releases page](https://github.com/inalto/heartsim/releases); the full list of changes
is [CHANGELOG.md](https://github.com/inalto/heartsim/blob/master/CHANGELOG.md). The browser version at
https://inalto.github.io/heartsim/app/ always follows `master`.

| Version | Date | What it added |
|---|---|---|
| **0.7.0** | 2026-11-07 | The 3-D view opens on a right anterior oblique so the tilted heart reads as a heart; the row of tabs becomes a one-line menu bar (Menu with the pages and their shortcuts, Export / Import, Settings, About) with the version in view; an update check at start that names a newer GitHub release with a link (off in Settings, never downloads). |
| **0.6.0** | 2026-11-07 | The missing wave types on the strip (flutter 2:1 / 4:1 / variable, AF with f waves, pre-excited AF, coarse and fine VF, torsades, polymorphic VT, infarct evolution with Q waves and T inversion) with 14 scenarios and 17 tutorial pages; the first-run disclaimer and About window; ECG display filters and artefacts; axis-quiz guard bands, the Interval Drill tab and explanations after every quiz answer; the monitor beep; the forward-model geometry work on the anatomy pack (R-wave progression, atria and veins at anatomical levels); the known-issues page, this wiki and new screenshots. |
| **0.5.0** | 2026-11-06 | Education content: 55 scenarios, ten tutorials, three patient cases; the cardiac EP lab (catheters, electrograms, programmed stimulation, ablation, five procedures); the browser version published on GitHub Pages. |
| **0.4.0** | 2026-11-05 | The re-entry framework with a persistent-AF preset; localisation (Italian) and accessibility settings; the WebAssembly build; the validation bridge to openCARP. |
| **0.3.0** | 2026-11-04 | The Tier-1 and Tier-2 engines, the forward ECG, the clinical pages (12-lead, heart vector, electrodes), the rhythm library, pacing, therapy, tutorials and exports. |
| **0.2.0** | 2026-11-01 | First tagged release: the foundation, the timing engine, the anatomy pipeline and packaging. |

Versions are SemVer and the project is pre-1.0: file formats carry a `format_version` and old scenario files keep loading,
but the API of the crates may change between minor versions.
