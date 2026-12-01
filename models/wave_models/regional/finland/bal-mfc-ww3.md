# BAL MFC-WW3 (Baltic Sea Wave Analysis and Forecast — formerly BALWAM)

## What this model is
The Baltic Sea Wave Analysis and Forecast is the operational regional wave product of the Copernicus Marine **Baltic Monitoring and Forecasting Centre (BAL MFC)**, produced at the **Finnish Meteorological Institute (FMI)**. It provides a 12-hour analysis and a 9-day forecast twice daily for the whole Baltic Sea and its transition waters.

> **Since the November 2026 release this is a WAVEWATCH III system, not WAM.** The wave model changed from **WAM cycle 4.7** to **WAVEWATCH III v7.14** (ST4 physics) on 24 November 2026 (PUM Issue 3.0). File names changed from `BAL_WAM_WAV…` to `BAL-WW3_WAV…`. The name "BALWAM" came from the old WAM-based file naming and no longer describes the system. This entry was **renamed from `bal-mfc-ww3.md` to `bal-mfc-ww3.md`** in November 2026, matching its physics sibling [BAL MFC-NEMO](../../../ocean_models/regional/sweden/bal-mfc-nemo.md); "BALWAM" remains an alias for older references.

The physics half of the same production chain, [BAL MFC-NEMO](../../../ocean_models/regional/sweden/bal-mfc-nemo.md), supplies surface currents, sea level and ice to this product and reads its Stokes drift back in, so the exchange runs both ways.

The official Copernicus Marine product identifier is `BALTICSEA_ANALYSISFORECAST_WAV_003_010`.

*Live-verified 2026-11-30 with the Copernicus Marine Toolbox (catalogue, native file listings, ARCO metadata) against PUM Issue 3.0 (November 2026).*

---

## Who runs it
- **Organization:** Finnish Meteorological Institute (**FMI**), Production Unit of the BAL MFC. Files carry `institution = "Baltic MFC, PU Finnish Meteorological Institute"`. FMI runs the production on two identical supercomputers, one held for redundancy.
- **Country / region:** Finland (operator); Baltic Sea and transition waters (coverage); European Union (Copernicus Marine distribution)
- **Programme:** Copernicus Marine Service — Baltic Monitoring and Forecasting Centre (BAL MFC), whose physics product is produced at SMHI

---

## What area it covers
- **Coverage:** entire Baltic Sea, Gulf of Bothnia, Gulf of Finland, Gulf of Riga, Danish Belts, Kattegat and Skagerrak, with an open boundary at the Skagerrak along 8°E
- **Domain bounds (documented):** 9°E – 30°E, 53°N – 66°N
- **Domain bounds (live-verified):** 9.0138°E – 30.2084°E, 53.0083°N – 65.9086°N
- **Grid dimensions (live-verified):** **764 × 775** (longitude × latitude), regular lat-lon
- **Grid spacing:** 1′40″ (0.028°) longitude × 1′ (0.017°) latitude, approximately 1 nautical mile, the native resolution shared by all BAL MFC models

---

## Basic details
- **Model type:** Regional deterministic wave model, exchanging fields both ways with an ocean model
- **Grid system:** single regular grid, with obstruction grids for unresolved islands (Tolman 2003; archipelago obstruction fields after Tuomi et al. 2014)
- **Core wave model:** **WAVEWATCH III v7.14** with the **ST4** source term package (Ardhuin et al. 2010), since 24 November 2026; WAM cycle 4.7 before then
- **Spectral grid:** 35 logarithmically spaced frequencies (0.0418–1.067 Hz) × 36 directions (10°)
- **Source terms:** ST4 wind input and whitecapping; DIA nonlinear interactions (Hasselmann et al. 1985); depth-induced breaking (Battjes and Janssen 1978); JONSWAP bottom friction (Hasselmann et al. 1973)
- **Horizontal resolution:** ~1 nautical mile (~1.85 km)
- **Forecast length:** **9 days (216 h)** from both cycles, each preceded by a 12-hour analysis. Verified live: the 30 November 2026 12Z run reaches 9 December 12Z.
- **Update frequency / cycles:** 2× daily, 00 and 12 UTC
- **Publication time:** target 10:00 and 22:00 UTC. Observed on 30 November 2026: the 12Z run landed ~20:12 UTC.
- **Temporal output resolution:** hourly instantaneous (00–23 UTC)
- **Bathymetry:** EMODnet DTM 2020 plus national high-resolution data, shared by all BAL MFC models. The coastline was updated with the physics product in November 2026.
- **Initial conditions:** from the previous hindcast

---

## Forcing and nesting
- **Wind forcing:** 10 m wind from the same forcing as the BAL MFC physics: the **MetCoOp-HARMONIE 2.5 km control member** for the first 66 h, then the **ECMWF deterministic forecast**. HARMONIE is hourly; ECMWF is hourly for 67–90 h, 3-hourly for 93–144 h, and 6-hourly for the last 4 days.
- **Ice forcing:** hourly ice concentration from [BAL MFC-NEMO](../../../ocean_models/regional/sweden/bal-mfc-nemo.md) (NEMO-SI3). **New with WW3:** ice concentration above **25%** is represented through obstruction grids that attenuate wave energy, so partial ice cover within a cell is now accounted for. Wave energy is set to zero above **75%**, and cells below 25% are treated as ice-free.
- **Current forcing:** surface currents from BAL MFC-NEMO (`BALTICSEA_ANALYSISFORECAST_PHY_003_006`). The PUM gives the forcing interval as both 15 minutes (production summary) and 1 hour (input description) — see *Notes*.
- **Sea level forcing:** 15-minute sea surface height variation relative to the mean dynamic topography, from BAL MFC-NEMO
- **Open boundary:** wave spectra from the **ECMWF HRES wave model** (3-hourly) at the Skagerrak
- **Feedback to the ocean:** this product's **Stokes drift** forces the BAL MFC-NEMO production. The exchange runs between runs, not within a timestep, but it runs both ways.

---

## Data assimilation
- **Assimilates wave observations:** **No.** The PUM states WW3 "does not currently assimilate any data". Initial conditions come from the previous hindcast.

---

## What it provides
Hourly instantaneous integrated parameters from the total spectrum and three partitions, live-verified (19 wave variables plus two status variables):

| Variable | Standard name | Units |
|---|---|---|
| `VHM0` | `sea_surface_wave_significant_height` | m |
| `VHM0_WW` / `VHM0_SW1` / `VHM0_SW2` | wind wave / primary swell / secondary swell significant height | m |
| `VTM10` | `…mean_period_from_variance_spectral_density_inverse_frequency_moment` (Tm−10) | s |
| `VTM02` | `…mean_period_from_variance_spectral_density_second_frequency_moment` (Tm02) | s |
| `VTPK` | `sea_surface_wave_period_at_variance_spectral_density_maximum` (Tp) | s |
| `VTM01_WW` / `VTM01_SW1` / `VTM01_SW2` | partition mean periods (Tm01) | s |
| `VMDR` | `sea_surface_wave_from_direction` | degree |
| `VMDR_WW` / `VMDR_SW1` / `VMDR_SW2` | partition mean directions | degree |
| `VPED` | `sea_surface_wave_from_direction_at_variance_spectral_density_maximum` | degree |
| `VSDX` / `VSDY` | `sea_surface_wave_stokes_drift_{x,y}_velocity` | m s⁻¹ |
| `VMXL` | `sea_surface_wave_maximum_crest_height` | m |
| `VCMX` | `sea_surface_wave_maximum_height` (crest-to-trough) | m |
| `processing_status` | `status_flag` (0 = consolidated, 1 = intermediate), per time step | — |
| `forecast_reference_time` | `forecast_reference_time`, per time step | — |

> **`VTM10` carries a wind-wave standard name.** Its `long_name` is the total-spectrum Tm−10, but its `standard_name` is `sea_surface_wind_wave_mean_period_from_variance_spectral_density_inverse_frequency_moment`. Code selecting by standard name will mistake the total-sea period for a wind-wave partition.

The `processing_status` and `forecast_reference_time` variables arrived with the November 2026 release, matching the [BAL MFC-NEMO](../../../ocean_models/regional/sweden/bal-mfc-nemo.md) physics product. They mark which time steps are consolidated analysis and which come from the latest forecast.

**Static fields:** `cmems_mod_bal_wav_anfc_static` (file `BAL-MFC_003_010_mask_bathy.nc`), carrying `deptho` and `mask` on the same 764 × 775 grid.

---

## Data availability
- **Is the data free?** Yes, with registration
- **License:** Copernicus Marine Service licence (free after self-registration)
- **Is the data downloadable?** Yes
- **Data formats:** NetCDF-4; live files declare `Conventions = CF-1.0`; Zarr for the ARCO copies
- **Product identifier:** `BALTICSEA_ANALYSISFORECAST_WAV_003_010`
- **DOI:** https://doi.org/10.48670/moi-00011
- **Dataset identifiers:** `cmems_mod_bal_wav_anfc_PT1H-i` (hourly) and `cmems_mod_bal_wav_anfc_static`, both tagged `_202611`
- **File naming:** `BAL-WW3_WAV{yyyymmddhh}.nc`, **12 hourly steps per file**, where the timestamp is the file's start time (before November 2026: `BAL_WAM_WAV…`)
- **File size:** **~515 MB per 12-hour file** (live, November 2026). The PUM's 110 MB figure is stale.
- **Missing value:** −32767 (PUM); land and sea-ice masks are set to `_FillValue`
- **Archive:** 2-year window (PUM). Live, the `_202611` dataset starts **2024-11-02** and is **WAVEWATCH III throughout**. Archived files back to November 2024 are `BAL-WW3_WAV…` files created in October–November 2026, so FMI re-ran the whole window with WW3 rather than mixing WAM and WW3 output.
- **Delivery mechanism:** Copernicus Marine Toolbox / Marine Data Store
- **Official access:** https://data.marine.copernicus.eu/product/BALTICSEA_ANALYSISFORECAST_WAV_003_010/description

---

## Relationship to other entries
- **Coupled counterpart:** [BAL MFC-NEMO](../../../ocean_models/regional/sweden/bal-mfc-nemo.md) (`BALTICSEA_ANALYSISFORECAST_PHY_003_006`). It supplies currents, sea level and ice; this product returns Stokes drift. This corrects the one-way coupling described in earlier versions of this entry.
- **Not FMI's open-data WAM feed.** FMI's own [Baltic WAM open-data feed](./wam-baltic-fmi.md) is a separate WAM-based distribution. Since November 2026 the two are no longer even the same model family.
- **Which to use when:** for basin-wide, ocean-coupled Baltic waves with a 2-year archive, this entry. For high-resolution nearshore waves along the Estonian coast, [SWAN-EST](../estonia/swan-est.md).
- **Programme context:** see [`COPERNICUS.md`](../../../../COPERNICUS.md).

---

## Notes
- **WAM → WW3 is a full model change.** Physics, spectral discretisation and ice treatment all differ. Because the archive was regenerated with WW3, the Copernicus series is internally consistent. Data downloaded before 24 November 2026 is WAM output under the same product ID.
- **The PUM contradicts itself in several places.** It says forecasts "extend six days ahead" in one paragraph and 9 days everywhere else (live: 9 days). It gives the current forcing interval as both 15 minutes and 1 hour. It gives atmospheric forcing as HARMONIE-only in the input list and HARMONIE then ECMWF in the summary. Its pre-operational qualification period reads "1.3.2026–1.3.2026", which is a typo.
- **Ice treatment improved.** WAM handled ice as a binary on/off threshold. WW3 attenuates energy through obstruction grids for 25–75% concentration, which matters most in the Gulf of Bothnia and Gulf of Finland in winter.
- **No assimilation.** Unlike several other Copernicus regional wave products, no altimeter or buoy data are assimilated.
- **The product page description was corrected.** It previously gave "10 days (00Z) / 6 days (12Z)" and "2 × 2 km"; the November 2026 catalogue text now gives the 9-day twice-daily forecast and names WW3 7.14.
- The MetCoOp-HARMONIE short-range forcing is the same Nordic system that underlies the MEPS ensemble documented elsewhere in this repository.

---

## Recent version history

### 24 November 2026 — current (PUM Issue 3.0, `_202611`)
- **Wave model changed from WAM cycle 4.7 to WAVEWATCH III v7.14** (ST4)
- **Enhanced ice treatment:** partial ice cover via obstruction grids
- Coastline and bathymetry updated with the BAL MFC physics product (EMODnet 2020)
- File names changed to `BAL-WW3_WAV…`; new `processing_status` and `forecast_reference_time` variables
- Archive regenerated with WW3 back to 2 November 2024

### November 2025
- Forecast length set to 9 days for both 00Z and 12Z cycles, each with a 12-hour re-analysis

### November 2024
- Forecast length extended from 6 to 10 days for the 00Z cycle (12Z remained shorter)

### November 2023
- WAM upgraded from cycle 4.6.2 to cycle 4.7; source terms updated to ST4; bathymetry and grid-obstruction fields updated
- New parameters VMXL (maximum crest height) and VCMX (maximum crest-to-trough height)

### November 2022
- Coupling to NEMO extended to time-varying sea surface height

### December 2020
- Coupling to NEMO with time-varying currents and ice concentration; model grid and bathymetry matched to the physics product

### March 2020
- Forecast length extended from 5 to 6 days

### July 2019
- Wave refraction due to surface currents added; wind-wave coupling parameter retuned

### April 2018
- Enhanced ice data treatment

### January 2017
- Initial product release (V1.0)

---

## Official documentation
- Product page: https://data.marine.copernicus.eu/product/BALTICSEA_ANALYSISFORECAST_WAV_003_010/description
- **Product User Manual (Issue 3.0, November 2026):** https://documentation.marine.copernicus.eu/PUM/CMEMS-BAL-PUM-003-010.pdf
- Quality Information Document (QUID): https://documentation.marine.copernicus.eu/QUID/CMEMS-BAL-QUID-003-010.pdf
- DOI: https://doi.org/10.48670/moi-00011
- FMI: https://en.ilmatieteenlaitos.fi/
- Copernicus Marine Service: https://marine.copernicus.eu/

### Key references
- Ardhuin, F. et al. (2010). Semiempirical dissipation source functions for ocean waves. Part I. *J. Phys. Oceanogr.*, 40(9), 1917–1941. https://doi.org/10.1175/2010JPO4324.1
- Tolman, H.L. et al. (2002). Development and implementation of wind-generated ocean surface wave models at NCEP. *Weather and Forecasting*, 17, 311–333.
- Tolman, H.L. (2003). Treatment of unresolved islands and ice in wind wave models. *Ocean Modelling*, 5, 219–231. https://doi.org/10.1016/S1463-5003(02)00040-9
- Tuomi, L. et al. (2014). Wave modelling in archipelagos. *Coastal Engineering*, 83, 205–220. https://doi.org/10.1016/j.coastaleng.2013.10.011
- EMODnet Bathymetry Consortium (2020). EMODnet Digital Bathymetry (DTM 2020). https://doi.org/10.12770/bb6a87dd-e579-4036-abe1-e649cea9881a
