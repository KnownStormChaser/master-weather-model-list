# BAL MFC-NEMO (Baltic Sea Physics Analysis and Forecast)

## What this model is
The Baltic Sea Physics Analysis and Forecast is the operational ocean physics product of the Copernicus Marine **Baltic Monitoring and Forecasting Centre (BAL MFC)**, produced at the **Swedish Meteorological and Hydrological Institute (SMHI)**. It is a NEMO 4.2.1-SI3 configuration at 1 nautical mile, delivered on the model's **native vertical grid** of 56 levels, with data assimilation by **PDAF** — the only ensemble-filter assimilation in the Copernicus Marine regional physics portfolio apart from TOPAZ5.

The system is not a standalone ocean model. NEMO, the ERGOM biogeochemistry (`BALTICSEA_ANALYSISFORECAST_BGC_003_007`), and the BAL MFC wave model ([BALWAM](../../../wave_models/regional/finland/balwam.md)) run as **one coupled production**. The physics and biogeochemistry are online-coupled through FABM, and fields are exchanged both ways with the wave model. Since the **November 2026 upgrade** that wave model is **WAVEWATCH III 7.14**; before then it was WAM 4.7. Up to issue 1.3 the PUM covered the physics and biogeochemistry products together. From issue 1.4 (November 2026) it covers the physics product only.

The official Copernicus Marine product identifier is `BALTICSEA_ANALYSISFORECAST_PHY_003_006`. The PUM calls the configuration **BAL MFC-NEMO**. The current model version is **`NEMO 4.2.1-SI3 – ERGOM_v202611`** (November 2026 upgrade), and every dataset carries the version tag `_202611`. There is no shorter operational name.

> **November 2026 upgrade (24 November 2026).** The upgrade brought new EMODnet (2020) bathymetry, a switch of the wave partner from WAM to WAVEWATCH III, new sea-ice drift variables (`usi`/`vsi`), and new `processing_status` and `forecast_reference_time` variables. Every dataset was re-versioned to `_202611`. The archive now starts 2 November 2024, so data older than that is no longer on the Marine Data Store. The product page description has been updated and now correctly describes the 9-day twice-daily forecast.

*Live-verified 2026-11-30 with the Copernicus Marine Toolbox (catalogue, native file listings, and ARCO Zarr metadata). Previously verified 2026-08-25.*

---

## Who runs it
- **Production Unit:** Swedish Meteorological and Hydrological Institute (**SMHI**), Sweden — the PUM states production is performed at SMHI, and the Copernicus Marine producer of record is "SMHI (Sweden)"
- **Country:** Sweden; domain covers multi-national Baltic and transition waters
- **Programme or coordinating body:** Copernicus Marine Service — Baltic Monitoring and Forecasting Centre (BAL MFC), a consortium whose model configuration is tuned collectively. PUM contributors span SMHI, BSH, and DMI.
- **Model provenance:** ERGOM originates at IOW (Germany) and was extended at BSH; the NEMO configuration is tuned within the BAL MFC consortium
- **Role in any larger system:** supplies lateral boundary conditions to [NEMO-EST](../../regional/estonia/nemo-est.md); supplies ice concentration, surface currents and sea level anomalies to the BAL MFC wave product ([BALWAM](../../../wave_models/regional/finland/balwam.md), WAVEWATCH III since November 2026), which returns Stokes drift

---

## What area it covers
- **Coverage:** Baltic Sea, Gulf of Bothnia, Gulf of Finland, Gulf of Riga, Baltic Proper, and the Danish straits / Kattegat transition waters
- **Domain bounds (documented):** 9°E – 30°E, 53°N – 66°N
- **Domain bounds (live-verified, Nov 2026):** 9.0415°E – 30.2080°E, 53.0083°N – 65.8914°N
- **Grid dimensions (live-verified, unchanged by the Nov 2026 upgrade):** **763 × 774** (longitude × latitude), regular lat-lon
- **Grid spacing (live-verified):** 0.0277783° longitude × 0.0166658° latitude — the PUM's "1′40″ or 0.028°" and "1′ or 0.017°", i.e. approximately 1 nautical mile
- **Native grid:** staggered Arakawa C-grid. Scalars sit at T-points; **velocity components are de-staggered and interpolated to T-points in the delivered product**, so all variables share one grid.
- **Special masked or excluded regions:** land and fill value **−999**

> **The model domain is larger than the delivered domain.** The NEMO configuration extends across the North Sea — its two open boundaries are at Orkney–Norway and the English Channel — but the product delivered to the Marine Data Store is a **Baltic cutout**. The North Sea portion of the run is not distributed here; it is covered by the NWS MFC products. This is the same relationship the [FMI open-data feed](../../regional/finland/nemo-baltic-fmi.md) has to its own parent run.

---

## Basic details
- **Model type:** Regional ocean physics + sea ice; deterministic; online-coupled to biogeochemistry, two-way exchange with a wave model
- **Core ocean model:** **NEMO 4.2.1** (upgraded from NEMO 4.0.4 in November 2024). Internally the model uses the TEOS-10 equation of state; output is converted back to practical salinity and potential temperature (EOS-80).
- **Sea ice model:** **SI3**, NEMO's sea ice component. It was **reduced from 5 ice thickness categories to 1** in the November 2024 upgrade, explicitly "to better suit the data assimilation which only affects one ice class." An unusual trade: assimilation tractability bought at the cost of the ice thickness distribution. PUM issue 1.4 does not restate the category count (TBD whether it is unchanged).
- **System name:** BAL MFC-NEMO; coupled system version **`NEMO 4.2.1-SI3 – ERGOM_v202611`** (previously `NEMO 4.2.1 – ERGOM_v202405`, production EIS202411)
- **Horizontal resolution:** ~1 nautical mile (~1.85 km)
- **Vertical levels:** **56 levels, 0.50 m – 712.02 m** — delivered on the **model's native vertical grid**, not interpolated to standard depths. Live-verified level list: 0.50, 1.52, 2.55, 3.60, 4.68, 5.80, 6.96, 8.17, 9.45, 10.81, 12.27, 13.86, 15.60, 17.53, 19.70, 22.15, 24.94, 28.15, 31.86, 36.15, 41.13, 46.91, 53.59, 61.28, 70.08, 80.07, 91.31, 103.82, 117.62, 132.67, 148.90, 166.25, 184.60, 203.86, 223.92, 244.66, 265.99, 287.81, 310.05, 332.64, 355.51, 378.61, 401.91, 425.36, 448.93, 472.61, 496.36, 520.19, 544.06, 567.98, 591.94, 615.92, 639.92, 663.94, 687.98, 712.02 m — exactly matching the PUM
- **Vertical coordinate:** z-level on the native NEMO grid
- **Forecast length:** **9 days (216 h) from both cycles**, each preceded by a **12-hour re-analysis**, giving a 228-hour series per production
- **Update frequency:** 2× daily
- **Production cycles:** 00Z and 12Z. The 00Z run starts at 12Z the previous day; the 12Z run starts at 00Z the same day.
- **Target delivery time:** **10 UTC and 22 UTC** (for the 00Z and 12Z analyses respectively). Observed on 30 November 2026: the 00Z production landed around 08:20 UTC and the 12Z production around 20:10–20:20 UTC, both ahead of target.
- **Temporal output resolution:** 15-minute instantaneous (surface), hourly instantaneous, daily mean, de-tided daily mean, monthly mean
- **Archive availability:** a 2-year rolling window (PUM). The `_202611` datasets begin **2024-11-02** (monthly 2024-11-01), which matches the documented window. The older `_202411` series that reached back to 2022-12-02 is gone.
- **Bathymetry source:** **EMODnet (2020 release)**, supplemented with national high-resolution bathymetry, at 1 nautical mile and shared by all BAL MFC models (since November 2026; GEBCO 2014 before then)
- **Initial conditions (spin-up):** spin-up from 1 January 2022 using a restart field from the previous operational production of `BALTICSEA_ANALYSISFORECAST_PHY_003_006`. The validation period used for the QUID is 1 November 2022 – 31 October 2024. (Before November 2026: spin-up from 1 January 2020 using `BALTICSEA_MULTIYEAR_PHY_003_011`.)

---

## Forcing
- **Atmospheric forcing:** **MetCoOp-HARMONIE 2.5 km control member** for the early forecast, then **ECMWF deterministic (9 km per the PUM)** thereafter. The file metadata describes this as "AROME (mbr 0) and ECMWF weather models (applied as direct fluxes)". HARMONIE does not cover the full model domain, so the two are blended for area coverage even in the early range. HARMONIE wind forcing is hourly; ECMWF forcing degrades from hourly (67–90 h) to 3-hourly (93–144 h) to 6-hourly for the final three days. *The PUM gives the handover point as both "the first 2.5 days" and "the first 66 hours" — see* Notes. Since issue 1.4 the PUM states this wind schedule for the ocean model directly; earlier issues only stated it for WAM.
- **River runoff:** daily real-time discharge, temperature, and nutrients from SMHI's operational **E-HYPE** hydrological model
- **Lateral boundary conditions:** the Copernicus Marine **North West Shelf** physics forecast, cited in the PUM by its legacy identifier `NORTHWESTSHELF_ANALYSIS_FORECAST_PHY_004_013` (catalogue form: `NWSHELF_ANALYSISFORECAST_PHY_004_013`), applied at Orkney–Norway and the English Channel. For the final forecast day(s) several boundary parameters are **held constant** to guarantee timely delivery.
  - **Boundary source change, January 2026:** per PUM issue 1.4, the NWS boundary data switched in January 2026 from NWS data produced by **nologin.es** to NWS data produced by the **Met Office**. A constant correction of about **3 cm** is applied to the boundary SSH to keep the Baltic sea-level reference unchanged. An NWS upgrade is planned for **March 2027**, when a different correction will be applied.
- **Tidal forcing:** tides at the open boundaries come "**from another source**" — the PUM does not name it (**TBD**). Baltic tides are small, but the product ships de-tided datasets, so a tidal signal is present and its origin matters.
- **Ice forcing or coupling:** sea ice modelled internally by NEMO
- **Wave forcing:** **Stokes drift read in from the BAL MFC wave model output** — WAVEWATCH III 7.14 since November 2026 (WAM before then); see *Coupling*

---

## Coupling
- **Ocean–biogeochemistry:** ERGOM is **online-coupled** to NEMO through the **FABM** coupler in the TOP module. The two run as a single executable; the PUM documents both products together for this reason.
- **Ocean–wave:** **two-way exchange with the BAL MFC wave model** (WAVEWATCH III 7.14 since November 2026, WAM 4.7 before), though not online. NEMO ingests **Stokes drift** from the wave simulation; the wave model ingests **ice concentration, surface currents and sea level anomalies** from the NEMO production. This is a genuine bidirectional dependency between this product and [BALWAM](../../../wave_models/regional/finland/balwam.md) — see *Relationship to other entries*, where it corrects existing repository text.
- **Ocean–sea ice:** internal to NEMO
- **Atmosphere:** one-way forcing; no coupled atmosphere

---

## Data assimilation
- **DA scheme:** **PDAF** (Parallel Data Assimilation Framework) with the **PDAF_OMI** observation-module infrastructure, running the **LESTKF** filter (Local Error Subspace Transform Kalman Filter). Upgraded to a newer AWI-developed version in November 2023.
- **Update cycle:** at model start of each production cycle — i.e. twice daily
- **Mode:** univariate when reading observations and creating increments, though the first guess and ensemble read several variables
- **Localisation:** **spatially varying localisation radius** implemented for T/S profile assimilation by supplying a 2-D radius field through a NetCDF file, extending PDAF_OMI beyond its native constant-radius support. Sea ice concentration assimilation uses a **constant** radius, chosen during tuning.
- **Quality control:** for temperature, salinity, and SST, observations differing from the first guess by more than 2 (units unstated in the PUM — presumably °C and practical salinity) are **masked before assimilation**. SST increments are **set to zero wherever sea ice is present**.

### Assimilated observations
- **Sea surface temperature:** the Copernicus Marine Baltic L3S product `SST_BAL_SST_L3S_NRT_OBSERVATIONS_010_032` (available 06:30 UTC), daily night-time satellite observations centred around midnight
- **Sea ice concentration:** `SEAICE_BAL_SEAICE_L4_NRT_OBSERVATIONS_011_004`, the FMI Baltic L4 product (available 15 UTC), assimilated **November to May inclusive** (PUM issue 1.4). Added to assimilation in the November 2023 upgrade.
- **In-situ temperature and salinity profiles:** NRT profile data from SMHI databases, aggregated over 24 hours. Added in the November 2022 upgrade.

> **The two daily cycles assimilate different things, and the split is seasonal.** The 00Z run takes sea ice concentration (winter) and T/S profiles from **1 June – 1 December**; the 12Z run takes SST and T/S profiles from **1 December – 1 June**. Outside the ice season only temperature, salinity, and SST are assimilated. This means the observational constraint on any given field depends on both the cycle and the calendar date — worth tracking for verification work.

---

## What it provides

Variable set live-verified (30 November 2026) across all six time-varying datasets. **Note the delivered variable names differ from the PUM** — see *Notes*.

| Variable | Standard name | Units | 15-min | Hourly | Daily | Monthly | De-tided |
|---|---|---|---|---|---|---|---|
| `thetao` | `sea_water_potential_temperature` | degree_Celsius | — | **3D (56)** | **3D (56)** | **3D (56)** | — |
| `so` | `sea_water_salinity` | 1e-3 | — | **3D (56)** | **3D (56)** | **3D (56)** | — |
| `uo` / `vo` | `eastward` / `northward_sea_water_velocity` | m s⁻¹ | surface | **3D (56)** | **3D (56)** | **3D (56)** | — |
| `wo` | `upward_sea_water_velocity` | m s⁻¹ | — | **3D (56)** | **3D (56)** | **3D (56)** | — |
| `sla` | `sea_surface_height_above_sea_level` | m | ✓ | ✓ | **absent** | ✓ | — |
| `mlotst` | `ocean_mixed_layer_thickness_defined_by_sigma_theta` | m | — | ✓ | ✓ | ✓ | — |
| `bottomT` | `sea_water_potential_temperature_at_sea_floor` | degrees_C | — | ✓ | ✓ | ✓ | — |
| `sob` | `sea_water_salinity_at_sea_floor` | 0.001 | — | ✓ | ✓ | ✓ | — |
| `siconc` | `sea_ice_area_fraction` | 1 | — | ✓ | ✓ | ✓ | — |
| `sithick` | `sea_ice_thickness` | m | — | ✓ | ✓ | ✓ | — |
| `usi` / `vsi` | `eastward` / `northward_sea_ice_velocity` | m s⁻¹ | — | ✓ | ✓ | ✓ | — |
| `processing_status` | `status_flag` (0 = consolidated, 1 = intermediate), per time step | — | ✓ | ✓ | ✓ | ✓ | ✓ |
| `forecast_reference_time` | `forecast_reference_time`, per time step | — | ✓ | ✓ | ✓ | ✓ | ✓ |
| `zos_detided` | `sea_surface_height_above_geoid_assuming_no_tide` | m | — | — | — | — | ✓ (ssh) |
| `uos_detided` / `vos_detided` | `eastward` / `northward_sea_water_velocity_assuming_no_tide` | m s⁻¹ | — | — | — | — | ✓ (cur) |

> **Sea level is missing from the daily-mean dataset.** `sla` appears in the 15-minute, hourly, and monthly datasets but **not** in `cmems_mod_bal_phy_anfc_P1D-m`. Daily sea level is therefore only available **de-tided**, through the separate `phy-ssh_anfc_detided` dataset. Anyone wanting daily-mean *total* (tide-inclusive) sea level must average the hourly or 15-minute fields themselves. Live-verified again after the November 2026 upgrade; the PUM's statement that the daily dataset contains "daily mean averaged values of the above parameter list" is wrong on this point.

### Static fields
Distributed as three separate files under `cmems_mod_bal_phy_anfc_static`:
- `BAL-MFC_003_006_coordinate.nc` — `e1t`, `e2t`, `e3t` (cell dimensions along X, Y, Z)
- `BAL-MFC_003_006_mask_bathy.nc` — `mask` (1 = sea, 0 = land), `deptho` (bathymetry, `sea_floor_depth_below_geoid`), `deptho_lev` (model level number at sea floor)
- `BAL-MFC_003_006_mdt.nc` — `mdt`, mean dynamic topography (`sea_surface_height_above_geoid`)

> **Two new per-time-step variables (November 2026).** `processing_status` flags each time step as consolidated (0) or intermediate (1), and `forecast_reference_time` records the run that produced it. In the daily dataset on 30 November 2026, days through 29 November were flagged consolidated, and 30 November onward were intermediate from the 30 November 00Z run. This is the first time the product has said in the data which times are analysis and which are forecast.

**The MDT is not a fixed reference surface.** It is computed as the time mean of SSH at each grid point over a two-year assimilating production run, and is **recalculated at every production upgrade**. Anyone converting `sla` to an absolute sea surface height across an upgrade boundary is combining an anomaly with a reference that has moved.

---

## Data availability
- **Is the data free?** Yes, with registration
- **License:** Copernicus Marine Service licence (free after self-registration)
- **Is the data downloadable?** Yes
- **Data formats:** NetCDF-4 (live files declare `Conventions = CF-1.9`); **Zarr** for the ARCO copies
- **Product identifier:** `BALTICSEA_ANALYSISFORECAST_PHY_003_006`
- **DOI:** https://doi.org/10.48670/moi-00010
- **Dataset identifiers:**

| Dataset | Content | Version tag |
|---|---|---|
| `cmems_mod_bal_phy_anfc_PT15M-i` | 15-minute sea level and surface currents | `_202611` |
| `cmems_mod_bal_phy_anfc_PT1H-i` | Hourly instantaneous, 3D | `_202611` |
| `cmems_mod_bal_phy_anfc_P1D-m` | Daily mean, 3D | `_202611` |
| `cmems_mod_bal_phy_anfc_P1M-m` | Monthly mean, 3D | `_202611` |
| `cmems_mod_bal_phy-ssh_anfc_detided_P1D-m` | De-tided daily sea level | `_202611` |
| `cmems_mod_bal_phy-cur_anfc_detided_P1D-m` | De-tided daily surface currents | `_202611` |
| `cmems_mod_bal_phy_anfc_static` | Coordinates, bathymetry/mask, MDT (parts `coords`, `bathy`, `mdt`) | `_202611` |

- **File naming:**
  - Hourly: `BAL-NEMO_PHY-{ccyymmddhh}.nc` — **12 hours per file**, timestamp is the file's start time
  - 15-minute: `BAL-NEMO_PHY-15minutes-{ccyymmddhh}.nc` — 48 timestamps (12 hours) per file
  - Daily mean: `BAL-NEMO_PHY-DailyMeans-{ccyymmdd}.nc` — one timestamp
  - Monthly mean: `BAL-NEMO_PHY-MonthlyMeans-{ccyymm}.nc` — one timestamp
  - De-tided: `BAL-NEMO_PHY-detided_ssh-{ccyymmdd}.nc`, `BAL-NEMO_PHY-detided_cur-{ccyymmdd}.nc`
- **File size (live, Nov 2026):** hourly ~668 MB; 15-minute surface ~71 MB; daily mean ~56 MB; de-tided SSH ~2.3 MB. The PUM gives rounded figures of 700, 75, 70 and 3 MB, plus 5 MB for de-tided currents and 70 MB for monthly means.
- **Fill / land value:** **−999**
- **Time averaging conventions:** 15-minute instantaneous values centred at hh:00, hh:15, hh:30, hh:45; hourly instantaneous at hh:00; **daily means centred at noon**; monthly means over the calendar month; de-tided values from a Doodson 39-hour filter applied at midnight values
- **Delivery mechanism:** Copernicus Marine Toolbox
- **Official access:** https://data.marine.copernicus.eu/product/BALTICSEA_ANALYSISFORECAST_PHY_003_006/description

> **Verified 2026-11-30** with the Copernicus Marine Toolbox: grid dimensions, domain bounds, per-dataset variable inventory, dataset version tags, archive extents, file names and sizes, delivery times, and the 9-day forecast horizon (hourly files from the 30 November 12Z run reach 9 December 12Z). First verified 2026-08-25.

---

## Relationship to other entries

- **Coupled counterpart:** [BALWAM](../../../wave_models/regional/finland/balwam.md) (`BALTICSEA_ANALYSISFORECAST_WAV_003_010`) is the wave half of the same BAL MFC production chain. **Since the November 2026 release that product runs WAVEWATCH III 7.14 instead of WAM 4.7** (wave PUM issue 3.0, November 2026; file names now `BAL-WW3_WAV…`). The BALWAM entry predates this change.

  > **This corrects existing repository text.** The BALWAM entry and `COPERNICUS.md` both describe the coupling as **one-way from Baltic physics** (currents, sea level, ice into the wave model). The physics PUM states the exchange is **bidirectional**: WAM receives ice concentration and surface currents from NEMO, and **NEMO reads Stokes drift back in from WAM**. It is not online two-way coupling in the OASIS sense — the models exchange fields between runs rather than within a timestep — but it is not one-way either. Both the BALWAM entry and the `COPERNICUS.md` coupling column need updating, and the "Only IBIWAM and AMM15-WW3 have genuine two-way ocean-wave coupling" observation in `COPERNICUS.md` needs qualifying.

- **Biogeochemistry sibling:** `BALTICSEA_ANALYSISFORECAST_BGC_003_007` (ERGOM) is not a separate model run but the same executable — online-coupled through FABM and documented in the same PUM. Out of scope for this repository, but the physics cannot be described as standalone.

- **Reciprocal boundary exchange with the North West Shelf.** This product takes its western lateral boundaries from the Copernicus Marine NWS physics forecast, cited in the PUM as `NWSHELF_ANALYSISFORECAST_PHY_004_013`. **The dependency runs both ways**: both NWS PUMs name *this* product as the source of their own Baltic boundary (T, S, barotropic u and v). Neither side's documentation mentions the return path — it only surfaces from reading both. This is a mutual dependency, not a nesting hierarchy, so neither product is the other's parent.

  **Which NWS configuration actually supplies the boundary is ambiguous.** The BAL PUM cites only the `004_013` identifier, but the Met Office now runs two NWS physics configurations — [AMM15](../uk/amm15-nws.md) at 1.5 km and [AMM7](../uk/amm7-nws-lr.md) at 7 km — and both name the Baltic as a source in the other direction. The larger AMM7 domain is the more natural boundary provider for a Baltic model, but the PUM does not say (*TBD*).

  The identity of `004_013` with the Met Office AMM15 system is now **confirmed** — see the [AMM15 entry](../uk/amm15-nws.md), which verifies it from the PUM's own file-naming convention. The BAL PUM also notes the boundary source "will change production system again from November 2025", which matches the Met Office re-introduction documented there and in the [AMM15-WW3](../../../wave_models/regional/uk/amm15-ww3-uk.md) entry. PUM issue 1.4 adds that the BAL MFC switched from nologin.es-produced to Met Office-produced NWS boundary data in **January 2026**, applies a ~3 cm SSH correction, and expects another NWS upgrade in **March 2027**.

- **Downstream nesting:** [NEMO-EST](../../regional/estonia/nemo-est.md) takes its lateral open-boundary conditions from "the Copernicus Marine operational Baltic Sea model (BAL MFC product)" — this entry. That entry's boundary attribution can now be made specific.

- **Not the same run as the FMI feed.** The [FMI Baltic NEMO open-data feed](../../regional/finland/nemo-baltic-fmi.md) records as **TBD** whether it is the BAL MFC production or an FMI-internal run. This PUM states the BAL MFC production is performed **at SMHI**, which makes the FMI feed a separate run of the same Nemo-Nordic lineage rather than a redistribution of this product. **Partial resolution of that entry's open question** — it does not establish what FMI's configuration is, only that it is not this one.

- **Not DMI's HBM.** DMI, a BAL MFC consortium member, runs its own HBM-based storm surge and ocean system, [DKSS](../../../storm_surge_models/regional/denmark/dkss.md). That is a separate system, not a distribution of this product. HBM was this product's model only before the December 2020 switch to NEMO.

- **Which to use when:** for full 3D Baltic physics with assimilation, this entry. For registration-free Baltic surface fields, the FMI feed — accepting that it is surface-only, quantized, and three cycles deep. For high-resolution Estonian coastal waters, NEMO-EST.

- **Programme context:** see [`COPERNICUS.md`](../../../../COPERNICUS.md) for the full Copernicus Marine portfolio.

---

## Version history

The PUM carries an unusually complete change log, reproduced and condensed here. Note that dated entries describe the **November upgrade cycle** that BAL MFC runs annually.

### 24 November 2026 — current (`_202611`)
- **Bathymetry** replaced with EMODnet (2020 release) plus national high-resolution data, shared by all BAL MFC models
- **Wave partner switched from WAM 4.7 to WAVEWATCH III 7.14**; Stokes drift now comes from WW3, which receives ice, currents and sea level anomalies from NEMO
- **Sea-ice drift** (`usi`, `vsi`) added to the hourly, daily and monthly datasets
- New per-time-step `processing_status` (consolidated/intermediate) and `forecast_reference_time` variables
- Model version `NEMO 4.2.1-SI3 – ERGOM_v202611`; new spin-up from 1 January 2022
- All datasets re-versioned to `_202611`; the archive now starts 2 November 2024
- PUM (issue 1.4) now covers the physics product only, at a new URL

### January 2026
- Open-boundary input switched from NWS data produced by nologin.es to NWS data produced by the Met Office, with a ~3 cm SSH correction applied at the boundaries

### 25 November 2025
- Forecast extended to **9 days from both cycles** (previously 10 days from 00Z, 6 days from 12Z)
- Both productions extended **backwards by 12 hours**, beginning with a 12-hour re-analysis before the forecast start. Stated rationale: re-analysed atmospheric forcing for the first 12 hours, and more observations available at production start.
- **Seven datasets retired** as obsolete: `cmems_mod_bal_phy_anfc_7-10days_PT15M-i`, `…_7-10days_PT1H-i`, `…_7-10days_P1D-m`, `cmems_mod_bal_phy-cur_anfc_detided-7-10days_P1D-m`, `cmems_mod_bal_phy-ssh_anfc_detided-7-10days_P1D-m`, and the two corresponding BGC datasets

### 26 November 2024 — EIS202411
- **NEMO upgraded from v4.0.4 to v4.2.1**
- Ice thickness categories **reduced from 5 to 1** to suit the data assimilation
- Chlorophyll value in the NEMO setup changed to salinity-scaled values
- Bulk formula switched to `ln_ECMWF = .true.` for compatibility with the meteorological forcing; reported to reduce a cold SST bias
- Smagorinsky coefficient changed to a **2-D tuned field** for better SSH and inflow behaviour
- 00Z cycle extended by 4 days to a 10-day forecast; 12Z remained at 6 days

### 29 November 2023
- Data assimilation system upgraded to a newer **AWI-developed** version
- **Sea ice concentration observations added** to assimilation
- Open-boundary input switched to a new dataset from the NWS MFC consortium — *the PUM notes the impact of this change was not tested*

### 29 November 2022
- **Vertical sea water velocity added** to the product
- **Temperature and salinity in-situ profiles added** to assimilation

### 14 December 2021
- Static files added

### 15 December 2020
- Introduced as a new product, superseding the earlier `BALTICSEA_ANALYSIS_FORECAST_PHY_003_006` based on the **HBM** ocean model. The switch from HBM to NEMO is the significant discontinuity in this product's lineage.

---

## Notes

- **Delivered variable names differ from the PUM.** The PUM lists `u0`, `v0`, `w0` for the velocity components and `uo_detided` / `vo_detided` for the de-tided currents. Live files use **`uo`, `vo`, `wo`** and **`uos_detided`, `vos_detided`**. Code written from the PUM will not find these variables.

- **The PUM swaps the de-tided current standard names; the files are correct.** The PUM gives `uo_detided` the standard name `northward_sea_water_velocity_assuming_no_tide` and `vo_detided` the eastward one. Live files pair them correctly (`uos_detided` → eastward, `vos_detided` → northward). **Resolved from data — a documentation error, not a data error.**

- **`sla` is ambiguous, and its standard name is not valid CF.** The variable carries `standard_name = sea_surface_height_above_sea_level`, which is not in the CF standard name table (`sea_surface_height_above_geoid` and `sea_surface_height_above_mean_sea_level` are). Its `long_name` reads "Sea level elevation" while the PUM calls it "Sea level anomalies". Given the separate MDT static file, the reasonable reading is that `sla` is an anomaly requiring `mdt` to reach an absolute height — but **the metadata does not say so unambiguously**, and the de-tided sea level uses a different variable name and a properly geoid-referenced standard name. Treat the reference frame as unresolved and check against tide gauge data before using `sla` quantitatively (**TBD**).

- **`bottomT` is only valid over part of the domain.** Its `long_name` adds "given for depth comprise between 0 and 500m" — a restriction absent from the PUM's variable table. The Baltic's deepest point (Landsort Deep, ~459 m) falls inside this, but the Kattegat–Skagerrak transition and the model's deeper levels to 712 m do not.

- **Salinity units are written two ways in the same file.** `so` carries `units = 1e-3`; `sob` carries `units = 0.001`. Numerically identical, but string-matching on units will fail across the pair.

- **The archive was reset by the November 2026 re-versioning.** Before the upgrade, live datasets reached back to 2022-12-02, longer than the documented 2-year window. The `_202611` datasets begin **2024-11-02** (monthly 2024-11-01), which now matches the PUM. Anyone who relied on the older start date should note the earlier data is no longer retrievable from the Marine Data Store.

- **All datasets now share one version tag.** The earlier anomaly, where the monthly dataset stayed on `_202311` while the rest moved to `_202411`, is gone: every dataset, including monthly and static, carries `_202611`.

- **De-tided datasets are one day shorter, by construction.** The Doodson 39-hour centred filter costs the final forecast day; the PUM says de-tided values are available for "forecast length minus one day". Live-verified 2026-11-30: de-tided datasets end 2026-12-07, where the daily means reach 2026-12-08.

- **The PUM's swapped de-tided standard names are a documentation error only — but the same swap reaches the data in IBI.** This product's live files are correctly labelled. [IBI](../spain/ibi-phy-005-001.md) carries the identical swap **in the delivered files**, and the [Black Sea](../italy/blk-phy-007-001.md) omits de-tided labelling altogether, using plain `uo`/`vo`/`zos` with no `_assuming_no_tide` standard name. Four Copernicus regional physics products, four de-tided conventions. Code written against one will not transfer.

- **The atmospheric forcing handover point is stated two ways.** The PUM says HARMONIE covers "the first 2.5 days" in two places and "the first 66 hours" in another. 2.5 days is 60 hours. The 66-hour figure is consistent with the adjacent statement that ECMWF hourly winds begin at forecast hour 67, so **66 h is the more likely value** — but the discrepancy is unresolved.

- **The wind-forcing schedule now applies to the ocean model explicitly.** Earlier PUM issues stated the hourly → 3-hourly → 6-hourly ECMWF wind schedule only for WAM. Issue 1.4 states it for the ocean production directly (hourly for 67–90 h, 3-hourly for 93–144 h, 6-hourly for the last 3 days). **Resolved.**

- **Boundary tides come from an unnamed source.** The PUM says tides are included at the open boundaries "from another source" without identifying it, and that several boundary parameters are held constant for the final forecast days to protect delivery timing. Both matter for anyone using the de-tided products or interpreting late-forecast sea level (**TBD**).

- **Reducing the ice model to a single thickness category is consequential.** It was done to match an assimilation scheme that only updates one class, but it removes the sub-grid ice thickness distribution. For ice-thickness applications this is a meaningful limitation, and it is a step backwards from the previous 5-category configuration.

- **The product page's forecast-length description has been fixed.** It previously described the pre-November-2025 configuration (10 days from 00Z, 6 days from 12Z). The November 2026 catalogue text now gives the 9-day twice-daily forecast for both the physics and wave products.

---

## Official documentation
- Product page: https://data.marine.copernicus.eu/product/BALTICSEA_ANALYSISFORECAST_PHY_003_006/description
- **Product User Manual (PHY 003_006 only), Issue 1.4, November 2026:** https://documentation.marine.copernicus.eu/PUM/CMEMS-BAL-PUM-003-006.pdf
- Previous combined PHY + BGC PUM, Issue 1.3, November 2025: https://documentation.marine.copernicus.eu/PUM/CMEMS-BAL-PUM-003-006-007.pdf
- Quality Information Document (QUID): https://documentation.marine.copernicus.eu/QUID/CMEMS-BAL-QUID-003-006.pdf
- Synthesis Quality Overview (SQO): https://documentation.marine.copernicus.eu/SQO/CMEMS-BAL-SQO-003-006.pdf
- DOI: https://doi.org/10.48670/moi-00010
- SMHI: https://www.smhi.se/
- Copernicus Marine Service: https://marine.copernicus.eu/

### Key references
- Bruggeman, J. and Bolding, K. (2014). A general framework for aquatic biogeochemical models. *Environmental Modelling & Software*, 61, 249–265. https://doi.org/10.1016/j.envsoft.2014.04.002
- Kärnä, T. et al. (2021). Nemo-Nordic 2.0: operational marine forecast model for the Baltic Sea. *Geoscientific Model Development*, 14, 5731–5749. https://doi.org/10.5194/gmd-14-5731-2021
- Hordoir, R. et al. (2019). Nemo-Nordic 1.0: a NEMO-based ocean model for the Baltic and North seas. *Geoscientific Model Development*, 12, 363–386. https://doi.org/10.5194/gmd-12-363-2019
- de Boyer Montégut, C. et al. (2004). Mixed layer depth over the global ocean. *J. Geophys. Res.*, 109, C12003. *(basis for the `mlotst` definition used here)*
- Neumann, T. et al. (2021). *(ERGOM model description — cited in the PUM)*
- Nerger, L. and Hiller, W. (2013). Software for ensemble-based data assimilation systems — implementation strategies and scalability. *Computers & Geosciences*, 55, 110–118. *(PDAF)*
