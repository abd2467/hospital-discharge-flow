# Data register

Every dataset used in this project, where it came from, and what the licence allows.

| Dataset | Source | Licence | Downloaded | Notes |
|---|---|---|---|---|
| NHS England A&E attendances and emergency admissions | [NHS England statistics](https://www.england.nhs.uk/statistics/statistical-work-areas/ae-waiting-times-and-activity/) | Expected Open Government Licence v3.0; confirm on the page | _date_ | Monthly, by trust. Excel layouts change between months. |
| MIMIC-IV-ED demo | [PhysioNet](https://physionet.org/content/mimic-iv-ed-demo/) | ODbL v1.0; open access, no credentialing | _date_ | 100 patients from a US hospital. Do not use the full MIMIC, which needs approval. |
| Cost and context figures | [NAO 2026, Managing the flow of patients through hospital](https://www.nao.org.uk/wp-content/uploads/2026/09/Managing-the-flow-of-patients-through-hospital-from-AE.pdf) | Cited, not re-hosted | _date_ | £562 per bed-day; 92% occupancy; 74.9% 4-hour performance. |

**Policy:** raw files stay in `data/raw/` and are never committed. Published outputs are code, aggregates and charts.
