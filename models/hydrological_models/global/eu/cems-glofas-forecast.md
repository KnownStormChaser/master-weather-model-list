# GloFAS Forecast (Global Flood Awareness System — medium-range forecast)

## What this model is
GloFAS Forecast is the medium-range global river discharge forecast of the Copernicus Emergency Management Service. It forecasts **discharge**, not water level. The LISFLOOD hydrological model generates runoff from a land surface and routes it through a global river network, producing daily mean discharge in m³ s⁻¹ on a 0.05° grid, together with the land surface states that produced it.

Since the GloFAS v5.0 release (10 December 2026 on the CEMS Early Warning Data Store), this dataset runs to **15 days** and comes in two forcings:
- a **51-member ensemble** forced by ECMWF IFS ENS;
- a **single deterministic run** forced by ECMWF's machine-learning AIFS Single.

The 30-day spliced configuration this dataset used to carry has been withdrawn. Lead times past day 15 are now a separate dataset, [GloFAS Sub-seasonal](./cems-glofas-subseasonal.md), which runs to 46 days. Its first 15 days are the same IFS-forced run as this dataset (see the verification note under *Data availability*).

GloFAS is managed, technically implemented and developed by the European Commission's Joint Research Centre, with ECMWF operating the forecast chain.

---

## Who runs it
- **Organization:** Copernicus Emergency Management Service (CEMS) — European Commission Joint Research Centre (JRC), implemented by ECMWF
- **Country / region:** International (European Union programme)

---

## What area it covers
- **Coverage:** Global except Antarctica
- **Domain details:** 90°N–60°S, 180°W–180°E, regular latitude–longitude grid on EPSG:4326
- **Grid dimensions (verified):** 7200 × 3000 at 0.05° (21,600,000 points), cell centres 89.975°N to 59.975°S and 179.975°W to 179.975°E. Unchanged at v5.0, confirmed by decoding a full-grid v5.0 GRIB2 file retrieved from EWDS on 10 December 2026. See the verification note at the end of *Data availability*.

---

## Basic details
- **Model type:** Deterministic + ensemble hydrological model (51-member IFS ENS-forced ensemble, plus one AIFS Single-forced deterministic run)
- **Core hydrological model:** OS LISFLOOD v5.0.0 (open source; JRC) from GloFAS v5.0
- **Routing scheme:** LISFLOOD channel routing (TBD — the specific kinematic/dynamic formulation and reservoir handling are not stated on the public version pages)
- **Forecast length:** 360 h (15 days), 15 lead-time steps at 24-hour intervals, for both forcings and both system versions. Verified against the EWDS request constraints on 10 December 2026.
- **Update frequency / cycles:** 1× daily, 00 UTC
- **Temporal output resolution:** 24 h (discharge and runoff are 24-hour means or accumulations; soil wetness and snow are instantaneous)
- **Operational system version:** **GloFAS v5.0**, operational from the **9 December 2026 00 UTC** run, per ECMWF's latest-release page. The EWDS datasets switched over on 10 December. v4.0 (the v4.x chain, last minor v4.5) is retained as a legacy version — see *Notes*.

---

## Grid and river network
- **Land surface grid:** 0.05° (~5 km at the equator), EPSG:4326. Raised from 0.1° at v4.0 (26 July 2023) and unchanged at v5.0.
- **Routing geometry:** Gridded routing on the same 0.05° grid. GloFAS publishes discharge per grid cell, not per vector reach. Unlike some hydrological systems in this category, there is no reach-indexed channel product.
- **Hydrography / DEM source:** 0.05° input map set from v4.0, with "major revisions" to some maps at v5.0 (e.g. soil hydraulic properties). TBD — the underlying hydrography product is not named on the version pages.
- **Calibration:** **5,378** in-situ gauging stations at v5.0 (up from 1995 at v4.0), with parameter regionalisation for catchments without discharge observations
- **Reservoir and lake representation:** Yes. v5.0 revised the lake and reservoir input datasets. How reservoir operations are simulated is TBD — not documented on the public version pages.

---

## Meteorological forcing
The request form exposes the forcing as a required key, `forcing`, with values `ecmwf_ifs` and `ecmwf_aifs`.

- **IFS forcing (`ecmwf_ifs`):** ECMWF IFS ENS, 51 members at ~9 km, for lead days 1–15. This dataset now stops at day 15, so the day-15 splice onto the ~36 km extended-range ensemble is no longer part of it. That splice now lives in [GloFAS Sub-seasonal](./cems-glofas-subseasonal.md).
- **AIFS forcing (`ecmwf_aifs`):** meteorology from **AIFS Single**, ECMWF's deterministic machine-learning forecast, to 15 days. The run was introduced at v4.4 (10 September 2025) but was not downloadable until v5.0. On EWDS it is offered **for v5.0 only**, from the 2026-12-09 run onward (constraints checked 10 December 2026). It **supplements rather than replaces** the IFS ENS-forced ensemble. See *Notes* on [`AI_MODELS.md`](../../../../AI_MODELS.md).
- **Bias correction / downscaling:** TBD

---

## Initialization and antecedent state
- **Initial state source:** continuous LISFLOOD run. The "fillup" component of model initialisation uses the IFS control member (IFS CF) rather than the perturbed ensemble, since the control starts from the unperturbed analysis (documented for v4; TBD whether unchanged at v5.0).
- **Assimilates discharge observations:** TBD. GloFAS is calibrated against gauges, but the public pages do not say whether real-time gauge data is assimilated into the operational initial state.
- **No-DA variant published?** No

---

## Ensemble configuration
- **Ensemble size:** 51 (1 control + 50 perturbed) for the IFS forcing; the AIFS forcing is a single deterministic member
- **Source of perturbations:** inherited entirely from IFS ENS. The hydrological model itself is not perturbed.
- **Member packaging (verified):** `product_type` takes three values:
  - `control_forecast` — GRIB2 `dataType=cf`, `number=0`;
  - `ensemble_perturbed_forecasts` — `dataType=pf`, `number` 1–50, `totalNumber=51` on both;
  - `aifs_single_forecast` — `dataType=fc`, stream `oper`, no ensemble number. It is valid only with `forcing=ecmwf_aifs`.
- **Derived products distributed:** none as raw data through EWDS. Return-period exceedance probabilities and flood signals exist as GloFAS-IS viewer products, not as downloadable grids — out of scope.

---

## What it provides
- **Average river discharge in the last 24 hours** (m³ s⁻¹, surface level). This was "River discharge in the last 24 hours" before v5.0. The request name is now `average_river_discharge_in_the_last_24_hours`.
- **Soil wetness index (root zone)** (sub-surface)
- **Snow depth water equivalent** (surface)
- **Runoff water equivalent (surface plus subsurface)** (sub-surface)

The form also has a required **`timespan`** key. It is not a choice of processing: it has to match the variable. Discharge and runoff are valid only with `time_mean`, while soil wetness and snow depth are valid only with `instantaneous`. A request mixing them must list both values.

Three time-invariant static fields are now requestable from this dataset's own form, one set per system version. Upstream area and elevation are required to interpret the discharge field.
- **Upstream area** (`upstream_area_v5_0` / `_v4_0`) — total contributing catchment area per river pixel
- **Elevation** (`elevation_v5_0` / `_v4_0`)
- **Local drain direction** (`local_drain_direction_v5_0` / `_v4_0`) — **new at v5.0 on EWDS**. It is the LISFLOOD/PCRaster flow-direction map.

Static data is version-specific. Match the static file version to the version of the forecast being used, since the upstream area map is tied to the hydrological model configuration.

---

## Data availability
- **Is the data free?** Yes, with free self-registration on the CEMS Early Warning Data Store
- **License:** **CEMS-FLOODS datasets licence.** Grants free access for reproduction, distribution, communication to the public, and adaptation or modification. Attribution required: *"Generated using Copernicus Emergency Management Service information [Year]"*, or *"Contains modified Copernicus Emergency Management Service information [Year]"* for adapted data. No share-alike or non-commercial restriction. Not an SPDX-identified licence — the EWDS catalogue API reports `license: other`, which is why it needs stating in full here. At v5.0 the catalogue's licence link moved to a new PDF copy of the terms. Its access, attribution and restricted-data wording matches the earlier text.
  - **Note — restricted-data clause.** The licence reserves that some CEMS EFAS and GloFAS data is restricted under Article 12 of Commission Delegated Regulation (EU) No 1159/2013, with access granted only to specific registered users. This clause is what underpins the EFAS partner restriction. It does **not** bite on this dataset, which is open and current.
- **Is the data downloadable?** Yes
- **Output geometry:** Gridded fields only
- **Real-time availability:** **Current, no embargo.** `cads:update_frequency` is `Daily`. On release day the catalogue's temporal extent ended at the 2026-12-09 run. At about 23:00 UTC on 10 December, the same day's run was retrievable from [GloFAS Sub-seasonal](./cems-glofas-subseasonal.md) but not yet from this dataset. That is a single release-day observation; publication time for this dataset is still unmeasured.
- **Data formats:** GRIB2 (form value now **`grib`**, was `grib2` before v5.0), and NetCDF-4 flagged **experimental**. The static fields arrive as zipped **NetCDF-4 regardless of the format requested** — see *Notes*.
- **Official download location:**
  https://ewds.climate.copernicus.eu/datasets/cems-glofas-forecast
- **DOI:** https://doi.org/10.24381/cds.ff1aef77
- **Archive extent:** **2023-07-26 to present** — the start of v4.0. Before v5.0 the archive began 2019-11-05.
- **System versions retrievable:** `version_5_0` (operational, from the 2026-12-09 run) and `version_4_0` (legacy, 2023-07-26 to 2026-12-08). The earlier `operational`, `version_2_1` and `version_3_1` values, and every pre-v4.0 forecast, **were removed from the form at v5.0**. No notice says whether they will return.
- **Access route notes:** retrieval is by API request against the EWDS processes endpoint with an account key, or through the web form. There is no anonymous directory tree. **Requests written for the pre-v5.0 form no longer work.** A request with the old keys (`system_version=operational`, `river_discharge_in_the_last_24_hours`, `grib2`) is accepted, then fails with `MultiAdaptorNoDataError` (tested 10 December 2026).

> **Verification status.** Re-verified live on 2026-12-10, the day of the EWDS switchover, against the EWDS catalogue, request form, constraints, dataset messages and licence link. Also verified by decoding GRIB2 retrieved directly from EWDS with an account key: the 2026-12-09 00 UTC v5.0 run (control discharge on the full grid; all four variables for the 50 perturbed members and the AIFS run over a 10° × 5° subset at 24 h and 360 h) and the 2026-12-08 v4.0 control. Confirmed:
> - **Grid:** `regular_ll`, **7200 × 3000** (21,600,000 points) at **0.05°**, cell centres from 89.975°N to 59.975°S and 179.975°W to 179.975°E. The GRIB key `longitudeOfFirstGridPointInDegrees` is still **180.025**, i.e. the grid is encoded as starting just past the dateline. Readers that take that key literally will shift the field by 360°.
> - **Masking:** 6,221,926 points (28.8%) carry discharge on the full v5.0 grid and 71.2% are missing — the same proportion as v4. Discharge is given on all land cells in the domain, not only river pixels.
> - **Encoding changed at v5.0 — and the v4.0 archive was re-encoded to match.** See *Notes*. Both versions now carry class `gf`, stream `enfo` (`oper` for the AIFS run), and discharge as `avg_dis`. In MARS terms, `model=lisflood` and `forcing=ecmf-ifs` / `ecmf-aifs`. 24-bit simple packing with a bitmap, unchanged.
> - **Identical to the sub-seasonal run for days 1–15.** The 2026-12-09 perturbed-member discharge from this dataset and from `cems-glofas-subseasonal` is bit-for-bit identical at 24 h and 360 h, for every member compared (1, 10, 25, 50).
> - **Lead times and members:** 15 steps at 24 h to 360 h; control `number=0`, perturbed 1–50, `totalNumber=51`; AIFS run single, no number.
>
> **Third-party copy.** NOAA's STOFS-3D-Pacific stages daily GloFAS control-member discharge retrievals in a public bucket, `s3://noaa-nos-stofs3d-pds/STOFS-3D-Pac/_data/GloFAS/GLOFAS-global-30day_YYYYMMDD.nc` (about 200 MB per day, from 2026-06-22). They are NetCDF-4 conversions (cfgrib 0.9.15.1 / ecCodes 2.48.2) of the **pre-v5.0 30-day product**, which no longer exists on EWDS. The latest file when checked (23:17 UTC on 10 December 2026, just after the feed's usual daily upload time of about 23:16 UTC) was the 2026-12-08 run, the last v4 run. Whether NOAA's feed continues, and from which dataset, is TBD. The files carry no CEMS attribution statement.

---

## Notes

- **v5.0 cut this dataset to 15 days and moved the extended range into a new dataset.** Before 10 December 2026 the EWDS dataset was the 30-day configuration: IFS ENS for days 1–15, spliced onto **one-day-old** extended-range meteorology for days 16–30. ECMWF had kept it on EWDS as a "continued access" product after the web portal moved to a 46-day sub-seasonal configuration at v4.3 (4 June 2025). At v5.0 the 30-day product was withdrawn outright, for v4.0 as well: the legacy `version_4_0` series is 15 days too. The extended range is now [GloFAS Sub-seasonal](./cems-glofas-subseasonal.md) (`cems-glofas-subseasonal`, 46 days, v5.0 only). Neither EWDS dataset offers a 30-day product any more. Anyone who depended on days 16–30 must switch datasets.

- **v4.0 keeps running for 10 months, but the post-cutover runs are not on EWDS yet.** A dataset message of 10 December 2026 says GloFAS v4.0 "keeps being produced for 10 months after the release of GloFAS v5.0". It also says v4.0 forecasts after 8 December "are not yet available through EWDS" and will be added once archived. So for now, `version_4_0` ends at the 2026-12-08 run and `version_5_0` starts at 2026-12-09, with no overlapping day to compare.

- **GRIB encoding changed at v5.0, including for the v4.0 archive.** Pipelines keyed on the old GRIB identifiers will break:
  - class is now **`gf`**, was `ce`;
  - stream is **`enfo`**, was `wfas`;
  - discharge is **`avg_dis`** (paramId **235270**, "Time-mean discharge from rivers or streams", product definition template 73), was `dis24` (paramId 240024).

  `rowe` (231002), `swir` (231026) and `sd` (228141) are unchanged. The v4.0 legacy archive was migrated to the new encoding too, so the GRIB alone no longer distinguishes the versions by class, stream or parameter.
  - **Telling v4.0 and v5.0 apart in the GRIB:** `generatingProcessIdentifier` is **41** for v4.0 and **42** for v5.0. That is the only version marker found in the decoded headers.
  - **New MARS keys:** `model=lisflood`, `forcing=ecmf-ifs`/`ecmf-aifs` and `timespan=24h` now appear in the MARS namespace. The data store spells the forcing `ecmf-` in the GRIB but `ecmwf_` in the request form.

- **The EWDS catalogue bounding box has been corrected.** Before v5.0 the STAC record reported an implausible `[0.0, -70.0, 360.0, 70.0]`. From 10 December 2026 it reports `[-180, -60, 180, 90]`, which matches the documented domain.

- **Static fields ignore the format choice.** A request for the v5.0 upstream area, elevation and local drain direction with `data_format=grib` returned a zip of three NetCDF-4 files (`uparea_5.0…nc`, `dem_5.0…nc`, `ldd_5.0…nc`). Each holds a single unlabelled variable `Band1` on `lat`/`lon`, with no units attribute. Units have to be taken from the documentation (upstream area in m², elevation in m).

- **Release-day sanity check.** At 22:16 UTC on 10 December 2026, the EWDS catalogue's own automated `cads:sanity_check` reported this dataset (and [GloFAS Seasonal](./cems-glofas-seasonal.md)) as `down`, while retrievals made around the same time succeeded. The sub-seasonal dataset reported `available`.

- **Documentation error — resolution.** The CEMS Model Output page's prose for the seasonal product states LISFLOOD is forced "at a 0.1° (~11 km at the equator) resolution", while the technical table immediately below it states 0.05°. The 0.1° figure is stale text predating v4.0. The same page's GloFAS Forecast section is correct at 0.05°.

- **Documentation conflict — v5.0 climatology.** Both the pre-operational and the latest-release pages give the new return-period thresholds a 1979–2025 climatology in their summaries and 1980-01-01 to 2025-12-31 in their technical tables. Neither explains the difference.

- **Discharge accumulation semantics.** The variable is *average river discharge in the last 24 hours* — a daily mean over the preceding 24-hour window, not an instantaneous value at the timestamp. The v5.0 rename makes this explicit, and the GRIB `stepType` is `avg`. A file at lead time 24 h covers the first forecast day, not a snapshot at hour 24.

- **Relationship to other CEMS-Flood datasets.** These EWDS datasets are historical-only and out of scope as standalone entries:
  - `cems-glofas-historical` — ERA5-forced reanalysis, used to derive the climatology; offers `version_5_0`;
  - `cems-glofas-reforecast` — 11-member reforecasts to 46 days on 8 reference days per month. v5.0 adds a reference date and a hindcast date, with hindcasts for 2004–2025, and a 10 December notice says some v4.0 reference dates from 29 August 2025 to 5 December 2026 are still being migrated;
  - `cems-glofas-seasonal-reforecast` — deprecated on 10 December 2026, with its data merged into [GloFAS Seasonal](./cems-glofas-seasonal.md).

  The sub-seasonal sibling is [GloFAS Sub-seasonal](./cems-glofas-subseasonal.md) and the seasonal sibling is [GloFAS Seasonal](./cems-glofas-seasonal.md). The European counterpart at higher resolution is [EFAS Seasonal](../../regional/eu/efas-seasonal.md). The EFAS medium-range forecast is **not** catalogued, because its public feed is embargoed by 30 days with real-time access restricted to EFAS partners.

- **AI relationship.** Since v5.0 the AIFS Single-forced run is an openly downloadable product type of this dataset, `aifs_single_forecast`. It is a deterministic, downstream AI-influenced hydrological product, in the same way GIOPS is a downstream AI-influenced ocean product via the GEML-nudged GDPS atmosphere. Whether and how [`AI_MODELS.md`](../../../../AI_MODELS.md) should index it is **flagged for decision rather than resolved here**.

- **Downstream use in an operational forecast system.** NOAA's [STOFS-3D-Pacific](../../../storm_surge_models/regional/usa/stofs-3d-pacific.md) (operational since 17 August 2026) uses GloFAS discharge as river forcing alongside the U.S. National Water Model and stream gauges. Its daily GloFAS retrievals are mirrored publicly in NOAA's bucket (see the verification note under *Data availability*). That mirror is an internal staging copy of the control member's discharge only, not a distribution channel for this dataset. The EWDS remains the source of record, and the CEMS-FLOODS licence and attribution terms apply to any use of those files.

- **Not a flood warning.** The licence states plainly that GloFAS data does not constitute a flood warning, which only national and regional institutions are authorised to issue within their areas of responsibility.

---

## Recent version history
- **v5.0 — 9 December 2026 00 UTC (major); EWDS switchover 10 December 2026:**
  - **Model:** OS LISFLOOD v5.0.0; revised 0.05° input maps and lake and reservoir inputs; recalibration at 5,378 stations; return-period thresholds on a 1979/1980–2025 climatology with trend adjustment; 18,414 reporting points, down to 150 km² upstream area.
  - **EWDS:** dataset cut to 15 days, and the 30-day product withdrawn (extended range moved to the new `cems-glofas-subseasonal`); new `forcing` key and `aifs_single_forecast` product type; required `timespan` key; discharge renamed "Average river discharge in the last 24 hours"; local drain direction added; GRIB re-encoded (class `gf`, `avg_dis`); archive trimmed to the v4.0 era (from 2023-07-26), with v4.0 kept as legacy.
  - Pre-operational on the Stage Platform from 12 November 2026.
- **v4.5 — 16 April 2026:** map viewer and website redesign; 14 reporting points added (Pakistan, Madagascar). No impact on model results.
- **v4.4 — 10 September 2025:** AIFS Single introduced as meteorological forcing to 15-day lead time (not downloadable until v5.0).
- **v4.3 — 4 June 2025:** operational forecast configuration moved to 46-day sub-seasonal; medium-range web products reduced to 15 days; 30-day forecasts retained on EWDS until v5.0.
- **v4.2 — 12 November 2024**
- **v4.1 — 28 February 2024**
- **v4.0 — 26 July 2023 (major):** resolution raised from 0.1° to 0.05°; new input map set; LISFLOOD improvements; recalibration at 1995 gauges; new return-period thresholds on a 1979–2022 climatology; flood hazard maps to ~90 m.
- **v3.5 — 28 June 2023**; earlier versions from 2018. Full chronology: https://confluence.ecmwf.int/display/CEMS/GloFAS+versioning+system

---

## Official documentation
- Dataset page: https://ewds.climate.copernicus.eu/datasets/cems-glofas-forecast
- GloFAS wiki: https://confluence.ecmwf.int/display/CEMS/Global+Flood+Awareness+System
- Model output specifications: https://confluence.ecmwf.int/display/CEMS/Model+Output
- Meteorological forcing: https://confluence.ecmwf.int/display/CEMS/GloFAS+meteorological+forecasts
- Versioning system: https://confluence.ecmwf.int/display/CEMS/GloFAS+versioning+system
- Latest operational release (v5.0): https://confluence.ecmwf.int/display/CEMS/Latest+operational+GloFAS+release
- GloFAS v5 release notes (pre-operational page, linked from the EWDS notices): https://confluence.ecmwf.int/spaces/CEMS/pages/554157279/Pre-operational+GloFAS+release+v5
- Auxiliary data guide: https://confluence.ecmwf.int/display/CEMS/Auxiliary+Data
- Known issues: https://confluence.ecmwf.int/display/CEMS/GloFAS+-+Known+Issues
- Web portal: https://www.globalfloods.eu/
- Licence text: https://object-store.os-api.cci2.ecmwf.int/cci2-prod-catalogue/licences/cems-floods/cems-floods_428a6e1019ec50b3dad9c37a90d630fab139059933a939dd5df620bfcb420cc3.pdf

### Key reference
- Alfieri, L. et al. (2013). GloFAS – global ensemble streamflow forecasting and flood early warning. *Hydrology and Earth System Sciences*, 17, 1161–1175.
- Harrigan, S. et al. (2020). GloFAS-ERA5 operational global river discharge reanalysis 1979–present. *Earth System Science Data*, 12, 2043–2060.
