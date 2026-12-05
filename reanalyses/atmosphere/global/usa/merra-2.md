# MERRA-2 (Modern-Era Retrospective analysis for Research and Applications, Version 2)

## What this reanalysis is
MERRA-2 is NASA's global atmospheric reanalysis, produced by the Global Modeling and Assimilation Office (GMAO) with a fixed 2015 version of the GEOS model (5.12.4) and 3D-Var data assimilation. It covers **January 1980 to the present** at about 50 km (0.625° × 0.5°), and is extended monthly, about three to four weeks behind.

It is a **full-input** reanalysis: it assimilates conventional observations, modern hyperspectral and microwave satellite radiances, and GPS radio occultation. It was also the **first long-term global reanalysis to assimilate satellite aerosol observations**, with aerosols interacting with radiation. It adds observation-corrected precipitation for the land surface and a representation of ice sheets. Its aerosol fields make it a common choice for air-quality and solar-energy work, as well as a general-purpose weather and climate record.

---

## Who runs it
- **Organization:** NASA Global Modeling and Assimilation Office (GMAO), Goddard Space Flight Center. Data is distributed by the Goddard Earth Sciences Data and Information Services Center (GES DISC).
- **Country / region:** United States
- **Programme (optional):** NASA Earth Science Data Systems (Earthdata)

---

## What area it covers
- **Coverage:** Global
- **Domain details:** The model runs on a cubed-sphere grid; data is delivered on a regular 0.625° (longitude) × 0.5° (latitude) grid of 576 × 361 points

---

## Basic details
- **Reanalysis type:** Full-input (conventional + satellite radiances + GPS-RO), with assimilated aerosols — deterministic
- **Component:** Atmosphere, with aerosols, land surface (Catchment model) and ice sheets
- **Generation / version:** MERRA-2, GEOS 5.12.4 (implemented 12 October 2015); successor to the original MERRA
- **Period covered:** 1 January 1980 to present. On GES DISC, checked 5 December 2026: hourly single-level data complete to 31 October 2026, plus 1 November 2026.
- **Extension:** Ongoing, toward the present
- **Update cadence and latency:** Monthly. GMAO says data is "usually available by the 15th of the following month". In practice, the October 2026 files were posted on 24–25 November and the September files on 20 October, so about three to four weeks after the month ends. The first day of each month is posted earlier (e.g., 1 October on 20 October, together with September).
- **Preliminary vs final data:** No separate preliminary stream. Periods with problems have been reprocessed and re-released under a different stream number (see *Production streams and discontinuities*).
- **Horizontal resolution / grid:** About 50 km; output on 0.625° × 0.5° (576 × 361)
- **Vertical levels:** 72 model levels to 0.01 hPa, also interpolated to 42 pressure levels
- **Temporal output resolution:** 2D fields hourly; 3D fields 3-hourly; analysis fields 6-hourly
- **Output aggregation levels:** Hourly / 3-hourly / 6-hourly collections, daily statistics, and monthly means
- **Ensemble:** None

---

## Production system
- **Forecast model:** GEOS 5.12.4 — finite-volume, hydrostatic dynamical core on a cubed-sphere grid; integration time step 900 s
- **Data assimilation:**
  - 3D-Var with first-guess at the appropriate time (FGAT) and variational bias correction, 6-hour windows, four cycles a day
  - Uses the Incremental Analysis Update (IAU) and a global dry-mass constraint
  - Aerosol optical depth is assimilated as well
- **Observations assimilated:** Conventional observations, satellite radiances (including hyperspectral infrared and microwave), GPS radio occultation, and satellite aerosol observations. Full list in McCarty et al. (2016).
- **Lateral boundary conditions:** Not applicable (global)
- **SST / sea ice forcing:** Prescribed from observations (Bosilovich et al. 2015)
- **Land surface:** Catchment land surface model, driven by observation-corrected precipitation except at high latitudes
- **Other forcing:** Greenhouse gases follow RCP4.5; solar input is the NOAA solar spectral irradiance record, extrapolated for recent months

---

## Production streams and discontinuities
- **Production streams.** MERRA-2 was produced in four streams, identified by the number in each file name:
  - `MERRA2_100` — 1980–1991
  - `MERRA2_200` — 1992–2000
  - `MERRA2_300` — 2001–2010
  - `MERRA2_400` — 2011 onward
  - (Stream years verified from June files of 1991, 2001 and 2011 on GES DISC; exact boundaries per the file specification.)
- **Reprocessed periods (`MERRA2_401`).** Some months were rerun after problems were found and carry `MERRA2_401` names instead of `400`. Examples verified in December 2026: September 2020 and June–September 2021. Scripts that hard-code `MERRA2_400` will miss these files.
- **Observing-system changes** — notably the arrival of satellite radiances, AMSU and hyperspectral sounders — affect long-term homogeneity, as for any full-input reanalysis.
- **Known issues:** GMAO keeps an FAQ and documentation pages listing known issues (see *Official documentation*).

---

## What it provides
More than 40 collections. Named `M2` + time type (`T` time-average, `I` instantaneous, `S` statistics) + frequency (1, 3, 6, D, M) + grid/level code (`NX` single level, `NP` pressure levels, `NV`/`NE` model levels) + group:
- **2D, hourly (examples):** single-level diagnostics (`SLV`: 2 m and 10 m temperature, wind and humidity, surface pressure, sea-level pressure, precipitable water), surface fluxes and precipitation (`FLX`), radiation (`RAD`), land (`LND`), ocean surface (`OCN`), aerosols (`AER`, `ADG`), chemistry (`CHM`), cloud (`CSP`), vertically integrated quantities (`INT`), land-forcing (`LFO`)
- **3D, 3-hourly:** assimilated state on pressure and model levels (`ASM`), clouds, moisture, radiation, turbulence, and tendency diagnostics (`ODT`, `QDT`, `TDT`, `UDT`)
- **6-hourly analysis increments and analysed state** (`ANA`)
- **Aerosol and gas mixing ratios** on model levels
- **Daily statistics** (e.g., `M2SDNXSLV`, daily max/min/mean temperature) and **monthly means**

---

## Data availability
- **Is the data free?** Yes
- **License:** No restrictions on use (NASA Earth science open data policy; U.S. government work). GMAO asks users to cite the data as described on its "Citing MERRA-2 Data" page.
- **Is the data downloadable?** Yes — **free NASA Earthdata Login required**. Directory listings on GES DISC are public, but file downloads and OPeNDAP requests redirect to Earthdata Login (verified December 2026). This is free self-registration, as for EUMETSAT or KNMI.
- **Data formats:** NetCDF4 (`.nc4`), roughly 400 MB per day for the hourly single-level collection
- **Official download location:**  
  https://www.earthdata.nasa.gov/data/projects/merra-2/data-access-tools (overview of all access tools)  
  https://goldsmr4.gesdisc.eosdis.nasa.gov/data/MERRA2/ (2D collections)  
  https://goldsmr5.gesdisc.eosdis.nasa.gov/data/MERRA2/ (3D collections)
- **Access route notes:**
  - GES DISC also offers OPeNDAP, subsetting and regridding services, and the data is listed in NASA's Earthdata search.
  - Cloud-hosted copies in NASA Earthdata Cloud: TBD.
  - Directory layout: `/data/MERRA2/<COLLECTION>.5.12.4/YYYY/MM/MERRA2_<stream>.<collection_name>.YYYYMMDD.nc4`.
  - NASA's Earthdata web pages can be slow to load; the GES DISC directories respond much faster.

---

## Relationship to other entries
- **Predecessor (not catalogued):** the original MERRA (1979 to early 2016). It starts one year earlier than MERRA-2, which is too small a gap to list it under the repository's start-date rule.
- **Successor (announced, not yet released):** **MERRA-21C**: about 25 km, hybrid 4D ensemble-variational assimilation, hourly output, an ensemble-based uncertainty estimate, and specialised boundary-layer and Fire Weather Index collections. GMAO lists it as "data release coming soon". It **starts in 1998**, so MERRA-2 (from 1980) would stay listed after MERRA-21C arrives, under the start-date rule.
- **Operational forecast sibling:** [GEOS-FP](../../../../models/nwp_models/global/usa/geos-fp.md), GMAO's near-real-time GEOS analysis and forecast, which uses a much newer GEOS version
- **Aerosol and chemistry sibling:** [GEOS-CF](../../../../models/air_quality_models/global/usa/geos-cf.md), GMAO's composition forecast
- **Downstream:** [GFWED](../../../../models/fire_danger_models/global/usa/gfwed.md) computes its historical Fire Weather Index from MERRA-2 (from 1980)
- **Other global reanalyses:** [ERA5](../eu/era5.md) (higher resolution, from 1940) and [CORe](./core.md) (conventional-only, from 1950)

---

## Notes
- **Aerosols are a distinctive strength.** MERRA-2's assimilated aerosol fields (dust, sea salt, sulphate, black and organic carbon) are widely used. ERA5 does not include them; ECMWF's aerosol reanalysis is the separate CAMS EAC4.
- **Coarser than ERA5.** At about 50 km, MERRA-2 resolves less surface detail than ERA5's 31 km, and much less than the regional reanalyses in this section.
- **The "1st of the month" file.** Each month's first day appears on GES DISC with the previous month's batch, so a listing taken mid-month shows one lonely file for the new month (as on 5 December 2026, when November held only the 1st). That file is not a sign that the month is complete.
- **WMO.** GMAO also publishes MERRA-2 information under the WMO climate reanalysis framework; see the GMAO MERRA-2 pages.

---

## Recent version history
- **Pending:** MERRA-21C announced as the next NASA reanalysis (from 1998; GMAO lists the data release as "coming soon")
- **Reprocessed months:** September 2020 and June–September 2021 were rerun and re-released as `MERRA2_401` (release dates TBD)
- **12 October 2015:** MERRA-2 system (GEOS 5.12.4) implemented

---

## Official documentation
- MERRA-2 overview (GMAO): https://gmao.gsfc.nasa.gov/gmao-products/merra-2/
- System characteristics: https://gmao.gsfc.nasa.gov/gmao-products/merra-2/system-characteristics_merra-2/
- Data access: https://gmao.gsfc.nasa.gov/gmao-products/merra-2/data-access_merra-2/
- Citing MERRA-2 data: https://gmao.gsfc.nasa.gov/gmao-products/merra-2/citing-merra-2-data_merra-2/
- Earthdata access tools: https://www.earthdata.nasa.gov/data/projects/merra-2/data-access-tools
- Gelaro, R. et al. (2017). The Modern-Era Retrospective Analysis for Research and Applications, Version 2 (MERRA-2). *Journal of Climate*, 30, 5419–5454. https://doi.org/10.1175/JCLI-D-16-0758.1
- Bosilovich, M. G., Lucchesi, R. and Suárez, M. (2016). MERRA-2: File Specification. GMAO Office Note No. 9. https://gmao.gsfc.nasa.gov/pubs/docs/Bosilovich785.pdf
- McCarty, W. et al. (2016). MERRA-2 Input Observations: Summary and Assessment. NASA/TM-2016-104606, Vol. 46. https://gmao.gsfc.nasa.gov/pubs/docs/McCarty885.pdf
- MERRA-21C (successor): https://gmao.gsfc.nasa.gov/gmao-products/merra-21c/
