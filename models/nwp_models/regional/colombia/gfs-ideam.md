# GFS (IDEAM Redistribution – Colombia)

## What this model is
IDEAM redistributes NOAA's Global Forecast System (GFS, FV3 core) through its national modeling portal for users in Colombia and the wider Andean region. The data is produced by NOAA/NCEP; IDEAM mirrors selected cycles, resolutions, and forecast lengths locally and uses this guidance as the backbone of several national forecast products (precipitation, wind circulation, synoptic-scale analysis) and as initial/boundary conditions for its regional [WRF system](./wrf-ideam.md).

This entry documents the redistribution. For model configuration, physics, dynamical core, and authoritative documentation, see the primary [GFS entry](../../global/usa/gfs.md).

---

## Who runs it
- **Source model operator:** NOAA / National Centers for Environmental Prediction (NCEP)
- **Redistributor:** Instituto de Hidrología, Meteorología y Estudios Ambientales (IDEAM)
- **Country / region:** Colombia (redistribution); United States (source)

---

## What area it covers
- **Coverage:** Global (source model)
- **Primary area of use:** Colombia and surrounding regions of northern South America

---

## Basic details
- **Model type:** Deterministic global NWP (redistributed)
- **Dynamical core:** FV3 (Finite-Volume Cubed-Sphere)
- **Publicly distributed cycles (IDEAM subset; verified from the files, 2026-12-09):**
  | Cycle | Grid | Forecast length | Steps | File size | Observed update (UTC / HLC, UTC−5) |
  |-------|------|-----------------|-------|-----------|------------------------------------|
  | 00Z   | 0.5° (720 × 361)   | 192 h (8 days)  | 33 | ~83 MB  | 05:06 / 00:06 |
  | 06Z   | 0.25° (1440 × 721) | 330 h observed (guide: ~15 days) — see *Notes* | 56 | ~484 MB | 11:01 / 06:01 |
  | 12Z   | 0.5° (720 × 361)   | 192 h (8 days)  | 33 | ~83 MB  | 16:36 / 11:36 |
  | 18Z   | 0.25° (1440 × 721) | 384 h (16 days) | 65 | ~581 MB | 23:36 / 18:36 |
- **Grid:** global regular latitude–longitude, 90°N→90°S, 0°→359.5°E (0.5°) or 359.75°E (0.25°) — the full globe, not a Colombia cut-out
- **Update frequency / cycles:** 4× daily (00, 06, 12, 18 UTC)
- **Temporal output resolution:** 6-hourly in all four cycles (verified)

For the full native technical specification, see the [GFS entry](../../global/usa/gfs.md).

---

## What it provides
A small subset of GFS fields in GRIB2 — **13 records per step, identical in all four cycles** (verified 2026-12-09):
- **Surface:** precipitation **rate** (`PRATE`, kg m⁻² s⁻¹ — not an accumulation), wind gust (`GUST`), total column ozone (`TOZNE`)
- **10 m wind:** u and v components
- **Pressure levels:** u and v wind at **200, 500, 700 and 850 hPa** (no temperature, humidity or geopotential; the guide's 250 hPa circulation level is not in the file)

The GRIB2 messages are unmodified NCEP output (centre `kwbc`; generating process 96, with 81 on the f000 analysis records), so standard GFS tooling decodes them directly.

IDEAM uses these GFS fields for:
- Precipitation forecasting
- Wind circulation at multiple pressure levels (surface, 850, 700, 500, 250 hPa)
- Synoptic-scale atmospheric analysis
- Initial and boundary conditions for the regional [WRF system](./wrf-ideam.md)

---

## Data availability
- **Is the data free?** Yes
- **License:** TBD. No explicit license is stated on the modeling portal. IDEAM's general open-data section describes its data as published under an open license without legal restrictions, but that statement is attached to its geographic open-data portal rather than this modeling portal — treat as unverified for these products until confirmed.
- **Is the data downloadable?** Yes
- **Data formats:** GRIB2 — **one file per cycle** (`salida_gfsHHZ.grib2`) holding every step, overwritten each day; only the latest run of each cycle is kept (no archive).
- **Official download location:**
  - Portal root: https://bart.ideam.gov.co/wrfideam/
  - GFS 00Z: https://bart.ideam.gov.co/wrfideam/new_modelo/GFS00COLOMBIA/grib2/salida_gfs00Z.grib2
  - GFS 06Z: https://bart.ideam.gov.co/wrfideam/new_modelo/GFS06COLOMBIA/grib2/salida_gfs06Z.grib2
  - GFS 12Z: https://bart.ideam.gov.co/wrfideam/new_modelo/GFS12COLOMBIA/grib2/salida_gfs12Z.grib2
  - GFS 18Z: https://bart.ideam.gov.co/wrfideam/new_modelo/GFS18COLOMBIA/grib2/salida_gfs18Z.grib2
  - Note: `GFS12COLOMBIA/` also holds a stray `salida_gfs12Z.grib2` from 2019-07-26 at its top level; the current file is the one in `grib2/`.

---

## Notes
- **This is a redistribution of NOAA GFS, not an independently run global model.** IDEAM does not operate its own global NWP system. For users outside Colombia, it is generally preferable to access GFS directly from NOAA NOMADS or the NOAA AWS bucket (`s3://noaa-gfs-bdp-pds/`), which carry the full field set at native resolution.
- **Redistribution subset:** IDEAM distributes specific cycle/resolution/forecast-length combinations (0.5° to 8 days for 00Z/12Z; 0.25° to 14–16 days for 06Z/18Z) and a 13-field subset, against NOAA's native GFS (0.25°, all fields, to 16 days for all cycles). These are IDEAM's selections.
- **06Z forecast length:** the 2026-12-09 06Z file ended at f330 (56 steps) while the 18Z file ran to f384; the guide gives ~15 days for both. Whether 06Z is routinely cut at f330 or that file was truncated is unverified from a single snapshot (TBD).
- **Guide documents only the 06Z download:** the guide's Descargas section describes only a "GFS 06Z" module; the variable subset and cadence of all four cycles have now been verified from the files themselves.
- **GFSv17 watch item:** the 00Z/12Z files are on the 0.5° grid, and NOAA's 0.5° GRIB2 products are slated for removal under GFSv17 (see the [GFS entry](../../global/usa/gfs.md)). Whether IDEAM's 0.5° files are taken from NOAA's 0.5° product or regridded locally is unknown, so check these two cycles after the GFSv17 implementation.
- **Guide Table 1 "Resolución temporal" appears corrupted:** the column reads 6 h / 7 h / 8 h / 9 h for the four GFS rows (and 1–5 h for the WRF rows) in lockstep with row order, which is not plausible. The 6-hourly cadence used above comes from the guide's prose description of the 06Z download.
- **Update times** depend on the availability and download speed of upstream NOAA GFS data. The times above are from one day's file timestamps (server times are UTC); the guide's typical times are ~01:00, ~07:00, ~12:00 and ~21:00 HLC.
- **Companion / sibling entries:**
  - Drives IDEAM's regional [WRF system](./wrf-ideam.md).
  - Another GFS redistribution in this repository: [GFS (CWA, Taiwan)](../taiwan/gfs-cwa.md).
  - Primary source model: [GFS](../../global/usa/gfs.md).
  - IDEAM's seasonal product on the same portal: [IDEAM Monthly Climate Prediction](../../../long_range_models/regional/colombia/ideam-nmme-downscaling.md).

---

## Official documentation
- IDEAM modeling portal: https://bart.ideam.gov.co/wrfideam/
- Ruiz, J.F. & Melo, J.Y. (2025), *Guía rápida de usuario para consultar el portal de modelación numérica de tiempo y clima del IDEAM*, Subdirección de Meteorología, IDEAM: https://bart.ideam.gov.co/wrfideam/new_modelo/DOCUMENTOS/2025/Guia_portal_modelos.pdf
- Primary GFS documentation: see the [GFS entry](../../global/usa/gfs.md)
