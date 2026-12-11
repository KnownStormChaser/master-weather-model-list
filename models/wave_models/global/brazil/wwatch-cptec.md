# WWATCH (CPTEC/INPE Global Wave Model)

## What this model is
WWATCH is CPTEC/INPE's operational global ocean wave forecast system, based on the third-generation spectral wave model WAVEWATCH III (WW3). It produces deterministic forecasts of integrated wave parameters and partitioned wind-sea/swell fields to support marine and coastal forecasting.

---

## Who runs it
- **Organization:** CPTEC/INPE (Center for Weather Forecasting and Climate Studies / National Institute for Space Research)
- **Country / region:** Brazil

---

## What area it covers
- **Coverage:** Global oceans
- **Domain details:** Regular latitude–longitude grid, 1440 × 629 points at 0.25°; longitude 0–359.75°, latitude 78.5°S–78.5°N (quasi-global, excluding the high polar caps). About 65% of grid points carry valid wave data; the rest are land or undefined (`-999.9`).

---

## Basic details
- **Model type:** Deterministic global wave model
- **Core wave model:** WAVEWATCH III (WW3), version 5.16
- **Horizontal resolution:** 0.25° (`gl_0p25`)
- **Forecast length:** +120 h (5 days)
- **Update frequency / cycles:** 1× daily (00 UTC)
- **Temporal output resolution:** 3-hourly (41 timesteps per run, +0 h to +120 h)
- **Typical availability:** ~7 hours after the 00 UTC cycle (files posted 06:52–07:05 UTC in December 2026)

---

## Forcing and nesting
- **Wind forcing:** 10 m winds embedded in the output (`uwnd`, `vwnd`); source is CPTEC's atmospheric model, plausibly [BAM](../../../nwp_models/global/brazil/bam-cptec.md) — unconfirmed for the public feed (TBD).
- **Ice forcing:** Sea-ice concentration is applied (`ice` field present); source TBD.
- **Current forcing:** None documented (TBD).
- **Nesting:** The native-output archive (`model/`, see *Notes*) includes three `nest*.ww3` files per run, so the global run writes boundary data for three nested grids. Which grids those are, and whether their output is published anywhere, is TBD; nothing on the public server covers them.

---

## Data assimilation (optional)
- **Assimilates wave observations:** TBD — no wave data assimilation is documented; the system appears to run as a wind-forced forecast.

---

## What it provides
A single GrADS binary file per run carries all timesteps with 39 variables:

### Integrated wave parameters
- Significant wave height (`hs`)
- Mean wavelength (`lm`)
- Mean periods: zero-crossing Tz (`t02`), mean Tm (`t01`), energy period Te (`t0m1`)
- Peak frequency (`fp`) and peak direction (`dp`)
- Mean direction (`dir`) and directional spread (`spr`)
- Total wind-sea fraction (`tws`)

### Partitioned fields
- Six spectral partitions (`00`–`05`; partition 0 typically wind-sea, 1–5 swells), each with significant height (`phs`), peak period (`ptp`), mean wavelength (`plp`), and direction (`pdi`)

### Forcing / static fields
- 10 m wind components (`uwnd`, `vwnd`)
- Sea-ice concentration (`ice`)
- Water depth (`dpt`) and grid-use map (`MAP`)

---

## Data availability
- **Is the data free?** Yes — free of charge, no registration.
- **License:** **Transitional / not yet an open license** (status re-checked December 2026: no INPE wave dataset found on dados.gov.br; INPE has since published a revised plan, `pda_inpe_25_27_v3_defesoeleitoral2026.pdf`, but it is behind a gov.br login, so whether the ~June 2027 date changed is TBD). Data is freely accessible and usable personally today, but CPTEC/INPE's operational-server notice restricts commercial use and redistribution in published/dissemination outlets without express CPTEC/INPE authorization, and requires attribution to "CPTEC/INPE." INPE has committed under its Open Data Plan (PDA 2025–2027, Decreto 8.777/2016) to republish the wave data ("WAVE") as open data on dados.gov.br, scheduled ~June 2027. As of late June 2026 it is not yet live on the dados.gov.br "Tempo e Clima" category; open reuse terms apply once it appears there.
- **Is the data downloadable?** Yes
- **Data formats:** GrADS binary — one `.dat` data file plus its `.ctl` descriptor per run. The `.dat` is a big-endian Fortran sequential file: each 2-D field is one record of 1440 × 629 float32 values (3,623,040 bytes), wrapped in 4-byte record markers. Records run variable by variable within each timestep (39 per step, 41 steps). Requires GrADS-compatible tooling (GrADS/OpenGrADS, or the `.ctl` read via xgrads/pygrads) rather than a GRIB/NetCDF reader.
- **File size:** ~5.4 GiB (5,793,253,752 bytes) per run. The server honours HTTP byte-range requests, so a single field can be fetched without downloading the whole file: record *n* (0-based, counting variables in `.ctl` order across timesteps) starts at byte `n × 3,623,048 + 4`. Verified by decoding `hs` at T+0 from the 2026-12-10 run.
- **Official download location:**
  https://dataserver.cptec.inpe.br/dataserver_modelos/wwatch/ww3_v5.16/gl_0p25/brutos/
  - `<YYYY>/<MM>/<DD>/00/` — files `WW_<init>.dat` and `WW_<init>.ctl` (`<init>` = `YYYYMMDDHH`)
- **Archive depth (live-verified, December 2026):** every day from **1 January 2023** to the present, with one gap (no 8 January 2026 run). The 2023 runs were back-filled in March 2024 and the 2024 runs in October 2025 (directory dates); since then runs are posted daily. Grid, variable list and forecast length are identical in the earliest (2023-01-01) and latest `.ctl` files.

---

## Notes
- **One file per run:** Unlike the per-timestep GRIB layout of CPTEC's atmospheric models, each WWATCH run ships as a single `.dat` containing all 41 timesteps, described by one `.ctl`.
- **Embedded forcing:** The forcing winds and ice concentration are included as output fields, which is convenient for verification and drift applications.
- **Format caveat:** GrADS binary is structured gridded data but less universal than GRIB2 — flag for users expecting a standard wave-product format.
- **Versioned path:** The server path encodes the WW3 version and grid (`ww3_v5.16/gl_0p25`), so future version or grid changes would appear as sibling directories; only this global 0.25° v5.16 product is present (re-checked December 2026).
- **Older data:** The public `brutos/` archive reaches back to January 2023 (see *Data availability*). Data before 2023 requires a request to CPTEC and is subject to availability.
- **Native WW3 output (`model/`, 2023 only).** A sibling `ww3_v5.16/gl_0p25/model/` tree holds raw model files for 2023 only (all twelve monthly folders present; January–March checked day by day and complete), per run: `out_grd.ww3` (native gridded output, ~3.9 GB), `out_pnt.ww3` (point output, ~17 MB), `restart001–005.ww3` (~1.5 GB each) and `nest1–3.ww3` (nesting boundary files). These are WAVEWATCH III's own binary formats, readable only with WW3's post-processing tools (e.g. `ww3_ounf`, `ww3_ounp`), and the tree has not been updated since September 2024. It is an archive curiosity rather than an operational channel; the `brutos/` GrADS feed is the product to use.

---

## Recent version history
- **No changes observed since at least January 2023.** WW3 v5.16, the `gl_0p25` grid, 41 three-hourly steps to +120 h, the 39-variable set and the once-daily 00 UTC cycle are identical across the public archive (2023-01-01 to 2026-12-10 `.ctl` files compared).

---

## Official documentation
- CPTEC/INPE model data server — https://dataserver.cptec.inpe.br/dataserver_modelos/wwatch/
- CPTEC/INPE — https://www.cptec.inpe.br/
- gov.br service page (PNT) — https://www.gov.br/pt-br/servicos/obter-dados-provenientes-de-modelos-numericos-de-previsao-de-tempo-inpe-pnt
