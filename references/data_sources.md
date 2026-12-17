# Data sources

This project works **only with downloaded CSV files** from the WHO Global Tuberculosis Programme.
All files are public and free. Download page: https://www.who.int/teams/global-programme-on-tuberculosis-and-lung-health/data
Direct download URL pattern: `https://extranet.who.int/tme/generateCSV.asp?ds=<dataset>`

## Files in `data/raw/who_tb/` (downloaded 2026-12-17)

| File | `ds=` | Grain | Years | Content |
|---|---|---|---|---|
| `TB_data_dictionary_2026-12-17.csv` | `dictionary` | one row per variable | — | Definition of every column in every file below. **Start here.** |
| `TB_burden_estimates_2026-12-17.csv` | `estimates` | country × year | 2000-2024 | Estimated incidence, mortality, TB/HIV, case detection rate (`c_cdr`). Suffixes `_lo` / `_hi` = uncertainty interval. |
| `TB_notifications_2026-12-17.csv` | `notifications` | country × year | 1980-2024 | Cases actually reported by countries, with breakdowns by type, age and sex. Wide file (216 columns). |
| `TB_outcomes_2026-12-17.csv` | `outcomes` | country × cohort year | 1994-2023 | Treatment outcomes per cohort: cured, completed, died, failed, lost to follow-up. |
| `TB_mdr_rr_estimates_2026-12-17.csv` | `mdr_rr_estimates` | country × year | 2015-2024 | Estimated share of drug-resistant TB (MDR/RR-TB). |
| `TB_budget_2026-12-17.csv` | `budget` | country × year | 2018-2025 | National TB programme budget by line, and funding sources/gap. |
| `TB_expenditure_utilisation_2026-12-17.csv` | `expenditure_utilisation` | country × year | 2017-2024 | Actual TB spending and health service use. |
| `TB_estimates_age_sex_2026-12-17.csv` | `estimates_age_sex` | country × age group × sex × risk factor | 2024 only | Incidence broken down by age, sex and attributable risk factor. Long (tidy) format. |

All files cover every country; Djibouti is `iso3 == "DJI"`. Coverage for Djibouti is uneven
(the notifications file is mostly empty for early years, some years are missing): checking this is part of the work.

Rule: files in `data/raw/` are **never modified**. Read them, transform, and write to `data/interim/` or `data/processed/`.

## Countries (ISO3 codes)
DJI (Djibouti); neighbours: ETH (Ethiopia), ERI (Eritrea), SOM (Somalia), KEN (Kenya), YEM (Yemen); reference: USA.
WHO regions are also available (`g_whoregion`): Djibouti belongs to EMR (Eastern Mediterranean), its African neighbours to AFR.
