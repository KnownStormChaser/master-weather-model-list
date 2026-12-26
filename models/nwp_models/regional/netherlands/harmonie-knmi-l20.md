# HARMONIE-AROME North Sea Forcing / DINI native grid (KNMI – Cy43 L20)

## What this model is
This is a **deterministic** distribution of the UWC-West HARMONIE-AROME Cy43 DINI run, produced specifically to **force storm-surge and wave models** over the North Sea. Unlike every other KNMI HARMONIE product — which are bi-linearly regridded to lat-lon — this dataset (`harmonie_arome_cy43_l20`) is delivered on the **native Lambert conformal model grid**, carrying the air–sea exchange fields (surface pressure, wind, fluxes, precipitation, radiation) that ocean and coastal models need as atmospheric boundary conditions.

It is the only KNMI HARMONIE product on the raw model grid, and — while it is an atmospheric NWP dataset, not a wave or surge model itself — it is the atmospheric *forcing* input those Dutch marine models are driven by.

---

## Who runs it
- **Operating partnership:** United Weather Centres-West (UWC-West) — KNMI, Icelandic Met Office, DMI (Denmark), Met Éireann (Ireland)
- **Public distributor (this dataset):** KNMI
- **Country / region:** Netherlands (distribution); multi-national (operations)

---

## What area it covers
- **Coverage:** The full DINI (Denmark–Iceland–Netherlands–Ireland) domain; intended for use over the North Sea and the large Dutch lakes (IJsselmeer/Markermeer)
- **Actual grid extent (computed from the GRIB grid, December 2026):** about **37.7–70.0°N, 43.3°W–40.2°E**, i.e. the whole DINI domain. KNMI's dataset page gives a bounding box of 38.75–62.6°N, 25°W–16°E, but that is the box of the cropped P3/P5 grid, not of this dataset.
- **Grid (verified from GRIB):** **native Lambert conformal**, **1909 × 1609** points at 2 km, first grid point at (−25.447°, 39.639°), with LaD/Latin 55.5°N and LoV 8°W. This is the raw ~2 km model grid — *not* the rotated/regular lat-lon grids used by the P-series. It uses the same projection as DMI's [DINI distribution](../denmark/harmonie-dmi.md), but DMI's grid is slightly smaller (1906 × 1606, first point 39.671°N, 25.422°W).

---

## Basic details
- **Model type:** Regional deterministic NWP (surface/forcing distribution)
- **Model system / core:** HARMONIE-AROME (Cycle 43), UWC-West configuration
- **Dynamical formulation:** Non-hydrostatic
- **Convection-allowing:** Yes (native ~2 km)
- **Horizontal resolution / grid:** ~2 km on the **native Lambert conformal** grid (1909 × 1609) — no interpolation applied (contrast the P-series, which are bi-linearly regridded)
- **Vertical structure:** Surface and near-surface forcing fields (see *What it provides*); not a full-column product
- **Forecast length:** 0–60 h (verified: 61 hourly control steps per run)
- **Ensemble:** No — **deterministic control only** (verified: every member tagged `CONTROL`)
- **Update frequency / cycles:** Hourly
- **Temporal output resolution:** 1 hour

---

## What it provides
Surface and air–sea **forcing fields** for driving storm-surge and wave models (per the dataset abstract):
- Mean sea-level pressure
- 2 m temperature and dew point
- 10 m wind
- Total precipitation
- Total cloud cover
- Land/sea mask
- Long-wave and short-wave radiation
- Momentum flux from sea and lakes

These are exactly the atmospheric boundary conditions a coastal hydrodynamic or spectral wave model requires.

Each forecast step holds **16 GRIB1 messages** (decoded 14 December 2026, KNMI local table, so most show as `unknown` in stock ecCodes): `indicatorOfParameter` 1 (MSL pressure), 11 and 17 at 2 m (temperature, dew point), 33/34 at 10 m (wind), 61 (total precipitation, accumulated), 71 (total cloud cover), 81 (land/sea mask), 115 and 117 (long- and short-wave radiation, accumulated), and 124/125 (momentum flux u/v) at three "levels": 0, 760 and 770. The 760 and 770 levels are KNMI-local codes, presumably the sea and lake tiles behind "momentum flux from sea and lakes"; KNMI doesn't document them (TBD).

---

## Data availability
- **Is the data free?** Yes
- **License:** Creative Commons Attribution 4.0 (CC BY 4.0); attribution to KNMI required
- **Is the data downloadable?** Yes
- **Data formats:** GRIB edition 1, delivered as one `.tar` archive per run (~6.1 GB), containing 61 hourly control GRIB files (~100 MB each) named `fc{YYYYMMDDHH}+{HHH}CONTROL_GB_UWCW01_L20`.
- **Data retention:** KNMI states that only the last **72 hours** are retained. In practice slightly more is listed: on 14 December 2026 the API held 94 runs (about 3.9 days). Don't rely on more than 72 hours. For historical archives, contact `licentiebureau@knmi.nl`.
- **Official download location:**
  https://dataplatform.knmi.nl/dataset/harmonie-arome-cy43-l20-1-0
  - API dataset `harmonie_arome_cy43_l20`, version `1.0`, via the KNMI Open Data API (key in `Authorization` header; access identical to the other KNMI HARMONIE datasets).

---

## Upcoming changes: Cy46 on 16 March 2027
UWC-West is moving HARMONIE-AROME from Cycle 43 to Cycle 46. KNMI has set the switch for **16 March 2027** and continues the Cy43 data in parallel until **16 April 2027** (notice of 17 December 2026). The notice names P1–P5 but not L20, so it is assumed, not confirmed, that L20 follows the same dates. See the [status tracker](../../../../STATUS.md) for the full item.

A test stream is live as [`harmonie_arome_cy46_l20`](https://dataplatform.knmi.nl/dataset/harmonie-arome-cy46-l20-1-0) ("[TEST PHASE DATA] HARMONIE-AROME/DINI Cy46 data for North Sea applications", published 10 November 2026, data from 9 November), with the same licence, API access and stated 72-hour retention. Compared with this dataset (checked 2026-12-14, 12 UTC run):

- **Unchanged:** the 1909 × 1609 native Lambert grid and projection, hourly runs, 0–60 h at 1-hour steps, and one tar per run. The tar is `HA46_L20_YYYYMMDDHH.tar`, smaller at about 4.5 GB.
- **Mixed GRIB editions — unlike the P-series, L20 does not move fully to GRIB2.** Each step comes as **two files**: `fc{YYYYMMDDHH}+{HHH}h{MM}mCONTROL_G2_UWCW02_L20` (GRIB2, tables v35, 10 fields with standard ecCodes names: `msl`, `2t`, `2d`, `10u`, `10v`, `tp`, `tcc`, `lsm`, `strd`, `ssrd`) and `…CONTROL_GB_UWCW02_L20` (GRIB1, the momentum fluxes `uflx`/`vflx`). The product code changes from `UWCW01` to `UWCW02`, and the step is written as hours and minutes (`+001h00m`).
- **Momentum fluxes at one level only.** The GRIB1 file carries 124/125 at level 0 only; the Cy43 levels 760 and 770 are gone, so each step drops from 16 to 12 fields. KNMI hasn't documented whether separate sea and lake fluxes are still provided.
- **The GRIB2 messages are encoded as an ensemble control forecast** (product definition template 1), and `generatingProcessIdentifier` is 46 in both files.

---

## Notes
- **Native grid is the distinguishing feature.** Every other KNMI HARMONIE product (P1, P3/P5, BES, P2/P4 EPS) is bi-linearly regridded to a lat-lon grid; L20 alone among KNMI's products ships the raw Lambert conformal model grid (DMI's [DINI distribution](../denmark/harmonie-dmi.md) is also native, but with a different parameter set and three fewer grid points each way), making it the choice for users who want native-resolution fields or who are coupling to ocean/coastal models expecting the model's own grid.
- **Forcing dataset, not a marine model.** KNMI does not distribute an open operational wave or storm-surge *model* (Dutch operational surge/wave modelling is run by Rijkswaterstaat/Deltares). L20 is the atmospheric forcing those models consume — worth cross-referencing from any wave/surge context in the catalog.
- **Same run as the P-series.** L20 is the deterministic DINI run also distributed (regridded, with different variable/level sets) as the [P3/P5 European datasets](./harmonie-knmi.md); it differs in grid (native Lambert) and variable focus (air–sea forcing).
- **Product code.** "L20"/"UWCW01" are KNMI's internal product identifiers; the metadata does not define what "L20" denotes.

---

## Official documentation
- KNMI Data Platform — dataset page: https://dataplatform.knmi.nl/dataset/harmonie-arome-cy43-l20-1-0
- KNMI Open Data API documentation: https://developer.dataplatform.knmi.nl/open-data-api
- KNMI HARMONIE overview and parameter tables: https://english.knmidata.nl/open-data/harmonie
- Cy46 L20 test dataset: https://dataplatform.knmi.nl/dataset/harmonie-arome-cy46-l20-1-0
- KNMI news, Transition to Harmonie 46 in March 2027 (17 December 2026): https://english.knmidata.nl/latest/news/2026/12/17/transition-to-harmonie-46-in-march-2027
