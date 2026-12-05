# GEOS-CF (GEOS Composition Forecast)

## What this model is
GEOS-CF is NASA's global atmospheric composition forecast system, run by the Global Modeling and Assimilation Office (GMAO). It couples the GEOS weather model online with the **GEOS-Chem** chemistry module and produces a daily near-real-time analysis plus **5-day forecasts** at 0.25°, from the surface to about 80 km. It forecasts surface air quality (ozone, NO2, CO, SO2, PM2.5 and PM10 with speciation), around 50 tropospheric and stratospheric trace gases and aerosol components, column amounts for satellite comparison, emissions, and, since version 2, CO2 and CH4 from a parallel GOCART carbon module.

GMAO describes GEOS-CF as a research product. Its uses include NASA satellite missions and instrument teams (TEMPO among them), field campaign planning, local and regional air quality forecasting, and environmental health applications. The current system is **GEOS-CF v2**, released in January 2026. It replaced v1, which ran from 2018 and stopped at the start of January 2026.

---

## Who runs it
- **Organization:** NASA Global Modeling and Assimilation Office (GMAO), Goddard Space Flight Center, Greenbelt, Maryland. Runs on and is distributed from the NASA Center for Climate Simulation (NCCS).
- **Country / region:** United States

---

## What area it covers
- **Coverage:** Global
- **Domain details:** Native C360 cubed-sphere grid (~25 km). All output is bilinearly interpolated to a regular **0.25° × 0.25°** grid of 1440 × 721 points, running from −180° to 179.75° and −90° to 90° (verified from file attributes and OPeNDAP DAS, 2026-12-02).

---

## Basic details
- **Model type:** Air quality / atmospheric composition
- **Model system / core:** GEOS AGCM v10.23.0 ("Jason-23_0"; FV3 cubed-sphere core) coupled online with **GEOS-Chem 14.0.0** for chemistry and aerosols, and with **GOCART** for CO2 and CH4. File attribute `source`: `GEOSgcm-v10.23.0+GEOSChem-14.0.0+CoDAS`.
- **Horizontal resolution:** ~25 km native (C360). Published at 0.25° × 0.25°.
- **Vertical levels:** 72 hybrid sigma-pressure model layers. Published as the model surface layer (layer 72, about 130 m deep), as 23 pressure levels (1000, 975, 950, 925, 900, 850, 800, 750, 700, 650, 600, 550, 500, 450, 400, 350, 300, 250, 200, 150, 100, 50, 10 hPa), or as all 72 layers.
- **Model top:** 0.01 hPa (~80 km)
- **Forecast length:** 120 h (5 days), live-verified
- **Update frequency / cycles:** 1× daily, initialized at **09 UTC**. The day's run follows a one-day meteorological replay with ozone assimilation for the previous day.
- **Temporal output resolution:** 15-minute (one collection), hourly (most collections) and 3-hourly (greenhouse gases)
- **Observed publication latency (HTTPS `Last-Modified`, 2026-12-02 run):** first files ~16:22 UTC (T+7 h 20 m), last ~20:36 UTC (T+11 h 36 m). The largest collection, `sat_inst_1hr_glo_L1440x721_v72`, arrives last.

---

## Meteorological driver
- **Driving NWP model:** the GEOS AGCM itself, run inside GEOS-CF. Over the analysis day its meteorology is **replayed** to the **GEOS IT** (GEOS for Instrument Teams) analysis. GEOS IT replaced the GEOS FP-IT system that drove v1. The forecast is then free-running from 09 UTC, with sea surface temperature, sea ice and biomass-burning emissions persisted.
- **Coupling:** Online. Chemistry and meteorology are integrated together on the same grid.
- **Physics note:** v2 changed moist convection from Relaxed Arakawa-Schubert to Grell-Freitas deep convection plus University of Washington shallow cumulus.

---

## Chemistry and aerosols
- **Gas-phase chemical mechanism:** GEOS-Chem 14.0.0 full tropospheric and stratospheric chemistry. Since v1 it has updated isoprene, methanol and aromatic schemes, revised ozone deposition over ocean, snow and ice, and updated tropospheric halogen chemistry (with sea-salt debromination disabled). Halogen species (BrO, OClO, IO) and reactive nitrogen (NOy, HNO3, N2O5, PAN) appear in the output.
- **Number of chemical species:** around 50 gas and aerosol tracers are published in the surface chemistry collection; the full internal count for v2 is TBD.
- **Aerosol treatment:** Bulk mass, GEOS-Chem aerosol mechanism. Dust in 4 size bins (`DST1`–`DST4`), sea salt in accumulation and coarse modes (`SALA`, `SALC`), and hydrophilic/hydrophobic black and organic carbon.
- **Aerosol components represented:** dust, black carbon, organic carbon, sea salt, sulfate, nitrate, ammonium, secondary organic aerosol (simple SOA: `SOAS`, `SOAP`). PM2.5 and PM10 are diagnosed at RH 35% (water included), with PM2.5 split by component.
- **Heterogeneous/aqueous chemistry:** Yes. v2 updates cloud-water pH and the aerosol uptake coefficients for NO2, NO3 and N2O5, and adds sea-salt emission from blowing snow.
- **Greenhouse gases:** a GOCART carbon module runs in parallel and provides CO2 and CH4. CH4 is passed one way to GEOS-Chem, and all aerosol fields come from GEOS-Chem.

---

## Emissions
Handled through HEMCO 3.0.
- **Anthropogenic inventory:** CEDS v2021_v04, monthly, 0.1° (data through 2019). This replaced HTAP 2010 in v1. Aircraft emissions come from the 2019 AEIC monthly climatology.
- **Biogenic emissions:** published as separate `*_bg` emission fields (isoprene, monoterpenes, sesquiterpenes and others). The scheme is MEGAN in v1 (Keller et al., 2021); not restated for v2 (TBD).
- **Wildfire emissions:** **QFED v2.5** near-real-time fire emissions with Andreae (2019) speciated emission factors. They are **persisted through the forecast**.
- **Dust scheme:** Online (4-bin dust emissions published); scheme name TBD.
- **Sea salt scheme:** Online, with a blowing-snow source added in v2.
- **Other sources:** lightning NOx (with flash rate), soil NOx, ship emissions (CO, NOx, SO2, sulfate), volcanic SO2 and sulfate, ocean DMS and halogen species (CH2Br2, CHBr3, CH3I, I2, HOI and others), agricultural NH3. A parameterized CO source in the mesosphere and upper stratosphere comes from CO2 photolysis, with a CMAM climatology upper boundary.
- **Greenhouse gas fluxes (GOCART):** CO2 from MiCASA NRT (biosphere and fires), a machine-learning ocean-flux model (Wanninkhof et al., 2025) and ODIAC 2023 (fossil). CH4 from LPJ EOSIM (wetlands), QFED v2.5r1 (fires), EDGAR 2024 (anthropogenic) and IsoTEM (soil sink).

---

## Data assimilation
- **Assimilates AQ observations:** Yes, for ozone only (new in v2; v1 only nudged stratospheric ozone to GEOS-FP)
- **Observation sources:** stratospheric ozone profiles from Aura **MLS** (v5, above 216 hPa) and total ozone columns, from Aura **OMI** (V003) until 2026-03-03 and from Suomi NPP **OMPS-NM** (v2) since. No tropospheric pollutant, aerosol or surface-network data are assimilated.
- **Method:** GSI, in 6-hourly increments, with GEOS-Chem providing the ozone background. This is run inside the daily replay segment, the source of the "CoDAS" (constituent data assimilation) label in the `source` attribute.

---

## What it provides
Forecasts of atmospheric composition and air quality, including:
- **Surface air quality (model layer 72):** O3, NO2, NO, CO, SO2, HCHO, NH3, PAN, NOy and about 30 VOCs and other gases
- **Particulate matter:** PM2.5 and PM10 (at RH 35%), with PM2.5 split into black carbon, dust, ammonium, nitrate, organic carbon, SOA, sea salt and sulfate; aerosol component mass mixing ratios
- **3D chemistry:** O3, NO2, CO, SO2, HCHO, NOy and speciated PM2.5 on 23 pressure levels; satellite-support fields (including BrO, IO, OClO, glyoxal, HNO2) on 72 model layers
- **Columns:** total, tropospheric and boundary-layer columns of O3, NO2, SO2, CO, HCHO, NH3, PAN, isoprene, glyoxal, formic acid, BrO and IO
- **Aerosol optics:** 550 nm AOD by component (black carbon, dust, organic carbon, sea salt, sulfate-nitrate-ammonium, SOA, polar stratospheric clouds)
- **Emissions:** hourly emission fluxes by species and sector (anthropogenic, biomass burning, biogenic, ship, lightning, soil, volcanic) and lightning flash rate
- **Greenhouse gases:** CO2 and CH4 mixing ratios on 72 layers, XCO2 and XCH4 column averages, and CO2 and CH4 surface fluxes
- **Meteorology:** temperature, winds, humidity, geopotential height, potential vorticity, vertical velocity, PBL height, precipitation, cloud cover, tropopause pressure
- No AQI or other health index is produced.

---

## Data availability
- **Is the data free?** Yes. No account or registration is needed for the HTTPS, OPeNDAP and S3 channels below.
- **License:** Public domain (U.S. government work; CC0-equivalent). This rests on the data.gov catalogue record "GEOS CF (Composition Forecast)", which carries `https://www.usa.gov/government-works`. Google Earth Engine's catalogue describes the data as usable without prior permission under the NASA Data & Information Policy. GMAO's own pages state no licence. They ask that studies cite Keller et al. (2021) and Knowland et al. (2022).
- **Is the data downloadable?** Yes
- **Data formats:** NetCDF-4 (HDF5), CF-1.8. Output is lossy-compressed with NCO bit-rounding: the number of significant digits retained is in each variable's `NumberOfSignificantDigits`/`QuantizeGranularBitRound` attribute, so values are not full float32 precision. Each file holds **one time step**. The S3 copy is Zarr v2 (Blosc-LZ4).
- **Official download location (HTTPS, NCCS data portal):**
  https://portal.nccs.nasa.gov/datashare/gmao/geos-cf/v2/fcst/
  - **Path template:** `Y{YYYY}/M{MM}/D{DD}/`. All files of a run sit in its day folder, with no hour subfolder.
  - **Filename template:** `GEOS.cf.fcst.{collection}.{YYYYMMDD}_09z+{YYYYMMDD}_{HHMM}z.R{n}.nc4`. The first timestamp is the end of the replay/assimilation segment (the forecast start) and the second the valid time. `R0` is the file revision and becomes `R1` and so on if a file is reprocessed. The `+` is URL-encoded as `%2B` in listings.
- **OPeNDAP:**
  https://opendap.nccs.nasa.gov/dods/gmao/geos-cf/v2/fcst/
  - One dataset per collection per run: `{collection}/{collection}.{YYYYMMDD}_09z`, plus `{collection}.latest`.
- **Amazon S3 (Zarr, latest run only):** `s3://smce-geos-cf-public/geos-cf-v2-fcst-latest.zarr/` (anonymous: `https://smce-geos-cf-public.s3.amazonaws.com/geos-cf-v2-fcst-latest.zarr/`)
  - A single store, overwritten each day, holding 41 surface-level and column variables: AQ species, speciated PM2.5, 550 nm AODs, columns and a few met fields. Chunks are 120 time steps × 50 × 50 points, so it suits point time-series extraction.
  - **Updated later than the portal:** at about 05:30 UTC on 2026-12-03 it still held the 2026-12-01 run (`.zmetadata` last modified 2026-12-02 10:35 UTC), although the 2026-12-02 run had been complete on HTTPS since 20:36 UTC.
  - The bucket also holds `geos-cf-v2-ana-latest.zarr` and replay stores (`geos-cf-v2-rpl*.zarr`), as well as v1-era stores without the `v2` prefix.

### Product inventory (live-verified, 2026-12-02 09 UTC run)
Variable counts come from OPeNDAP DDS. File counts are per run, and sizes are HTTPS `Content-Length` for a mid-run file.

| Collection | Content | Levels | Step | Vars | Files | Size per file |
|---|---|---|---|---|---|---|
| `aqc_tavg_1hr_glo_L1440x721_slv` | Core AQ: O3, NO2, CO, SO2, PM2.5, PM10 | surface layer | 1 h avg | 6 | 120 | ~7 MB |
| `chm_tavg_1hr_glo_L1440x721_slv` | Surface chemistry and aerosol components | surface layer | 1 h avg | 52 | 120 | ~65 MB |
| `chm_inst_1hr_glo_L1440x721_p23` | Chemistry on pressure levels | 23 p-levels | 1 h | 15 | 120 | ~341 MB |
| `htf_inst_15mn_glo_L1440x721_slv` | High-frequency surface O3, NO2, CO, SO2, PM2.5, SLP, winds | surface layer | 15 min | 8 | 480 | ~10 MB |
| `xgc_tavg_1hr_glo_L1440x721_slv` | Columns and 550 nm AODs | 2D | 1 h avg | 29 | 120 | ~29 MB |
| `ems_tavg_1hr_glo_L1440x721_slv` | Emissions by species/sector, flash rate | 2D | 1 h avg | 102 | 120 | ~79 MB |
| `ghg_inst_3hr_glo_L1440x721_v72` | CO2, CH4, XCO2, XCH4, fluxes | 72 layers | 3 h | 7 | 40 | ~283 MB |
| `met_tavg_1hr_glo_L1440x721_slv` | Surface meteorology, PBL height, precipitation, cloud | surface layer | 1 h avg | 14 | 120 | ~17 MB |
| `met_inst_1hr_glo_L1440x721_p23` | Meteorology on pressure levels | 23 p-levels | 1 h | 12 | 120 | ~254 MB |
| `sat_inst_1hr_glo_L1440x721_v72` | Satellite-support chemistry and met | 72 layers | 1 h | 21 | 120 | ~792 MB |

- **Run size:** 1,480 files, about 206 GB.
- **Valid times:** hourly time averages run from 09:30 UTC on day 0 to 08:30 UTC on day 5, stamped at the centre of the averaging hour. Hourly instantaneous fields run from 10:00 UTC to 09:00 UTC on day 5, the 15-minute fields from 09:15 UTC, and the 3-hourly greenhouse-gas fields from 12:00 UTC.
- **Forecast-only vs analysis-only collections:** `chm_inst_1hr_*_v72`, `met_inst_1hr_*_v72`, `oxi_inst_1hr_*_v72` and `str_inst_1hr_*_p28` exist only in the analysis (`ana`) stream. The v2.0 file specification also lists `ems_tavg_1hr_glo_L1440x721_slv` as analysis-only, but it **is** published in the forecast stream (live-verified).
- **Retention:**
  - **`aqc_tavg_1hr_glo_L1440x721_slv` is kept permanently.** Its forecast archive starts with the 2025-08-04 run (OPeNDAP from 2025-08-05). There are gaps on 2025-08-06 to 08 and 2025-08-22 to 2025-09-14, and it is continuous from 2025-09-15.
  - **All other forecast collections are kept for about two weeks.** On 2026-12-03 the HTTPS tree held them complete from the 2026-11-17 run (2026-11-16 partly purged), and OPeNDAP listed 17 runs, 2026-11-16 to 2026-12-02.
- **Early-archive quirks:** the August 2025 `aqc` files have no `R#` revision tag, and the 2025-08-04 run has 117 files whose valid times start on 2025-08-03 at 09:30 UTC. From 2025-09-15 onward every run checked has 120 files from 09:30 UTC with `R0`.

---

## Notes
- **Reanalysis counterpart:** GMAO's [MERRA-2](../../../../reanalyses/atmosphere/global/usa/merra-2.md) assimilates satellite aerosol observations from 1980 onward and is the usual long-term aerosol record to compare against.
- **Out-of-scope routes:**
  - **CFAPI** (point extraction) is access-by-request (geos-cf@lists.nasa.gov).
  - **Google Earth Engine** mirrors (`NASA/GEOS-CF/v2/fcst/htf`, `.../tavg1hr`) need a Google account.
  - The **FLUID** viewer (https://fluid.nccs.nasa.gov/cf/) and the **GEOS-CF map tool** are visualization or point-download front ends.
  - The **analysis** stream (`v2/ana/`, from 2025-08-04) is a replay/assimilation product, not a forecast.
- **Greenhouse gases:** GMAO's May 2026 science snapshot said the CO2 and CH4 output was still being evaluated before public release, but `ghg_inst_3hr_glo_L1440x721_v72` is now on the public forecast tree. Whether GMAO considers it released is TBD.
- **v1 vs v2 data record:** GEOS-CF v2 will not be back-processed over the v1 period. GMAO treats v2 as a continuation and supplement to the v1 record rather than a replacement. The two use different collection names, file names and initialization times (v1 forecasts started at 12 UTC), so archives cannot be stacked across the January 2026 change without remapping.
- **Relationship to GEOS-FP:** GEOS-CF uses the same GEOS model family as [GEOS-FP](../../../nwp_models/global/usa/geos-fp.md) but is a separate system. It runs at C360 rather than C720, with GEOS-Chem full chemistry rather than GOCART-2G aerosols, and replays to GEOS IT rather than GEOS-FP.
- **Notices:** GMAO announces production issues and upgrades on the `geos-cf-users` list (subscribe by emailing geos-cf-users-join@lists.nasa.gov) and on its production status page.

---

## Recent version history

### GEOS-CF v2 — released January 2026 (current)
- First forecasts on the public tree with the 2025-08-04 run, initially running alongside v1. The last v1 forecast was the 2026-01-02 12 UTC run.
- GEOS AGCM Icarus-1_0 → v10.23.0, with Grell-Freitas deep and UW shallow convection replacing Relaxed Arakawa-Schubert.
- Meteorological replay GEOS FP-IT → **GEOS IT**.
- **Direct ozone assimilation** added (MLS profiles plus OMI total columns), replacing nudging of stratospheric ozone to GEOS-FP.
- GEOS-Chem 12.0.1 → 14.0.0. Anthropogenic emissions HTAP 2010 → CEDS (base year 2019). Aircraft emissions → AEIC 2019. QFED v2.5 with updated speciation.
- CO2 and CH4 added through a parallel GOCART carbon module.
- Forecast start moved from 12 UTC to 09 UTC.
- New file naming (`GEOS.cf.fcst.…R0.nc4`) and revised collections. The `v36` collections were retired, `mls`/`h35` were folded into the analysis-only `str` collection, and `ghg` and `oxi` were added.
- **2026-03-03:** total-column ozone assimilation switched from Aura OMI to Suomi NPP OMPS-NM.

### GEOS-CF v1 — 2018 to January 2026
- GEOS AGCM Icarus-1_0 with GEOS-Chem 12.0.1, meteorology replayed to GEOS FP-IT, HTAP 2010 anthropogenic emissions, and no composition data assimilation. Data from 2018-01-01. Described in Keller et al. (2021) and Knowland et al. (2022).

---

## Official documentation
- GEOS-CF product page: https://gmao.gsfc.nasa.gov/gmao-products/geos-cf/
- Data access: https://gmao.gsfc.nasa.gov/gmao-products/geos-cf/data-access_geos-cf/
- GMAO Office Note No. 17 (v2.0), *File Specification for GEOS-CF Products* (Wales et al., 2026): https://gmao.gsfc.nasa.gov/media/publications/zbly36ziNFDQeVqPhUoFbmYmvh/GEOS-CF_FileSpecv2.0_3pxfnr7kswi9vec8ug5q1tohm.pdf
- GEOS-CF v2 science snapshot (v1 vs v2 table): https://gmao.gsfc.nasa.gov/science-snapshots/improved-atmospheric-composition-forecasting-in-geos-cf-version-2/
- GEOS-CF v2 release news: https://gmao.gsfc.nasa.gov/news/geos-cf-gets-a-major-upgrade-in-geos-cf-version-2/
- Keller et al. (2021), *Description of the NASA GEOS composition forecast modeling system GEOS-CF v1.0*, JAMES: https://doi.org/10.1029/2020MS002413
- Knowland et al. (2022), *GEOS-CF v1.0: Stratospheric composition*, JAMES: https://doi.org/10.1029/2021MS002852
- data.gov catalogue record (licence): https://catalog.data.gov/dataset/geos-cf-composition-forecast
- Production status: https://gmao.gsfc.nasa.gov/gmao-products/status/
