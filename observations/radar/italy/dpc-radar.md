# DPC Radar Composites (Italian National Radar Mosaic)

## What this is
The Dipartimento della Protezione Civile (DPC) produces a family of gridded
composite products from Italy's national weather-radar network, all on the same
1 km grid and updated every 5 minutes. This entry covers the whole family:

- **Surface Rainfall Intensity (SRI)**, the ground-level rainfall rate (mm/h)
- **SRT1_adj**, the 1-hour rainfall accumulation adjusted with rain gauges
- **VMI**, Vertical Maximum Intensity (column-maximum reflectivity)
- **CAPPI** reflectivity at seven constant altitudes, 2,000 m to 8,000 m
- **ETM**, Echo Top Map (echo-top height)
- **VIL**, Vertically Integrated Liquid

This entry exists because **Italy is not a member of EUMETNET OPERA**, so the
pan-European OPERA composite has a gap over Italian territory. The DPC mosaic
fills that gap and is technically compatible with OPERA products, so the two can
be combined for complete coverage of continental Europe.

All products are available live with no account from the DPC's own API. Long
analysis-ready (ARCO) Zarr archives are also available: SRI from 2010 (including
anonymous static copies), and the other products from 2018–2022 through a
free-account service.

---

## Who operates it
- **Operator / coordinating programme:** The national radar network is coordinated by the **Dipartimento della Protezione Civile (DPC)**, under the Presidenza del Consiglio dei Ministri; product generation is centralized at DPC's Centro Funzionale Centrale (CFC) via the WIDE (Weather Ingestion Data Engine) processing chain.
- **Country / region:** Italy (peninsula, Sicily, Sardinia, and surrounding seas).
- **Data distributors:**
  - **DPC** (Radar-DPC platform): live products for the whole family.
  - **Agenzia ItaliaMeteo** (MeteoHub, operated with CINECA): SRI only, as GRIB2 and Zarr.
  - **Fondazione Bruno Kessler (FBK):** the ARCO Zarr archives, produced with CINECA, ARPAE Emilia-Romagna and Agenzia ItaliaMeteo under the IT4LIA AI-Factory project, and served through ArcoDataHub, MeteoHub, the ECMWF European Weather Cloud and Zenodo.

---

## Network composition
26 radar systems — 20 C-band and 6 X-band — operated by 13 administrations:
the DPC directly operates 7 C-band and 4 X-band systems (all dual-polarization),
with the remainder run by regional authorities, ENAV (air navigation), and CNMCA
(military meteorology). C-band provides the standard operational surveillance;
the X-band systems add higher-resolution coverage in specific areas. The network
has expanded substantially since 2010.

---

## Products

| Product | Quantity | Units | Archive start (ARCO) | Notes |
|---|---|---|---|---|
| **SRI** | Surface rainfall intensity | mm/h | 2010-01-01 | **Radar-only** in the ARCO archive (variable `RR`, CF `standard_name: rainfall_flux`). Corrected for beam overshooting, bright band and attenuation. |
| **SRT1_adj** | Rainfall accumulated over the previous hour, adjusted with rain gauges | mm | 2018-07-06 | Hourly until 1 July 2020, then a rolling 1-hour total every 5 minutes. |
| **VMI** | Vertical Maximum Intensity: column-maximum reflectivity | dBZ | 2018-01-01 | Whole-dBZ steps. |
| **CAPPI 2, 3, 5 km** | Reflectivity at 2,000, 3,000 and 5,000 m | dBZ | 2018-01-01 | |
| **CAPPI 4 km** | Reflectivity at 4,000 m | dBZ | 2019-11-14 | |
| **CAPPI 6, 7, 8 km** | Reflectivity at 6,000, 7,000 and 8,000 m | dBZ | 2022-06-27 | |
| **ETM** | Echo Top Map: echo-top height | m | 2018-07-06 | |
| **VIL** | Vertically Integrated Liquid | mm | 2018-07-06 | |

The archive start dates are the first slot on each store's time axis (live-verified 2026-12-01).

**Not archived:** Three more products are served live by the DPC API but have no
ARCO archive: gauge-adjusted SRI (SRIadj, which the API serves under the `SRI`
name; see *The DPC API serves gauge-adjusted rainfall*), a probability-of-hail
product (`POH`) and an hourly temperature analysis (`TEMP`).

---

## Data availability
- **Is the data free?** Yes.
- **Is the data downloadable?** Yes.
- **Access tier:**
  - **Open (no account):** live data for every product (DPC API); SRI daily GRIB2 files (MeteoHub); the static SRI archive (ECMWF EWC, Zenodo).
  - **Open with registration** (free self-service account, no approval): the live ARCO archives (ArcoDataHub for all products; MeteoHub `radar.zarr` for SRI) and MeteoHub GRIB2 extractions.
- **Data formats:** GeoTIFF (DPC API), GRIB2 (MeteoHub, SRI only), and Zarr ARCO stores: Zarr v2 for SRI, sharded Zarr v3 for the other products. These channels use **two different grids** (see *Grid and encoding by channel*).
- **Update cadence:** 5 minutes for all products. Historical SRI cadence: 15 min (2010–Jun 2014), 10 min (Jun 2014–Jun 2020), 5 min (Jul 2020 onward). The VMI and CAPPI 2/3/5 km archives are 10-minute until 16 July 2018. SRT1_adj is hourly until 1 July 2020.
- **Latency:** The ARCO stores' `last_valid` attribute and the DPC API's latest product both trail real time by about 5–10 minutes (checked 2026-11-30 and 2026-12-01).

### Live — DPC Radar-DPC API (all products, no account)
Open REST API (GeoTIFF), FTP distribution, and WebSocket notifications. Docs: https://dpc-radar.readthedocs.io. Live-verified 2026-11-30 and 2026-12-01:
- `GET https://radar-api.protezionecivile.it/findLastProductByType?type=<TYPE>` returns the latest timestamp (epoch ms) and period (`PT5M`).
- `POST https://radar-api.protezionecivile.it/downloadProduct` with JSON `{"productType": "<TYPE>", "productDate": <epoch ms>}` returns a JSON object holding a **pre-signed S3 URL valid for 300 seconds** (bucket `s3-prod-dpc-radar`, AWS `eu-south-1`, key `<TYPE>/DD-MM-YYYY-HH-MM.tif`). Fetch the file from that URL.
- The DPC API serves recent data only; for history use the ARCO archives.

**DPC API product names** (each returned a current product on 2026-12-01):

| Product | API `type` |
|---|---|
| SRI | `SRI` |
| SRT1_adj | `SRT1` |
| VMI | `VMI` |
| CAPPI at 2–8 km | `CAPPI_2` … `CAPPI_8` (underscore; `CAPPI2` returns nothing) |
| ETM | `ETM` |
| VIL | `VIL` |
| Probability of hail | `POH` (not archived) |
| Temperature analysis | `TEMP`, hourly (not archived) |

Types that returned no product: `CAPPI1`, `SRT3`, `SRT6`, `SRT12`, `SRT24`, `SRI_ADJ`, `SRT1_ADJ`, `HRD`, `LTG`.

### Live — MeteoHub GRIB2 (SRI only)
- **Daily files, no account** (live-verified 2026-11-30): `GET https://meteohub.agenziaitaliameteo.it/api/datasets/radar_sri_dpc/opendata` lists them, and `GET /api/opendata/{filename}` downloads one. Each file holds one UTC day (288 five-minute fields, ~650–780 MB) and is published at about 02:00 UTC the next day. Only the **7 most recent days** are listed.
- **On-demand extraction, free account:** the extraction archive (`POST /api/data`, same mechanism as the MeteoHub NWP datasets) reaches back to **28 January 2026 08:55 UTC** and is current to within minutes. From then to 2026-11-30 05:00 UTC it holds 87,672 of about 88,080 expected five-minute fields (~0.5% missing). The default account limits (1 GB per request, 1 GB storage, 10 requests per hour) allow about one day per request.

### Archive — ARCO Zarr stores
**SRI** (variable `RR`) has four copies. They are one archive:

| Copy | Access | Live? |
|---|---|---|
| ECMWF European Weather Cloud | **Anonymous** S3 — simplest via the `mlcast-datasets` Python package (an intake catalog from the EUMETNET E-AI programme), or xarray + fsspec | No (static) |
| Zenodo `doi:10.5281/zenodo.18637608` | **Anonymous**, DOI-versioned snapshot | No (static) |
| MeteoHub `https://meteohub.agenziaitaliameteo.it/api/arco/radar.zarr` | Free MeteoHub account + ARCO Access Key (Profile > Integration) | Yes |
| ArcoDataHub `https://api.arcodatahub.com/S3/italian-radar-dpc-sri.zarr` | Free ArcoDataHub account + access key | Yes |

> **The two live SRI copies are the same store.** Checked 2026-12-01: same time axis (3,564,898 slots), the same creation stamp (2025-09-11T11:41:52+02:00), the same `last_valid`, and bit-identical data, NaNs included, at 2015-06-15 12:00, 2026-11-29 00:00 and 2026-11-30 05:00 UTC.

**The other 11 products** are served **only by ArcoDataHub**, one store each:

```
https://api.arcodatahub.com/S3/italian-radar-dpc-{srt1-adj,vmi,etm,vil,cappi2,cappi3,cappi4,cappi5,cappi6,cappi7,cappi8}.zarr
```

Each store's variable is named after its product (`srt1_adj`, `vmi`, `etm`, `vil`, `cappi2` … `cappi8`). These stores are **bit-identical to the DPC API GeoTIFFs** for the same time (every product compared at 2026-12-01 03:00 UTC). In other words, they are the DPC's operational products appended without reprocessing.

**Opening the stores:**
- **xarray:** `xr.open_dataset(f"https://{user}:{key}@<store URL>", engine="zarr", chunks={}, consolidated=True)`, or a Basic-auth `Authorization` header, or `~/.netrc`. URL-encode an `@` in the username (MeteoHub uses an email address). `chunks={}` needs dask installed, and the sharded stores need **`zarr>=3`**. Anonymous requests return HTTP 401.
- **ArcoDataHub accounts:** the access key is shown on the *My datasets* page, and each dataset must be **added to the account** before its store will open.
- **Bulk copies:** the ArcoDataHub gateway serves objects, not listings. Each store publishes a `keys.txt` manifest, refreshed nightly, to drive tools such as `rclone` or `wget`.
- **GDAL:** reads the stores directly (GDAL 3.11 or newer for sharded stores). GDAL addresses time by position, which ArcoDataHub's time-index API gives: `https://arcodatahub.com/datasets/api/time-index/<store>.zarr/?t=YYYY-MM-DDTHH:MM`.

- **New-data notifications:** DPC WebSocket (Radar-DPC platform); MeteoHub scheduled extractions / API.

### Grid and encoding by channel
(live-verified 2026-11-30 and 2026-12-01)

| | Grid | Units | Encoding |
|---|---|---|---|
| **ARCO Zarr, SRI** | Native **Transverse Mercator**, 1200 × 1400 at 1 km (origin 42°N / 12.5°E, WGS 84). `x` −599,500 to 599,500 m, `y` 649,500 to −749,500 m (north first). 2-D `lat`/`lon` auxiliary coordinates. | `RR` in **kg m⁻² h⁻¹** (= mm/h) | Zarr v2, float32, NaN fill. One chunk per timestep covering the full grid, zstd level 9. |
| **ARCO Zarr, other products** | The same Transverse Mercator grid. | See *Products* | Zarr v3, float32, fill −9999. **Sharded:** each shard is one day (288 timesteps), with one inner chunk per timestep, zstd level 0. |
| **DPC API GeoTIFF** | The same Transverse Mercator grid: 1200 × 1400, 1000 m pixels, top-left corner at (−600,000, 650,000) m. | mm/h, mm, dBZ or m | float32, LZW, nodata −9999 |
| **MeteoHub GRIB2** (SRI only) | **Resampled onto a regular lat–lon grid**, 1200 × 1400 points at **0.013297° east–west by 0.009138° north–south**, 35.058724–47.851327°N and 4.519876–20.476801°E, rows south to north (`jScansPositively = 1`). About 11% of the cells lie outside the radar grid's footprint and are always missing. | **kg m⁻² s⁻¹** (multiply by 3600 for mm/h) | Parameter `0.15.17` (`rdpr`, "Precipitation rate from radar"), centre 80, `tablesVersion = 4`, `typeOfProcessedData = an`. 24-bit simple packing with a bitmap (missing value 9999), ~2.4 MB per field. |

> **Two "no data" values in the reflectivity products.** In VMI, CAPPI and ETM, cells outside radar coverage are −9999 (read as NaN by xarray), while cells **inside coverage with no echo are −9998**. On 2026-12-01 03:00 UTC, −9998 made up about 98% of VMI's in-coverage cells. Mask it before computing statistics. VIL and SRT1_adj use 0 for "nothing" instead. The meaning of −9998 is inferred from these counts, not documented (TBD).

> **The GRIB2 grid is not the radar grid.** Its dimensions match the native grid (1200 × 1400), but it is a lat–lon resampling, not a relabelling. Reading the native array as if it were on the GRIB2 lat–lon grid gives almost no correlation (r ≈ 0.45 on a rainy timestep). After resampling the Zarr field onto the GRIB2 grid the two agree closely (r = 0.98, 99.85% agreement on missing cells, 2026-11-29 00:00 UTC). The resampling method is not documented (TBD). The GRIB2's northern edge (47.85°N) also lies beyond the radar grid's (47.57°N), so its outer rows are always empty.

> **The DPC API serves gauge-adjusted rainfall.** The API's `SRT1` GeoTIFF is internally named `SRT_1_adj` and is bit-identical to the ArcoDataHub `srt1-adj` store, which FBK labels as gauge-adjusted. The API's `SRI` GeoTIFF is likewise internally named `SRI_adj`. Unlike every other product, it does **not** match the radar-only ARCO SRI bit for bit: 99.5% of valid cells are identical, but rain-bearing cells differ (r = 0.97, 2026-11-30 05:00 UTC). **Treat the API's `SRI` as gauge-adjusted SRIadj, and the ARCO `RR` as radar-only SRI.** This is inferred from internal file names and data comparisons; the DPC documentation does not say so (TBD).

### Archive completeness
- **SRI:** ~1.04 M timesteps from 2010 to 2025, 98.5% complete (per the dataset paper). **Before 2025, missing scans are left out of the time axis rather than stored as empty fields.** For example, 2014 has about 16,900 gaps longer than its nominal 10-minute step, and 2020 has about 25,900 (partly the July cadence change). Since 1 January 2025 the axis is a regular 5-minute grid with no gaps. Count actual timesteps rather than inferring completeness from the axis.
- **SRT1_adj:** gaps in the time axis in every year (e.g. 494 in 2025, 5 in 2026 to 1 December).
- **VMI, CAPPI, ETM, VIL:** regular 5-minute axes with no gaps since mid-2018 (2019 for CAPPI 4 km, 2022 for CAPPI 6–8 km). How many of those slots hold all-missing fields was not checked (TBD).
- All the live stores are **pre-allocated to 2049-12-31 23:55**. The root attribute `last_valid` marks the true end.

- **Licence:** **CC BY-SA 4.0** (ShareAlike) for every product and channel. Attribution owed to the Dipartimento della Protezione Civile (data source) and, for the ARCO archives, Fondazione Bruno Kessler (processing; attribution string `FBK-DPCN`).

---

## Scope note
- **Observation, not forecast.** These are observed radar mosaics — clean fit.
- **Access gate is convenience, not a barrier.** Every product is available live with no account from the DPC API, and the SRI archive is available anonymously from EWC and Zenodo, so the family is unambiguously in scope. The account-based channels (ArcoDataHub, MeteoHub `radar.zarr`, MeteoHub extractions) are free self-service tiers over the same data. They are flagged here as the *gated* doors. They are, however, **the only source of history** for the 11 non-SRI products.
- **Fills the OPERA gap.** Italy is not an OPERA member, so OPERA composites have a gap over Italian territory; this family fills it and is OPERA-compatible.
- **ShareAlike obligation.** CC BY-SA 4.0 carries a ShareAlike requirement (stronger than OPERA's CC BY 4.0) — relevant for anyone redistributing derived products.

---

## Notes
- **Which channel to use.**
  - **Live data for any product:** the DPC API.
  - **SRI history:** EWC or Zenodo for anonymous, reproducible access; a live Zarr copy if you also need recent data.
  - **History of the other products:** ArcoDataHub.
  - **GRIB2 tooling:** MeteoHub, SRI only. Mind the resampled grid.
- **Archive caveats.** The SRI archive holds only the `RR` precipitation rate. Early years (2010–2015) have lower quality and coverage. Source quality flags were not preserved. Mountain shadowing and beam blockage degrade coverage in Alpine and Apennine valleys, and maritime coverage is limited to ~150 km range.
- **ArcoDataHub store history.** The non-SRI stores were created between April and September 2026 (VMI 2026-04-20; CAPPI 2–7 km late July; CAPPI 8 km 2026-08-12; ETM 2026-09-14; VIL 2026-09-22; SRT1_adj 2026-09-24), all at `zarr_dataset_version = 0.1.0`. The SRI store dates from 2025-09-11.
- **Predecessor dataset on MeteoHub.** A separate `radar_dpc` dataset, labelled "NOT OPERATIONAL", holds a frozen SRI archive from **19 October 2020 14:50 UTC to 3 February 2026 09:55 UTC**. Its fields are much smaller than those of `radar_sri_dpc` (~130 KB vs ~2.4 MB per field; encoding not examined). It overlaps the start of `radar_sri_dpc` (28 January 2026) by about a week and appears to be its predecessor. Under the catalog's no-retired-datasets rule it is not listed as an access route.
- **Sibling ARCO dataset.** MeteoHub's ARCO catalogue (`/api/arco/datasets`) also lists `ww3.zarr`, an experimental Zarr copy of the WW3 MEDITA wave forecast under the same account and access key. See [WW3 MEDITA](../../../models/wave_models/regional/italy/ww3-medita.md).
- **Data feed vs viewer.** MeteoHub's radar map and the DPC Radar-DPC web viewer are rendered maps; the data feeds are the API/GRIB/Zarr channels above.

---

## Recent version history
- **Apr–Sep 2026 — ARCO archives for the other products published on ArcoDataHub.** VMI, CAPPI 2–8 km, ETM, VIL and SRT1_adj, live and backfilled to 2018–2022 (see *Notes* for the store dates).
- **Feb 2026 — MeteoHub GRIB2 dataset replaced.** `radar_sri_dpc` starts on 28 January 2026 08:55 UTC. The older `radar_dpc` dataset (from October 2020) stops on 3 February 2026 09:55 UTC.
- **2026 — IT-DPC-SRI harmonized ARCO archive published** (2010–2025 static snapshot on Zenodo + anonymous ECMWF EWC access; live version on ArcoDataHub and MeteoHub appended every 5 min).
- **Jun 2022 — CAPPI at 6, 7 and 8 km** begin (archive start 2022-06-27).
- **Jul 2020 — SRI cadence to 5 min**; SRT1_adj moves from hourly to a 5-minute rolling total; raw archival format moved from OPERA BUFR to HDF5/ODIM.
- **~2020 — DPC Radar-DPC open REST API** launched (open-access radar products).
- **Nov 2019 — CAPPI at 4 km** begins (archive start 2019-11-14).
- **Jul 2018 — VMI and CAPPI 2/3/5 km cadence 10 → 5 min** (16 July); the ETM, VIL and SRT1_adj archives begin (6 July).
- **Jan 2018 — VMI and CAPPI 2/3/5 km archives begin**, at 10-minute cadence.
- **Jun 2014 — SRI cadence 15 → 10 min.**
- **2010 — SRI archive start.**

---

## Official documentation
- DPC Radar-DPC platform (API/FTP/WebSocket): https://dpc-radar.readthedocs.io
- MeteoHub (Agenzia ItaliaMeteo): https://meteohub.agenziaitaliameteo.it/ — ARCO guide https://meteohub.agenziaitaliameteo.it/ui/arco-guide?lang=en ; CKAN catalog https://dati.agenziaitaliameteo.it/ ; licenses https://meteohub.agenziaitaliameteo.it/app/license
- Product descriptions (SRI/SRT): https://www.agenziaitaliameteo.it/en/meteorology/observed-data/radar/italy-radar-map/
- IT-DPC-SRI dataset paper (Franch et al. 2026): https://arxiv.org/abs/2602.15088
- Zenodo dataset (DOI): https://doi.org/10.5281/zenodo.18637608
- ArcoDataHub Italian radar collection: https://arcodatahub.com/datasets/collections/italian-radar-dpc/
- ArcoDataHub getting-started guide (xarray, GDAL, bulk copies): https://arcodatahub.com/datasets/getting-started/
