# Known issues

The full, maintained list is the guide page **Known limitations and open questions**:
https://inalto.github.io/heartsim/known-issues.html (source:
[docs/book/src/known-issues.md](https://github.com/inalto/heartsim/blob/master/docs/book/src/known-issues.md)).

In short, as of 0.6.0:

* **Nobody has run heartsim on a real screen.** Every test and screenshot was made headless under software rendering on a
  server without a display; Windows and macOS were exercised only by GitHub's runners. The browser version has not been opened
  in a real browser by a person, and the monitor beep has never been heard.
* **Several physiology numbers were cited from memory** or chosen so the strips meet textbook criteria: the EP lab's lesion
  time constant and temperature threshold, the AH/HV and ERP ranges, PPI − TCL limits, the torsades twist length, flutter and
  AF rates, Q- and T-wave teaching amplitudes. The tutorials contain clinical statements (pacing indications, AF cardioversion
  rules and energies, nitrates in RV infarction, STEMI thresholds) that a clinician should confirm.
* **The 0.6.0 anatomy is only half measured.** The heart's tilt in the thorax and the fascicle sites come from the literature,
  but the atria, caval veins and pulmonary veins were placed by hand (spherical chambers, 1–3 cm further left than in a
  patient), nobody has rotated the new pack in the 3-D view, and fascicular blocks still shift the axis far less than a
  textbook says (LAFB ≈ +17°, LPFB ≈ +35°). AF induction in the presets depends on a narrow stimulation window.
* **Approximations:** procedural anatomy rather than a real-heart mesh; the detailed (Tier 2) engine is CPU-only and not real
  time; flutter on the EP lab is a drawn circuit, not induced by pacing; no catheter dragging; torsades does not degenerate
  into VF; magnesium is not in the drug table; the rhythm analyser's thresholds are not validated on recorded ECGs.
* **The validation bridge has never been run with a real solver.**
* **Translation:** interface in English and Italian; tutorial and scenario texts English only.

## How to help

Check one item and open an issue at https://github.com/inalto/heartsim/issues with what you checked and what you found: a
reference, a measurement, a screenshot. The most useful checks right now are a session on a laptop with a GPU, a look at the
web app in each browser, and a read of the tutorials by a cardiologist.
