# DPC SRI (Italian National Radar Composite — Surface Rainfall Intensity)

## What this is
The Surface Rainfall Intensity (SRI) product is the ground-level precipitation
estimate from Italy's national weather-radar mosaic, produced by the Dipartimento
della Protezione Civile (DPC). It is a gridded, observational precipitation
product (mm/h) covering the Italian peninsula, major islands, and surrounding
seas at 1 km resolution, updated every 5 minutes in the current configuration.

This entry exists because **Italy is not a member of EUMETNET OPERA**, so the
pan-European OPERA composite has a gap over Italian territory. The DPC SRI mosaic
fills that gap and is technically compatible with OPERA products, so the two can
be combined for complete coverage of continental Europe. The product is available
both as an operational live feed (from the DPC's own platform and via MeteoHub)
and as a harmonized 16-year Analysis-Ready Cloud-Optimized (ARCO) Zarr archive
covering 2010 to present.

---

## Who operates it
- **Operator / coordinating programme:** The national radar network is coordinated by the **Dipartimento della Protezione Civile (DPC)**, under the Presidenza del Consiglio dei Ministri; product generation is centralized at DPC's Centro Funzionale Centrale (CFC) via the WIDE (Weather Ingestion Data Engine) processing chain.
- **Country / region:** Italy (peninsula, Sicily, Sardinia, and surrounding seas).
- **Data distributor:** DPC (Radar-DPC platform); **Agenzia ItaliaMeteo** (MeteoHub, operated with CINECA). The harmonized 2010–present ARCO archive was produced by **Fondazione Bruno Kessler (FBK)** with CINECA, ARPAE Emilia-Romagna, and Agenzia ItaliaMeteo, under the IT4LIA AI-Factory project.

---

## Network composition
26 radar systems — 20 C-band and 6 X-band — operated by 13 administrations:
the DPC directly operates 7 C-band and 4 X-band systems (all dual-polarization),
with the remainder run by regional authorities, ENAV (air navigation), and CNMCA
(military meteorology). C-band provides the standard operational surveillance;
the X-band systems add higher-resolution coverage in specific areas. The network
has expanded substantially since 2010. The national mosaic is delivered on a
1200 × 1400 grid at 1 km resolution in a Transverse Mercator projection (origin
42°N, central meridian 12.5°E, WGS 84), spanning roughly 35–48°N and 5–20°E.

---

## Products
This entry focuses on **SRI**, but the national mosaic generates several projected
gridded products:

- **Surface Rainfall Intensity (SRI)** — ground-level precipitation intensity (mm/h) derived from radar reflectivity, with corrections for beam overshooting, bright-band effects, and attenuation. **Radar-only** (no gauge fusion). 5-minute cadence (current); 1 km. This is the variable in the ARCO archive (stored as `RR`, precipitation rate, mm/h = kg m⁻² h⁻¹, float32, CF `standard_name: rainfall_flux`).
- **SRIadj** — the gauge-adjusted version of SRI (radar + national rain-gauge network). Not included in the ARCO archive.
- **SRT (Surface Rainfall Total)** — hourly cumulative precipitation, integrating radar with rain gauges; 5-minute update.
- **VMI** (vertical maximum indicator) and **CAPPI** (constant-altitude PPI, 2–8 km spaced by 1 km) — reflectivity-based mosaic products.

---

## Data availability
- **Is the data free?** Yes. Live data is available with no account from the DPC API and from MeteoHub's daily GRIB2 files, and the harmonized archive with no account from ECMWF EWC and Zenodo. Only MeteoHub's on-demand GRIB extraction and the two live Zarr copies (MeteoHub `radar.zarr`, ArcoDataHub) need a free self-service account.
- **Is the data downloadable?** Yes.
- **Access tier:** Open (no account) for both live and archive data. Open with registration for MeteoHub extractions and the live Zarr copies.
- **Data formats:** GeoTIFF (DPC API), GRIB2 (MeteoHub `radar_sri_dpc`), and Zarr v2 ARCO (the 2010–present archive). The three use **two different grids** (see *Grid and encoding by channel* below). Historical raw source was OPERA BUFR (to mid-2020) then HDF5/ODIM.
- **Update cadence:** 5 minutes (current SRI). Historical temporal resolution: 15 min (2010–Jun 2014), 10 min (Jun 2014–Jun 2020), 5 min (Jul 2020 onward).
- **Primary access:**
  - *Operational / live:*
    - **DPC Radar-DPC platform:** open REST API (GeoTIFF), FTP distribution, and WebSocket notifications. Docs: https://dpc-radar.readthedocs.io. **No account** (live-verified 2026-11-30):
      - `GET https://radar-api.protezionecivile.it/findLastProductByType?type=SRI` returns the latest timestamp (epoch ms) and period (`PT5M`).
      - `POST https://radar-api.protezionecivile.it/downloadProduct` with JSON `{"productType": "SRI", "productDate": <epoch ms>}` returns a JSON object holding a **pre-signed S3 URL valid for 300 seconds** (bucket `s3-prod-dpc-radar`, AWS `eu-south-1`, key `SRI/DD-MM-YYYY-HH-MM.tif`). Fetch the file from that URL.
    - **MeteoHub `radar_sri_dpc`** (GRIB2), two routes:
      - **Daily files, no account** (live-verified 2026-11-30): `GET https://meteohub.agenziaitaliameteo.it/api/datasets/radar_sri_dpc/opendata` lists them, and `GET /api/opendata/{filename}` downloads one. Each file holds one UTC day (288 five-minute fields, ~650–780 MB) and is published at about 02:00 UTC the next day. Only the **7 most recent days** are listed.
      - **On-demand extraction, free account:** the extraction archive (`POST /api/data`, same mechanism as the MeteoHub NWP datasets) reaches back to **28 January 2026 08:55 UTC** and is current to within minutes. The default account limits (1 GB per request, 1 GB storage, 10 requests per hour) allow about one day per request.
  - *Harmonized ARCO archive (2010–present, variable `RR`):*
    - **ECMWF European Weather Cloud** (S3-compatible, **anonymous, no authentication**) — simplest via the `mlcast-datasets` Python package (an intake catalog from the EUMETNET E-AI programme), or directly with xarray + fsspec.
    - **Zenodo** — static, DOI-versioned Zarr snapshot for reproducibility: `doi:10.5281/zenodo.18637608` (open download).
    - **ArcoDataHub** (https://arcodatahub.com) — continuously updated live version (new timesteps appended every 5 min; time axis prefilled to 2050; check the `last_valid` attribute). Requires an account and API key: `https://<user>:<key>@api.arcodatahub.com/S3/<dataset>.zarr`.
    - **MeteoHub `radar.zarr`** (the MeteoARCO "Italian Radar DPC SRI Archive") — the **live** version, at `https://meteohub.agenziaitaliameteo.it/api/arco/radar.zarr`. Requires a free MeteoHub account and a self-generated ARCO Access Key (Profile > Integration); unauthenticated requests return HTTP 401. Open with inline credentials — `xr.open_dataset(f"https://{email}:{access_key}@meteohub.agenziaitaliameteo.it/api/arco/radar.zarr", engine="zarr", chunks={}, consolidated=True)` (URL-encode the `@` in the email; `chunks={}` needs dask installed) — or a Basic-auth `Authorization` header. The exact URL is available via the "Copy ARCO Data URL" button on MeteoHub's ARCO Datasets page. Live-verified 2026-11-30:
      - The time axis has **3,564,898 slots** running from 2010-01-01 00:00 to 2049-12-31 23:55. The root attribute `last_valid` marks the true end; it read `2026-11-30T05:00` at about 05:07 UTC, so the store is current to within minutes.
      - The slot spacing follows the historical cadence (15 min, then 10 min, then 5 min; see *Update cadence*). Missing observations are therefore NaN fields at fixed slots, not gaps in the time axis.
      - The dataset is versioned `zarr_dataset_version = 0.1.0` and was created on 2025-09-11.
- **New-data notifications:** DPC WebSocket (Radar-DPC platform); MeteoHub scheduled extractions / API.
- **Archive depth:**
  - **Harmonized archive:** 2010-01-01 to present (~1.04 M timesteps, 98.5% complete).
  - **DPC API:** serves primarily recent data.
  - **MeteoHub GRIB2:** the no-account daily files cover the last 7 days. The account-based extraction archive starts at **2026-01-28 08:55 UTC**, and from then to 2026-11-30 05:00 UTC it holds 87,672 of about 88,080 expected five-minute fields (~0.5% missing).
- **Grid and encoding by channel** (live-verified 2026-11-30):

| | Grid | Units | Encoding |
|---|---|---|---|
| **Zarr (`radar.zarr`)** | Native **Transverse Mercator**, 1200 × 1400 at 1 km (origin 42°N / 12.5°E, WGS 84). `x` −599,500 to 599,500 m, `y` 649,500 to −749,500 m (north first). 2-D `lat`/`lon` auxiliary coordinates. | `RR` in **kg m⁻² h⁻¹** (= mm/h) | float32, NaN fill. One chunk per timestep covering the full grid, zstd level 9. |
| **DPC API GeoTIFF** | The same Transverse Mercator grid: 1200 × 1400, 1000 m pixels, top-left corner at (−600,000, 650,000) m. | mm/h | float32, LZW, nodata −9999 |
| **MeteoHub GRIB2** | **Resampled onto a regular lat–lon grid**, 1200 × 1400 points at **0.013297° east–west by 0.009138° north–south**, 35.058724–47.851327°N and 4.519876–20.476801°E, rows south to north (`jScansPositively = 1`). About 11% of the cells lie outside the radar grid's footprint and are always missing. | **kg m⁻² s⁻¹** (multiply by 3600 for mm/h) | Parameter `0.15.17` (`rdpr`, "Precipitation rate from radar"), centre 80, `tablesVersion = 4`, `typeOfProcessedData = an`. 24-bit simple packing with a bitmap (missing value 9999), ~2.4 MB per field. |

> **The GRIB2 grid is not the radar grid.** Its dimensions match the native grid (1200 × 1400), but it is a lat–lon resampling, not a relabelling. Reading the native array as if it were on the GRIB2 lat–lon grid gives almost no correlation (r ≈ 0.45 on a rainy timestep). After resampling the Zarr field onto the GRIB2 grid the two agree closely (r = 0.98, 99.85% agreement on missing cells, 2026-11-29 00:00 UTC). The resampling method is not documented (TBD). The GRIB2's northern edge (47.85°N) also lies beyond the radar grid's (47.57°N), so its outer rows are always empty.

> **Which product does the DPC API serve?** The GeoTIFF returned for `productType=SRI` carries an internal document name of `/data2/RADAR/TIF/…/SRI_adj/SRI_adj_DD-MM-YYYY_HH-MM.tif`, which points to the **gauge-adjusted** SRIadj rather than radar-only SRI. Compared with the Zarr field for the same time (2026-11-30 05:00 UTC) it is on the same grid and 99.5% of valid cells are identical, but the rain-bearing cells differ (r = 0.97). The API does not accept `SRI_ADJ` as a separate product type. Whether the API's "SRI" is in fact the adjusted product is unconfirmed (TBD).
- **Licence:** **CC BY-SA 4.0** (ShareAlike). Attribution owed to the Dipartimento della Protezione Civile (data source) and, for the harmonized archive, Fondazione Bruno Kessler (processing and harmonization).

---

## Scope note
- **Observation, not forecast.** SRI is an observed surface-rainfall-intensity mosaic — clean fit.
- **Access gate is convenience, not a barrier.** The product has no-account routes for both live data (DPC API, MeteoHub daily GRIB2 files) and the archive (ECMWF EWC, Zenodo), so it is unambiguously in scope. MeteoHub extraction, MeteoHub `radar.zarr` and ArcoDataHub are self-service-account tiers over the same data. They are flagged here as the *gated* doors; the no-account routes are the cleaner catalog targets.
- **Fills the OPERA gap.** Italy is not an OPERA member, so OPERA composites have a gap over Italian territory; this product fills it and is OPERA-compatible.
- **ShareAlike obligation.** CC BY-SA 4.0 carries a ShareAlike requirement (stronger than OPERA's CC BY 4.0) — relevant for anyone redistributing derived products.

---

## Notes
- **Same archive, several doors.** The FBK IT-DPC-SRI archive is served as two *live* copies behind a free self-service account and Access Key — MeteoHub `radar.zarr` and ArcoDataHub, both pre-allocated to 2050 with a `last_valid` marker — and two *static, anonymous* copies: the ECMWF European Weather Cloud store and the DOI-versioned Zenodo snapshot. Prefer EWC or Zenodo for open, reproducible access; use a live copy for near-real-time.
- **SRI vs SRIadj vs SRT.** This entry covers radar-only SRI. SRIadj (gauge-adjusted) and SRT (hourly gauge-integrated total) are separate mosaic products; VMI and CAPPI are also produced.
- **Archive caveats.** The ARCO archive contains only the `RR` precipitation rate — no reflectivity or other radar moments (for those, work directly with DPC archives). Early years (2010–2015) have lower quality and coverage; source quality flags were not preserved; mountain shadowing/beam blockage degrades coverage in Alpine/Apennine valleys; maritime coverage is limited to ~150 km range.
- **Predecessor dataset on MeteoHub.** A separate `radar_dpc` dataset, labelled "NOT OPERATIONAL", holds a frozen SRI archive from **19 October 2020 14:50 UTC to 3 February 2026 09:55 UTC**. Its fields are much smaller than those of `radar_sri_dpc` (~130 KB vs ~2.4 MB per field; encoding not examined). It overlaps the start of `radar_sri_dpc` (28 January 2026) by about a week and appears to be its predecessor. Under the catalog's no-retired-datasets rule it is not listed as an access route.
- **Sibling ARCO dataset.** MeteoHub's ARCO catalogue (`/api/arco/datasets`) also lists `ww3.zarr`, an experimental Zarr copy of the WW3 MEDITA wave forecast under the same account and access key. See [WW3 MEDITA](../../../models/wave_models/regional/italy/ww3-medita.md).
- **Data feed vs viewer.** MeteoHub's radar map and the DPC Radar-DPC web viewer are rendered maps; the data feeds are the API/GRIB/Zarr channels above.

---

## Recent version history
- **Feb 2026 — MeteoHub GRIB2 dataset replaced.** `radar_sri_dpc` starts on 28 January 2026 08:55 UTC. The older `radar_dpc` dataset (from October 2020) stops on 3 February 2026 09:55 UTC.
- **2026 — IT-DPC-SRI harmonized ARCO archive published** (2010–2025 static snapshot on Zenodo + anonymous ECMWF EWC access; live version on ArcoDataHub appended every 5 min).
- **Jul 2020 — SRI cadence to 5 min**; raw archival format moved from OPERA BUFR to HDF5/ODIM.
- **~2020 — DPC Radar-DPC open REST API** launched (open-access radar products).
- **Jun 2014 — cadence 15 → 10 min.**
- **2010 — archive start.**

---

## Official documentation
- DPC Radar-DPC platform (API/FTP/WebSocket): https://dpc-radar.readthedocs.io
- MeteoHub (Agenzia ItaliaMeteo): https://meteohub.agenziaitaliameteo.it/ — ARCO guide https://meteohub.agenziaitaliameteo.it/ui/arco-guide?lang=en ; CKAN catalog https://dati.agenziaitaliameteo.it/ ; licenses https://meteohub.agenziaitaliameteo.it/app/license
- Product descriptions (SRI/SRT): https://www.agenziaitaliameteo.it/en/meteorology/observed-data/radar/italy-radar-map/
- IT-DPC-SRI dataset paper (Franch et al. 2026): https://arxiv.org/abs/2602.15088
- Zenodo dataset (DOI): https://doi.org/10.5281/zenodo.18637608
- ArcoDataHub: https://arcodatahub.com
