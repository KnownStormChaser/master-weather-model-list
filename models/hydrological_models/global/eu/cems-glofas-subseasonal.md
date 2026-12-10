# GloFAS Sub-seasonal (Global Flood Awareness System — 46-day forecast)

## What this model is
GloFAS Sub-seasonal is the extended-range configuration of the Copernicus Emergency Management Service global river discharge forecast. It runs the LISFLOOD hydrological model on the same 0.05° global grid as [GloFAS Forecast](./cems-glofas-forecast.md), forced with the ECMWF ensemble to **46 days**. It is the configuration behind the GloFAS web portal's forecasts since v4.3 (June 2025), and became downloadable as its own dataset with the GloFAS v5.0 release on 10 December 2026.

It forecasts **discharge**, not water level.

Days 1–15 are the same run as the medium-range [GloFAS Forecast](./cems-glofas-forecast.md) ensemble: the two datasets were bit-for-bit identical where compared (see the verification note under *Data availability*). This dataset simply carries on past day 15. It replaces the 30-day spliced product that the medium-range dataset carried until v5.0.

---

## Who runs it
- **Organization:** Copernicus Emergency Management Service (CEMS) — European Commission Joint Research Centre (JRC), implemented by ECMWF
- **Country / region:** International (European Union programme)

---

## What area it covers
- **Coverage:** Global except Antarctica
- **Domain details:** 90°N–60°S, 180°W–180°E, regular latitude–longitude grid on EPSG:4326 — identical to the medium-range product
- **Grid dimensions:** 7200 × 3000 at 0.05°, the same grid as the medium-range product. Spacing and cell-centre alignment (x.x25 / x.x75°) are confirmed from a decoded EWDS subset (10 December 2026). The full dimensions come from the medium-range product's full-grid decode on the same day.

---

## Basic details
- **Model type:** Ensemble hydrological model (extended range)
- **Core hydrological model:** OS LISFLOOD v5.0.0 (open source; JRC)
- **Routing scheme:** LISFLOOD channel routing (TBD — formulation not stated on the public version pages)
- **Forecast length:** 1104 h (46 days), 46 lead-time steps at 24-hour intervals. Verified against the EWDS request constraints and by decoding the 1104 h step.
- **Update frequency / cycles:** 1× daily, 00 UTC
- **Temporal output resolution:** 24 h
- **Operational system version:** GloFAS v5.0 (operational from the 9 December 2026 00 UTC run). **v5.0 is the only system version offered.** Unlike the medium-range and seasonal datasets, there is no v4.0 legacy series.

---

## Grid and river network
- **Land surface grid:** 0.05° (~5 km at the equator), EPSG:4326
- **Routing geometry:** Gridded routing on the same 0.05° grid; no reach-indexed channel product
- **Calibration:** shared with the operational GloFAS v5.0 chain — 5,378 in-situ gauging stations with parameter regionalisation for ungauged catchments
- **Reservoir and lake representation:** Yes. Lake and reservoir inputs were revised at v5.0; the operation scheme is TBD.

---

## Meteorological forcing
- **Driving atmospheric models:**
  - ECMWF IFS ENS (medium-range ensemble, ~9 km) for days 1–15;
  - the ECMWF extended-range ensemble (~36 km) for days 16–46.

  Per the dataset description, the two are "blended member by member": ENS member *n* is followed by extended-range member *n*.
- **Same-day or one-day-old extended range:** the old 30-day EWDS product used **one-day-old** extended-range meteorology. ECMWF's v4.3 notes described the 46-day web configuration as using same-day extended-range data. This dataset's description does not say which it uses (TBD). On release day the 10 December 00 UTC run was retrievable at about 23:00 UTC the same day.
- **Discontinuity at day 15:** the resolution change from ~9 km to ~36 km at the blend can create local discontinuities, most noticeably in complex orography (documented by ECMWF for the spliced configuration).
- **AI forcing:** none. The AIFS Single-forced run is offered only in the medium-range [GloFAS Forecast](./cems-glofas-forecast.md) dataset, to 15 days.
- **Bias correction / downscaling:** TBD

---

## Initialization and antecedent state
- **Initial state source:** the continuous operational GloFAS run, shared with the medium-range forecast (implied by the identical days 1–15)
- **Assimilates discharge observations:** TBD
- **No-DA variant published?** No

---

## Ensemble configuration
- **Ensemble size:** 51 (1 control + 50 perturbed)
- **Source of perturbations:** inherited entirely from the ECMWF ensembles. The hydrological model is not perturbed.
- **Member packaging (verified):** `product_type` is `control_forecast` (GRIB2 `dataType=cf`, `number=0`) or `ensemble_perturbed_forecasts` (`dataType=pf`, `number` 1–50), with `totalNumber=51` on both — the same convention as the medium-range dataset
- **Derived products distributed:** none as raw data. Weekly discharge anomalies and sub-seasonal flood outlooks on GloFAS-IS are viewer products — out of scope.

---

## What it provides
- **Average river discharge in the last 24 hours** (m³ s⁻¹, surface level)
- **Soil wetness index (root zone)** (sub-surface)
- **Snow depth water equivalent** (surface)
- **Runoff water equivalent (surface plus subsurface)** (sub-surface)

The variable selector takes **one variable per request** (a single-choice widget, unlike the medium-range form). The required `timespan` key must match it: `time_mean` for discharge and runoff, `instantaneous` for soil wetness and snow depth.

Static fields (upstream area, elevation, local drain direction) are not on this dataset's form. The description points to them; the v5.0 set can be retrieved from the [GloFAS Forecast](./cems-glofas-forecast.md) form.

---

## Data availability
- **Is the data free?** Yes, with free self-registration on the CEMS Early Warning Data Store
- **License:** **CEMS-FLOODS datasets licence** — free reproduction, distribution, communication to the public, and adaptation. Attribution required: *"Generated using Copernicus Emergency Management Service information [Year]"*, or *"Contains modified Copernicus Emergency Management Service information [Year]"* for adapted data. No share-alike or non-commercial restriction. The EWDS catalogue API reports `license: other`; the full text is linked below. The Article 12 restricted-data clause does not apply to this dataset.
- **Is the data downloadable?** Yes
- **Output geometry:** Gridded fields only
- **Real-time availability:** **Current, no embargo.** `cads:update_frequency` is `Daily`. On 10 December 2026 the constraints offered the 2026-12-09 and 2026-12-10 runs. The same-day run was retrievable by about 23:00 UTC, ahead of the medium-range dataset. Publication time is otherwise unmeasured.
- **Data formats:** GRIB2 (form value `grib`), and NetCDF-4 flagged **experimental**
- **Official download location:**
  https://ewds.climate.copernicus.eu/datasets/cems-glofas-subseasonal
- **DOI:** https://doi.org/10.24381/ec3214ea
- **Archive extent:** **2026-12-09 to present.** The dataset was published on 10 December 2026 with v5.0 only and no back-archive. The pre-v5.0 46-day forecasts are not offered.
- **Access route notes:** API request against the EWDS processes endpoint with an account key, or the web form. No anonymous directory tree.

> **Verification status.** Verified live on 2026-12-10, its publication day, against the EWDS catalogue, request form, constraints and messages endpoint. Also verified by decoding GRIB2 retrieved directly from EWDS with an account key: discharge for all 51 members of the 2026-12-10 00 UTC run over a 10° × 5° subset at 24, 360, 384 and 1104 h, and for the 2026-12-09 run at 24 h and 360 h. Confirmed:
> - **Grid:** 0.05° `regular_ll`, cell centres on x.x25 / x.x75°; 24-bit simple packing with a bitmap.
> - **Encoding:** centre `ecmf`, class `gf`, **stream `eefo`**, `generatingProcessIdentifier` 42 (v5.0). Discharge is `avg_dis` (paramId 235270, `stepType=avg`, product definition template 73). The MARS keys carry `model=lisflood` and `forcing=ecmf-ifs`.
> - **Members:** control `number=0` (`cf`), perturbed 1–50 (`pf`), `totalNumber=51`.
> - **Shared run:** discharge for perturbed members 1, 10, 25 and 50 of the 2026-12-09 run is **bit-for-bit identical** to the same members in `cems-glofas-forecast` at 24 h and 360 h. Note that the stream differs between the two datasets (`eefo` here, `enfo` there) even though the values are the same.
> - **Land mask** in the subset matches the medium-range product exactly.

---

## Notes

- **This is where the GloFAS extended range went at v5.0.** Until 10 December 2026 the downloadable GloFAS forecast was a 30-day spliced product in `cems-glofas-forecast`, while the portal used a 46-day configuration that was not downloadable. v5.0 did two things on EWDS:
  - it cut `cems-glofas-forecast` to 15 days and withdrew the 30-day product;
  - it published the 46-day configuration as this dataset.

  There is no longer a 30-day product on EWDS. Users who need days 16–30 must take them from here (to 46 days). That also means one variable per request and v5.0 only.

- **Same stream name as ECMWF's extended range.** The GRIB stream `eefo` is the MARS stream of ECMWF's extended-range ensemble forecasts. Here it labels hydrological output from the whole 46-day run, including days 1–15 that are identical to the `enfo`-labelled medium-range product. Do not use the stream alone to infer which meteorological model forced a given lead time.

- **Reforecasts for skill assessment** are in the separate `cems-glofas-reforecast` dataset (11 members, to 46 days, eight reference dates per month, hindcasts 2004–2025 for v5.0). It is historical-only and covered here rather than as a standalone entry. ECMWF's new v5.0 sub-seasonal skill product (weekly mean discharge to six weeks, headline CRPSS threshold 0.3) uses 20 years of IFS ENS reforecasts.

- **Relationship to other CEMS-Flood datasets.** Medium-range sibling (days 1–15, also with an AIFS-forced run): [GloFAS Forecast](./cems-glofas-forecast.md). Seasonal sibling: [GloFAS Seasonal](./cems-glofas-seasonal.md). European counterpart: [EFAS Seasonal](../../regional/eu/efas-seasonal.md) (seasonal only; EFAS has no open sub-seasonal or medium-range product).

- **AI relationship.** None. This dataset is forced only by the physics-based IFS ensembles. If an AIFS ENS-forced extended run is added, update [`AI_MODELS.md`](../../../../AI_MODELS.md).

- **Discharge accumulation semantics.** *Average river discharge in the last 24 hours* is a daily mean over the preceding window, not an instantaneous value at the timestamp.

- **Not a flood warning.** The licence states that CEMS-Flood data does not constitute a flood warning, which only national and regional institutions are authorised to issue.

---

## Recent version history
Shares the GloFAS operational versioning chain — see [GloFAS Forecast](./cems-glofas-forecast.md#recent-version-history) for the full sequence. Points specific to this product:

- **v5.0 — 9 December 2026 00 UTC; dataset published on EWDS 10 December 2026:** first downloadable release of the 46-day configuration, v5.0 only. ECMWF added a sub-seasonal forecast skill product at the same release.
- **v4.3 — 4 June 2025:** the GloFAS operational web forecast moved to the 46-day sub-seasonal configuration (not downloadable at the time).

Full chronology: https://confluence.ecmwf.int/display/CEMS/GloFAS+versioning+system

---

## Official documentation
- Dataset page: https://ewds.climate.copernicus.eu/datasets/cems-glofas-subseasonal
- GloFAS wiki: https://confluence.ecmwf.int/display/CEMS/Global+Flood+Awareness+System
- Meteorological forcing: https://confluence.ecmwf.int/display/CEMS/GloFAS+meteorological+forecasts
- Sub-seasonal and seasonal forecasting: https://confluence.ecmwf.int/display/CEMS/CEMS-Flood+sub-seasonal+and+seasonal+forecasting
- Latest operational release (v5.0): https://confluence.ecmwf.int/display/CEMS/Latest+operational+GloFAS+release
- Versioning system: https://confluence.ecmwf.int/display/CEMS/GloFAS+versioning+system
- Web portal: https://www.globalfloods.eu/
- Licence text: https://object-store.os-api.cci2.ecmwf.int/cci2-prod-catalogue/licences/cems-floods/cems-floods_428a6e1019ec50b3dad9c37a90d630fab139059933a939dd5df620bfcb420cc3.pdf
