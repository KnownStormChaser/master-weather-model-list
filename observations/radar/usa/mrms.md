# MRMS (Multi-Radar/Multi-Sensor System)

## What this is
The Multi-Radar/Multi-Sensor System (MRMS) is NOAA's operational system for
fusing the US weather-radar network with other sensors into a seamless,
quality-controlled gridded mosaic. Fully automated algorithms integrate every
NEXRAD/WSR-88D radar (plus Canadian radars near the border) with rain gauges,
surface and upper-air observations, lightning detection, satellite, and NWP
model fields to produce 100+ decision-support products on a ~1 km grid, updated
every 2 minutes over the contiguous US and southern Canada. Products span
reflectivity mosaics (including true 3D mosaics), quantitative precipitation
estimation, rotation and hail diagnostics, lightning density, and derived
hydrologic and severe-weather guidance.

MRMS is an observational/analysis product, not a forecast model — it is a
present-state mosaic of what the sensors are seeing, quality-controlled and
merged. A small minority of the suite is derived short-range guidance (see
Scope note). It became operational at NCEP in 2014 and is the operational
successor to the WDSS-II and NMQ research systems. Its output is a foundational
input to US operational NWP and hydrology.

---

## Who operates it
- **Operator / coordinating programme:** NOAA / National Severe Storms Laboratory (NSSL); operational production at NOAA/NWS/NCEP. Co-developed with the Cooperative Institute for Severe and High-Impact Weather Research and Operations (CIWRO, formerly CIMMS) / University of Oklahoma.
- **Country / region:** United States. The primary CONUS domain's composite extends over southern Canada and northern Mexico; separate OCONUS domains cover Alaska, the Caribbean/Puerto Rico, Guam, and Hawaii (served as subtrees under `2D/` and under each `3D*/` tree on the NCEP server, and as top-level folders on AWS).
- **Data distributor:** NOAA Open Data Dissemination (NODD) via AWS; NCEP real-time HTTP server.

---

## Network composition
Built on the US **NEXRAD / WSR-88D** network (~160 S-band dual-polarization
radars) plus Canadian radars near the border. MRMS is genuinely *multi-sensor*:
beyond radar it ingests rain gauges, surface and upper-air observations, NLDN
lightning, satellite, and NWP model fields (RAP; NSSL's build history says HRRR
data was added in v11.0 — which model feeds which product is TBD) — so the products are a blended
analysis rather than raw radar. The grid is a regular latitude/longitude
(Plate Carrée) mesh at 0.01° (~1 km); the 3D reflectivity and dual-pol mosaics
are provided on 33 CAPPI levels from 500 m to 19,000 m MSL.

---

## Products
Current operational build: **v12.3.1** (4 February 2026). As of December 2026 the
NCEP server lists 126 CONUS product folders directly under `2D/`, plus 18 FLASH
products under `2D/FLASH/` and the four OCONUS domain subtrees. NSSL's published
product table is still the v12.2 version (151 entries). Most 2D fields update every
2 minutes; accumulations update at their stated windows.

- **Reflectivity mosaics:** 2D composite and base reflectivity (optimal-method and max-ref variants), composite-reflectivity height, and Level-III high-resolution echo top (HREET) and VIL. True **3D mosaics** — reflectivity (`MergedReflectivityQC`), RhoHV, and Zdr — each on 33 CAPPIs (500–19,000 m). The 3D gridded mosaics are the key discriminator from a 2D-only radar composite.
- **Precipitation (QPE):** surface precipitation type (`PrecipFlag`), radar precipitation rate, radar-only and multi-sensor (gauge-corrected) QPE, and 1/3/6/12/24/48/72-hour accumulations; plus Radar Quality Index and gauge-influence indices.
- **Rotation / severe:** azimuth shear at multiple AGL layers (`MergedAzShear_0-2kmAGL`, `MergedAzShear_3-6kmAGL`) and rotation tracks over 30 min to 24 h windows (`RotationTrack*` and mid-level `RotationTrackML*`); hail (MESH and its 30 min–24 h maxima, POSH, SHI) and related diagnostics.
- **Lightning:** NLDN cloud-to-ground density at 1/5/15/30-minute windows (CONUS only); lightning probability for the next 30 and 60 minutes (`LightningProbabilityNext30min`, `...Next60min`); and lightning-jump grids (`LtgJumpGrid`, `LtgJumpGrid_Max_005min`). The probability and jump grids are on AWS from 21 July 2022.
- **Environment / model:** surface temperature, wet-bulb temperature, warm-rain probability, and freezing/melting-level heights (from RAP), used in precipitation typing.
- **Hydro (FLASH):** flash-flood guidance — streamflow, unit streamflow, soil saturation — derived nowcast/forecast fields (out to ~6 h).
- **Nowcast (ANC):** 1-hour reflectivity forecast and next-hour convective likelihood.
- **ProbSevere:** object-based severe-storm probabilities, distributed as JSON (`MRMS_PROBSEVERE_YYYYMMDD_HHMMSS.json`; **not** gridded GRIB2). Upgraded from ProbSevere v2 to v3 in MRMS v12.3 (August 2025), which also re-enabled GOES-East ABI inputs and changed the output format.

---

## Data availability
- **Is the data free?** Yes — no account, no registration.
- **Is the data downloadable?** Yes.
- **Access tier:** Open (no account, no registration).
- **Data formats:** GRIB2, gzip-compressed (`.grib2.gz`). ProbSevere as JSON (non-gridded).
- **Update cadence:** Real-time; 2-minute update cycle for most 2D products.
- **Primary access:**
  - **NCEP real-time HTTP:** https://mrms.ncep.noaa.gov/ — top-level trees `2D/`, `3DRefl/`, `3DRhoHV/`, `3DZdr/`, `ProbSevere/`. The CONUS products sit directly under `2D/` as per-product subfolders, with FLASH grouped under `2D/FLASH/` (e.g. `2D/FLASH/QPE_ARI01H/`). The OCONUS domains are nested as `ALASKA/`, `CARIB/`, `GUAM/`, `HAWAII/` inside `2D/` and inside each `3D*/` tree. The `3D*/` trees hold one folder per CAPPI level (e.g. `3DRefl/MergedReflectivityQC_00.50/` … `_19.00/`, 33 levels). (`RIDGEII/` is rendered imagery — see Notes.)
  - **Filename convention:** `MRMS_<Product>_<level>_<YYYYMMDD>-<HHMMSS>.grib2.gz`, timestamped in UTC. 2D surface fields such as `PrecipRate` fall on the even 2-minute mark; reflectivity mosaics carry seconds (e.g. `-000036`). `<level>` is `00.00` for 2D surface fields and `00.50` for most reflectivity-based fields; the `3D*/` trees carry per-CAPPI-level files. A rolling `MRMS_<Product>.latest.grib2.gz` in each folder always points to the most recent file.
    - Example (timestamped): `https://mrms.ncep.noaa.gov/2D/PrecipRate/MRMS_PrecipRate_00.00_20261211-042000.grib2.gz`
    - Example (rolling latest): `https://mrms.ncep.noaa.gov/2D/PrecipRate/MRMS_PrecipRate.latest.grib2.gz`
  - **AWS Open Data:** `s3://noaa-mrms-pds` (region `us-east-1`, no account: `aws s3 ls --no-sign-request s3://noaa-mrms-pds/`); browse at https://noaa-mrms-pds.s3.amazonaws.com/index.html. Same filenames as NCEP, but a **different layout**: the domain is the top-level folder, the level is part of the product folder name, and files are grouped by date — `CONUS/<Product>_<level>/<YYYYMMDD>/MRMS_<Product>_<level>_<YYYYMMDD>-<HHMMSS>.grib2.gz` (e.g. `CONUS/MergedReflectivityQCComposite_00.50/20261211/`). Top-level folders: `CONUS/`, `ALASKA/`, `CARIB/`, `GUAM/`, `HAWAII/`, plus `CONUS_5KM/` (5 km versions of two reflectivity products), `ANC/` (nowcast), `ConvectProb/` and `ProbSevere/` (date folders), and `unsupported/` (non-operational products, out of scope). FLASH products are flattened into `CONUS/FLASH_*`, and the lightning grids carry a `_scale_1` suffix instead of a level (e.g. `CONUS/LtgJumpGrid_scale_1/`).
- **New-data notifications:** SNS `arn:aws:sns:us-east-1:123901341784:NewMRMSObject` (Lambda and SQS protocols only).
- **Archive depth:** The NCEP HTTP server is a short rolling real-time window; the AWS bucket holds the operational archive, starting 14 October 2020 — the v12.0 implementation date — for the core CONUS products (verified December 2026). There are no v11 holdings in the bucket. Products added later start later (e.g. the lightning probability and jump grids from 21 July 2022).
- **Licence:** NOAA Open Data Dissemination (NODD) — open to the public and usable as desired; as a U.S. Government work, effectively public domain (CC0-equivalent). Attribution requested; no stating or implying NOAA endorsement; modified data must not be presented as original, unaltered NOAA data.

---

## Scope note
- **Observation vs forecast.** MRMS is predominantly an observational/analysis mosaic (reflectivity, QPE, rotation, lightning) and belongs in the observations section on that basis. The suite bundles a small set of *derived* short-range guidance — FLASH flash-flood forecasts (to ~6 h) and the ANC 1-hour reflectivity nowcast. These are noted rather than excluded; the core product identity is observational.
- **Legacy NMQ sharing policy is superseded.** An older "MRMS/NMQ Dataset Sharing Policy" (Gourley & Howard, NSSL) carries restrictive language — requests not to redistribute without NSSL permission and not to duplicate methods to mimic the dataset. That document governs the *experimental NMQ research data streams* and does **not** apply to the operational product, which is distributed under NODD's open terms. The License field above reflects the operational feed; the NMQ policy is legacy and non-applicable here.
- **Software vs data.** The University of Oklahoma retains commercial-licensing rights to the MRMS *software*. This concerns the processing code, not the output data — the operational data itself carries no such restriction.

---

## Notes
- **Multi-sensor, not raw radar.** MRMS blends radar with gauges, lightning, satellite, and RAP model fields — it is a merged analysis, and QPE in particular is a multi-sensor product.
- **Relationship to NWP and hydrology.** MRMS reflectivity and QPE feed operational US systems — radar reflectivity assimilation in HRRR/RAP, and rainfall input to hydrologic and flash-flood modeling — closing the loop with those model entries.
- **Data feed vs viewer.** `RIDGEII/` on the NCEP server is the RIDGE II imagery/tile service (rendered raster), not gridded data — viewer-only and out of scope. The gridded feed is `2D/` and the `3D*/` trees.
- **Version caution.** The v11→v12 upgrade (14 Oct 2020) added and discontinued products and changed the underlying science. Later v12.x builds changed processing (QPE, QC, dealiasing, ProbSevere) without announcing product renames. Long time series should account for these changes.
- **Non-GRIB2 product.** The ProbSevere JSON output is object-based, not gridded — flag if the catalog prefers to scope the entry to the GRIB2 gridded suite only.

---

## Recent version history
- **v12.3.1 — 4 February 2026 (SCN 26-07):** patch — updates to the radar dealiasing program; bug fix for the Langley Hill, WA radar (KLGX).
- **v12.3.0 — 5 August 2025 (SCN 25-46, moved from 22 July):** support for WSR-88D VCP 34; ProbSevere upgraded from v2 to v3 (re-enables GOES-East ABI data; output format changes); Multi-PRF Dealiasing Algorithm (MPDA) support for VCPs 212/215, improving rotation tracks; faster lightning-probability computation; better melting-layer delineation and Radar Quality Index for warm-season multi-sensor QPE; updated clutter/blockage handling and wind-farm tables. No product additions, removals or renames were announced.
- **v12.2.6 — 28 November 2023:** adapted to new Canadian radar scanning strategies, after a June 2023 ECCC change had caused Canadian radars to drop out of MRMS.
- **v12.2.0 — 22 April 2022:** handled Canada's switch from single-pol C-band to dual-pol S-band radars; radar QC, bright-band and gauge-ingest updates.
- **v12.1.0 — 24 February 2021:** added the Alamosa, CO radar; shorter latency for multi-sensor QPE Pass 1 and 2; new radar-only QPE accumulated since 12 UTC (`RadarOnly_QPE_Since12Z`).
- **14 October 2020 — v11 → v12:** new products introduced, others discontinued, science and QC upgraded across the suite — radar-only QPE moved to a synthetic dual-pol method, multi-sensor QPE became two-pass, and MRMS/FLASH products were added for the OCONUS domains.
- **2014:** MRMS became operational at NCEP, superseding the WDSS-II / NMQ research systems.

---

## Official documentation
- MRMS project page: https://www.nssl.noaa.gov/projects/mrms/
- Operational product tables: https://www.nssl.noaa.gov/projects/mrms/operational/tables.php
- MRMS operational build history (NSSL): https://inside.nssl.noaa.gov/mrms/?p=646
- SCN 25-46 (v12.3): https://www.weather.gov/media/notification/pdf_2025/scn25-46_Updated_MRMS_v12.3.pdf
- SCN 26-07 (v12.3.1): https://www.weather.gov/media/notification/pdf_2026/scn26-07_MRMS_patch_v12.3.1_Upated_aaa.pdf
- NCEP real-time HTTP server: https://mrms.ncep.noaa.gov/
- AWS Open Data registry: https://registry.opendata.aws/noaa-mrms-pds/
- Zhang et al. (2016), *MRMS QPE: Initial Operating Capabilities*, BAMS: https://doi.org/10.1175/BAMS-D-14-00174.1
- Smith et al. (2016), *MRMS Severe Weather and Aviation Products: Initial Operating Capabilities*, BAMS: https://doi.org/10.1175/BAMS-D-14-00173.1
