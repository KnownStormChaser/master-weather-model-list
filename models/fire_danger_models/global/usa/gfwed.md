# GFWED GEOS-5 FWI Forecasts (Global Fire WEather Database)

## What this model is
The Global Fire WEather Database (GFWED) is a gridded global implementation of the **Canadian Forest Fire Weather Index (FWI) System**, developed by Robert Field at NASA GISS / Columbia University. Most of GFWED is analysis and reanalysis: historical and near-real-time FWI calculated from MERRA-2 or GEOS-5 weather with a range of gauge and satellite precipitation datasets. This entry covers its forecast component, **daily 8-day FWI forecasts driven by GEOS-FP's 00 UTC forecast**. These have been produced since late 2017 and are labelled "experimental".

Output is **danger indices only**: the six FWI System codes and indices plus the Daily Severity Rating. There are no fire *behaviour* quantities (no Canadian FBP System), and no fuel map is used beyond a vegetation mask.

---

## Who runs it
- **Organization:** NASA Goddard Institute for Space Studies (GISS) and Columbia University (Robert Field), with forecast weather from NASA GMAO's GEOS-FP. Files are hosted on the NASA Center for Climate Simulation (NCCS) data portal. The file attributes give `Center: NASA GISS / Columbia University`.
- **Country / region:** United States

---

## What area it covers
- **Coverage:** Global land, 58°S to 75°N
- **Domain details:** the GEOS-FP lat-lon grid clipped in latitude, with 1152 × 533 points (verified from files, 2026-12-03)
- **Masked areas:** all non-burnable or inactive cells are `NaN`. That includes ocean, cells with land fraction below 0.1, and non-vegetated land, defined from ESA GlobCover 2009 bare areas, permanent snow/ice and water and published as `GEOS-5.VegMask.nc`. Climatologically excluded cells are also masked: mean annual surface temperature below −10 °C or mean annual precipitation below 0.25 mm/day. Cells in **winter shutdown** (snow on the ground) are masked as well. So in a forecast for 2 December 2026 only 76,824 of the 169,537 vegetated cells carried values, and barely 1% north of 50°N. A `NaN` means "not burnable or not in fire season", not missing data.

---

## Basic details
- **Model type:** Deterministic fire danger model
- **Core fire danger engine:** in-house MATLAB implementation (`CalcFWITimeSeriesWithStartup.m`, released with the dataset)
- **Rating system(s) implemented:** Canadian FWI System (Van Wagner, 1987)
- **Forecast length:** 8 days, as one daily field for each of days +1 to +8 after the initialization date. Day 0 is the analysis run (see below).
- **Update frequency / cycles:** 1× daily, from the 00 UTC GEOS-FP run
- **Valid time convention:** **local noon (12:00 LST)**, using the standard FWI convention of noon temperature, relative humidity and wind with 24-hour precipitation accumulated to noon. "Local" is a **nominal longitude-based time zone** (MATLAB `timezone(lon)`), not civil time zones, and the per-cell hour is picked from the hourly forecast fields. The valid date appears only in the file name: the files' `time` coordinate is a dimensionless placeholder (`1`, units `day`, calendar `none`).
- **Observed publication latency:** irregular, with runs uploaded in batches. Runs initialized 15–26 November 2026 were posted 1–3 days after initialization. Runs from 27 November to 1 December were all posted together on 2 December at 16:38 UTC, up to 5 days late. On 3 December the 2 December run was not yet on the portal. Users should not rely on same-day availability.

---

## Grid and projection
- **Grid type:** Regular lat/lon
- **Projection / CRS:** Geographic (WGS84 lat/lon; EPSG:4326-equivalent)
- **Horizontal resolution:** 0.3125° (longitude) × 0.25° (latitude), GEOS-FP's native lat-lon output grid
- **Grid dimensions:** 1152 × 533. Longitude runs −180° to 179.6875°, latitude −58° to 75°.

---

## Meteorological forcing
- **Driving atmospheric model:** [GEOS-FP](../../../nwp_models/global/usa/geos-fp.md), using its 00 UTC run (240 h), which covers local noon on day +8 at all longitudes.
- **Required inputs:** from the GEOS-FP forecast collections, as in the released 2020 code:
  - 2 m temperature (`T2M`), 2 m specific humidity (`QV2M`), 10 m winds (`U10M`, `V10M`, combined into speed in km/h) and surface pressure (`PS`), from the hourly time-averaged `tavg1_2d_slv_Nx`
  - total precipitation (`PRECTOT`) from `tavg1_2d_flx_Nx`
  - snow depth (`SNODP`) from `tavg1_2d_lnd_Nx`

  Relative humidity is derived from `QV2M`, `T2M` and `PS`. Precipitation is GEOS-FP's own model forecast, not corrected toward any observed product. The forecast branch uses hourly **time-averaged** fields, whereas the analysis branch uses **3-hourly instantaneous** fields from the assimilation stream.
- **Observed weather input:** none for the forecast itself. The day-0 state comes from the GEOS-5 analysis run (GEOS-FP assimilation fields, including GEOS-FP precipitation).
- **Bias correction / downscaling:** None

---

## Moisture code carryover and initialization
- **Carryover codes:** FFMC, DMC and DC persist from day to day.
- **State source for forecast runs:** each forecast continues from the **GFWED GEOS-5 analysis run** (`fwiCalcs.GEOS-5/Default/GEOS-5/{YYYY}/FWI.GEOS-5.Daily.Default.{YYYYMMDD}.nc`) for its initialization date. Each later forecast day carries the previous forecast day's codes. The analysis run itself restarts from its last moisture-code file each day.
- **Seasonal startup / overwintering:** snow-based shutdown and startup, with parameters stored as global attributes in every file:
  - **Snow on the ground:** snow depth of at least 0.01 m.
  - **Substantial-snow winter:** mean depth of at least 0.1 m on at least 75% of the previous 60 days.
  - **Spring start:** temperature above 6 °C over 2 days.
  - **Startup values:** DC 15 and DMC 6 after a wet winter, with dry-start multipliers of 5 (DC) and 2 (DMC) applied to the days since precipitation. FFMC is 85 after any winter.

  The README notes that, compared with CWFIS, startup is too slow and shutdown too fast in cold regions, attributed to excess snow in the driving model.
- **Greenup / curing state:** not modelled. Only the static GlobCover vegetation mask is applied.

---

## What it provides
Daily fire danger forecasts, days +1 to +8, of the Canadian FWI System:
- Fine Fuel Moisture Code (`GEOS-5_FFMC`)
- Duff Moisture Code (`GEOS-5_DMC`)
- Drought Code (`GEOS-5_DC`)
- Initial Spread Index (`GEOS-5_ISI`)
- Buildup Index (`GEOS-5_BUI`)
- Fire Weather Index (`GEOS-5_FWI`)
- Daily Severity Rating (`GEOS-5_DSR`)

No danger classes, anomalies, fire behaviour outputs or input-weather fields are published for the forecasts.

---

## Data availability
- **Is the data free?** Yes. No account or registration is needed.
- **License:** **None published (TBD).** Neither the README nor the file attributes carry a licence or terms. GFWED is produced by Columbia University staff at NASA GISS and only hosted on a NASA portal, so U.S. government public-domain status cannot be assumed. The README asks users to cite Field et al. (2015).
- **Is the data downloadable?** Yes
- **Output geometry:** Gridded raster
- **Access mechanism:** direct file download from a directory tree over HTTPS. There is no OPeNDAP or OGC service.
- **Data formats:** **NetCDF-3** (64-bit offset), uncompressed, float32, about 17 MB per file, one field set per file. Missing and masked cells are `NaN`, and the `missing_value` attribute is the string `'NaN'`, which some readers warn about or ignore.
- **Official download location:**
  https://portal.nccs.nasa.gov/datashare/GlobalFWI/v2.0/fwiCalcs.GEOS-5/Default/GEOS-5/
  - **Path template:** `{YYYY}/{YYYYMMDD}00/FWI.GEOS-5.Daily.Default.{YYYYMMDD}00.{yyyymmdd}.nc`. The folder and first stamp are the initialization date and hour, and `yyyymmdd` is the valid date. Eight files are posted per run.
  - **Vegetation mask:** https://portal.nccs.nasa.gov/datashare/GlobalFWI/v2.0/fwiCalcs.GEOS-5/Default/GEOS-5.VegMask.nc
- **Archive:** the forecast archive is **permanent, from the 2017-11-29 run** to the present (live-verified 2026-12-03). Every year 2018–2025 is complete except for two missing runs, 2019-01-12 and 2023-12-18, and 2026 runs through the 2026-12-01 run. The run folders sit alongside the year's analysis files in the same year directory.

---

## Notes
- **Experimental status:** GFWED describes the near-real-time GEOS-5-based analysis and forecast fields as provided on an experimental basis. It is a research dataset with no operational service commitment, which is consistent with the irregular upload latency.
- **Index scaling:** DC and DMC are open-ended. In the 2026-12-02 forecast the 99th-percentile DC was about 1,700, but individual desert-margin cells reached over 30,000 (maximum at 26.75°N, 31.56°E in Egypt). These come from long rainless spells at edge-of-mask cells and should be screened before use. GFWED publishes no danger-class breakpoints. Field et al. (2015) and the operational agencies use their own regional thresholds.
- **Analysis siblings (out of scope):** the same tree holds daily and monthly **analysis** FWI driven by GEOS-5 weather with alternative precipitation inputs (CPC gauge, GPCP, GPM IMERG Early/Late/Final, TRMM, Sheffield). `fwiCalcs.MERRA2/` holds the [MERRA-2](../../../../reanalyses/atmosphere/global/usa/merra-2.md)-based reanalysis FWI from 1980, with long-term means. These are not forecasts. `wxInput/` holds the daily weather inputs, for the analysis runs only.
- **Out-of-scope experiments:** `GlobalFWI/ForecastFWIEXPERIMENTAL/` holds one-off regional case-study folders (e.g. Quebec ecozones, the western Iberian Peninsula), and `GlobalFWI/FWIMovies/` holds animations.
- **Code:** the MATLAB processing code is published alongside the data (`20181216.GFWEDCode.tar.gz`, and `20201013.GFWEDCode.tar.gz`, which contains the GEOS-5 download and forecast branch). The 2020 code still points at the retired `gmao_ops/pub/fp/` GEOS-FP paths, so the current production code is not public. Its local-noon index calculation is marked "double check this" in the source.
- **Relationship to other entries:** this is the only global FWI forecast with an openly downloadable gridded archive in the catalog. The operational global GEFF forecast from CEMS/EFFIS is WMS-only, and only its seasonal product, [CEMS Fire Seasonal](../eu/cems-fire-seasonal.md), is in scope. EFFIS also renders "NASA GEOS-5" FWI variants over WMS. Whether these are GFWED output is TBD, and either way they are images, not grids. For Canada, [CWFIS](../../regional/canada/cwfis.md) is the agency source of the same index system, driven by observed and forecast weather.

---

## Recent version history
- **v2.0 (2016-11-07, current):** precipitation-source-specific calculations at each input's native resolution, a GlobCover 2009 vegetation mask replacing climatology-based masking, and restarts from the last moisture-code file.
  - **2017-01-21:** near-real-time GEOS-5 analysis FWI added.
  - **2018-01-05:** **8-day GEOS-5 forecasts announced.** Forecast folders exist from the 2017-11-29 run.
  - **2018-12-06:** fix for FFMC > 101 producing complex-valued ISI/FWI/DSR, applied to calculations after that date.
  - **2020-10-13:** code release covering the GEOS-5 forecast workflow.
- **v1.6 (2016-05-18):** switched to MERRA-2, with instantaneous rather than time-averaged inputs.
- Earlier versions (v1.1–v1.5, 2013–2015) were MERRA-based historical datasets only.

---

## Official documentation
- GFWED v2.0 README: https://portal.nccs.nasa.gov/datashare/GlobalFWI/v2.0/20181216.README.txt
- GFWED data root: https://portal.nccs.nasa.gov/datashare/GlobalFWI/
- Field, R.D., et al. (2015), *Development of a Global Fire Weather Database*, Natural Hazards and Earth System Sciences, 15, 1407–1423: https://doi.org/10.5194/nhess-15-1407-2015
- Processing code (2020): https://portal.nccs.nasa.gov/datashare/GlobalFWI/v2.0/20201013.GFWEDCode.tar.gz
