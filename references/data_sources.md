# Data sources

All sources are public and free, no API key required.

## 1. Downloaded files (in `data/raw/`)

| File | Source | Content |
|---|---|---|
| `who_tb/TB_burden_estimates_2026-12-17.csv` | WHO Global TB Programme — https://extranet.who.int/tme/generateCSV.asp?ds=estimates | TB estimates by country and year, 2000-2024: incidence, mortality, TB/HIV, treatment coverage. ~5,300 rows, all countries. |
| `who_tb/TB_data_dictionary_2026-12-17.csv` | WHO — https://extranet.who.int/tme/generateCSV.asp?ds=dictionary | Definition of every column (e.g. `e_inc_100k` = estimated incidence per 100,000 population; `_lo` / `_hi` suffixes = uncertainty interval). |

Rule: files in `data/raw/` are **never modified**. Read them, transform, and write to `data/interim/` or `data/processed/`.

## 2. APIs to query (code goes in `djibouti_health/dataset.py`)

### WHO Global Health Observatory (GHO) API — OData format
- Indicator list: `https://ghoapi.azureedge.net/api/Indicator`
- One indicator for one country: `https://ghoapi.azureedge.net/api/MDG_0000000020?$filter=SpatialDim eq 'DJI'`
- Example codes: `MDG_0000000020` (TB incidence), `MALARIA_EST_INCIDENCE` (malaria incidence).
- Tested on 2026-12-17: OK.

### World Bank Data360 API (World Development Indicators)
- Example: `https://data360api.worldbank.org/data360/data?DATABASE_ID=WB_WDI&INDICATOR=WB_WDI_SH_DYN_MORT&REF_AREA=DJI`
- Indicator codes are WDI codes prefixed with `WB_WDI_` (`SH.DYN.MORT` → `WB_WDI_SH_DYN_MORT`).
- Results are paginated (`count`, `skip` parameter).
- Tested on 2026-12-17: OK. The legacy API (`api.worldbank.org/v2`) did not respond that day: use Data360.

## Countries (ISO3 codes)
DJI (Djibouti); neighbours: ETH (Ethiopia), ERI (Eritrea), SOM (Somalia), KEN (Kenya), YEM (Yemen); reference: USA.
