# GEOS-FP (GEOS Forward Processing)

## What this model is
GEOS-FP is NASA's near-real-time global weather analysis and forecast system. It is run by the Global Modeling and Assimilation Office (GMAO) at Goddard Space Flight Center using the Goddard Earth Observing System (GEOS) atmospheric model and data assimilation system. GEOS-FP is the "forward processing" stream of GEOS: it always runs the newest GEOS version approved for near-real-time production and is upgraded as the system improves. Its sibling FP-IT ("for Instrument Teams") uses a semi-frozen system and produces assimilation products only.

As well as weather, GEOS-FP forecasts aerosols interactively. GOCART-2G aerosols are run inline and assimilated, and CO and other tracers are carried, so the public output includes 3D aerosol mass, extinction and tagged-tracer fields alongside the meteorology. The forecasts support NASA satellite missions, instrument teams and field campaigns. GMAO describes them as experimental and produced for research purposes only.

---

## Who runs it
- **Organization:** NASA Global Modeling and Assimilation Office (GMAO), Goddard Space Flight Center, Greenbelt, Maryland. Production and data hosting are at the NASA Center for Climate Simulation (NCCS).
- **Country / region:** United States

---

## What area it covers
- **Coverage:** Global
- **Domain details:** Native C720 cubed-sphere grid (6 faces × 720 × 720 cells). Most products are distributed on a regular 0.3125° (longitude) × 0.25° (latitude) grid of 1152 × 721 points, running from −180° to 179.6875° and −90° to 90°. One collection (`inst3_3d_asm_Cp`) uses a coarser 0.625° × 0.5° grid (576 × 361), and one stream (`inst_30mn_met_c0720sfc`) is published on the native cubed-sphere grid. All grids verified from live files and OPeNDAP DAS, 2026-12-02.

---

## Basic details
- **Model type:** Deterministic global NWP with inline, assimilated aerosols (GOCART-2G)
- **Model system / core:** GEOS atmospheric general circulation model: the FV3 finite-volume cubed-sphere dynamical core (developed jointly by NASA and NOAA) with the GEOS physics suite. Analysis uses the GSI.
- **Dynamical formulation:** FV3 core; whether FP runs it in hydrostatic or non-hydrostatic mode is TBD
- **Convection-allowing:** No (convection is parameterized at ~12.5 km)
- **Horizontal resolution:** ~12.5 km native (C720). Lat-lon products at 0.3125° × 0.25°; one coarse collection at 0.625° × 0.5°.
- **Vertical levels:** 72 hybrid sigma-pressure model levels (published in the `*_Nv` collections). Pressure-level output is on 42 levels (1000–0.1 hPa) for the main assimilation collections and on 26 levels (1000–10 hPa) for the aerosol and chemistry collections. Coarse `Cp` output is on 37 levels (1000–1 hPa).
- **Model top:** 0.01 hPa (~80 km)
- **Forecast length (live-verified, 2026-12-02 runs):**
  - **00 UTC:** 240 h (10 days)
  - **12 UTC:** 120 h (5 days)
  - **06 and 18 UTC:** 30 h
- **Update frequency / cycles:** 4× daily (00/06/12/18 UTC)
- **Temporal output resolution:** Hourly for 2D collections (`inst1_*`, `tavg1_*`). 3-hourly for 3D and some 2D collections (`inst3_*`, `tavg3_*`). 30-minute for the native cubed-sphere stream.
- **Observed publication latency (from HTTPS `Last-Modified`, 2026-12-02):**
  - 00 UTC: first file ~T+7 h 29 m, last ~T+9 h 45 m
  - 06 UTC: ~T+7 h 46 m to T+8 h 07 m
  - 12 UTC: ~T+7 h 20 m to T+8 h 31 m

---

## Data assimilation
- **Data assimilation:** Yes
- **Method / cadence:** 6-hourly GSI **hybrid 4D-EnVar**, using flow-dependent covariances from a 32-member ensemble assimilation system run at roughly 100 km. Analysis increments are applied with the **Incremental Analysis Update (IAU)**, in 4D form for the deterministic system (Bloom et al., 1996). GEOS-FP also assimilates aerosol optical depth (MODIS and AERONET).
- **Forecast start:** Forecast output begins **before the nominal cycle time**. For example, the 12 UTC run's hourly collections start at 09:30 UTC, its 3-hourly time averages at 10:30 UTC, and its cubed-sphere stream at 09:30 UTC. The 00 UTC run is an exception for some collections (see *Data availability → Product inventory*). This is consistent with forecasts launched from the start of the IAU window rather than from the cycle hour (inferred from file valid times; TBD in GMAO documentation). Users who key on lead time should work from the valid time in the file name, not from an assumed f000.

---

## What it provides
Deterministic global forecasts of:
- **Upper air (pressure and model levels):** temperature, winds, geopotential height, specific and relative humidity, cloud liquid/ice and rain/snow water, vertical velocity, Ertel potential vorticity, ozone
- **Near-surface and single-level:** 2 m, 10 m and skin temperature; 2 m and 10 m humidity; 2 m, 10 m and 50 m winds; MSLP and surface pressure; PBL height; tropopause diagnostics; column water vapour, liquid and ice; heights, temperature, humidity and winds at 850/500/250 hPa
- **Precipitation and clouds:** total, convective, large-scale, anvil and snowfall precipitation; low/mid/high/total cloud fraction and optical thickness; cloud-top pressure and temperature; CAPE
- **Radiation and fluxes:** full shortwave and longwave surface and TOA budgets (all-sky, clear-sky and clean-sky); surface turbulent fluxes and stresses
- **Land:** six soil-temperature layers, soil moisture (surface, root zone, profile), snow mass and depth, runoff and baseflow, evaporation components, LAI and greenness
- **Aerosols and composition (GOCART-2G):** dust, sea salt, sulfate, black and organic carbon, brown carbon and nitrate. Includes 3D mass mixing ratios and extinction, column AOD/scattering/Ångström exponent, surface and column mass including PM2.5, CO (with regional and biomass-burning tagged tracers), CO2 and CFC-12
- **Native-grid simulated products:** maximum composite radar reflectivity (`DBZ_MAX`) and ISCCP-style 10.5 µm brightness temperature (`TBISCCP`), in the 30-minute cubed-sphere stream

---

## Data availability
- **Is the data free?** Yes. No account or registration is needed.
- **License:** Public domain (U.S. government work; CC0-equivalent). This rests on the data.gov catalogue record for "GEOS Forward Processing", which carries the `https://www.usa.gov/government-works` licence. GMAO's own pages publish no licence. They state that GEOS forecasts are experimental and for research purposes only, and they request acknowledgement ("The GEOS data used in this study/project have been provided by the Global Modeling and Assimilation Office (GMAO) at NASA Goddard Space Flight Center…").
- **Is the data downloadable?** Yes
- **Data formats:** NetCDF-4 (HDF5), CF conventions, written by MAPL_CFIO. Fields are float32 with zlib (level 2) and shuffle compression, and each file holds **one time step**. The global attribute `Source` carries the GEOS version (e.g. `GEOSadas-5_44_6`). OPeNDAP serves the same data as aggregated per-run datasets through a GrADS Data Server (COARDS/GrADS conventions).
- **Official download location (HTTPS, NCCS data portal):**
  https://portal.nccs.nasa.gov/datashare/gmao/geos-fp/forecast/
  - **Path template:** `Y{YYYY}/M{MM}/D{DD}/H{HH}/`
  - **Filename template:** `GEOS.fp.fcst.{collection}.{YYYYMMDD}_{HH}+{YYYYMMDD}_{HHMM}.V01.nc4`. The first timestamp is the cycle and the second the valid time. The `+` appears URL-encoded as `%2B` in the directory listings.
- **OPeNDAP:**
  https://opendap.nccs.nasa.gov/dods/GEOS-5/fp/0.25_deg/fcast/
  - One dataset per collection per cycle: `{collection}/{collection}.{YYYYMMDD}_{HH}`, plus a `{collection}.latest` alias for the newest cycle.
  - Covers **22 of the 24** collections. `tavg3_2d_adg_Nx` and `inst_30mn_met_c0720sfc` are HTTPS-only.

### Product inventory (live-verified, 2026-12-02 cycles)
File counts and sizes are for the 00 UTC run, with sizes from HTTPS `Content-Length`. Variable counts come from OPeNDAP DDS. "First valid" is relative to the cycle time.

| Collection | Content | Grid / levels | Step | Vars | Files (00 UTC) | Size per file |
|---|---|---|---|---|---|---|
| `tavg1_2d_slv_Nx` | Single-level diagnostics | 0.3125°×0.25° | 1 h avg | 44 | 240 | ~49 MB |
| `tavg1_2d_flx_Nx` | Surface fluxes, precipitation | 0.3125°×0.25° | 1 h avg | 42 | 240 | ~44 MB |
| `tavg1_2d_rad_Nx` | Radiation, cloud fraction/optics | 0.3125°×0.25° | 1 h avg | 36 | 240 | ~23 MB |
| `tavg1_2d_lnd_Nx` | Land surface | 0.3125°×0.25° | 1 h avg | 50 | 240 | ~167 MB |
| `tavg1_2d_lfo_Nx` | Land surface forcing (time-averaged) | 0.3125°×0.25° | 1 h avg | 8 | 240 | ~27 MB |
| `inst1_2d_lfo_Nx` | Land surface forcing (instantaneous) | 0.3125°×0.25° | 1 h | 5 | 240 | ~17 MB |
| `inst1_2d_smp_Nx` | SMAP support: soil/surface temperature | 0.3125°×0.25° | 1 h | 6 | 240 | ~3 MB |
| `inst1_2d_hwl_Nx` | "Hyperwall": aerosol, CO and tracer columns, PM | 0.3125°×0.25° | 1 h | 62 | 243 | ~206 MB |
| `inst1_2d_wwi_Nx` | "WorldWinds": dust AOD only | 0.3125°×0.25° | 1 h | 1 | 243 | ~3 MB |
| `inst3_2d_met_Nx` | Precipitation, cloud fraction, CAPE | 0.3125°×0.25° | 3 h | 8 | 81 | ~7 MB |
| `inst3_2d_smp_Nx` | SMAP support: 2 m/10 m met | 0.3125°×0.25° | 3 h | 5 | 81 | ~4 MB |
| `tavg3_2d_smp_Nx` | SMAP support: precipitation, 10 m wind | 0.3125°×0.25° | 3 h avg | 3 | 81 | ~5 MB |
| `tavg3_2d_aer_Nx` | Aerosol diagnostics (column/surface) | 0.3125°×0.25° | 3 h avg | 78 | 81 | ~260 MB |
| `tavg3_2d_adg_Nx` | Extended aerosol diagnostics (HTTPS only) | 0.3125°×0.25° | 3 h avg | TBD | 81 | ~443 MB |
| `inst3_3d_asm_Np` | Assimilated state | 42 p-levels, 1000–0.1 hPa | 3 h | 16 | 81 | ~475 MB |
| `inst3_3d_asm_Cp` | Assimilated state, coarse | 0.625°×0.5°, 37 p-levels, 1000–1 hPa | 3 h | 16 | 81 | ~123 MB |
| `inst3_3d_asm_Nv` | Assimilated state | 72 model levels | 3 h | 19 | 81 | ~873 MB |
| `tavg3_3d_asm_Nv` | Assimilated state (time-averaged) | 72 model levels | 3 h avg | 15 | 81 | ~2.9 GB |
| `inst3_3d_aer_Np` | Aerosol mass mixing ratios | 26 p-levels, 1000–10 hPa | 3 h | 10 | 81 | ~698 MB |
| `inst3_3d_aer_Nv` | Aerosol mass mixing ratios | 72 model levels | 3 h | 31 | 81 | ~6.9 GB |
| `inst3_3d_ext_Np` | Aerosol extinction | 26 p-levels | 3 h | 23 | 81 | ~1.8 GB |
| `inst3_3d_chm_Np` | CO, CO2, air density | 26 p-levels | 3 h | 5 | 81 | ~266 MB |
| `inst3_3d_tag_Np` | Tagged CO tracers, CFC-12 | 26 p-levels | 3 h | 14 | 81 | ~1.0 GB |
| `inst_30mn_met_c0720sfc` | Native-grid surface met, clouds, AOD, reflectivity, IR Tb | C720 cubed sphere (6×720×720) | 30 min | 36 | 481 | ~560 MB |

- **Run sizes:** a full 00 UTC run is **3,781 files and about 1.7 TB**. About a third of that is the model-level aerosol collection `inst3_3d_aer_Nv` (~563 GB). A 12 UTC run is 1,927 files and a 06 or 18 UTC run 506 files, with identical counts on every run checked between 2026-11-17 and 2026-12-02.
- **`inst3_2d_met_Nx` is produced only for the 00 and 12 UTC runs.** It is absent from every 06 and 18 UTC run checked, which therefore carry 23 collections rather than 24.
- **Valid-time ranges differ by collection.** For the 12 UTC run, instantaneous hourly fields run from 10:00 UTC on day 0 and hourly time averages from 09:30 UTC. Instantaneous 3-hourly fields start at the cycle hour (12:00 UTC) and 3-hourly time averages at 10:30 UTC. The 00 UTC run does not follow this pattern for the `tavg1_*`, `inst1_2d_lfo/smp` and cubed-sphere collections, which start at or just after 00 UTC. `inst1_2d_hwl`/`wwi` start at 22:00 UTC and the `tavg3_*` collections at 22:30 UTC on the previous day. This was consistent on all 00 UTC runs checked.
- **Retention:** a rolling window of about **16 days**, the same on both channels. On 2026-12-03 the HTTPS tree held complete runs from 2026-11-17 00 UTC (2026-11-16 held its 12 UTC run only), and OPeNDAP listed 66 cycles from 2026-11-16 12 UTC to 2026-12-02 18 UTC. Day folders for 2026-11-01 to 2026-11-15 still exist on HTTPS but are empty.

---

## Notes
- **Reanalysis counterpart:** GMAO's [MERRA-2](../../../../reanalyses/atmosphere/global/usa/merra-2.md) (1980–present) uses a frozen 2015 GEOS version (5.12.4), much older than the GEOS system behind GEOS-FP.
- **Out-of-scope siblings:** the **FLUID** portal (https://fluid.nccs.nasa.gov/weather/) is a set of map viewers (WxMaps, Datagrams, chemistry maps) built on GEOS-FP and is not a data channel. The portal's `geos-fp/das/` tree holds GEOS-FP **assimilation** products back to 2014, not forecasts. FP-IT is assimilation-only.
- **Aerosols:** because GOCART-2G runs inline and is assimilated, GEOS-FP is also a global aerosol forecast, comparable in role to dedicated composition systems. It is filed here because it is primarily a weather system. NASA's separate composition forecast, [GEOS-CF](../../../air_quality_models/global/usa/geos-cf.md), runs GEOS-Chem chemistry at C360 and replays to GEOS IT rather than GEOS-FP, so it is a different system.
- **Downstream fire danger:** [GFWED](../../../fire_danger_models/global/usa/gfwed.md) computes daily 8-day Canadian FWI System forecasts from the 00 UTC GEOS-FP run, using the hourly `tavg1_2d_slv_Nx`, `tavg1_2d_flx_Nx` and `tavg1_2d_lnd_Nx` collections.
- **Odd collection names:** `inst1_2d_wwi_Nx` ("WorldWinds") currently contains a single variable, dust AOD (`duexttau`). `inst1_2d_hwl_Nx` ("Hyperwall") is a broad 62-field aerosol, CO and PM column collection, not a visualization product.
- **Unannounced additions in GEOS-5.44.6:** eight new variables appeared in `inst3_3d_ext_Np` at the 2026-11-18 06 UTC cutover: `duextcoef002/003`, `niextcoef002/003`, `ssextcoef002/003`, `suextcoef002/003`. Their long names only say "extinction coefficient", and the wavelengths they correspond to are TBD. The variable sets of the other 21 OPeNDAP collections were unchanged (2026-11-17 00 UTC vs 2026-12-02 00 UTC).
- **OPeNDAP and archive splits:** GMAO notes that, because of OPeNDAP server limitations, three assimilation collections whose variables changed in 5.43.0 (`inst3_3d_aer_Nv`, `tavg3_2d_adg_Nx`, `tavg3_2d_aer_Nx`) are not served over OPeNDAP for dates before that upgrade. Forecast collections are not affected.
- **Change notices:** GMAO announces upgrades through its GEOS System News page and the `geos5-fp-users` mailing list (subscribe by emailing geos5-fp-users-join@lists.nasa.gov with "subscribe" in the subject). The NCCS portal shows a banner on the GEOS-FP tree warning of "important changes coming to GEOS-FP products".

---

## Recent version history

### GEOS-5.44.6 — 2026-11-18, 06 UTC cycle (current)
- **Live-verified, no notice found.** The `Source` attribute changes from `GEOSadas-5_43_0` (last on the 2026-11-18 00 UTC run) to `GEOSadas-5_44_6` (from the 06 UTC run), checked on every cycle from 2026-11-18 to 2026-11-23. GMAO's news index lists an item titled "GEOS Forward Processing (GEOS-FP) Upgrade on October 29, 2026", but its content could not be retrieved (2026-12-03). The cutover itself came about three weeks later than that date. Science content is TBD.
- File changes: eight new extinction-coefficient variables in `inst3_3d_ext_Np` (see Notes). File counts, grids and the other collections are unchanged.

### GEOS-5.43.0 — 2026-02-26, 06 UTC cycle
- **Aerosols:** GOCART replaced by **GOCART-2G**. Adds brown carbon as a new aerosol family, provides explicit PM2.5 fields, and revises anthropogenic aerosol and precursor emissions.
- **Analysis:** microwave-sounder brightness temperatures assimilated for all platforms; GNSS-RO assimilated up to high altitudes, enabling variational bias correction of high-peaking channels (AMSU-A ch. 14, ATMS ch. 15) for the first time; MetOp-C AVHRR added for ocean skin temperature; NOAA-21 OMPS-LP ozone profiles added. GMAO reported reduced stratospheric temperature biases, with the largest forecast gains in the Southern Hemisphere, and a known minor cold-side degradation of skin and lower-atmosphere temperatures at high northern latitudes (especially Greenland), to be fixed in a later patch.
- **File changes (aerosol collections only):** `DUAERIDX` and `SSAERIDX` removed from `tavg3_2d_aer_Nx`; new variables added and several renamed (listed in GMAO Office Note No. 23); `long_name` attributes revised. Non-aerosol collections unchanged. The first cycle shows a discontinuity in many fields.

### GEOS-5.29.5 — 2023-02-07, 06 UTC cycle
- Replaced 5.29.4; no file-specification or access changes. Patch **5.29.5-p6** (2024-05-22, 12 UTC) improved the use of several microwave data types and added an ozone data source.

### GEOS-5.29.4 — 2022-03-01, 06 UTC cycle
- Replaced 5.27.1 with updates to both the analysis and the forecast model; no structural changes to products.

### Earlier history
- **5.27.1** — 2021-02-25 (from 5.25.1-p5); no product changes.
- **5.25.1** — 2020-01-30 (p3), with land-focused changes from 5.22. Patch p5 on 2020-04-07 fixed convective mass-flux diagnostics.
- **5.22.0** — 2019-03-13. FTP access to GEOS-FP ended 2019-03-20, leaving HTTPS and OPeNDAP.
- **5.21.0** — 2018-07-11: FV3 core updated to the NOAA Virtual Lab v0 public release; a 2D mass-tendency collection added.
- **January 2017:** analysis moved from hybrid 3D-EnVar to **hybrid 4D-EnVar**.

---

## Official documentation
- GEOS-FP product page: https://gmao.gsfc.nasa.gov/gmao-products/geos-fp/
- GEOS near-real-time products (FP vs FP-IT, disclaimer, citation): https://gmao.gsfc.nasa.gov/gmao-products/geos-near-real-time-data-products
- GEOS System News (upgrade notices): https://gmao.gsfc.nasa.gov/geos-system-news/
- GEOS-5.43.0 upgrade notice: https://gmao.gsfc.nasa.gov/media/documents/hj4d7kp7trcwjd7m9c5ztwp7p/GEOS-FP-5_43_0-upgrade_0xw3cytzfo4s1e9d8nm7ba6jk.pdf
- GMAO Office Note No. 23, *The implementation of GOCART-2G in GEOS Forward Processing* (2026): https://gmao.gsfc.nasa.gov/media/publications/zbly36ziNFDQeVqPhUoFbmYmvh/fpaerosoldocumentation_o9h168lymkj3xde5u4t27n0iv.pdf
- *File Specification for GEOS-5 FP* (Lucchesi): https://ntrs.nasa.gov/citations/20150001437
- Production status: https://gmao.gsfc.nasa.gov/gmao-products/status/
- data.gov catalogue record (licence): https://catalog.data.gov/dataset/geos-forward-processing
