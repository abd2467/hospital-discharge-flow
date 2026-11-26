# Project map

## The question
Which lever buys the most A&E improvement per pound: more beds, faster discharge, or a discharge lounge?

## How the pieces connect

```mermaid
flowchart LR
    A[NHS A&E stats<br/>one trust] --> C[Calibration targets<br/>4-hour %, occupancy]
    B[MIMIC-IV-ED demo<br/>timings] --> D[SimPy model<br/>arrival to discharge]
    C --> D
    D --> E[Levers at equal cost<br/>beds vs discharge vs lounge]
    E --> F[Sensitivity<br/>timing transfer]
    F --> G[Dashboard + memo]
```

## Folder map

```
hospital-discharge-flow/
├── README.md              Decision and headline at the top (last day)
├── AGENTS.md, CLAUDE.md   Rules for the coding agent
├── DATA_REGISTER.md       Add download dates on day 1
├── AI_USE.md              Log AI use every day
├── requirements.txt       Pin versions on day 1
├── data/raw/              Downloaded source files (never committed)
├── data/processed/        Cleaned files and small result files
├── notebooks/
│   ├── 01_nhs_explore.ipynb
│   ├── 02_mimic_timings.ipynb
│   ├── 03_simulation.ipynb
│   ├── 04_scenarios.ipynb
├── src/                   Reusable scripts
├── app/                   Streamlit dashboard
├── reports/               Two-page decision memo, charts
└── notes/                 Learning log, SQL log, this map
```

## Plan (2 days in the master plan)

| Day | Question answered | Output |
|---|---|---|
| 1 | Can I reproduce the trust's real numbers, and what do ED timings look like? | NHS data loaded and checked; MIMIC timing distributions; first SimPy model running |
| 2 | Which lever wins per pound, and how sure are we? | Calibrated model, lever comparison, sensitivity, dashboard, memo |

## The working loop for every step
Concept (Claude explains) → Spec (I write the agent prompt, Claude reviews) → Generate (agent codes on a branch) → Verify (I check numbers) → Review (pull request; CodeRabbit comments; I decide which to act on) → Explain back → Document → Merge.
