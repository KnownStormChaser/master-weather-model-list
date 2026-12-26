# HARMONIE-AROME EPS Netherlands (KNMI – Cy43 P2a)

## What this model is
HARMONIE-AROME EPS Netherlands is the **convection-permitting regional ensemble prediction system (EPS)** run by the **United Weather Centres-West (UWC-West)** partnership and distributed publicly by KNMI. It is the probabilistic counterpart to the deterministic [HARMONIE-AROME Netherlands (P1)](../../../nwp_models/regional/netherlands/harmonie-arome-netherlands.md) forecast, sharing the same Cy43 model, Dutch domain, and 390 × 390 grid, but providing an ensemble of forecasts to quantify short-range forecast uncertainty over the Netherlands.

**Important — this is a time-lagged ensemble.** Each hourly file contains only the control member plus **5 perturbed members**; the perturbed member numbers **rotate with the run hour**, so the complete 30-member ensemble must be assembled from **six consecutive hourly cycles**. See *Perturbations and design*.

---

## Who runs it
- **Organization:** KNMI (Royal Netherlands Meteorological Institute), as part of the United Weather Centres-West (UWC-West) partnership with the Icelandic Met Office, DMI (Denmark), and Met Éireann (Ireland)
- **Country / region:** Netherlands

---

## What area it covers
- **Coverage:** Netherlands, Belgium, and adjacent North Sea waters (the Dutch `ned` / `N20` domain)
- **Domain details:** Grid bounds verified from GRIB — 49.0–56.002°N, 0.0–11.281°E; identical to the deterministic P1 product

---

## Basic details
- **Model type:** Ensemble NWP (regional, limited-area)
- **Model system / core:** HARMONIE-AROME (Cycle 43), UWC-West configuration
- **Dynamical formulation:** Non-hydrostatic
- **Convection-allowing:** Yes (native ~2 km)
- **Ensemble size:** **30 perturbed members + 1 control** (verified). Distributed **time-lagged**: each hourly run contains the control (`000`) plus 5 perturbed members; member IDs rotate over a 6-hour cycle.
- **Horizontal resolution:** ~0.029° longitude × ~0.018° latitude (~2 km) on a **regular** lat-lon grid, bi-linearly interpolated from the native ~2 km Lambert conformal model grid
- **Grid dimensions:** 390 × 390 points (verified)
- **Vertical levels:** 90 model levels (native model configuration); the public EPS files distribute **near-surface fields only** — see *What it provides*
- **Forecast length:** 0–60 h (verified: 61 hourly steps per member)
- **Update frequency / cycles:** Hourly
- **Temporal output resolution:** 1 hour

---

## Data assimilation
- **Data assimilation:** Yes — the UWC-West DINI production is self-cycling and assimilating
- **Method / cadence:** 3D-Var with a three-hour assimilation window and a one-hour cut-off, with an ensemble of data assimilations (EDA) for the members, per UWC-West/DMI documentation. See the [DMI DINI entry](../../../nwp_models/regional/denmark/harmonie-dmi.md#data-assimilation) for the observation list. Not file-verified here.

---

## Initial and boundary conditions (for limited-area ensembles)
- **Initial conditions:** UWC-West cycled analysis (per-member perturbed; scheme not verified)
- **Boundary conditions:** ECMWF IFS — the control is coupled to IFS-HRES and the 30 perturbed members to IFS-ENS members 001–030, per UWC-West/DMI documentation. Update cadence TBD; not file-verified here.

---

## Perturbations and design
- **Initial condition perturbations:** EDA, plus IFS-ENS boundary perturbations (per UWC-West/DMI ACCORD posters; not documented in KNMI's dataset metadata or file headers)
- **Surface perturbations:** PERTSURF (vegetation, CV, roughness length, albedo, SST and surface temperature), same source
- **Model/physics perturbations:** stochastically perturbed parametrizations (SPP), same source
- **Stochastic schemes:** SPP (above)
- **Time-lagging (verified):** This is the defining structural feature of the distribution. Five perturbed members are produced per hourly cycle, and member numbering advances with the run hour on a 6-hour rotation, so that members 1–30 are covered every six runs. The control member (`000`) is present in **every** cycle. Verified mapping:

  | Run hour (UTC) | H mod 6 | Perturbed members present |
  |---|---|---|
  | 00, 06, 12, 18 | 0 | 1–5 |
  | 01, 07, 13, 19 | 1 | 6–10 |
  | 02, 08, 14, 20 | 2 | 11–15 |
  | 03, 09, 15, 21 | 3 | 16–20 |
  | 04, 10, 16, 22 | 4 | 21–25 |
  | 05, 11, 17, 23 | 5 | 26–30 |

  To build the full 30-member ensemble, combine six consecutive hourly runs, accepting a lag of up to 6 hours on the oldest members. **A single file is not a complete ensemble** — treating one run's six members as the ensemble will severely under-sample the forecast distribution.

---

## What it provides
Individual **ensemble member forecasts** (raw members; no pre-computed ensemble mean, spread, probability, or percentile products are distributed — these must be derived by the user after assembling members across cycles).

Each member/timestep file carries 20 GRIB messages of **near-surface and screen-level parameters** (verified level structure):
- **2 m:** temperature, relative humidity
- **10 m:** wind components (u/v) and wind gusts
- **50 m:** wind components (u/v)
- **Surface (0 m):** visibility, snow, cloud cover (total/low/medium/high), and related surface fields
- **Mean sea level:** pressure
- **Whole atmosphere:** two integrated fields

No pressure-level or model-level output is included. Parameters are identified by GRIB1 `indicatorOfParameter`; consult KNMI's HARMONIE parameter table for exact code meanings.

The above is the **general meteorological package (P2a)**. The same ensemble is also distributed as a **renewable-energy package (P2b)** — see *Variable packages* below.

---

## Variable packages (P2a general meteo · P2b renewable energy)
The Dutch EPS is published as two parallel datasets drawn from the **same 30-member time-lagged ensemble** — identical grid, members, rotation, forecast length, and hourly cycling — differing only in the retained variable set:

| Package | Dataset | Focus | Contents (verified) |
|---|---|---|---|
| **P2a** | `harmonie_arome_cy43_p2a` | General near-surface meteorology | 2 m T/RH, 10 m wind + gusts, 50 m wind, surface visibility/snow/cloud, MSL pressure, whole-atmosphere fields (20 GRIB msgs/member) |
| **P2b** | `harmonie_arome_cy43_p2b` | Renewable energy (wind + solar) | u/v wind at **10, 50, 100, 200, 300 m** (hub-height profile), 2 m temperature, total cloud cover, global (solar) radiation (13 GRIB msgs/member) |

P2b adds the multi-height wind profile (to 300 m) and radiation that P2a lacks — the package for wind- and solar-energy ensemble applications — while P2a carries the broader surface-weather set. P2b members use the identical time-lagged rotation; file naming `harm43_v1_ned_uwcw_renew_{MMM}_{...}_GB` (`renew` vs P2a's `meteo`).

---

## Data availability
- **Is the data free?** Yes
- **License:** Creative Commons Attribution 4.0 (CC BY 4.0); attribution to KNMI required
- **Is the data downloadable?** Yes
- **Data formats:** GRIB edition 1. Delivered as one `.tar` archive per run (~1.9–2.3 GB; about 2.2–2.3 GB in mid-December 2026), containing 366 per-member/per-timestep GRIB files named `harm43_v1_ned_uwcw_meteo_{MMM}_{YYYYMMDDHHMM}_{HHHMM}_GB`, where `{MMM}` is the zero-padded member number (`000` = control).
- **Data retention:** KNMI states that only the most recent **72 hours** are kept on the KNMI Data Platform. In practice slightly more is listed: on 14 December 2026 the API held 93–94 runs (about 3.9 days) for both packages. Don't rely on more than 72 hours. No rolling archive. For historical runs, contact `licentiebureau@knmi.nl` (paid, personalised product).
- **Official download location:**
  https://dataplatform.knmi.nl/dataset/harmonie-arome-cy43-p2a-1-0

### How to access — KNMI Open Data API
Access is exclusively via the KNMI Data Platform Open Data API; an API key is always required, passed in the `Authorization` header (no `Bearer` prefix).

```
https://api.dataplatform.knmi.nl/open-data/v1/datasets/harmonie_arome_cy43_p2a/versions/1.0/files
https://api.dataplatform.knmi.nl/open-data/v1/datasets/harmonie_arome_cy43_p2b/versions/1.0/files
```

```
GET /open-data/v1/datasets/harmonie_arome_cy43_p2a/versions/1.0/files
GET /open-data/v1/datasets/harmonie_arome_cy43_p2a/versions/1.0/files/{filename}/url
```

Key options (anonymous / registered / bulk) are identical to the other KNMI HARMONIE datasets; see the [P1 entry](../../../nwp_models/regional/netherlands/harmonie-arome-netherlands.md#api-key-options). Because assembling a full ensemble requires six runs per valid time, a **registered key** (1000 requests/hour, non-expiring) is strongly recommended over the shared anonymous key.

### Update notifications
Notification Service (MQTT over WebSockets, `mqtt.dataplatform.knmi.nl:443`), topic:

```
dataplatform/file/v1/harmonie_arome_cy43_p2a/1.0/#
```

---

## Notes
- **Relationship to the deterministic counterpart.** P2a is the ensemble sibling of [P1](../../../nwp_models/regional/netherlands/harmonie-arome-netherlands.md), on the identical 390 × 390 regular lat-lon Dutch grid. P1 carries a richer deterministic variable and level set (including 200 and 300 m fields and soil temperatures; P1's "levels" 800–802 are KNMI codes for soil layers, not heights); P2a trades vertical/variable richness for ensemble spread at screen level.
- **Relationship to the European ensemble.** [P4a](./harmonie-eps-knmi-eu.md) is the same ensemble system on the wider European DINI domain, with the same member count, rotation, forecast length, and variable set.
- **Public data is a subset of the full operational ensemble output** — only near-surface parameters are distributed.
- The grid is **regular** lat-lon, so wind components align with true geographic east/north; no rotation correction is needed (in contrast to the European P4a domain).
- **Member numbers are only in the filenames.** The GRIB1 messages carry no ensemble metadata (no member or perturbation number), so the member ID must be taken from the `{MMM}` field of the filename before files are merged (checked 14 December 2026).
- **Cy46 status.** KNMI has set the UWC-West Cy46 switch for **16 March 2027**, with Cy43 data continuing until **16 April 2027**. **Cy46 ensemble packages (P2a and P2b for this domain) are due on the KNMI Data Platform from 15 January 2027.** That is an aim, not a firm date. They come from a full pre-operational run, including the ensemble, that started at UWC-West on 14 December 2026. As of 26 December 2026 none of the ensemble packages (`harmonie_arome_cy46_p2a`/`p2b`/`p4a`/`p4b`) existed yet, so their Cy46 format is unknown. Source: [KNMI notice, 17 December 2026](https://english.knmidata.nl/latest/news/2026/12/17/transition-to-harmonie-46-in-march-2027). See the [status tracker](../../../../STATUS.md).
- **Time-lagging is easy to miss.** The dataset metadata does not state ensemble size, and a single archive looks like a 6-member ensemble. The 30+1 figure and the rotation table above were established by inspecting member IDs across six consecutive live runs (re-checked 14 December 2026: the 13 UTC run holds members 000 and 006–010, 61 steps each, for all four packages).

---

## Official documentation
- KNMI Data Platform — dataset page:
  https://dataplatform.knmi.nl/dataset/harmonie-arome-cy43-p2a-1-0
- KNMI Open Data API documentation:
  https://developer.dataplatform.knmi.nl/open-data-api
- KNMI Notification Service documentation:
  https://developer.dataplatform.knmi.nl/notification-service
- KNMI HARMONIE overview and parameter tables:
  https://english.knmidata.nl/open-data/harmonie
