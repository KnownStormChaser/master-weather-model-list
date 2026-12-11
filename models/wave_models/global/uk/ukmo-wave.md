# UK Met Office Global Wave Model (GloWave — `gl_wav_det`)

## What this model is
The UK Met Office Global Wave Model, also known as **GloWave**, is the Met Office's operational global numerical wave forecast. It runs four times daily within the Met Office operational NWP suite and is published on AWS Open Data as *Met Office Global Wave model on a 2-year rolling archive*.

It is a **WAVEWATCH III™ (WW3)** configuration forced by 10 m winds from the Met Office Global Unified Model (the global atmospheric high-resolution model). GloWave provides lateral boundary spectra for the Met Office's regional shelf-seas wave systems — see *Relationship to other entries*.

The AWS distribution uses exactly the same file structure, naming, packaging and variable set as the regional [UK Wave](../../regional/uk/uk-wave-metoffice.md) feed (`uk_wav_det`). Tooling written for one works on the other with only the domain string and forecast length changed.

---

## Who runs it
- **Organization:** Met Office
- **Country / region:** United Kingdom
- **Production context:** Met Office operational NWP suite (`mosg__model_suite_version = 47` as of December 2026)

---

## What area it covers
- **Coverage:** Global oceans
- **Domain details (live-verified):** 0.17578125°E to 359.82421875°E, 80.0390625°S to 80.0390625°N (the polar caps beyond ±80° are not in the delivered grid)
- **Grid dimensions:** 1024 × 684 (longitude × latitude)
- **Sea-point fraction:** ~68% of grid cells carry valid data; the remainder is land-masked

---

## Basic details
- **Model type:** Global deterministic wave model
- **Grid system:** Delivered on a single regular latitude–longitude grid (WGS84), titled in the files *"Wave Model Forecast on Global 25km Wave Standard Grid"*. The model itself runs on the Met Office Spherical Multiple-Cell (SMC) variable-resolution grid, refined near constrained seas, islands and headlands (per the AWS registry; Li and Saulter, 2014). Base configuration `GS512L4EUK` (`mowv__base_configuration`) — the exact SMC refinement levels behind that name are TBD.
- **Core wave model:** WAVEWATCH III **v7.13**, Met Office local branch (`mowv__model_version`, live-verified; v4.18b before 21 January 2026 — see *Recent version history*)
- **Model configuration ID:** `gl_wav_det`; grid domain `global_wave`, grid type `standard`, grid version 1.0.1
- **Horizontal resolution:** 0.3515625° longitude × 0.234375° latitude (exactly ⁴⁵⁄₁₂₈° × ¹⁵⁄₆₄°; N512-equivalent, ~25 km at mid-latitudes)
- **Forecast length (live-verified):**
  - **144 hours** (6 days) for the 00 and 12 UTC runs (`mosg__forecast_run_duration = PT144H`)
  - **66 hours** for the 06 and 18 UTC runs (`PT66H`)
- **Update frequency / cycles:** 4× daily — 00, 06, 12, 18 UTC
- **Temporal output resolution:** Hourly (145 timesteps for 00/12 UTC runs, 67 for 06/18 UTC runs)
- **Analysis / hindcast component:** None in this feed; every run starts at T+0
- **Typical availability:** ~4 h 25 min to ~4 h 40 min after cycle time (posted 04:39, 10:26, 16:40 and 22:26 UTC for the 2026-12-10 runs). That is about 1 h 40 min later than the regional UK Wave feed, despite the global model being its boundary parent.

---

## Forcing and nesting
- **Wind forcing:** Met Office Global Unified Model 10 m winds (`mowv__forcing_data_source = Met Office Global UM`). Each run uses the **same-cycle** Global UM run (`mowv__parent_model_forecast_reference_time` equals the wave run's own cycle on all four 2026-12-10 runs).
- **Ice forcing:** Not documented in the file metadata or registry (TBD)
- **Current forcing:** None declared — winds are the only forcing source listed
- **Parent for:** the Met Office regional wave systems on the AMM15 shelf domain — [UK Wave](../../regional/uk/uk-wave-metoffice.md) (`uk_wav_det`, whose files declare `Global WW3` as a forcing source) and [AMM15-WW3](../../regional/uk/amm15-ww3-uk.md)

---

## Data assimilation (optional)
- **Assimilates wave observations:** Not documented — neither the AWS registry nor the file metadata mentions wave data assimilation (TBD)

---

## What it provides
27 files per validity block, carrying 28 distinct variables. All fields are surface, hourly, instantaneous (`cell_methods = time: point`), on the full 1024 × 684 grid. Live-verified inventory (2026-12-10 runs):

**Combined sea state**
- `VHM0` — spectral significant wave height (Hm0) [m]
- `VMDR` — mean wave direction [degree]
- `VTPK` — peak period [s]
- `VTM01` — mean period from first frequency moment [s]
- `VTM02` — mean period from second frequency moment [s]

**Wind-wave partition**
- significant height, mean direction, peak period, directional spread and peak energy

**Swell partitions 1–3** (primary, secondary, tertiary — same five fields each)
- significant height, mean direction, peak period, directional spread and peak energy

**Surface wind on the wave grid** (both in `wave_grid_10m_wind`)
- `WSPD` — 10 m wind speed [m s⁻¹]
- `WDIR` — 10 m wind from-direction [degrees]

**Static**
- `deptho` — sea floor depth below geoid [m], in `wave_grid_depth`; single timestep, republished in the first validity block of every run

The variable set is identical to the regional [UK Wave](../../regional/uk/uk-wave-metoffice.md) feed, which documents each variable name. Not distributed: Stokes drift, peak direction, `VTM10`, and per-partition mean periods.

---

## Data availability
- **Is the data free?** Yes — anonymous S3 access, no registration or account required
- **License:** **CC BY-SA 4.0** (British Crown copyright 2024–2025, the Met Office). Share-alike applies to derivatives in addition to attribution — the same licence as the other Met Office AWS datasets.
- **Is the data downloadable?** Yes — direct HTTPS or S3
- **Data formats:** NetCDF-4 / HDF5; **CF-1.7 and ACDD-1.3 conventions** (live-verified)
- **Variable packing:** int16 with `scale_factor` / `add_offset` and `_FillValue = -32767` (e.g. `VHM0` uses `scale_factor = 0.002`; `WSPD` 0.01; `deptho` 0.5). Readers that ignore packing attributes will return raw integers.
- **Time coordinate:** `seconds since 1970-01-01T00:00:00`, with CF `forecast_period` (seconds) and `forecast_reference_time`
- **Bucket:** `s3://met-office-global-wave-model-data/` (region `eu-west-2`)
- **Path template:** `global-wave/{YYYY}/{MM}/{DD}/T{HH}00Z/`
- **File naming:** `b{YYYYMMDD}T{HHMM}Z_hi{YYYYMMDD}T{HHMM}Z-wave_global_standard_v1-level_1-{variable}.nc` — the first timestamp is the run (bulletin) time, the second the start of the validity block. Blocks are **24 hours long and run-relative** (a 12 UTC run produces `hi…T1200Z` blocks):
  - 00/12 UTC runs: seven blocks — six of 24 steps (T+0–143 h) plus a single-step block at T+144 h
  - 06/18 UTC runs: three blocks — T+0–23 h, T+24–47 h, and T+48–66 h (19 steps)
- **Volume (live-verified, 2026-12-10):** 183 files and ~1.79 GB per 00/12 UTC run; 79 files and ~0.82 GB per 06/18 UTC run; ~5.2 GB/day. Individual files run ~0.3–29 MB.
- **Archive retention:** advertised as a 2-year rolling archive. The earliest objects are from the **10 December 2024** 00 UTC run, so as of 11 December 2026 the bucket holds the full two years and the oldest runs should begin rolling off.
- **New-object notifications:** SNS topic `arn:aws:sns:eu-west-2:633885181284:met-office-global-wave-model-data-object_created`
- **Official access:**
  - AWS registry: https://registry.opendata.aws/met-office-global-wave/
  - Browse: https://met-office-global-wave-model-data.s3.eu-west-2.amazonaws.com/index.html
  - CLI: `aws s3 ls --no-sign-request s3://met-office-global-wave-model-data/`
- **DOI:** none on the registry

---

## Relationship to other entries (optional)
- **Parent / nest:** Global parent of the Met Office's shelf-seas wave systems on the AMM15 domain:
  - [UK Wave](../../regional/uk/uk-wave-metoffice.md) (`uk_wav_det`, AMM15SL2) — 4× daily to T+60 h, own AWS bucket, same file product family as this entry
  - [AMM15-WW3](../../regional/uk/amm15-ww3-uk.md) — the coupled shelf-seas product, distributed through Copernicus Marine and in the Met Office NWS Ocean AWS bucket
- **Atmospheric driver:** [Met Office Global deterministic](../../../nwp_models/global/uk/ukmo-global.md) (same-cycle Global UM winds). The global ensemble ([MOGREPS-G](../../../ensemble_models/global/uk/mogreps-g.md)) has no public wave counterpart.

---

## Notes
- **"Public beta" on the registry.** The AWS registry labels this dataset a public beta and non-operational. The files themselves come from the Met Office operational suite (`source = Met Office Operational Suite`, suite version 47). The beta label applies to the open-data distribution — continuity and format are not guaranteed — not to the model.
- **Public subset.** Only this standard-grid field subset is published. Native SMC-grid output, wave spectra and the boundary-spectra files sent to the regional models are not distributed.
- **Static depth is republished per run** rather than offered as a one-off static dataset; pipelines should fetch it once and skip it thereafter.
- **Archive spans three suite versions.** Suite 45 (to 9 April 2025), suite 46 (to 21 January 2026) and suite 47 sit in the same bucket under the same file names. The WW3 core changed from v4.18b to v7.13 at the suite 47 switch, so long time series should check `mowv__model_version`.

---

## Recent version history (optional)
Dates are from the file metadata (`mosg__model_suite_version`, `mowv__model_version`) in the AWS archive.
- **21 January 2026, 12 UTC run — Operational Suite 47:** WAVEWATCH III upgraded from **v4.18b to v7.13** (Met Office local branch). Grid, configuration (`GS512L4EUK`), forecast lengths and file layout unchanged. This is the Met Office OS47 go-live; the 00 and 06 UTC runs of 21 January were still suite 46.
- **9 April 2025, 12 UTC run — Operational Suite 46:** suite version 45 → 46; WW3 v4.18b, grid and file layout unchanged.
- **10 December 2024:** first run in the AWS open-data archive (suite 45, WW3 v4.18b).
- **Upcoming:** Operational Suite 48, expected late February or early March 2027; wave-model changes not yet published (see the [global deterministic entry](../../../nwp_models/global/uk/ukmo-global.md)).

---

## Official documentation
- AWS registry: https://registry.opendata.aws/met-office-global-wave/
- Met Office external data channels: https://www.metoffice.gov.uk/services/data/external-data-channels
- Met Office data services: https://www.metoffice.gov.uk/services/data
- SMC grid reference: Li and Saulter (2014)
