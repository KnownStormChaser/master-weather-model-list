# HARMONIE (DMI – DINI and IG)

## What this model is
HARMONIE is the **convection-permitting regional deterministic numerical weather prediction (NWP) model** that the Danish Meteorological Institute (DMI) operates for short-range forecasting over Northern Europe, the North Atlantic, Iceland, and Greenland.

DMI runs and distributes two configurations of the same HARMONIE-AROME cycle 43h model:
- **DINI** — Denmark, Iceland, Netherlands, Ireland — covers Northwestern Europe and the surrounding seas. The DINI domain is the shared **UWC-West** production: the same model run is also distributed by KNMI, Met Éireann, and the Icelandic Met Office under their respective open-data platforms.
- **IG** — Iceland and Greenland — DMI-specific configuration covering Iceland, Greenland, and the surrounding North Atlantic and Arctic seas.

Both share the same dynamical core, physics, vertical grid, GRIB encoding, and output structure, and differ mainly in domain extent and forecast length. They are presented together here because DMI documents and distributes them as a single product family.

---

## Who runs it
- **Organization:** Danish Meteorological Institute (DMI)
- **Country / region:** Denmark
- **Operating partnership (DINI domain only):** United Weather Centres-West (UWC-West)
  - DMI (Denmark)
  - KNMI (Royal Netherlands Meteorological Institute)
  - Icelandic Met Office (Veðurstofa Íslands)
  - Met Éireann (Ireland)
- **Computing infrastructure:** UWC-West "Aurora" supercomputer at the Icelandic Met Office data centre in Reykjavík (operational since 2024). DMI owns and operates the supercomputer; IMO operates the site infrastructure.

---

## What area it covers

### DINI configuration
- **Coverage:** Denmark, Iceland, Netherlands, Ireland and the surrounding seas; extends from East Greenland to southern Italy at the corners of the integration domain
- **Approximate domain bounds:** 43°W – 40°E, 37°N – 70°N
- **Native projection:** Lambert conformal conic, false origin 55.5°N / −8°E, single standard parallel 55.5°N, on a sphere of radius 6,371,229 m
- **Grid (decoded from the open-data GRIB2, December 2026):** **1906 × 1606** points at 2000 m; first grid point 39.671°N, 25.422°W

### IG configuration
- **Coverage:** Iceland, Greenland, and adjacent Arctic and North Atlantic waters
- **Approximate domain bounds:** 109°W – 37°E, 56°N – 86°N
- **Native projection:** Lambert conformal conic, false origin 72°N / −36°E, single standard parallel 72°N, on a sphere of radius 6,371,229 m
- **Grid (decoded from the open-data GRIB2, December 2026):** **1339 × 1589** points at 2000 m; first grid point 55.776°N, 57.124°W

---

## Basic details
- **Model type:** Regional deterministic NWP (convection-permitting)
- **Model system / core:** HARMONIE-AROME (ALADIN-NH non-hydrostatic spectral dynamical core, AROME physics, SURFEX surface scheme); cycle **43h**
- **Dynamical formulation:** Non-hydrostatic, spectral, with two-time-level semi-implicit semi-Lagrangian discretization
- **Convection-allowing:** Yes (deep convection explicitly resolved at 2 km; shallow convection parameterized)
- **Horizontal resolution:** ~2 km on the native Lambert grid (both DINI and IG)
- **Vertical levels:** 90 model (hybrid) levels (MF90 — Météo France 90-level definition), terrain-following near the surface and pressure-following higher up
- **Numerical precision:** Forecast step run in single precision (UWC-West cy43 configuration)
- **Model top:** 10 hPa (~30 km, standard HARMONIE-AROME configuration)
- **Forecast length:**
  - DINI: 60 hours from every cycle
  - IG: 72 hours from every cycle
- **Update frequency / cycles:** 8× daily (00, 03, 06, 09, 12, 15, 18, 21 UTC). The model itself runs hourly on the supercomputer, but DMI collects and distributes the deterministic output every third hour.
- **Temporal output resolution:** 1 hour
- **Boundary conditions:** ECMWF IFS. The deterministic IG production and the DINI-EPS control take boundaries from IFS-HRES; the DINI-EPS perturbed members are coupled to IFS-ENS (1+30 LBCs — HRES for the control, ENS members 001–030 for the perturbed members).

---

## Data assimilation
- **Method:** 3D-Var with a three-hour assimilation window and a one-hour cut-off, run as part of the UWC-West cy43 production
- **Observations assimilated:** conventional (SYNOP, ship, aircraft incl. AMDAR/E-AMDAR/TAMDAR, Mode-S EHS via EMADDC, buoy, TEMP), atmospheric motion vectors (geostationary and polar), scatterometer (ASCAT Metop-B/-C), microwave sounders (AMSU-A, MHS, MWHS2 on FY-3D/-3E, ATMS on NPP/NOAA-20/-21), infrared sounders (IASI, CrIS), GPS radio occultation (COSMIC-2, KOMPSAT, Metop, PAZ, Spire, TanDEM, TerraSAR), and radar
- **Surface/ensemble perturbations (DINI-EPS):** EDA, PERTSURF (VEG, CV, Z0, ALB, SST, TS) and SPP

> Source: UWC-West / DMI ACCORD national posters (2025–2026) and UWC-West operational NWP posters. The observation set describes the shared UWC-West DINI production; the IG deterministic configuration runs the same 3D-Var scheme.

---

## Configurations at a glance

| Field                  | DINI                                          | IG                                          |
|------------------------|-----------------------------------------------|---------------------------------------------|
| Coverage               | Denmark, Iceland, Netherlands, Ireland        | Iceland, Greenland                          |
| Forecast length        | 60 h                                          | 72 h                                        |
| Domain bounds          | 43°W – 40°E, 37°N – 70°N                      | 109°W – 37°E, 56°N – 86°N                   |
| Lambert false origin   | 55.5°N / −8°E                                 | 72°N / −36°E                                |
| UWC-West shared        | Yes                                           | No (DMI-specific)                           |
| Sibling distributions  | KNMI ([P1](../netherlands/harmonie-arome-netherlands.md) / [P3](../netherlands/harmonie-knmi.md) / [BES](../netherlands/harmonie-caribbean.md)) and others from the same model chain | None — distributed only by DMI              |

All other model parameters (resolution, vertical levels, cycle, physics, output cadence, GRIB encoding, parameter list) are identical between DINI and IG.

---

## What it provides
Output is distributed in three level-type files for each domain:

- **Surface files (sf)** — surface-scheme outputs and atmosphere-integrated fields, including 2 m temperature and dewpoint, 10 m wind components, wind gusts, total precipitation, snow depth (water equivalent), surface and mean sea level pressure, cloud cover (low/medium/high/total), cloud base and top, mixed-layer depth, CAPE and CIN, visibility, total column water vapour and cloud water/ice, radiation fluxes (short-wave, long-wave, net, downward, global), latent and sensible heat fluxes, momentum fluxes, land-sea mask, and a set of fields at 50 / 100 / 150 / 250 m above ground. Each step file holds **93 messages for DINI and 91 for IG** (IG lacks the instantaneous downward short-wave and upward long-wave fluxes). Precipitation and radiation/flux fields are **accumulated from forecast start**. Gusts and 2 m max/min temperature cover the **previous hour**. Three fields use DMI-local GRIB2 parameter codes (centre 94, local table 1), so generic decoders show them as unknown.
- **Model-level files (ml)** — 3D fields on the 90 hybrid levels: temperature, specific humidity, dewpoint, cloud fraction, cloud liquid water, TKE, geometric vertical velocity, and U/V wind, plus surface pressure and surface geopotential. IG carries the same set **minus dewpoint**.
- **Pressure-level files (pl)** — selected fields on **15 standard pressure levels** (1000, 950, 925, 900, 850, 800, 700, 600, 500, 400, 300, 250, 200, 150, 100 hPa). DMI's documentation page lists 50 hPa as a 16th level, but no parameter is actually distributed on it — its own per-parameter tables omit it, and so do the files (December 2026). Not every parameter has every level:

  | Parameter | DINI levels (hPa) | IG levels (hPa) |
  |---|---|---|
  | U/V wind, geometric vertical velocity, geopotential | all 15 | all 15 |
  | Temperature | 1000, 950, 925, 850, 700, 600, 500, 400, 300, 200, 100 | 1000, 950, 925, 850, 700, 500, 300 |
  | Relative humidity | 1000, 925, 850, 700, 600, 400, 200, 100 | 925, 850, 700 |
  | Pseudo-adiabatic potential temperature | 925, 850, 500 | 925, 850, 500 |

HARMONIE-DMI output also provides atmospheric forcing for DMI's downstream marine modelling chain — the [**DKSS**](../../../storm_surge_models/regional/denmark/dkss.md) storm-surge model and the [**WAM**](../../../wave_models/regional/denmark/wam-dmi.md) wave model.

---

## Coordinate system and wind components
Both configurations use a Lambert conformal conic projection (different parameters per domain — see "What area it covers" above). The U and V wind components in all output files are defined **relative to the Lambert grid frame**, not true geographic east/north. Software computing wind direction in a different coordinate reference system needs to apply a rotation; DMI's Forecast EDR API does this rotation automatically when `crs=crs84` is requested.

---

## Data availability
- **Is the data free?** Yes
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0)
- **Is the data downloadable?** Yes
- **Data formats:** GRIB2 (`gridType: lambert`)
- **Official open-data access:**
  - Registry of Open Data on AWS: https://registry.opendata.aws/dmi-opendata/
  - S3 bucket: `s3://dmi-opendata/` (region `eu-north-1`, anonymous access via `aws s3 ls --no-sign-request s3://dmi-opendata/`)
  - DMI Forecast EDR API: https://www.dmi.dk/friedata/dokumentation/forecast-data-edr-api (collections include `harmonie_dini_sf`, `harmonie_dini_ml`, `harmonie_dini_pl`, `harmonie_ig_sf`, `harmonie_ig_ml`, `harmonie_ig_pl`)
  - DMI Forecast STAC API: https://www.dmi.dk/friedata/dokumentation/forecast-data-stac-api
- **S3 file layout:** `forecastdata/HARMONIE_{DINI,IG}_{SF,ML,PL}/HARMONIE_<DOMAIN>_<LEVELTYPE>_<runtime>_<validtime>.grib` (e.g. `HARMONIE_DINI_SF_2026-12-10T000000Z_2026-12-10T010000Z.grib`) — one file per level type per forecast step, about 600 MB each for DINI surface files. Every GRIB file has a wgrib2-style `.grib.index` sidecar giving each message's byte offset, so single fields can be fetched with HTTP range requests instead of whole files.
- **S3 retention:** **about 3 days** of runs (on 10 December 2026 the oldest DINI run was 7 December 00 UTC). DMI's documentation doesn't state a retention period.
- **GRIB2 encoding difference:** DINI messages are encoded as an **ensemble control forecast** (product definition template 1, perturbation number 0, 31 forecasts in the ensemble). IG messages are plain deterministic forecasts (template 0). Tools that filter by product type (e.g. cfgrib) need different settings for the two domains.

---

## Forecast availability timing
DMI publishes typical delays between the analysis time of a model run and when the output is available in the open-data APIs:

| Product                                | First file available | Complete model available |
|----------------------------------------|----------------------|--------------------------|
| `harmonie_dini` surface (sf)           | +1h35m               | +2h45m                   |
| `harmonie_dini` model levels (ml)      | +1h35m               | +3h10m                   |
| `harmonie_dini` pressure levels (pl)   | +1h35m               | +2h30m                   |
| `harmonie_ig` surface (sf) and pressure (pl) | +1h25m         | +2h45m                   |
| `harmonie_ig` model levels (ml)        | +1h25m               | +3h15m                   |

Output appears one time-step at a time in chronological order, so users needing only short-range forecast steps can start consuming files well before the run is complete. Surface (sf) files are smaller and arrive first; model-level (ml) files are larger and arrive last.

---

## Notes
- **DINI is operationally a continuous ensemble (DINI-EPS), not a pure deterministic run.** The UWC-West DINI production is a 1+5 continuous EPS updated hourly; DMI's open-data deterministic DINI product is the control member, collected and distributed every third hour. DMI **also distributes DINI-EPS derived products** through the Forecast EDR API — `harmonie_dini_eps_means`, `harmonie_dini_eps_percentiles`, and `harmonie_dini_eps_probabilities`. These ensemble products are out of scope for this deterministic entry and are documented separately as [HARMONIE-AROME DINI-EPS derived products (DMI)](../../../ensemble_models/regional/denmark/harmonie-dini-eps-dmi.md). Note that they are distributed on the **native 1906 × 1606 / 2 km Lambert grid**, and that DMI publishes no raw ensemble members — only means, percentiles, and threshold probabilities.
- **Operational vs. public availability — additional DMI domains.** DMI's ACCORD national posters (2025, 2026) show DMI operationally runs several Greenland configurations beyond DINI and IG: three continuously-cycled 750 m domains (TAS/Tasiilaq, SGL/South Greenland, NUUK) and three storm-triggered on-demand domains (DB/Diskobugt, SC/Scoresbysund, QAAN/Qaanaaq). **Only `harmonie_dini_*` and `harmonie_ig_*` appear in the DMI open-data feed**, so these sub-domains are documented here for context but remain out of catalog scope unless a confirmed open feed surfaces.
- **DINI is the same model run KNMI distributes as `harmonie_arome_cy43_p3`.** KNMI's [P3 European dataset](../netherlands/harmonie-knmi.md), the [P1 Dutch dataset](../netherlands/harmonie-arome-netherlands.md), and the DMI DINI distribution are all packaged independently from the same UWC-West cy43 model run on the Aurora supercomputer in Iceland. They differ in distribution grid, retained variable set, parameter encoding, and rotation conventions — but the underlying model state is identical. The Caribbean [BES domain](../netherlands/harmonie-caribbean.md) is a separate KNMI-only configuration sharing the cy43 codebase but not the DINI integration.
- **Sibling UWC-West productions:** Met Éireann distributes its own slice of the same DINI run as part of its [HARMONIE-AROME Ireland](../ireland/harmonie-arome-ireland.md) operational chain (along with the Irish IREPS regional ensemble), and the Icelandic Met Office distributes the run via its own services. These are not duplicate forecasts; they are repackagings of the same UWC-West production.
- **DINI vs MEPS:** Despite being run by a Nordic operator, **DMI's HARMONIE production is part of UWC-West, not MetCoOp.** [MEPS](../norway/meps.md) (MetCoOp: MET Norway, SMHI, FMI, ESTEA, LEGMC) is a separate Nordic HARMONIE-AROME ensemble production that does not include DMI.
- **GRIB edition:** All HARMONIE-DMI output is GRIB2 (`edition = 2`). Parameters are identified by GRIB2 discipline / category / number and `typeOfStatisticalProcessing` codes; full parameter tables for each level type are available in the official documentation.
- **HARMONIE DINI is the meteorological driver for DMI's marine chain.** Both downstream models are documented separately: [DKSS](../../../storm_surge_models/regional/denmark/dkss.md) (storm surge / 3D ocean, HBM-based) and [WAM](../../../wave_models/regional/denmark/wam-dmi.md) (waves, WAM Cy4.5). Both take HARMONIE DINI forcing for the first 60 hours and ECMWF IFS thereafter, and both run 4× daily at 00/06/12/18 UTC — a coarser cadence than HARMONIE's own 8× daily collection.
- **Companion ensemble:** DMI's earlier **COMEPS** (Continuous Mesoscale EPS) ran on the retired 2.5 km NEA domain and ended when DMI's old supercomputer shut down on 17 June 2024 (DMI's ocean pages mark the COMEPS-forced storm-surge ensemble inactive since then and "not enabled at UWCW"). Its successor is the UWC-West **DINI-EPS**, whose public derived products are documented in [HARMONIE-AROME DINI-EPS derived products (DMI)](../../../ensemble_models/regional/denmark/harmonie-dini-eps-dmi.md). This entry covers only the deterministic DINI and IG productions.

---

## Recent version history

### Upcoming — Cycle 46 (DMI: Q2 2027; KNMI: 16 March 2027)
The UWC-West cy43 production is being replaced by **HARMONIE-AROME cycle 46h1.1.1** (configuration approved summer 2025; real-time d-suites running since September 2025). The upgrade keeps the 2 km / 90-level configuration but changes the model's output encoding — moving from FA to **FullPOS (WMO) GRIB2** — and introduces new physiography and lakes, scale-aware shallow convection, a windfarm parametrization, ECUME6 sea-surface fluxes, in-forecast SST/SIC updates, and assimilation of screen-level T2/RH2 and low-peaking microwave radiances.

**Dates.** DMI says the format of its HARMONIE files is **expected to change in Q2 2027**, with no exact date. KNMI, a UWC-West partner, has set its own switch for **16 March 2027** ([notice of 17 December 2026](https://english.knmidata.nl/latest/news/2026/12/17/transition-to-harmonie-46-in-march-2027)), after earlier plans for October 2026, November 2026 and mid-January 2027.

**Announced file changes.** DMI's [conversion guide](https://www.dmi.dk/friedata/dokumentation/guides/converting-harmonie-dini-and-ig-model-files) lists three for the SF, PL and ML files, and says no others are expected but some may still occur:
- **Grid definition template 3.33** instead of 3.30. ecCodes reports this as `gridType` `lambert_lam` instead of `lambert`. DMI's tests found this to be the main cause of problems. `grib_set -s gridType=lambert in.grib out.grib` converts it back.
- **CCSDS packing** instead of simple packing. `grib_set -s packingType=grid_simple in.grib out.grib` converts it back.
- **A larger IG area.**

**What DMI's sample files show.** The [cycle 46 samples](https://download.dmi.dk/public/opendata/cycle46/) (one file per level type and domain, run of 20 November 2026 06 UTC) were compared with the live files of 26 December 2026 by reading the GRIB headers. Several differences are not in the guide:

| | Cycle 43 (live) | Cycle 46 (sample) |
|---|---|---|
| DINI grid | 1906 × 1606, first point 39.671°N, 25.422°W | **1909 × 1609**, first point 39.639°N, 25.447°W |
| IG grid | 1339 × 1589, first point 55.776°N, 57.124°W | **1717 × 1909**, first point 50.233°N, 63.278°W |
| IG projection | 72°N / 36°W | **70°N / 40°W** |
| `centre` | 94 (Copenhagen) | 85 (Toulouse) |
| `generatingProcessIdentifier` | 80 | 46 |

- **Cropping does not restore the old IG grid.** DMI suggests cutting the area with cdo, but the IG projection changes too, so matching the old grid points needs regridding.
- **The DINI grid changes size as well**, by three points in each direction, so stored grid coordinates and index offsets must be refreshed.
- **Many surface fields change level type.** Accumulated precipitation and radiation, for example, move from `heightAboveGround` 0 (type 103) to the ground surface (type 1). Filters on `typeOfLevel` will miss them.
- **DINI pressure-level files lack geometric vertical velocity** (67 messages, against 82 now). IG pressure-level files have the same 73.
- **The surface samples hold fewer fields:** 52 messages for DINI and 53 for IG, against 93 and 91 now. The DINI sample even lacks instantaneous 2 m temperature, so the samples may be incomplete. Do not treat them as the final field list.
- **Files are smaller** in the samples, for example 202 MB against 502 MB for a DINI pressure-level file.

**Status check, 14 December 2026:** not live in DMI's open data. DMI's HARMONIE documentation still states "cycle 43h", and the S3 files are unchanged (DINI 1906 × 1606 and IG 1339 × 1589, 93 and 91 surface messages per step, `generatingProcessIdentifier` 80). KNMI publishes public **test-phase** Cy46 feeds for the Dutch domain (`harmonie_arome_cy46_p1`, since August 2026) and the DINI domain (`harmonie_arome_cy46_p3` / `_p5`, since 11 September 2026). Re-verify this entry's grids, field lists and encoding when it goes live. See the [status tracker](../../../../STATUS.md).

### 2024 — UWC-West operational go-live (19 March 2024)
UWC-West operational NWP went live on **19 March 2024** on the Aurora HPE supercomputer at the Icelandic Met Office. Pre-operational milestones: the IG deterministic suite ran from September 2023 and DINI-EPS from December 2023. (Distinct from the 20 June 2024 changeover at which the cy43 Aurora run replaced KNMI's legacy Cy40 P3 production — see below.)

### Earlier history (pre-2024)
The lineage of the IG domain traces back to the **IGA** (Iceland-Greenland-Atlantic) configuration documented in DMI's 2016/2017 operational upgrade, when DMI and IMO jointly developed a high-resolution HARMONIE-AROME suite for Iceland and South Greenland, taking advantage of the Reykjavík HPC site. The DINI domain similarly evolved out of DMI's earlier **NEA** (North Europe / Atlantic) configuration. Both domains have since been brought to cycle 43h and are now produced on the UWC-West Aurora system.

---

## Official documentation
- DMI: *Converting HARMONIE DINI and IG model files* (cycle 46 format changes)
  https://www.dmi.dk/friedata/dokumentation/guides/converting-harmonie-dini-and-ig-model-files
- DMI: cycle 46 sample files
  https://download.dmi.dk/public/opendata/cycle46/
- DMI: *Documentation for DMI Open data* (carries the Q2 2027 format-change notice)
  https://www.dmi.dk/friedata/dokumentation-paa-engelsk
- DMI: *Forecast Data Weather Model (HARMONIE) for DINI and IG*
  https://www.dmi.dk/friedata/dokumentation/data/forecast-data-weather-model-harmonie-for-dini-and-ig
- DMI: *Forecast Data Availability*
  https://www.dmi.dk/friedata/dokumentation/data/forecast-data-availability
- DMI: *Free meteorological data — overall documentation*
  https://www.dmi.dk/friedata
- AWS Open Data Registry: *Danish Meteorological Institute (DMI) Open Data Forecasts*
  https://registry.opendata.aws/dmi-opendata/
- DMI Open Data processing guide (Python notebooks):
  https://github.com/dmidk/dmi-opendata-forecastdata-guide
- Bengtsson et al. (2017), *The HARMONIE–AROME Model Configuration in the ALADIN–HIRLAM NWP System*, Mon. Wea. Rev., 145, 1919–1935. https://doi.org/10.1175/MWR-D-16-0417.1
