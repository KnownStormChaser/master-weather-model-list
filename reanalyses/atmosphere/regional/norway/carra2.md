# CARRA2 (Copernicus Arctic Regional ReAnalysis, second generation)

## What this reanalysis is
CARRA2 is the second-generation Copernicus Arctic Regional Reanalysis, produced for the Copernicus Climate Change Service (C3S). It runs the HARMONIE-AROME model (cycle 46h1) at **2.5 km** over a single **pan-Arctic** domain with 3D-Var data assimilation every 3 hours. It is driven at its boundaries by [ERA5](../../global/eu/era5.md), and covers **September 1985 to December 2025**. Monthly near-real-time updates are being set up.

It is a **full-input** reanalysis: it assimilates satellite radiances, atmospheric motion vectors, scatterometer winds and radio occultation, along with conventional and local surface observations from the Nordic countries and Greenland, including non-GTS sources. Its added value over global reanalyses is resolution, local observations and a more detailed surface: a multi-layer snow and soil scheme, satellite-based snow, sea-ice and SST datasets, and glacier albedo.

On the CDS it is listed as **"Pan-Arctic regional reanalysis"** (`reanalysis-pan-carra`), but its own description calls it CARRA2. It replaces the first-generation CARRA (CARRA1, two smaller domains, from September 1990); see *Relationship to other entries*.

---

## Who runs it
- **Organization:** Norwegian Meteorological Institute (MET Norway), leading a consortium with Nordic meteorological institutes (including DMI, SMHI, the Icelandic Met Office and FMI), Météo-France and the Geological Survey of Denmark and Greenland (GEUS)
- **Country / region:** Norway (lead producer); coverage is the Arctic
- **Programme:** Copernicus Climate Change Service (C3S), contract C3S2 361a, implemented by ECMWF on behalf of the European Union; distributed through the Climate Data Store (CDS)

---

## What area it covers
- **Coverage:** The full Arctic — from south of Greenland to south of Alaska, including the entire Arctic Ocean and part of Northern Europe
- **Domain details:** The model runs on 2880 × 2880 points at 2.5 km. Delivered fields are on a **2869 × 2869 polar stereographic grid** (true at 90°N, orientation −30°), with the first grid point at 42.11°N, 71.62°W (verified in decoded GRIB2, December 2026). The domain contains both of CARRA1's areas: spot checks found grid points within about 1 km of Tromsø, Murmansk, southern Novaya Zemlya, Franz Josef Land, Reykjavík, Nuuk and Cape Farewell. It also reaches Oslo, Stockholm, Helsinki, southern Labrador and Anchorage.

---

## Basic details
- **Reanalysis type:** Full-input (conventional + satellite observations) — deterministic
- **Component:** Atmosphere, with land surface, snow and sea-ice surface
- **Generation / version:** CARRA2 (second C3S Arctic regional reanalysis), HARMONIE-AROME cycle 46h1
- **Period covered:** 1 September 1985 to 31 December 2025 (CDS catalogue and request constraints, checked 6 December 2026). Partly released in December 2025 (24 years) and in full on 27 May 2026.
- **Extension:** Planned to continue toward the present. C3S describes monthly quasi-real-time updating as "under implementation", running in parallel with CARRA1 from at least November 2026 until March 2027. Not yet visible on the CDS as of 6 December 2026: data still ends in December 2025.
- **Update cadence and latency:** Monthly once timely updating starts; latency not yet stated (CARRA1's was about two months after the month ends)
- **Preliminary vs final data:** No separate preliminary stream documented
- **Horizontal resolution / grid:** 2.5 km, polar stereographic; 2880 × 2880 model grid, 2869 × 2869 delivered
- **Vertical levels:** 65 model levels (all available on the CDS for 11 variables). Also on the CDS:
  - **20 pressure levels**, 1000 to 50 hPa
  - **18 height levels**, 15 to 3000 m above ground
  - (Verified in the CDS request constraints.)
- **Temporal output resolution:** Analyses every 3 hours (00, 03, … 21 UTC). Forecasts are hourly, from +1 to +3 h after each analysis, and from 00 and 12 UTC up to +18 h. Combined, this gives hourly fields.
- **Output aggregation levels:** Sub-daily (`reanalysis-pan-carra`); daily and monthly averages, extremes and totals (`reanalysis-pan-carra-means`)
- **Ensemble:** None in the main dataset. Uncertainty work is limited to a one-year demonstration: 2 m temperature for 2019, made with a machine-learning (diffusion model) method trained on ERA5 and CARRA2 ensembles.

---

## Production system
- **Forecast model:** HARMONIE-AROME cycle 46h1 with **hydrostatic** dynamics (CARRA1 used non-hydrostatic cycle 40h1.1). Time step 75 s.
- **Data assimilation:**
  - **Upper air:** 3D-Var, cycling every 3 hours. Background errors are seasonal and built from downscaled ERA5 ensemble members.
  - **Surface:** Simplified Extended Kalman Filter, linked to a 12-layer snow and 14-layer soil scheme. CARRA1 used optimal interpolation with a force-restore surface scheme.
- **Observations assimilated:**
  - satellite radiances (ATMS, AMSU-A/B, MHS, IASI, CrIS, MSU)
  - atmospheric motion vectors, scatterometer winds, radio occultation
  - conventional observations, plus local surface data including non-GTS sources and three Greenland observing programmes
- **Lateral boundary conditions:** [ERA5](../../global/eu/era5.md), which also provides large-scale constraint
- **SST / sea ice / snow:** CryoClim snow, sea-ice and SST datasets; glacier albedo; GLO-90 orography and SoilGrids soil data
- **Land surface:** Multi-layer diffusive surface scheme (12 snow layers, 14 soil layers) within HARMONIE-AROME's surface platform

---

## Production streams and discontinuities
- **Production streams:** The 40-year record was produced in several streams; stream boundaries are TBD (see the CARRA2 full system documentation)
- **Release in two batches:** 24 years appeared in December 2025 and the rest on 27 May 2026. Data downloaded before May 2026 may cover only part of the period.
- **Known issues:** C3S keeps a known-issues page in the Copernicus Knowledge Base (TBD — link once published for CARRA2; CARRA1's page lists data gaps in its daily and monthly products)

---

## What it provides
75 variables in the request form (verified December 2026):
- **Single levels (58):**
  - 2 m temperature, humidity, maximum and minimum
  - 10 m wind and gusts
  - mean sea-level and surface pressure
  - precipitation (total, rain, snow), evaporation and sublimation
  - cloud cover (total, low, medium, high), cloud base and top, fog
  - radiation fluxes (surface and top of atmosphere, clear-sky and all-sky)
  - sensible and latent heat and momentum fluxes
  - snow depth and water equivalent, snow on sea ice
  - **sea-ice fraction, thickness and surface temperature**; SST
  - skin temperature, roughness, runoff and percolation
  - column water vapour, cloud water and graupel
- **Pressure levels (14 variables):**
  - temperature, humidity, wind, geopotential and vertical velocity
  - cloud cover and condensate (liquid, ice, rain, snow, graupel)
  - potential vorticity, pseudo-adiabatic potential temperature
  - turbulent kinetic energy
- **Height levels (7 variables, 15–3000 m):** temperature, humidity, pressure, wind speed and direction (useful for wind energy)
- **Model levels (11 variables, 65 levels)**
- **Daily and monthly statistics** in a companion dataset

---

## Data availability
- **Is the data free?** Yes
- **License:** **CC BY 4.0** (attribution required; verified on the CDS catalogue, December 2026). Free CDS registration and acceptance of the dataset licence are needed before downloading.
- **Is the data downloadable?** Yes
- **Data formats:** GRIB or NetCDF, chosen per request. Verified: GRIB2 from centre `enmi` (MET Norway) with production status 10 (Copernicus regional reanalysis), simple packing at 16 bits per value.
- **Official download locations:**
  - Sub-daily data: https://cds.climate.copernicus.eu/datasets/reanalysis-pan-carra (DOI 10.24381/f5effe24)
  - Daily and monthly data: https://cds.climate.copernicus.eu/datasets/reanalysis-pan-carra-means (DOI 10.24381/b19380d8)
- **Access route notes:**
  - All level types are in one dataset: each request names a `level_type` (`single_levels`, `pressure_levels`, `height_levels`, `model_levels`) and a `product_type` (`analysis`, or `forecast` with `leadtime_hour`). CARRA1 used separate datasets per level type.
  - Requests use the `cdsapi` client with the shared ECMWF account token.
  - The domain is large (about 8.2 million points per field), so long requests can be slow and large; a single field took a few minutes in the CDS queue in testing (December 2026).

---

## Relationship to other entries
- **Predecessor (not catalogued):** CARRA1, the first C3S Arctic regional reanalysis (released 2020). HARMONIE-AROME cycle 40h1.1, 2.5 km, two domains (West and East), September 1990 onward, also CC BY 4.0 on the CDS (`reanalysis-carra-single-levels`, `-pressure-levels`, `-height-levels`, `-model-levels`, `-means`).
  - CARRA1 is still updated monthly (to September 2026 at the last check) but **stays in production only until March 2027** and will not be extended after that.
  - Since CARRA2 starts earlier (1985 vs 1990), CARRA1 is not catalogued under the repository's start-date rule.
  - CARRA1 users should note that the CDS added a corrected **Version 2** of CARRA1 for 2 April – 31 October 2024 on 27 November 2026, with Version 1 still the default.
- **Driving reanalysis:** [ERA5](../../global/eu/era5.md)
- **European sibling:** [CERRA](../sweden/cerra.md), the C3S European regional reanalysis (5.5 km, HARMONIE-ALADIN, from 1984). The CARRA2 and CERRA domains overlap over northern Scandinavia, Iceland and the Norwegian Sea.
- **Operational forecast family:** HARMONIE-AROME is the forecasting system behind MetCoOp's [MEPS](../../../../models/nwp_models/regional/norway/meps.md) and other Nordic operational models. CARRA2 adapts it for reanalysis.

---

## Notes
- **Hydrostatic at 2.5 km.** CARRA2 switched to hydrostatic dynamics, a deliberate choice for the pan-Arctic configuration, unlike CARRA1 and operational HARMONIE-AROME. Users comparing CARRA1 and CARRA2 over steep Greenland terrain should keep this in mind.
- **Shorter long forecasts.** CARRA2 forecasts from 00 and 12 UTC reach 18 hours, compared with 30 hours in CARRA1.
- **Dataset naming.** The CDS dataset ID says "pan-carra", while the documentation and the dataset description say "CARRA2". Both refer to this product.

---

## Recent version history
- **27 May 2026:** full 1985–2025 record released on the CDS
- **10 December 2025:** first release (24 years) on the CDS
- **November 2026 – March 2027 (planned):** monthly updating in parallel with CARRA1, after which CARRA1 stops

---

## Official documentation
- CDS dataset (sub-daily): https://cds.climate.copernicus.eu/datasets/reanalysis-pan-carra
- CDS dataset (daily and monthly): https://cds.climate.copernicus.eu/datasets/reanalysis-pan-carra-means
- CARRA2 full system documentation: https://confluence.ecmwf.int/display/CKB/Copernicus+pan-Arctic+Regional+Reanalysis+%28CARRA2%29%3A+Full+system+documentation
- C3S Arctic regional reanalysis service: https://climate.copernicus.eu/copernicus-arctic-regional-reanalysis-service
- CARRA2 development and dataset overview (CARRA2 User Workshop, 10 June 2026): https://climate.copernicus.eu/sites/default/files/custom-uploads/CARRA2-UW/presentations/2-CARRA2workshop-10Jun2026_HaraldSchyberg-v1.pdf
