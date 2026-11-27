# heartsim

**A 3-D heart electrophysiology and 12-lead ECG simulator for medical education, in Rust.**
Windows · macOS · Linux · web browser. Educational use only — not a medical device.

heartsim shows electrical activation spreading over a three-dimensional heart while the 12-lead ECG that activation produces
draws in real time. Learners change the physiology and see the consequences in both views at once; the strip and the colours
on the heart come from the same simulation step, so they can never disagree. Since 0.16.0 the same beats also produce
**heart sounds**: a phonocardiogram under the strip that can be heard, with gallops, clicks, murmurs, five listening sites, and
a trainer, a quiz and two tutorials for auscultation. Since 0.22.0 a **Tools** group holds 74 echocardiography calculators
and guideline decision tools, and since 0.23.0 the 3-D heart **beats**: its walls move on the same timing as the strip and the
sounds (a model of wall motion, the first phase of an echo simulator). Since 0.24.0 an **Echo** page puts a probe on the
chest and shows a simulated ultrasound image of that beating heart, with the standard views, M-mode, tissue Doppler and
calipers (a teaching model: no blood Doppler, and not reviewed by a clinician). Since 0.25.0 the 3-D heart can show a
**tricuspid valve** with leaflets and chordae: one open donor valve fitted to this heart, not reviewed by a clinician. Since
0.26.0 it can also show **mitral, aortic and pulmonary valves**: designed shapes, made by rule from published dimensions,
not a person's anatomy and not reviewed by a clinician.

![The Simulator tab](https://raw.githubusercontent.com/inalto/heartsim/master/docs/images/simulator-sinus.png)

## Start here

| | |
|---|---|
| **Try it in the browser** | https://inalto.github.io/heartsim/app/ (no export or file features, slower than the desktop build; heart sounds start after the first click) |
| **Install it** | https://github.com/inalto/heartsim/releases/latest — `.deb` / AppImage, `.msi` / setup `.exe`, universal `.dmg`. Unsigned: SmartScreen and Gatekeeper warn before the first run. |
| **Read the guide** | https://inalto.github.io/heartsim/ — user guide (tour of the window, rhythms, tutorials, quizzes, exports, EP lab, FAQ) and developer guide |
| **Before teaching with it** | [Known issues](Known-issues): what nobody has run on real hardware yet and the numbers that still need a clinician's check |

## Pages

* [Features](Features) — what each tab does, the heart sounds, the simulation tiers, the content that ships
* [Releases](Releases) — what each version added
* [Known issues](Known-issues) — limitations and open questions, and how to report a check
* [Contributing](Contributing) — building, tests, adding a rhythm without code, the rules of the repository

## Licence and origin

Code MIT OR Apache-2.0; shipped assets CC BY / CC0 / OFL only. heartsim is a clean-room implementation written from the
published literature, inspired by Epicardio Simulation, cardiacrhythmsim.com, ECGSIM and the open-source ECG axis trainer.
It contains no code, data or assets from any other simulator.
