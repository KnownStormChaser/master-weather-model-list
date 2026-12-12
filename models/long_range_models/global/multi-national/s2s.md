# S2S (Sub-seasonal to Seasonal Prediction Project database)

## What this model is
The S2S database is a multi-centre archive of **sub-seasonal ensemble forecasts and reforecasts** (about 1 to 9 weeks ahead), hosted by ECMWF. Thirteen operational and research centres have contributed; twelve still deliver real-time forecasts (see *Multi-model composition*). Each centre's ensemble is stored as it was produced, regridded to a common **1.5°** grid with a common parameter set, so the database is a set of **individual-model ensembles** rather than a combined multi-model product. No multi-model mean or probability product is distributed.

It began in 2013 as the WWRP/WCRP Sub-seasonal to Seasonal Prediction Project. The project ended at the end of 2023, but archiving continues in a further five-year phase (2024–2028). Real-time forecasts start in January 2015 and reach the present, released after a **48-hour or 1-week delay** depending on the centre.

It is also the catalog's only free route to the **ECMWF IFS sub-seasonal ensemble** (101 members, 46 days, daily at 00 UTC), which has no entry of its own because it is not on ECMWF's open data server (see Notes).

---

## Who runs it
- **Organization:** European Centre for Medium-Range Weather Forecasts (ECMWF), which hosts the archive in MARS and serves it through the ECMWF Data Store (ECDS). Data comes from the contributing centres listed below.
- **Country / region:** Multi-national
- **Coordinating body / programme:** WWRP/WCRP Sub-seasonal to Seasonal Prediction Project (2013–2023); archiving continued for 2024–2028

---

## What area it covers
- **Coverage:** Global
- **Domain details:** Regular latitude–longitude grid at **1.5°** (240 × 121, live-verified), **1.0°** for ocean parameters. Every centre is delivered on the same grid, whatever its native resolution.

---

## Basic details
- **Model type:** Long-range coupled and atmosphere-only ensemble forecasts; multi-model archive (individual ensembles, not combined)
- **Model system / core:** Varies by centre (see *Multi-model composition*)
- **Range class:** Sub-seasonal (forecast lengths 34–65 days, centre-dependent)
- **Forecast length:** 34 days (JMA) to 65 days (IAP-CAS). ECMWF: 46 days (1104 h).
- **Initialization cadence:** Centre-dependent: daily (ECMWF, IAP-CAS, JMA, KMA, NCEP, UKMO), twice weekly (CMA and ECCC Mon/Thu; CPTEC Wed/Thu) or weekly (CNR-ISAC, CNRM, HMCR on Thursdays). All real-time starts in the archive are 00 UTC.
- **Ensemble generation:** Centre-dependent (burst or lagged)
- **Ensemble size:** 4 to 101 members, centre-dependent. ECMWF: control + 100 perturbed (live-verified).
- **Temporal output resolution:** 6-hourly instantaneous or 24-hour averages/accumulations, depending on the parameter. For example, 2 m temperature is served only as 24-hour means (`0_24` … `1080_1104` for ECMWF, verified).
- **Output aggregation levels:** Raw ensemble members (control and perturbed) on the common grid. No anomalies, means or probabilities are distributed.

---

## Coupled configuration
Varies by centre. Most current contributors are coupled to an ocean model (ECMWF, CMA, CNRM, ECCC, IAP-CAS, JMA, KMA, NCEP, UKMO), and most of those also run an active sea-ice model. CNR-ISAC, CPTEC and HMCR have no ocean resolution or sea-ice entry in the S2S model table, so they appear to be atmosphere-only. Per-centre ocean resolutions are in the table under *Multi-model composition*. Details for each system are on the S2S "Models" pages (see *Official documentation*).

---

## Initialization
Each centre initializes its own model from its own analyses. There is no shared S2S initialization.

---

## Hindcasts (reforecasts)
Reforecasts are a **separate ECDS dataset**, `s2s-reforecasts`, with the same grid, parameters and forecast lengths as the real-time forecasts. They come in two types, depending on the centre:
- **Fixed:** one reforecast set made once for a model version and kept until the next version (BoM, CMA, CNR-ISAC, CNRM, CPTEC, IAP-CAS, JMA, NCEP).
- **On the fly:** reforecasts run continuously alongside the real-time forecasts, covering the past *N* years for each new start date, so the set grows over time (ECCC, ECMWF, HMCR, KMA, UKMO).

- **Hindcast periods:** Centre-dependent, from 1981 onward (BoM 1981–2013; NCEP 1999–2010; ECMWF the past 20 years). See the table under *Multi-model composition*.
- **Hindcast ensemble size:** 4 to 33 members, centre-dependent. ECMWF: 11.
- **ECMWF reforecast cadence:** odd-numbered days of each month (1st, 3rd … 31st, excluding 29 February), since CY49R1.
- **Request keys:** `year`/`month`/`day` give the model version date (the real-time start the reforecast belongs to), and `hyear`/`hmonth`/`hday` give the past date being reforecast. For ECMWF the ECDS form offered `hyear` 1995–2025 on 2026-12-12.
- **Access:** no delay. The licence states the reforecasts can be accessed without restriction.
- **Distributed alongside forecasts?** Separate dataset, same access route and licence.

---

## Sources of predictability
The MJO is the main source of skill in weeks 3–4, with stratospheric variability, ENSO, soil moisture and sea ice contributing. The database's original purpose was to compare how well different systems capture these.

---

## Multi-model composition
- **Contributing centres:** 13 (12 active). The table shows each centre's current system, from the S2S "Models" page (fetched 2026-12-12), with the licence and real-time delay from the S2S licence (rev. 5). "Latest real-time start" is the most recent date the ECDS request form offered on 2026-12-12.

| Centre (MARS code) | Current system | Length | Members | Starts | Reforecasts | Licence | Delay | Latest real-time start |
|---|---|---|---|---|---|---|---|---|
| BoM (`ammc`) | POAMA P24 | 62 d | 32+1 | Thu, Sun | Fixed, 1981–2013 | **CC BY-NC 4.0** | 1 week | **2020-09-24 (stopped)** |
| CMA (`babj`) | BCC-CPS-S2Sv2 | 60 d | 3+1 | Mon, Thu | Fixed, 2008–2022 | **CC BY-NC 4.0** | 48 h | 2026-12-10 |
| CNR-ISAC (`isac`) | GLOBO | 35 d | 40+1 | Thu | Fixed, 2001–2020 | **CC BY-NC 4.0** | 48 h | 2026-12-10 |
| CNRM (`lfpw`) | S2S-SYS3 | 46 d | 25 | Thu | Fixed, 1999–2024 | **CC BY-NC 4.0** | 1 week | 2026-12-03 |
| CPTEC (`sbsj`) | BAM-1.2 | 35 d | 11 | Wed, Thu | Fixed, 1999–2018 | **CC BY-NC 4.0** (see Notes) | 48 h | 2026-12-10 |
| ECCC (`cwao`) | GEPS 8 | 39 d | 20+1 | Mon, Thu | On the fly, 2001–2020 | CC BY 4.0 | 48 h | 2026-12-10 |
| ECMWF (`ecmf`) | IFS CY50R1 | 46 d | 100+1 | Daily | On the fly, past 20 years | CC BY 4.0 + ECMWF Terms of Use | 48 h | 2026-12-10 |
| HMCR (`rums`) | RUMS | 46 d | 40+1 | Thu | On the fly, 1991–2020 | CC BY 4.0 | 48 h | 2026-12-03 |
| IAP-CAS (`anso`) | CAS-FGOALS-f2-V1.4 | 65 d | 49 | Daily | Fixed, 1999–2018 | **CC BY-NC 4.0** | 48 h | 2026-12-09 |
| JMA (`rjtd`) | CPS4 | 34 d | 4+1 | Daily | Fixed, 1991–2020 | **CC BY-NC 4.0** | 48 h | 2026-12-10 |
| KMA (`rksl`) | GloSea6-GC3.2 | 60 d | 8 | Daily | On the fly, 1993–2022 | CC BY 4.0 | 48 h | 2026-12-10 |
| NCEP (`kwbc`) | CFSv2 | 44 d | 15+1 | Daily | Fixed, 1999–2010 | CC BY 4.0 | 48 h | 2026-12-09 |
| UKMO (`egrr`) | GloSea6-GC5.1 | 60 d | 4 | Daily | On the fly, 1993–2016 | CC BY 4.0 | 1 week (see Notes) | 2026-12-05 |

- **Non-commercial centres:** data from BoM, CMA, CNR-ISAC, CNRM, CPTEC, IAP-CAS and JMA is **CC BY-NC 4.0**: free to download, but not for commercial use. Data from ECCC, ECMWF, HMCR, KMA, NCEP and UKMO is CC BY 4.0, and ECMWF's data also falls under the ECMWF Terms of Use.
- **Combination method:** None. Members are stored per centre on a common grid; combining them is left to the user.
- **Common delivered grid:** 1.5° (1.0° for ocean parameters)
- **Related entries:** [GEPS](../../../ensemble_models/global/canada/geps.md) (ECCC's contribution is the GEPS 8 extended run), [CFSv2](../../global/usa/cfsv2.md) (NCEP), [BAM](../../../nwp_models/global/brazil/bam-cptec.md) (CPTEC's BAM-1.2), and [IFS ENS](../../../ensemble_models/global/eu/ifs-ens.md) (whose separate sub-seasonal sibling is ECMWF's contribution). The other centres' sub-seasonal systems have no entries of their own.

---

## What it provides
- Control and perturbed ensemble members for each centre, real-time and reforecast
- **54 variables** across four level types (ECMWF, ECDS form, 2026-12-12). Other centres supply subsets.
  - **Single level (38):** 2 m temperature and dewpoint, 6-hourly max/min 2 m temperature, 10 m wind, mean sea-level and surface pressure, total and convective precipitation, snowfall, CAPE, total cloud cover, total column water, radiation and heat fluxes, surface stresses, runoff, snow depth/density/albedo, soil moisture and temperature (top 20 and 100 cm), skin temperature, SST, sea-ice fraction, plus static land-sea mask, orography and soil type
  - **Pressure levels (6):** geopotential height, temperature, specific humidity, u/v wind and vertical velocity at 1000, 925, 850, 700, 500, 300, 200, 100, 50 and 10 hPa (not every variable on every level)
  - **Isentropic (1):** potential vorticity at 320 K
  - **Oceanic (9, 1° grid):** upper-300 m mean potential temperature and salinity, mixed-layer thickness, 20 °C isotherm depth, sea-surface height, surface salinity, surface currents and sea-ice thickness, for the coupled centres that supply them
- Lead times: 6-hourly steps (`0` … `1104` for ECMWF) for instantaneous fields, and 24-hour periods (`0_24` … `1080_1104`) for averaged and accumulated fields

Not provided: multi-model means, anomalies, probabilities or indices. Viewer-only products built on the database are out of scope.

---

## Data availability
- **Is the data free?** Yes. Downloading needs a free ECMWF account and acceptance of the S2S licence on ECDS.
- **License:** S2S licence (rev. 5), split by centre:
  - **CC BY 4.0:** ECCC, ECMWF, HMCR, KMA, NCEP, UKMO. ECMWF data also falls under the ECMWF Terms of Use. Attribution format: "This service is based on data and products of [data provider]", with ECDS as the source.
  - **CC BY-NC 4.0 (non-commercial only):** BoM, CMA, CNR-ISAC, CNRM, CPTEC, IAP-CAS, JMA
  - Written scientific works based on S2S data must acknowledge S2S. Dataset DOIs: forecasts 10.21957/5ac361bf, reforecasts 10.21957/1bf331b9.
- **Real-time delay:** 48 hours for CMA, CNR-ISAC, CPTEC, ECCC, ECMWF, HMCR, IAP-CAS, JMA, KMA and NCEP; 1 week for BoM, CNRM and UKMO. Reforecasts have no delay.
- **Is the data downloadable?** Yes
- **Data formats:** GRIB2 (ECMWF fields use product definition template 11, verified)
- **Official download location:**
  - Real-time forecasts: https://ecds.ecmwf.int/datasets/s2s-forecasts
  - Reforecasts: https://ecds.ecmwf.int/datasets/s2s-reforecasts
- **Access route notes:**
  - **ECDS API:** endpoint `https://ecds.ecmwf.int/api`, with a personal API key, using the `ecmwf-datastores-client` Python package (or `cdsapi`). Requests take `origin`, `year`/`month`/`day`, `time` (`00:00`), `level_type`, `variable`, `forecast_type` (`control_forecast` / `perturbed_forecast`), `leadtime_hour` and, for reforecasts, `hyear`/`hmonth`/`hday`.
  - **Check what exists before requesting.** Valid dates and lead times differ by centre and variable. POST the partial request to `https://ecds.ecmwf.int/api/retrieve/v1/processes/{s2s-forecasts|s2s-reforecasts}/constraints` (no key needed) to get the valid remaining values. A request for a step a variable doesn't have fails at the MARS stage rather than at submission (e.g. `leadtime_hour` `0` or `1104` for 2 m temperature, which is 24-hour means only).
  - **MARS S2S catalogue:** https://apps.ecmwf.int/data-catalogues/s2s, for browsing and MARS-style requests (ECMWF account)
  - **Sample size (ECMWF):** one variable, all 100 perturbed members, one 24-hour period: 100 GRIB messages, ~5.8 MB

---

## Notes
- **The IFS sub-seasonal ensemble is only free here.** ECMWF's sub-seasonal system (101 members, 46 days, daily at 00 UTC, ~32 km, CY50R1 since 13 May 2026) has been open-licensed since July 2024 for data at 0.4° or coarser, but ECMWF's open data server carries only the medium-range `enfo` and `oper` streams (`ifs/0p25/`, checked 2026-12-12). S2S is the route found that needs no payment, at reduced resolution (1.5° instead of the model's ~32 km), with the S2S parameter set and a 48-hour delay. The 2026-12-10 00 UTC run was retrievable on 2026-12-12 with all 101 members to 1104 h. See the [long-range models README](../../README.md#the-ifs-sub-seasonal-ensemble).
- **BoM stopped contributing in September 2020.** Its last real-time start is 2020-09-24 (POAMA P24); its archive (2015–2020) and fixed reforecasts (1981–2013) stay available. It is listed for completeness of the archive, not as an active source.
- **Licence conflicts in ECMWF's own documentation:**
  - **CPTEC:** the S2S "Models" table lists CPTEC as CC BY 4.0, but the binding S2S licence (rev. 5) on ECDS lists it under CC BY-NC 4.0. This entry follows the licence.
  - **UKMO delay:** the "Models" table gives a 3-week delay for UKMO, but the licence says 1 week. The ECDS form matches the licence: the latest UKMO start on 2026-12-12 was 2026-12-05.
  - **ECMWF version:** the "Models" summary table still lists CY49R1 for ECMWF, but ECMWF's own S2S model page lists CY50R1 (13 May 2026, with new NEMO4/SI3 ocean and sea ice and an 11-member reforecast).
- **HMCR's 10 December start was missing** from the form on 2026-12-12, although HMCR is listed with a 48-hour delay. Whether this was a late delivery is **TBD**.
- **Earlier exclusion reconsidered.** This system had been noted as a probable exclusion (research-only terms and a 3-week real-time embargo under the earlier S2S licence). The current licence (rev. 5) makes six centres CC BY 4.0 and shortens the delay to 48 hours for most, which brings it into scope. Delayed access is accepted here because the delay is short relative to the forecast range.
- **IRI Data Library mirror.** IRIDL also hosts an S2S copy, now behind a sign-in and due to move to Columbia's forecast.ccsr service (see [SubC](./subc.md) Notes). ECDS is the primary source.
- **Distinct from [SubC](./subc.md).** SubC is a separate, mostly North American consortium with its own weekly multi-model products at 1°. ECCC GEPS and NCEP CFSv2 contribute to both.
- **Model versions change underneath the archive.** Each centre upgrades on its own schedule (e.g. CMA's current version from 3 December 2026, JMA CPS4 from 22 January 2026, UKMO GloSea6-GC5.1 from 3 March 2026), and fixed reforecast sets are replaced at each upgrade. Match real-time forecasts to the reforecast set for the same model version.

---

## Recent version history
Contributor changes in the last year, from the S2S "Models" page:
- **3 December 2026:** CMA real-time and reforecasts on a new fixed reforecast set (2008–2022) for BCC-CPS-S2Sv2.
- **1 August 2026:** KMA GloSea6-GC3.2 reforecast period extended to 1993–2022.
- **13 May 2026:** ECMWF IFS CY50R1 (new NEMO4/SI3 ocean and sea-ice models; reforecast size 11).
- **3 March 2026:** UKMO GloSea6-GC5.1; reforecasts switched on 9 March 2026.
- **22 January 2026:** JMA CPS4 (L128); reforecast size 12+1.
- **6 November 2025:** CNRM S2S-SYS3 (46 days, L137); new 1999–2024 reforecasts added on 23 March 2026.

---

## Official documentation
- ECDS real-time forecasts: https://ecds.ecmwf.int/datasets/s2s-forecasts
- ECDS reforecasts: https://ecds.ecmwf.int/datasets/s2s-reforecasts
- S2S licence: https://ecds.ecmwf.int/licences/s2s-licence
- S2S models (all centres): https://confluence.ecmwf.int/display/S2S/Models
- ECMWF model description: https://confluence.ecmwf.int/display/S2S/ECMWF+Model
- MARS S2S catalogue: https://apps.ecmwf.int/data-catalogues/s2s
- Vitart et al. (2017), *The Subseasonal to Seasonal (S2S) Prediction Project Database*, BAMS: https://doi.org/10.1175/BAMS-D-16-0017.1
