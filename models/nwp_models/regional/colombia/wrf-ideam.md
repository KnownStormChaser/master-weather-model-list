# WRF (IDEAM Regional Forecast System)

## What this model is
IDEAM operates a regional numerical weather prediction system based on the Weather Research and Forecasting (WRF) model to provide high-resolution short-range deterministic forecasts for Colombia and surrounding regions.

The system dynamically downscales global GFS guidance over several separately run domains — a 10 km Colombia domain, a 20 km Caribbean domain, and a 15 km Andean domain with 5 km and 1.67 km nests over Cundinamarca and Bogotá — to better represent regional topography, convection, and local-scale weather. WRF output forms the basis for IDEAM's national and subnational forecast products.

---

## Who runs it
- **Organization:** Instituto de Hidrología, Meteorología y Estudios Ambientales (IDEAM), Grupo de Modelamiento Numérico de Tiempo y Clima
- **Country / region:** Colombia

---

## What area it covers
- **Coverage:** Colombia and surrounding regions (tropical northern South America, the Caribbean, adjacent Pacific)
- **Publicly distributed NetCDF domains** (all verified from file headers, 2026-12-09):

| Domain (file) | Cycle | Spacing | Mass grid | Centre | Approximate extent* | Role |
|---|---|---|---|---|---|---|
| Colombia (`Colombia10kmX10km00Z.nc`) | 00Z | 10 km | 249 × 249 | 4.705°N, 74.15°W | 6.5°S–15.7°N, 85.4°W–62.9°W | standalone |
| Caribbean (`Colombia10kmX10km12Z.nc` — see *Notes*) | 12Z | 20 km | 342 × 234 | 15.0°N, 70.0°W | 6.6°S–34.6°N, 101.8°W–38.2°W | standalone |
| Andean (`Andina15kmX15km00Z.nc`) | 00Z | 15 km | 55 × 57 | 4.705°N, 74.15°W | 0.9°N–8.5°N, 77.9°W–70.4°W | parent of the two nests |
| Cundinamarca (`Cundinamarca5kmX5km00Z.nc`) | 00Z | 5 km | 84 × 93 | 4.705°N, 74.08°W | 2.6°N–6.8°N, 76.0°W–72.2°W | nest d02 in Andean (ratio 3) |
| Bogotá (`Bogota1p6kmX1p6km00Z.nc`) | 00Z | 1.67 km | 87 × 81 | 4.705°N, 73.97°W | 4.1°N–5.3°N, 74.6°W–73.3°W | nest d03 in Cundinamarca (ratio 3) |

\* Extents are computed from the grid geometry (Mercator, `TRUELAT1` at the domain centre latitude, R = 6370 km), not from official bounds.

- **Projection:** Mercator (`MAP_PROJ = 3`) for all domains; `STAND_LON = −74.15°` except the Caribbean domain (`STAND_LON = −70°`, `TRUELAT1 = 15°`).
- **Not publicly distributed as NetCDF:** a 12Z Bogotá run (`WRF12BOGOTA/`) publishes GeoTIFF, graphics and station tables only. A `Colombia_5km/` directory was created under the 00Z Colombia NetCDF folder on 2026-09-30 but was still empty on 2026-12-09 — a possible future 5 km Colombia domain (TBD).

---

## Basic details
- **Model type:** Deterministic regional NWP
- **Model system / core:** WRF (ARW core), version 4.0 (output `TITLE` reads "OUTPUT FROM WRF V4.0 MODEL"; unchanged as of 2026-12-09)
- **Dynamical formulation:** Non-hydrostatic
- **Convection-allowing:** Partly. The 5 km Cundinamarca and 1.67 km Bogotá nests run with **cumulus parameterization off** (`CU_PHYSICS = 0`), i.e. convection is explicit. The 10 km Colombia, 15 km Andean, and 20 km Caribbean domains parameterize convection.
- **Horizontal resolution:** 10 km (Colombia), 20 km (Caribbean), 15 km (Andean), 5 km (Cundinamarca), 1.67 km (Bogotá)
- **Vertical levels:** 32 eta (mass) levels (`BOTTOM-TOP_GRID_DIMENSION = 33`) in every domain
- **Forecast length:** **192 h (8 days)** — 193 hourly time steps in every published domain (verified 2026-12-09). The user guide's "7 days" understates this.
- **Update frequency / cycles:** 00 UTC (Colombia, Andean, Cundinamarca, Bogotá) and 12 UTC (Caribbean; Bogotá graphics/GeoTIFF only)
- **Observed availability (2026-12-09, server times are UTC):**
  - 00Z Colombia: per-hour `wrfout` files ≈ 07:20 UTC; the combined file ≈ 09:35 UTC (≈ 04:35 local, UTC−5)
  - 00Z Andean / Cundinamarca / Bogotá: ≈ 08:35 UTC (≈ 03:35 local)
  - 12Z Caribbean: ≈ 18:00 UTC (≈ 13:00 local)
- **Temporal output resolution:** 1 h in every published domain (193 steps). The guide's Table 1 per-domain figures are unreliable — see *Notes*.

---

## Data assimilation
- **Data assimilation:** No. All domains are `REAL-DATA CASE` runs with FDDA, observational nudging, and DFI disabled (`GRID_FDDA = 0`, `OBS_NUDGE_OPT = 0`, `DFI_OPT = 0`); the regional runs inherit the driving global analysis.

---

## Initial and boundary conditions (for limited-area models)
- **Initial conditions:** NCEP GFS (FV3 core), as distributed/used by IDEAM
- **Boundary conditions:** NCEP GFS (FV3) for the standalone domains; the Cundinamarca and Bogotá nests are driven by their parent domains. Boundary update cadence TBD.

---

## Physics configuration
Decoded from the 2026-12-09 file headers. The Colombia, Andean, Cundinamarca and Bogotá domains share one configuration; the Caribbean domain uses an older, cheaper set.

| Setting | Colombia 10 km / Andean 15 km | Cundinamarca 5 km / Bogotá 1.67 km | Caribbean 20 km |
|---|---|---|---|
| Microphysics | WSM6 (`MP_PHYSICS = 6`) | WSM6 | WSM3 (`3`) |
| Cumulus | New Tiedtke (`CU_PHYSICS = 16`) | **Off** (`0`) | Kain–Fritsch (`1`) |
| Longwave / shortwave radiation | RRTMG / RRTMG (`4`/`4`) | RRTMG / RRTMG | RRTM / Dudhia (`1`/`1`) |
| Surface layer | Revised MM5 (`91`) | Revised MM5 | MM5 (`1`) |
| Land surface | Noah LSM, 4 soil layers (`2`) | Noah LSM | Noah LSM |
| Boundary layer | YSU (`1`) | YSU | YSU |
| Gravity-wave drag | On (`GWD_OPT = 1`) | On | On |
| Time step | 60 s (Colombia), 90 s (Andean) | 30 s / 10 s | 90 s |

Land use: modified IGBP MODIS (21 categories).

---

## What it provides
High-resolution deterministic forecasts. The public NetCDF output is the full raw WRF model state — the user guide cites "more than 80 meteorological variables"; the Colombia, Andean, Cundinamarca and Bogotá files carry 204 variables and the Caribbean file 169. They are intended for processing with tools such as wrf-python, NCL, CDO, NCO, GrADS/ARWPost, or Panoply. Core fields include:
- Precipitation (resolved + convective)
- Near-surface temperature, humidity, and 10 m wind
- 3D wind, temperature, geopotential, and moisture on model levels
- Cloud fields, radiation fluxes, and land-surface/soil state

IDEAM also derives GeoTIFF products (24 h accumulated precipitation, ET0, min/mean/max temperature, mean/max wind) and hourly GeoTIFF fields (humidity, precipitation, temperature, wind, cloud cover) from the same WRF output; see *Data availability*.

---

## Data availability
- **Is the data free?** Yes
- **License:** TBD. No explicit license is stated on the modeling portal. IDEAM's general open-data section describes its data as published under an open license without legal restrictions, but that statement is attached to its geographic open-data portal rather than this modeling portal — treat as unverified for the WRF products until confirmed.
- **Is the data downloadable?** Yes
- **Data formats:**
  - **NetCDF (64-bit offset, CDF-2)**, raw WRF output. Each domain is published as **one combined file per cycle** holding all 193 steps: ~34 GiB (Colombia), ~36 GiB (Caribbean), ~1.7 GiB (Andean), ~4.2 GiB (Cundinamarca), ~3.8 GiB (Bogotá). The server supports HTTP byte ranges.
  - **Per-hour files (Colombia 00Z only):** the same output split into 193 `wrfout_d01_YYYY-MM-DD_HH:MM:SS` files of ~179 MB each, in the same directory — far more practical than the 34 GiB combined file. A `metadataWRF.txt` file there is an `ncdump -h` of the combined file.
  - **GrADS binary (Bogotá 00Z):** `pronostico_d03_<date>_00.ctl/.dat` (~390 MB).
  - **GeoTIFF (derived):** daily zipped GeoTIFF bundles for the Colombia domain under `WRF00COLOMBIA/tif/`, archived back to 2020-01-01, and Bogotá (IDIGER) bundles under `WRF00BOGOTA/tif/` (from 2020-11) and `WRF12BOGOTA/tif/` (12Z, from 2023).
- **Retention:** the NetCDF directories hold only the latest cycle; there is no NetCDF archive. The GeoTIFF bundles are archived.
- **Official download location:**
  - Portal root: https://bart.ideam.gov.co/wrfideam/
  - Colombia 10 km (00Z): https://bart.ideam.gov.co/wrfideam/new_modelo/WRF00COLOMBIA/netcdf/
  - Caribbean 20 km (12Z): https://bart.ideam.gov.co/wrfideam/new_modelo/WRF12COLOMBIA/netcdf/
  - Andean 15 km and Cundinamarca 5 km (00Z): https://bart.ideam.gov.co/wrfideam/new_modelo/WRF00CUNDINAMARCA/netcdf/
  - Bogotá 1.67 km (00Z): https://bart.ideam.gov.co/wrfideam/new_modelo/WRF00BOGOTA/netcdf/ (GrADS: `…/WRF00BOGOTA/GrADS/`)

---

## Notes
- **The 12Z file name is misleading.** `WRF12COLOMBIA/netcdf/Colombia10kmX10km12Z.nc` is not a 10 km Colombia run: its header shows a **20 km Caribbean-centred domain** (342 × 234, centred 15°N 70°W) with a different physics set. This matches the user guide's Table 1 ("Caribbean, 20 km") and resolves the earlier naming discrepancy — trust the header, not the file name.
- **The Andean 15 km parent is now public.** The guide describes the ~15 km "Centro del país" mother domain for the Cundinamarca/Bogotá downscaling as not available to the public; it is now published as `Andina15kmX15km00Z.nc` alongside the Cundinamarca file (verified 2026-12-09).
- **Discontinued 12Z Cundinamarca run:** `WRF12CUNDINAMARCA/` still exists but holds only graphics last updated 2022-02-10 and no NetCDF; it is not part of the current system.
- **Guide Table 1 "Resolución temporal" appears corrupted:** the column reads 1 h / 2 h / 3 h / 4 h / 5 h for the five WRF rows (and 6/7/8/9 h for the four GFS rows) in lockstep with row order, which is not plausible as genuine output cadence. Every published domain is hourly.
- **Forecast length:** the guide states 7 days; every published domain carries 193 hourly steps (+192 h, 8 days).
- **Domain-specific physics:** the Caribbean domain differs substantially from the others (WSM3, Kain–Fritsch, RRTM/Dudhia, original MM5 surface layer), and the two innermost nests run without a cumulus scheme. Do not assume one domain's configuration carries across.
- **Point products** (station text forecasts in `WRF00COLOMBIA/txt/`, meteogram images and station tables for Bogotá) and rendered maps are also published but are outside this catalog's scope.
- **Same portal, long range:** IDEAM's monthly NMME downscaling for Colombia is documented as [IDEAM Monthly Climate Prediction](../../../long_range_models/regional/colombia/ideam-nmme-downscaling.md).
- **Driving model:** the same IDEAM portal redistributes the [GFS (IDEAM)](./gfs-ideam.md) global guidance that initializes and bounds this WRF system.
- **Sibling system:** for another operational South American regional WRF in this repository, see [WRF-SMN Argentina](../argentina/wrf-smn.md).

---

## Recent version history
- **2026-09-30:** an empty `Colombia_5km/` directory appeared under the 00Z Colombia NetCDF folder (no data as of 2026-12-09).
- **By 2026-12-09:** the 15 km Andean parent domain is published as NetCDF, and the Colombia 00Z run is additionally split into per-hour `wrfout` files. Exact start dates are not recoverable from the portal.
- **2022-02:** the 12Z Cundinamarca run stopped updating.

---

## Official documentation
- IDEAM modeling portal: https://bart.ideam.gov.co/wrfideam/
- Ruiz, J.F. & Melo, J.Y. (2025), *Guía rápida de usuario para consultar el portal de modelación numérica de tiempo y clima del IDEAM*, Subdirección de Meteorología, IDEAM: https://bart.ideam.gov.co/wrfideam/new_modelo/DOCUMENTOS/2025/Guia_portal_modelos.pdf
- Ruiz, J.F., Arango, C. & Kilpinen, J., *Verificación del modelo WRF que opera IDEAM*, IDEAM: http://www.ideam.gov.co/documents/21021/21132/VerificacionWRF.pdf
