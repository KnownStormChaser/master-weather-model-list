# ICON-2I-EPS (Italy – High Resolution Convection-Permitting Ensemble)

## What this model is
ICON-2I-EPS is the **convection-permitting ensemble prediction system** of Italy's high-resolution ICON-2I suite. It runs the ICON-2I model as a 20-member ensemble to represent forecast uncertainty at the convective scale, providing probabilistic guidance for weather forecasting and an assessment of forecast confidence.

By running many forecasts from slightly different starting conditions, the ensemble samples the range of plausible outcomes: agreement among members indicates higher confidence, while divergence highlights situations where the forecast is more uncertain. This makes it particularly useful for risk-informed decision-making around high-impact weather.

---

## Who runs it
- **Organization:** Agenzia ItaliaMeteo, in collaboration with Arpae Emilia-Romagna and Cineca (HPC infrastructure)
- **Country / region:** Italy
- **Model core developed by:** Deutscher Wetterdienst (DWD), within the ICON partnership (MPI-M, DWD, KIT, DKRZ, CSCS, COSMO, CLM)

Responsibility for national NWP passed from Arpae Emilia-Romagna to Agenzia ItaliaMeteo in 2025; under a collaboration agreement, the two agencies now jointly maintain and develop the system. ICON-2I-EPS is developed and maintained by ItaliaMeteo and Arpae. The suites are financed by ItaliaMeteo; the ensemble (and the RUC) are operated by Arpae personnel, while the main deterministic ICON-2I run is operated by Cineca personnel. Handover of suite management to Cineca is in progress, with development remaining under Arpae (Arpae contribution to the Italian national report, COSMO General Meeting 2026).

---

## What area it covers
- **Coverage:** Entire Italian territory and surrounding areas (extends into neighbouring countries and the central Mediterranean)
- **Domain details:** Same domain as ICON-2I. The regular lat–lon output grid covers **33.7°N–48.9°N, 3°E–22°E** (read from the GRIB files, 28 November 2026 run). The native-grid output covers the model's own triangular mesh over the same area.

---

## Basic details
- **Model type:** Ensemble NWP (regional, convection-permitting)
- **Model system / core:** ICON (ICOsahedral Nonhydrostatic) — same core as the deterministic ICON-2I
- **Dynamical formulation:** Non-hydrostatic
- **Convection-allowing:** Yes — convection-permitting (deep convection resolved, shallow convection parameterized) at the 2.2 km convective grey-zone scale
- **Ensemble size:** 20 members, numbered 1–20 in GRIB (`perturbationNumber`), with `numberOfForecastsInEnsemble = 20`. No separate control member is distributed.
- **Horizontal resolution:** 2.2 km (same as ICON-2I)
- **Grid dimensions:** Two output grids:
  - **Regular lat–lon:** 761 × 761 points at **0.025° east–west by 0.02° north–south** (the spacing is not square)
  - **Native ICON triangular grid** (GRIB2 grid template 101): 586,072 cells, `numberOfGridUsed = 99`, grid UUID `f5886b95a7a666979e2fd51f0af52b20`. Using these fields needs the matching ICON grid file. Extractions contain only the GRIB messages, and where to get the grid file is TBD.
- **Vertical levels:** 65 height-based terrain-following levels. All 65 model layers are distributed on the native grid; the regular grid carries only 500, 700 and 850 hPa plus surface and near-surface levels.
- **Forecast length:** Up to 51 hours
- **Update frequency / cycles:** 1× daily, initialized at 21 UTC
- **Temporal output resolution:** Hourly, +0 h to +51 h

---

## Data assimilation
- **Data assimilation:** Yes
- **Method / cadence:** Initial conditions are generated with the KENDA-LETKF (Local Ensemble Transform Kalman Filter) ensemble data assimilation system shared with the rest of the ICON-2I suite (40 members plus a deterministic run, hourly assimilation cycles with IAU and RTPS, assimilation up to ~200 hPa). Assimilated observations include SYNOP (wind and surface pressure), TEMP, aircraft (AIREP / AMDAR), radar reflectivity volumes and radial winds through KENDA, and radar-derived precipitation via Latent Heat Nudging (LHN).

---

## Initial and boundary conditions
- **Initial conditions:** ICON-2I KENDA-LETKF analyses
- **Boundary conditions:** ECMWF IFS (IFS-HRES). *Flag:* Arpae's 2026 suite diagram shows a single "ECMWF IFS HRES + ENS" boundary source feeding KENDA, ICON-2I-EPS, ICON-2I and ICON-2I-RUC. Whether the ensemble members take IFS ENS boundaries (the usual design for a LAM ensemble) is not stated — TBD. The GRIB output carries no boundary-source information, so the files cannot settle this. For context: the COSMO-based predecessor, COSMO-2I-EPS, took its boundaries from the 7 km COSMO-ME-EPS, and a 2021 Arpae ECMWF special project reported that nesting the convection-permitting ensemble directly into IFS ENS members caused no problems. Neither source states the current ICON-2I-EPS setup.

---

## Perturbations and design
- **Initial condition perturbations:** Analysis perturbations from the LETKF ensemble data assimilation system
- **Model/physics perturbations:** None applied — ICON-2I-EPS perturbs only the analysis (initial conditions). This distinguishes it from the COSMO-LEPS system (also maintained by Arpae), which perturbs both the analysis and physical parameters. Arpae is testing alternative perturbation approaches for ICON ensembles, including SPP, within the COSMO priority project KAOS (COSMO GM 2026); none is reported as operational in ICON-2I-EPS.
- **Stochastic schemes:** TBD

---

## What it provides
The MeteoHub dataset holds two kinds of output (checked against the 28 November 2026 21 UTC run, about 380,000 messages and 456 GB in total):

**1. Member forecasts** (20 members, hourly to +51 h)
- **Regular lat–lon grid** (~36 GB per run): temperature, dewpoint, specific and relative humidity, u/v wind, wind speed, gusts, pressure, mean sea level pressure, geopotential, total and component precipitation and snowfall rates, graupel, total cloud cover, CAPE, Lightning Potential Index, visibility and net shortwave radiation. Pressure levels are 500, 700 and 850 hPa only. One parameter uses a centre-local code (`0.1.238`) that does not decode with stock ecCodes (TBD).
- **Native ICON grid** (~419 GB per run, over 90% of the volume): temperature, specific humidity, u/v wind, pressure, geometric height and cloud cover on all 65 model layers, plus snow depth, direct and diffuse surface solar radiation, and the land–sea mask.

**2. Exceedance probabilities** (~0.65 GB, 991 messages per run; regular grid only)
All are "probability above threshold" (`probabilityType = 3`), packed at 10 bits:

| Field | Period | Lead times | Thresholds |
|---|---|---|---|
| Precipitation | 1 h | +1 to +51 h, hourly | 0.5, 1, 5, 10, 30 mm |
| Precipitation | 3 h | +3 to +51 h, 3-hourly | 10, 20, 30, 50, 70 mm |
| Precipitation | 24 h | +27 h and +51 h | 30, 50, 70, 100, 150 mm |
| 10 m wind speed | instantaneous | +1 to +51 h, hourly | 11.3, 14.4, 17.49, 20.5, 24.7, 28.8 m/s (22, 28, 34, 40, 48 and 56 kt) |
| 10 m gust | 1 h maximum | +1 to +51 h, hourly | 10.8, 13.9, 17.2, 20.8, 24.5 m/s (the lower bounds of Beaufort 6–10) |
| Lightning Potential Index | instantaneous | **+0 to +15 h only** | 0.1, 1, 5, 10, 20 J/kg |

Precipitation probabilities are encoded as the total precipitation *rate* parameter (`0.1.52`, ecCodes `tprate`) with "difference" statistical processing, so the thresholds are accumulations in mm despite the parameter name. The LPI probabilities use a centre-local code (`0.17.192`) that decodes as `unknown`.

**Not in the download:** Arpae describes ensemble mean, minimum, maximum and percentile fields, and civil-protection "chess board" summaries. None of these is in the MeteoHub dataset, which contains only the two kinds of output above. They appear to be internal forecaster products.

---

## Data availability
- **Is the data free?** Yes
- **License:** CC BY 4.0 (attribution required). See https://meteohub.agenziaitaliameteo.it/app/license
- **Is the data downloadable?** Yes, with a **free MeteoHub account** (self-registration with email verification, no approval step). Unlike the deterministic ICON-2I products, **no open-data bundles exist**: `GET /api/datasets/ICON_2I_EPS/opendata` returns an empty list.
- **Data formats:** GRIB2 (verified 2026-11-30). `centre = 80` (Rome), `subCentre = 255`, `generatingProcessIdentifier = 65`, `tablesVersion = 15`, `localTablesVersion = 0`, `packingType = grid_simple`. Members use product definition template 1 with `typeOfEnsembleForecast = 192` (a local value), at 16 bits. Probabilities use templates 5 and 9, at 10 bits.
- **Archive:** The full archive is kept, from the **25 May 2025** 21 UTC run to the present; no earlier runs are held. The 1 March 2026 run is missing (the runs either side are present).
- **Official download location:**
  - MeteoHub application: https://meteohub.agenziaitaliameteo.it/app/data/datasets?network=ICON_2I_EPS
  - Open data catalog (dataset metadata): https://dati.agenziaitaliameteo.it

### How to access — MeteoHub extraction API
Data is delivered as asynchronous extractions rather than as fixed files:

1. **Log in:** `POST https://meteohub.agenziaitaliameteo.it/auth/login` with a JSON body `{"username": ..., "password": ...}`. The response is a bare JSON string holding the access token. There are no separate API keys; scripts must use the account password.
2. **Discover fields:** `GET /api/fields?datasets=ICON_2I_EPS&q=reftime: =YYYY-MM-DD 21:00` (`Authorization: Bearer <token>`) returns the products, levels, timeranges, ensemble members (`proddef`), grids (`area`) and the message count and volume for that run. **Always restrict `q` to a run.** An unrestricted query timed out with HTTP 502 after about 120 s. Adding `onlySummaryStats=true` returns just the count and size, which is a cheap way to probe whether a run exists.
3. **Request an extraction:** `POST /api/data` with `request_name`, `reftime` (`from`/`to`), `dataset_names: ["ICON_2I_EPS"]` and `filters`. Each filter is a list of the objects returned by `/api/fields` (`product`, `level`, `timerange`, `proddef`, `area`, `origin`). Leave out `output_format`; GRIB is the default, and supplying it returns HTTP 400.
4. **Poll and download:** `GET /api/requests` until `status` is `SUCCESS`, then `GET /api/data/{fileoutput}`. Test extractions (40 messages, and the full 991-message probability set) were ready in 5–15 seconds.

Scheduled extractions (`POST /api/schedules`, including `"on-data-ready": true`) are also available. The full API description is at `https://meteohub.agenziaitaliameteo.it/api/specs`.

**Default account limits:** 1 GB storage quota, 1 GB per request and 10 requests per hour. A full run is about 456 GB, so **only subsets can be retrieved**. In practice that means one field set across members and lead times, or the complete probability set for a run.

---

## Notes
- ICON-2I-EPS is the ensemble counterpart of the deterministic [ICON-2I](../../../nwp_models/regional/italy/icon-2i.md) and its rapid-update sibling [ICON-2I-RUC](../../../nwp_models/regional/italy/icon-2i-ruc.md) — same model core, domain, 2.2 km grid, vertical levels, and data assimilation system, run as a 20-member ensemble once daily at 21 UTC out to +51 h.
- **Access differs from the other ICON-2I products.** The deterministic ICON-2I and ICON-2I-RUC are published as open raw cycle archives under `meteohub.agenziaitaliameteo.it/nwp/` and as no-account open-data bundles. ICON-2I-EPS has neither (re-checked 2026-11-30). It is available only through account-based extraction (see *How to access*), which is fully scriptable. The data remains CC BY 4.0; the account requirement is an access mechanism, not a licensing restriction, and there is no approval step.
- **Two grids, very different sizes.** Most users will want the regular lat–lon grid, which holds all the surface and pressure-level fields and the probabilities. The native-grid model-level output is over 90% of each run, and at about 1.2 MB per message only around 850 messages fit in one 1 GB request.
- **Predecessor archive on MeteoHub.** A separate dataset, `ICON_2I_FCENS` (labelled "NOT OPERATIONAL"), holds a frozen archive of a 2.2 km ICON ensemble from 18 June 2024 to 26 May 2025, run at 00 UTC over the full domain. The ICON-2I-EPS archive starts on 25 May 2025, so the two overlap by a day and the switch appears to be a direct succession. Under the catalog's no-retired-datasets rule, `ICON_2I_FCENS` is not catalogued separately. Note that ICON-2I-EPS itself was already operational at 21 UTC in 2024 (COSMO GM 2024), so 25 May 2025 is the start of this MeteoHub archive, not of the system.
- ICON-2I-EPS currently runs alongside **COSMO-LEPS** (a 20-member, 7 km ensemble developed by the COSMO Consortium and maintained by Arpae, perturbing both analysis and physical parameters). COSMO-LEPS is planned to be replaced by **ICON-LEPS**, which Arpae reports is now in a regular testing phase ahead of that replacement (COSMO GM 2026).
- Planned developments include enhancement of the ensemble component: additional perturbation methods, more ensemble runs, and expanded probabilistic products for forecasters.
- **Planned expansion (COSMO GM 2026):** Arpae plans to run the ensemble **twice a day and out to +72 h by the end of 2026**, up from once daily (21 UTC) to +51 h. Not yet live as of the 29 November 2026 run. Update Basic details when the change appears in MeteoHub.

---

## Recent version history
ItaliaMeteo publishes no change log for the ensemble. The entries below are reconstructed from the MeteoHub archive.

### 21 April 2026 — native-grid model-level output added
Effective with the 21 UTC run. Messages per run rose from about 28,500 (~32 GB) to about 377,000. Added:
- a second grid, ICON's native triangular mesh, carrying temperature, specific humidity, u/v wind, pressure, geometric height and cloud cover on all 65 model layers
- four new fields: cloud cover, snow depth, and direct and diffuse surface solar radiation
- 2-hourly maximum timeranges for some fields

No fields were removed. The regular lat–lon grid and the probability products are unchanged in layout. ItaliaMeteo did not announce the change.

### 25 May 2025 — start of the MeteoHub archive
First run held in the `ICON_2I_EPS` dataset. It follows the end of the `ICON_2I_FCENS` archive (see *Notes*).

**Pending:** Arpae plans to run the ensemble twice a day and out to +72 h by the end of 2026 (COSMO GM 2026). As of the 29 November 2026 run, it is still once daily at 21 UTC to +51 h.

---

## Official documentation
- ItaliaMeteo MeteoHub portal: https://meteohub.agenziaitaliameteo.it/
- ItaliaMeteo open data catalog: https://dati.agenziaitaliameteo.it
- MeteoHub user guide (registration, extraction API, limits): https://meteohub.agenziaitaliameteo.it/ui/user-guide?lang=en
- MeteoHub API specification: https://meteohub.agenziaitaliameteo.it/api/specs
- MeteoHub licence page: https://meteohub.agenziaitaliameteo.it/app/license
- ItaliaMeteo: https://www.agenziaitaliameteo.it/
