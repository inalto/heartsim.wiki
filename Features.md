# Features

The window has eleven tabs. The simulation pages share a rhythm bar (rhythm picker, Restart, Run/Pause, sinus rate, AV block,
Mobitz II ratio, axis shift, QRS width, speed, the Pacemaker window) and the Export / Import button. The full description is in
the guide's [tour of the window](https://inalto.github.io/heartsim/user/ui-tour.html).

## The tabs

| Tab | What it does |
|---|---|
| **Simulator** | The 3-D heart coloured by membrane voltage, activation time or APD; layers for chambers, vessels, valve rings and torso; the heart-vector arrow and loop; the frontal-axis circle; one lead on paper or on a monitor sweep with calipers, wave letters and brackets; pause and scrub up to 60 s back; click to stimulate, shift-click to ablate; display filters and artefacts; the Therapy window (defibrillator, drugs), the ischaemia panel and the re-entry presets. |
| **12-Lead ECG** | All leads on one time base in 12 × 1, 6 × 2 or clinical 3 × 4 with a rhythm strip; Cabrera order; calipers in every cell; Save PNG. |
| **Heart Vector** | The cardiac dipole at the cursor and its loop over the last beat, frontal and horizontal planes. |
| **Axis Trainer** | Drag the axis on the circle and watch the six limb leads; the panel names the axis class and why. |
| **Axis Quiz** | The axis is hidden; find it from the leads. Guard bands keep the questions fair. |
| **Electrodes** | Move the ten electrodes on the torso, try preset misplacements, see which leads change; a detector explains the misplacement. |
| **Rhythm Quiz** | A strip without its name; pick the rhythm among the ones it is confused with; an explanation after every answer. |
| **Interval Drill** | Measure PR, QRS or QT with the calipers at 50 mm/s; graded against the simulator's own measurement. |
| **Tutorials** | Ten guided lessons (89 pages) that drive the simulator page by page, and three scripted patient cases with multiple-choice questions. |
| **EP Lab** | Catheters, electrograms, programmed stimulation and ablation in five procedures. |
| **Help** | A one-page summary. |

Settings: language (English, Italian), high-contrast theme, reduced motion, the monitor beep (desktop builds with audio).
About: version and the medical disclaimer, also shown once at first run.

## Simulation

Three engines, deterministic for a given scenario and seed, fixed-step, with no I/O or GPU calls; rendering interpolates and
never drives the simulation.

* **Tier 0 — timing engine and 12-lead synthesiser.** SA and AV nodes, His–Purkinje, escape rhythms, AV recovery curve,
  Mobitz II, accessory pathways, ectopic foci, pacing, drugs; a 12-lead synthesiser with P, QRS, T morphologies, ischaemia
  patterns, flutter and fibrillatory waves. Fast enough for any rhythm in real time.
* **Tier 1 — eikonal activation on the heart with a forward ECG.** Activation times over the cell cloud of the anatomy pack,
  action potentials by region, and a dipole forward model to the ten electrodes. This is what colours the heart.
* **Tier 2 — reaction–diffusion.** A phenomenological cell model (Aliev–Panfilov) on a voxel grid for re-entry: the persistent-AF
  preset, the EP lab's flutter circuit and pulmonary-vein isolation. CPU only, not real time on an ordinary laptop.

The anatomy is a procedural pack (spheres and tubes on literature dimensions) with landmarks for the conduction system, the
valve rings, the pulmonary-vein antrum and the catheter sites; a bake from open meshes is described in `docs/anatomy-pack.md`
but not yet done.

## Content

* **69 rhythm scenarios** (`assets/scenarios/*.ron`): sinus variants, SA exit block, sick sinus, every grade of AV block,
  bundle-branch and fascicular blocks, rate-dependent block, PACs and PVCs in every pattern, atrial tachycardia, junctional
  rhythms, AVNRT, AVRT, WPW (left and right), flutter 2:1 / 4:1 / variable, AF and pre-excited AF, VT, polymorphic VT, torsades,
  VF coarse and fine, AIVR, pacemaker rhythms and faults, STEMI in every territory, NSTEMI, evolving and old infarcts,
  pericarditis. Each carries an explanation, a "confused with" list, references and a golden ECG snapshot.
* **Five EP procedures** (`assets/scenarios/ep/`): baseline study, AVNRT with slow-pathway modification, left-lateral accessory
  pathway, typical flutter with a CTI line, AF with pulmonary-vein isolation.
* **One re-entry preset**: persistent AF on the detailed engine.
* **Ten tutorials** (basics, normal rhythm, cardiac axis, conduction abnormalities, AV blocks and bradycardias, atrial
  arrhythmias, SVT, WPW, ventricular arrhythmias, ischaemia and infarction) and **three patient cases**.

## Exports and command line

12-lead PDF, PNGs, CSV, WFDB record, the scenario file and a share bundle, from the Export window or from `heartsim-cli run`.
The CLI also validates scenarios, tutorials and cases, runs tutorials headless, and exports a case to openCARP (`export-opencarp`,
`import-vtk`, `validation-report`) for comparison with a scientific solver.

## Platforms

Native builds for Linux, Windows and macOS (wgpu on Vulkan, DirectX 12 or Metal); a WebAssembly build on WebGPU with a WebGL2
fallback, published at https://inalto.github.io/heartsim/app/.
