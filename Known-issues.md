# Known issues

The full, maintained list is the guide page **Known limitations and open questions**:
https://inalto.github.io/heartsim/known-issues.html (source:
[docs/book/src/known-issues.md](https://github.com/inalto/heartsim/blob/master/docs/book/src/known-issues.md)).

In short, as of 0.25.0:

* **Nobody has run heartsim on a real screen.** Every test and screenshot was made headless under software rendering on a
  server without a display; Windows and macOS were exercised only by GitHub's runners. The browser version has not been opened
  in a real browser by a person, and the monitor beep has never been heard.
* **Nobody has heard the heart sounds.** The build server has no sound device, so the sounds, the desktop latency and its
  default sync offset, the browser's click-to-start behaviour, the small-speaker mode and the sound-check tones were verified
  only as numbers. No clinician has listened to a scenario. Every loudness, pitch, envelope, site gain and chest-piece curve
  is a designed value; a few timing rules (mitral regurgitation running through A2, the silent gap after S1 in severe aortic
  stenosis) could not be confirmed on a primary source. The seven real recordings were trimmed by waveform, not by ear, so a loop may click at its joint.
* **Nobody has compared the wall motion with a real echocardiogram.** It is a kinematic model with many designed parameters
  (contraction timing, filling phases, the shape of the movement); no clinician has reviewed its look or its read-outs. There
  are valve leaflets only for the tricuspid valve (below), no pressure or flow, no right-ventricular volume and no enlarged or thickened chambers. One small fold
  of the right-ventricular surface can appear briefly in LBBB, and thin walls can slip a few millimetres against their
  neighbours. One evaluation costs about 18 ms on one core of the build server; its cost in the browser has not been measured.
* **No clinician or sonographer has reviewed the echo simulator.** The image, the standard views and their scores, and the
  measurement conventions follow the ASE 2019 guideline as the authors read it. The speckle, the leaflets, the papillary
  muscles and the band round the Doppler curve are designed. The model's own values are low for a clinical reader (fractional
  shortening about 20 %, tricuspid S' 8.6 cm/s). There is no blood Doppler. On the build server the M-mode trace cannot keep
  real time (one column costs about 34 ms against a 25 ms step); *Settings → Faster M-mode trace* halves its cost, and faster
  hardware and the browser have not been measured. Narrow windows (below 700 px) were checked on screenshots only.
* **The tricuspid valve is one donor's valve on another heart.** Its leaflets come from Texas TriValve 1.1 and were scaled
  and warped onto this heart's annulus; nobody has compared the result with a real valve, and nobody has seen it in a running
  app, on a real GPU or in a browser. It moves through seven shapes of a simulated load sequence and snaps the last part of
  the way shut. This heart has no right-ventricular papillary muscles, so some chordae origins were moved up to 13.8 mm to
  reach a wall. The open septal leaflet lies up to 0.6 mm into the septum. The other three valves have no leaflets in 3-D.
* **No clinician has reviewed the echo calculators.** 49 of 74 were checked against the primary guideline or paper during the
  work; the other 25 show the arithmetic only, without grading. They are a study aid, not a clinical tool.
* **Several physiology numbers were cited from memory** or chosen so the strips meet textbook criteria: the EP lab's lesion
  time constant and temperature threshold, the AH/HV and ERP ranges, PPI − TCL limits, the torsades twist length, flutter and
  AF rates, Q- and T-wave teaching amplitudes. The tutorials contain clinical statements (pacing indications, AF cardioversion
  rules and energies, nitrates in RV infarction, STEMI thresholds) that a clinician should confirm.
* **Anatomy.** Since 0.8.0 the default pack is baked from open CT-derived meshes and the engines were re-tuned for it; what
  remains (for example the QS complex in V4) is on the guide page.
* **Approximations:** the detailed (Tier 2) engine is CPU-only and not real
  time; flutter on the EP lab is a drawn circuit, not induced by pacing; no catheter dragging; torsades does not degenerate
  into VF; magnesium is not in the drug table; the rhythm analyser's thresholds are not validated on recorded ECGs.
* **The validation bridge has never been run with a real solver.**
* **Translation:** interface in English and Italian; tutorial and scenario texts English only.

## How to help

Check one item and open an issue at https://github.com/inalto/heartsim/issues with what you checked and what you found: a
reference, a measurement, a screenshot. The most useful checks right now are a session on a laptop with a GPU, a look at the
web app in each browser, a read of the tutorials by a cardiologist, and someone who auscultates listening to each heart-sound
scenario at each site.
