# IBIWAM (Iberian-Biscay-Irish Waves Analysis and Forecast)

## What this model is
IBIWAM is a high-resolution regional wave analysis and forecast system for the **Iberian-Biscay-Irish (IBI) domain**, covering the Atlantic waters from the Iberian Peninsula north through the Bay of Biscay and into Irish coastal waters. It is operated by **NOW Systems** (formerly Nologin) with Météo-France, with supercomputing support from **CESGA (Centro de Supercomputación de Galicia)** in Spain, and distributed through the **Copernicus Marine Service**. Files carry `institution = "NOWSystems-MeteoFrance"`.

The system is built on the **MFWAM model** (the same wave model core used in Météo-France's global wave product), but with a substantially higher resolution (1/36° ≈ 2.7 km), tight two-way integration with the IBI ocean physics system for currents-wave coupling, and a multi-sensor data assimilation scheme including altimeter SWH (5 Hz since November 2026) and directional wave spectra from CFOSAT. Since November 2026 it also publishes **full directional wave spectra** at 1/12°.

The official Copernicus Marine product identifier is `IBI_ANALYSISFORECAST_WAV_005_005`. The system is currently on version **IBI-V9** (system name `IBI36-WAV-NRT_v9`, operational since 24 November 2026; IBI-V8 from November 2024).

*Live-verified 2026-11-30 with the Copernicus Marine Toolbox (catalogue, native file listings, ARCO metadata) against PUM Issue 6.0 (November 2026).*

---

## Who runs it
- **Production Unit:** NOW Systems (formerly Nologin; operational suite and post-processing), with the model system designed and implemented jointly with Météo-France, and CESGA supercomputing resources
- **Country:** Spain
- **Role in Copernicus Marine:** Production Unit for the IBI Monitoring and Forecasting Centre (IBI MFC) wave product
- **Upstream collaboration:** Météo-France (provides the MFWAM model code and CFOSAT wave spectral data)

---

## What area it covers
- **Coverage:** Iberian-Biscay-Irish waters (IBI domain)
- **Domain bounds:** 19°W – 5°E, 26°N – 56°N
- **Grid dimensions:** 1081 × 865 at 1/36° (integrated parameters); **361 × 289 at 1/12°** (wave spectra dataset, since November 2026)
- **Native model grid:** 20°W – 17°E, 25°N – 64.6°N (product is post-processed from a larger native grid to the delivered IBI domain)

The domain includes:
- The full western and northern Iberian Peninsula coast
- The Bay of Biscay
- The French Atlantic coast
- The UK and Irish Atlantic coasts
- The western Mediterranean approach (Strait of Gibraltar and Alboran Sea fringe)
- Western North African Atlantic coast (Morocco to Mauritania boundary)

---

## Basic details
- **Model type:** Regional deterministic wave model (coupled, with data assimilation)
- **Core wave model:** MFWAM (based on ECWAM-IFS-47R1 code, with ST4 dissipation source terms from Ardhuin et al. 2010)
- **System name:** IBI-V9, `IBI36-WAV-NRT_v9` (current operational version; files tagged `v9r1`)
- **Horizontal resolution:** 1/36° (~2.7 km in mid-latitudes); spectra delivered at 1/12°
- **Spectral resolution:** **36 directions (10°) × 30 frequencies**, from 0.035 Hz with a 1.1 ratio to 0.555 Hz (PUM Issue 6.0 and live spectra coordinates; earlier issues gave 24 directions)
- **Forecast length:**
  - IBI-WAV-00H cycle: 1-day analysis + 5-day forecast
  - IBI-WAV-12H cycle: 10-day forecast
- **Update frequency:** 2× daily
- **Publication time:**
  - 00H cycle: 12:00–13:30 UTC window (target 14:00 UTC in the PUM's summary table)
  - 12H cycle: 00:30–02:00 UTC next day. Observed: the 29 November 2026 12H run landed ~00:35 UTC on 30 November.
- **Temporal output resolution:** 1-hourly instantaneous
- **Analysis archive:** 2-year rolling archive. Live (`_202611`): from **2024-11-25**, regenerated with IBI-V9. Archived files are `v9r1` with bulletin stamp `R20261124`, created October 2026.
- **Bathymetry:** ETOPO1 (1 arc-minute, smoothed)

---

## Forcing and coupling
IBIWAM is coupled within the broader IBI MFC operational infrastructure:

- **Atmospheric forcing:** Hourly ECMWF 10 m winds
- **Surface currents and sea level forcing (ocean coupling):** surface currents and, **since November 2026, sea level anomaly** from the IBI ocean physics product ([IBI-V7](../../../ocean_models/regional/spain/ibi-phy-005-001.md), `IBI_ANALYSISFORECAST_PHY_005_001`)
- **Lateral boundary conditions:** Wave spectra from the Copernicus Global MFWAM product `GLOBAL_ANALYSISFORECAST_WAV_001_027`

Notably, the IBI wave system is **coupled bidirectionally** with the IBI ocean physics system — it consumes surface currents from the ocean model, and in turn generates wave-derived parameters (surface stress, wave-breaking induced turbulence in the mixed layer) that are used internally as forcing inputs by the IBI ocean circulation model's subsequent runs. This makes it a genuinely two-way coupled regional wave-ocean system, not merely a wave model forced by external fields.

---

## Data assimilation
IBIWAM uses **Optimal Interpolation** (OI, based on Lionello et al. 1992) for both significant wave height and directional wave spectra, applied as part of the analysis cycle.

### Significant wave height (SWH) assimilation
Along-track altimeter observations, **at 5 Hz since November 2026** (PUM Issue 6.0):
- SARAL/AltiKa, CryoSat-2, Jason-3, Sentinel-3A, Sentinel-3B, Sentinel-6 — **5 Hz**
- HY2B (HaiYang-2B, added November 2024) — 1 Hz

> **SWOT-NADIR is no longer listed.** PUM Issue 5.0 added SWOT-NADIR and HY2B in November 2024. Issue 6.0 lists HY2B but not SWOT-NADIR. Whether SWOT was dropped or simply omitted from the list is unclear (**TBD**).

### Directional wave spectra assimilation
Added November 2022; applied to mean wavenumber components of each wave partition describing a dominant wave train:
- **CFOSAT** (supplied by Météo-France)
- *Sentinel-1A appeared in earlier issues but is not listed in Issue 6.0, whose assimilation-scheme line still mentions "Envisat-SAR", a mission that ended in 2012. That text is stale and the current SAR input is unclear (**TBD**).*

### OI configuration parameters
- Correlation length: 170 km
- Distance of influence: 650 km
- Background and observation error ratio: constant over the IBI domain

The assimilation scheme has been tuned specifically for the ST4 physics used in IBIWAM and induces corrections on the wave spectra primarily in the wind-sea portion of the frequency scale (Aouf and Lefevre 2015).

---

## What it provides
Hourly instantaneous fields of integrated wave parameters, partitioned swell fields, and maximum crest/trough variables:

### Total wave spectrum parameters
- Spectral significant wave height (Hm0)
- Wave periods: spectral moments (-1,0), (0,2), peak period (Tp)
- Mean wave direction and principal direction at spectral peak
- Maximum crest-to-trough wave height (VCMX)
- Height of the highest crest (VMXL)
- Stokes drift (U and V components)

### Partitioned fields
- Wind wave: height, period, direction
- Primary swell: height, period, direction
- Secondary swell: height, period, direction

### Wave spectra (new, November 2026)
*Dataset: `cmems_mod_ibi_wav_spectra_anfc_0.083deg_PT1H-i`, hourly instantaneous, 1/12° (361 × 289).*
- `spectra` — `sea_surface_wave_variance_spectral_density`, units `m2 s`, dimensions (time, latitude, longitude, frequency, angle): **30 frequencies × 36 directions** (`angle` 5°–355° at 10°)
- `processing_status`, `forecast_reference_time` per time step
- ~280–450 MB per daily file

Full 2-D spectra are rare in open distribution and useful for downscaling and boundary forcing of coastal models. The units string `m2 s` omits the per-direction factor; check the PUM annex or normalise against `VHM0` before quantitative use (**TBD**).

### Static fields
- `cmems_mod_ibi_wav_anfc_0.027deg_static` and `cmems_mod_ibi_wav_anfc_0.083deg_static` (new): coordinates (e1t, e2t cell dimensions), land-sea mask, bathymetry

---

## Data availability
- **Is the data free?** Yes (registration required)
- **Is the data downloadable?** Yes
- **Data formats:** NetCDF-4 (CF-1.8 conventions)
- **Product identifier:** `IBI_ANALYSISFORECAST_WAV_005_005`
- **Dataset identifiers** (all `_202611`):
  - `cmems_mod_ibi_wav_anfc_0.027deg_PT1H-i` (hourly forecast and analysis fields)
  - `cmems_mod_ibi_wav_spectra_anfc_0.083deg_PT1H-i` (hourly wave spectra, new November 2026)
  - `cmems_mod_ibi_wav_anfc_0.027deg_static`, `cmems_mod_ibi_wav_anfc_0.083deg_static` (coordinates, mask, bathymetry)
- **File naming:** `CMEMS_v9r1_IBI_WAV_NRT_NL_01hsn[_spectra]_{date}_{date}_R{bulletin}_{AN01|FCnn}.nc`, one file per day. Example: `CMEMS_v9r1_IBI_WAV_NRT_NL_01hsn_20261208_20261208_R20261129_FC10.nc`. The live files number forecast days `FC01`…`FC10` rather than the PUM's `FC01`.
- **File size:** ~210 MB per daily integrated-parameter file; ~280–450 MB per daily spectra file
- **Official access:** https://data.marine.copernicus.eu/product/IBI_ANALYSISFORECAST_WAV_005_005/description
- **Licence:** Copernicus Marine Service licence (free with registration)

---

## Version history

### 24 November 2026 — IBI-V9 (current; PUM Issue 6.0)
- MFWAM version and data assimilation scheme updated (system `IBI36-WAV-NRT_v9`)
- **Sea level anomaly from IBI-PHY NRT** added as forcing, alongside surface currents
- **Altimeters assimilated at 5 Hz**
- **New dataset: full wave spectra at 1/12°** (30 frequencies × 36 directions), with new 1/12° static files
- `processing_status` / `forecast_reference_time` variables; all datasets re-versioned to `_202611`, with the 2-year archive regenerated with V9

### November 2024 — IBI-V8
- Model resolution increased from 1/20° (~5 km) to 1/36° (~2.7 km)
- Data assimilation upgrade: SWOT-NADIR and HY2B altimetric data added

### November 2023 — IBI-V7
- Model system update: same code and set-up as the IBI multiyear wave reanalysis product (`IBI_MULTIYEAR_WAV_005_006`), but maintaining 1/20° resolution
- New output variables: maximum crest height (VMXL) and maximum crest-to-trough height (VCMX)
- Static files updated, product and datasets renamed

### November 2022 — IBI-V6
- Data assimilation system upgraded to include directional wave spectra from CFOSAT and Sentinel-1A (in addition to multi-sensor SWH)
- Adapted to new Copernicus Marine template

### December 2020 — IBI-V6
- Forecast extension to 10 days for the second daily cycle (12H)

### July 2020 — IBI-V6
- Major upgrade: SWH altimeter data assimilation implemented (Optimal Interpolation)
- Surface currents forcing from IBI ocean circulation model introduced
- Upgraded MFWAM model code with improvements from the FP7 MyWave project
- Internal wave-to-ocean coupling parameters (surface stress, mixed-layer turbulence) added for use in the IBI ocean model run

### December 2019 — IBI-V5
- ECMWF wind forcing temporal resolution enhanced from 3-hourly to hourly

### July 2019 — IBI-V5
- Major spatial resolution increase from 0.10° to 0.05°
- New dataset for static files

### March 2018 — IBI-V4
- Minor model update improving surface stress characterization (new wave dissipation, sheltering parameter, Phillips spectrum tail for high-frequency part)

### April 2017 — IBI-V3
- Initial release of the IBI MFC Wave operational system

---

## Relationship to other wave products
IBIWAM occupies a distinct niche in the repository's wave model coverage:

### Shared model core, different systems
IBIWAM, [MFWAM Copernicus (global)](../../global/france/mfwam-copernicus.md), and [MFWAM GLOB01](../../global/france/mfwam-global-france.md) all use the MFWAM core but are run as separate operational systems with different resolutions, different forcings, different assimilation schemes, and different operators. Users should choose based on coverage and resolution needs:
- **IBIWAM** — highest resolution (1/36°) for IBI domain, with currents- and sea-level-wave coupling, directional spectral DA, and published 2-D spectra
- **MFWAM Copernicus (global)** — 1/12° globally, multi-satellite SWH + SAR spectral DA, no ocean coupling
- **MFWAM GLOB01** — 0.1° globally, hourly short-range output, no DA, no registration required

### Overlapping regional coverage
- **[WW3-WARP](../france/ww3-warp-france.md)** — Météo-France's WAVEWATCH III Atlantic regional product, distributed via data.gouv.fr. Uses a different model family (WW3 vs WAM/MFWAM), different operator (Météo-France vs NOW Systems/CESGA), different distribution, no documented data assimilation, and no documented currents-wave coupling. The two products overlap geographically but differ fundamentally in physics and system design.

### Sister Copernicus Marine regional wave products
- **[BAL MFC-WW3 (formerly BALWAM)](../finland/bal-mfc-ww3.md)** — Baltic Sea (FMI, Finland)
- **[MEDWAM](../greece/medwam.md)** — Mediterranean Sea (HCMR, Greece)

IBIWAM (IBI), MEDWAM (Med), and the Baltic wave product are each run by a different national institute and each coupled to a companion physics product. Only IBIWAM and MEDWAM also assimilate wave observations; the Baltic product does not.

### Historical link to the NWS wave product (2023–2025)
Between September 2023 and November 2025, the Copernicus Marine North-West European Shelf wave product (`NWSHELF_ANALYSISFORECAST_WAV_004_014`) was operationally an **extraction of the IBI system** cropped to the NWS domain. Users pulling NWS wave data in that period were receiving IBIWAM output under a different product identifier — including the November 2024 upgrade to 1/36° resolution and the addition of SWOT-NADIR and HY2B altimetric data assimilation.

In November 2025, the NWS wave product was re-introduced by the UK Met Office as a genuinely independent system based on WAVEWATCH III v7.1 coupled to NEMO AMM15 (see the [AMM15-WW3 entry](../uk/amm15-ww3-uk.md)). From that point forward, IBIWAM and the NWS wave product are separate operational systems with different operators, different model cores, and different methodologies.

The IBI domain continues to extend from 19°W–5°E, 26°N–56°N, which still overlaps geographically with the southern portion of the NWS domain (Bay of Biscay, Celtic Sea, Irish Sea approaches, western English Channel). Users working in this overlap region now have two separate operational wave products to choose from.

---

## Notes
- IBIWAM is one of the few operational regional wave systems in open distribution with genuine **two-way coupling to an ocean physics model** — wave outputs feed the IBI NEMO ocean model's subsequent run, not just the other way around. This closer integration is documented in Toledano et al. (2022).
- The domain extends substantially south into Moroccan and North African Atlantic waters, making IBIWAM relevant for users focused on Canary Current dynamics or Mauritanian/Moroccan coastal forecasting — uses that would normally look to a global product.
- The operator pairing of NOW Systems (formerly Nologin) + CESGA is unusual for operational NWP and oceanographic distribution: NOW Systems provides the operational suite while CESGA (a public supercomputing centre in Galicia) provides the compute infrastructure. Both are Spanish entities. NOW Systems is also the Production Unit for the IBI physics and the Copernicus redistribution of CIOPS-East (NWATL).
- The product uses the same underlying MFWAM code base as Météo-France's global wave product (ECWAM-IFS-47R1), but with separately tuned physics, different resolution, and a different DA configuration specific to the IBI region.
- IBI-V8 (November 2024) added SWOT-NADIR and HaiYang-2B to the DA. IBI-V9 (November 2026) moved the main altimeters to 5 Hz sampling but no longer lists SWOT-NADIR (see *Data assimilation*).
- From September 2023 to November 2025, IBIWAM's operational output was also re-distributed under the Copernicus NWS wave product identifier (`NWSHELF_ANALYSISFORECAST_WAV_004_014`) as an extraction cropped to the NWS domain. The NWS product has since been taken over by the UK Met Office as an independent system. See the [AMM15-WW3 entry](../uk/amm15-ww3-uk.md) for the current NWS system and the historical transition.

---

## Official documentation
- Product page: https://data.marine.copernicus.eu/product/IBI_ANALYSISFORECAST_WAV_005_005/description
- **Product User Manual (PUM), Issue 6.0, November 2026:** https://documentation.marine.copernicus.eu/PUM/CMEMS-IBI-PUM-005-005.pdf
- Quality Information Document (QUID): https://catalogue.marine.copernicus.eu/documents/QUID/CMEMS-IBI-QUID-005-005.pdf
- Key reference paper: Toledano et al. (2022), "Impacts of an Altimetric Wave Data Assimilation Scheme and Currents-Wave Coupling in an Operational Wave System: The New Copernicus Marine IBI Wave Forecast Service," *J. Mar. Sci. Eng.*, 10(4), 457. https://doi.org/10.3390/jmse10040457
- Nologin: https://nologin.es/
- CESGA: https://www.cesga.es/
- Copernicus Marine Service: https://marine.copernicus.eu/
