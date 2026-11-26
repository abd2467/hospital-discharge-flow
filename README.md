# Hospital discharge flow simulation

> **Decision:** _to be filled in when the analysis is done._ For this trust, cutting discharge delays by X hours does more than adding Y beds: Z more patients seen within 4 hours, worth £W in recovered bed-days.

**Status:** set up 2026-11-27; analysis not started.

**The question:** Which lever buys the most A&E improvement per pound: more beds, faster discharge, or a discharge lounge?

## The problem
English emergency departments are stuck because patients upstairs can't leave. In 2025-26, 74.9% of A&E patients were seen within 4 hours against a 95% target, and beds averaged 92% full against an 85% safety level. Patients fit to leave but still in hospital used about £2bn of bed-days between August 2025 and April 2026 (National Audit Office, 2026). The audit office found NHS England has no national measure of patient flow, and most student projects model the ED alone or forecast attendances, which misses the real bottleneck. This project simulates the whole flow, from arrival to discharge, and compares levers at equal cost.

## Approach
1. Load NHS England A&E statistics for one trust; reproduce its published 4-hour performance.
2. Take ED timing distributions (triage, treatment, disposition) from the MIMIC-IV-ED demo.
3. Build a discrete-event simulation in SimPy: arrival, triage, treatment, waiting for a bed, ward stay, discharge.
4. Calibrate it to the trust's 4-hour performance and occupancy; check with Little's Law.
5. Compare three levers at equal cost: extra beds, faster discharge, a discharge lounge.
6. Sensitivity analysis on the US-to-England timing transfer.

## Repo layout
| Folder | Contents |
|---|---|
| `data/` | Raw data (not committed) and processed files |
| `notebooks/` | Numbered analysis notebooks |
| `src/` | Reusable scripts |
| `app/` | Streamlit dashboard |
| `reports/` | Decision memo and charts |
| `notes/` | Learning log, SQL log, setup guide, project map |

## Data
See [DATA_REGISTER.md](DATA_REGISTER.md). Raw data is not re-hosted here.

## How AI was used
See [AI_USE.md](AI_USE.md).

## Reproduce
```bash
git clone https://github.com/abd2467/hospital-discharge-flow.git
cd hospital-discharge-flow
python3 -m venv .venv
# Mac/Linux: source .venv/bin/activate    Windows: .venv\Scripts\activate
pip install -r requirements.txt
```
