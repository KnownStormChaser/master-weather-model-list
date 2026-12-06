# ERA5

## What this reanalysis is
ERA5 is ECMWF's fifth-generation global reanalysis. It reconstructs the hourly state of the atmosphere, the land surface and ocean waves from **1940 to the present**, by rerunning a fixed 2016 version of ECMWF's forecast model and 4D-Var data assimilation over the full historical observation record. It is a **full-input** reanalysis: it assimilates conventional observations (surface stations, radiosondes, aircraft, ships, buoys) as well as satellite data.

ERA5 is the most widely used reanalysis for general weather and climate work. It is **updated daily, about 5 days behind real time**, and comes with a 10-member ensemble that gives a relative uncertainty estimate. It replaced ERA-Interim, and is itself due to be replaced by ERA6 (see *Relationship to other entries*).

---

## Who runs it
- **Organization:** European Centre for Medium-Range Weather Forecasts (ECMWF)
- **Country / region:** Multinational (European intergovernmental organisation; filed under `eu/`, as for the other ECMWF entries)
- **Programme:** Copernicus Climate Change Service (C3S), implemented by ECMWF on behalf of the European Union; distributed through the Climate Data Store (CDS)

---

## What area it covers
- **Coverage:** Global
- **Domain details:** CDS data is delivered on a regular 0.25° latitude–longitude grid of 1440 × 721 points, running from 90°N to 90°S and 0° to 359.75°E (verified in decoded GRIB, December 2026). Ocean-wave fields are on a coarser grid; see *Basic details*.

---

## Basic details
- **Reanalysis type:** Full-input (conventional + satellite observations) — deterministic reanalysis plus a 10-member ensemble
- **Component:** Atmosphere, with coupled land surface and ocean waves
- **Generation / version:** ERA5 (fifth ECMWF reanalysis generation); a separate rerun, ERA5.1, covers 2000–2006 (see *Production streams and discontinuities*)
- **Period covered:** 1 January 1940 to present (CDS catalogue, checked 5 December 2026: hourly data to 29 November 2026; monthly means to October 2026)
- **Extension:** Ongoing, toward the present
- **Update cadence and latency:** Daily, about 5 days behind real time. Monthly means are added about 5 days after the month ends.
- **Preliminary vs final data:** Recent data is first released as **ERA5T** (initial release), marked `expver=0005` in GRIB. About 2–3 months later it is overwritten by final ERA5, marked `expver=0001`. ECMWF notifies users if the final data differs from ERA5T because a serious flaw was found. Verified in decoded GRIB: 29 November 2026 fields carry `expver=0005` and 1 August 2026 fields carry `expver=0001`. A request spanning the changeover can return both, so pipelines should check `expver`.
- **Horizontal resolution / grid:** Native TL639 spectral truncation (~31 km), reduced Gaussian N320 grid. On the CDS, regridded to 0.25°. Ocean waves: native 0.36°, delivered at 0.5° on the CDS (verified: 720 × 361 grid).
- **Vertical levels:** 137 hybrid sigma–pressure model levels, top at 0.01 hPa. On the CDS, upper-air data comes on **37 pressure levels** from 1000 hPa to 1 hPa (verified in the CDS request form). Model-level data is available through the *Complete ERA5* dataset (MARS access); see *Data availability*.
- **Temporal output resolution:** Hourly (reanalysis); 3-hourly (ensemble)
- **Output aggregation levels:** Hourly fields; monthly means (separate CDS datasets). The CDS also has derived daily-statistics datasets computed from ERA5.
- **Ensemble:** 10-member Ensemble of Data Assimilations (EDA) at TL319 (~63 km, N160), 3-hourly. Members, mean and spread are all downloadable. On the CDS, ensemble fields come at 0.5° (verified for 2 m temperature spread: 720 × 361), and ensemble ocean waves at 1.0°. The spread is a relative, random uncertainty estimate, not an absolute one. Monthly means are not provided for the ensemble mean and spread.

---

## Production system
- **Forecast model:** ECMWF Integrated Forecasting System (IFS), Cycle 41r2 — the operational cycle of 2016, frozen for the whole reanalysis
- **Data assimilation:** 4D-Var with 12-hour windows (09–21 UTC and 21–09 UTC). The land surface uses separate 1D/2D Optimal Interpolation and an Extended Kalman Filter. Model time step 12 minutes (20 minutes for the EDA).
- **Observations assimilated:** Conventional observations plus satellite radiances and other satellite products, as available through the period. The observing system changes greatly over the 1940–present span, so quality is not uniform over time. The ensemble spread is meant to reflect this. (Detailed observation inventory: TBD — see Hersbach et al. 2020.)
- **Lateral boundary conditions:** Not applicable (global)
- **SST / sea ice forcing:** Prescribed from external analyses (datasets vary by period; TBD — see ERA5 data documentation)
- **Land surface:** HTESSEL land surface scheme, coupled to the atmosphere
- **Ocean waves:** ECMWF WAM model, coupled to the atmosphere (24 directions × 30 frequencies in the wave spectra)

---

## Production streams and discontinuities
- **Production streams:** ERA5 was produced in several parallel streams, later joined. The 1940–1978 period is a back extension, released after the main 1979–present record and now served alongside it as one dataset. (Stream boundaries and spin-up overlap: TBD.)
- **Deprecated preliminary back extension:** An earlier preliminary back extension for 1950–1978 was withdrawn because its tropical cyclones were too intense. It was replaced by the final 1940–1978 back extension.
- **ERA5.1 (2000–2006):** ERA5 has a cold bias in the lower stratosphere during 2000–2006. ECMWF reran that period as ERA5.1, marked `expver=0051` in MARS. Users working on the upper troposphere and stratosphere in those years should use ERA5.1. Whether CDS requests return ERA5 or ERA5.1 for this period is not verified here (TBD).
- **Computing system change:** Production moved to ECMWF's Atos system on 23 October 2022 (main reanalysis, from 22 UTC) and 24 October 2022 (ensemble).
- **Known issues:** ECMWF keeps a running list of ERA5 known issues in the *Known issues* section of the data documentation (see *Official documentation*). Check it before relying on a specific field and period.

---

## What it provides
- **Single levels:** 262 variables on the CDS (verified in the request form), covering:
  - surface and near-surface fields (2 m temperature and dewpoint, 10 m and 100 m wind, pressure)
  - precipitation, snow and evaporation
  - radiation and heat fluxes, and mean rates
  - cloud fields
  - lakes, soil and vegetation
  - vertical integrals
  - **43 ocean-wave parameters**
- **Pressure levels:** 16 upper-air variables on 37 levels (temperature, wind components, geopotential, specific and relative humidity, vertical velocity, vorticity, potential vorticity, divergence, ozone, cloud fraction, and cloud liquid, ice, rain and snow water content)
- **Model levels:** the full 137-level atmosphere via *Complete ERA5*
- **Ensemble:** members, mean and spread for both single and pressure levels
- **Monthly means:** single-level and pressure-level monthly averages, including monthly means by hour of day

---

## Data availability
- **Is the data free?** Yes
- **License:** **CC BY 4.0** (attribution required). Verified on the CDS catalogue for all ERA5 datasets checked, December 2026. Free CDS registration and acceptance of the dataset licence are needed before downloading.
- **Is the data downloadable?** Yes
- **Data formats:** GRIB (edition 1 for most CDS parameters; model-level and some newer parameters are GRIB2 only) or NetCDF, chosen per request. Verified: CDS single-level and pressure-level fields decode as GRIB1 with simple packing (16 bits per value).
- **Official download locations (CDS datasets):**
  - Hourly, single levels: https://cds.climate.copernicus.eu/datasets/reanalysis-era5-single-levels (DOI 10.24381/cds.adbb2d47)
  - Hourly, pressure levels: https://cds.climate.copernicus.eu/datasets/reanalysis-era5-pressure-levels (DOI 10.24381/cds.bd0915c6)
  - Monthly means, single levels: https://cds.climate.copernicus.eu/datasets/reanalysis-era5-single-levels-monthly-means (DOI 10.24381/cds.f17050d7)
  - Monthly means, pressure levels: https://cds.climate.copernicus.eu/datasets/reanalysis-era5-pressure-levels-monthly-means (DOI 10.24381/cds.6860a573)
  - Complete ERA5 (native resolution, model levels, MARS access): https://cds.climate.copernicus.eu/datasets/reanalysis-era5-complete (DOI 10.24381/cds.143582cf)
- **Access route notes:**
  - **CDS API:** uses the `cdsapi` Python client with a personal access token from the shared ECMWF account (the same account as the ADS and EWDS). Requests are queued, and large requests are slow. The four main datasets are online "on spinning disk". *Complete ERA5* is retrieved from tape through MARS and is much slower.
  - **Third-party mirrors:** these are redistributions of the same CC BY 4.0 data, not official ECMWF channels, and they follow their own update schedules:
    - **ARCO-ERA5 (Google Cloud, Zarr):** bucket `gcp-public-data-arco-era5`, no account needed. The `ar/full_37-1h-0p25deg-chunk-1.zarr-v3` store is actively updated: its metadata, checked 5 December 2026, shows `last_updated` 2026-12-04, final data to 2026-08-31 and ERA5T to 2026-11-28. Google's own public-dataset page still describes the data as ending in May 2023 and not updated, which is out of date. The older stores in the same bucket are fixed snapshots (e.g., 1959–2022).
    - **NSF NCAR (NetCDF4):** GDEX dataset d633000 (DOI 10.5065/BH6N-5N20) and the AWS bucket `nsf-ncar-era5` (us-west-2, no AWS account needed). These hold the atmospheric 0.25° data, final ERA5 only: on 5 December 2026 the newest month in the bucket was September 2026. GDEX subsetting needs a free login; plain HTTPS download does not.
  - **Point time series:** a CDS time-series dataset (`reanalysis-era5-single-levels-timeseries`) reorganises single-level data for fast extraction at a location. Its catalogue extent ends on 6 December 2024. It is a convenience view of the same data, not a separate product.

---

## Relationship to other entries
- **Predecessor:** ERA-Interim (1979–August 2019), discontinued and not catalogued
- **Successor:** **ERA6**. ECMWF began production in early 2026 on behalf of C3S. It runs at 14 km and adds a coupled ocean (initial conditions from the ORAS6 ocean reanalysis). The first production streams, covering 2007 onward, are expected to be published towards the end of 2027. Not yet catalogued. ERA5 starts in 1940, while ECMWF plans for ERA6 to reach back to at least 1950. Under the repository's reanalysis rules, ERA5 will stay listed alongside ERA6 unless ERA6 eventually starts as early as ERA5 does.
- **Land-only counterpart (not catalogued):** **ERA5-Land** reruns ERA5's land model at 0.1° (~9 km), 1950–present, driven by ERA5 near-surface weather with a lapse-rate correction for elevation. ECMWF states that observations are not used directly in producing it; they only enter indirectly through the ERA5 forcing. That makes it a model-only simulation rather than a reanalysis under this repository's rules, so it has no entry of its own. It is free under CC BY 4.0 on the CDS (`reanalysis-era5-land`, DOI 10.24381/cds.e2161bac) and is widely used for land, hydrology and impact work where ERA5's resolution is too coarse.
- **Other global reanalysis:** [MERRA-2](../usa/merra-2.md), NASA's 50 km reanalysis from 1980, with assimilated aerosols
- **Contrast:** [CORe](../usa/core.md), NOAA's conventional-observation-only reanalysis (1950–present), trades ERA5's satellite-driven detail for steadier long-term trends
- **Operational forecast sibling:** [IFS](../../../../models/nwp_models/global/eu/ifs.md) — ERA5 uses a frozen 2016 IFS cycle (41r2), so the current operational IFS is a much newer and higher-resolution system
- **Downstream:**
  - [CERRA](../../regional/sweden/cerra.md), the 5.5 km European regional reanalysis, takes its lateral boundary conditions from ERA5, and its ensemble from the ERA5 ensemble
  - [COSMO-R6G2](../../regional/germany/cosmo-r6g2.md), DWD's 6 km European regional reanalysis, takes its lateral boundary conditions from ERA5
  - [CARRA2](../../regional/norway/carra2.md), the C3S 2.5 km pan-Arctic regional reanalysis, takes its lateral boundaries and large-scale constraint from ERA5
  - [BARRA2](../../regional/australia/barra2.md), the Bureau of Meteorology's 12 km Australasian regional reanalysis, takes its boundaries from ERA5 (and its ensemble from the ERA5 ensemble)
  - [CaSR](../../regional/canada/casr.md), ECCC's 10 km North American surface and precipitation reanalysis, is driven by ERA5 (from v3) through ECCC's global reforecast system
  - [CERRA-Land](../../../land/regional/france/cerra-land.md) is driven by CERRA, so it depends on ERA5 indirectly. Over Europe it is the catalogued alternative to ERA5-Land, with a gauge-based precipitation analysis
  - [AIFS Single](../../../../models/nwp_models/global/eu/aifs-single.md) is pre-trained on ERA5 (1979–2022) before fine-tuning on operational analyses

---

## Notes
- **Regridded on the CDS.** The CDS datasets are a regridded subset of the full native-resolution ERA5. Native spectral and reduced-Gaussian fields, and all 137 model levels, are only available through *Complete ERA5*.
- **Analysis vs forecast fields.** Some single-level parameters (accumulations, fluxes, maxima, minima, gusts) come from short forecasts rather than the analysis. Their accumulation periods and validity times follow ERA5's own conventions; check the data documentation before summing precipitation or radiation.
- **GRIB Earth radius differs by edition:** 6367.47 km in GRIB1 and 6371.229 km in GRIB2. Mixing editions without accounting for this gives small geolocation differences.
- **`expver` handling.** See *Basic details*. A request that crosses the ERA5T/ERA5 boundary returns both, and some tools (e.g., older xarray/cfgrib setups) add an `expver` dimension that has to be collapsed.
- **Catalogue metadata quirk.** The CDS catalogue record for *Complete ERA5* lists a 1949 start date and an invalid bounding box. The data documentation describes ERA5 as covering 1940 onward, and the hourly datasets' own records match that.

---

## Recent version history
- **2026:** ERA6 production began (successor; see *Relationship to other entries*)
- **23–24 October 2022:** production moved to ECMWF's Atos computing system
- **Final 1940–1978 back extension** released and merged into the main dataset, replacing the deprecated preliminary 1950–1978 back extension (release date TBD)
- **ERA5.1** released for 2000–2006 to correct the lower-stratosphere cold bias (release date TBD)

---

## Official documentation
- ERA5 data documentation (Copernicus Knowledge Base): https://confluence.ecmwf.int/display/CKB/ERA5%3A+data+documentation
- CDS catalogue entry, hourly single levels: https://cds.climate.copernicus.eu/datasets/reanalysis-era5-single-levels
- Hersbach, H. et al. (2020). The ERA5 global reanalysis. *Quarterly Journal of the Royal Meteorological Society*, 146, 1999–2049. https://doi.org/10.1002/qj.3803
- ERA6 production start (ECMWF Newsletter #188): https://www.ecmwf.int/node/38351
- ARCO-ERA5 (Google Research): https://github.com/google-research/arco-era5
- NSF NCAR ERA5 on AWS: https://registry.opendata.aws/nsf-ncar-era5/
