# MTME 413 — Autonomous Passage Execution Simulator

Educational test bench for the density-change scenario at 19:15 LT (scenario 04). The actual assignment is a logical architecture and pseudocode report, not executable software.

## Run

1. Download `index.html` from this branch (GitHub file view → Download raw file).
2. Open it in a modern browser. No installation, dependencies, server or internet access required.
3. Select Baseline, then Apply trigger. Or select Play passage to animate the schematic from 19:00 and apply the selected event at 19:15.
4. Change numerical inputs or select another contingency scenario. Export trace CSV to save the calculations.

## Regression reference (27 m reference sounding)

| Parameter | Baseline | Density trigger |
|---|---:|---:|
| Density (kg/m³) | 1015 | 1004 |
| STW (kn) | 8 | 8 |
| Density correction (m) | 0.10280 | 0.21588 |
| Dynamic draft (m) | 10.20800 | 10.32108 |
| Final Net UKC (m) | 15.81126 | 15.69818 |
| Company safety depth (m) | 10.61574 | 10.72882 |
| CATZOC-adjusted safe chart depth (m) | 11.85280 | 11.96818 |

UKC loss: 0.11308 m. Minimum required UKC: 0.967 m.

## Boundaries of this prototype

- Route positions use a constant-current straight-leg kinematic approximation, without pilot dwell or wheel-over dynamics. The schematic is not an ENC or a georeferenced chart. Changing speed/current recomputes the estimated position from departure; the timeline does not integrate historical changes.
- 27 m is a chart sounding reference, not the verified minimum swept-corridor depth. The 0.91 m tide and 1013.25 mb pressure reference are working assumptions. The local current is not verified for the whole passage.
- The assigned Barrass squat test formula is outside its stated H/T range at 27 m. The model explicitly flags this. No route authorization is issued.
- Ten events can be demonstrated; sensor and pilot contingencies display proposed requests only. They do not implement real-world sensor fusion, ENC polygon generation, vessel dynamics or control.
- No original course documents, private recording, personal identifiers or student report are published here. Validate the assignment parameters and student-defined rules independently.
