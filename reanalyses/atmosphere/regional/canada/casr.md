# CaSR (Canadian Surface Reanalysis)

## What this reanalysis is
The Canadian Surface Reanalysis (CaSR; in French, RCaS) is Environment and Climate Change Canada's **hourly, 10 km surface and precipitation reanalysis for North and Central America**. The current release, **v3.2**, covers **January 1968 to December 2024**. It focuses on near-surface weather — temperature, humidity, wind, pressure, snow — and above all **precipitation**, for hydrology and water-resources work, including Canada–US transboundary watersheds.

It is a **surface reanalysis** with two parts:
- **Online:** ECCC's GEM model, started from [ERA5](../../global/eu/era5.md) through a global reforecast system, is downscaled over North America by the Regional Deterministic Reforecast System (RDRS). RDRS is coupled with the **Canadian Land Data Assimilation System (CaLDAS)**, which assimilates surface observations.
- **Offline:** a precipitation reanalysis made with the **Canadian Precipitation Analysis (CaPA)**. It assimilates a dense network of daily gauge observations into the model's precipitation, then spreads the daily totals over the hours.

Upper-air fields are not separately analysed; CaSR's atmosphere above the surface comes from ERA5 through the reforecast chain.

CaSR is produced as **fixed-period releases**, not extended continuously. v3.2 is the current release, and ECCC is developing v4.

---

## Who runs it
- **Organization:** Environment and Climate Change Canada (ECCC) — Meteorological Research Division / Numerical Modelling and Prediction Research Division (development) and the Meteorological Service of Canada (production and distribution)
- **Country / region:** Canada
- **Programme (optional):**
  - v1.0 was funded by the International Joint Commission's International Watersheds Initiative (IJC/IWI)
  - v2 by the National Hydrological Services Transformation Initiative
  - v3 by the Flood Hazard Identification and Mapping Program (FHIMP), with IJC support for the 1968–1979 back extension

---

## What area it covers
- **Coverage:** North and Central America, including Iceland and nearly all of Greenland
- **Domain details:**
  - Rotated-pole latitude–longitude grid at 0.09° (about 10 km), with the rotated north pole at 31.758°N, 87.597°E (verified in NetCDF metadata, December 2026).
  - Grid size is 706 × 778 points, inferred from the 35 × 35 tile index ranges on ECCC's server (TBD — confirm from a full-domain file).
  - Files carry 2D latitude/longitude arrays alongside the rotated coordinates.

---

## Basic details
- **Reanalysis type:** Surface reanalysis (surface data assimilation and an offline gauge-based precipitation analysis, on top of a dynamically downscaled global reanalysis) — deterministic
- **Component:** Near-surface atmosphere, precipitation and snow (land surface via the ISBA scheme)
- **Generation / version:** **CaSR v3.2** (public since November 2025; back-extended to 1968 in June 2026). It was named RDRS until v2.1, and older files still use the RDRS name in their variable names.
- **Period covered:** 1 January 1968 to 31 December 2024. The daily raw files on ECCC's server run from `1967123112.nc` (13 UTC 31 December 1967 – 12 UTC 1 January 1968) to `2024123012.nc`, 20,820 files (verified December 2026).
- **Extension:** **Fixed-period release**, not a continuous update. ECCC states CaSR "was produced for a fixed time period" and provides scripts to build CaSR-like files for recent dates from the operational RDPS and CaPA. Future versions (v4 in development) are expected to extend it.
- **Update cadence and latency:** Release-based (v2.0 March 2021, v2.1 April 2022, v3.1 April 2025, v3.2 November 2025, 1968–1979 back extension June 2026)
- **Preliminary vs final data:** Preliminary samples are released before each version. Earlier v3 releases (v3.0, v3.1) were removed from the public server and are available on request.
- **Horizontal resolution / grid:** 0.09° (about 10 km), rotated latitude–longitude
- **Vertical levels:** Surface fields, plus variables on the lowest model level, `09975` (its height above ground varies and is computed from geopotential as `(GZ_09975 − GZ_SFC) × 10` m)
- **Temporal output resolution:** Hourly
- **Output aggregation levels:** Hourly (raw); monthly and annual statistics (derived products on the MSC Datamart)
- **Ensemble:** None

---

## Production system
- **Forecast model:** ECCC's GEM, in two configurations:
  - the Global Deterministic Reforecast System (GDRS), driven by ERA5 atmospheric and surface data, with the GEM-Surf global surface model
  - the Regional Deterministic Reforecast System (RDRS) at 10 km, run twice daily (00 and 12 UTC) for 48 hours
- **Data assimilation:**
  - **CaLDAS** (coupled with RDRS) assimilates surface observations and gives the `_A_` analysis fields for 2 m temperature and dewpoint (new as analyses in v3.2)
  - **CaPA-24h** gives the offline 24-hour precipitation analysis valid at 12 UTC, assimilating daily gauge totals
  - An older 6-hourly CaPA nested in CaLDAS is used only to help split the daily analysis into hours and is not distributed
- **Observations assimilated:** Surface station observations (through CaLDAS) and daily precipitation gauge observations (through CaPA). v3 added observations compared with earlier versions (itemised list: TBD — see Khedhaouiria et al. 2026).
- **Lateral boundary conditions:** From GDRS, which is driven by ERA5 (v3); v1–v2.1 used ERA-Interim
- **SST / sea ice forcing:** TBD
- **Land surface:** ISBA within RDRS/CaLDAS

---

## Production streams and discontinuities
- **How each daily file is built.** RDRS forecasts are stitched using only the 6–18 hour lead times, to avoid both the spin-up of the first hours and the drift of later hours. Each file named `YYYYMMDD12.nc` covers 13 UTC that day to 12 UTC the next.
- **Two kinds of precipitation.**
  - `P_PR0` is the model's forecast precipitation, not directly influenced by observations.
  - `A_PR0` is the hourly-disaggregated CaPA analysis, and `A_PR24` its 24-hour total (the sum of the 24 hourly `A_PR0` values in the file).
  - `A_CFIA` is a 0–1 confidence index showing how much observations contributed at each point.
  - Users wanting observation-constrained precipitation should use the `A_` fields.
- **Back extension.** 1968–1979 was added to v3.2 in June 2026 (as a proof of concept funded separately). The early decades have sparser gauge networks, which shows in the confidence index.
- **Known issues:** ECCC keeps a known-issues PDF and an FAQ on the CaSR site (see *Official documentation*).

---

## What it provides
38 variables in v3.2 (verified from ECCC's tile archive):
- **Analyses (`_A_`):**
  - hourly precipitation (`A_PR0`)
  - 24-hour precipitation (`A_PR24`) and its confidence index (`A_CFIA`)
  - 1.5 m temperature and dewpoint (`A_TT_1.5m`, `A_TD_1.5m`)
- **Forecasts (`_P_`, 6–18 h RDRS lead times):**
  - 1.5 m and lowest-level temperature, dewpoint, specific and relative humidity
  - 10 m and lowest-level wind components, speed and direction (corrected/derived `UUC`, `VVC`, `UVC`, `WDC` alongside the raw `UU`, `VV`)
  - surface and sea-level pressure; geopotential at the surface and lowest level
  - total precipitation and its types (rain, snow, freezing rain, ice pellets)
  - snow depth and snow water equivalent over land
  - downward shortwave and longwave radiation (`FB`, `FI`; descriptions per ECCC's variable table)

---

## Data availability
- **Is the data free?** Yes
- **License:** **Open Government Licence – Canada** (stated in each NetCDF file's `licence` attribute; verified December 2026). The MSC Datamart derived products fall under ECCC's Data Servers End-Use Licence.
- **Is the data downloadable?** Yes — no account needed for the ECCC server or the Datamart
- **Data formats:** NetCDF (CF-1.6) for raw and gridded derived data; GeoJSON for watershed aggregates
- **Official download locations:**
  - **Raw hourly data (v3.2), one file per day, full domain, all variables** (about 690–700 MB per file, about 12 TB in total): https://hpfx.collab.science.gc.ca/~scar700/rcas-casr/data/CaSRv3.2/netcdf/
  - **Raw hourly data (v3.2), split by tile, variable and 4-year period:** https://hpfx.collab.science.gc.ca/~scar700/rcas-casr/data/CaSRv3.2/netcdf_tile/ — 440 tiles of 35 × 35 points; a beta web interface builds a `wget` file list (https://hpfx.collab.science.gc.ca/~scar700/rcas-casr/download_CaSR_regions_var_period.html)
  - **Derived monthly/annual statistics (MSC Datamart):** https://dd.weather.gc.ca/today/reanalysis_casr/casr/
- **Access route notes:**
  - **ECCC collaboration server (GPSC-C).** The `hpfx.collab.science.gc.ca` server is the main channel for the full data and supports recursive `wget` downloads. Only v3.2 is kept there; earlier versions are on request.
  - **MSC Datamart products.** These are statistics, not the hourly reanalysis:
    - gridded NetCDF of monthly/annual mean, minimum and maximum (for precipitation accumulations over 1–24 h, temperature, dewpoint, snow depth and water equivalent), 60 files for v3.2
    - per-watershed GeoJSON aggregates over the 11 major Canadian drainage areas — these are not gridded and fall outside the repository's gridded-data scope
    - v3.2 and v2.1 are both kept, under `v3.2/` and `v2.1/`
  - **PAVICS (Ouranos).** Hosts CaSR v3.2 and v2.1 for analysis in Jupyter without downloading, using a free public account.
  - **NCAR mirror.** NSF NCAR GDEX also lists CaSR (dataset d066609).

---

## Relationship to other entries
- **Driving reanalysis:** [ERA5](../../global/eu/era5.md) (v3 onward), through ECCC's global reforecast system. v1–v2.1 were driven by ERA-Interim.
- **Earlier versions (not catalogued):** CaSR v2.1 (1980–2018) is still on the Datamart and PAVICS. It starts later than v3.2, so under the repository's start-date rule it is not listed separately. v1.0, v2.0, v3.0 and v3.1 are on request only.
- **Land and river sub-products (not catalogued):**
  - **CaSR-Land** reruns the SVS land-surface model driven by CaSR. ECCC itself calls it "technically a hindcast", because it does not assimilate observations directly, so it is treated like ERA5-Land. Its derived statistics are on the Datamart at `reanalysis_casr/casr-land/` (1968–2024 for v3.2).
  - **CaSR-Rivers** (1 km river and lake routing over ten major watersheds) does assimilate streamflow observations. It may qualify once its data is distributed; ECCC says Datamart products are coming.
- **Other regional reanalysis:** [BARRA2](../australia/barra2.md) (Australasia, 12 km, ERA5-driven)
- **Operational counterparts:** the [RDPS](../../../../models/nwp_models/regional/canada/rdps.md) and the operational CaPA precipitation analysis (RDPA, an analysis product and not catalogued). ECCC suggests combining the two to build CaSR-like files after 2024.

---

## Notes
- **Use `A_` fields for observation-based values.** The analysis variables are the observation-constrained ones. The `P_` variables are short-range model forecasts that inherit ERA5's large-scale state but are not adjusted to local observations.
- **Time convention.** Daily files are named for 12 UTC on the start date but hold 13 UTC that day to 12 UTC the next (verified: the 2024 tile file runs from 13 UTC 31 December 2023 to 12 UTC 31 December 2024). Precipitation analyses follow the same 12 UTC climatological day.
- **Units.** Temperatures are in °C and hourly precipitation in metres (as stored); check each variable's units before combining with other datasets.
- **Not a continuous record.** Because CaSR is released for fixed periods, the latest data is usually one to two years behind; v3.2 ends in December 2024.

---

## Recent version history
- **June 2026:** v3.2 back-extended to 1968–1979 (now 1968–2024)
- **November 2025:** v3.2 released publicly (1980–2024): new analysed temperature and dewpoint, precipitation types, 24-hour precipitation analysis and confidence index, more observations assimilated, bug fixes
- **April 2025:** v3.1 (1980–2024, ERA5-driven), now on request only
- **April 2022:** v2.1 (1980–2018, ERA-Interim-driven)
- **March 2021:** v2.0 (2000–2017), released under the earlier RDRS name

---

## Official documentation
- CaSR home page (ECCC): https://hpfx.collab.science.gc.ca/~scar700/rcas-casr/index.html
- Overview: https://hpfx.collab.science.gc.ca/~scar700/rcas-casr/overview.html
- Data specifics: https://hpfx.collab.science.gc.ca/~scar700/rcas-casr/dataset_specifics.html
- Download guide: https://hpfx.collab.science.gc.ca/~scar700/rcas-casr/download.html
- Quick links and publication dates: https://hpfx.collab.science.gc.ca/~scar700/rcas-casr/quick_links.html
- MSC Open Data — CaSR: https://eccc-msc.github.io/open-data/msc-data/reanal_casr/readme_casr_en/
- MSC Datamart — CaSR derived products: https://eccc-msc.github.io/open-data/msc-data/reanal_casr/readme_casr-datamart_en/
- MSC Datamart — CaSR-Land derived products: https://eccc-msc.github.io/open-data/msc-data/reanal_casr/readme_casr-land-datamart_en/
- Gasset, N. et al. (2021). A 10 km North American precipitation and land-surface reanalysis based on the GEM atmospheric model. *Hydrology and Earth System Sciences*, 25, 4917–4945. https://doi.org/10.5194/hess-25-4917-2021
- Khedhaouiria, D. et al. (2026). The Canadian Surface Reanalysis (CaSR) v3.2 precipitation dataset (preprint). https://doi.org/10.5194/egusphere-2026-620
