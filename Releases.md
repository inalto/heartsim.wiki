# Releases

Installers for every version are on the [releases page](https://github.com/inalto/heartsim/releases); the full list of changes
is [CHANGELOG.md](https://github.com/inalto/heartsim/blob/master/CHANGELOG.md). The browser version at
https://inalto.github.io/heartsim/app/ always follows `master`.

| Version | Date | What it added |
|---|---|---|
| **0.23.0** | 2026-11-23 | The beating heart (echo simulator, phase 1): the 3-D heart contracts on the engine's own timing, so the motion, the ECG, the colours and the heart sounds agree. Base descent, wall thickening and left-ventricular twist in sinus rhythm; the septal flash of LBBB; no ejection from an early premature beat; no atrial kick and a beat-to-beat ejection fraction in AF; a hypokinetic territory in ischaemia. A *Wall motion* switch, an *Exaggeration* slider and a read-out card (LVEF, LV volumes, MAPSE, TAPSE, labelled *model*). A kinematic model, not electromechanics. |
| **0.22.0** | 2026-11-22 | Echo calculators: a fourth group, **Tools**, with 74 calculators and guideline decision tools for echocardiography (valves, filling pressures and diastolic function, ventricles, right heart, pericardium, shunts, prosthetic valves, ultrasound physics). Each shows the formula with the numbers substituted, the criterion met and its primary source; 49 are verified against the guideline or paper, 25 are formula only. Also `heartsim-cli calc`. |
| **0.21.0** | 2026-11-22 | Real reference recordings in the Sound Trainer: normal heart sounds (James Heilman, CC0) and six paediatric clips from Kudriavtsev, Polyshchuk and Roy 2007 (CC BY 2.0): innocent murmur, mitral valve prolapse, aortic stenosis, pulmonary stenosis, ventricular septal defect. A *Real recording* button beside the finding, with the credit on screen. |
| **0.20.0** | 2026-11-21 | Teaching auscultation: the Sound Trainer (22 findings as looping clips, listen counters, contrast pairs), the Auscultation Quiz (features first, then diagnosis), tutorials 11 *Heart sounds* and 12 *Murmurs* with a sound check, a breath-hold, a small-speaker mode, WAV export of the heart sounds.  |
| **0.19.0** | 2026-11-21 | Extra heart sounds and murmurs: S3, S4, clicks, opening snap, rub and ten valve lesions in three severities, with 15 new scenarios; five listening sites, bell and diaphragm, a chest drawing with clickable sites, valve rings that flash with their sounds. |
| **0.18.0** | 2026-11-21 | Heart sounds in the browser through Web Audio, started by the first click and compensated for the output latency. |
| **0.17.0** | 2026-11-21 | Audible heart sounds on desktop: *Play heart sounds*, volume, a sync offset with *Check sync*, slow motion at true pitch, play from the cursor when paused. |
| **0.16.0** | 2026-11-21 | The heart-sound lane (silent): S1 and S2 from the same engine events as the ECG, with the respiratory and bundle-branch splits. Pages grouped as Explore / Practise / Learn, a one-row rhythm bar with an Adjust row, a Display popup for the strip, and many per-page design fixes. |
| **0.15.0** | 2026-11-20 | Electrodes can be dropped anywhere on the figure's limbs and every marker is drawn on the skin. |
| **0.14.0** | 2026-11-20 | Electrodes are dragged on the full human figure; the HeartSim icon on Windows. |
| **0.13.0** | 2026-11-19 | The Torso layer draws a standing human figure (display only; the ECG is unchanged). |
| **0.12.0** | 2026-11-10 | A theme button (system / light / dark), light 3-D views, a see-through heart at start, a layout that narrows to phone widths. |
| **0.11.0** | 2026-11-09 | The 3-D heart draws only the 24 parts of the Rodero et al. 2021 mesh, nothing designed. |
| **0.10.0** | 2026-11-09 | A torso picture behind the limb leads in the frontal-axis panel. |
| **0.9.0** | 2026-11-09 | In-app update: download, verify and start this system's installer from the new-release bar. |
| **0.8.0** | 2026-11-08 | The default anatomy pack is baked from open CT-derived meshes (Rodero 2021 average heart, KCL torso 1, both CC BY 4.0) with the engines re-tuned for it (`cargo xtask bake-anatomy`); the frontal QRS-axis panel is redesigned (coloured class sectors that name themselves on hover, degree pills, a shadowed draggable arrow, Measured-axis and Interpretation cards) and one light/dark palette is applied across the app. Known limitations (V4 QS, organised AF) are on the known-issues page. |
| **0.7.2** | 2026-11-08 | Patch (0.7.1 was tagged with the same content but its packages failed to build, so it has no release): the installers now ship the `assets/` tree (anatomy pack, rhythms, tutorials, cases) — up to 0.7.0 an installed heartsim showed a placeholder sphere; `heartsim --assets-dir` and a red bar in the app say where the assets were (not) found. The menu is a hamburger at the right with a Theme entry (system / light / dark). |
| **0.7.0** | 2026-11-07 | The 3-D view opens on a right anterior oblique so the tilted heart reads as a heart; the row of tabs becomes a one-line menu bar (Menu with the pages and their shortcuts, Export / Import, Settings, About) with the version in view; an update check at start that names a newer GitHub release with a link (off in Settings, never downloads). |
| **0.6.0** | 2026-11-07 | The missing wave types on the strip (flutter 2:1 / 4:1 / variable, AF with f waves, pre-excited AF, coarse and fine VF, torsades, polymorphic VT, infarct evolution with Q waves and T inversion) with 14 scenarios and 17 tutorial pages; the first-run disclaimer and About window; ECG display filters and artefacts; axis-quiz guard bands, the Interval Drill tab and explanations after every quiz answer; the monitor beep; the forward-model geometry work on the anatomy pack (R-wave progression, atria and veins at anatomical levels); the known-issues page, this wiki and new screenshots. |
| **0.5.0** | 2026-11-06 | Education content: 55 scenarios, ten tutorials, three patient cases; the cardiac EP lab (catheters, electrograms, programmed stimulation, ablation, five procedures); the browser version published on GitHub Pages. |
| **0.4.0** | 2026-11-05 | The re-entry framework with a persistent-AF preset; localisation (Italian) and accessibility settings; the WebAssembly build; the validation bridge to openCARP. |
| **0.3.0** | 2026-11-04 | The Tier-1 and Tier-2 engines, the forward ECG, the clinical pages (12-lead, heart vector, electrodes), the rhythm library, pacing, therapy, tutorials and exports. |
| **0.2.0** | 2026-11-01 | First tagged release: the foundation, the timing engine, the anatomy pipeline and packaging. |

Versions are SemVer and the project is pre-1.0: file formats carry a `format_version` and old scenario files keep loading,
but the API of the crates may change between minor versions.
