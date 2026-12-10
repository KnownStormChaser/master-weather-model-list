# GloFAS Seasonal (Global Flood Awareness System — seasonal forecast)

## What this model is
GloFAS Seasonal is the long-range configuration of the Copernicus Emergency Management Service global river discharge forecast. It runs the same LISFLOOD hydrological model on the same 0.05° global grid as [GloFAS Forecast](./cems-glofas-forecast.md) and [GloFAS Sub-seasonal](./cems-glofas-subseasonal.md), but is forced with ECMWF's SEAS5 seasonal ensemble instead of medium-range meteorology, initialised once a month and extending to 215 days.

It forecasts **discharge**, not water level.

> **This entry is filed under `hydrological_models/` rather than `long_range_models/`**, following the repository's convention that seasonal forecasts of a phenomenon use the phenomenon's template and sit beside their medium-range siblings. It uses `hydrological-model.template.md` with the optional **Long-range configuration** section retained, and points upstream to [SEAS5](../../../long_range_models/global/eu/seas5.md) rather than duplicating that system's coupled configuration. Cross-linked in both directions with [GloFAS Forecast](./cems-glofas-forecast.md).

---

## Who runs it
- **Organization:** Copernicus Emergency Management Service (CEMS) — European Commission Joint Research Centre (JRC), implemented by ECMWF
- **Country / region:** International (European Union programme)

---

## What area it covers
- **Coverage:** Global except Antarctica
- **Domain details:** 90°N–60°S, 180°W–180°E, regular latitude–longitude grid on EPSG:4326 — identical to the medium-range product
- **Grid dimensions:** 7200 × 3000 at 0.05° — the same grid as the medium-range product. Spacing and cell-centre alignment (x.x25 / x.x75°) confirmed from decoded EWDS subsets for v4 (November 2026) and v5.0 (10 December 2026); the full dimensions are taken from the medium-range product's full-grid decode.

---

## Basic details
- **Model type:** Ensemble hydrological model (seasonal range)
- **Core hydrological model:** OS LISFLOOD v5.0.0 (open source; JRC) from GloFAS v5.0
- **Forecast length:** 5160 h (215 days), 215 lead-time steps at 24-hour intervals — verified against the EWDS request constraints and by decoding the 5160 h step (v5.0, 10 December 2026)
- **Update frequency / cycles:** monthly, initialised on the 1st at 00 UTC
- **Publication:** made available on the 10th of each month
- **Temporal output resolution:** 24 h
- **Operational system version:** **GloFAS v5.0**, operational from 9 December 2026; the EWDS dataset switched over on 10 December. `version_4_0` is retained as a legacy version. The older `version_2_2` and `version_3_1` were removed from the form at v5.0. Both v4.0 and v5.0 runs exist for the 1 December 2026 start — see *Notes*.

---

## Grid and river network
- **Land surface grid:** 0.05° (~5 km at the equator). Raised from 0.1° at v4.0.
- **Routing geometry:** Gridded routing on the same 0.05° grid; no reach-indexed channel product
- **Calibration:** shared with the operational GloFAS chain — 5,378 in-situ gauging stations at v5.0 (1995 at v4.0), with parameter regionalisation for ungauged catchments
- **Reservoir and lake representation:** Yes. Lake and reservoir inputs were revised at v5.0; the operation scheme is TBD.

---

## Meteorological forcing
- **Driving atmospheric model:** [SEAS5](../../../long_range_models/global/eu/seas5.md) — ECMWF's seasonal forecasting system, 51 members at ~36 km, initialised monthly from the 1st with 7-month lead time (extended to 13 months once a season)
- **Forcing quantity:** **downscaled runoff forecasts** from SEAS5, rather than downscaled precipitation and temperature. This is a meaningful difference from the medium-range chain and from EFAS Seasonal, and it means part of the land surface response is inherited from the SEAS5 land model rather than computed by LISFLOOD. (TBD — the downscaling method is not described on the public pages.)
- **Bias correction:** TBD

---

## Initialization and antecedent state
- **Initial state source:** the operational GloFAS chain's continuous simulation at the start of the month (TBD — not documented in detail for the seasonal configuration specifically)
- **Assimilates discharge observations:** TBD
- **No-DA variant published?** No

---

## Ensemble configuration
- **Ensemble size:** 51 for real-time forecasts (from 2017); 25 for the 1981–2016 hindcast starts now held in the same dataset
- **Source of perturbations:** inherited entirely from SEAS5. The hydrological model is not perturbed.
- **Member packaging (verified):** unlike the medium-range and sub-seasonal datasets, the request form exposes **no `product_type` selector**. Every request returns all members, numbered from 0. In the GRIB2 all members carry `dataType=fc` and `totalNumber=0`, so the encoding makes no `cf`/`pf` distinction. Unchanged at v5.0: the v5.0 2026-12-01 start returned 51 members (0–50), and the v5.0 2010-12-01 hindcast start returned 25 (0–24). Whether member 0 is the unperturbed control: TBD
- **Derived products distributed:** none as raw data. The monthly discharge anomaly categories shown on GloFAS-IS are viewer products, not downloadable grids — out of scope.

---

## Long-range configuration
- **Driving long-range system:** [SEAS5](../../../long_range_models/global/eu/seas5.md)
- **Initialization cadence:** 1st of each month
- **Hindcast (reforecast) period:** 1981–2016 with 25 members, 2017 onward with 51 members, following SEAS5's own reforecast configuration. The 25-member count is confirmed for a v5.0 hindcast start.
- **Reference climatology period:** v5.0 — 1979–2025 per ECMWF's release summary, but 1980-01-01 to 2025-12-31 in its technical table (unexplained). v4.0 — 1979-01-01 to 2022-12-31.
- **Hindcasts distributed alongside forecasts?** **Yes, from 10 December 2026.** The former `cems-glofas-seasonal-reforecast` dataset is deprecated and its data now sits in this dataset. Hindcast and real-time starts are requested the same way, by `year` and `month` (the old reforecast keys `hyear`/`hmonth` are gone). Per the dataset description, each system version is meant to provide a continuous monthly series from January 1981: real-time forecasts from its operational period, complemented by re-runs. **For v5.0 this is still incomplete** — see *Notes*. The seasonal reforecasts are used to derive a **forecast-range-dependent** climatology, so anomaly products are not computed against a single fixed baseline.
- **Sources of predictability:** TBD — not documented on the public pages. Seasonal hydrological skill often leans more on initial catchment storage than on atmospheric predictability, which the range-dependent climatology design implicitly acknowledges. ECMWF's v5.0 seasonal skill product now scores monthly mean discharge up to seven months ahead (previously weekly, to 16 weeks), with a headline CRPSS threshold of 0.1, marked provisional.

---

## What it provides
- **Average river discharge in the last 24 hours** (m³ s⁻¹, surface level). This was "River discharge in the last 24 hours" before v5.0. The request name is now `average_river_discharge_in_the_last_24_hours`.
- **Soil wetness index (root zone)** (sub-surface)
- **Snow depth water equivalent** (surface)
- **Runoff water equivalent (surface plus subsurface)** (sub-surface)

Since v5.0 the variable selector takes **one variable per request**. The required `timespan` key must match it: `time_mean` for discharge and runoff, `instantaneous` for soil wetness and snow depth.

Time-invariant static files, required for interpretation and version-matched to the forecast:
- **Upstream area** (m² per river pixel)
- **Elevation**
- **Local drain direction** (new at v5.0)

These are not on this dataset's form. The v5.0 and v4.0 sets can be retrieved from the [GloFAS Forecast](./cems-glofas-forecast.md) form, where they come as NetCDF-4.

---

## Data availability
- **Is the data free?** Yes, with free self-registration on the CEMS Early Warning Data Store
- **License:** **CEMS-FLOODS datasets licence** — free reproduction, distribution, communication to the public, and adaptation. Attribution required: *"Generated using Copernicus Emergency Management Service information [Year]"*, or *"Contains modified Copernicus Emergency Management Service information [Year]"* for adapted data. No share-alike or non-commercial restriction. The EWDS catalogue API reports `license: other`; the full text is linked below. At v5.0 the licence link moved to a new PDF copy whose terms match the earlier text.
- **Is the data downloadable?** Yes
- **Output geometry:** Gridded fields only
- **Real-time availability:** **Current, no embargo.** On 10 December 2026 the catalogue's temporal extent ran to 2026-12-01, the latest monthly start, which was retrievable for both v4.0 and v5.0. `cads:update_frequency` is `Monthly`, and publication is documented for the 10th of each month.
- **Data formats:** GRIB2 (form value now **`grib`**, was `grib2` before v5.0), and NetCDF-4 flagged **experimental**
  - **Note — format documentation conflict.** The CEMS Model Output page lists File format as **GRIB2 only** for this dataset, while the live EWDS request form offers NetCDF-4 as well. The form is the operative source; the documentation is stale.
- **Official download location:**
  https://ewds.climate.copernicus.eu/datasets/cems-glofas-seasonal
- **DOI:** https://doi.org/10.24381/cds.00b6c4fb
- **Archive extent:** **1981-01-01 to present** since the reforecast merger on 10 December 2026; before that, 2020-12-01 to present. Coverage differs by version and variable while the archive migration continues — see *Notes*.
- **System versions retrievable:** `version_5_0` (operational) and `version_4_0` (legacy). `version_2_2` and `version_3_1` were removed at v5.0.
- **Access route notes:** API request against the EWDS processes endpoint with an account key, or the web form. No anonymous directory tree. **Requests written for the pre-v5.0 form no longer work**, and requests to `cems-glofas-seasonal-reforecast` are refused outright.

> **Verification status.** Re-verified live on 2026-12-10, the day of the EWDS switchover, against the EWDS catalogue, request form, constraints, dataset messages and licence link. Also verified by decoding GRIB2 retrieved directly from EWDS with an account key: discharge over a 10° × 5° subset for the v5.0 2026-12-01 start at 24 h and 5160 h, the v5.0 2010-12-01 hindcast start at 24 h, and the v4.0 2026-12-01 start at 24 h. Confirmed:
> - **Grid and packing:** 0.05° grid with cell centres on x.x25 / x.x75°; GRIB2, centre `ecmf`, 24-bit simple packing with a bitmap.
> - **New encoding:** **class `gf`, stream `mmsf`**, discharge `avg_dis` (paramId 235270, `stepType=avg`). This was class `ce`, stream `wfse`, `dis24` (240024) before v5.0, and the v4.0 series now carries the new encoding too.
> - **Telling the versions apart:** `generatingProcessIdentifier` is 41 for v4.0 and 42 for v5.0. The v5.0 files also carried `expver=0005` (hindcast and real time alike), against `0001` for v4.0. Both MARS namespaces carry `model=lisflood` and `forcing=ecmf-ifs`, although the forcing here is SEAS5 runoff.
> - **Members:** all `dataType=fc`, `totalNumber=0`: 51 members for the 2026 starts, 25 for the 2010 hindcast.
> - **Land mask** in the subset matches the medium-range product exactly.
>
> The full-grid dimensions were not decoded from this dataset directly. Soil wetness, snow depth and runoff were last decoded for v4 on 2026-11-29 (`swir` 231026, `sd` 228141, `rowe` 231002); the medium-range v5.0 decode shows those three parameters unchanged.

---

## Notes

- **The reforecast merger is still being filled in, especially for v5.0.** A dataset message of 10 December 2026 says the migration of CEMS-Flood data to a new archive structure is ongoing. Data still being archived is added progressively. Two gaps are acknowledged:
  - **v4.0:** soil wetness, snow depth and runoff are missing for some starts between January 1981 and July 2023. River discharge is complete.
  - **v5.0:** all variables are missing for most starts from 1981 to 2005 and for some later starts.

  The live constraints on the same day matched this:
  - v5.0 offered 2000 and 2006–2026 only, with further holes — no February or March starts for 2017–2025, and no November 2016.
  - The v4.0 non-discharge gaps were scattered by year and month.

  Check the constraints before building a v5.0 hindcast climatology.

- **Both versions exist for the 1 December 2026 start.** This start predates the v5.0 operational date (9 December), yet it is retrievable as both `version_4_0` (`expver=0001`) and `version_5_0` (`expver=0005`). The v5.0 run is presumably a re-run of the kind the description promises for back-filling each version's series (TBD). The medium-range dataset notes that v4.0 keeps being produced for 10 months after the v5.0 release, so parallel v4.0 seasonal starts should continue into 2027 (TBD whether they will be published here).

- **GRIB encoding changed at v5.0, including for the v4.0 series.** Class `ce` → `gf`, stream `wfse` → `mmsf`, and discharge `dis24` (240024) → `avg_dis` (235270). Pipelines keyed on the old identifiers will break. `generatingProcessIdentifier` (41 = v4.0, 42 = v5.0) is the version marker. See [GloFAS Forecast](./cems-glofas-forecast.md#notes) for the shared details.

- **Documentation error — forecast length (fixed at v5.0).** Until v5.0 the EWDS description said the forecasts "cover 123 days", which had been out of date since June 2021. The forecasts have run to 215 days since then, as the live constraints showed. The rewritten description of 10 December 2026 now says 215 days.

- **Documentation error — resolution.** The CEMS Model Output page's prose for this product states LISFLOOD is forced "at a 0.1° (~11 km at the equator) resolution", while its own technical table two lines below states 0.05°. The prose is stale text predating v4.0 (July 2023). The correct figure is 0.05°, which the new EWDS description now states too.

- **The EWDS catalogue bounding box has been corrected.** Before v5.0 the STAC record reported `[0.0, -60.0, 360.0, 90.0]`, a 0–360 box against a documented −180/+180 grid. From 10 December 2026 it reports `[-180, -60, 180, 90]`.

- **Release-day sanity check.** At 22:15 UTC on 10 December 2026 the catalogue's automated `cads:sanity_check` reported this dataset as `down`, while retrievals made around the same time succeeded.

- **Forced with runoff, not with weather.** Worth restating because it is unusual: GloFAS Seasonal takes **downscaled runoff** from SEAS5, whereas the medium-range chain takes meteorological fields. The land surface partitioning is therefore partly SEAS5's rather than LISFLOOD's, which matters for anyone comparing the seasonal and medium-range products as though they were the same model at different ranges. The rewritten EWDS description says only that LISFLOOD is forced with the 51-member seasonal "meteorological forecasts". This entry keeps the runoff design from the CEMS forcing documentation, pending any change there (TBD whether v5.0 altered it). The GRIB `forcing=ecmf-ifs` key is generic and does not settle it.

- **Discharge accumulation semantics.** *Average river discharge in the last 24 hours* is a daily mean over the preceding window, not an instantaneous value at the timestamp.

- **No control/perturbed split.** Unlike the medium-range and sub-seasonal datasets, this one has no `product_type` selector in the request form, and the GRIB2 does not distinguish members either (all `dataType=fc`, numbered from 0). If the control member is needed separately, it must be taken as member 0 after retrieval — TBD whether that is guaranteed.

- **Relationship to other CEMS-Flood datasets.** Medium-range sibling: [GloFAS Forecast](./cems-glofas-forecast.md). Sub-seasonal sibling (46 days, new at v5.0): [GloFAS Sub-seasonal](./cems-glofas-subseasonal.md). European counterpart at 1 arcminute: [EFAS Seasonal](../../regional/eu/efas-seasonal.md). The ERA5-forced historical simulation (`cems-glofas-historical`, offering `version_5_0`) is historical-only and out of scope as a standalone entry. The former seasonal reforecast dataset is now part of this one.

- **AI relationship.** The AIFS Single forcing applies only to the medium-range chain, out to 15 days. This seasonal product is forced by SEAS5 and is **not** AI-influenced on current evidence. If that changes, update [`AI_MODELS.md`](../../../../AI_MODELS.md).

- **Not a flood warning.** The licence states that CEMS-Flood data does not constitute a flood warning, which only national and regional institutions are authorised to issue.

---

## Recent version history
Shares the GloFAS operational versioning chain — see [GloFAS Forecast](./cems-glofas-forecast.md#recent-version-history) for the full sequence. Points specific to the seasonal product:

- **v5.0 — 9 December 2026; EWDS switchover 10 December 2026:**
  - **Data store:** seasonal reforecast merged in (archive from 1981, v4.0 and v5.0, still being filled); discharge renamed "Average river discharge in the last 24 hours"; required `timespan` key; one variable per request; GRIB re-encoded (class `gf`, stream `mmsf`, `avg_dis`); `version_2_2`/`version_3_1` removed.
  - **Skill:** the seasonal skill product moved to monthly mean discharge up to seven months ahead.

- **v4.3 — 4 June 2025:** CEMS-Flood long-range product design harmonised across EFAS and GloFAS (EFAS from v5.4, 12 March).
- **v4.0 — 26 July 2023 (major):** seasonal forecasts updated to the newly calibrated higher-resolution hydrological model; resolution 0.1° → 0.05°.
- **June 2021:** forecast length extended from 123 to 215 days.

Full chronology: https://confluence.ecmwf.int/display/CEMS/GloFAS+versioning+system

---

## Official documentation
- Dataset page: https://ewds.climate.copernicus.eu/datasets/cems-glofas-seasonal
- GloFAS wiki: https://confluence.ecmwf.int/display/CEMS/Global+Flood+Awareness+System
- Model output specifications: https://confluence.ecmwf.int/display/CEMS/Model+Output
- Meteorological forcing: https://confluence.ecmwf.int/display/CEMS/GloFAS+meteorological+forecasts
- Sub-seasonal and seasonal forecasting: https://confluence.ecmwf.int/display/CEMS/CEMS-Flood+sub-seasonal+and+seasonal+forecasting
- Seasonal forecast skill: https://confluence.ecmwf.int/display/CEMS/GloFAS+seasonal+forecast+skill
- Versioning system: https://confluence.ecmwf.int/display/CEMS/GloFAS+versioning+system
- Latest operational release (v5.0): https://confluence.ecmwf.int/display/CEMS/Latest+operational+GloFAS+release
- GloFAS v5 release notes (pre-operational page, linked from the EWDS notices): https://confluence.ecmwf.int/spaces/CEMS/pages/554157279/Pre-operational+GloFAS+release+v5
- Auxiliary data guide: https://confluence.ecmwf.int/display/CEMS/Auxiliary+Data
- Web portal: https://www.globalfloods.eu/
- Licence text: https://object-store.os-api.cci2.ecmwf.int/cci2-prod-catalogue/licences/cems-floods/cems-floods_428a6e1019ec50b3dad9c37a90d630fab139059933a939dd5df620bfcb420cc3.pdf
