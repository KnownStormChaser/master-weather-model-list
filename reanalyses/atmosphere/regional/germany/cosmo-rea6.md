# COSMO-REA6

> **Status: no longer extended.** COSMO-REA6 ended in August 2019, when its ERA-Interim boundary data stopped. It is listed because its record starts in **1995**, earlier than its successor [COSMO-R6G2](./cosmo-r6g2.md), which currently starts in 2002. Under the repository's reanalysis rules, this entry will be removed once R6G2 reaches back to 1995, as DWD plans.

## What this reanalysis is
COSMO-REA6 is a regional reanalysis for Europe at about **6 km**, covering **January 1995 to August 2019**. It runs the COSMO limited-area model with continuous nudging data assimilation, plus snow, SST and soil-moisture analyses, over the CORDEX EUR-11 domain, driven by ERA-Interim at its boundaries.

It was developed by the Hans-Ertel Centre for Weather Research (University of Bonn) together with DWD, and later extended by DWD. For years it was the standard high-resolution reanalysis for wind-energy studies in Germany. It is a research-project product, so a few time steps are missing.

---

## Who runs it
- **Organization:** Deutscher Wetterdienst (DWD), Climate Data Center (CDC), with the Hans-Ertel Centre for Weather Research (HErZ), University of Bonn
- **Country / region:** Germany
- **Programme (optional):** National product, not part of Copernicus

---

## What area it covers
- **Coverage:** Europe (CORDEX EUR-11 domain, at twice the CORDEX resolution)
- **Domain details:** Rotated-pole latitude–longitude grid of 848 × 824 points at 0.055°, with the rotated south pole at 39.25°S, 18°E (verified in decoded GRIB, December 2026). The same grid is used by COSMO-R6G2. A curvilinear grid description (`griddes_REA6.txt`) and constant fields are in `COSMO_REA6/constant/`.

---

## Basic details
- **Reanalysis type:** Full-input, nudging-based — deterministic
- **Component:** Atmosphere, with land surface
- **Generation / version:** COSMO-REA6 (first generation)
- **Period covered:** January 1995 to August 2019 (verified in the file inventory, December 2026)
- **Extension:** None — production ended because ERA-Interim boundary data stopped in August 2019
- **Update cadence and latency:** Not applicable (frozen)
- **Preliminary vs final data:** Final. The readme notes a few missing time steps, documented in the help folder.
- **Horizontal resolution / grid:** 0.055° (about 6 km), rotated latitude–longitude, 848 × 824
- **Vertical levels:** 40 levels, top at about 22–23 km. On the server:
  - 3D fields on the **lowest 6 model levels** only (about 10, 35, 69, 116, 178 and 258 m over the sea; heights vary with terrain)
  - wind speed, direction and air density at fixed heights from 10 m to 200 m (in the `converted/` tree)
- **Temporal output resolution:** Hourly
- **Output aggregation levels:** Hourly, daily and monthly
- **Ensemble:** None

---

## Production system
- **Forecast model:** COSMO (v4.25, the COSMO-EU configuration of the time), with TERRA-ML land surface
- **Data assimilation:** Continuous nudging of observations, complemented by snow, SST and soil-moisture analysis modules
- **Observations assimilated:** Conventional observations as used by the COSMO nudging scheme (itemised list: TBD)
- **Lateral boundary conditions:** ERA-Interim, 3-hourly
- **SST / sea ice forcing:** SST analysis module (source data: TBD)
- **Land surface:** TERRA-ML with soil-moisture and snow analyses

---

## Production streams and discontinuities
- **Two producers over time.** The original 1995–2014 record was produced by HErZ at the University of Bonn; DWD extended it from 2015 to August 2019.
- **Missing time steps.** As a research-project product it has a few gaps; see `COSMO_REA6/help_COSMO_REA6/`.
- **Known data issue (since 2019).** DWD's announcement log has said since October 2019 that the wind-direction fields (`WD_*`) are wrong and being corrected, and that back-rotated (geographic) wind components are being added. No completion is logged. Users should compute direction from the wind components rather than rely on `WD_*`.

---

## What it provides
- **2D fields, hourly / daily / monthly (GRIB1, 42 parameters):**
  - 2 m temperature (with maximum and minimum) and humidity
  - surface and sea-level pressure
  - precipitation (total, convective, grid-scale) and snowfall
  - total cloud cover, integrated water vapour
  - radiation components and sunshine duration
  - 10 m wind and gusts
  - latent and sensible heat flux
  - runoff
  - snow depth, density, temperature and water equivalent; soil temperature
  - boundary-layer height
- **3D fields, lowest 6 model levels:** temperature, specific humidity, u and v wind, and TKE
- **`converted/` tree (NetCDF4):** wind speed and direction at 10, 40, 60, 80, 100, 125, 150, 175 and 200 m, air density at the same heights, and u and v at 100 m
- **Constant fields:** orography, model level heights, land fraction, and others
- **Wind-gust climatology (`windGustClimatology/`):** a separate derived dataset for Germany on a different grid (1995–2018, NetCDF, re-uploaded February 2026). It is a downstream product and is not covered by this entry.

---

## Data availability
- **Is the data free?** Yes
- **License:** **CC BY 4.0** (DWD REA terms of use; the change log records the CC BY 4.0 licence being extended to the older REA6 data in December 2024)
- **Is the data downloadable?** Yes — no account needed
- **Data formats:**
  - Original COSMO output as **GRIB1** (centre `edzw`, DWD local parameter table, verified December 2026). It is bzip2-compressed and bundled into monthly archives (hourly and daily 2D) or hourly archives (daily 3D).
  - The `converted/` height-level data is NetCDF4.
- **Official download location:**  
  https://opendata.dwd.de/climate_environment/REA/COSMO_REA6/
- **Access route notes:**
  - Archives are about 1 GB (2D) or 0.1 GB (3D) each and must be decompressed with `bunzip2` before reading.
  - DWD's GRIB1 uses its own local parameter table (e.g., 2 m temperature decodes as `T_2M_CL`), so recent ecCodes or CDO with DWD definitions is recommended.
  - About 26 TB in total.
  - A CMORised copy (CORDEX-style NetCDF) is published on DKRZ's ESGF node under the COSMO-REA project; access terms there are TBD.

---

## Relationship to other entries
- **Successor:** [COSMO-R6G2](./cosmo-r6g2.md), same domain and grid, ERA5 boundaries, newer COSMO version, being extended both forward and back toward 1995
- **Newer DWD reanalysis:** [ICON-DREAM](../../global/germany/icon-dream.md) (from 2010)
- **Driving reanalysis (not catalogued):** ERA-Interim (1979–August 2019), superseded by [ERA5](../../global/eu/era5.md)
- **Sister dataset (not catalogued):** COSMO-REA2, a 2 km reanalysis for Germany and neighbouring areas (2007–2018). DWD provides it only by email request, so it does not meet the repository's open-download rule.

---

## Notes
- **Grid shared with R6G2.** Both reanalyses use the same 848 × 824 rotated grid, which makes it straightforward to join REA6 (1995–2001) to R6G2 for a longer series. The models, boundary data and quality differ, though: the 2026 R6G2 evaluation reports different radiation and wind biases. A join should be treated as a break in the record.
- **GRIB1 time encoding.** Monthly means decode with a step range covering the month (e.g., `0-744` hours for January) from a 01 UTC reference time.

---

## Recent version history
- **February 2026:** wind-gust climatology files for Germany re-uploaded (derived dataset)
- **December 2024:** CC BY 4.0 licence extended to the older REA6 data
- **June 2023:** converted 2D data updated on the server (per the change log)
- **2019:** production ended at August 2019

---

## Official documentation
- Readme: https://opendata.dwd.de/climate_environment/REA/COSMO_REA6/Readme_intro_REA6.pdf
- Parameter table: https://opendata.dwd.de/climate_environment/REA/COSMO_REA6/ParameterTables_REA6.pdf
- REA change log and announcement log: https://opendata.dwd.de/climate_environment/REA/Change_log_REA_OD.txt, https://opendata.dwd.de/climate_environment/REA/Announce_log_REA_OD.txt
- Bollmeyer, C. et al. (2015). Towards a high-resolution regional reanalysis for the European CORDEX domain. *Quarterly Journal of the Royal Meteorological Society*, 141, 1–15. https://doi.org/10.1002/qj.2486
- Terms of use: https://opendata.dwd.de/climate_environment/REA/Terms_of_use.txt
