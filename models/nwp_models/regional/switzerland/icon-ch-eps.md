# ICON-CH-EPS (Switzerland)

## What this model is
ICON-CH-EPS is the operational **high-resolution regional ensemble** numerical weather prediction (NWP) system run by MeteoSwiss for Switzerland and the wider Alpine region. It comprises two nested convection-permitting ensemble configurations — **ICON-CH1-EPS** (~1 km) and **ICON-CH2-EPS** (~2.1 km) — both built on the ICON model and run as ensembles to represent forecast uncertainty explicitly.

The systems are designed for the topographically challenging Alpine region, where MeteoSwiss positions Switzerland at the centre of the model domain. They are run several times a day on the Alps supercomputer at the Swiss National Supercomputing Centre (CSCS).

---

## Who runs it
- **Organization:** MeteoSwiss (Federal Office of Meteorology and Climatology)
- **Country / region:** Switzerland
- **Compute:** Swiss National Supercomputing Centre (CSCS), "Alps" platform, run as HPC services across two sites (Lugano and Lausanne). Production runs on the vCluster **tasna** (44 GPU nodes with 4 × NVIDIA A100 each, plus 18 CPU nodes); failover and R&D on the vCluster **balfrin** (COSMO GM 2026 report)
- **Model development:** ICON is developed jointly by DWD and the Max Planck Institute for Meteorology; MeteoSwiss participates via the C2SM (ETH Zurich et al.) and the COSMO consortium

---

## What area it covers
- **Coverage:** The entire Alpine region, with Switzerland at the centre of the domain
- **Bounding box:** ICON-CH1-EPS −0.82°E / 42.03°N → 17.71°E / 50.50°N; ICON-CH2-EPS −0.77°E / 42.08°N → 17.68°E / 50.48°N (STAC collection extents; confirmed against the `CLON`/`CLAT` ranges in the horizontal constants files)
- **Domain note:** The two configurations cover the same nominal region but are *not* the same grid — they differ in horizontal resolution, bounding box, ensemble size, forecast length, and update cadence, and carry different `uuidOfHGrid` values (`numberOfGridUsed` = 1 for ICON-CH1-EPS, 2 for ICON-CH2-EPS)

---

## Basic details
- **Model type:** Regional ensemble NWP (convection-permitting)
- **Model system / core:** ICON (Icosahedral Nonhydrostatic), limited-area configuration
- **Dynamical formulation:** Non-hydrostatic, on a triangular (icosahedral) horizontal grid
- **Convection-allowing:** Yes — deep convection is explicitly resolved at both 1 km and 2.1 km; no deep-convection parameterization
- **Horizontal resolution:** ~1 km (ICON-CH1-EPS, grid **R19B08**) / ~2.1 km (ICON-CH2-EPS, grid **R19B07**), on the native icosahedral grid
- **Vertical levels:** 80 full levels (81 half levels), terrain-following height-based coordinate (Lorenz staggering), model top at exactly 22,000 m (flat). Levels are numbered from top to bottom
- **Model topography:** Reaches 4,440 m at its highest point (ICON-CH1-EPS; `HSURF` max = 4,439.98 m, min = −14.65 m)
- **Horizontal grid cells:** 1,147,980 (ICON-CH1-EPS) / 283,876 (ICON-CH2-EPS) triangle centres — verified from the GRIB2 `numberOfDataPoints` key
- **Total grid points (3D):** ~91,838,400 (ICON-CH1-EPS) / ~22,710,080 (ICON-CH2-EPS) — i.e. horizontal cells × 80 full levels
- **Internal model time step:** 10 s (ICON-CH1-EPS) / 20 s (ICON-CH2-EPS)
- **Temporal output resolution:** Hourly (both)

### ICON-CH1-EPS
- **Ensemble members:** 11 (1 control + 10 perturbed)
- **Forecast length:** Up to 33 hours (the 03 UTC run is extended to 45 hours to cover the whole of the following day)
- **Update frequency:** Every 3 hours — 8× daily (00, 03, 06, 09, 12, 15, 18, 21 UTC)

### ICON-CH2-EPS
- **Ensemble members:** 21 (1 control + 20 perturbed)
- **Forecast length:** Up to 120 hours (5 days)
- **Update frequency:** Every 6 hours — 4× daily (00, 06, 12, 18 UTC)

---

## Data assimilation
- **System:** KENDA (Kilometre-scale Ensemble Data Assimilation)
- **Method:** Local Ensemble Transform Kalman Filter (LETKF), producing an analysis ensemble that supplies the slightly differing initial conditions for the forecast ensemble
- **Analysis ensemble size:** 40 members + 1 deterministic, run with the ICON-CH1 setup including **SPPT** stochastic physics perturbations (COSMO GM 2026 report)
- **Cadence / grid:** The analysis ensemble is cycled **hourly** on the ICON-CH1-EPS 1 km / 80-level grid. ICON-CH2-EPS initial conditions are obtained by **upscaling** (interpolating) the ICON-CH1-EPS analysis to the 2.1 km grid every 6 hours
- **Radar:** Weather-radar data are assimilated via **latent heat nudging (LHN)** of surface precipitation rates from the lowest elevation scans, particularly valuable in the first forecast hours. **From 2 December 2026** (scheduled), 3-D reflectivity volume scans from the five Swiss C-band radars are also assimilated directly, with LHN kept alongside; see *Recent version history*
- **Observations:** Ground-based stations, radiosoundings, aircraft (AMDAR and Mode-S), wind profilers/radar, wind lidar, and ship/buoy reports
- **Analysis product:** The KENDA-CH1 analysis is also published separately via Open Data (collection `ch.meteoschweiz.ogd-analysis-kenda-ch1`)

---

## Initial and boundary conditions
- **Initial conditions:** KENDA / LETKF analysis ensemble (see above)
- **Boundary conditions:** ECMWF **IFS ENS** global ensemble (~9 km), which drives both ICON-CH1-EPS and ICON-CH2-EPS. The LBC feed is refreshed **4× per day**. *(The COSMO GM 2026 slide gives the resolution as "9 (18) km" without explaining the parenthetical — TBD.)*

---

## What it provides
Probabilistic (ensemble) forecasts including:
- Surface and near-surface fields: temperature, humidity, wind, gusts, mean sea level pressure, precipitation, cloud cover
- Upper-air fields on 80 model levels (multi-level parameters)
- Both the **full ensemble** (perturbed members) and the **unperturbed control run**
- **Pollen concentrations** (ICON-CH2-EPS control run only — a `forecast:perturbed=true` search returns nothing): specific number concentration on the lowest full model level (`model_level=80`, `typeOfLevel=generalVerticalLayer`, ~first 20 m above ground). Each type is generated only during its flowering season, so out-of-season variables are simply absent from both the data and the parameter CSV:

  | Pollen type | Variable | Season window |
  |---|---|---|
  | Alder | `ALNUsnc` | Jan 8 – Mar 31 |
  | Hazel | `CORYsnc` | Jan 8 – Mar 17 |
  | Birch | `BETUsnc` | Mar 18 – May 25 |
  | Grasses | `POACsnc` | Apr 1 – Aug 31 |
  | Ragweed | `AMBRsnc` | Jul 9 – Sep 30 |

  The same pollen variables are also published in the hourly KENDA-CH1 analysis dataset.

Constant fields are distributed as separate static files, refreshed alongside the model runs:
- **Horizontal constants** (17 GRIB2 messages, verified by decoding `horizontal_constants_icon-ch1-eps.grib2`): `CLON`, `CLAT` (triangle-centre longitude/latitude), `HSURF` (surface height), `FR_LAND` (land/sea), `FR_LAKE`, `FR_ICE`, `DEPTH_LK` (lake depth), `SOILTYP` (1–9), `PLCOV` (plant cover), `LAI`, `ROOTDP`, `FOR_D`, `SKC` (skin conductivity), and the four sub-grid orography fields `SSO_STDH`, `SSO_GAMMA`, `SSO_THETA`, `SSO_SIGMA`
- **Vertical constants** (81 GRIB2 messages): `HHL`, the geometric height of each half level above mean sea level. Level 1 is the flat model top at exactly 22,000 m; level 81 equals `HSURF`
- **Grid consistency check:** MeteoSwiss recommends verifying that the `uuidOfHGrid` and `uuidOfVGrid` GRIB keys in the static files match those in the forecast file before pairing them

---

## Data availability
- **Is the data free?** Yes
- **License:** CC BY 4.0 (MeteoSwiss Open Data; attribution required) — https://opendatadocs.meteoswiss.ch/general/terms-of-use
- **Is the data downloadable?** Yes
- **Data formats:** GRIB2 (GRIB edition 2). Stock ecCodes decodes most fields to generic WMO shortNames (`2t`, `tp`, `lsm`, `sdor`, `isor`, `anor`, `slor`, `lai`, `ci`, `cl`), but returns `shortName = 'unknown'` for the COSMO-local parameters — `SOILTYP`, `DEPTH_LK`, `ROOTDP`, `FOR_D` and the pollen fields. Use the **COSMO consortium local definitions** (`eccodes-cosmo-resources`) to get COSMO shortNames throughout and to resolve those parameters
- **Grid:** Native icosahedral grid only — forecast GRIB files do **not** contain lat/lon or height; geolocation requires the static horizontal/vertical constants files
- **File granularity:** One file per collection / reference time / lead time / variable / control-or-perturbed. The **control** file holds a single GRIB2 message (`perturbationNumber = 0`); the **perturbed** file holds 10 (ICON-CH1-EPS) or 20 (ICON-CH2-EPS) messages, one per member. `numberOfForecastsInEnsemble` is 11 / 21 in both, counting the control
- **Member ordering caveat:** `perturbationNumber` values inside a perturbed file are **not** in ascending order (an observed ICON-CH1-EPS ordering was 8, 3, 4, 10, 7, 6, 2, 5, 9, 1). Members must be identified by the GRIB key, not by message position
- **Parameter inventory:** 118 parameters for ICON-CH1-EPS (16 multi-level), 121 for ICON-CH2-EPS (18 multi-level), published as a CSV in each collection's STAC assets. The sets are **not** identical: `DBZ` and `SI` are ICON-CH1-EPS only; `DEN`, `DHAIL_MX`, `LPI_MAX` and the pollen fields are ICON-CH2-EPS only. The ICON-CH2-EPS counts are **season-dependent** — pollen fields are multi-level (`HFL`) and drop out of both the data and the CSV outside their flowering windows, so the totals fall to 119 / 16 multi-level when no species is in season. The figures above were counted on 2026-08-15 with grasses and ragweed active
- **GRIB2 encoding:** centre `lssw`, `tablesVersion` 15, `localTablesVersion` 1, grid definition template 101 (unstructured), `grid_simple` packing at 16 bits per value. Product definition templates: 1 (instantaneous ensemble), 11 (accumulated ensemble), 41 (ensemble atmospheric chemical constituent — pollen)
- **Typical file sizes:** ICON-CH1-EPS — single-level 199 B – 2.2 MiB (control) / 1.9 KiB – 22.4 MiB (perturbed); multi-level 19.7 – 177.4 MiB (control) / 197.1 MiB – 1.7 GiB (perturbed). ICON-CH2-EPS — single-level 175 B – 564.7 KiB / 3.4 KiB – 11 MiB; multi-level 4.9 – 43.9 MiB / 97.5 – 877.5 MiB
- **Retention:** **24 hours only.** Files are removed after the availability window; requests for older data return an empty response or HTTP 403. Each STAC item carries an `expires` property set to exactly 24 h after `created`. There is no official long-term archive — users building archives must retain files themselves
- **Boundary note:** Values at the spatial domain boundary may be unreliable
- **Official download location / docs:**
  - https://opendatadocs.meteoswiss.ch/e-forecast-data/e2-e3-numerical-weather-forecasting-model
  - STAC collections:
    - ICON-CH1-EPS: `ch.meteoschweiz.ogd-forecasting-icon-ch1`
    - ICON-CH2-EPS: `ch.meteoschweiz.ogd-forecasting-icon-ch2`

### Access methods
MeteoSwiss exposes the data through the Swiss federal geodata STAC API at `data.geo.admin.ch`. Three documented routes:
1. **Python API** — the `meteodata-lab` library (`meteodatalab.ogd_api`), which loads GRIB2 directly into xarray and supports `ref_time="latest"`. Recommended by MeteoSwiss; it also fetches the `CLON`/`CLAT` coordinates automatically.
2. **REST API (HTTP POST)** — the STAC search endpoint (see below).
3. **STAC Browser** — manual browsing/download per collection.

### Retrieving a forecast file (REST API)
Resolve the download URL with a POST to the STAC search endpoint:

```
POST https://data.geo.admin.ch/api/stac/v1/search
Content-Type: application/json

{
  "collections": ["ch.meteoschweiz.ogd-forecasting-icon-ch1"],
  "forecast:reference_datetime": "2026-07-29T03:00:00Z",
  "forecast:variable": "TOT_PREC",
  "forecast:perturbed": false,
  "forecast:horizon": "P0DT12H00M00S"
}
```

- `forecast:reference_datetime` — model run initialization time (ISO 8601, `Z`)
- `forecast:variable` — the parameter shortName (e.g. `T_2M`, `TOT_PREC`, `U_10M`, `PMSL`)
- `forecast:perturbed` — `false` for the control run, `true` for the perturbed ensemble members
- `forecast:horizon` — lead time as an ISO 8601 duration, e.g. `P0DT00H00M00S` for +0 h, `P0DT12H00M00S` for +12 h

All four filters are optional; omitting them broadens the search. The response is a STAC FeatureCollection, paginated at 100 features with a `next` link. The GRIB file is the pre-signed URL in each feature's `assets[].href`. Files are served from the CSCS object store (`rgw.cscs.ch`), not from `data.geo.admin.ch`.

Downloads are plain GRIB2 with no extra compression, and carry useful `x-amz-meta-*` headers — `model`, `param`, `step`, `date`, `time`, `perturbed`, and `sha256` for integrity checking.

Static grid files are listed on the collection object itself, or via a dedicated endpoint:

```
GET https://data.geo.admin.ch/api/stac/v1/collections/ch.meteoschweiz.ogd-forecasting-icon-ch1/assets
```

Three assets per collection: `horizontal_constants_*.grib2`, `vertical_constants_*.grib2`, and `params_*.csv`.

Because the published data sits on the native icosahedral grid (one value per triangle centre), any regular-grid product must be interpolated by the user from the `CLON`/`CLAT` coordinates; elevation is available from `HSURF`, with land masking via `FR_LAND`.

### Parameter naming
GRIB shortNames follow DWD/COSMO conventions — e.g. `T_2M` (2 m temperature), `TD_2M` (2 m dew point), `TOT_PREC` (total precipitation), `PMSL` (mean sea level pressure), `U_10M`/`V_10M` (10 m wind), `VMAX_10M` (gusts), `CLCT`/`CLCL`/`CLCM`/`CLCH` (cloud cover), `ASWDIR_S`/`ASWDIFD_S` (direct/diffuse shortwave radiation), `CAPE_ML`, `CIN_ML`, `HZEROCL`, `SNOWLMT`, `H_SNOW`, `T_G`. Each collection publishes a continuously updated "Overview of Parameters" CSV (long name, unit, level type, aggregation, etc.) in its STAC assets.

Accumulated fields (`TOT_PREC`, `RAIN_GSP`, `SNOW_GSP`, `GRAU_GSP`, `RUNOFF_S`, `RUNOFF_G`, `DURSUN`) accumulate from the reference time; `TMAX_2M`, `TMIN_2M` and `VMAX_10M` are extrema over the previous hour.

---

## Notes
- **Analysis equivalence:** MeteoSwiss does not distribute analysis fields within these forecast collections. The forecast at **lead time 0** (`P0DT00H00M00S`) is the analysis equivalent — available every 3 h (ICON-CH1-EPS) or 6 h (ICON-CH2-EPS). The full hourly analysis ensemble is published separately as KENDA-CH1.
- **Native grid only:** Unlike DWD's ICON Open Data (which also offers pre-interpolated lat/lon grids), MeteoSwiss publishes only the native icosahedral grid; any regular-grid product must be interpolated by the user.
- **Relationship to other ICON systems:** ICON-CH-EPS shares the ICON dynamical core and non-hydrostatic formulation with DWD's [ICON Global](../../global/germany/icon-global.md) family. It is comparable in role and resolution to DWD's [ICON-D2-EPS](../../../ensemble_models/regional/germany/icon-d2-eps.md) convection-allowing ensemble (2.2 km, 20 members), though ICON-CH1-EPS pushes to ~1 km.
- **Output is probabilistic:** Results should be interpreted as an ensemble (member spread / probabilities), not a single deterministic forecast.
- **Known errors in the official parameter CSV** (verified against decoded GRIB2, July 2026): the pollen rows give `Standard Unit` as `60`, which is the GRIB2 `parameterNumber` for specific number concentration rather than a unit; and `TOT_PREC` is listed as `kg m-2 s-1` although the GRIB message decodes as `kg m**-2` accumulated from reference time (`stepRange 0-6`, PDT 11). Trust the GRIB keys over the CSV for units.
- **Documented vs. actual forecast length:** the MeteoSwiss summary table states 33 h for ICON-CH1-EPS without qualification. Live STAC queries confirm the 03 UTC cycle genuinely extends to 45 h while all other cycles stop at 33 h.
- **24 h retention** is the most operationally significant constraint for downstream archiving.
- **Open Data launch date:** MeteoSwiss dates the public launch of its Open Data offering to **22 May 2025**.
- **Possible future access route (not public):** MeteoSwiss reports a **pre-operational** DestinE Data-bridge deployment (FDB + Polytope) offering semantic access, feature extraction and an OGC EDR API. Whether this will be exposed publicly is not stated; the STAC route above remains the only open channel.
- **Items from the COSMO GM 2026 release package not in the 2 December 2026 notice:** the report (status 16 September 2026) also listed a new **precipitation-type diagnostic (PTYPE)**, subgrid radiation–topography corrections with new EXTPAR fields, and revised APT soil-moisture handling. The ICON Info for 2 December does not mention them, so they are still unconfirmed. Record them under version history only once a notice confirms them. The rest of that package, including 3-D radar reflectivity assimilation (which the report had given a separate end-2026 target), is in the 2 December release.

---

## Recent version history

MeteoSwiss announces changes through two channels, both indexed on the [ICON-CH1/2-EPS changelog page](https://opendatadocs.meteoswiss.ch/e-forecast-data/e2-e3-numerical-weather-forecasting-model-changelog): **"ICON Info"** PDF notices for meteorological and assimilation changes, and plain changelog rows for dataset extensions. Notices cover **ICON-CH1-EPS, ICON-CH2-EPS and KENDA-CH1 jointly** — MeteoSwiss upgrades the three as a single model system, so a notice describing analysis changes is also a forecast change. No model version strings are published on Open Data; upgrades are identified there by effective date and occasionally by an ICON repository commit. The **COSMO GM 2026 report** (speaker notes) does give the internal model and DA versions, recorded below.

Note that the changelog lists five rows but records **four** upgrades: the "2026 Q1" row and the "2026-03-24" row link to two revisions of the same notice — the November 2025 advance announcement and the March 2026 confirmation — not to separate changes. Announced changes that have not yet taken effect are listed separately under **"Upcoming changes"** on the same page.

### 2 December 2026 — radar volume assimilation, urban scheme, gusts (effective 12 UTC run)
*Confirmed on schedule from the live data on 2026-12-02; see the verification bullet below.*
- **Timing:** takes effect in KENDA-CH1 from the 10 UTC analysis cycle and in ICON-CH1-EPS and ICON-CH2-EPS from the 12 UTC forecast cycle.
- **Versions:** ICON commit `5248980f`. The **`localNumberOfExperiment`** GRIB key identifies the configuration: **641** (ICON-CH1-EPS), **743** (ICON-CH2-EPS), **821** (KENDA-CH1). This is the only output change the notice describes. It lists no new, changed or removed parameters and no encoding change.
- **Verification (2026-12-02, control `T_2M` files):**
  - The notice calls the key new, but it was already present with the value **1** in every earlier run.
  - It changes to 641 at the ICON-CH1-EPS 12 UTC run (still 1 at 09 UTC).
  - It changes to 743 at the ICON-CH2-EPS 12 UTC run (still 1 at 06 UTC).
  - It changes to 821 at the KENDA-CH1 10 UTC analysis (still 1 at 09 UTC).
  - **Reading the key:** it is in GRIB2 section 2 (local definition 253 for the forecasts, 254 for KENDA-CH1). Stock ecCodes does not decode it for centre `lssw`, so use `eccodes-cosmo-resources` or read bytes 18–19 of section 2 as a big-endian integer. **This is the first published way to tell model configurations apart in the files.**
  - **Not checked:** whether the parameter inventory is unchanged.
- **Radar volume assimilation:** 3-D reflectivity volume scans from the five Swiss C-band radars are assimilated into KENDA-CH1. ICON computes synthetic volume scans from the simulated fields to compare with the observations. Latent heat nudging stays active alongside.
- **Urban scheme:** a dedicated bulk urban parameterisation replaces the treatment of urban areas as a land-cover class. It covers impervious surface fraction, urban albedo and emissivity, heat storage and anthropogenic heat flux. *(The COSMO GM 2026 report called this TERRA-URB. The notice does not name it.)*
- **Subgrid-scale orography** recalibrated to reduce 10 m wind underestimation in the Alps: higher critical Froude number in KENDA-CH1 and ICON-CH1-EPS, reduced low-level blocking drag in ICON-CH2-EPS. No values given.
- **Other physics:** turbulence now includes heating from TKE dissipation, and the separated horizontal shear mode length scale is reduced. Trace gases are updated to present-day values, slightly increasing surface downward longwave. Rayleigh damping is adapted to resolution in ICON-CH1-EPS and KENDA-CH1. Surface fluxes over snow beneath high vegetation are reduced, and a bug in applying snow analysis increments is fixed.
- **Gust diagnostic changed:** it uses a 10-minute average of the 10 m wind, with a new limiter on the gust increment when the 10 m wind is large (gust fronts, valley winds, ridge standing waves). **`VMAX_10M` series are not homogeneous across this date.**
- **Night-time visibility diagnostic changed:** the day–night conversion factor is recalibrated, following a DWD change to ICON-D2. Diagnosed night visibility below 500 m (e.g. fog) becomes lower. **`VIS` series are not homogeneous across this date.** MeteoSwiss has not yet verified the impact on visibility skill.
- **Expected effects (per MeteoSwiss):**
  - slightly better precipitation up to about +6 h in convective summer situations, with less spurious light rain (minor in winter);
  - reduced nocturnal 2 m temperature cold bias at urban stations, in summer and winter;
  - less overestimation of strong gusts on ridges and in thunderstorm outflows, though underestimation may grow slightly where gusts are already underestimated, and gusts are slightly weaker in foehn;
  - slightly less 10 m wind underestimation in the Alps.
- No user action required, per the notice.
- **Source:** [ICON Info, 2 December 2026](https://opendatadocs.meteoswiss.ch/assets/files/2026-12-02%20ICON-Info-d599b4df5be92abc440457a463ef4192.pdf)

### 12 August 2026 — Adaptive Parameter Tuning (effective 12 UTC run)
- **Versions:** ICON `icon-2025.10-mch-1.0`, DACE `2.27` (COSMO GM 2026 report). Introduced in KENDA-CH1 at 10 UTC and in both forecast ensembles at 12 UTC.
- **Adaptive Parameter Tuning (APT)** introduced (Zängl 2023, 2026). Empirical land-surface parameters governing 2 m temperature and 2 m relative humidity are now adjusted automatically and continuously from time-averaged KENDA-CH1 analysis increments, varying in both time and space. The increment memory lives in the assimilation cycle and is passed to the forecasts at initialisation. **Consequence worth recording: the surface configuration is no longer static between upgrades** — these parameters drift with recently observed model error rather than being fixed at release.
- Improvement is uneven across components: largest in KENDA-CH1, moderate in ICON-CH1-EPS, smallest in ICON-CH2-EPS — MeteoSwiss attributes the last to errors diagnosed on the 1 km analysis grid not always being representative of the 2.1 km forecast grid.
- Mean error and error standard deviation both fall for `T_2M` and `RELHUM_2M` against surface and radiosonde observations. **`TD_2M` error standard deviation degrades slightly** — an expected trade-off, since dew point is derived from the tuned temperature and humidity fields. Wind, pressure, cloudiness and precipitation are essentially unaffected.
- **Sea-surface and soil perturbations added to the KENDA-CH1 LETKF**, alongside a LETKF software update: sea-surface temperature, soil temperature and soil water content are now perturbed. This **increases ensemble spread in `T_2M` and `TD_2M`** in both forecast ensembles, which MeteoSwiss describes as a more realistic representation of forecast uncertainty. Relevant when comparing spread or reliability statistics across this date.
- **External parameter fields corrected**, removing block-pattern artefacts in direct downward shortwave radiation. The ERA5 topography used to compute the reference pressure for vertical distribution of aerosol optical thickness is now bilinearly interpolated to the ICON grid instead of conservatively remapped; a sea-salt AOT artefact was also fixed, with only minor effect over the Alpine domain. ICON model repository commit `11fc76ba`.
- Further items listed only in the COSMO GM 2026 report: additional **stratocumulus and interception-store tuning**, **AMDAR thinning**, and alignment of the DA configuration with DWD.
- No user action required; no GRIB2 encoding change.

### 21 July 2026 — extended open data variable set
- Both collections extended with additional **radiation, cloud, hydrology, soil, lake, visibility and diagnostic** variables. MeteoSwiss published only this category list, not a per-field inventory, and the release date was itself backfilled into the changelog on the day.
- The parameter counts recorded under **Data availability** already reflect this extension (re-verified against the live parameter CSVs, 2026-08-15).
- **Includes the orographic-shading radiation outputs foreshadowed in the March 2026 notice.** `ASWDIR_S_OS` and `ASWDIFU_S_OS` — direct and upward diffuse shortwave at the surface *including* orographic shading but *excluding* slope correction — are present in both collections. They appear in the parameter CSV and in live data but are **not described anywhere in the MeteoSwiss prose documentation**; the March 2026 ICON Info is the only source explaining their semantics.
  - **Encoding trap (verified by decoding, 2026-08-15):** `ASWDIR_S_OS` and `ASWDIR_S` are *indistinguishable by GRIB2 parameter identification* — both decode as discipline 0, `parameterCategory` 4, `parameterNumber` 198, product definition template 11, identical `stepRange`. They differ only in `typeOfFirstFixedSurface`: **208** (a local surface type; stock ecCodes reports `typeOfLevel = unknown`) for the `_OS` variant, against **1** (ground or water surface) for the standard field. Tooling that keys on parameter number alone will silently conflate the two.
  - Values behave as documented: in the 0–7 h average from the 2026-08-14 06 UTC ICON-CH1-EPS control run, `ASWDIR_S_OS` was less than or equal to `ASWDIR_S` at every one of the 1,147,980 cells, differing at 24,352 of them (2.1%), maximum reduction 259.3 W m⁻² — shading removes direct beam in shaded cells only.
- Other fields in the current inventory consistent with the listed categories: `VIS`; `CEILING`, `HBAS_SC`, `HTOP_SC`; `RUNOFF_S`, `RUNOFF_G`, `W_SNOW`, `RHO_SNOW`, `SNOWC`; `W_SO`, `W_SO_ICE`, `W_I`, `T_SO`; `T_MNW_LK`, `T_WML_LK`, `T_BOT_LK`, `C_T_LK`, `H_ML_LK`; `ALB_DIF`, `ALB_RAD`, `ASWDIFU_S`. *TBD: no pre-extension inventory snapshot exists, so this mapping is inferred from the category list rather than confirmed field by field.*

### 21 May 2026 — pollen added to ICON-CH2-EPS
- ICON-CH2-EPS extended with pollen specific number concentration on the lowest full model level, control member only. See **What it provides** for the five species and their seasonal windows. Not added to ICON-CH1-EPS, which remains without pollen fields.

### 24 March 2026 — precipitation, radiation and temperature (effective 12 UTC run)
- **Versions:** ICON `icon-2024.10-mch-1.0`, DACE `2.23` (COSMO GM 2026 report). Introduced in KENDA-CH1 at 10 UTC and in both forecast ensembles at 12 UTC. Technical changes alongside: CSCS software stack v8 and CUDA graphs in the forecast models.
- **Single-moment cloud microphysics recalibrated** to reduce local overestimation of high precipitation intensities (> 5 mm/h), chiefly in convective situations: the saturation adjustment now permits supersaturation in updrafts (1% per 2 m s⁻¹ of updraft speed, capped by the cloud-liquid-to-specific-humidity ratio); the assumed rain drop size distribution shape now depends on local specific rainwater content, with the large-droplet shift applied only at light-to-moderate values; snow-to-graupel conversion efficiency by riming reduced; snow terminal fall velocity slightly reduced.
  - Caveats stated by MeteoSwiss: mean precipitation over larger regions and catchments is **not** substantially reduced; intense winter precipitation degrades slightly where it was already underestimated; and **summer convective precipitation ensemble spread is slightly reduced**.
- **Slope correction and orographic shading of shortwave radiation activated**, substantially cutting the overestimation of global radiation and sunshine duration in Alpine valleys (largest reduction in winter, present in all seasons) and the winter daytime warm bias there. The Swiss Plateau is virtually unaffected.
  - **Existing surface radiative flux output fields were unchanged in definition** — the corrections are applied only after those variables are written out. **`DURSUN` is the exception: its definition changed on this date.** Sunshine duration series spanning 24 March 2026 are not homogeneous.
- **Vertical turbulent mixing reduced over sloped terrain** — a slope-dependent reduction of both the near-surface minimum vertical diffusion coefficient and the laminar transfer resistance, enhancing nocturnal cooling. Substantially reduces the nocturnal Alpine-valley warm bias and the 2 m relative humidity bias; slightly degrades Alpine mountain stations, where an existing cold and moist bias grows.
- **KENDA-CH1 observation handling revised:** the artificial relative humidity saturation adjustment was removed (values above 96% were previously forced to 100%); surface stations without pressure measurements are now assigned model surface pressure at the nearest grid point instead of a standard-atmosphere estimate; SYNOP stations above 3000 m are excluded; sub-hourly SYNOP data are discarded; and a new LETKF version was introduced.
- A bug was fixed in the post-processing tool that interpolates output to the Swiss coordinate system (LV03 / LV95), so the nearest-neighbour point may differ from before at some locations. This affects the Swiss-grid post-processed products, not the native-grid GRIB2 distributed through Open Data.
- Announced first on 12 November 2025 for "Q1 2026", then re-issued on 12 March 2026 with the confirmed date; both PDFs remain linked from the changelog. MeteoSwiss reserves the right to postpone such introductions when severe weather warnings are in force, giving 24 h notice — which is why announced and effective dates can diverge.

---

## Official documentation
- MeteoSwiss Open Data — ICON-CH1/2-EPS: https://opendatadocs.meteoswiss.ch/e-forecast-data/e2-e3-numerical-weather-forecasting-model
- ICON-CH1/2-EPS changelog: https://opendatadocs.meteoswiss.ch/e-forecast-data/e2-e3-numerical-weather-forecasting-model-changelog
- ICON forecasting systems overview: https://www.meteoswiss.admin.ch/weather/warning-and-forecasting-systems/icon-forecasting-systems.html
- Ensemble data assimilation (KENDA): https://www.meteoswiss.admin.ch/weather/warning-and-forecasting-systems/icon-forecasting-systems/ensemble-data-assimilation.html
- KENDA-CH1 analysis data: https://opendatadocs.meteoswiss.ch/e-forecast-data/e5-numerical-weather-analysis-data
- Terms of use (CC BY 4.0): https://opendatadocs.meteoswiss.ch/general/terms-of-use
- Example notebooks (data retrieval to visualization): https://github.com/MeteoSwiss/opendata-nwp-demos

### Key references
- Fuhrer, O. (2026). *Operational NWP and projects at MeteoSwiss.* COSMO General Meeting 2026, 17 September 2026.
