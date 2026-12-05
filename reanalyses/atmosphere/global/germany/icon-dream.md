# ICON-DREAM

## What this reanalysis is
ICON-DREAM (**ICON** **D**ual-resolution **R**eanalysis for **E**mulators, **A**pplications and **M**onitoring) is DWD's newest reanalysis. It reruns a fixed version of DWD's operational ICON forecasting and data assimilation system (the March 2024 setup) over past years in two linked resolutions:
- **ICON-DREAM-Global** at 13 km
- **ICON-DREAM-EU**, a European nest at 6.5 km

It covers **January 2010 to the present** and is updated monthly, about one month behind real time.

It is a **full-input** reanalysis: it assimilates the observations DWD archived for its operational forecasting, using 3-hourly EnVar analyses with separate snow and soil-moisture analyses. As the name suggests, it is meant partly as training data for AI weather models; DWD's [AICON-Global](../../../../models/nwp_models/global/germany/aicon-global.md) is trained on it.

DWD treats the global and European parts as one reanalysis with one DOI, so this entry covers both.

---

## Who runs it
- **Organization:** Deutscher Wetterdienst (DWD), Climate Data Center (CDC)
- **Country / region:** Germany
- **Programme (optional):** National product, not part of Copernicus

---

## What area it covers
- **Coverage:** Global (ICON-DREAM-Global) plus a European nest (ICON-DREAM-EU)
- **Domain details:**
  - **Global:** the ICON R03B07 icosahedral grid (2,949,120 cells). It is DWD grid number 26, the same grid and grid UUID as operational [ICON Global](../../../../models/nwp_models/global/germany/icon-global.md) (verified in decoded GRIB, December 2026).
  - **EU nest:** R03B08 at 6.5 km (659,156 cells), DWD grid number 27. That is the European nest grid operational [ICON-EU](../../../../models/nwp_models/regional/germany/icon-eu.md) used **before its 6 October 2026 domain change**. ICON-DREAM-EU stays on grid 27, so it no longer matches the current operational ICON-EU grid (number 62).
  - Grid description files (`ICON-DREAM-Global_grid.nc`, `ICON-DREAM-EU_grid.nc`) are published alongside the data.

---

## Basic details
- **Reanalysis type:** Full-input — deterministic (the assimilation ensemble is not published)
- **Component:** Atmosphere, with land surface (snow and soil-moisture analyses)
- **Generation / version:** ICON-DREAM v1.0 (DOI 10.5676/dwd/icon-dream_v1)
- **Period covered:** January 2010 to present. File inventory, checked 5 December 2026: Global to October 2026 (posted 5 November) and EU to November 2026 (posted 4 December).
- **Extension:** Ongoing, toward the present. DWD's readme says only that it is "currently available starting from January 2010"; no back extension is announced (TBD).
- **Update cadence and latency:** Monthly. The readme says about 2–3 months behind, but the server shows each month posted within about a week of month end (e.g., EU November 2026 on 4 December). The readme's figure looks out of date.
- **Preliminary vs final data:** The readme notes that the published data is initially preliminary. The raw reanalysis will not change, but the processed fields may still be adjusted (for example, in the number of model levels provided).
- **Horizontal resolution / grid:** 13 km global (R03B07), 6.5 km EU nest (R03B08), both on native unstructured triangular grids (not regridded)
- **Vertical levels:** 120 model levels (global) and 74 (EU nest), plus 37 pressure levels and 8 soil depths in the full reanalysis. **On the open-data server, 3D fields are only provided on the lowest 10 full model levels** (and 11 half levels for TKE), from about 10 m to 890 m above flat terrain.
- **Temporal output resolution:** Hourly
- **Output aggregation levels:** Hourly, daily and monthly files (one file per parameter per month)
- **Ensemble:** A 20-member LETKF ensemble (40 km global, 20 km EU) runs inside the system to provide background error statistics. It is not distributed.

---

## Production system
- **Forecast model:** ICON (ICOsahedral Nonhydrostatic), DWD's operational global/nested setup as of March 2024
- **Data assimilation:** Hybrid ensemble–variational (EnVar) analyses every 3 hours, with flow-dependent background errors from the 20-member LETKF ensemble. Snow analysis every 3 hours; soil-moisture analysis daily at 00 UTC.
- **Observations assimilated:** The observations DWD originally archived for operational NWP (itemised list: TBD)
- **Lateral boundary conditions:** Not applicable (global model with a nested European domain)
- **SST / sea ice forcing:** SST initialised daily from the 1/20° OSTIA analysis; sea-ice source TBD
- **Land surface:** TERRA land surface scheme, as in operational ICON (TBD — not stated in the DREAM documentation), with snow and soil-moisture analyses

---

## Production streams and discontinuities
- **Production streams:** Not documented on the landing page (TBD).
- **Preliminary processing:** See *Preliminary vs final data*. Changes are announced in the REA change log on the open-data server (`Change_log_REA_OD.txt`).
- **Parameter list grows over time:** DWD releases more parameters depending on user demand; requests go to cdc.rea@dwd.de. The full reanalysis has 111 hourly variables, of which 25 hourly parameters are on the server as of December 2026.

---

## What it provides
Parameters on the open-data server (identical for Global and EU, verified from the file inventory, December 2026):
- **2D, hourly / daily / monthly:**
  - 2 m temperature, dewpoint, maximum and minimum
  - surface and mean-sea-level pressure, surface specific humidity
  - total precipitation, evapotranspiration
  - total cloud cover
  - 10 m wind speed and gusts (u and v components hourly only)
  - direct and diffuse downward solar radiation
  - surface roughness
- **3D, lowest 10 model levels:** temperature, pressure, specific humidity, air density, wind speed (u and v hourly only), and TKE (11 half levels)
- **Invariant fields:** surface height, model level heights, land fraction (`*_constant_fields.grb`)

Relative humidity at 2 m is listed in DWD's parameter table but was not on the server in December 2026.

---

## Data availability
- **Is the data free?** Yes
- **License:** **CC BY 4.0** (DWD REA terms of use, verified December 2026). The citation DWD asks for is given in the readme.
- **Is the data downloadable?** Yes — no account needed
- **Data formats:** GRIB2 with **CCSDS (AEC) compression** (verified: `packingType = grid_ccsds`, centre `edzw`). Readers need ecCodes built with libaec support; older or minimal GRIB builds may fail to decode it.
- **Official download location:**  
  https://opendata.dwd.de/climate_environment/REA/ICON-DREAM-Global/  
  https://opendata.dwd.de/climate_environment/REA/ICON-DREAM-EU/
- **Access route notes:**
  - Files are organised by region, then aggregation, then parameter, one file per month (e.g., `ICON-DREAM-EU/hourly/T_2M/ICON-DREAM-EU_202611_T_2M_hourly.grb`).
  - Files are large: about 2.5 GB per month for global hourly 2 m temperature, and about 6 GB per month for one 3D parameter on the EU grid.
  - The server holds about 51 TB (Global) and 12.5 TB (EU) as of December 2026.
  - A full file inventory is published at `climate_environment/REA/content.log.bz2`, which is the easiest way to check what exists.

---

## Relationship to other entries
- **Predecessor:** [COSMO-R6G2](../../regional/germany/cosmo-r6g2.md) and [COSMO-REA6](../../regional/germany/cosmo-rea6.md), DWD's COSMO-based European regional reanalyses. DWD describes ICON-DREAM as the new generation after them, but R6G2 is still being produced and extended, so all three are current.
- **Operational forecast sibling:** [ICON Global](../../../../models/nwp_models/global/germany/icon-global.md) and [ICON-EU](../../../../models/nwp_models/regional/germany/icon-eu.md). ICON-DREAM freezes the March 2024 operational setup, so later operational upgrades (including ICON-EU's October 2026 domain change) are not in it.
- **Other European regional reanalysis:** [CERRA](../../regional/sweden/cerra.md) (C3S, 5.5 km, 1984 onward)
- **Downstream:** [AICON-Global](../../../../models/nwp_models/global/germany/aicon-global.md) is trained on ICON-DREAM (2010–2023)
- **Fine-scale sibling (not catalogued):** ICON-FORCE (ICON Fine-scale Observation-based Reanalysis for Central Europe), a new DWD reanalysis with 5-minute output. Its readme (18 November 2026) says the data will be distributed through DWD's ESGF node, which was not yet linked. Not catalogued until the data is actually downloadable.

---

## Notes
- **Unstructured grid.** Like operational ICON, the data is on a triangular icosahedral mesh, not latitude–longitude. Use the published grid files (or CDO with them) to remap.
- **Monthly mean encoding.** Monthly averages decode as time-mean forecast-type fields with a step range spanning the month (e.g., `stepRange = 0-348` for November 2026 EU), not as analyses.
- **Uses beyond monitoring.** DWD is also building an energy-sector dataset from ICON-DREAM (the MEDAILLON project); that is a derived product, not part of this entry.

---

## Recent version history
- **December 2025:** data from January 2010 onward published on the open-data server (files dated 2 December 2025; readme updated 19 December 2025)
- **2025:** ICON-DREAM v1.0 released with DOI 10.5676/dwd/icon-dream_v1

---

## Official documentation
- DOI landing page: https://opendata.dwd.de/climate_environment/CDC/help/landing_pages/doi_landingpage_ICON-DREAM_v1-en.html
- Readme: https://opendata.dwd.de/climate_environment/REA/ICON-DREAM-Global/Readme_intro_ICON.pdf
- Parameter table: https://opendata.dwd.de/climate_environment/REA/ICON-DREAM-EU/ParameterTables_ICON.pdf
- REA change log: https://opendata.dwd.de/climate_environment/REA/Change_log_REA_OD.txt
- Terms of use: https://opendata.dwd.de/climate_environment/REA/Terms_of_use.txt
