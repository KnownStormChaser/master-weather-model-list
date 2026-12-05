# COSMO-R6G2

## What this reanalysis is
COSMO-R6G2 ("COSMO-REA6 Generation 2") is DWD's regional reanalysis for Europe at about **6 km**, the successor to [COSMO-REA6](./cosmo-rea6.md). It runs the COSMO limited-area model (v5.04d4) with continuous nudging data assimilation over the CORDEX EUR-11 domain, driven at its boundaries by [ERA5](../../global/eu/era5.md). Switching from ERA-Interim to ERA5 boundaries is what lets it continue past August 2019, where COSMO-REA6 had to stop.

It currently covers **January 2002 to June 2026** for most fields (from January 2001 for the height-level winds). It is extended forward in batches, about three months behind real time, and **backward toward 1995**, possibly 1991. It is widely used for wind and solar energy work in Germany and Europe.

---

## Who runs it
- **Organization:** Deutscher Wetterdienst (DWD), Climate Data Center (CDC), building on the reanalysis system developed with the Hans-Ertel Centre for Weather Research (University of Bonn)
- **Country / region:** Germany
- **Programme (optional):** National product, not part of Copernicus

---

## What area it covers
- **Coverage:** Europe (CORDEX EUR-11 domain)
- **Domain details:** Rotated-pole latitude–longitude grid of 848 × 824 points at 0.055° (about 6 km), the same grid as COSMO-REA6 (verified in NetCDF metadata, December 2026). Files carry 2D latitude/longitude and cell-corner arrays alongside the rotated coordinates.

---

## Basic details
- **Reanalysis type:** Full-input, nudging-based — deterministic
- **Component:** Atmosphere, with land surface (TERRA-ML)
- **Generation / version:** COSMO-R6G2 (second generation of COSMO-REA6), experiment ID `R6G2`
- **Period covered:** January 2002 – June 2026 for the main 2D fields, and January 2001 – July 2026 for the height-level winds (open-data server file inventory, checked 5 December 2026). The readme on the server still says "2015 to July 2024", which is out of date.
- **Extension:**
  - **Forward:** ongoing. The January–June 2026 data was added on 23 September 2026.
  - **Backward:** also ongoing. Years 2002–2011 were added in batches through 2025–2026; the latest were 2002 and 2003, on 12 September 2026. DWD plans to start the record in 1995, or 1991 if feasible.
- **Update cadence and latency:** Batches rather than a fixed monthly schedule, about three months behind real time according to the readme. On 5 December 2026 the latest month was June 2026 (about five months behind).
- **Preliminary vs final data:** No preliminary stream. Corrections are re-uploaded and logged (e.g., 2009–2011 were corrected in October 2025).
- **Horizontal resolution / grid:** 0.055° (about 6 km), rotated latitude–longitude, 848 × 824
- **Vertical levels:** 40 hybrid terrain-following levels with the top at 40 hPa. On the server, data is provided at the surface and as wind speed and direction at 100, 150 and 200 m above ground.
- **Temporal output resolution:** Hourly (instantaneous `1hrPt` and hourly-mean or accumulated `1hr` files), plus 6-hourly maximum and minimum temperature
- **Output aggregation levels:** Hourly, daily and monthly
- **Ensemble:** None

---

## Production system
- **Forecast model:** COSMO v5.04d4 (with TERRA-ML land surface)
- **Data assimilation:** Continuous nudging of observations from various observing systems (itemised list: TBD). The COSMO-REA6 system it builds on also used snow, SST and soil-moisture analysis modules; whether R6G2 keeps all of them is TBD.
- **Observations assimilated:** Conventional observations as used by COSMO nudging (TBD)
- **Lateral boundary conditions:** [ERA5](../../global/eu/era5.md)
- **SST / sea ice forcing:** TBD
- **Land surface:** TERRA-ML

---

## Production streams and discontinuities
- **Production in pieces:** The record has been filled in non-chronological batches: 2014–2019 and 2023 first (December 2024), then other years through 2025 and 2026. Some parameters were added later than others (e.g., near-surface wind components for 2008–2024 in January 2026). Users stacking long series should check file dates in the change log.
- **Back extension under way:** The record starts in 2002 today but is expected to reach back to 1995. Until it does, [COSMO-REA6](./cosmo-rea6.md) is the only DWD COSMO reanalysis for 1995–2001.
- **Known weaknesses (2026 evaluation):**
  - Global horizontal irradiance is underestimated more than in COSMO-REA6 (mean bias of about −17 W/m² against stations in 2018). This is likely linked to the constant aerosol climatology and optically thin clouds.
  - The nocturnal wind maximum near 100 m is underestimated more strongly than in COSMO-REA6 over mountains; over flat terrain the two are similar.

---

## What it provides
Around 56 hourly, 49 daily and 51 monthly variables (file inventory, December 2026), with CMOR names, including:
- near-surface temperature, dewpoint and humidity; daily and 6-hourly maximum and minimum temperature
- surface and sea-level pressure
- precipitation (total, convective and large-scale) and snowfall
- cloud cover (total, low, medium and high), cloud water and ice paths, precipitable water
- radiation: global, direct, diffuse, upward, longwave and outgoing longwave; sunshine duration
- 10 m wind components, speed, maximum and gusts (with convective and turbulent gust components), surface stress
- surface heat fluxes, evaporation, runoff (total and surface)
- snow cover, depth and water equivalent; soil moisture and temperature
- boundary-layer height
- **wind speed and direction at 100, 150 and 200 m** (hourly, daily and monthly, in a separate `*_zlev` tree)

---

## Data availability
- **Is the data free?** Yes
- **License:** **CC BY 4.0** (DWD REA terms of use, and stated in each file's `license` attribute; verified December 2026)
- **Is the data downloadable?** Yes — no account needed
- **Data formats:** NetCDF4 following CMOR conventions, compressed losslessly (verified: CMOR global attributes, rotated-pole grid mapping, `tas` with standard missing value 1e20)
- **Official download location:**  
  https://opendata.dwd.de/climate_environment/REA/COSMO_R6G2/
- **Access route notes:**
  - Folders are `hourly/`, `daily/`, `monthly/` and `sixhourly/` by CMOR table and variable (e.g., `hourly/1hrPt_tas/`), plus `hourly_zlev/`, `daily_zlev/` and `monthly_zlev/` for the 100–200 m winds.
  - Hourly files hold one month (about 0.8 GB for 2 m temperature); monthly files hold one year.
  - File names follow the CORDEX pattern, e.g. `tas_EUR-6km_ECMWF-ERA5_R6G2_r1i1p1f1_COSMOv5_v1_mon_201601-201612.nc`.
  - About 17 TB in total (December 2026).
  - The `content.log.bz2` inventory at `climate_environment/REA/` lists every file with its date.

---

## Relationship to other entries
- **Predecessor:** [COSMO-REA6](./cosmo-rea6.md), same domain and grid, ERA-Interim boundaries, 1995 – August 2019. It stays listed only while R6G2's record starts later than 1995.
- **Driving reanalysis:** [ERA5](../../global/eu/era5.md)
- **Newer DWD reanalysis:** [ICON-DREAM](../../global/germany/icon-dream.md), the ICON-based global and European reanalysis from 2010, which DWD describes as the next generation after R6G2. Both are being extended in parallel.
- **Other European regional reanalysis:** [CERRA](../sweden/cerra.md) (C3S, 5.5 km, 1984 onward) covers a similar domain with a different model and 3D-Var assimilation

---

## Notes
- **Rotated grid.** Use the 2D latitude/longitude variables in each file (or the rotated-pole grid mapping) when regridding.
- **Two hourly flavours.** `1hrPt_*` folders hold instantaneous values on the hour; `1hr_*` folders hold hourly means, sums or maxima (e.g., precipitation, radiation, gusts). Pick the one that matches the variable's meaning.
- **ESGF copy.** The file metadata says the data was prepared for ESGF, and COSMO-REA data is listed on DKRZ's ESGF node under the COSMO-REA project. Whether R6G2 is fully mirrored there is TBD; the DWD open-data server is the primary source.

---

## Recent version history
- **23 September 2026:** January–June 2026 added
- **10–12 September 2026:** 2025 completed; 2002 and 2003 added (back extension)
- **January 2026:** January–May 2025 added; near-surface wind components added for 2005–2024
- **October–November 2025:** 2005–2007 added; 2009–2011 corrected
- **December 2024:** first data published (initially 2014–2019 and 2023)

---

## Official documentation
- Readme (out of date on period): https://opendata.dwd.de/climate_environment/REA/COSMO_R6G2/Readme_intro_R6G2.pdf
- Parameter table: https://opendata.dwd.de/climate_environment/REA/COSMO_R6G2/ParameterTables_R6G2.pdf
- REA change log: https://opendata.dwd.de/climate_environment/REA/Change_log_REA_OD.txt
- Bär, F. et al. (2026). The regional reanalysis COSMO-R6G2 as a successor to COSMO-REA6: evaluation for renewable energy applications. *Advances in Science and Research*, 22, 149. https://doi.org/10.5194/asr-22-149-2026
- Terms of use: https://opendata.dwd.de/climate_environment/REA/Terms_of_use.txt
