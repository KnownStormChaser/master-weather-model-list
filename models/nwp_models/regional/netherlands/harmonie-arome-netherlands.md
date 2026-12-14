# HARMONIE-AROME Netherlands (KNMI – Cy43 P1)

## What this model is
HARMONIE-AROME Netherlands is the **convection-permitting regional numerical weather prediction (NWP) model** run cooperatively by the **United Weather Centres-West (UWC-West)** partnership of KNMI (Netherlands), the Icelandic Met Office, DMI (Denmark), and Met Éireann (Ireland), and distributed publicly by KNMI through the KNMI Data Platform.

The dataset documented here — `harmonie_arome_cy43_p1` — is the **Dutch-domain** output of the same UWC-West model run that produces the [European DINI datasets (P3/P5)](./harmonie-knmi.md), packaged at near-native resolution on a **regular** lat-lon grid covering the Netherlands, Belgium, and surrounding North Sea waters. It is KNMI's primary public deterministic forecast product for the Netherlands, optimised for short-range forecasting of small-scale, rapidly evolving weather such as showers, thunderstorms, fog, and local wind effects.

---

## Who runs it
- **Operating partnership:** United Weather Centres-West (UWC-West)
  - KNMI (Royal Netherlands Meteorological Institute)
  - Icelandic Met Office (Veðurstofa Íslands)
  - DMI (Danish Meteorological Institute)
  - Met Éireann (Ireland)
- **Public distributor (this dataset):** KNMI
- **Country / region:** Netherlands

---

## What area it covers
- **Coverage:** Netherlands, Belgium, and adjacent North Sea waters
- **Domain type:** Dutch-domain cutout of the larger UWC-West DINI integration (internal domain code `N20`)
- **Grid bounds (verified from GRIB, matches KNMI metadata):**
  - North: 56.002°N
  - South: 49.0°N
  - West: 0.0°E
  - East: 11.281°E
- **Grid dimensions (verified from GRIB):** 390 × 390 points

---

## Basic details
- **Model type:** Regional deterministic NWP (non-hydrostatic, convection-permitting)
- **Model system / core:** HARMONIE-AROME
- **Dynamical formulation:** Non-hydrostatic
- **Convection-allowing:** Yes (native ~2 km)
- **Model version:** Cycle 43 (Cy43); operational at UWC-West since 20 June 2024 after a one-year test period, replacing the deprecated KNMI-only Cy40 P1 dataset. **Cy46 is due to replace it from mid-January 2027**; see [Upcoming changes](#upcoming-changes-cy46-from-mid-january-2027)
- **Native horizontal resolution:** ~2 km (Lambert conformal)
- **Public distribution grid (P1):** ~0.029° longitude × ~0.018° latitude on a **regular** lat-lon grid (verified: iDirectionIncrement 0.029°, jDirectionIncrement 0.018°) — bi-linear interpolation from the native Lambert conformal grid (lineage: "Bi-linear interpolation from lambert to regular lat-lon"). At Dutch latitudes this is ~2 km in both directions, i.e. close to native resolution.
- **Vertical levels:** 90 model levels (native model configuration; increased from 65 in the previous Cy40 configuration). Note P1 itself distributes only near-surface/boundary-layer fields, not the full model column — see *What it provides*.
- **Forecast length:** 0–60 h (verified: 61 hourly steps per run)
- **Update frequency / cycles:** Hourly (1× per hour)
- **Temporal output resolution:** 1 hour

---

## Data assimilation
- **Data assimilation:** Yes — DINI is a self-cycling assimilating production
- **Method / cadence:** 3D-Var with a three-hour assimilation window and a one-hour cut-off, as documented for the shared UWC-West Cy43 DINI production (conventional, aircraft incl. Mode-S, satellite radiances, AMVs, scatterometer, GNSS radio occultation and radar). See the [DMI DINI entry](../denmark/harmonie-dmi.md#data-assimilation) for the full observation list and sources. Not file-verified here.

---

## Initial and boundary conditions (for limited-area models)
- **Initial conditions:** UWC-West DINI cycled analysis
- **Boundary conditions:** ECMWF IFS. The deterministic DINI run is the control member of the UWC-West DINI-EPS, which takes its boundaries from IFS-HRES (perturbed members use IFS-ENS), per UWC-West/DMI documentation. Update cadence TBD; not file-verified here.

---

## What it provides
P1 is a **near-surface and boundary-layer subset** of the same convection-permitting 2 km UWC-West run that drives the European P3/P5 datasets. It contains **no pressure levels and no model levels** (contrast P3, which adds pressure levels, and P5, which adds all 90 model levels). Verified level/parameter content:

- **Surface (0 m):** surface pressure, orography (geopotential), temperature, visibility, total precipitation, snow fields, total/low/medium/high cloud cover, land–sea mask, radiation and surface-flux fields, and related quantities
- **2 m:** temperature, dewpoint, relative humidity
- **10 m:** wind (u/v) components and gusts
- **50, 100, 200, 300 m:** temperature and wind (u/v)
- **Soil temperatures:** GRIB1 parameter 11 at "levels" 800, 801 and 802. These are not heights. KNMI's code table identifies them as the ISBA nature-tile temperatures at 0 cm, −7 cm and −50 cm (added 18 November 2024). They are not carried over to Cy46.
- **Whole-atmosphere fields:** a small number of integrated quantities

Compared to P3, P1 trades geographic coverage for two practical advantages:
- a **regular** (rather than rotated) lat-lon grid, simplifying client-side processing and removing the need to handle wind rotation
- distribution at near-native resolution rather than at a regridded 0.05° spacing

It is convection-permitting and optimised for convective precipitation and thunderstorms, low clouds and fog, local wind effects (including coastal and lake-effect circulations), and frontal precipitation over the Low Countries.

The same model runs are also distributed under other dataset names emphasising different variable subsets and use cases, including ensemble products (P2a, P2b) on related grids and a NetCDF parameter set for the same Dutch domain (`uwcw-ha-det-nl-s1`; see [Also distributed as NetCDF](#also-distributed-as-netcdf-uwcw-ha-det-nl-s1)). The older aviation-focused product `uwcw_extra_lv_ha43_nl_2km` is deprecated (see *Notes*).

---

## Data availability
- **Is the data free?** Yes
- **License:** Creative Commons Attribution 4.0 (CC BY 4.0); attribution to KNMI required
- **Is the data downloadable?** Yes
- **Data formats:** GRIB edition 1 (parameters identified by `indicatorOfParameter`; files delivered as per-timestep GRIB bundled into hourly `.tar` archives, ~825–940 MB per run; about 910–940 MB in mid-December 2026)
- **Data retention:** **Files have been retained on the KNMI Data Platform from 8 January 2026 onward** as a continually growing rolling archive (dataset start time: 2026-01-08). Per KNMI's announcement, this archive policy was introduced specifically for P1 due to its popularity and was **not applied retroactively** — runs prior to 8 January 2026 are not available. Verified 14 December 2026: the API listed 8,169 runs from `HARM43_V1_P1_2026010722.tar` onward, against about 8,182 hourly runs in that span, so only a handful are missing. Other HARMONIE datasets (P3/P5 Europe, BES Caribbean, P2/P4 ensembles) continue to use the standard 72-hour rolling-deletion policy. For older P1 archival data, contact the KNMI licensing office at `licentiebureau@knmi.nl` — this is a paid, personalised product.
- **Dataset landing page:**
  https://dataplatform.knmi.nl/dataset/harmonie-arome-cy43-p1-1-0

### How to access — KNMI Open Data API

KNMI distributes its open data exclusively through the **KNMI Data Platform Open Data API**. There is no anonymous FTP or open S3 bucket for HARMONIE; an API key is always required.

**API endpoint pattern:**

```
https://api.dataplatform.knmi.nl/open-data/v1/datasets/harmonie_arome_cy43_p1/versions/1.0/files
```

To download a specific file, list the dataset to discover filenames, then request a presigned download URL:

```
GET /open-data/v1/datasets/harmonie_arome_cy43_p1/versions/1.0/files
GET /open-data/v1/datasets/harmonie_arome_cy43_p1/versions/1.0/files/{filename}/url
```

The API key is passed in the `Authorization` HTTP header (no `Bearer` prefix). File naming inside each archive encodes run time and lead time, e.g. `HA43_N20_YYYYMMDDHHMM_0HHMM_GB` (`N20` = the Dutch P1 domain).

### API key options

There are three key varieties (anonymous, registered, bulk), all free:

1. **Anonymous key** — published directly in the [Open Data API documentation](https://developer.dataplatform.knmi.nl/open-data-api). Shared across all unregistered users; **50 requests/minute and 3000 requests/hour, both shared globally**. Each key has a fixed expiry (now dated to **1 August**); as of December 2026 the page lists a single key, valid until **1 August 2027** (the older key it used to list alongside has been removed). Suitable for one-off downloads and exploration; not recommended for unattended scripts, as it stops working at expiry.

2. **Registered key** — obtained by creating a free account on the [KNMI Developer Portal](https://developer.dataplatform.knmi.nl/) and requesting an Open Data API key. Tied to a verified email address, does **not** expire, and provides a private quota of **1000 requests/hour** (200 requests/second rate limit). Recommended for automated or production use. The growing P1 archive in particular is well-suited to registered or bulk access for research use cases.

3. **Bulk key** — for full-dataset downloads that exceed the standard quota, requested by emailing `opendata@knmi.nl` with subject "KDP complete dataset download" and the dataset name and version, from the email registered on the Developer Portal. Note KNMI's fair-use policy: a bulk key permits downloading the dataset **once**.

### Update notifications
A separate **Notification Service** (MQTT over WebSockets at `mqtt.dataplatform.knmi.nl:443`) pushes an event when a new file is published, removing the need for polling — KNMI explicitly recommends it over polling, which it considers abuse if excessive. Access requires a free Developer Portal API key (used as the MQTT password; username unused). Topic pattern:

```
dataplatform/file/v1/harmonie_arome_cy43_p1/1.0/#
```

### Also distributed as NetCDF: `uwcw-ha-det-nl-s1`
KNMI also publishes near-surface fields from the same UWC-West run over the same Dutch domain as **"Atmospheric model HARMONIE Dutch domain set 1 - common near surface model parameters"** ([dataset page](https://dataplatform.knmi.nl/dataset/uwcw-ha-det-nl-s1-1-0), published 15 April 2026; first files from the 11 UTC run on 16 April). It is the named replacement for the deprecated aviation product `uwcw_extra_lv_ha43_nl_2km`. Verified against live files on 14 December 2026:

- **Same grid as P1.** 390 × 390 regular lat-lon at 0.029° × 0.018°, 49.0–56.002°N, 0–11.281°E (CF `latitude_longitude` grid mapping, sphere of radius 6,371,229 m).
- **Format:** NetCDF4 (CF-1.9, zlib-compressed), **one file per parameter per run**, each holding all forecast steps. Files are named `uwcw-ha-det-nl-2km_YYYYMMDDTHH_<parameter>.nc`, so single fields can be downloaded without unpacking a tar. A full run is about 365 MB across 22 files.
- **Forecast steps:** hourly runs, **+1 to +60 h** (60 time steps). Unlike P1, there is no analysis (+0 h) step.
- **Parameters (22 files per run):** mean sea-level pressure; 2 m temperature, dew point and relative humidity; effective total cloud fraction; 10 m wind speed, direction and x/y components; 1-hour gust speed and gust components; wind chill; wet-bulb globe temperature (Liljegren method, which KNMI calls "experimental"); and both rate and 1-hour accumulation files for total precipitation, rainfall, snowfall, graupel and solid precipitation. Each file has a single height (checked: 2 m for temperature and relative humidity, 10 m for the wind components).
- **Units differ from P1:** temperatures are in **°C**, winds in **knots**, precipitation rates in mm h⁻¹, and relative humidity and cloud fraction as fractions (0–1).
- **The parameter set has already changed once.** Relative humidity was added from the 6 July 2026 runs (first seen in the 11 UTC run); earlier runs have 21 files. KNMI says parameters "may be discontinued or added at any point", so check the file list rather than hard-coding it.
- **Compared with P1, it lacks** the 50–300 m levels, radiation and flux fields, visibility, low/medium/high cloud cover and soil temperatures. In return it adds the derived fields (wind speed and direction, wind chill, WBGT) and the split precipitation types.
- **Retention:** KNMI's page doesn't state a policy. In practice nothing has been deleted: on 14 December 2026 the oldest files (16 April 2026) were still listed, and spot checks of runs from May to December found complete sets. This is observed, not a stated policy.
- **Cy46:** the files carry `model_version = "ha43"`, but the dataset name has no cycle number. KNMI hasn't said whether this dataset switches in place at the Cy46 cutover or is replaced. Re-check it then.
- **Access:** same Open Data API, keys and licence (CC BY 4.0) as P1; MQTT topic `dataplatform/file/v1/uwcw-ha-det-nl-s1/1.0/#`.

---

## Upcoming changes: Cy46 from mid-January 2027
UWC-West is moving HARMONIE-AROME from Cycle 43 to Cycle 46. KNMI postponed the switch from November 2026 to **"a date from mid-January 2027"**, and no exact date has been published (still none as of 14 December 2026). **The Cy43 dataset is phased out one month after the switch**, so both run in parallel for about a month. This entry will be revised at cutover. See the [status tracker](../../../../STATUS.md) for the full item.

A test stream is already live as [`harmonie_arome_cy46_p1`](https://dataplatform.knmi.nl/dataset/harmonie-arome-cy46-p1-1-0), with the same licence, API and MQTT access. Compared with this dataset (checked 2026-11-04):

- **GRIB2 instead of GRIB1.** Fields decode with standard ecCodes names (`2t`, `10u`, `tp`, `tcc` and so on), so KNMI's local code table is no longer needed. Forecast time is encoded in minutes.
- **New names.** The dataset is `harmonie_arome_cy46_p1`, the tars are `HARM46_V1_P1_YYYYMMDDHH.tar`, and the files inside are `HA46_N20_…`.
- **Unchanged:** the 390 × 390 regular grid and its bounds, the 0–60 h hourly horizon, hourly runs, and the one-tar-per-run packaging. Tars are about 11% smaller.
- **Soil temperatures are dropped.** 49 messages per step becomes 46.
- **Relative humidity and cloud cover change from fractions (0–1) to percent (0–100).** KNMI has not documented this.
- **Column-integrated graupel changes** from an instantaneous value to the maximum over the past hour.
- **Snow depth drops its 9999 fill value**, and cloud base appears to use 20,000 m for "no cloud". The cloud base change is not yet confirmed.
- **No sub-hourly output yet**, even though KNMI's Cy46 documentation mentions 15-minute output for a few parameters.

The archive policy for Cy46 has not been stated. So far the test stream has not deleted anything: on 14 December 2026 it listed 2,790 runs going back to the first one (`HARM46_V1_P1_2026080607.tar`, 6 August 2026). That is fewer than the ~3,130 hourly runs in that span, so the test stream has gaps. Whether this growing archive carries on after cutover is not confirmed.

---

## Notes
- All KNMI HARMONIE Cy43 products (Netherlands P1, Europe P3/P5, Caribbean BES, ensemble P2/P4, etc.) come from the same UWC-West model run and differ only by domain, distributed grid, retained variable/level set, and (for P2/P4) deterministic vs ensemble output.
- The grid in P1 is **regular** lat-lon (verified `regular_ll`), so wind components are aligned with true geographic east/north and no rotation correction is needed when computing wind direction — in contrast to the [P3/P5 European datasets](./harmonie-knmi.md), which are on a rotated grid.
- GRIB files are encoded in GRIB **edition 1**, with parameters identified by `indicatorOfParameter` (not the GRIB2 category/number scheme). KNMI publishes a parameter code table for P1 at https://english.knmidata.nl/open-data/harmonie.
- Forecasts are issued **hourly**, reflecting the publication frequency of new forecast files from the operational UWC-West run cycle.
- **Deprecated aviation product.** `uwcw_extra_lv_ha43_nl_2km` (NetCDF, Dutch domain) was deprecated on 27 April 2026. [KNMI's notice](https://developer.dataplatform.knmi.nl/deprecation-uwcw_extra_ha43) said it would stop updating on 30 June 2026, but its last files are from 19 November 2026. Its named replacement is `uwcw-ha-det-nl-s1`; see [Also distributed as NetCDF](#also-distributed-as-netcdf-uwcw-ha-det-nl-s1).
- P1's **growing retained archive from 8 January 2026** makes it materially more useful for historical research and verification work than the other KNMI HARMONIE products, which are limited to the most recent 72 hours.

---

## Official documentation
- KNMI Data Platform — dataset page:
  https://dataplatform.knmi.nl/dataset/harmonie-arome-cy43-p1-1-0
- KNMI Open Data API documentation:
  https://developer.dataplatform.knmi.nl/open-data-api
- KNMI Notification Service documentation:
  https://developer.dataplatform.knmi.nl/notification-service
- KNMI Developer Portal:
  https://developer.dataplatform.knmi.nl/
- KNMI HARMONIE overview and parameter tables:
  https://english.knmidata.nl/open-data/harmonie
- KNMI news, Transition to Harmonie 46 in early 2027 (15 October 2026):
  https://english.knmidata.nl/latest/news/2026/10/14/transition-to-harmonie-46-in-early-2027
- `uwcw-ha-det-nl-s1` NetCDF dataset page:
  https://dataplatform.knmi.nl/dataset/uwcw-ha-det-nl-s1-1-0
- Cy46 P1 test dataset and its technical documentation:
  https://dataplatform.knmi.nl/dataset/harmonie-arome-cy46-p1-1-0
  https://dataplatform.knmi.nl/dataset/docs/harmonie-arome-cy46-p1-1-0
- UWC-West collaboration background (Icelandic Met Office):
  https://en.vedur.is/about-imo/news/new-icelandic-met-office-weather-and-climate-supercomputer-becomes-operational
