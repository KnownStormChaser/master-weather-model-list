# APCC MME (APEC Climate Center Multi-Model Ensemble)

## What this model is
The APCC MME is a multi-model seasonal forecasting system run by the APEC Climate Center (APCC) in Busan, Korea. Each month APCC collects real-time forecasts and hindcasts from independently operated coupled seasonal prediction systems around the Asia-Pacific and beyond, regrids them to common 1° and 2.5° grids, and combines them into deterministic and probabilistic multi-model forecasts. It has two faces, both distributed as gridded NetCDF:

- **MME products** — APCC's combined forecasts: 3-month and 6-month outlooks, as deterministic anomalies (SCM method) and tercile probabilities (GAUS method), monthly and seasonal means.
- **Individual model data (MME-MODEL)** — the per-system input data APCC builds the MME from: full ensemble members, monthly means, absolute values, for forecasts and hindcasts.

Forecast length runs from 3 to 11 months depending on the contributing system. Membership changes often as centres join, upgrade or drop out (see Multi-model composition).

---

## Who runs it
- **Organization:** APEC Climate Center (APCC), Busan, Republic of Korea
- **Country / region:** Republic of Korea (multi-national; established by the Asia-Pacific Economic Cooperation forum)
- **Coordinating body / programme:** APEC. Contributing centres in the current MME are APCC, BoM, CMCC, CWA (Chinese Taipei), ECCC, HMC (Russia), JMA, KMA, Météo-France, MGO (Russia), NASA, NCEP, PNU-RDA (Korea) and UK Met Office.

---

## What area it covers
- **Coverage:** Global
- **Domain details:** Two delivered grids, both regular lat-lon:
  - **2.5° × 2.5°** — 144 × 73 points, latitudes 90 to −90, longitudes 0 to 357.5. Individual-model archive from January 2015.
  - **1° × 1°** — 360 × 180 points, centred on half-degrees (latitudes 89.5 to −89.5, longitudes 0.5 to 359.5). Individual-model archive from October 2022.

  Contributing systems are bilinearly regridded by APCC (ESMF); native model resolutions are finer and vary by system (see Coupled configuration).

---

## Basic details
- **Model type:** Multi-model ensemble (umbrella) of coupled seasonal prediction systems — deterministic and probabilistic MME products, plus per-system ensemble member data
- **Model system / core:** Varies by member (see Multi-model composition)
- **Range class:** Seasonal
- **Forecast length:** MME products: 3-month and 6-month outlooks. Individual systems: 3 months (HMC SL-AV, MGO MGOAM2.4) up to 11 months (ECCC CanSIPSv3)
- **Initialization cadence:** Monthly. MME products are released around the 15th of each month; the December 2026 MME was issued 16 November 2026. Each centre initializes on its own schedule (burst on the 1st, lagged over the preceding month, or weekly lagged starts) — see the APCC system descriptions.
- **Ensemble generation:** Multi-model — each system contributes its own ensemble (burst or lagged), which APCC combines
- **Ensemble size:** No single fixed total. Real-time members per system in the December 2026 individual-model files range from 10 (APCC SCoPS, MGO, NASA) to 84 (KMA GloSea6GC3.2) — see the table under Multi-model composition
- **Temporal output resolution:** Monthly means
- **Output aggregation levels:** Monthly and 3-month (seasonal) means. MME products are anomalies (deterministic) or tercile probabilities (probabilistic); individual-model data are absolute monthly means per ensemble member

---

## Coupled configuration
Each member is an independently developed system; there is no common formulation, only the common delivered grids. Most are fully coupled atmosphere–ocean–sea-ice systems, but two of the Russian contributions are not: **HMC SL-AV** is an atmosphere-only model with persisted SST and sea-ice anomalies, and **MGO MGOAM2.4** is atmosphere-only with prescribed SST. Native configurations per APCC's system descriptions (atmosphere / ocean):

| Centre | System | Atmosphere | Ocean |
|---|---|---|---|
| APCC | SCoPS | ECHAM5.3 T159L31 | POP2.0.1, 0.3–0.5° × 1°, L40 |
| BoM | ACCESS-S2 | UM, N216 (~60 km) L85 | NEMO ORCA025, L75 |
| CMCC | SPS4 | CAM6 ~0.5°, L83 | NEMO4.2 ~0.25°, L75 |
| CWA | CWACFSv2 | TL395L60 (APCC's BSISO description says TL359L60; TBD) | MOM5, 0.5°, L40 |
| ECCC | CanSIPSv3 (CanESM5.1p1 + GEM5.2-NEMO) | T63L49 / ~1° Yin-Yang L85 | NEMO ORCA1, L45 / L50 |
| HMC | SL-AV (SL-AV-072L96) | 0.72° × 0.9°, L96 | None (persisted SST anomaly) |
| JMA | MRI-CPS4 | JMA-GSM TL319L128 | MRI.COMv5.0, 0.25°, L60 |
| KMA | GloSea6GC3.2 | UM 11.5, N216L85 | NEMO 3.6 eORCA025, L75 |
| Météo-France | System 9 | ARPEGE v6.5 TL359, L137 | NEMO v4.2.0, 0.25°, L75 |
| MGO | MGOAM2.4 | T63L25 | None (prescribed NESDIS SST) |
| NASA | GEOS-S2S | 0.5°, L72 | MOM5, 0.5°, L40 |
| NCEP | CFSv2 | GFS T126L64 | MOM4, 0.25–0.5°, L40 |
| PNU-RDA | CGCMv2.0 | CCM3 T42L18 | MOM3, ~2.8° × 0.7–2.8°, L40 |
| UK Met Office | GloSea6 | UM N216L85 | NEMO ORCA025, L75 |

APCC's system-description PDF lags operational upgrades (for example, it still lists NASA as GEOS-S2S-2.1 and describes UKMO GloSea6 with UM 8.6/NEMO 3.4); treat the native-resolution details as indicative (TBD).

---

## Initialization
Initialization varies by member: each centre initializes its own system from its own analyses and/or reanalyses. There is no shared APCC initialization. Per-system details are in APCC's model description document (see Official documentation).

---

## Hindcasts (reforecasts)
- **MME hindcasts:** The deterministic MME is calibrated against a common **1993–2016** hindcast period (stated in the MME file metadata). MME hindcasts are distributed on the same 3-MON / 6-MON pages as the forecasts.
- **Individual-model hindcasts:** Organized by **hindcast year** — the year a centre's hindcast set was supplied to APCC (2015–2026 at 2.5°, 2022–2026 at 1°). Each centre's period differs; the current (2026) sets span roughly 1980–2025, from NCEP CFSv2 (1982–2010) to PNU-RDA CGCMv2.0 (1980–2025, on the fly). Per-system periods are listed in the member table below.
- **Hindcast cadence / ensemble size:** Per system, usually fewer members than the real-time forecast (e.g., HMC SL-AV: 41 forecast members, 11 hindcast members, verified December 2026). Other systems' hindcast sizes per APCC's system descriptions (TBD).
- **Distributed alongside forecasts?** Yes — same pages and API, selected by prediction type (and, for individual models, hindcast year).

---

## Sources of predictability
ENSO is the dominant seasonal signal, with ocean heat content, sea ice, land-surface memory and the stratosphere contributing in the coupled members. The multi-model design is intended to sample model uncertainty better than any single system.

---

## Multi-model composition
- **Current contributing systems (December 2026 forecast).** Member counts and lead months verified from the individual-model files; "At APCC since" is the earliest forecast month offered for that system version in the 2.5° archive. Hindcast spans are the first and last target months of the 2026 hindcast set.

| Institute | System (APCC label) | Forecast members | Lead months | At APCC since | Hindcast (2026 set) |
|---|---|---|---|---|---|
| APCC | SCoPS (`SCOPS`) | 10 | 6 | Dec 2017 | 1982-03 – 2017-01 |
| BoM | ACCESS-S2 (`ACCESS-S2`) | 11 | 5 | Dec 2021 | 1981-02 – 2019-02 |
| CMCC | SPS4 (`SPS4`) | 50 | 5 | Sep 2025 | 1991-09 – 2022-12 |
| CWA | CWACFSv2 (`CWACFSv2`) | 30 | 9 | Mar 2025 | 1991-02 – 2021-02 |
| ECCC | CanSIPSv3 (`CANSIPSv3`) | 40 (20 + 20) | 11 | Aug 2024 | 1990-02 – 2021-01 |
| HMC | SL-AV (`SL-AV`) | 41 | 3 | Jan 2015 (start of archive) | 1991-02 – 2020-12 |
| KMA | GloSea6GC3.2 (`GLOSEA6GC3.2`) | 84 | 6 | Apr 2022 | 1991-02 – 2022-12 |
| Météo-France | System 9 (`SYS9`) | 51 | 5 | Jun 2025 | 1991-06 – 2025-01 |
| MGO | MGOAM2.4 (`MGOAM2.4`) | 10 | 3 | Oct 2024 | 1991-02 – 2021-02 |
| NASA | GEOS-S2S (`GEOS-S2S-2.1`) | 10 | 8 | Mar 2018 | 1981-02 – 2017-01 |
| NCEP | CFSv2 (`CFSv2`) | 20 | 6 | Jan 2015 (start of archive) | 1982-03 – 2011-02 |
| PNU-RDA | CGCMv2.0 (`CGCMv2.0`) | 35 | 6 | Jul 2023 (as PNU from Apr 2020) | 1980-03 – 2025-12 |
| UK Met Office | GloSea6 (`GLOSEA6`) | 41 | 5 | Mar 2021 | 1991-12 – 2017-02 |
| JMA | MRI-CPS4 | — | — | MME only (Feb 2026) | — |

- **JMA is MME-only.** JMA MRI-CPS4 is listed in the MME metadata (from the March–August 2026 forecast) but is not offered in the individual-model dataset.
- **NASA version conflict.** The individual-model dataset still labels NASA's contribution `GEOS-S2S-2.1`, with the latest file for November 2026, while the December 2026 MME metadata lists **GEOS-S2S-3**. This points to a transition to GEOS-S2S-3 not yet reflected in the individual-model dataset (TBD).
- **Not every system feeds every MME product.** The December 2026 3-month MME combined all 14 systems; the 6-month MME combined only the 8 with at least 6 lead months (SCoPS, CWACFSv2, CanSIPSv3, MRI-CPS4, GloSea6GC3.2, GEOS-S2S, CFSv2, CGCMv2.0).
- **Combination method:** Deterministic MME by the Simple Composite Method (SCM) — each model's anomaly against its own hindcast climatology, averaged with equal weight across models. Probabilistic MME by the GAUS method — tercile probabilities from a Gaussian fit to the pooled multi-model distribution (Min et al., 2009).
- **Common delivered grids:** 1° × 1° and 2.5° × 2.5°.
- **Per-contributor terms:** None stated; the whole dataset is under the same KOGL Type 1 licence (see Data availability).
- **Historical / retired systems in the archive** (forecast months at 2.5°):
  - APCC CCSM3 (Jan 2015 – Nov 2017), replaced by SCoPS
  - BCC CSM1.1m (Feb 2016 – Mar 2023); BCC no longer contributes
  - BoM POAMA (to Dec 2019) → ACCESS-S1 (Jan 2020 – Nov 2021) → ACCESS-S2
  - CMCC SPS2 (to Oct 2018), SPS3 (Feb–Oct 2020), SPS3.5 (Sep 2021 – Aug 2025) → SPS4
  - CWA GFST42 (to Dec 2017) → GFST119 (Jan 2018 – Oct 2020) → TCWA1Tv1.1 (Nov 2020 – Feb 2025) → CWACFSv2
  - ECCC under the earlier **MSC** label: CanCM (Jan 2016 – Aug 2019) and CanSIPSv2 (Sep 2019 – Dec 2021); then as ECCC: CanSIPSv2.1 (Jan 2022 – Jul 2024) → CanSIPSv3
  - KMA GloSea5GC2 (to Mar 2022) → GloSea6GC3.2
  - Météo-France System 7 (Feb–Jul 2021), System 8 (Aug 2021 – May 2025) → System 9
  - MGO MGOAM-2 (to Sep 2024) → MGOAM2.4
  - NASA under the earlier **GMAO** label (Feb 2015 – Feb 2018) → GEOS-S2S-2.1
  - PKNU CGCMv1.0 (Mar – Dec 2025 only)
  - PNU CGCMv1.1 (to Mar 2020) and CGCMv2.0 (Apr 2020 – Jun 2023), continued from Jul 2023 under the **PNU-RDA** label
  - UK Met Office GloSea5 (to Feb 2021) → GloSea6

---

## What it provides
All products are gridded NetCDF (NetCDF-4), one file per variable, delivered in ZIP archives.

**MME products (MME-3MON and MME-6MON pages)** — CF-1.6 files:
- **Deterministic MME (SCM / "DMME")** — anomalies relative to the 1993–2016 hindcast climatology, as monthly means for each lead month and as 3-month seasonal means. Variables: `prec`, `slp`, `sst`, `t2m`, `t850`, `u200`, `u850`, `v200`, `v850`, `z500`.
- **Probabilistic MME (GAUS / "PMME")** — tercile probabilities (%) on a 4-value `level` dimension: three category probabilities that sum to 100%, plus a fourth undocumented field (TBD).
- Forecasts and hindcasts, at 1° and 2.5°. The selector offers MME issues from January 2015; whether the 1° MME goes back that far is unconfirmed (TBD).

**Individual model data (MME-MODEL page)** — files titled `MME_IN Data`:
- Every ensemble member, as absolute monthly means (e.g. `t2m` in K) for each lead month; the member dimension is named `level` (long name "Ensemble Members").
- Variables vary by system. The common core is `prec`, `slp`, `sst`, `t2m`, `t850`, `u200`, `u850`, `v200`, `v850` and `z500`. Some systems add `olr`, `ts`, `t200`/`t300`/`t500`, `u500`/`v500`, `u925`/`v925` and `z200`/`z850`, for 9–18 variables per system. HMC SL-AV has no `sst` at 1°.
- Forecasts and hindcasts.
- File sizes scale with member count. For example, one variable for the December 2026 2.5° forecast is ~1.8 MB zipped for BoM ACCESS-S2 (11 members) and ~8 MB for CMCC SPS4 (50 members). One variable for one 1° SCoPS forecast month is ~15 MB unzipped.

Viewer-only siblings (out of scope): APCC's seasonal outlook maps, outlook summaries and verification pages. The **BSISO** dataset on the same portal holds daily boreal summer intraseasonal oscillation index forecasts, not gridded fields, and is out of scope (see Notes).

---

## Data availability
- **Is the data free?** Yes. The latest-season MME ZIPs are anonymous; everything else requires a free, self-service APCC account (no approval step).
- **License:** Korea Open Government License (KOGL) Type 1: Attribution — reuse and redistribution permitted with attribution, broadly equivalent to CC BY. APCC asks users to include an acknowledgement crediting the MME producing centres for their forecast and hindcast data and APCC for collecting and archiving the data and producing the MME (full wording on each dataset page).
- **Is the data downloadable?** Yes
- **Data formats:** NetCDF (NetCDF-4), in ZIP archives
- **Official download location:**  
  - MME 3-month: https://apcc21.org/clik/dataset/mme/3-MON?lang=en
  - MME 6-month: https://apcc21.org/clik/dataset/mme/6-MON?lang=en
  - Individual models: https://apcc21.org/clik/dataset/model?lang=en
  - Latest-season deterministic MME, no account needed: https://apcc21.org/clikapi/download/MME/3-MON/FORECAST/FORECAST_3MON_SCM.zip and https://apcc21.org/clikapi/download/MME/6-MON/FORECAST/FORECAST_6MON_SCM.zip
  - CLIK API documentation: https://apcc21.org/clik/clikapi?lang=en
- **Access route notes:** Three routes, all needing an account except the latest-season ZIPs above:
  - **CLIK API.** Requests go as JSON with a personal API key to `https://apcc21.org/clikapi/request/apccdata`, are queued, then polled at `/clikapi/request/status/{id}` until a ZIP download URL is returned. APCC supplies Python and Java clients. Note that the Python client disables TLS certificate verification. Jobs complete in seconds. Individual-model hindcasts need an undocumented `hindcast_year` parameter (e.g. `"hindcast_year": "2026"`) alongside `"type": "HINDCAST"`.
  - **wget scripts.** The "Create script" button generates a bash script pointing at `https://www.apcc21.org/clikapi/sdownload/MODEL/{FORECAST|HINDCASTyyyy}/{INSTITUTE}_{MODEL}/{MON}/{YYYY}/{var}.nc`. The script authenticates with your account username and password (HTTP basic auth); without credentials these URLs return 401.
  - **Web "Request" jobs.** These are available at 2.5° only; the button is disabled for 1°, where the script or API must be used.

---

## Notes
- **Umbrella entry.** Several members have better open channels and their own entries: NCEP [CFSv2](../usa/cfsv2.md), ECCC [CanSIPS](../canada/cansips.md), and the C3S contributions documented under [C3S Seasonal](c3s-seasonal.md) (of the C3S systems, APCC also receives BoM ACCESS-S2, CMCC SPS4, JMA MRI-CPS4, Météo-France System 9 and UK Met Office GloSea6, but not ECMWF or DWD). NASA GEOS-S2S, ECCC and NCEP also feed [NMME](nmme.md). This entry cross-references rather than re-documenting them.
- **Unique open channel for several systems.** For APCC SCoPS, CWA CWACFSv2, HMC SL-AV, MGO MGOAM2.4, PNU-RDA CGCMv2.0 and KMA GloSea6GC3.2, APCC is the only known free gridded source of this seasonal output.
- **Regridded, monthly-mean subset.** What APCC distributes is each centre's output bilinearly interpolated to 1°/2.5° monthly means for 9–18 variables. It is not native-resolution or daily data. NCEP CFSv2 and NASA GEOS-S2S files are marked `regrid: None`, so they appear to be delivered to APCC already on the target grid.
- **Thin metadata in individual-model files.** These files declare `Conventions: None` and carry the ensemble-member axis as `level`; the MME files are CF-1.6.
- **File naming / date convention.** Forecasts are labelled by their **first target month**, not by issue date. For example, `FORECAST_APCC_SCOPS_DEC_2026_*.nc` starts on 1 December 2026 and was issued mid-November alongside the December MME. The API's `yearmonth` uses the same convention.
- **Gaps in the archive.** Some systems skip occasional months. HMC SL-AV has the most gaps (15 missing months at 2.5°, mostly 2017 and 2022–2023), and NASA is missing four (2020-12, 2024-04, 2025-05, 2026-03). CMCC, CWA, ECCC, Météo-France, MGO, NCEP and SCoPS have no gaps in their current-version runs. Check the selector before scripting bulk downloads.
- **Labels for the same centre change over time.** ECCC appears as MSC before 2022, NASA as GMAO before March 2018, and PNU-RDA as PNU before July 2023.
- **BSISO dataset out of scope.** The BSISO page distributes daily index forecasts (`.LY` files) from BoM, CWA, ECMWF and NCEP. These are index time series rather than gridded fields, so they fall outside the catalog — a candidate for the *Systems Not in the Catalog* page.
- **Other datasets on the portal.** The CMIP5, ERA5, NCEP Reanalysis and CHFP datasets on the same portal are climate-projection, reanalysis or research-hindcast datasets, not operational forecasts.

---

## Recent version history
- **December 2026:** MME metadata lists NASA as GEOS-S2S-3; no December NASA file in the individual-model dataset yet (TBD).
- **February 2026:** JMA MRI-CPS4 joins the MME (first for March–August 2026); MME only.
- **December 2025:** last PKNU CGCMv1.0 forecast.
- **September 2025:** CMCC SPS4 replaces SPS3.5.
- **June 2025:** Météo-France System 9 replaces System 8.
- **March 2025:** CWA CWACFSv2 replaces TCWA1Tv1.1; PKNU CGCMv1.0 joins.
- **October 2024:** MGO MGOAM2.4 replaces MGOAM-2.
- **August 2024:** ECCC CanSIPSv3 replaces CanSIPSv2.1.
- **July 2023:** PNU contribution continues as PNU-RDA CGCMv2.0.
- **March 2023:** last BCC CSM1.1m forecast.
- **October 2022:** 1° individual-model and MME data begin.
- **April 2022:** KMA GloSea6GC3.2 replaces GloSea5GC2.
- **December 2021:** BoM ACCESS-S2 replaces ACCESS-S1.

---

## Official documentation
- APCC home: https://apcc21.org/?lang=en
- CLIK API documentation: https://apcc21.org/clik/clikapi?lang=en
- MME contributing-system descriptions (APCC "Description of Seasonal Prediction System" PDF, linked from the dataset pages)
- Min, Kryjov and Park (2009), *A probabilistic multimodel ensemble approach to seasonal prediction*, Weather and Forecasting, 24, 812–828 (GAUS method)
- Min, Kryjov and Oh (2014), *Assessment of APCC multimodel ensemble prediction in seasonal climate forecasting*, J. Geophys. Res., 119, 12,132–12,150
- Min, Kryjov, Oh and Lee (2017), *Skill of real-time operational forecasts with the APCC multi-model ensemble prediction system during the period 2008–2015*, Climate Dynamics, 49, 4141–4156
- Ham et al. (2019), APCC SCoPS description, Climate Dynamics, 53, 3703–3704: https://doi.org/10.1007/s00382-019-04894-y
