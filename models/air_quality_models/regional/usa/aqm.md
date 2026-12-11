# AQM (Air Quality Model — NAQFC Ozone and PM2.5 Forecast)

## What this model is
The Air Quality Model (AQM) is the primary atmospheric chemistry component of NOAA/NWS's National Air Quality Forecast Capability (NAQFC). It produces operational forecasts of ozone (O3) and fine particulate matter (PM2.5) over the United States, and is the system whose output feeds directly into the EPA's AirNow air quality alerts.

AQM is one of three component prediction systems making up NAQFC — alongside [RAP](../../../nwp_models/regional/usa/rap.md) (operational smoke forecasts) and [HYSPLIT-Dust](./hysplit-dust.md) (operational dust forecasts).

The current operational version is **AQMv7.0.8** (operational 1 October 2024), a wildfire-emissions and bias-correction update to AQMv7, which first became operational on 14 May 2024. No newer version has been announced for operations as of December 2026; AQMv8 is in development (see *Version history*). AQMv7 is a major architectural shift from earlier versions: it transitioned from an offline-coupled GFS-CMAQ chain to a fully online-coupled UFS-based atmosphere-chemistry system embedding CMAQ v5.2.1 within the UFS framework. The earlier offline-coupled architecture (NAM-CMAQ in v5, GFS-CMAQ in v6) is no longer in operational use.

---

## Who runs it
- **Organization:** National Weather Service (NWS) and NOAA, with modeling centres at the National Centers for Environmental Prediction (NCEP) / Environmental Modeling Center (EMC) and the NOAA Air Resources Laboratory (ARL)
- **Country / region:** United States
- **Programme:** Component of the National Air Quality Forecast Capability (NAQFC), a joint NOAA-EPA programme

---

## What area it covers
Since AQMv7 (May 2024), AQM forecasts are run over a **single unified North American domain at 13 km** native resolution, with output regridded to three user-facing product grids:

- **CONUS:** ~5 km grid spacing
- **Alaska:** ~6 km grid spacing
- **Hawaii:** ~2.5 km grid spacing

Earlier versions (AQMv5 and AQMv6) ran three separate domains at ~12 km. The unified-domain design improves consistency at domain boundaries and simplifies long-range transport between regions.

---

## Basic details
- **Model type:** Regional deterministic atmospheric chemistry forecast (online-coupled atmosphere-chemistry, UFS-based)
- **Core model:** CMAQ v5.2.1 (Community Multiscale Air Quality) embedded within UFS
- **Native horizontal resolution:** 13 km unified North American domain
- **Product grid resolutions:** ~5 km (CONUS), ~6 km (AK), ~2.5 km (HI)
- **Vertical levels:** 65
- **Model top:** 0.2 hPa (raised from 60 hPa in earlier versions)
- **Forecast length:** 72 hours
- **Update frequency:** 2× daily (06, 12 UTC)
- **Temporal output resolution:** Hourly
- **Output units:** O3 in ppb; PM2.5 in µg/m³

### Output averaging
To align with U.S. EPA National Ambient Air Quality Standards, AQM provides:
- **Ozone:** 1-hour and 8-hour backward-calculated averages, plus preceding 1-hour and 8-hour maximum values
- **PM2.5:** 1-hour and 24-hour averages, plus 1-hour maximum values
- **Bias-corrected versions:** All O3 and PM2.5 fields are also available as bias-corrected outputs, using the Kalman Filter Analog (KFAN) technique trained against AirNow observational data

---

## Meteorological coupling

### Since 14 May 2024 (AQMv7)
AQM is now a **UFS-based online-coupled atmosphere-chemistry system** — meteorology and chemistry are computed together within the same forecast. The core model components are derived from the community Unified Forecast System (UFS) and from the EPA's CMAQ (Community Multiscale Air Quality) model, version 5.2.1, embedded within the UFS framework.

### Prior to 14 May 2024
AQM used an offline-coupled system where a weather model generated meteorological fields that were then passed into CMAQ:
- **20 July 2021 – 14 May 2024 (AQMv6):** GFS v16 meteorology driving CMAQ v5.3.1 (via the NOAA-EPA Atmosphere–Chemistry Coupler, NACC)
- **Before 20 July 2021 (AQMv5 and earlier):** NAM meteorology driving CMAQ

The transition from offline GFS-CMAQ to online UFS-CMAQ in AQMv7 is the single biggest architectural change in NAQFC history.

---

## Chemistry and aerosols
- **Chemistry model:** CMAQ (Community Multiscale Air Quality) v5.2.1 embedded within UFS
- **Gas-phase mechanism:** CB05 (Carbon Bond 05)
- **Aerosol scheme:** aero6 (modal — Aitken, accumulation and coarse modes)
- **Heterogeneous chemistry:** Including N2O5 hydrolysis with temperature and humidity dependence
- **Inorganic partitioning:** ISORROPIA

---

## Emissions

### AQMv7 (current)
- **Anthropogenic:** EPA National Emissions Inventory (NEI) data
- **Biogenic:** MEGAN (Model of Emissions of Gases and Aerosols from Nature), replacing the older BEIS system used in earlier versions
- **Soil NOx:** Included during springtime (March, April, May)
- **Wildfire:** RAVE (Regional ABI and VIIRS Emissions) data at 0.03° resolution, hourly — replacing daily GBBEPx inputs used in AQMv6. Updated to RAVE v2.0 with NOAA-21 satellite data on 1 October 2024.
- **Fugitive dust:** ARL Fengsha wind-blown dust emission model
- **Point sources:** NEI point source data projected to the current year using DOE projection factors

---

## Data assimilation
AQM itself does not assimilate air quality observations directly. However, the **Kalman Filter Analog (KFAN) bias correction system** uses AirNow observations to correct raw model predictions:
- Applied post-forecast to O3 and PM2.5 outputs
- Trains on historical model forecasts matched to observations at AirNow surface monitoring sites
- Uses NOx, NOy, and O3 as parameters to identify analogs for O3
- Since AQMv7 (May 2024), KFAN is applied over the large unified North American domain with an expanded AirNow observation set

The driving meteorological component (formerly GFS, now UFS) has its own independent data assimilation cycle.

---

## What it provides
- **Surface-level concentrations:**
  - O3 (hourly, 1h and 8h averages, 1h and 8h maxima — raw and bias-corrected)
  - PM2.5 (hourly, 1h and 24h averages, 1h maximum — raw and bias-corrected)
  - Bias-corrected (`_bc`) output is distributed for the CONUS (Grid 227) domain only; Alaska (Grid 198) and Hawaii (Grid 196) are raw-only (verified on both NOMADS and AWS)
- **Supplemental meteorology:** Surface fields consistent with the driving NWP component

For wildfire smoke and dust, AQM does not produce these as primary forecasts — they come from the other NAQFC component models, [RAP](../../../nwp_models/regional/usa/rap.md) (smoke) and [HYSPLIT-Dust](./hysplit-dust.md) (dust).

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **License:** Public domain (U.S. government work; CC0-equivalent)
- **Data format:** GRIB2
- **NOMADS (real-time, rolling window of about two days):** https://nomads.ncep.noaa.gov/pub/data/nccf/com/aqm/prod/ — the same cycles are also served under a version-tagged path, https://nomads.ncep.noaa.gov/pub/data/nccf/com/aqm/v7.0/ (verified December 2026). Use `prod/` for scripts, since the version path will change at the next major upgrade.
- **AWS Open Data / NOAA Open Data Dissemination (NODD) — real-time + archive, via S3 bucket:**
  - Bucket: `noaa-nws-naqfc-pds` (shared with HYSPLIT and RAP-Smoke products under the NAQFC umbrella)
  - Region: `us-east-1`
  - Browse: https://noaa-nws-naqfc-pds.s3.amazonaws.com/index.html
  - CLI: `aws s3 ls --no-sign-request s3://noaa-nws-naqfc-pds/`
- **File organization & domain grids:** Products are distributed on three domain grids — Grid 227 (CONUS), Grid 198 (Alaska), Grid 196 (Hawaii). The channels lay this out differently: NOMADS keeps all three domains in one cycle directory (`aqm.YYYYMMDD/CC/aqm.tCCz.<product>.<grid>.grib2`, date only in the directory name), while AWS splits them into `CS/`, `AK/`, `HI/` folders with the date in each filename (`AQMv7/CS/YYYYMMDD/CC/aqm.tCCz.<product>.YYYYMMDD.227.grib2`). Content is identical between the two.
- **Historical archive:** Available from 1 January 2020 onward, in per-version folders — `AQMv5/` (from 1 January 2020), `AQMv6/`, `AQMv7/` (from 14 May 2024; still updating twice daily as of December 2026). Users should be aware that model physics and resolution differ across this time span; see version history.
- **Supplemental native model output (`AQMv7_suppl/`):** Beyond the operational AQI GRIB2 products above, NOAA distributes the raw native UFS-CMAQ output as NetCDF on the same bucket — hourly 3D dynamics (`dyn.fNNN.nc`) and physics/chemistry (`phy.fNNN.nc`) history files on the native 13 km North American domain (f000–f072), plus the model's emissions inputs (NEXUS, point-source `PT`, and regridded hourly emissions). Same 06/12 UTC cadence; this archive begins 31 March 2025 (shorter than the GRIB2 record). Path: `s3://noaa-nws-naqfc-pds/AQMv7_suppl/YYYYMMDD/CC/`
- **New-data notifications:** AWS SNS topic `arn:aws:sns:us-east-1:709902155096:NewNWSAirQualityObject` (Lambda and SQS protocols)
- **Operational forecast viewer:** https://airquality.weather.gov/

---

## Version history

### Upcoming — AQMv8 (planned, no date)
- **UFS-AQM v8** is the next planned operational upgrade. A community release of UFS-AQM v8 in the UFS Short-Range Weather App contains most of the planned features. No Public Information Statement or SCN has been issued as of December 2026, so content and timing are TBD.

### AQMv7.0.8 — operational 1 October 2024
- RAVE (wildfire emissions) input data updated from v1.3 to v2.0 (incorporating NOAA-21 satellite observations)
- Updated AirNow observational site list for O3 and PM2.5 bias correction
- Mitigation of fugitive dust overprediction
- Improvements to predicted dry deposition velocities

### AQMv7.0.7 — operational 14 May 2024
Major architectural shift:
- Transition from **offline-coupled GFS-CMAQ** to **online-coupled UFS-based** atmosphere-chemistry system embedding CMAQ v5.2.1
- Three separate domains (CONUS, Alaska, Hawaii at ~12 km) replaced by a **single unified North American domain at 13 km** (with product output regridded to domain-specific grids)
- Vertical levels increased from 35 to **65 levels**; model top raised from 60 hPa to **0.2 hPa** (into the mesosphere)
- Fire emissions migrated from daily GBBEPx to real-time hourly **RAVE** data at 0.03° resolution
- Biogenic emissions migrated from BEIS to **MEGAN**
- Soil NOx emissions added for springtime
- KFAN bias correction applied over the unified domain with expanded AirNow data

### AQMv6 — operational 20 July 2021 – 14 May 2024
- CMAQ updated to **EPA v5.3.1** with 2016 NEI emissions
- Meteorological driver changed from **NAM to GFS v16** (offline-coupled via NACC)
- Forecast length extended from **48 to 72 hours** (06 and 12 UTC cycles)
- ARL Fengsha dust model updated with improved threshold velocities by soil type
- BELD v5 for biogenic emissions processing
- Greenness vegetation fraction (GVF) updated daily with 7-day average from NESDIS
- Leaf Area Index (LAI) upgraded from a constant to a climatological field
- GBBEPx wildfire emissions introduced, with plume rise driven by Fire Radiative Power

### AQMv5.1 — operational 18 December 2018
- CMAQ v5.0.2 with 155 chemical species
- NEI 2014v2 emissions
- Unified KFAN bias correction for both O3 and PM2.5
- Alaska and Hawaii domains upgraded to CMAQ v5.0.2

### AQMv5 (initial) — operational June 2017
- CMAQ v5.0.2 CONUS system promoted to operations, replacing earlier CMAQ v4.7.2
- CB05 gas-phase, aero6 aerosol chemistry
- Improved heterogeneous, aqueous, and winter-time reactions
- Dynamic dust boundary conditions from NEMS Global Aerosol Capability (NGAC V2)
- KFAN bias correction introduced

### Earlier history
NAQFC's operational history dates to 2004, initially with a Northeast U.S. forecast domain. The CONUS domain became operational in September 2007; Alaska and Hawaii domains were added later. Across this multi-decade development, AQM has consistently been the ozone and PM2.5 component of the broader capability.

---

## Notes
- The AWS archive spans multiple AQM versions (v5, v6, v7) with different physics, driving models, and domains. Users conducting long-term studies should be aware of the transitions, particularly the major AQMv6 → AQMv7 shift in May 2024 (offline → online coupling, separate → unified domain, vertical-level expansion).
- AQM's outputs feed directly into the **AirNow** air quality index system and the EPA-NOAA joint air quality forecasting program. Public-facing AQI alerts in the U.S. are based in part on AQM guidance.
- AQM does **not** produce smoke or dust forecasts — those are produced by [RAP](../../../nwp_models/regional/usa/rap.md) and [HYSPLIT-Dust](./hysplit-dust.md) respectively, also under the NAQFC umbrella.

---

## Official documentation
- AWS Open Data Registry entry: https://registry.opendata.aws/noaa-nws-naqfc-pds/
- NCEP/EMC AQM change log: https://www.emc.ncep.noaa.gov/mmb/aq/AQChangelog.html
- NOAA OSTI Air Quality program page: https://vlab.noaa.gov/web/osti-modeling/air-quality
- NWS Air Quality Forecast Guidance viewer: https://airquality.weather.gov/
- NCEP AQM Products website: https://www.emc.ncep.noaa.gov/mmb/aq/
- SCN 24-94 (AQMv7.0.8): https://weather.gov/media/notification/pdf_2023_24/scn24-94_aqm_v7.0.8.pdf
- Campbell et al. (2025), Geosci. Model Dev.: https://doi.org/10.5194/gmd-18-1635-2025 — updates and evaluation of the online-coupled AQMv7 within UFS
- UFS-AQM community version (AQMv8 features): https://epic.noaa.gov/ufs-aqm-capability-announcement/
- Campbell et al. (2022), Geosci. Model Dev.: https://doi.org/10.5194/gmd-15-3281-2022 — development and evaluation of NAQFC using GFS v16 (the AQMv6 / NACC-CMAQ system)
