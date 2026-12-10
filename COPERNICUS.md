# Copernicus Products

This page indexes all models in this repository that are distributed through the **Copernicus programme**, across four of its services: the Copernicus Marine Service (marine products), the Copernicus Atmosphere Monitoring Service (atmospheric composition), the Copernicus Climate Change Service (long-range prediction and reanalysis), and the Copernicus Emergency Management Service (flood and fire danger forecasting).

Copernicus is the European Union's Earth observation programme, coordinated by the European Commission with implementation by Mercator Ocean International (marine) and ECMWF (atmosphere, climate, and the computational side of emergency management). All products are free after self-registration. The licences differ by store (see below).

### Four data stores, not one

The single most practical thing to know about the Copernicus portfolio is that it is not served from one place. Each service has its own store and its own per-dataset licence acceptance. **Accounts are split in two:** the three ECMWF-run stores (ADS, CDS and EWDS) share one ECMWF account and one personal access token, used with the `cdsapi` client, while the Marine Data Store needs a separate Copernicus Marine account (username and password, used with the `copernicusmarine` toolbox; a Copernicus Data Space Ecosystem login also works):

| Service | Store | Products in this repository |
|---|---|---|
| Marine (CMEMS) | Marine Data Store (MDS) | 7 wave systems, 9 ocean physics systems, 1 tide and storm surge system |
| Atmosphere (CAMS) | Atmosphere Data Store (ADS) | 2 global, 1 regional ensemble |
| Climate Change (C3S) | Climate Data Store (CDS) | 3 seasonal systems, 4 reanalyses |
| Emergency Management (CEMS) | Early Warning Data Store (EWDS) | 4 flood systems, 1 fire danger system |

The licences differ too:
- **Marine:** the Copernicus Marine licence.
- **Atmosphere (CAMS) and climate (C3S seasonal and ERA5):** **CC-BY-4.0**. C3S seasonal also needs an *additional licence to use non-European contributions*, covering the NCEP, JMA, ECCC and BoM systems.
- **Fire danger:** CC-BY-4.0.
- **Flood products:** the **CEMS-FLOODS datasets licence**, which is not SPDX-identified.

See each product's entry for the exact terms.

This index exists because Copernicus products are operated by many different national institutes across Europe — the country-and-type directory structure of this repository reflects each product's **operator**, which is often not the country most users would intuitively associate with the product's **coverage area**. For example, the Black Sea wave product is operated by a German institute; the Arctic wave product is operated by Norway; the Iberian-Biscay-Irish wave product is operated by Spain but covers UK and Irish waters. This index makes the full Copernicus portfolio discoverable as a coherent whole.

---

## How Copernicus operational products work

Copernicus marine and atmospheric products are operated through a distributed network of **Production Units** (PUs) — national research institutes and meteorological services across Europe that each operate one or more operational systems on behalf of the programme. Products are delivered through centralized data portals (the Marine Data Store for marine products, the Atmosphere Data Store for atmospheric products), but the actual forecast production happens at the Production Unit.

Each product has:
- A **product identifier** (e.g., `BLKSEA_ANALYSISFORECAST_WAV_007_003`) that remains stable across version upgrades
- A **Production Unit** that runs the operational system
- A **Monitoring and Forecasting Centre (MFC)** or **Thematic Assembly Centre (TAC)** that coordinates the product family
- A **DOI** for citation

Products may change operator across their lifetime (the NWS wave product is a notable example — see that entry). The product identifier persists even when the underlying system is replaced.

---

## Copernicus Marine wave products

All six regional wave systems and the global wave system below are distributed through the Copernicus Marine Service (CMEMS). Together they provide near-complete coverage of European regional seas and adjacent waters.

### Global

#### [MFWAM Global (Copernicus)](./models/wave_models/global/france/mfwam-copernicus.md)
- **Production Unit:** Météo-France
- **Model core:** MFWAM (third-generation WAM derivative)
- **Resolution:** 1/12° (~8 km)
- **Forecast length:** 10 days, twice daily
- **Data assimilation:** Multi-satellite altimeter SWH + Sentinel-1 SAR wave spectra
- **Coupling:** None (ECMWF wind forcing only)
- **Product ID:** `GLOBAL_ANALYSISFORECAST_WAV_001_027`

### Regional

#### [BAL MFC-WW3 (formerly BALWAM) — Baltic Sea](./models/wave_models/regional/finland/bal-mfc-ww3.md)
- **Production Unit:** Finnish Meteorological Institute (FMI)
- **Country:** Finland
- **Model core:** WAVEWATCH III v7.14 (since November 2026; WAM Cycle 4.7 before)
- **Resolution:** 1 nautical mile (~1.85 km)
- **Forecast length:** 9 days, twice daily
- **Data assimilation:** None
- **Coupling:** Two-way between runs with Baltic physics (currents, sea level and ice in; Stokes drift back)
- **Product ID:** `BALTICSEA_ANALYSISFORECAST_WAV_003_010`

#### [MEDWAM — Mediterranean Sea](./models/wave_models/regional/greece/medwam.md)
- **Production Unit:** Hellenic Centre for Marine Research (HCMR)
- **Country:** Greece
- **Model core:** WAM Cycle 6 with ST6 physics (MEDWAM5, since November 2026)
- **Resolution:** 1/24° (~4.6 km)
- **Forecast length:** 10 days, twice daily
- **Data assimilation:** Multi-satellite altimeter SWH + U10 wind (OI)
- **Coupling:** One-way from Mediterranean physics (hourly currents, sea level)
- **Product ID:** `MEDSEA_ANALYSISFORECAST_WAV_006_017`

#### [IBIWAM — Iberian-Biscay-Irish waters](./models/wave_models/regional/spain/ibiwam.md)
- **Production Unit:** NOW Systems (formerly Nologin) / CESGA, with Météo-France
- **Country:** Spain
- **Model core:** MFWAM (ECWAM-IFS-47R1), IBI-V9 since November 2026
- **Resolution:** 1/36° (~2.7 km); full 2-D wave spectra at 1/12° since November 2026
- **Forecast length:** 5–10 days, twice daily
- **Data assimilation:** Multi-satellite altimeter SWH (5 Hz since November 2026) + CFOSAT spectra (OI)
- **Coupling:** Two-way with IBI ocean physics
- **Product ID:** `IBI_ANALYSISFORECAST_WAV_005_005`

#### [AMM15-WW3 — North-West European Shelf](./models/wave_models/regional/uk/amm15-ww3-uk.md)
- **Production Unit:** UK Met Office (since November 2025)
- **Country:** United Kingdom
- **Model core:** WAVEWATCH III v7.1 coupled to NEMO v3.6
- **Resolution:** 3–1.5 km SMC grid (delivered on 1/33° × 1/74°)
- **Forecast length:** 7 days, once daily
- **Data assimilation:** None (in current system)
- **Coupling:** Two-way online with NEMO AMM15 via OASIS3-MCT
- **Product ID:** `NWSHELF_ANALYSISFORECAST_WAV_004_014`
- **Note:** Between September 2023 and November 2025, this product was operationally an extraction of IBIWAM. See the entry for the full lineage.

#### [ARCWAM — Arctic Ocean](./models/wave_models/regional/norway/arcwam.md)
- **Production Unit:** MET Norway (ARC MFC)
- **Country:** Norway
- **Model core:** WAM Cycle 4.7 (with wave-under-ice modifications)
- **Resolution:** 3 km polar stereographic
- **Forecast length:** Alternating 5/10 days, twice daily
- **Data assimilation:** Multi-satellite altimeter SWH + U10 wind (OI) — added Nov 2024
- **Coupling:** One-way from ARC physics (sea ice, tidal currents)
- **Product ID:** `ARCTIC_ANALYSIS_FORECAST_WAV_002_014`

#### [BSeas7 — Black Sea and Sea of Azov](./models/wave_models/regional/germany/bseas7-blk.md)
- **Production Unit:** Helmholtz-Zentrum Hereon
- **Country:** Germany
- **Model core:** WAM Cycle 6
- **Resolution:** 1/40° (~2.5 km)
- **Forecast length:** 10 days, twice daily
- **Data assimilation:** Altimeter SWH + wind speed (OI)
- **Coupling:** One-way from Black Sea physics (SSH, surface currents)
- **Product ID:** `BLKSEA_ANALYSISFORECAST_WAV_007_003`

### Observations at a glance

Looking across this portfolio surfaces a few patterns worth knowing:

- **Model core diversity:** Five of the seven products use the WAM family (WAM Cycle 4.7, WAM Cycle 6, or MFWAM); two use WAVEWATCH III (AMM15-WW3, and the Baltic product since November 2026); the IBI and global products use MFWAM specifically. The Copernicus wave portfolio is mostly but not exclusively WAM-based.
- **Data assimilation coverage:** Most products have some form of altimetric DA. The exceptions include the Baltic product (closed basin, limited altimeter tracks; no DA under WAM or WW3) and AMM15-WW3 (current Met Office system doesn't run DA).
- **Coupling depth:** IBIWAM and AMM15-WW3 have two-way ocean-wave coupling, AMM15-WW3 online via OASIS3-MCT. The Baltic product exchanges fields both ways with its physics product between runs: currents, sea level and ice in, Stokes drift out. The others use one-way forcing from companion physics products.
- **Operator ≠ coverage:** BSeas7 (Black Sea) is German-operated; ARCWAM (Arctic) is Norwegian; MEDWAM (Mediterranean) is Greek; AMM15-WW3 (NW European Shelf) is British. The pattern is "whichever national institute invested in the relevant expertise," not geographical proximity.

---

## Copernicus Marine ocean physics products

The Copernicus Marine ocean physics products provide global and regional 3D ocean state forecasts — temperature, salinity, currents, sea level, mixed layer depth, and sea ice fields. These are distinct from the wave products (which forecast surface wave fields) and from the biogeochemistry products (which forecast nutrients, carbon, plankton, and oxygen).

### Global

#### [GLO12 (Mercator Global Ocean Physical Analysis and Forecast)](./models/ocean_models/global/france/glo12.md)
- **Production Unit:** Mercator Ocean International
- **Country:** France
- **Model core:** NEMO v3.6
- **Sea ice model:** LIM3 (11-category, EVP rheology)
- **Resolution:** 1/12° (~8 km), 50 vertical z-levels
- **Forecast length:** 10 days, daily updates
- **Data assimilation:** SAM2 (SEEK Kernel) 4D + IAU + 3D-Var bias correction; assimilates SST, SLA, sea ice concentration, and in-situ T/S profiles
- **Coupling:** Online to LIM3 sea ice; one-way wave forcing from MFWAM (added in v2.3, March 2026); one-way ECMWF IFS atmospheric forcing
- **Distinctive feature:** Two-tier analysis (NRT-analysis upgraded to best-analysis after ~2-3 weeks); SMOC derived product combining circulation, tides, and Stokes drift
- **Product ID:** `GLOBAL_ANALYSISFORECAST_PHY_001_024`


### Regional

#### [TOPAZ5 — Arctic Ocean](./models/ocean_models/regional/norway/topaz5.md)
- **Production Unit:** MET Norway (ARC MFC)
- **Country:** Norway
- **Model core:** HYCOM 2.2.98
- **Resolution:** 6.25 km
- **Forecast length:** 10 days (13 days on Thursdays)
- **Product ID:** `ARCTIC_ANALYSISFORECAST_PHY_002_001`

#### [BAL MFC-NEMO — Baltic Sea](./models/ocean_models/regional/sweden/bal-mfc-nemo.md)
- **Production Unit:** SMHI
- **Country:** Sweden
- **Model core:** NEMO 4.2.1
- **Resolution:** ~1 nautical mile (~1.85 km)
- **Forecast length:** 9 days, twice daily
- **Product ID:** `BALTICSEA_ANALYSISFORECAST_PHY_003_006`

#### [AMM15 — North-West European Shelf](./models/ocean_models/regional/uk/amm15-nws.md)
- **Production Unit:** UK Met Office
- **Country:** United Kingdom
- **Model core:** NEMO 3.6 (AMM15)
- **Resolution:** ~1.5 km (delivered on 1/33° × 1/74°)
- **Forecast length:** 7 days, plus 2 analysis days
- **Product ID:** `NWSHELF_ANALYSISFORECAST_PHY_004_013`

#### [AMM7 — North-West European Shelf, low resolution](./models/ocean_models/regional/uk/amm7-nws-lr.md)
- **Production Unit:** UK Met Office
- **Country:** United Kingdom
- **Model core:** NEMO 3.6 (AMM7)
- **Resolution:** ~7 km (1/9° × 1/15°)
- **Forecast length:** 7 days, plus 2 analysis days
- **Product ID:** `NWSHELF_ANALYSISFORECAST_PHY_LR_004_001`

#### [IBI-V7 — Iberia-Biscay-Ireland](./models/ocean_models/regional/spain/ibi-phy-005-001.md)
- **Production Unit:** NOW Systems, with CESGA supercomputing
- **Country:** Spain
- **Model core:** NEMO v3.6
- **Resolution:** 1/36° (~2–3 km)
- **Forecast length:** 10 days, daily
- **Product ID:** `IBI_ANALYSISFORECAST_PHY_005_001`

#### [Med-Physics — Mediterranean Sea](./models/ocean_models/regional/italy/med-phy-006-013.md)
- **Production Unit:** CMCC
- **Country:** Italy
- **Model core:** NEMO v5.0.1 + WW3 v6.07 (MFSeas11, since November 2026)
- **Resolution:** 1/24° (~4 km)
- **Forecast length:** 10 days, daily (5 days for 15-minute and hourly 3D datasets)
- **Product ID:** `MEDSEA_ANALYSISFORECAST_PHY_006_013`

#### [BLK-PHY — Black Sea and Marmara Sea](./models/ocean_models/regional/italy/blk-phy-007-001.md)
- **Production Unit:** CMCC
- **Country:** Italy
- **Model cores:** two separate systems under one product ID — NEMO v5.0.1 for the Black Sea (BSeas9 since November 2026; 1/40°, ~2.5 km, 10 days, 5 for hourly and 15-minute datasets) and SHYFEM v7.5.0 (U-TSS, MSeas1) for the Marmara Sea (1/160°, ~500 m, 8 days)
- **Product ID:** `BLKSEA_ANALYSISFORECAST_PHY_007_001`

#### [NWATL — Northwestern Atlantic (CIOPS-East)](./models/ocean_models/regional/canada/ciops-east-copernicus.md)
- **Production Unit:** NOW Systems (Spain), redistributing ECCC's CIOPS-East
- **Country:** Canada (modelling) / Spain (delivery)
- **Model core:** NEMO 3.6
- **Resolution:** ~2–2.5 km
- **Forecast length:** 48 hours
- **Product ID:** `NWATL_ANALYSISFORECAST_PHY_ICE_017_001`

#### [TOPAZ6 — Arctic tides and storm surge](./models/storm_surge_models/regional/norway/topaz6.md)
- **Production Unit:** MET Norway (ARC MFC)
- **Country:** Norway
- **Model core:** HYCOM v2.2.98 with CICE v5.1, no data assimilation
- **Resolution:** 3 km
- **Forecast length:** 10 days
- **Product ID:** `ARCTIC_ANALYSISFORECAST_PHY_TIDE_002_015`
- **Note:** filed under `storm_surge_models/` because the delivered product is surface sea level and currents at 15-minute cadence, with no 3D ocean state

### Observations at a glance

- **NEMO dominates, but not everywhere.** Eight of the ten products run NEMO (BLK-PHY only for its Black Sea half). The Arctic products (TOPAZ5, TOPAZ6) run HYCOM, and the Marmara Sea half of BLK-PHY runs the unstructured-mesh SHYFEM model.
- **One product ID can hide more than one system.** BLK-PHY delivers two unrelated models (NEMO for the Black Sea, SHYFEM for the Marmara Sea) with different resolutions, forecast lengths and delivery times under a single identifier.
- **Operators run several products.** CMCC runs both the Mediterranean and Black Sea physics, and the UK Met Office runs both North-West Shelf configurations. NOW Systems delivers both IBI and the Canadian-modelled NWATL product.
- **Not every Copernicus Marine product is European-modelled.** NWATL is ECCC's CIOPS-East, redistributed through Copernicus Marine by a Spanish Production Unit.
- **Peer system outside Copernicus:** GLO12's direct operational peer is NOAA's [Global RTOFS](./models/ocean_models/global/usa/rtofs-global.md), which uses HYCOM and CICE v4 instead of NEMO and LIM3. Both run at 1/12° resolution.
- **Reanalysis counterpart:** GLORYS12 is GLO12's matching reanalysis covering 1993–present. Not currently catalogued, but worth knowing about for users needing homogeneous long-term datasets.
- **AI counterpart:** GLONET is Mercator's neural ocean forecast trained on GLORYS12 data; currently a research/development product, not yet a fully operational system.

---

## Copernicus Atmosphere Monitoring Service (CAMS) products

CAMS is the atmospheric composition branch of Copernicus, coordinated by ECMWF. Products are distributed through the Atmosphere Data Store (ADS) rather than the Marine Data Store.

CAMS runs global atmospheric composition production in **two separate operational modes**: one for reactive gases and aerosols (CAMS Global), and one for long-lived greenhouse gases (CAMS Global GHG Forecasts). Both share the IFS model base but are distinct production systems with different data assimilation configurations, resolutions, and delivery schedules. A third regional production (CAMS Regional) covers European air quality via an 11-model ensemble.

### Global

#### [CAMS Global](./models/air_quality_models/global/eu/cams-global.md)
- **Production Unit:** ECMWF (on behalf of the EU)
- **Model core:** IFS (Integrated Forecasting System) with atmospheric composition modules — Cycle 50r1 since 12 May 2026
- **Resolution:** ~40 km (TL511), distributed at 0.4°
- **Forecast length:** 5 days, twice daily
- **Data assimilation:** 4D-Var with satellite composition retrievals (AOD, O3, CO, NO2, SO2)
- **Coupling:** Chemistry online-coupled within IFS
- **Product note:** Not a product identifier in the CMEMS sense — distributed through the ADS

#### [CAMS Global Greenhouse Gas Forecasts](./models/air_quality_models/global/eu/cams-ghg-global.md)
- **Production Unit:** ECMWF (on behalf of the EU)
- **Model core:** IFS (Integrated Forecasting System) with greenhouse gas modules
- **Resolution:** ~9 km forecast (~0.10°) / ~25 km analysis (~0.25°)
- **Forecast length:** 5 days, once daily
- **Data assimilation:** 4D-Var with GOSAT/TANSO and METOP-C/IASI satellite column retrievals (CO₂ and CH₄), plus TROPOMI CH₄ since Cycle 50r1 (May 2026)
- **Coupling:** GHG tracers online-coupled within IFS; biogenic CO₂ fluxes coupled via ECLand/CHTESSEL
- **Tracers:** CO₂ and CH₄ (long-lived greenhouse gases); the ADS dataset also serves carbon monoxide
- **Distribution:** Atmosphere Data Store (ADS), dataset `cams-global-greenhouse-gas-forecasts`
- **Note:** Separate operational production from CAMS Global. The two systems share the IFS base but assimilate different observations and are distributed as distinct products. The GHG forecast is initialized from a 4-day forecast of the analysis experiment rather than the analysis directly, due to the 2–4 day latency of satellite column retrievals.

### Regional

#### [CAMS Regional — European air quality ensemble](./models/air_quality_models/regional/eu/cams-regional.md)
- **Coordinating Unit:** ECMWF
- **Production:** 11 independent European models, each run by its own national institute
- **Model cores:** CHIMERE (INERIS), DEHM (Aarhus), EMEP (MET Norway), EURAD-IM (Jülich), GEM-AQ (IEP-NRI), LOTOS-EUROS (KNMI/TNO), MATCH (SMHI), MINNI (ENEA), MOCAGE (Météo-France), MONARCH (BSC), SILAM (FMI)
- **Resolution:** ~10 km ENSEMBLE grid (0.1°)
- **Forecast length:** 4 days (96 h), once daily
- **Data assimilation:** Each model performs independent surface-observation DA
- **Ensemble design:** Multi-model median, not perturbation-based
- **Current upgrade:** U11, live from the 25 November 2026 forecast (new emissions, 20 m and 8000 m levels, hazel pollen, deposition fluxes)
- **Countries:** France, Denmark, Norway, Germany, Poland, Netherlands, Sweden, Italy, Spain, Finland

Note that CAMS Regional is structurally very different from the other Copernicus products in this index: it's an ensemble of eleven independent models rather than a single system, with each contributing model being an operational product in its own right at its home institute.

### Observations at a glance

The CAMS product portfolio in this index surfaces a few patterns worth knowing:

- **Shared IFS base, separate production systems.** CAMS Global and CAMS Global GHG Forecasts both run on ECMWF's IFS but are operationally separate — different observations assimilated, different grids, different delivery cadences. They are not different variables of a single forecast.
- **Regional is structurally different.** CAMS Regional is a median ensemble of 11 independent national models rather than a single forecast system. Its architecture doesn't parallel the global products.
- **Reanalysis and inversion products are separate families.** The operational forecasts documented here have reanalysis and flux inversion counterparts (CAMS EGG4, CAMS inversion-optimised fluxes) that are not currently catalogued (the inversion fluxes are not reanalyses and fall outside the repository's scope) but are part of the same broader CAMS product family.
- **N₂O is not in the operational forecast.** The CAMS Global GHG Forecast covers CO₂ and CH₄ (and its ADS dataset also serves CO), but not nitrous oxide (N₂O), which is produced as part of the CAMS global inversion product instead.

---

## Copernicus Climate Change Service (C3S) products

C3S is the climate branch of Copernicus, coordinated by ECMWF, with products distributed through the Climate Data Store (CDS). Despite the "Climate Change" branding, the products indexed here are **operational seasonal prediction systems** and an **actively maintained reanalysis**, not climate projections. The seasonal systems are forward-looking forecasts on monthly initialisation cycles; the reanalysis is filed separately under [`reanalyses/`](./reanalyses/).

### Global

#### [C3S Seasonal Multi-System](./models/long_range_models/global/multi-national/c3s-seasonal.md)
- **Coordinating Unit:** ECMWF on behalf of the EU
- **Production:** 9 independently operated fully coupled seasonal systems from 8 centres
- **Contributing centres:** ECMWF, UK Met Office, Météo-France, DWD, CMCC, NCEP, JMA, ECCC (two systems), BoM
- **Common delivered grid:** 1° × 1° for all systems except JMA, which is delivered at 1.25° × 1.25°
- **Forecast length:** ~6–7 months, varying by system (184 to 215 days)
- **Ensemble design:** Multi-system; no single fixed total, per-system real-time sizes from 11 to 55
- **Release schedule:** ECMWF on the 6th of each month at 12 UTC; all other systems on the 10th
- **Per-contributor terms:** contributions from NCEP, JMA, ECCC and BoM are in-kind from non-European centres and carry an additional licence condition
- **Note:** succeeded EUROSIP, retired October 2019. The `system` keyword is load-bearing — a real-time forecast must be matched to the correct hindcast `system` value for anomalies to be computed correctly.

#### [SEAS5](./models/long_range_models/global/eu/seas5.md)
- **Production Unit:** ECMWF
- **Resolution:** TCO319/L91 (~36 km) atmosphere; 0.25° ORCA ocean, 75 levels
- **Forecast length:** 7 months, extended to 13 months once a season (the 13-month runs are not served on the CDS)
- **Ensemble size:** 51 members (25 in the 1981–2016 hindcasts)
- **Note:** ECMWF's own contribution to the C3S multi-system (`system=51`), and separately the driving system for three impact models indexed below — GloFAS Seasonal, EFAS Seasonal, and CEMS Fire Seasonal. SEAS6 is expected; see [`STATUS.md`](./STATUS.md).

### Regional

#### [ItaliaMeteo Seasonal Downscaling](./models/long_range_models/regional/italy/italiameteo-seas5-downscaling.md)
- **Production Unit:** Agenzia ItaliaMeteo
- **Country:** Italy
- **Resolution:** 0.1° (~10 km), 131 × 131 over 35–48°N, 6–19°E
- **Forecast length:** 4 calendar months
- **Note:** downstream of C3S rather than a C3S contribution. It is a quantile-mapped statistical downscaling of SEAS5 against ERA5-Land, obtained through the CDS but distributed by ItaliaMeteo under CC BY 4.0 via MeteoHub — so it appears in this index by provenance, not by distribution channel. Italy's actual contribution to the C3S multi-system is CMCC SPS4, an unrelated system.

### Reanalysis

#### [ERA5](./reanalyses/atmosphere/global/eu/era5.md)
- **Production Unit:** ECMWF
- **Coverage:** Global, 1940–present, updated daily about 5 days behind real time (preliminary ERA5T, replaced by final ERA5 after 2–3 months)
- **Resolution:** TL639 (~31 km) native, 137 levels to 0.01 hPa; delivered at 0.25° on 37 pressure levels on the CDS
- **Ensemble:** 10-member EDA at ~63 km, 3-hourly
- **Note:** the land-only ERA5-Land replay is not catalogued — it does not assimilate observations itself. See the ERA5 entry. ERA6 is in production as the successor.

#### [CERRA — Europe](./reanalyses/atmosphere/regional/sweden/cerra.md)
- **Production Unit:** SMHI (Sweden)
- **Coverage:** Europe, September 1984 to present, monthly updates about 3 months behind real time; back extension to 1961 in production
- **Resolution:** 5.5 km Lambert conformal (1069 × 1069), 106 levels to 1 hPa; 3D-Var every 3 hours
- **Ensemble:** 10-member CERRA-EDA at 11 km
- **Note:** driven by ERA5 at its boundaries. Its predecessor UERRA-HARMONIE (1961–2019) is still on the CDS but not catalogued, pending CERRA's back extension.

#### [CARRA2 — Arctic](./reanalyses/atmosphere/regional/norway/carra2.md)
- **Production Unit:** MET Norway (with Nordic met services, Météo-France and GEUS)
- **Coverage:** Pan-Arctic, September 1985 to December 2025; monthly near-real-time updates being implemented
- **Resolution:** 2.5 km polar stereographic (2869 × 2869 delivered), 65 levels; 3D-Var every 3 hours
- **Note:** listed on the CDS as "Pan-Arctic regional reanalysis" (`reanalysis-pan-carra`). Replaces CARRA1 (two domains, from 1990), which stays in production only until March 2027 and is not catalogued.

#### [CERRA-Land — Europe](./reanalyses/land/regional/france/cerra-land.md)
- **Production Unit:** Météo-France
- **Coverage:** Europe, September 1984 to December 2025, updated twice a year
- **Resolution:** 5.5 km on CERRA's grid; 14 soil layers, 12 snow layers
- **Note:** offline SURFEX land model driven by CERRA, with a daily MESCAN precipitation analysis that assimilates rain gauges. Since 4 December 2026 the CDS serves a corrected Version 2 for May 2021 – July 2025; Version 1 stays the default.

---

## Copernicus Emergency Management Service (CEMS) products

CEMS is the disaster-response branch of Copernicus, managed by the European Commission's Joint Research Centre with ECMWF as computational centre. Products are distributed through the Early Warning Data Store (EWDS).

CEMS-Flood comprises the Global and European Flood Awareness Systems, both running the open-source **LISFLOOD** hydrological model at different resolutions. CEMS-Fire runs the **Global ECMWF Fire Forecast (GEFF)** model, which implements three national fire danger rating systems in parallel.

### Flood — global

#### [GloFAS Forecast](./models/hydrological_models/global/eu/cems-glofas-forecast.md)
- **Model core:** LISFLOOD
- **Resolution:** 0.05° (~5 km), 90°N–60°S
- **Forecast length:** 15 days, daily at 00 UTC
- **Forcing:** IFS ENS (51 members), plus a separate deterministic AIFS Single-forced run (`aifs_single_forecast`, downloadable from v5.0)
- **Ensemble size:** 51, plus 1 AIFS run
- **Version:** v5.0 (operational 9 December 2026; EWDS switchover 10 December); v4.0 retained as legacy. Old API requests no longer work — see [`STATUS.md`](./STATUS.md)
- **Note:** until v5.0 the EWDS dataset was a **30-day** spliced product. That product was withdrawn, and lead times past day 15 moved to GloFAS Sub-seasonal. Days 1–15 of the two datasets are the same run.

#### [GloFAS Sub-seasonal](./models/hydrological_models/global/eu/cems-glofas-subseasonal.md)
- **Model core:** LISFLOOD
- **Resolution:** 0.05° (~5 km), 90°N–60°S
- **Forecast length:** 46 days, daily at 00 UTC
- **Forcing:** IFS ENS days 1–15, blended member by member into the extended-range ensemble to day 46
- **Ensemble size:** 51
- **Version:** v5.0 only; dataset new on 10 December 2026, archive from 2026-12-09
- **Note:** the configuration behind the GloFAS web portal since v4.3, downloadable for the first time

#### [GloFAS Seasonal](./models/hydrological_models/global/eu/cems-glofas-seasonal.md)
- **Model core:** LISFLOOD
- **Resolution:** 0.05° (~5 km)
- **Forecast length:** 215 days, monthly from the 1st, published on the 10th
- **Forcing:** downscaled **runoff** from SEAS5 — not meteorology
- **Ensemble size:** 51 (25 for 1981–2016 hindcast starts)
- **Version:** v5.0 (from 10 December 2026 on EWDS); v4.0 retained as legacy. The former seasonal reforecast dataset is merged in, covering 1981 to real time, but the v5.0 back-series is still being filled — see [`STATUS.md`](./STATUS.md)
- **Note:** the EWDS description said 123 days until v5.0; the forecast has been 215 days since June 2021, and the rewritten description now says so.

### Flood — Europe

#### [EFAS Seasonal](./models/hydrological_models/regional/eu/efas-seasonal.md)
- **Model core:** LISFLOOD
- **Resolution:** 1 arcminute (~1.4 km) — the finest hydrological forecast in this repository
- **Domain:** 22.75°N–72.25°N, 25.25°W–50.25°E (4530 × 2970 points)
- **Forecast length:** 215 days, monthly from the 1st
- **Forcing:** SEAS5 meteorology, 51 members
- **Version:** EFAS v5.6 (25 February 2026); forecasts carry their production version in file metadata
- **Note:** **the only openly available EFAS forecast product.** The EFAS medium-range forecast and historical simulation are both embargoed with real-time access restricted to EFAS partners; the seasonal product carries no such restriction.

### Fire danger — global

#### [CEMS Fire Seasonal](./models/fire_danger_models/global/eu/cems-fire-seasonal.md)
- **Model core:** GEFF (Global ECMWF Fire Forecast)
- **Rating systems:** Canadian FWI (7 indices), US NFDRS (4), Australian McArthur Mark 5 (3)
- **Resolution:** 1° × 1° (360 × 181 points), confirmed from decoded files; the EWDS catalogue bounding box is wrong
- **Forecast length:** 215 days, monthly from the 1st
- **Forcing:** SEAS5; 25 members to 2016, 51 from 2017
- **Licence:** CC-BY-4.0 — unlike the CEMS-FLOODS licence on the flood products
- **Status:** updates suspended from 16 November 2026 for a MARS archive restructure; the latest start available is 2026-10-01 — see [`STATUS.md`](./STATUS.md)
- **Note:** explicitly not a real-time service. The reforecast (1981–2016, ERA-Interim-initialised) lives inside the same dataset as the forecast, with the ensemble size and initialisation source both changing at the 2016/2017 boundary.

### Observations at a glance

- **Two LISFLOOD systems, one model, two resolutions.** GloFAS at 0.05° globally and EFAS at 1 arcminute over Europe run the same hydrological core with independent calibrations — 5,378 gauging stations for GloFAS v5.0 (1995 at v4.0), 1903 for EFAS v5.0.
- **The two seasonal flood chains are not the same design.** GloFAS Seasonal is forced with downscaled runoff from SEAS5; EFAS Seasonal is forced with SEAS5 meteorology. Their reference climatologies differ too — 1979–2025 for GloFAS v5.0 (1979–2022 at v4.0) against 1992–2022 for EFAS — so anomalies from the two are not directly comparable.
- **Embargo is product-specific, not service-wide.** Within EFAS, the medium-range forecast runs 30 days behind the public feed and the historical simulation 6 days behind, both with real-time access limited to partners, while the seasonal product is current. The CEMS-FLOODS licence's Article 12 restricted-data clause is what makes this possible under a single licence.
- **The operational daily fire danger forecast has no in-scope channel.** ECMWF directs real-time fire danger users to EFFIS web services, which expose the GEFF fields over WMS only. A WCS request against the EFFIS endpoint returns an error stating the rasters are tile-indexed without WCS metadata, and WCS 1.0.0 exposes only two static layers. The seasonal dataset is the only openly retrievable GEFF product. Canada's [CWFIS](./models/fire_danger_models/regional/canada/cwfis.md) is the national system that does publish an operational gridded forecast, through WCS.

---

## Finding Copernicus products elsewhere in the repository

Copernicus products also appear in topic-based indexes where relevant:

- [`AI_MODELS.md`](./AI_MODELS.md) — indexes the AI-related models. No Copernicus product in this index is itself AI-based, though ECMWF's AIFS line is adjacent to CAMS Global architecturally, and GloFAS has run a separate AIFS Single-forced forecast to 15-day lead time since v4.4 (10 September 2025), alongside the IFS ENS-forced ensemble. Since GloFAS v5.0 (10 December 2026) that run is downloadable on EWDS as the `aifs_single_forecast` product type. It is a downstream AI-influenced relationship not yet indexed there
- [`STATUS.md`](./STATUS.md) — tracks upcoming implementations and retirements

---

## What this index does not cover

- **Model-only historical simulations** (ERA5-Land, GloFAS and EFAS historical simulations, CEMS fire danger historical data) — these are driven by a reanalysis but do not assimilate observations themselves, so they fall outside the repository's reanalysis scope
- **Copernicus reanalyses not yet catalogued** — other Copernicus reanalyses (for example CAMS EAC4, GLORYS12 and the CMEMS regional reanalyses) may be added under [`reanalyses/`](./reanalyses/) over time
- **Reforecast and hindcast archives** (GloFAS and EFAS medium-range reforecasts, EFAS seasonal reforecasts) — historical-only, and covered within the parent forecast entries rather than given their own. Since GloFAS v5.0 the GloFAS seasonal reforecasts sit inside the seasonal forecast dataset itself
- **Copernicus Land and Security services** — these remain outside the repository's scope. Note that Climate Change (C3S) and Emergency Management (CEMS) products **are** now included where they are forward-looking operational forecasts: seasonal prediction under C3S, and flood and fire danger forecasting under CEMS. Their reanalyses fall under the repository's reanalysis rules; model-only historical simulations remain excluded.
- **Embargoed Copernicus forecasts** — the EFAS medium-range forecast (`efas-forecast`) is published with a 30-day delay and real-time access restricted to EFAS partners, which puts it outside the repository's open-access rule despite being a Copernicus forecast product
- **Copernicus products distributed only as rendered imagery** — the operational EFFIS and GWIS fire danger layers are served over WMS with no coverage retrieval available
- **Products available only through the legacy CMEMS Web API** — all products listed here are available through a current Copernicus data store
- **Copernicus Sentinel satellite data** — this is observational data, not model output

---

## Contributing

If a Copernicus product is added to the repository, please also add it to this index with a short summary matching the format above. The operator-country pattern is particularly worth noting in the entry — it's exactly the kind of non-obvious fact that makes this index useful.
