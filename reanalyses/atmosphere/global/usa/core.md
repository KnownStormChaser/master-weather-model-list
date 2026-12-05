# CORe (Conventional Observation Reanalysis)

## What this reanalysis is
CORe is NOAA/NCEP's global atmospheric reanalysis for **climate monitoring**, covering **1950 to the present**. It runs NOAA's FV3 model at C128 (about 0.7°) with 64 levels and an **80-member ensemble Kalman filter**, and is updated daily, about one day behind real time.

It is deliberately **not** a full-input reanalysis. It assimilates only **conventional observations** (surface, radiosonde, aircraft, ship and similar) plus satellite **atmospheric motion vectors (AMVs)**, and no satellite radiances or retrievals. This keeps out the spurious "climate jumps" that appear when new satellites enter a reanalysis, as seen in CFSR. The trade-off is less spatial detail than satellite-heavy reanalyses like [ERA5](../eu/era5.md), in exchange for steadier trends and anomalies.

Since **18 March 2026** it is NCEP's operational climate reanalysis. It replaced the Climate Data Assimilation System (CDAS), the real-time extension of the NCEP/NCAR Reanalysis (R1, 1948 onward), and ended R1's updates.

---

## Who runs it
- **Organization:** NOAA National Weather Service, NCEP. The Climate Prediction Center (CPC) leads the science and maintains the cloud archive, with the Environmental Modeling Center and NOAA's Physical Sciences Laboratory; NCEP Central Operations (NCO) runs it operationally.
- **Country / region:** United States
- **Programme (optional):** NOAA Open Data Dissemination (NODD) for the cloud archive

---

## What area it covers
- **Coverage:** Global
- **Domain details:** Output on a regular Gaussian grid of 512 × 256 points (N128), about 0.70° spacing, from 89.46°N to 89.46°S starting at 0°E (verified in decoded GRIB2, December 2026)

---

## Basic details
- **Reanalysis type:** Conventional-observation-only (plus AMVs) — ensemble reanalysis, with the ensemble mean as the main product
- **Component:** Atmosphere, with land surface
- **Generation / version:** CORe (operational since 18 March 2026, per NWS Service Change Notice 26-12)
- **Period covered:** 1 January 1950 to present. Checked 5 December 2026: cloud 3-hourly files to 4 December 2026 00 UTC; NOMADS cycles to 4 December 2026.
- **Extension:** Ongoing, toward the present
- **Update cadence and latency:** Daily, about one day behind real time. Each cycle folder on NOMADS appears about 27 hours after its nominal time (e.g., the 3 December 00 UTC folder was posted on 4 December at 03:03); the cloud copy follows about a day later. Monthly means are added in the first days of the next month.
- **Preliminary vs final data:** No separate preliminary stream. If CORe is rerun, CPC puts the new analyses on the cloud archive, not on NOMADS.
- **Horizontal resolution / grid:** FV3 cubed-sphere C128 natively; output on a 512 × 256 Gaussian grid (about 0.7°)
- **Vertical levels:** 64 model levels. Output pressure levels:
  - **22 levels** (1000 to 1 hPa) in the ensemble-mean `pgb` files
  - **16 levels** (1000 to 10 hPa) in the per-member `spgb` files
- **Temporal output resolution:** 3-hourly analyses
- **Output aggregation levels:** 3-hourly, daily means and monthly means (cloud archive); 3-hourly only on NOMADS
- **Ensemble:** **80 members**. Members and ensemble statistics are published on NOMADS (last 7 days only); the cloud archive holds the ensemble mean only.

---

## Production system
- **Forecast model:** FV3 (the GFS/UFS dynamical core) at C128 with 64 levels. NCEP describes CORe as a UFS-based system.
- **Data assimilation:** Ensemble Kalman filter with 80 members, cycling every 6 hours, with output every 3 hours (TBD — confirm the analysis window from the CORe configuration document)
- **Observations assimilated:** Conventional observations (surface, upper-air, aircraft, marine) and satellite atmospheric motion vectors. No satellite radiances or retrievals. Restricted observation files (BUFR, diagnostics) are not public.
- **Lateral boundary conditions:** Not applicable (global)
- **SST / sea ice / snow forcing:** Externally produced SST, sea-ice and snow analyses, more modern than those used by R1/CDAS (datasets: TBD). Snow in the pre-satellite period is a documented difficulty.
- **Land surface:** The FV3GFS land surface model (Noah or Noah-MP: TBD); soil fields are in the `flx` output

---

## Production streams and discontinuities
- **Historical record:** The 1950 to near-present record was produced before operational implementation. An earlier prototype phase (1950–2010) used the NCEP spectral model and was replaced by the FV3-based production.
- **Operational switch:** The CDAS-to-CORe change took effect on 18 March 2026, later than the 9 March date in Service Change Notice 26-12. NCEP had approved CORe as operational in September 2024 and kept CDAS running internally for a transition period.
- **Stream boundaries:** TBD
- **Quality over time:** Because CORe uses only conventional observations and AMVs, observation density varies with the historical in-situ network rather than with satellite launches. Southern Hemisphere and ocean areas are less constrained in the early decades.

---

## What it provides
- **`pgb` files (ensemble mean, NCEP post-processor), 436 fields, 48 variables:**
  - on 22 pressure levels: temperature, geopotential height, winds, vertical velocity, humidity, ozone, absolute vorticity, streamfunction, velocity potential
  - mean-sea-level and surface pressure
  - 2 m temperature, humidity and dewpoint; 10 m wind
  - precipitable water, CAPE/CIN and lifted indices
  - tropopause and maximum-wind fields, freezing levels
  - potential-vorticity and isentropic levels, sigma levels
  - ventilation rate and visibility
- **`flx` files (model output), 115 fields, 83 variables:**
  - radiation fluxes (clear-sky and all-sky)
  - latent, sensible and ground heat fluxes
  - precipitation rate and type
  - cloud layers (low, middle, high and convective: cover, top and base)
  - soil temperature and moisture (several layers)
  - snow depth, cover and water equivalent; sea ice concentration and thickness
  - boundary-layer height
  - 2 m maximum and minimum temperature
- **Ensemble (NOMADS only):** per-member `spgb` files (5 variables on 16 pressure levels plus surface pressure), per-member `flx` files, and ensemble-statistics files
- A short-range forecast (`pgb.ensmean.f003`) is also published on NOMADS

---

## Data availability
- **Is the data free?** Yes
- **License:** Public domain (U.S. government work; CC0-equivalent)
- **Is the data downloadable?** Yes — no account needed on either channel
- **Data formats:** GRIB2 (complex packing with spatial differencing, centre `kwbc`), with `.idx` index files for partial (byte-range) downloads (verified December 2026)
- **Official download locations:**
  - NOMADS (last 7 days, members and ensemble statistics): https://nomads.ncep.noaa.gov/pub/data/nccf/com/core/prod/
  - NODD cloud archive (1950–present, ensemble mean, 3-hourly, daily and monthly): https://storage.googleapis.com/noaa-nws-ncep-core/ (Google Cloud bucket `noaa-nws-ncep-core`; Marketplace listing: https://console.cloud.google.com/marketplace/product/noaa-public/noaa-core)
- **Access route notes:**
  - **NOMADS layout:** `core.YYYYMMDD/CC/post/{flx,flx_stats,nceppost,spost,spost_stats}/`. Each 6-hourly cycle folder `CC` holds the analyses valid at CC+3 h and CC+6 h. For example, `core.20261203/18/` holds 21 UTC on 3 December and 00 UTC on 4 December, so the 00 UTC analysis for a date is in the previous date's 18 folder. File names follow NCO conventions and are not unique across days.
  - **Cloud layout:** simplified, unique names:
    - `grib/3hour/{pgb,flx}/YYYY/MM/pgb.YYYYMMDDHH.grb`
    - `grib/day/{pgb,flx}/YYYY/MM/pgb.YYYYMMDD.grb`
    - `grib/month/{pgb,flx}/YYYY/pgb.YYYYMM.grb`
  - **Same data on both channels.** The cloud 3-hourly `pgb`/`flx` files are the NOMADS ensemble-mean files under new names (verified: byte-identical sizes for 3 December 2026 21 UTC).
  - **Download helper.** CPC provides `get_core.py` (in the bucket under `codes/`) for downloading selected fields via the index files.
  - **Partial downloads.** Google Cloud accepts only one byte range per request, so multi-range GRIB tools need adapting. NOMADS also offers a GRIB filter for subsetting.
  - **Possible download quota.** CPC's `get_core.txt` says selecting fields helps "avoid reaching the monthly quota for free downloading". Neither the NODD bucket page nor CPC's archive page states a quota (TBD).
  - **NCAR mirror.** NSF NCAR GDEX also carries CORe (dataset d090004).

---

## Relationship to other entries
- **Replaces (not catalogued):** the NCEP/NCAR Reanalysis (R1) and its real-time extension CDAS, whose updates ended in March 2026. R1's historical data stays available from NOAA PSL and NCAR.
- **Other NCEP reanalysis (not catalogued):** CFSR (1979–2011), the coupled reanalysis behind [CFSv2](../../../../models/long_range_models/global/usa/cfsv2.md). It is a completed reanalysis that is no longer extended, and it is not CORe's predecessor.
- **Other U.S. global reanalysis:** [MERRA-2](./merra-2.md) (NASA, full-input with aerosols, from 1980)
- **Contrast:** [ERA5](../eu/era5.md) assimilates satellite radiances for the best possible atmospheric state at higher resolution. CORe gives that up for temporal homogeneity, which suits climate monitoring.

---

## Notes
- **Ensemble mean is the product.** For most users the ensemble mean is "CORe". Individual members and spread exist, but only the last 7 days of them are public.
- **Numbering quirks in member files.** Member GRIB2 files carry the member index in `perturbationNumber` but leave `numberOfForecastsInEnsemble` as missing (255) rather than 80 (verified December 2026). Don't rely on that header to count members.
- **Look-alike files.** During the transition CPC produced CORe files formatted like the old CDAS (R1) `pgb` and flux files, to ease migration. Their current availability is TBD.
- **Resolution comparisons.** Some third-party copies (e.g., at the NCEP/NCAR Reanalysis 2.5° resolution) exist for comparison with R1. They are derived products, not the native CORe output.

---

## Recent version history
- **18 March 2026:** CORe became operational on NOMADS, replacing CDAS (SCN 26-12, effective date originally 9 March 2026); R1 updates at NOAA PSL ended
- **July–September 2025:** NODD cloud archive populated (bucket files from July 2025); CPC archive page and `get_core.py` published in September 2025
- **24 September 2024:** NCEP Director approved making CORe operational
- **August 2024:** public comment period on replacing CDAS with CORe (PNS 24-52)

---

## Official documentation
- CPC CORe home page: https://www.cpc.ncep.noaa.gov/products/CORe/index.html
- CPC CORe archive page: https://www.cpc.ncep.noaa.gov/products/CORe/archive.html
- NWS Service Change Notice 26-12 (CDAS to CORe): https://www.weather.gov/media/notification/pdf_2026/scn26-12_CDAS_CORe_upgrade.pdf
- NOAA PSL, About CORe: https://psl.noaa.gov/data/coreinfo.html
- `get_core.py` documentation: https://storage.googleapis.com/noaa-nws-ncep-core/codes/get_core.txt
- Ebisuzaki, W. et al. (2020). A Conventional Observation Reanalysis (CORe) for Climate Monitoring. 45th NOAA Climate Diagnostics and Prediction Workshop. https://www.nws.noaa.gov/ost/STIClimateBulletin/45CDPW/45cdpw-WEbisuzaki.pdf
