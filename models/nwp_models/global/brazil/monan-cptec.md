# MONAN (Model for Ocean-laNd-Atmosphere predictioN)

## What this model is
MONAN is INPE's new global numerical weather prediction (NWP) model, built on the MPAS-Atmosphere dynamical core from NCAR and developed in Brazil as a community model. It became INPE's official operational NWP model in September 2026, replacing [BAM](./bam-cptec.md) as the institute's primary global model. The operational system produces quasi-uniform ~10 km global forecasts twice a day.

MONAN is planned to grow into a unified Earth-system model (ocean, cryosphere and vegetation coupling, and products from nowcasting to seasonal), with full operation across all scales targeted for 2031. This entry covers only the operational global atmospheric forecast.

---

## Who runs it
- **Organization:** INPE (National Institute for Space Research), through its Earth System Numerical Modeling Division (DIMNT); operational runs are distributed by CPTEC/INPE
- **Country / region:** Brazil

---

## What area it covers
- **Coverage:** Global
- **Native mesh:** MPAS unstructured Voronoi (hexagonal) mesh with **5,898,242 cells**, quasi-uniform ~10 km spacing (the `x5898242` in the file names)
- **Distributed grid (live-verified):** regular lat/lon, **3601 × 1801** at 0.1°. Longitudes 0° to 360° inclusive (the last column repeats the first), latitudes −90° to +90°, stored **south to north**.

---

## Basic details
- **Model type:** Deterministic global NWP
- **Model system / core:** MONAN, built on the MPAS-Atmosphere dynamical core (NCAR) with INPE's own software and physics, including its own version of the Grell–Freitas convection scheme (GF-MONAN). CPTEC run logs from November 2026 show MPAS-Atmosphere 8.1.0 underneath. The settings in those logs match MONAN 1.4.x, so that is the likely operational version (TBD; INPE does not state it).
- **Dynamical formulation:** Non-hydrostatic, fully compressible (MPAS-Atmosphere)
- **Convection-allowing:** No. The global 10 km run uses parameterized (scale-aware) convection with the `mesoscale_reference_monan` physics suite.
- **Horizontal resolution:** ~10 km quasi-uniform native mesh; 0.1° distributed grid
- **Grid dimensions:** 5,898,242 native cells; 3601 × 1801 distributed (see *What area it covers*)
- **Vertical levels:** 55 model levels (the `L55` in the file names). The distribution carries **18 pressure levels** only, no model-level fields.
- **Model top:** TBD. The highest distributed level is 3 hPa.
- **Forecast length:**
  - 264 hours (11 days) for the 00 UTC cycle
  - 120 hours (5 days) for the 12 UTC cycle in the public distribution
- **Update frequency / cycles:** 2× daily (00 and 12 UTC)
- **Temporal output resolution:** 3-hourly (89 steps at 00 UTC, 41 steps at 12 UTC)
- **Time step:** 60 s (from the November 2026 CPTEC run log for the global 10 km configuration)

---

## Data assimilation
- **Data assimilation:** No. The operational run is a forecast started from an external analysis (TBD).
- **Analysis source (inferred):** Every output file carries a `_GFS` tag (`MONAN_DIAG_G_POS_GFS_…`), and a CPTEC test directory for the operational configuration is named `MONAN-1.4.3rc_10km_GFS`. This indicates the run starts from **NCEP GFS analyses** (TBD; INPE's announcement does not name the source). The run logs show the built-in JEDI assimilation option switched off (`config_jedi_da = F`).
- **Plans:** CPTEC is moving its data assimilation from GSI (used with BAM in SMNA) to **JEDI coupled with MONAN**. That work was still under way in 2025–2026, and no JEDI-based MONAN analysis is in the public feed.

---

## What it provides
Deterministic global forecasts. Each file holds **38 variables**: 10 on pressure levels and 28 at the surface or in a single layer, including two static fields.

**Upper-air fields — 18 pressure levels:** 1000, 925, 850, 775, 700, 500, 400, 300, 250, 200, 150, 100, 70, 50, 30, 20, 10, 3 hPa
- Geopotential height, temperature, potential temperature
- Zonal and meridional wind, vertical velocity (w, m s⁻¹) and omega (hPa s⁻¹)
- Specific humidity, relative humidity (%), dew point

**Surface and near-surface fields:**
- **Pressure:** surface pressure, mean sea level pressure
- **Temperature and humidity:** 2 m temperature, 2 m specific humidity
- **Wind:** 10 m U/V wind; wind speed at the lowest model level, plus its maximum since the previous output step
- **Precipitation:** accumulated convective (`rainc`) and accumulated grid-scale (`rainnc`) precipitation. Total precipitation is `rainc + rainnc` (see *Decoding notes*).
- **Radiation and fluxes:** accumulated downward shortwave at the surface, accumulated upward longwave at the surface and at the top of the atmosphere; surface sensible and latent heat flux
- **Cloud and column:** total cloud fraction (UPP column-maximum method), precipitable water
- **Severe weather and stability:** most-unstable and mixed-layer CAPE and CIN; 0–1 km and 0–3 km storm-relative helicity; lifted index, K-index, Showalter index
- **Static fields:** terrain height and land–ocean mask (1 = land, 0 = ocean)

---

## Data availability
- **Is the data free?** Yes (free of charge, no registration for the 10 km global run)
- **License:** No license or terms of use are stated on the CPTEC dataserver. MONAN output is **not listed as a dataset** in INPE's Open Data Plan (PDA 2025–2027), which mentions MONAN only as an institutional project. CPTEC's WRF and BRAMS datasets were catalogued on the Portal Brasileiro de Dados Abertos in August 2026 under Creative Commons Attribution, but no comparable listing exists for MONAN (TBD). The MONAN **source code** is published under the GNU GPL v3 (with the original MPAS BSD-style licence) at https://github.com/monanadmin/MONAN-Model, which covers the code, not the forecast data.
- **Is the data downloadable?** Yes
- **Data formats:** NetCDF-4 (HDF5), **uncompressed** 32-bit floats, plus a GrADS template descriptor
- **Official download location:**
  https://dataserver.cptec.inpe.br/dataserver_modelos/monan/10km/brutos/

Plain Apache directory listings over HTTPS, with no authentication. Byte-range requests work. Because the files are uncompressed and chunked, a single variable can be read remotely without downloading the whole ~5 GB file, e.g. with `h5py` or `xarray` (`engine="h5netcdf"`) over `fsspec` HTTP (verified).

**Directory structure:** `brutos/<YYYY>/<MM>/<DD>/<HH>/`, with `<HH>` = `00` or `12`

**File naming:** `MONAN_DIAG_G_POS_GFS_<init>_<valid>.00.00.x5898242L55.nc`, where `<init>` and `<valid>` are `YYYYMMDDHH`. Example: `MONAN_DIAG_G_POS_GFS_2026120800_2026121900.00.00.x5898242L55.nc` is the 264 h forecast from the 2026-12-08 00 UTC run.

**Companion files:** each cycle directory also holds a GrADS template descriptor covering all steps (`MONAN_DIAG_G_POS_GFS_<init>_<init>.00.00.x5898242L55.nc.template.ctl`) and `CONVMPAS-VERSION.txt`, the version of the post-processor that remaps the MPAS mesh to the lat/lon grid (`1.2.0` throughout the archive). The file is not a model version.

**Volume (live-verified):** every step file is **~5.44 GB** (uncompressed, so the size is constant). That is ~484 GB per 00 UTC run, ~223 GB per 12 UTC run and **~707 GB/day**.

**Archive (live-verified, December 2026):** runs from **1 November 2025** to the present, with no missing days.
- **00 UTC:** every day since 1 November 2025, 89 files each. One run is incomplete: 2026-02-24 has 87 files.
- **12 UTC:** every day since **1 July 2026**, 41 files each.
- Real-time publication began with the **23 January 2026** run. Earlier runs, back to November 2025, were uploaded afterwards (pre-operational period).

**Latency (live-verified from listing timestamps, which are UTC):** each run is published in one batch over a few minutes, after it has finished. Over the last 60 days, a 00 UTC run was complete at about **T+6 h 35 m** and a 12 UTC run at about **T+5 h 55 m**. A few runs a year arrive one to several days late.

---

## Notes

### Decoding notes (live-verified)
- **No init time inside the files.** The `Time` variable is `0` with units `hours since <valid time>`, so each file only knows its valid time. Take the initialization time from the file name. The files have no global attributes (no model version, mesh or run metadata).
- **Precipitation names:** despite its long name ("accumulated total grid-scale precipitation"), `rainnc` is **grid-scale (non-convective) precipitation only**, the standard MPAS meaning. Add `rainc` to get total precipitation.
- **Accumulations are run totals.** Precipitation and the `ac*` radiation fields accumulate from the start of the forecast (both are zero at 0 h and grow through the run). Interval values need differencing between steps.
- **Wrong units on accumulated radiation:** `acswdnb`, `aclwupb` and `aclwupt` are labelled `W m^{-2}`, but they are accumulated energy in **J m⁻²**. Divide the difference between two steps by the elapsed seconds to get a mean flux.
- **Unit labels:** relative humidity is in percent, omega is in hPa s⁻¹ (not Pa s⁻¹), and the CAPE/CIN unit strings contain a typo (`J k g^{-1}`).
- **Grid edges:** the 3601st longitude (360°) duplicates 0°. Drop it before concatenating or regridding globally.
- **Archive quirk:** the `2026/05/24/00/` directory also contains a complete **12 UTC** run (89 files, to 264 h) alongside the 00 UTC run, from before regular 12 UTC publication began.
- **Physics (from November 2026 CPTEC run logs; not confirmed as the exact operational settings):** `mesoscale_reference_monan` suite: WSM6 microphysics, GF-MONAN convection, MYNN PBL and surface layer, YSU orographic gravity-wave drag, MONAN cloud-fraction scheme, RRTMG longwave and shortwave radiation, Noah land surface model. MONAN 2.0 (release candidate, August 2026) makes Noah-MP and UGWP gravity-wave drag the defaults for this suite, so these may change with the next operational upgrade.

### Context
- **Restricted regional runs (out of scope):** the `monan/05km/` and `monan/03km/` directories on the same server require a username and password ("Área restrita - MONAN") and are not part of this entry. CPTEC run logs label them **regional (limited-area) runs at 5 km and 3 km** with lateral boundary conditions, not global ones. The 3 km run uses the convection-permitting suite with Thompson microphysics. INPE's announcement describes a 5 km South America domain as a later phase. If either becomes openly accessible, it would be a separate regional entry.
- **Other public MONAN products (out of scope):** `monan/10km/sondagem/` holds forecast point soundings (text) for selected locations. `monan/10km/ventoDSAT/` holds small 1° GRIB2 wind files (U/V at 8 levels, 0–24 h) for INPE's wind visualization. Neither is a full gridded forecast product.
- **Relationship to siblings:** MONAN replaces [BAM](./bam-cptec.md) as INPE's operational global model. INPE says BAM forecasts will continue temporarily during the transition. MONAN may eventually drive CPTEC's regional [Eta](../../regional/brazil/eta-cptec.md), [WRF](../../regional/brazil/wrf-cptec.md) and [BRAMS](../../regional/brazil/brams-cptec.md) runs, but no change of driver has been announced (TBD).
- **Related US system:** MPAS is also the planned core for NOAA's RRFSv2 (see [UFS.md](../../../../UFS.md)). MONAN is an independent INPE development and not part of the UFS.
- **Running it yourself:** MONAN's code and the data packages for building initial conditions are public (GitHub, plus `https://dataserver.cptec.inpe.br/dataserver_dimnt/monan/dados/`). See the [MONAN section of Run Your Own Model](../../../../RUN_YOUR_OWN_MODEL.md#monan-model-for-ocean-land-atmosphere-prediction).

---

## Recent version history
- **4 September 2026:** INPE announced the start of official operation of MONAN as its operational NWP model: global, quasi-uniform 10 km, 00 and 12 UTC, 11-day forecasts, run on the Jaci supercomputer.
- **1 July 2026:** the 12 UTC cycle (to 120 h) began appearing on the public dataserver.
- **23 January 2026:** real-time publication of the 00 UTC run (to 264 h) began on the public dataserver, in the pre-operational period.
- **1 November 2025:** earliest run in the public archive (uploaded later).

---

## Official documentation
- CPTEC/INPE model data server (MONAN 10 km): https://dataserver.cptec.inpe.br/dataserver_modelos/monan/10km/brutos/
- INPE announcement of operational start (4 September 2026): https://www.gov.br/inpe/pt-br/assuntos/ultimas-noticias/inpe-anuncia-inicio-da-operacao-do-monan-para-previsoes-de-tempo-1
- MONAN source code: https://github.com/monanadmin/MONAN-Model
- MONAN initial-condition data packages: https://dataserver.cptec.inpe.br/dataserver_dimnt/monan/dados/
- MPAS-Atmosphere (NCAR): https://mpas-dev.github.io/
