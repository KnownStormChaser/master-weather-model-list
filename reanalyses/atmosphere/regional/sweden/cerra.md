# CERRA (Copernicus European Regional ReAnalysis)

## What this reanalysis is
CERRA is a high-resolution regional reanalysis of the atmosphere over Europe, produced for the Copernicus Climate Change Service (C3S). It runs the HARMONIE-ALADIN limited-area model at **5.5 km** with 3D-Var data assimilation every 3 hours, driven at its boundaries by [ERA5](../../global/eu/era5.md). It covers **September 1984 to the present** and is extended monthly, about 3 months behind real time.

It is a **full-input** reanalysis: it assimilates conventional and satellite observations, and more surface observations than ERA5 does. Compared with global reanalyses, its added value is mainly the finer grid — better terrain, coastlines and surface detail — and the extra surface data. A 10-member ensemble (CERRA-EDA) at 11 km gives an uncertainty estimate and supplies CERRA's background errors.

---

## Who runs it
- **Organization:** Swedish Meteorological and Hydrological Institute (SMHI), which leads the C3S regional reanalysis contract and produces CERRA and CERRA-EDA. MET Norway provides expertise, especially for the back extension, and Météo-France produces the land component ([CERRA-Land](../../../land/regional/france/cerra-land.md)).
- **Country / region:** Sweden (operator); coverage is Europe
- **Programme:** Copernicus Climate Change Service (C3S), implemented by ECMWF on behalf of the European Union; distributed through the Climate Data Store (CDS). Production runs on ECMWF's computers and the data is archived in ECMWF's MARS archive. The current service contract runs from September 2023 to August 2027.

---

## What area it covers
- **Coverage:** Europe and surrounding seas, from northern Africa to beyond northern Scandinavia and east to the Ural Mountains
- **Domain details:** Lambert conformal conic grid of 1069 × 1069 points at 5.5 km spacing, with reference longitude 8°E and standard parallel 50°N. The first grid point is at 20.29°N, 17.49°W (verified in decoded GRIB, December 2026). CERRA-EDA uses a 565 × 565 grid at 11 km whose first point is at 17.61°N, 18.32°W, so the ensemble domain is not a simple subset of the main grid.

---

## Basic details
- **Reanalysis type:** Full-input (conventional + satellite observations) — deterministic reanalysis plus a 10-member ensemble
- **Component:** Atmosphere, with surface fields
- **Generation / version:** CERRA (successor to UERRA-HARMONIE; see *Relationship to other entries*)
- **Period covered:** 1 September 1984 to present (CDS catalogue, checked 5 December 2026: data to 31 August 2026 on single, height, pressure and model levels)
- **Extension:** Ongoing toward the present. A back extension to 1961 is also in production (see *Production streams and discontinuities*).
- **Update cadence and latency:** Monthly updates, at most 3.5 months behind real time according to C3S. On 5 December 2026 the latest data was 31 August 2026, about 3 months behind. Latency depends on the arrival of reprocessed input data such as GNSS radio occultation.
- **Preliminary vs final data:** No separate preliminary stream; each monthly update is final
- **Horizontal resolution / grid:** 5.5 km on a 1069 × 1069 Lambert conformal grid (ensemble: 11 km, 565 × 565). Delivered on the native grid, not regridded.
- **Vertical levels:** 106 hybrid sigma–pressure model levels up to 1 hPa. On the CDS:
  - **29 pressure levels** from 1000 hPa to 1 hPa
  - **11 height levels** from 15 m to 500 m above ground (useful for wind energy)
  - all 106 model levels, for temperature, specific humidity and the wind components only
- **Temporal output resolution:**
  - Analyses every 3 hours (00, 03, … 21 UTC)
  - Forecasts from 00 and 12 UTC run to +30 h: hourly to +6 h, then 3-hourly
  - Forecasts from the other six cycles stop at +6 h
  - Combining analyses and short forecasts gives hourly fields
- **Output aggregation levels:** Sub-daily fields only; no monthly means are published as separate CDS datasets
- **Ensemble:** CERRA-EDA, 10 members (nine with perturbed observations plus one unperturbed control) at 11 km. It produces analyses at 00, 06, 12 and 18 UTC, each with a 6-hour forecast, and its members are downloadable for single, height, pressure and model levels (verified: members 0–9 decode from the single-levels dataset). Its main job is to supply flow-dependent background error statistics to the CERRA 3D-Var.

---

## Production system
- **Forecast model:** HARMONIE-ALADIN, developed within the ACCORD consortium (cycle/version not stated in the user guide: TBD)
- **Data assimilation:** 3D-Var for upper-air observations, eight cycles per day (00, 03, … 21 UTC), with flow-dependent background error covariances estimated from the 10-member CERRA-EDA. Large scales are additionally constrained toward ERA5. Surface observations are assimilated with a separate Optimal Interpolation scheme.
- **Observations assimilated:** Conventional observations, including a larger set of surface observations than global reanalyses use, plus satellite observations; reprocessed GNSS radio occultation is among the inputs. (Detailed instrument list: TBD — see the CERRA documentation and Ridal et al. 2024.)
- **Lateral boundary conditions:** ERA5 for CERRA, and the ERA5 ensemble for CERRA-EDA
- **SST / sea ice forcing:** TBD
- **Land surface:** SURFEX within the HARMONIE system. A separate offline land reanalysis, [CERRA-Land](../../../land/regional/france/cerra-land.md), refines soil moisture, soil temperature and snow using a daily precipitation analysis.

---

## Production streams and discontinuities
- **Production streams:** The original 1984–2021 record was produced in several parallel streams, after spin-up runs from late 2019; real production started early in 2020 and most of it was finished by late summer 2021. Deep soil layers show spin-up effects at the joins between streams. (Stream boundaries: TBD.)
- **Pause and restart:** At first release there was no contract for timely updates, so production stopped at June 2021. The system was then moved to ECMWF's new computer in Bologna and production restarted in May 2024. The July 2021 to September 2024 catch-up period was due by the end of 2024, followed by regular monthly updates.
- **Back extension to 1961:** The current contract includes extending CERRA, CERRA-EDA and CERRA-Land back to 1961. C3S planned production to start in summer 2025, with data available towards the end of 2026. SMHI describes it as running in four streams with one-year spin-up and using the ERA6 observation dataset; an EMS 2026 abstract describes the 1960–1984 production as ongoing. Not published on the CDS as of 5 December 2026 (catalogue start still 1 September 1984).
- **Known issues:** The user guide's history table records, among others, wrong metadata for 10 m wind gust and 2 m maximum/minimum temperature (December 2025) and missing CERRA-EDA parameters (November 2025). See the known-issues section of the user guide before using those fields.
- **Quality over time:** Satellite data was much sparser in the 1980s, so the early years are less accurate than recent ones.

---

## What it provides
- **Single levels:** 39 variables on the CDS (verified in the request form), including:
  - 2 m temperature and relative humidity, 10 m wind speed, direction and gusts
  - mean sea-level and surface pressure
  - total precipitation and snowfall
  - cloud cover (total, low, medium and high)
  - radiation and heat fluxes
  - snow depth, density and water equivalent
  - soil temperature and moisture (top layer)
  - integrated water vapour
  - 2 m maximum and minimum temperature
- **Height levels (15–500 m):** wind speed and direction, temperature, pressure, relative humidity, turbulent kinetic energy, and cloud liquid, ice, rain and snow water content
- **Pressure levels:** 11 variables (temperature, geopotential, wind components, relative humidity, cloud cover, turbulent kinetic energy, and cloud liquid, ice, rain and snow water content)
- **Model levels:** temperature, specific humidity, and u and v wind on all 106 levels
- **Ensemble:** the same dataset families for the 10 CERRA-EDA members
- Some parameters exist only as forecasts (e.g., 10 m gusts, radiative fluxes, precipitation), others as both analysis and forecast

---

## Data availability
- **Is the data free?** Yes
- **License:** **CC BY 4.0** (attribution required). Verified on the CDS catalogue for all CERRA datasets, December 2026. Free CDS registration and acceptance of the dataset licence are needed before downloading.
- **Is the data downloadable?** Yes
- **Data formats:** GRIB2 natively; NetCDF conversion is offered on request. Verified: CERRA fields decode as GRIB2 from centre `eswi` (SMHI) with production status 10 (Copernicus regional reanalysis), Lambert conformal grid, simple packing at 16 bits per value.
- **Official download locations (CDS datasets):**
  - Single levels: https://cds.climate.copernicus.eu/datasets/reanalysis-cerra-single-levels (DOI 10.24381/cds.622a565a)
  - Height levels: https://cds.climate.copernicus.eu/datasets/reanalysis-cerra-height-levels (DOI 10.24381/cds.38b394e6)
  - Pressure levels: https://cds.climate.copernicus.eu/datasets/reanalysis-cerra-pressure-levels (DOI 10.24381/cds.a39ff99f)
  - Model levels: https://cds.climate.copernicus.eu/datasets/reanalysis-cerra-model-levels (DOI 10.24381/cds.7c27fd20)
- **Access route notes:**
  - Requests use the `cdsapi` client with the shared ECMWF account token (the same account as ERA5).
  - Each request picks a `data_type` (`reanalysis` or `ensemble_members`) and a `product_type` (`analysis` or `forecast`, with `leadtime_hour` for forecasts).
  - Requests can queue for a long time: a single ensemble field took over 25 minutes in testing (December 2026).
  - A time-series view of single-level data (`reanalysis-cerra-single-levels-timeseries`, DOI 10.24381/b45bba0e) is offered for fast extraction at a point. It is a convenience view of the same data, not a separate product.

---

## Relationship to other entries
- **Predecessor (not catalogued):** UERRA-HARMONIE, from the EU FP7 UERRA project: 11 km, 65 levels, 1961 to July 2019, and not being extended. It is still on the CDS under CC BY 4.0 (`reanalysis-uerra-europe-*` datasets). Because it starts in 1961 and CERRA currently starts in 1984, it would qualify under the repository's start-date rule for retired reanalyses. It is not catalogued for now because CERRA's back extension to 1961 is expected shortly. Once that is published, both start in 1961 and UERRA drops out.
- **Driving reanalysis:** [ERA5](../../global/eu/era5.md) provides the lateral boundary conditions (and its ensemble those of CERRA-EDA)
- **Land component:** [CERRA-Land](../../../land/regional/france/cerra-land.md) — an offline land-surface reanalysis on the same 5.5 km grid, driven by CERRA with its own daily precipitation analysis
- **Other European regional reanalyses:** [COSMO-R6G2](../germany/cosmo-r6g2.md) (DWD, about 6 km, nudging, ERA5-driven) and the ICON-based [ICON-DREAM](../../global/germany/icon-dream.md) European nest (6.5 km, from 2010)
- **Other regional reanalysis outside Europe:** [BARRA2](../australia/barra2.md) (Australasia, 12 km, 4D-Var)
- **Model family:** HARMONIE-AROME and HARMONIE-ALADIN configurations are run operationally by several European services (e.g., MetCoOp's MEPS); CERRA uses the ALADIN-physics configuration at reanalysis settings

---

## Notes
- **Native Lambert grid.** Unlike ERA5 on the CDS, CERRA is not regridded to latitude–longitude. Most GIS tools read the projection from the GRIB2 header; NetCDF output carries 2D latitude/longitude arrays.
- **Two products per time.** The same parameter can come as an analysis or as a short forecast, and some (precipitation, fluxes, gusts, max/min temperature) are forecast-only. Accumulations and "since previous post-processing" fields follow CERRA's own step conventions (verified: total precipitation decodes as an accumulation over step 0–3 h).
- **Limitations noted by the producer:** less reliable in complex terrain and coastal areas, difficulty with precipitation and absolute extremes, and quality that changes with observation availability over time.
- **Arctic sibling.** C3S also publishes an Arctic regional reanalysis from the same family of HARMONIE-based systems: [CARRA2](../norway/carra2.md) (2.5 km, pan-Arctic, from 1985), which overlaps CERRA over northern Scandinavia, Iceland and the Norwegian Sea.

---

## Recent version history
- **4 December 2026 (CERRA-Land):** re-run of May 2021 – July 2025 published as Version 2 of the land component (see [CERRA-Land](../../../land/regional/france/cerra-land.md))
- **December 2025:** metadata correction for 10 m wind gust and 2 m maximum/minimum temperature (per user guide history)
- **November 2025:** missing CERRA-EDA parameters documented (per user guide history)
- **May 2024:** production resumed on ECMWF's Bologna computer after the June 2021 pause; catch-up to near real time followed
- **2022:** first release on the CDS (single levels published 2 August 2022, per the CDS catalogue)

---

## Official documentation
- CERRA product user guide: https://confluence.ecmwf.int/display/CKB/Copernicus+European+Regional+Reanalysis+%28CERRA%29%3A+product+user+guide
- C3S regional reanalysis for Europe (production status and contract): https://climate.copernicus.eu/regional-reanalysis-europe
- CDS catalogue entry, single levels: https://cds.climate.copernicus.eu/datasets/reanalysis-cerra-single-levels
- Ridal, M. et al. (2024). CERRA, the Copernicus European Regional Reanalysis system (journal and DOI: TBD). Publication record: https://www.knmi.nl/research/publications/cerra-the-copernicus-european-regional-reanalysis-system
