# Features

The window has fifteen pages in four groups (Explore, Practise, Learn, Tools); on a narrow window the tabs become four group menus. The simulation pages share a rhythm bar (rhythm picker, Restart, Run/Pause, sinus rate, AV block,
speed, the Pacemaker and Therapy windows, and an Adjust row for sinus rate, AV block, Mobitz II ratio, axis shift and QRS width) and the Export / Import button. The full description is in
the guide's [tour of the window](https://inalto.github.io/heartsim/user/ui-tour.html).

## The tabs

| Tab | What it does |
|---|---|
| **Simulator** | The 3-D heart, beating (wall motion with an LVEF, volume, MAPSE and TAPSE read-out; since 0.23.0) and coloured by membrane voltage, activation time or APD; layers for chambers, vessels, valve rings and torso; the heart-vector arrow and loop; the frontal-axis circle; one lead on paper or on a monitor sweep with calipers, wave letters and brackets; pause and scrub up to 60 s back; click to stimulate, shift-click to ablate; the heart-sound lane and its listening site (Display popup); display filters and artefacts; the Therapy window (defibrillator, drugs), the ischaemia panel and the re-entry presets. |
| **12-Lead ECG** | All leads on one time base in 12 × 1, 6 × 2 or clinical 3 × 4 with a rhythm strip; Cabrera order; calipers in every cell; Save PNG. |
| **Echo** | Since 0.24.0. A transthoracic probe on the figure, a simulated ultrasound sector or an anatomical cross-section of the beating heart, the standard views with a score and a self-test, M-mode, tissue Doppler and calipers. See [below](#the-echo-simulator-0240). |
| **Heart Vector** | The cardiac dipole at the cursor and its loop over the last beat, frontal and horizontal planes. |
| **Axis Trainer** | Drag the axis on the circle and watch the six limb leads; the panel names the axis class and why. |
| **Axis Quiz** | The axis is hidden; find it from the leads. Guard bands keep the questions fair. |
| **Electrodes** | Move the ten electrodes on a full human figure (whole body or chest view), limbs included, try preset misplacements, see which leads change; a detector explains the misplacement. |
| **Rhythm Quiz** | A strip without its name; pick the rhythm among the ones it is confused with; an explanation after every answer. |
| **Interval Drill** | Measure PR, QRS or QT with the calipers at 50 mm/s; graded against the simulator's own measurement. |
| **Sound Trainer** | Twenty-two single findings (S1 and S2, the splits, S3, S4, clicks, the opening snap, each murmur, the rub) as looping clips with a listen counter, half speed, site and chest piece, breath-hold, and four contrast pairs switched at the same point of the cycle. Six findings also have a real recording (CC0 / CC BY 2.0, credited on screen). |
| **Auscultation Quiz** | A looping clip with the trace and the name hidden: tick what you hear first, then choose the diagnosis; features and diagnoses are scored separately. |
| **Tutorials** | Thirteen guided lessons that drive the simulator page by page, and three scripted patient cases with multiple-choice questions. |
| **EP Lab** | Catheters, electrograms, programmed stimulation and ablation in five procedures. |
| **Echo calculators** | Tools group (0.22.0). A searchable catalogue of 74 calculators and guideline decision tools for adult transthoracic echocardiography and ultrasound physics. Inputs with units and plausible ranges, the live result, the formula with the numbers substituted, the criterion each finding meets, the reference with table and page, a worked example, and a badge: *verified* (49) or *formula only* (25). Typed values are never stored. |
| **Help** | A one-page summary. |

Settings: language (English, Italian), theme (system / light / dark), high contrast, reduced motion, the monitor beep, heart-sound
volume and sync offset, small-speaker mode, the torso picture's opacity, the update check.
About: version and the medical disclaimer, also shown once at first run.

## Heart sounds

Synthesised from the same timing-engine events as the ECG, so the sound, the trace and the strip cannot disagree. They are a
**model, not recordings**, and say so on screen; since 0.21.0 the Sound Trainer also offers seven short real recordings beside it.

* **The lane.** *Heart sounds* in the strip's Display popup draws a phonocardiogram under the strip with S1/S2 labels (A2/P2
  when split, S3, S4, OS, clicks). S1 follows the QRS and grows louder with a short PR; the S2 split follows the breathing and
  the order of ventricular activation (wide in RBBB, paradoxical in LBBB and RV pacing, fixed with an atrial septal defect).
* **Audio.** Desktop (0.17.0) and browser (0.18.0, after the first click). The picture is delayed to stay in step with the
  sound; slow motion re-synthesises the sounds at their true pitch; a paused strip plays from the cursor.
* **Extra sounds and murmurs (0.19.0).** S3, S4, summation gallop, ejection and mid-systolic clicks, opening snap, pericardial
  rub, and the murmurs of aortic stenosis and regurgitation, mitral stenosis, regurgitation and prolapse, tricuspid
  regurgitation, pulmonary stenosis, ventricular and atrial septal defects and the innocent murmur, in three severities.
* **Where and how you listen.** Aortic, pulmonic, Erb's point, tricuspid and mitral sites (or an overview mix), chosen in the
  Display popup or on a chest drawing; bell or diaphragm; the valve rings on the 3-D heart flash with their sounds.
* **Teaching tools (0.20.0).** The Sound Trainer, the Auscultation Quiz, two tutorials with a sound check, a breath-hold
  (end-expiration or peak inspiration), a small-speaker mode that shifts low sounds up (labelled as altered), WAV export.

Every loudness, pitch and envelope is a designed value; timings follow the cited literature. See [Known issues](Known-issues).

## The beating heart (0.23.0)

The walls of the 3-D heart move, timed by the same events as the ECG, the colours and the sounds. Each region shortens after
its own activation for about as long as its action potential; the valve times that place the heart sounds bound ejection and
filling. It is a **kinematic model of wall motion, not electromechanics**: no pressure, no flow, no Doppler, and no clinician
has compared it with a real echocardiogram.

* **What it shows.** Sinus rhythm: the base descending toward the apex, the walls thickening, the left ventricle twisting.
  LBBB: a small septal flash. An early premature beat: no ejection, and a stronger beat after the pause. AF: no atrial kick
  and an ejection fraction that changes from beat to beat. Complete AV block: the atria on their own clock. Ischaemia: the
  territory moves less and the LVEF falls. VF and asystole: no organised motion.
* **Controls.** A *Wall motion* switch (on by default, off with reduced motion), an *Exaggeration* slider (0.5× to 1.5×) and a
  read-out card with LVEF, LV end-diastolic and end-systolic volume, MAPSE and TAPSE, each labelled *model*.
* Guide page: [The beating heart](https://inalto.github.io/heartsim/user/wall-motion.html).

### The tricuspid valve layer (0.25.0)

*Anatomy and camera → Tricuspid valve* (off by default, saved with the preferences) shows a tricuspid valve with three
leaflets and their chordae. It is the healthy valve of Texas TriValve 1.1 (Mathur et al., *Engineering with Computers* 2022,
doi:10.1007/s00366-022-01659-w, CC BY 4.0), scaled and warped onto this heart's tricuspid annulus.

* It replaces the flat tricuspid disc, follows the wall motion, and opens and shuts on the same valve timing as the heart
  sounds. It is easiest to see with the right ventricle or atrium cut or translucent.
* The Echo page's tricuspid leaflets are the same mesh. The mitral, aortic and pulmonary valves have designed leaflets since
  0.26.0 (below).
* It is **one donor's valve fitted to another heart**, moved through seven shapes of a simulated load sequence, not a timed
  recording. No clinician has reviewed it.

### The mitral, aortic and pulmonary valve layers (0.26.0)

*Anatomy and camera → Mitral valve*, *Aortic valve* and *Pulmonary valve* (off by default, saved with the preferences) show
leaflets for the other three valves. They are **designed shapes**: heartsim generates each one by rule, from published
dimensions, on this heart's own valve rings. They are not a person's anatomy, not taken from any model or image, and no
clinician has reviewed them. No lesion is implied.

* **Mitral.** An anterior leaflet and a posterior leaflet with three scallops, two commissures and twelve chordae to the two
  papillary muscle sites (lengths from Tarkiainen 2016, scallops and commissures from Ranganathan 1970). The shut leaflets
  are designed to overlap by 8 mm; on this heart's ring they reach about 5.7 mm at their centres. The valve shuts with no gap.
* **Aortic.** Three cusps (non-coronary, left coronary, right coronary; named from the neighbouring chambers, because the
  heart has no coronary openings). Heights from Izawa 2021, Ishida 2026 and De Kerchove 2018.
* **Pulmonary.** Three cusps named by position (posterior, left anterior, right anterior; Lis 2023).
* Each replaces its flat disc, follows the wall motion, and opens and shuts on the same valve timing as the heart sounds.
  The Echo page images the same leaflets.
* The **pulmonary trunk is 20 mm longer** than the dataset's stub, as a designed straight tube, so the pulmonary cusps have
  room. It is the only designed part of the heart's drawn walls.
* Every source and every designed value is in
  [the research note](https://github.com/inalto/heartsim/blob/master/docs/research/designed-valve-leaflets.md). Guide page:
  [The beating heart](https://inalto.github.io/heartsim/user/wall-motion.html).

## The echo simulator (0.24.0)

The **Echo** page images the beating heart with a transthoracic probe. Everything on it is derived from the model's own
anatomy and motion; nothing comes from a recording or an echo dataset. It teaches where to put the probe and how to measure,
on a model: **no clinician or sonographer has reviewed it**.

* **Probe.** Four windows (parasternal, apical, subcostal, suprasternal); slide, tilt, rock and rotate by drag, handles,
  sliders or keys; depth and sector width. The sector is drawn in the 3-D heart, and "No contact" shows where the beam misses
  the skin.
* **Image.** A simulated ultrasound sector (attenuation, reflection at tissue boundaries, shadowing behind rib and lung,
  speckle that moves with the tissue), a coloured anatomical cross-section with a legend, or both. Designed valve leaflets and
  papillary muscles open and close on the engine's valve times.
* **Views.** Fifteen standard views, each with a geometric score of how close the probe is, hints, a checklist, a self-test
  and tutorial 13, *Echo: the standard views*.
* **Measure.** M-mode on a cursor line with the ECG lead on the same clock; tissue Doppler at the septal and lateral mitral
  and the lateral tricuspid annulus, angle shown and not corrected; calipers for distance, area, depth, time, slope and
  velocity. A named measurement is compared with the model's own value and can be sent to the echo calculators.
* **Not there, on purpose.** No blood Doppler of any kind (the model has no flow), no angle correction, no strain, no report.
* Guide pages: [The Echo page](https://inalto.github.io/heartsim/user/echo.html),
  [Standard views](https://inalto.github.io/heartsim/user/echo-views.html),
  [Measuring on the echo](https://inalto.github.io/heartsim/user/echo-measuring.html).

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

The default anatomy pack is baked from open CT-derived meshes (the Rodero et al. 2021 average heart and the KCL torso, both
CC BY 4.0) with landmarks for the conduction system, the valve planes, the pulmonary-vein antrum and the catheter sites; the
Torso layer draws a standing human figure.

## Content

* **84 scenarios** (`assets/scenarios/*.ron`): sinus variants, SA exit block, sick sinus, every grade of AV block,
  bundle-branch and fascicular blocks, rate-dependent block, PACs and PVCs in every pattern, atrial tachycardia, junctional
  rhythms, AVNRT, AVRT, WPW (left and right), flutter 2:1 / 4:1 / variable, AF and pre-excited AF, VT, polymorphic VT, torsades,
  VF coarse and fine, AIVR, pacemaker rhythms and faults, STEMI in every territory, NSTEMI, evolving and old infarcts,
  pericarditis, and fifteen heart-sound scenarios (gallops and valve lesions, in their own group of the picker and kept out of
  the ECG quizzes). Each carries an explanation, a "confused with" list, references and a golden ECG snapshot.
* **Five EP procedures** (`assets/scenarios/ep/`): baseline study, AVNRT with slow-pathway modification, left-lateral accessory
  pathway, typical flutter with a CTI line, AF with pulmonary-vein isolation.
* **One re-entry preset**: persistent AF on the detailed engine.
* **Twelve tutorials** (basics, normal rhythm, cardiac axis, conduction abnormalities, AV blocks and bradycardias, atrial
  arrhythmias, SVT, WPW, ventricular arrhythmias, ischaemia and infarction, heart sounds, murmurs) and **three patient cases**.

## Exports and command line

12-lead PDF, PNGs, CSV, WFDB record, the heart sounds as a WAV file, the scenario file and a share bundle, from the Export window or from `heartsim-cli run`.
The CLI also validates scenarios, tutorials and cases, runs tutorials headless, computes any echo calculator (`calc list`, `calc <id> input=value …`), and exports a case to openCARP (`export-opencarp`,
`import-vtk`, `validation-report`) for comparison with a scientific solver.

## Platforms

Native builds for Linux, Windows and macOS (wgpu on Vulkan, DirectX 12 or Metal); a WebAssembly build on WebGPU with a WebGL2
fallback, published at https://inalto.github.io/heartsim/app/. The desktop build checks for a newer release at start and can download
and start its installer.
