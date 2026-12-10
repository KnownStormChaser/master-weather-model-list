# ALADIN Slovenia (ALADIN-SI)

## What this model is
ALADIN Slovenia (ALADIN-SI) is a **regional limited-area deterministic numerical weather prediction (NWP) model** operated by the Slovenian Environment Agency (ARSO).

It is part of the **ALADIN limited-area model system** (developed within the ALADIN consortium and the **RC LACE** regional cooperation, now under the **ACCORD** umbrella) and is used for short-range weather forecasting over Slovenia and surrounding regions, with particular relevance to forecasting in complex Alpine and sub-Mediterranean terrain. It also serves as the meteorological driver for ARSO's downstream **air-quality (CAM-X)** and **ocean (NEMO)** modeling systems.

---

## Who runs it
- **Organization:** Slovenian Environment Agency (ARSO)
- **Country / region:** Slovenia

---

## What area it covers
- **Coverage:** Slovenia and surrounding Central / South-East European regions (native model domain). The openly distributed GRIB covers a smaller footprint — Slovenia and immediate surroundings only; see *Data availability → Distributed grid*.
- **Domain details (native model grid):** 300 × 300 horizontal grid points at 4.4 km spacing (≈ 1320 km across) as of the April 2026 ACCORD ASW poster, centered over Slovenia and the eastern Alps / northern Adriatic. The grid was 432 × 432 (≈ 1900 km across) through at least the March 2025 ASW poster; it was reduced to 300 × 300 by April 2026 (see Notes). **This is the model's internal computational grid;** the downloadable GRIB is regridded to a smaller regular lat/lon window (111 × 71, ~4.4 km effective) — see *Data availability → Distributed grid*.

---

## Basic details
- **Model type:** Regional deterministic NWP (limited-area)
- **Model system / core:** ALADIN (ALARO-1vB physics package; code cycle cy43t2_bf10)
- **Dynamical formulation:** Hydrostatic (ALADIN spectral limited-area dynamical core)
- **Convection-allowing:** No (4.4 km grid; deep convection is parameterized via the ALARO physics)
- **Horizontal resolution:** ~4.4 km
- **Grid dimensions (native model grid):** 300 × 300 horizontal grid points (April 2026 ASW poster; previously 432 × 432 through at least the March 2025 poster — see Notes). The **distributed** GRIB is a different, smaller grid — 111 × 71 regular lat/lon — see *Data availability → Distributed grid*.
- **Vertical levels:** 87
- **Time step:** 180 s
- **Forecast length:** Up to **72 hours**
- **Update frequency / cycles:** **4× daily on the download server** (00/06/12/18 UTC, all to +72 h; ARSO's GRIB documentation describes the feed as refreshed every 6 h). Operationally ARSO runs **8 per day** — 4 × +72 h plus 4 × +36 h intermediate runs, per its 2020–2026 status posters (see *Recent version history*). The intermediate runs aren't published.
- **Cut-off time:** ~110 min after nominal (operational long cut-off)
- **Temporal output resolution:** Hourly — every field (surface and all four pressure levels) is output at every step from +0 to +72 h.

---

## Data assimilation
- **Data assimilation:** Yes
- **Method / cadence:**
  - **Atmosphere:** 3-hourly **3D-Var** with a static, downscaled ensemble **B-matrix**
  - **Soil / surface:** **Optimal Interpolation (OI)**
- **Observations assimilated** (mostly via the **OPLACE** RC LACE preprocessing system):
  - **Surface:** SYNOP, OPLACE AWS (T2m, RH2m, U10m, P)
  - **Radiosondes:** OPLACE obsoul (T, U, q)
  - **Aircraft:** AMDAR / ACARS, Mode-S EHS / MRAR (T, U)
  - **Atmospheric motion vectors:** EUMETSAT, EUMETSAT HR (U)
  - **Radiances:** MSG SEVIRI, NOAA-19 (AMSU-A, MHS), Metop-A/B/C (AMSU-A, MHS, IASI)
  - **Scatterometer:** ASCAT, OSCAT (U10m over sea)
  - **GNSS:** EGVAP ZTD (passive monitoring only)
- **Note:** OPERA radar reflectivities are used in the ARSO 1.3 km nowcasting system (NWCRUC), **not** in ALADIN-SI itself.

---

## Initial and boundary conditions
- **Initial conditions:** From the ALADIN-SI 3D-Var / OI analysis (assimilation cycle every 3 h)
- **Lateral boundary conditions:** **ECMWF IFS** (with a 6 h lag); coupling at 1 h frequency in the assimilation cycle and 3 h frequency in the forecast
- **Initialization:** Space-consistent LBC at initial time; no separate initialization step

---

## What it provides
Deterministic forecasts of:
- total precipitation — a single **Total Precipitation** field (WMO param 61), accumulated from run start (+0 → step), output hourly. Not split into rain/snow.
- total cloud cover
- surface and mean sea-level pressure
- near-surface temperature, relative humidity, and wind (2 m / 10 m)
- **geopotential**, temperature, relative humidity, and wind at standard pressure levels
  (925 hPa, 850 hPa, 700 hPa, 500 hPa)
- model orography (surface geopotential) — at step 0 only, in place of precipitation

Each hourly GRIB file holds **28 messages**: 7 surface/near-surface fields + 5 fields × 4 pressure levels + precipitation (or orography at step 0). **Unit traps:** relative humidity (2 m and pressure-level) and total cloud cover are **fractions (0–1)**, not %. *(Verified from the 2026-12-10 00 UTC run.)*

Operationally also serves as the meteorological driver for ARSO's downstream **CAM-X** (air quality) and **NEMO** (ocean) modeling systems.

---

## Data availability
- **Is the data free?** Yes
- **License:** Open with mandatory attribution. ARSO publishes information from meteo.arso.gov.si as freely reusable on the condition that the source is cited as "Vir: Agencija Republike Slovenije za okolje" or "Vir: ARSO" (in English: "Source: Slovenian Environment Agency" or "Source: ARSO"). Mandatory attribution is stipulated by **Article 14 of the Slovenian Act on the State Meteorological, Hydrological, Oceanographic and Seismological Service** (Official Gazette of the Republic of Slovenia, No. 60/17). No specific named open-data licence (e.g., CC BY) is asserted; reuse terms are governed by the ARSO site policy and Slovenian law.
- **Is the data downloadable?** Yes
- **Data formats:** GRIB edition 1, one `.grb` message file per hourly step, packaged as a per-run ZIP.
- **Distributed grid:** The downloadable product is **not** the native 300 × 300 Lambert model grid. It is a **regular lat/lon 111 × 71 grid** covering **11.625–17.895 °E, 44.642–47.407 °N** (Slovenia + immediate surroundings, ~485 × 306 km) at 0.057 ° × 0.04 ° (~4.4 km effective). GRIB centre code 219 (ARSO), WMO parameter table 2. *(Verified from the 2026-07-13 00 UTC run, and re-verified unchanged on the 2026-12-10 00 UTC run.)*
- **File naming:** `nwp_YYYYMMDD-HHMM.zip` (run) containing `nwp_YYYYMMDDHH_SSSS.grb` (step in hours, zero-padded, +0000 to +0072).
- **Retention:** Roughly the last four cycles (00/06/12/18 UTC) — a rolling ~24 h window.
- **Availability / latency:** Each run ZIP (~30 MB) appears about **3 h** after the cycle time (e.g. the 00 UTC run at ~03:02 UTC; December 2026).
- **Official download location:**  
  https://meteo.arso.gov.si/uploads/probase/www/model/data/

---

## Notes
- This entry describes the **operational ALADIN-SI regional forecast model** (4.4 km, up to +72 h). The configuration was documented essentially unchanged across ARSO operational status posters from the 2020 EWGLAM poster (the earliest on file) through the March 2025 ACCORD ASW poster (still 432 × 432). The only observation-list change over that span is GNSS **ZTD** (passive monitoring), which is present from the April 2021 ASW poster onward and absent from the 2020 poster. The April 2026 ACCORD ASW poster documents a reduced **300 × 300** grid at the same 4.4 km resolution — a roughly 1900 → 1320 km domain narrowing — which coincides with ARSO switching off its old HPC and moving to a self-built intermittent cluster. The poster does not state the reason for the smaller domain, so the compute-driven link is inferred (**flag for verification**).
- ARSO additionally runs a number of related but distinct ALADIN-based systems that are **not** the same product as ALADIN-SI and are not described here:
  - **ALARO-RUC (NWCRUC)** — a non-hydrostatic 1.3 km rapid-update nowcasting system over the North Adriatic (cy43t2_bf10, ALARO-1vB, 600 × 600 points, 87 vertical levels, 60 s time step). It has hourly 3D-Var + OI assimilation including OPERA radar reflectivity (ingested via the NIMBUS production lines as of 2024). The system was pre-operational from July 2021 and operational as of ARSO's September 2023 EWGLAM poster. As of the March 2025 ASW poster it ran **+36 h forecasts every hour (24 cycles/day)**; the April 2026 ASW poster documents a reduced cadence of **+36 h forecasts every two hours (12 cycles/day)**, coinciding with the migration to the self-built intermittent cluster (the March 2025 poster noted the test machine could not meet the sub-1 h compute target for a +36 h ALARO-RUC run). Cutoff times are 70 min after nominal for assimilation and 35 min for production; output every 5 min. *(Grid was documented as 589 × 589 in earlier sources; the 2025 and 2026 posters both give 600 × 600.)*
  - **ALADIN for SEE-MHEWS-A (SEEMHEWS)** — a non-hydrostatic 2.5 km configuration, 87 vertical levels, run on ECMWF Atos infrastructure as part of the South-East European Multi-Hazard Early Warning Advisory System. Uses the same model version and assimilation setup as operational ALADIN-SI; runs twice daily to +72 h with a ~10 h cut-off. The grid was documented as 1429 × 1141 points through the March 2025 ASW poster and as 1440 × 1152 in the April 2026 ASW poster.
  - **C-LAEF AlpeAdria (CLAEF1k / C-LAEF1k)**
    - **What it is:** A 1.0 km convection-permitting, non-hydrostatic **lagged ensemble** (16 perturbed members + 1 control), developed and operated jointly by ARSO, **GeoSphere Austria** and **DHMZ**.
    - **Configuration (per the April 2026 ASW poster):** 3D-EnVar + 3D-Var, 90 vertical levels, 1500 × 1320 points, and a 45 s time step. An incremental analysis update (IAU, 5-minute window) was introduced to reduce spin-up after the 3D-EnVar analysis.
    - **Status:** The April 2026 poster targeted operational status by the end of Q2 2026. Interpolated output replaced GeoSphere's 2.5 km products on the public feed in June 2026, and GeoSphere announced the system as operational on 22 September 2026.
    - **Open data and catalog entries:** GeoSphere Austria publishes it as open data under CC BY 4.0. It is cataloged as [C-LAEF AlpeAdria](../../../ensemble_models/regional/austria/c-laef-alpeadria.md) (ensemble) and [C-LAEF AlpeAdria deterministic](../austria/c-laef-alpeadria-deterministic.md) (control member).
    - **Coverage of the public grid:** About 43.0–51.5 °N, 5.0–22.6 °E, which covers all of Slovenia.
    - **ARSO distribution:** ARSO's own download server (`/uploads/probase/www/model/data/`) carries only the ALADIN-SI run ZIPs, with no C-LAEF AlpeAdria files (checked 4 October 2026).
- ARSO's open **1 km INCA nowcast** (temperature, wind, precipitation, sky openness) is published at a sibling endpoint (`.../www/nowcast/data/`) and catalogued as [ARSO Nowcast — INCA](../../../nowcasting_models/regional/slovenia/arso-nowcast.md).
- ARSO also contributes to the EU **Destination Earth (DE_330)** initiative — providing IFS-driven LBCs over a large European domain (DEOL) and observation monitoring with 30 min and 12 h cut-offs to support local DestinE digital twins. This is a separate activity from ALADIN-SI.
- **Near-term development** includes migration from cy43t2 to **cy48t3 (export)** with 3D-Var via **OOPS** — the March 2025 ASW poster reports cy48t3 running ~15 % faster than cy43t2 but with hybrid MPI/OpenMP segmentation-fault issues still under investigation on the test cluster — and cooperation with DHMZ on **all-sky IR radiances** (IASI, IRS). (The C-LAEF AlpeAdria 1 km ensemble, previously listed here as near-term development, went operational in 2026; see above.)

---

## Recent version history

### April 2026 — Domain reduction to 300 × 300; migration to intermittent cluster
The operational ALARO 4.4 km grid was reduced from **432 × 432** (≈ 1900 km across) to **300 × 300** (≈ 1320 km across), at the same 4.4 km / 87-level resolution. This coincides with ARSO switching off its decade-old SGI ICE X HPC and moving operations to a self-built intermittent AMD EPYC cluster, pending procurement of a new system. The poster does not state the reason for the smaller domain, so the compute-driven link is inferred (**flag for verification**). The 8-runs/day cadence (4 × +72 h, 4 × +36 h) is unchanged.

### ~2021 — GNSS ZTD added to observation monitoring (passive)
EGVAP ZTD appears in the assimilation observation list (passive monitoring only) from the April 2021 ASW poster onward; it is absent from the 2020 EWGLAM poster's observation list. All other assimilated observation types are stable across the 2020–2026 posters.

### 2020 – March 2025 — Stable operational configuration
The operational ALADIN-SI 4.4 km suite (cy43t2_bf10, ALARO-1vB, 432 × 432, 87 levels, 180 s, 3-hourly 3D-Var + OI, ECMWF 6 h-lag coupling, 8 runs/day) is documented essentially unchanged across every ARSO EWGLAM and ACCORD ASW poster from the 2020 EWGLAM poster through the March 2025 ASW poster.

---

## Official documentation
- ARSO operational NWP — GRIB output documentation:  
  https://meteo.arso.gov.si/uploads/meteo/help/sl/NumericniRezultatiGRIB.html
- ARSO website — Conditions of re-use:  
  https://meteo.arso.gov.si/met/sl/about/
- Strajnar et al. (2020): *ALADIN in Slovenia – 2020* — poster, 42nd EWGLAM & 27th SRNWP Meetings, 28 September – 2 October 2020
- Pristov et al. (2021): *NWP activities at ARSO (Slovenia)* — poster, ALADIN/HIRLAM All-Staff Workshop / ACCORD, April 2021
- ARSO NWP team (2021): *NWP activities at ARSO (Slovenia)* — poster, EWGLAM, September 2021
- Strajnar et al. (2022): *NWP activities at ARSO (Slovenia)* — poster, 2nd ACCORD All-Staff Workshop, 4–8 April 2022
- Pristov et al. (2022): *NWP activities at ARSO (Slovenia)* — poster, EWGLAM, September 2022
- Cedilnik et al. (2023): *ACCORD activities at ARSO (Slovenia)* — poster, 3rd ACCORD All-Staff Workshop, March 2023
- Cedilnik et al. (2023): *NWP activities at ARSO (Slovenia)* — poster, EWGLAM, September 2023
- Strajnar (2024): *Data assimilation status and activities in Slovenia – 2024* — RC LACE
- Cedilnik et al. (2025): *ACCORD activities at ARSO (Slovenia)* — poster, 5th ACCORD All-Staff Workshop, Zalakaros, 31 March – 4 April 2025
- Cedilnik et al. (2026): *ACCORD activities at ARSO (Slovenia)* — poster, 6th ACCORD All-Staff Workshop, Marrakech, Morocco, 13–18 April 2026. *(Workshop, venue and dates per the ELTE Department of Meteorology's poster list for the same workshop.)*
