# HRRR-Cast

## What this model is
HRRR-Cast is NOAA's first regional experimental AI forecast system: a data-driven deep-learning model trained on years of [HRRR](./hrrr.md) output that emulates the behaviour of the operational HRRR at a fraction of the computational cost. It produces short-range forecasts of reflectivity, temperature, wind, humidity, precipitation, and convective diagnostics over the contiguous United States.

Rather than solving the equations of motion, HRRR-Cast "learns" atmospheric evolution from historical HRRR data and rolls the forecast forward autoregressively. It is reported to run **100 to 1000 times more efficiently** than the physics-based HRRR — lightweight enough to run on a single laptop rather than a supercomputer — and is a key component of NOAA's broader **Project EAGLE** (Experimental Artificial intelligence Global and Limited-area Ensemble).

HRRR-Cast is **ensemble-only on the public feed** and its ensemble is **generative rather than perturbed**: members are stochastic samples drawn from a diffusion model, not integrations from perturbed initial states. See *Ensemble methodology*.

HRRR-Cast is **experimental**: it is run for testing and evaluation, not as an operational forecast product, and is not intended for operational decision-making. GSL states plainly that the system is subject to missing cycles arising from technical issues.

---

## Who runs it
- **Organization:** NOAA / Office of Oceanic and Atmospheric Research (OAR)
- **Country / region:** United States
- **Development:** NOAA Global Systems Laboratory (GSL), with contributions from CIRES (CU Boulder), CIRA (Colorado State University), NSSL, PSL, WPO, EPIC, and the NOAA OCIO. Run experimentally at NWS/NCEP Environmental Modeling Center (EMC) for evaluation.

---

## What area it covers
- **Coverage:** Contiguous United States (CONUS)
- **Domain details:** Output is on the **operational HRRR CONUS grid** — a 1799 × 1059 Lambert conformal grid at 3 km spacing, 1,905,141 points. Decoded with ecCodes 2.48.0 from the 2026-08-06 12 UTC cycle and re-confirmed with ecCodes 2.50.0 on the 2026-12-09 12 UTC cycle: Dx = Dy = 3000 m; Latin1 = Latin2 = 38.5° (tangent); LoV = 262.5°E; first grid point 21.138°N / 237.280°E. Identical to the [HRRR](./hrrr.md) CONUS grid. No Alaska, Hawaii, or Puerto Rico domains are published.

---

## Basic details
- **Model type:** Regional AI ensemble forecast system; emulator of the convection-allowing HRRR
- **Model system / core:** Data-driven deep-learning emulator built in TensorFlow/Keras. The live pipeline distributes a **diffusion (probabilistic) network**; a deterministic network exists in the codebase but is not the distributed configuration. The backbone is **ResHRRR**, a deep residual convolutional network (`src/resnet.py` in the pipeline repo), as described in Abdi et al. (2026, *AIES*); the paper's graph-neural-network variant (GraphHRRR) underperformed and is not the distributed model. The architecture was updated on 2026-11-21 and new network weights were pushed on 2026-12-10, without a new version number.
- **Dynamical formulation:** Not applicable — HRRR-Cast does not solve dynamical equations; it is a trained neural network that predicts atmospheric evolution from learned patterns in HRRR data.
- **Convection-allowing:** Output is produced on the 3 km HRRR grid and reproduces explicit storm structure (composite reflectivity, storm-scale features), but convection is **not dynamically resolved** — convective behaviour is learned/implicit, as with other AI weather models.
- **Horizontal resolution:** 3 km (native HRRR CONUS grid; verified). **New in V3** — V1 and V2 sampled every other HRRR grid point, giving an effective 6 km grid; V3 is the first version to run at the native 3 km spacing.
- **Vertical levels:** 20 pressure levels (verified from live files), up from 12 in V1: 200, 300, 350, 400, 450, 500, 550, 600, 650, 700, 750, 800, 825, 850, 875, 900, 925, 950, 975, 1000 mb. Note the irregular spacing — 50 mb below 800 mb, coarsening to 100 mb aloft. Additional surface, 2 m, 10 m, and 80 m fields.
- **Forecast length (live-verified):**
  - **48 hours** (49 steps, f00–f48) at 00, 06, 12, 18 UTC
  - **18 hours** (19 steps, f00–f18) at the other 20 cycles
- **Update frequency / cycles:** Hourly — 24 cycles per day, 00–23 UTC (verified)
- **Temporal output resolution:** Hourly
- **Ensemble size:** **18 members** (`m00`–`m17`), plus ensemble mean and ensemble spread. Live-verified across all 24 cycles of 2026-08-06, the full retained window on 2026-08-07, and again across the retained window on 2026-12-09 (2026-12-07 12 UTC → 2026-12-09 17 UTC). **No NOAA source reviewed states a member count for V3** — the figure is verified from the feed only, and the count is a runtime parameter rather than a fixed property of the system (see *Ensemble methodology*).
- **Observed publication latency:** on an undisturbed cycle the first member file is written ≈ T+4 h 40 m and the members finish ≈ T+6 h 40 m (48-hour cycles) or ≈ T+5 h 30 m (18-hour cycles) — unchanged from August 2026 (re-measured 2026-12-09). The ensemble mean, spread and probability files come from a separate post-processing job and trail the members by roughly 10 minutes to 2 hours, occasionally much longer (the 2026-12-09 06 and 12 UTC derived files were still being written at T+21 h and T+15 h). After an outage the feed runs well behind: on 2026-12-07/08 members started publishing as late as T+18 h. **This feed is not usable for real-time short-range application** — a 48 h forecast completes publication almost seven hours after its own initialization time at best.

---

## Data assimilation
- **Data assimilation:** None on the public feed. A **score-based data assimilation** option (assimilating station, prepBUFR, MRMS and GOES observations onto the HRRR background through the diffusion model) was merged into the pipeline code on 2026-12-09, but it is off by default (`RUNDA=NO`) and arrived after the cycles checked; whether the live runs switch it on is **TBD** — re-check the hour-0 fields against HRRR analyses before relying on this line.
- **Initial conditions:** HRRR analyses (pressure-level and surface GRIB, plus the previous hour's 1 h surface forecast used in precipitation handling), normalized per variable and per level.
- **Boundary conditions:** **GFS** supplies lateral boundary conditions, interpolated onto the HRRR grid. HRRR-Cast is therefore not a purely HRRR-derived system — global-scale information enters through the GFS boundary stream.
- **Static inputs:** land–sea mask (`LAND`) and orography (`OROG`) are ingested as static constant channels. The orography **is** distributed: every member, mean and spread file carries it as `HGT:surface` (ecCodes `orog`, −81 to 3995 m). The land–sea mask is not distributed.

---

## Ensemble methodology

HRRR-Cast's ensemble is **generative, not perturbation-based**. There are no perturbed initial conditions, no stochastic physics, and no time-lagging. Members are independent stochastic samples drawn from a diffusion model conditioned on a single set of HRRR initial conditions and GFS boundary conditions; the deterministic network is a separate model selected by disabling diffusion.

Three practical consequences for cataloguing and downstream use:

- **The member count is a runtime argument, not a system property.** The forecast driver takes an explicit member count / member-ID range. This explains the undocumented drift in ensemble size observed on the live feed (9 → 14 → 18 members between mid-2025 and mid-2026) with no accompanying announcement, and means the count may change again without notice. Re-verify against the live directory rather than relying on this entry's figure.
- **There is no control member.** All 18 members are equivalent stochastic draws. `m00` carries no special status in the naming scheme, and treating it as a control run would be a mistake. (The distributed configuration appears to be diffusion-only; whether any deterministic run is published alongside is unconfirmed — no such token appears on the feed.)
- **Spread is a property of the generative sampler, not of analysis uncertainty.** HRRR-Cast spread does not represent observation or analysis error in the way an EnKF- or ETKF-seeded ensemble does. Ensemble calibration was a stated V3 development focus, so spread reliability should be treated as an open question.

A probability-matched mean (PMM) is computed by the pipeline in ensemble mode but is **not published** on the public feed. The same post-processing job writes the ensemble mean, the spread, and (since October 2026) a separate **probability file** (see *What it provides*).

---

## What it provides
Forecasts of the following, confirmed from the live GRIB2 inventory (**173 records per file** as of 2026-12-09, up from 172 in August with the addition of a run-total precipitation record; identical across members, mean, and spread):

- **Reflectivity:** composite reflectivity (REFC)
- **Temperature:** 2 m temperature; skin (surface) temperature; temperature on 20 pressure levels
- **Moisture:** 2 m dewpoint; 2 m relative humidity; specific humidity on 20 pressure levels; precipitable water
- **Wind:** 10 m and 80 m wind components; wind on 20 pressure levels; wind gusts; 10 m wind speed; storm motion (USTM/VSTM); vertical wind shear components (VUCSH/VVCSH)
- **Precipitation:** two APCP records per step — the hourly accumulation and the accumulation since initialization; categorical rain / freezing rain (CRAIN/CFRZR)
- **Convective diagnostics:** surface CAPE and CIN; storm-relative helicity (0–1 km, 0–3 km); relative vorticity (0–1 km, 0–2 km); **updraft helicity, maximum and minimum, over 0–2 km, 0–3 km, and 2–5 km (MXUPHL/MNUPHL)**; **maximum updraft and downdraft vertical velocity over the 100–1000 mb layer (MAXUVV/MAXDVV)**
- **Cloud / ceiling / visibility:** total, low, middle, and high cloud cover; cloud ceiling height; surface visibility
- **Mass / geopotential:** MSLP (MAPS reduction, `MSLMA`); surface pressure; geopotential height on 20 pressure levels, plus 0 °C isotherm and cloud-ceiling heights; terrain height (`HGT:surface`)
- **At the 0 °C isotherm:** relative and specific humidity, u/v wind and wind speed
- **Other:** potential temperature (2 m); vertical velocity on pressure levels

Most fields beyond the directly predicted state variables are **computed diagnostics**, derived in post-processing from the network's predicted fields rather than predicted by the network itself. The low/mid/high cloud-cover fields are an exception — V3 added these as direct neural-network predictions. GSL notes that the new severe-convective fields in particular require further investigation before being relied upon.

**Probability file (`prob`, since October 2026).** A separate per-step file, **56 records**, gives the percentage of members exceeding fixed thresholds: precipitation over the last 1 h, 3 h and since initialization (12.7–127 mm), composite reflectivity (10–50 dBZ), surface CAPE (500–3000 J/kg) and CIN (0 to −400 J/kg), 2 m dewpoint (283–294 K), 2 m temperature below freezing, precipitable water (25–50 mm), 0–3 km helicity (100–400 m²/s²), 10 m wind (10.3–25.7 m/s), cloud ceiling (below 305–3050 m) and visibility (below 400–6400 m). Records are correctly encoded with the GRIB2 probability templates (PDT 5, and PDT 9 for precipitation). The values are **neighbourhood- and Gaussian-smoothed** in the style of GSL's DESI viewer rather than raw member fractions — most values fall between the 1/18 steps — and the smoothing radius used on the live feed is not stated (TBD). Files are small, about 14 MB per step.

---

## Data availability
- **Is the data free?** Yes
- **License:** Public domain (U.S. government work; CC0-equivalent). Distributed under the NOAA Open Data Dissemination (**NODD**) programme. Note the experimental, non-operational status — the data carries a research/evaluation-only caveat, though this is a use disclaimer rather than a licence restriction.
- **Is the data downloadable?** Yes — anonymous public access confirmed (no account, no credentials, no approval gate).
- **Data formats:** GRIB2 (`.pgrb2`), each file paired with a `.idx` index for byte-range subsetting. NCEP-style filenames, e.g. `hrrrcast.m00.t12z.pgrb2.f06` (member 00, 12 UTC cycle, forecast hour 06), `hrrrcast.avg.t12z.pgrb2.f06` (ensemble mean), `hrrrcast.spr.t12z.pgrb2.f06` (ensemble spread), `hrrrcast.prob.t12z.pgrb2.f06` (threshold probabilities). The pipeline can also write NetCDF, but only GRIB2 is published.
- **Retention:** short rolling window — roughly 2.5 days (re-checked 2026-12-10 02:50 UTC: oldest retained cycle 2026-12-07 12 UTC). There is no long-term archive on this bucket.
- **Missing cycles and products:** cycles do go missing — 2026-12-08 07–15 UTC (nine cycles) were absent on the 2026-12-09 check — and some cycles publish members only, with no mean, spread or probability files (2026-12-08 16 and 17 UTC). Check per cycle rather than assuming 24 complete cycles a day.
- **Official download location:**
  - S3 browsable index: https://noaa-gsl-experimental-pds.s3.amazonaws.com/index.html#HRRRCast/
  - Bucket / path: `s3://noaa-gsl-experimental-pds/HRRRCast/<YYYYMMDD>/<HH>/`

### Volume

Live-measured from the 2026-12-09 00 and 01 UTC cycles. The 18 members, the mean and the spread carry an identical 173-record inventory, so volume scales close to linearly with member count; the probability file is small.

| | 48 h cycles (00/06/12/18) | 18 h cycles (other 20) |
|---|---|---|
| Objects per cycle (incl. `.idx`) | 2,058 | 798 |
| Steps per token | 49 | 19 |
| Member GRIB2 file size | ~480 MB | ~450 MB |
| Volume per member | ~23 GB | ~8.4 GB |
| Mean + spread + probability | ~39 GB | ~14 GB |
| **Volume per cycle** | **~460 GB** | **~165 GB** |

Daily total is roughly **5.1 TB** (down from ~5.4 TB in August 2026, as member files shrank from ~504 MB). Byte-range subsetting via the `.idx` sidecars is effectively mandatory for any practical use; whole-file retrieval of even a single member-cycle is a ~23 GB download.

### GRIB2 encoding caveats

One encoding decision will silently mislead standard tooling (a second, the APCP encoding, has been fixed):

- **Everything is Product Definition Template 0.** Members, ensemble mean, and ensemble spread all use PDT 0 (deterministic forecast). `numberOfForecastsInEnsemble`, `perturbationNumber`, `typeOfEnsembleForecast`, and `derivedForecast` are **absent from every message**. Member identity, and the distinction between a member, the mean, and the spread, exist **only in the filename**. A tool that groups by GRIB header alone will treat the spread field as an eighteenth-plus member and silently corrupt any statistic computed from it. Contrast [HGEFS](../../../ensemble_models/global/usa/hgefs.md), which declares its ensemble size correctly in-header.
- **APCP encoding was fixed in October 2026.** Through at least August 2026 the single precipitation record was encoded as instantaneous (`stepType = instant`, PDT 0), though it was empirically a per-step hourly accumulation. As of the 2026-12-09 check, members, mean and spread carry **two properly encoded accumulations** (PDT 8, `stepType = accum`, `typeOfStatisticalProcessing = 1`): the hourly amount (e.g. `5-6 hour acc` at f06) and the run-total (`0-6 hour acc`). The change matches the pipeline's 2026-10-06/08 commits; the exact feed date is not recoverable given the ~2.5-day retention. Code reading older downloads should not assume the new encoding.

Spread was confirmed to be genuine ensemble standard deviation rather than a mislabelled member: 2 m temperature at f06 spanned 0.07–2.54 K (mean 0.535 K) against member fields spanning 278–320 K (2026-08-06 12 UTC), and 0.06–2.98 K (mean 0.62 K) against members spanning 259–305 K (2026-12-09 12 UTC).

---

## Notes
- **AI approach.** HRRR-Cast is a standalone data-driven AI emulator of the physics-based HRRR — NOAA's first *regional* experimental AI forecast system.
- **Relationship to HRRR.** It was conceived as an emulator of [HRRR](./hrrr.md), sharing HRRR's 3 km CONUS grid, and inherits that grid exactly. Early evaluations reported it performing at least as well as the operational HRRR for reflectivity out to ~7 hours, with comparable performance to 48 hours and comparable humidity, temperature, and wind skill. As of V3, GSL reports reflectivity and precipitation skill comparable to the operational HRRR at all forecast times, and ensemble performance comparable to HRRR and to experimental [RRFS](./rrfs.md) configurations. It complements rather than replaces HRRR.
- **Cycle length matches HRRR's pattern.** The 48 h / 18 h split by synoptic cycle mirrors the operational HRRR CONUS schedule exactly — a consequence of the emulation target, and convenient for like-for-like verification.
- **Verification & tooling.** Verified with the "WxVx" tool (built on the Model Evaluation Tools, MET) and compared against the operational HRRR in real time via GSL's Model Analysis Tool Suite (MATS). Ensemble output — including individual members in a "postage stamp" layout — is viewable in GSL's DESI visualization tool.
- **Efficiency.** Reported at 100–1000× the computational efficiency of the operational HRRR; runnable on a single laptop. GSL characterises the deterministic configuration as ~1000× faster and the probabilistic configuration as ~100× faster.
- **Code and weights are public.** The live pipeline is published at https://github.com/NOAA-GSL/HRRRCast-live (default branch `master`), which documents the ensemble driver, diagnostic computation, and GRIB2 export path. This is unusual among operational-track NWP systems and makes the ensemble construction independently auditable. It is actively developed — a PyTorch inference port was added in July 2026 — and its commit log is the most reliable record of feed changes, since GSL does not announce them.
- **GSL's HRRR-Cast home page is out of date.** As of December 2026 it still describes 6 km spacing and 18 h forecasts, and lists 3 km and 48 h as future plans; use the V3 announcement and the live feed instead.
- **Ongoing development.** Stated focus areas are continued ensemble performance improvements, downscaling for fire-weather applications, and incorporating AI data assimilation. Formal evaluation at the NOAA Hazardous Weather Testbed was expected during 2026.

---

## Recent version history

### Version 1 — released July 2025
NOAA's first regional experimental AI forecast system, released by GSL. Trained on ~3 years of HRRR data. Produced forecasts at multiple lead times (1-, 3-, and 6-hour) for reflectivity, temperature, humidity, and winds across CONUS, with 12 vertical levels. Ran on a 6 km effective grid (every other HRRR grid point). Early results showed promise for probabilistic forecasting.

### Version 2 — experimental at EMC since September 2025 (announced November 24, 2025)
- Vertical resolution increased from **12 to 20 levels**
- New variables: 10 m and 80 m winds, 2 m dewpoint, 2 m relative humidity, total cloud cover, visibility, and cloud ceiling height
- Precipitation extended to **hourly accumulations**; convective diagnostics (CAPE, CIN) added
- Introduced the **HRRR-Cast ensemble** (9 members, hourly, to 48 h)
- Trained on **4 years** of HRRR data
- Still on the 6 km effective grid

### Version 3 — released March 2026
- **Horizontal resolution increased to native 3 km**, matching the operational HRRR — the first version to do so
- Trained on **nine years** of HRRR data
- **~30 new diagnostic variables**, including wind shear, helicity, updraft helicity, and vertical velocity extrema. GSL notes the new severe-convective fields require further investigation
- Low, mid, and high cloud cover added as **direct neural-network predictions**
- Reflectivity and precipitation skill now comparable to the operational HRRR at all forecast times
- Prepared for integration into Project EAGLE; code and data released publicly via NODD
- Ensemble size on the live feed rose to 18 members between the V3 release and August 2026 (9 members through 2026-07-10, 14 from 2026-07-11, 18 by early August). No NOAA source documents the count; the pipeline commit of 2026-06-15 that halved the diffusion inference steps "to allow for 2x members" is the likely enabler

**Unversioned pipeline changes since V3** (from the public pipeline repository; no new version number has been announced):
- June 2026: ensemble spread output added; second-order diffusion sampler; correlated noise between consecutive forecast hours
- October 2026: threshold probability products and multi-period precipitation accumulations written to GRIB2 (now the `prob` file and the two APCP records)
- 2026-11-21: network architecture updated; 2026-12-10: new network weights
- 2026-12-09: optional score-based data assimilation added (off by default; see *Data assimilation*)

---

## Official documentation
- HRRR-Cast home page (NOAA GSL; out of date as of Dec 2026): https://gsl.noaa.gov/hrrrcast/
- Abdi, D., I. Jankov, P. Madden, V. Vargas, T. A. Smith, S. Frolov, M. Flora, and C. Potvin, 2026: HRRRCast: A Data-Driven Emulator for Regional Weather Forecasting at Convection-Allowing Scales. *Artif. Intell. Earth Syst.*, 5(2), e250061, https://doi.org/10.1175/AIES-D-25-0061.1 (preprint: arXiv:2507.05658)
- "HRRRCast Version 3: New release of NOAA's experimental regional AI forecast model" (NOAA GSL, Mar 25, 2026): https://gsl.noaa.gov/news/hrrrcast-version-3-new-release-of-noaas-experimental-regional-ai-forecast-model/
- "HRRRCast: Hourly, High-resolution Ensemble Forecasts Join Project EAGLE" (NOAA EPIC, May 19, 2026): https://epic.noaa.gov/hrrrcast-ensemble-forecasts-join-project-eagle/
- Project EAGLE ensemble configuration (NOAA EPIC): https://epic.noaa.gov/ai/eagle-ensemble-configuration/
- "New upgrades to HRRR-Cast" (NOAA GSL, Nov 24, 2025): https://gsl.noaa.gov/news/new-upgrades-to-hrrr-cast-noaas-experimental-ai-powered-regional-model/
- "NOAA Research develops an AI-powered sibling to its flagship weather model" (NOAA Research, Jul 22, 2025): https://research.noaa.gov/noaa-research-develops-an-ai-powered-sibling-to-its-flagship-weather-model/
- Live pipeline source code (NOAA-GSL): https://github.com/NOAA-GSL/HRRRCast-live
- AWS data (experimental PDS, S3): https://noaa-gsl-experimental-pds.s3.amazonaws.com/index.html#HRRRCast/
