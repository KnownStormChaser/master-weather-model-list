# CERRA-Land

## What this reanalysis is
CERRA-Land is the land-surface component of the Copernicus European Regional ReAnalysis. It reconstructs **soil moisture, soil temperature, snowpack, lakes and surface fluxes over Europe at 5.5 km**, from **September 1984 to the end of 2025**, with updates twice a year.

It is a **surface reanalysis** with two parts:
- **MESCAN**, a daily precipitation analysis that assimilates rain-gauge observations into a first guess from [CERRA](../../../atmosphere/regional/sweden/cerra.md)'s forecast precipitation, by optimal interpolation
- **SURFEX v8.1**, a land-surface model run offline (without feeding back into the atmosphere), driven by that precipitation analysis and by CERRA's near-surface weather

The land-model fields themselves are not adjusted toward observations: they are an open-loop run. Observations reach them through the gauge-based precipitation analysis and CERRA's 2 m temperature and humidity analyses. The assimilation of gauge precipitation is what makes CERRA-Land a reanalysis under this repository's rules, unlike [ERA5](../../../atmosphere/global/eu/era5.md)'s land-only counterpart ERA5-Land, which assimilates nothing itself.

---

## Who runs it
- **Organization:** Météo-France (CNRM), producing CERRA-Land within the C3S regional reanalysis contract led by SMHI
- **Country / region:** France (operator); coverage is Europe
- **Programme:** Copernicus Climate Change Service (C3S), implemented by ECMWF on behalf of the European Union; distributed through the Climate Data Store (CDS)

---

## What area it covers
- **Coverage:** Europe, on the same domain as CERRA
- **Domain details:** Lambert conformal conic grid of 1069 × 1069 points at 5.5 km, identical to CERRA's grid (first point 20.29°N, 17.49°W; verified in decoded GRIB, December 2026). No downscaling is involved because the land model runs on CERRA's own grid and orography. Fields cover the natural land fraction, plus lakes.

---

## Basic details
- **Reanalysis type:** Surface reanalysis — deterministic
- **Component:** Land surface (soil, snow, lakes, surface fluxes), with a daily precipitation analysis
- **Generation / version:** CERRA-Land; the CDS serves two data versions (see *Production streams and discontinuities*)
- **Period covered:** 1 September 1984 to 31 December 2025 (CDS catalogue and request constraints, checked 5 December 2026)
- **Extension:** Ongoing, in batches. A back extension to 1961 is in production alongside CERRA's.
- **Update cadence and latency:** Twice a year, according to C3S. Latency is longer than CERRA's because CERRA-Land waits for the CERRA forcing and the gauge data: at the 5 December 2026 check it ended 31 December 2025, about 11 months behind, while CERRA itself reached 31 August 2026.
- **Preliminary vs final data:** No preliminary stream. Corrected re-runs are published as new data versions rather than replacing data silently.
- **Horizontal resolution / grid:** 5.5 km, 1069 × 1069 Lambert conformal (native, not regridded)
- **Vertical levels:** 14 soil layers; a 12-layer snow model (snow-layer temperature is distributed)
- **Temporal output resolution:** Hourly, organised as 1–3 h forecasts from each 3-hourly time (00, 03, … 21 UTC); the precipitation analysis is daily (24-hour total valid at 06 UTC)
- **Output aggregation levels:** Sub-daily fields; daily precipitation analysis
- **Ensemble:** None

---

## Production system
- **Forecast model:** SURFEX v8.1 land-surface platform, run offline
- **Data assimilation:** Only for precipitation. MESCAN combines CERRA forecast precipitation (first guess) with daily rain-gauge totals by optimal interpolation, giving a 24-hour accumulated precipitation analysis. The land-model state is not itself analysed.
- **Observations assimilated:** Daily (24-hour) rain-gauge precipitation totals; 2 m temperature and humidity observations enter indirectly through CERRA's surface analysis, which supplies those forcing fields
- **Forcing:** 2 m temperature and relative humidity from the CERRA surface analysis; downwelling short- and long-wave radiation, 10 m wind and surface pressure from CERRA forecasts; precipitation from the MESCAN analysis
- **Lateral boundary conditions:** Not applicable (offline land run on CERRA's domain)

---

## Production streams and discontinuities
- **Two data versions on the CDS (since 4 December 2026):**
  - **Version 1** is the data as first published, covering September 1984 to December 2025. It is the default.
  - **Version 2** is a re-run of **May 2021 to July 2025**, made after errors were found in that part of the production.
  - Requests that don't name a version return Version 1, so existing scripts keep getting the original data. **Users working on May 2021 – July 2025 should request `"version": "2"`.**
  - Volumetric wilting point and transpiration stress onset are not available in Version 2.
  - (Verified in the CDS request form, request constraints and dataset message, 5 December 2026.)
  - **The difference is not cosmetic.** A spot check of snow water equivalent at 15 January 2024, 06 UTC +3 h, compared both versions on the same grid. About half the snow-covered points (320,823 of 624,180) differed by more than 0.1 kg/m², with a mean absolute difference of 7.4 kg/m², 1% of points differing by more than 31 kg/m², and a maximum of 155 kg/m² (verified by decoding both files, 5 December 2026).
- **Spin-up at stream joins:** The original production was split into streams. As for CERRA, deep soil layers show spin-up effects at the joins (stream boundaries: TBD).
- **Fewer gauges in the east:** Since 1999, the precipitation analysis has fewer observations east of 50°E, apart from a short spell in early 2012, because report times there moved to 03 UTC instead of 06 UTC. In that region the analysis falls back to CERRA's forecast precipitation.
- **Pause and restart:** The first release ended in April 2021 (per the data user guide) or June 2021 (per C3S). Production restarted after the move to ECMWF's Bologna computer, with C3S planning CERRA-Land to resume in the fourth quarter of 2024 and update twice a year from 2025.
- **Back extension to 1961:** Planned for CERRA, CERRA-EDA and CERRA-Land together. C3S expects data towards the end of 2026; not published as of 5 December 2026.

---

## What it provides
36 variables on the CDS (verified in the request form):
- **Precipitation:** 24-hour total precipitation analysis (MESCAN), and hourly forecast precipitation
- **Snow:** depth, water equivalent, density, albedo, snow-cover fraction, snowmelt, and snow-layer temperature
- **Soil (14 layers):** temperature, volumetric soil moisture, and liquid (non-frozen) soil moisture; wilting point and transpiration stress onset (Version 1 only)
- **Water balance:** evaporation, surface runoff, percolation
- **Energy balance:** latent, sensible and soil heat fluxes; net and downward solar and thermal radiation; albedo, skin temperature, surface roughness
- **Lakes:** depth, mix-layer depth and temperature, bottom and total-layer temperature, ice depth and temperature, shape factor
- **Static fields:** orography, land-sea mask, lake depth

In the CDS request form, only the precipitation analysis (at 06 UTC) and the static fields come under `product_type: analysis`. Everything else is under `forecast`, with lead times of 1, 2 or 3 hours.

---

## Data availability
- **Is the data free?** Yes
- **License:** **CC BY 4.0** (attribution required). Verified on the CDS catalogue, December 2026. Free CDS registration and acceptance of the dataset licence are needed before downloading.
- **Is the data downloadable?** Yes
- **Data formats:** GRIB2 natively; NetCDF4 conversion is offered and labelled experimental in the request form. Verified: fields decode as GRIB2 from centre `lfpw` (Météo-France) with production status 10 (Copernicus regional reanalysis), Lambert conformal grid, simple packing at 24 bits per value.
- **Official download location:**  
  https://cds.climate.copernicus.eu/datasets/reanalysis-cerra-land (DOI 10.24381/cds.a7f3cd0b)
- **Access route notes:**
  - Requests use the `cdsapi` client with the shared ECMWF account token.
  - A request that asks for a land-model variable under `analysis` is rejected as an invalid combination; use `forecast` with a `leadtime_hour`.
  - Name the `version` explicitly for May 2021 – July 2025 (see above).
  - Requests can queue for a long time (tens of minutes for a single field in testing, December 2026).
  - A time-series view (`reanalysis-cerra-land-timeseries`, DOI 10.24381/e86fa03b) is offered for point extraction. It is a convenience view of the same data, not a separate product.

---

## Relationship to other entries
- **Driving reanalysis:** [CERRA](../../../atmosphere/regional/sweden/cerra.md) — provides the near-surface forcing, the precipitation first guess and the grid
- **Global counterpart (not catalogued):** ERA5-Land, a 9 km global land-only replay driven by [ERA5](../../../atmosphere/global/eu/era5.md). It has no observation assimilation of its own, so it is not catalogued; see the ERA5 entry. CERRA-Land's evaluation reports better snow depth than ERA5-Land over Europe.
- **Predecessor (not catalogued):** MESCAN-SURFEX, the land-surface reanalysis from the earlier UERRA project, which CERRA-Land improves on for extreme precipitation and snow (see the UERRA note in the [CERRA](../../../atmosphere/regional/sweden/cerra.md) entry)

---

## Notes
- **Open-loop land model.** Soil and snow fields are model output driven by analysed forcing, not analyses themselves. Their quality depends on the forcing, the model physics and the spin-up, especially for deep soil layers.
- **Daily precipitation timing.** The MESCAN analysis is a 24-hour total valid at 06 UTC, matching the usual climatological gauge day. Hourly precipitation fields come from the forecasts and are not adjusted to the daily analysis in the CDS output (TBD — check the data user guide before combining them).
- **Precipitation analysis encoding.** The daily MESCAN total decodes as an analysis at 06 UTC with step 0, even though it represents the preceding 24 hours, and it covers the whole grid including sea points (verified in decoded GRIB, December 2026). Tools that infer an accumulation window from the GRIB step will get it wrong.
- **Natural land only.** Most land variables represent the natural land fraction of each grid box; urban and sea areas are handled differently. Check the land-sea mask and the documentation's field tables.

---

## Recent version history
- **4 December 2026:** Version 2 published — re-run of May 2021 to July 2025 to correct errors found in the original production; Version 1 stays the default
- **2025–2026:** extended in batches to 31 December 2025 after production resumed
- **2022:** first release on the CDS (published 15 November 2022, per the CDS catalogue), covering September 1984 to spring 2021

---

## Official documentation
- CERRA-Land surface reanalysis data user guide: https://confluence.ecmwf.int/spaces/CKB/pages/278548151/CERRA-Land+surface+reanalysis+Data+User+Guide
- CDS catalogue entry: https://cds.climate.copernicus.eu/datasets/reanalysis-cerra-land
- C3S regional reanalysis for Europe (production status and contract): https://climate.copernicus.eu/regional-reanalysis-europe
- Soci, C. et al. (2016). MESCAN precipitation analysis (cited in the CERRA-Land documentation; full reference TBD)
