# BARRA2 (Bureau of Meteorology Atmospheric high-resolution Regional Reanalysis for Australia, Version 2)

## What this reanalysis is
BARRA2 is the Bureau of Meteorology's regional atmospheric reanalysis for **Australia and the surrounding region** (Australasia: Australia, New Zealand and part of the Maritime Continent), from **January 1979 to the present**. Its core is **BARRA-R2**, a 12 km reanalysis that runs the Met Office Unified Model (UM 11.9) with the JULES land surface model. It assimilates observations with **4D-Var** for the atmosphere and an extended Kalman filter for the land surface, and is driven at its boundaries by [ERA5](../../global/eu/era5.md).

BoM publishes two companion products under the same dataset and DOI:
- **BARRA-RE2**, a 24 km, 22-member ensemble
- **BARRA-C2**, a 4.4 km convection-permitting run over Australia, nested in BARRA-R2

BoM describes both as **"downscaled"**. This entry covers all three as one dataset, but only BARRA-R2's assimilation is documented; see *Production system*. BARRA2 replaced BARRA1 (1990–2019) and is funded by the Australian Climate Service.

---

## Who runs it
- **Organization:** Bureau of Meteorology (BoM)
- **Country / region:** Australia
- **Programme (optional):** Australian Climate Service (ACS); data hosted by the National Computational Infrastructure (NCI) and on the AWS Open Data programme

---

## What area it covers
- **Coverage:** Australasia (CORDEX-Australasia) for BARRA-R2 and BARRA-RE2; Australia only for BARRA-C2
- **Domain details** (verified in NetCDF metadata, December 2026):

| Product | Domain ID | Grid | Size | Latitude | Longitude |
|---|---|---|---|---|---|
| BARRA-R2 | `AUS-11` | 0.11° regular lat-lon | 1082 × 646 | 57.97°S – 12.98°N | 88.48°E – 207.39°E |
| BARRA-RE2 | `AUS-22` | 0.22° regular lat-lon | 531 × 311 | 56.49°S – 11.71°N | 89.53°E – 206.13°E |
| BARRA-C2 | `AUST-04` | 0.04° regular lat-lon | 1298 × 1018 | 45.69°S – 5.01°S | 108.02°E – 159.90°E |

  Convective-parameter subsets are published on Australia-only cut-outs of the R2 and RE2 grids (`AUST-11`, `AUST-22`).

---

## Basic details
- **Reanalysis type:** Full-input regional reanalysis (BARRA-R2), with a downscaled ensemble (BARRA-RE2) and a downscaled convection-permitting run (BARRA-C2)
- **Component:** Atmosphere, with land surface (JULES)
- **Generation / version:** BARRA2, data version `v1` (variable version `v20250528`). Successor to BARRA1 (BARRA-R, 1990–2019).
- **Period covered:** January 1979 to present. On AWS, checked 6 December 2026: January 1979 – January 2026 for all three products (565 monthly files per variable).
- **Extension:** Ongoing, toward the present (BoM: "currently being updated continuously")
- **Update cadence and latency:** BoM processes data monthly: the January 2026 files were created in mid-May 2026, about 3.5 months after the month ended. The AWS copy is refreshed **yearly** (the current batch was uploaded 11–20 July 2026), so on AWS the data runs well behind. The NCI copy may be more current (TBD — NCI's THREDDS service returned errors when checked on 6 December 2026).
- **Preliminary vs final data:** No separate preliminary stream documented
- **Horizontal resolution / grid:**
  - BARRA-R2: 12 km (0.11°)
  - BARRA-RE2: 24 km (0.22°)
  - BARRA-C2: 4.4 km (0.04°)
- **Vertical levels:**
  - Published on 18 pressure levels: 1000, 950, 925, 850, 700, 600, 500, 400, 300, 250, 200, 150, 100, 70, 50, 30, 20 and 10 hPa
  - and at heights of 10, 50, 100, 150, 200, 250 and 1500 m above the surface
  - BARRA-C2 adds 750, 800, 900 and 975 hPa
  - Number of native model levels: TBD
- **Temporal output resolution:**
  - Hourly (all three products)
  - 20-minute fields for BARRA-C2
  - Upper levels and land fields 3-hourly
- **Output aggregation levels:** 1-hourly / 3-hourly, daily and monthly (all published as files)
- **Ensemble:**
  - **BARRA-RE2: 22 members** (labelled `000_0` to `009_1`, plus `ctl_0`/`ctl_1`)
  - It is a time-lagged ensemble forced by and perturbed from the 10 members (plus control) of ERA5's ensemble of data assimilations, with two lagged runs for each
  - All members are stored together in each file along a `realization` dimension (verified)

---

## Production system
- **Forecast model:** Met Office Unified Model — UM 11.9 for BARRA-R2 and RE2, UM 13.0 for BARRA-C2 (verified in file metadata) — with the JULES 6.0 land surface model
- **Data assimilation (BARRA-R2):**
  - 4D-Var for the atmosphere
  - extended Kalman filter for the land surface (BoM notes offline land-surface model runs and assimilation of satellite soil moisture)
- **Data assimilation (BARRA-RE2 and BARRA-C2):** not documented in the sources checked. BoM describes both as downscaled — RE2 "generated with ERA5 perturbations", C2 nested in BARRA-R2. Whether either assimilates observations itself is TBD (see the BARRA2 FAQ and the 2025 system paper).
- **Observations assimilated (BARRA-R2):**
  - conventional observations
  - satellite radiances and atmospheric motion vector winds
  - satellite and ground-based GNSS (radio occultation and zenith total delay)
  - satellite soil moisture
- **Lateral boundary conditions:** [ERA5](../../global/eu/era5.md) (BARRA-R2: ERA5 high-resolution; BARRA-RE2: ERA5 ensemble); BARRA-C2 is nested in BARRA-R2
- **SST / sea ice forcing:** Updated SSTs from ERA5 (BARRA1 used OSTIA); details TBD
- **Land surface:** JULES 6.0

---

## Production streams and discontinuities
- **Quality shift around 2000.** BoM's evaluation reports quality changes around 2000, probably linked to the observing system. It finds no clear negative effect on long-term temperature or rainfall trends at the sites and regions studied.
- **Production streams:** TBD (the 2026 file history shows separate "ONGOING" post-processing suites for R2, RE2 and C2, used for the near-present extension)
- **Known issues:** BoM lists known issues in the BARRA2 FAQ on NCI's documentation site (see *Official documentation*)

---

## What it provides
- **BARRA-R2 (`AUS-11`):** 129 hourly and 186 daily/monthly variables (verified on AWS), including:
  - near-surface temperature (with hourly maximum, minimum and mean), humidity, wind and gusts
  - pressure, precipitation (total, convective, snow), precipitable water
  - cloud cover and water paths, full radiation budget
  - surface fluxes, soil moisture and temperature, snow, runoff
  - mixed-layer height, CAPE and CIN, wet-bulb potential temperatures
  - temperature, humidity, wind, vertical velocity and geopotential on pressure levels and at heights above ground
- **BARRA-RE2 (`AUS-22`):** the same variable set as R2, for all 22 members
- **BARRA-C2 (`AUST-04`):** 209 hourly and 238 daily/monthly variables, including:
  - about 27 convective parameters
  - lightning flash rate, updraft helicity
  - derived radar reflectivity
  - fog fraction
  - 20-minute output for 34 near-surface and radar-like fields
- **Convective-parameter subsets:**
  - over Australia for BARRA-R2 (`AUST-11`): about 100 hourly diagnostics
  - for BARRA-RE2 (`AUST-22`): 15 diagnostics, 3-hourly
- **Fixed fields:** orography and land fraction

---

## Data availability
- **Is the data free?** Yes
- **License:** **CC BY 4.0** (AWS Open Data registry listing; file `license` attributes point to the dataset DOI 10.25914/1x6g-2v48)
- **Is the data downloadable?** Yes — no account needed on AWS
- **Data formats:** NetCDF (CF-1.10, CORDEX-style data reference syntax), one file per variable per month
- **Official download locations:**
  - **AWS Open Data:** `s3://bom-opendata-climate/BARRA2/` (region ap-southeast-2; `aws s3 ls --no-sign-request s3://bom-opendata-climate/BARRA2/`, or over HTTPS at https://bom-opendata-climate.s3.ap-southeast-2.amazonaws.com/BARRA2/). Registry page: https://registry.opendata.aws/australian-bureau-of-meteorology-barra-2/
  - **NCI:** dataset `ob53` (THREDDS catalogue https://thredds.nci.org.au/thredds/catalog/catalogs/ob53/catalog.html; GeoNetwork record https://geonetwork.nci.org.au/geonetwork/srv/eng/catalog.search#/metadata/f9057_2475_0540_0329). NCI's services were unavailable when checked on 6 December 2026.
- **Access route notes:**
  - **Path layout:** `BARRA2/output/reanalysis/<domain>/BOM/ERA5/historical/<hres|eda>/<BARRA-R2|BARRA-RE2|BARRA-C2>/v1/<freq>/<variable>/v20250528/<variable>_<domain>_ERA5_historical_<hres|eda>_BOM_<product>_v1_<freq>_YYYYMM-YYYYMM.nc`
  - **File sizes** (hourly 2 m temperature, one month): about 0.45–0.55 GB for BARRA-R2, about 0.8 GB for BARRA-C2, and about 2.7 GB for BARRA-RE2 (all 22 members). One variable at hourly resolution for the full record is about 270 GB (R2) or 1.5 TB (RE2).
  - **New-data notifications:** an SNS topic announces new objects (`arn:aws:sns:ap-southeast-2:314272288789:bom-opendata-climate-object_created`)
  - **BARRA1 in the same bucket:** BARRA1 (`BARRA/`) is also in the bucket; it is superseded and not catalogued (see *Relationship to other entries*)

---

## Relationship to other entries
- **Predecessor (not catalogued):** BARRA1 (BARRA-R at 12 km, 1990–2019, with convective-scale subdomains around Adelaide, Perth, Sydney and Tasmania), driven by ERA-Interim. It starts later than BARRA2 (1990 vs 1979), so under the repository's start-date rule it is not listed. Its data remains in the same AWS bucket.
- **Driving reanalysis:** [ERA5](../../global/eu/era5.md)
- **Projection sibling (not catalogued):** BARPA, BoM's regional climate projections, which use the same model configuration as BARRA2 (`BARPA/` in the same bucket). They are scenario projections, not reanalysis or forecasts.
- **Other regional reanalyses:** [CERRA](../sweden/cerra.md) (Europe, 5.5 km) and [CaSR](../canada/casr.md) (North America, 10 km)

---

## Notes
- **Which product to use.** BARRA-R2 is the observation-constrained reanalysis. BARRA-RE2 is for uncertainty estimates at lower resolution. BARRA-C2 adds convection-permitting detail over Australia: BoM suggests care with its convective parameters, which are more usually computed from coarser reanalyses that parameterise convection.
- **Ensemble member naming.** RE2 members come in pairs (`_0`, `_1`) per ERA5 ensemble member, reflecting the time-lagged design. Treat them as 22 members, not 11.
- **Regular latitude–longitude grids.** Unlike most regional reanalyses in this section, BARRA2 is delivered on unrotated latitude–longitude grids, which makes it easy to use in GIS tools.

---

## Recent version history
- **July 2026:** AWS copy refreshed to January 2026 (yearly update)
- **2025:** BARRA2 system paper published (*Journal of Southern Hemisphere Earth Systems Science*, 75, ES25032); data version `v20250528` issued
- **BARRA2 replaces BARRA1:** ERA5 boundaries instead of ERA-Interim, 1979 start instead of 1990, newer UM/JULES physics, more observation types

---

## Official documentation
- BoM project page: https://www.bom.gov.au/government-and-industry/research-and-development/research-and-development-projects/atmospheric-reanalysis
- AWS Open Data registry: https://registry.opendata.aws/australian-bureau-of-meteorology-barra-2/
- Dataset DOI (NCI): https://doi.org/10.25914/1x6g-2v48
- BARRA2 FAQs (NCI OPUS): https://opus.nci.org.au/x/mgDADw
- BARRA2 parameter descriptions (NCI OPUS): https://opus.nci.org.au/x/n4IlF
- The Australian regional atmospheric reanalysis system, version 2 – BARRA2 (2025). *Journal of Southern Hemisphere Earth Systems Science*, 75, ES25032. https://doi.org/10.1071/ES25032
