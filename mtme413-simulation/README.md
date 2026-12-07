# MTME 413 — ANS Simulation Lab V2

Interactive academic simulation of the 48 anonymous assignment scenarios. Defaults to scenario 04, 19:15 LT, water density 1015 → 1004 kg/m³.

## Open

Download index.html from GitHub and open in a modern browser. The app is self-contained and does not need a server, dependencies or external scripts. Optional chart image is loaded locally only.

To publish as a regular GitHub Pages website: repository Settings → Pages → Deploy from a branch → mtme413-simulation / (root) → Save. The application path is /-brahimm/mtme413-simulation/. Pages must be enabled by a repository administrator; this repo update does not itself enable Pages.

## Features

- 48 numbered trigger cases, adjustable timestamp and playback rate, editable baseline data.
- Piecewise route animation, current compensation, XTD, wheel-over reference points and look-ahead cone.
- Synthetic depth cells change classification as safe depth changes; optional chart image and four waypoint calibration.
- Before/after vertical cross-section, complete numerical trace table, conditional decision trace, output commands and alarms, bridge equipment and sensor contingency.
- Export trace CSV and print proof.

## Regression reference (27 m reference sounding)

| Variable | Before | Density trigger |
|---|---:|---:|
| Density kg/m³ | 1015 | 1004 |
| Final Net UKC m | 15.81126 | 15.69818 |
| Dynamic draft m | 10.20800 | 10.32108 |
| Company safety depth m | 10.61574 | 10.72882 |
| CATZOC-adjusted safe chart depth m | 11.85280 | 11.96818 |

UKC loss = 0.11308 m. Numerical engine checked against all 48 cases.

## Boundaries

Educational only. No real ENC geometry or live control. Synthetic cells are not measured chart depths. 27 m is a reference sounding, not confirmed swept corridor minimum. Tide, constant current, pressure reference, heel and pilot dwell are assumptions. Position is a straight-leg approximation without actual turn dynamics. The assigned Barrass test equation is outside its stated H/T range at 27 m. No route authorization is issued. Student must independently validate the decision rules and actual chart values. Names and original course documents are not published.
