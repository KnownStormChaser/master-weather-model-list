# BAM (Brazilian Global Atmospheric Model)

## What this model is
The Brazilian Global Atmospheric Model (BAM) is the global spectral numerical weather prediction (NWP) model developed and run by CPTEC/INPE. It has been CPTEC's operational global medium-range model since January 2016, and its public run produces an 11-day deterministic forecast once a day.

BAM is also the atmospheric component of the Brazilian Earth System Model (BESM) and is used for CPTEC's subseasonal and seasonal products. Since September 2026, INPE's new [MONAN](./monan-cptec.md) model is the institute's official operational NWP model; BAM forecasts continue to be produced during the transition (see **Notes**).

---

## Who runs it
- **Organization:** CPTEC/INPE (Center for Weather Forecasting and Climate Studies / National Institute for Space Research)
- **Country / region:** Brazil

---

## What area it covers
- **Coverage:** Global
- **Distributed grid (live-verified):** 2000 × 1000 = 2,000,000 points at a nominal 0.18° spacing. Longitudes 0° to 359.82°E; latitudes ±89.91° (per the GrADS `.ctl` descriptor). Rows are stored **north to south** (row 0 is the Arctic, the last row is Antarctica).
- **Grid type:** 2000 × 1000 is the size of the quadratic Gaussian grid that goes with T666 truncation (3 × 666 + 1 → 2000 longitudes, 1000 latitudes), so the native transform grid is most likely Gaussian. The distribution, however, describes it as a regular lat/lon grid, and the GRIB header and GrADS descriptor disagree with each other (see *Decoding notes*). Exact latitudes are therefore not encoded in the files (TBD).

---

## Basic details
- **Model type:** Deterministic global NWP
- **Model system / core:** BAM spectral dynamical core (CPTEC's own code, descended from the CPTEC/COLA AGCM); semi-implicit spectral model in a UV formulation, with a monotonic two-time-level semi-Lagrangian scheme for moisture, microphysics and tracer transport. The operational run uses the **hybrid** vertical coordinate version (BAM-H), per CPTEC's CPTECModels package ("TQ0666L064 / Hybrid").
- **Dynamical formulation:** Hydrostatic (Figueroa et al., 2016)
- **Convection-allowing:** No (~20 km global resolution, parameterized convection)
- **Operational configuration:** TQ0666L064 — triangular spectral truncation T666 with a quadratic transform grid, 64 vertical levels (from the dataserver directory and file names)
- **Horizontal resolution:** ~20 km (T666; 0.18° distributed grid)
- **Grid dimensions:** 2000 × 1000 (see *What area it covers*)
- **Vertical levels:** 64 model levels. The distribution carries **33 pressure levels** only, no model-level fields.
- **Model top:** TBD. The highest distributed level is 3 hPa.
- **Forecast length:** 264 hours (11 days)
- **Update frequency / cycles:** 1× daily (00 UTC). No other cycle has been published on the dataserver since the archive starts (1 January 2025).
- **Temporal output resolution:** 6-hourly (45 time steps, 0 to 264 h)

---

## Data assimilation
- **Data assimilation:** Not part of the public TQ0666 run (TBD). The run is a forecast started from an external analysis.
- **Analysis source (inferred):** Every public file is named `GPOSNMC…`, and the `.lst` file lists paths under `/forecast/NMC/`. In BAM's own run scripts, `NMC` is the default label for an initial condition taken from an **NCEP analysis** (`GANLNMC…` input files). CPTEC's own SMNA analyses carry a `CPT` label instead. This strongly suggests the 20 km run starts from NCEP GDAS/GFS analyses, not from SMNA (TBD, not confirmed by CPTEC).
- **Initialization:** Each cycle publishes two initial states. `.icn` is the initial condition, and `.inz` is a second initial state that differs substantially from it (live-verified: up to ~10 hPa in surface pressure, ~5 K at 500 hPa, ~31 K in 2 m temperature on 2026-12-08). Given that BAM uses diabatic nonlinear normal-mode initialization (Figueroa et al., 2016), `.inz` is most likely the normal-mode-initialized state (TBD).
- **CPTEC's own system (SMNA):** CPTEC's data assimilation system, SMNA (Sistema de Modelagem Numérica e Assimilação de dados), couples the hybrid-coordinate BAM with **GSI** using **3D-Var**. It was described as pre-operational in 2025 publications. Its output was published separately at the coarser TQ0299L064 resolution, and that stream has not published since 27 August 2026 (see **Notes**).

---

## What it provides
Deterministic global forecasts. Each forecast step file holds **487 GRIB1 messages** (71 variables). The analysis files and the 0 h step hold **449 messages** (33 variables, no fluxes, precipitation or diagnostics).

**Upper-air fields — 33 pressure levels:** 1020, 1000, 975, 950, 925, 900, 875, 850, 825, 800, 775, 750, 725, 700, 675, 650, 600, 550, 500, 450, 400, 350, 300, 250, 200, 150, 100, 70, 50, 30, 20, 10, 3 hPa
- Temperature, geopotential height, U/V wind, omega (vertical velocity)
- Relative humidity (as a 0–1 fraction, not %) and specific humidity
- Relative vorticity, stream function and velocity potential
- Prognostic cloud liquid and cloud ice mixing ratios, and prognostic cloud fraction (cloud liquid is published as all-zero fields above 200 hPa, cloud ice and cloud fraction above 70 hPa)

**Surface and near-surface fields** (forecast steps):
- **Pressure:** surface pressure, mean sea level pressure (pressure tendency is also listed but is all zeros; see *Decoding notes*)
- **Temperature and humidity:** 2 m temperature, dew point and specific humidity; surface relative humidity; surface air, skin and ground-cover temperatures; 6-hour mean, maximum and minimum 2 m temperature; time-mean 2 m specific humidity and surface temperature
- **Wind:** 10 m U/V wind (instantaneous and time-mean); wind speed and direction at 10, 50 and 100 m; lowest-model-level U/V wind; surface wind stress
- **Precipitation:** total, convective and snowfall, each for the preceding 6-hour interval
- **Soil:** deep soil temperature; soil wetness of the surface, root zone and drainage zone (0–1)
- **Radiation and fluxes:** sensible and latent heat flux; surface downward/upward longwave and shortwave; shortwave absorbed at the ground; outgoing longwave and upward shortwave at the top of the atmosphere
- **Cloud and column:** total cloud cover, precipitable water, total column ozone (Dobson units)
- **Stability and severe weather:** CAPE, CIN, K-index, Total Totals, best (4-layer) lifted index, SWEAT index
- **Specialty fields:** partial oxygen density at 2 m and a "health index" field (both g m⁻³), which are unusual for an NWP model
- **Static fields:** topography and land–sea mask (repeated in every file)

---

## Data availability
- **Is the data free?** Yes (free of charge, no registration)
- **License:** No license or terms of use are stated on the CPTEC dataserver. INPE's Open Data Plan (PDA 2025–2027) lists "BAM GLOBAL" (TQ0666L064, daily) as open data that is not yet catalogued on the Portal Brasileiro de Dados Abertos, with publication there scheduled for **June 2027**. CPTEC's sibling WRF and BRAMS datasets were catalogued there in August 2026 under Creative Commons Attribution, so the same terms are likely, but this is not yet confirmed (TBD).
- **Is the data downloadable?** Yes
- **Data formats:** GRIB1 (edition 1, not GRIB2), simple packing, plus GrADS descriptors
- **Official download location:**
  https://dataserver.cptec.inpe.br/dataserver_modelos/bam/TQ0666L064/brutos/

Plain Apache directory listings over HTTPS, with no authentication. Byte-range requests work, so single GRIB messages can be pulled using the offsets in the `.inv` files.

**Directory structure:** `brutos/<YYYY>/<MM>/<DD>/00/`

**File naming:** `GPOSNMC<init><valid>P.<type>.TQ0666L064.<ext>`, where `<init>` and `<valid>` are `YYYYMMDDHH` and `<type>` is:
- `icn` — initial condition (0 h)
- `inz` — second (most likely normal-mode-initialized) initial state (0 h)
- `fct` — forecast steps, 0 to 264 h every 6 h. **The 0 h `fct` file is a duplicate of `icn`** (identical inventory, and the sampled messages are byte-identical).

Example: `GPOSNMC20261208002026121900P.fct.TQ0666L064.grb` is the 264 h forecast from the 2026-12-08 00 UTC run.

**Companion files:** Each GRIB file has a GrADS descriptor (`.ctl`), a GrADS index (`.idx`) and a wgrib inventory (`.inv`). Each cycle also has one template descriptor covering all 45 forecast steps (`GPOSNMC<init>P.fct.TQ0666L064.ctl`, with its own `.idx`), and a `.lst` file at the final step listing the run's files.

**Volume (live-verified):** `icn` and `inz` are ~1.57 GB each and each forecast step is ~1.70 GB, for **47 GRIB files and ~79 GB per cycle**.

**Archive (live-verified, December 2026):** Complete daily 00 UTC runs from **1 January 2025** to the present. All 707 days checked had the full set of 47 GRIB files. No earlier years are on the server.

**Latency (live-verified from listing timestamps, which are UTC):** Since 24 March 2026, the first GRIB file appears at about **T+6 h 20 m** and the last at about **T+6 h 35 m**. Before that, a run finished at about T+8 h 20 m. Late runs (about 12–24 h) occur a few times a year, and a few 2025–2026 runs were filled in weeks or months later.

---

## Notes

### Decoding notes (live-verified)
- **The GRIB grid header is inconsistent and breaks common tools.** Every message says `regular_ll`, 2000 × 1000, 0.18° steps, first latitude −90°, last latitude +90°, with `jScansPositively = 0` (north to south). The latitude order contradicts the scanning flag, and 1000 rows at 0.18° cannot span −90° to +90°. ecCodes refuses to build coordinates ("Grid description is wrong or inconsistent"), so **cfgrib / xarray fail to open the files**. Reading the raw values works, and the data really are stored north to south.
  - **Workaround:** rewrite the two latitude keys so they match the GrADS descriptor. cfgrib then opens the files with correct orientation (verified):
    ```bash
    grib_set -s latitudeOfFirstGridPointInDegrees=89.91,latitudeOfLastGridPointInDegrees=-89.91 in.grb out.grb
    ```
    This gives the same regular 0.18° approximation that GrADS uses (`ydef 1000 linear -89.910 0.18` with `options yrev`), not true Gaussian latitudes.
- **Encoding:** GRIB1, centre 46 (`sbsj`, CPTEC/INPE), sub-centre 0, `generatingProcessIdentifier = 0`, parameter table version **254** (a CPTEC local table). Most fields are packed at 16 bits per value. Cloud mixing ratios and cloud fraction, the stability indices and maximum/minimum temperature use 8 bits.
- **Parameter names:** ecCodes and the wgrib `.inv` files decode table 254 with NCEP-style names that do not match CPTEC's meanings. For example, cloud liquid, cloud ice and cloud fraction (codes 186, 185, 176) appear as `amsl`, `amdl`, `bslh`, and partial oxygen density (155) appears as `fdlu`; several codes decode as `unknown`. **Use the variable names and descriptions in the `.ctl` files.** The descriptor also uses non-obvious names, such as `FCOR` for stream function and `POTV` for velocity potential.
- **Time encoding:** `unitOfTimeRange = 11` (6-hour units), so `P1` counts 6-hour steps (`P1 = 44` is 264 h).
- **Precipitation:** total, convective and snowfall are encoded as accumulations over the preceding 6-hour interval (time range indicator 4, `P1`–`P2` = previous step to current step). They are **per-interval values, not run totals.** The `.ctl` gives their unit as **kg m⁻² day⁻¹**, i.e. a rate averaged over the interval.
- **Time-mean and extreme fields are not flagged as such.** The time-mean 2 m temperature, humidity and 10 m wind, the time-mean surface temperature and the 2 m maximum/minimum temperature are all encoded as instantaneous fields (time range indicator 0). The averaging period is presumably the preceding 6 hours (TBD).
- **Land–sea mask convention:** values are **−1 over land and +1 over sea**, not the 0/1 that the descriptor states.
- **Spectral ripples:** Many fields are synthesized from spectral coefficients and show small overshoots outside their physical range. Examples: soil wetness from −1.1 to 2.5, cloud cover from −0.5 to 1.35, surface relative humidity up to 1.22, slightly negative precipitation, wind direction up to ~386°, and topography of 0.028 m over the open ocean. Clip bounded fields before use.
- **Dead and constant fields:** Pressure tendency (`TSPS`) is encoded with 0 bits and is identically zero. The upper-level cloud fields noted under *What it provides* are constant zero fields.
- **K-index units:** Values span roughly 220–340, which suggests the index is stored in kelvin (K-index + 273.15). The descriptor gives the unit as K (TBD).
- **Stability:** The `.ctl` descriptors and inventories are identical across the archive (January 2025, July 2025, March 2026 and December 2026 compared), so the output structure has not changed since at least the start of 2025.

### Context
- **MONAN transition:** INPE began official operation of MONAN (Model for Ocean, Land and Atmosphere Predictions; ~10 km, 00 and 12 UTC, 11 days) in September 2026 on the new Jaci supercomputer, as its new operational NWP model. INPE stated that BAM forecasts will continue to be produced temporarily. BAM's public run was still complete as of 8 December 2026, but **it may be retired once the transition ends.** See the [MONAN](./monan-cptec.md) entry for the successor's public 10 km global feed.
- **SMNA stream:** A BAM + GSI run at TQ0299L064 (~44 km) was published under `dataserver_modelos/smna/brutos/` (files prefixed `GPOSCPT`) from February 2023. It has published no new runs since 27 August 2026, so it is not catalogued separately.
- **Relationship to siblings:** CPTEC's regional [Eta](../../regional/brazil/eta-cptec.md), [WRF](../../regional/brazil/wrf-cptec.md) and [BRAMS](../../regional/brazil/brams-cptec.md) systems complement BAM, though their boundary source for the public feeds is not confirmed. BAM's atmospheric component also underlies the long-range [BESM](../../../long_range_models/global/brazil/besm-cptec.md) system, and BAM is plausibly the wind forcing for the [WWATCH](../../../wave_models/global/brazil/wwatch-cptec.md) global wave model (unconfirmed). A BAM-1.2 sub-seasonal configuration (11 members, 35 days, Wednesday and Thursday starts) is CPTEC's contribution to the [S2S](../../../long_range_models/global/multi-national/s2s.md) database, where it is non-commercial (CC BY-NC 4.0).
- **Physics (as described in Figueroa et al., 2016; current operational settings not confirmed):** Park–Bretherton shallow convection; Grell–Dévényi ensemble deep convection (or a modified version); Morrison two-moment bulk microphysics; RRTMG shortwave and longwave radiation with McICA; IBIS 2.6 land surface model.
- **Tooling:** CPTEC's Python package CPTECModels can read BAM output (`import cptecmodel.CPTEC_BAM`). GrADS reads the files directly with the supplied descriptors.

---

## Recent version history
- **September 2026:** INPE made MONAN its official operational NWP model. BAM continues to run "temporarily" in parallel; no end date has been announced.
- **24 March 2026:** Publication moved about 1 h 45 m earlier (the last file now arrives ~T+6 h 35 m instead of ~T+8 h 20 m). The grid, variables and inventory did not change. The timing fits INPE's move of operations from the Tupã supercomputer (whose last module was due to be switched off in early 2026) to Jaci, but CPTEC has not confirmed the cause (TBD).
- **Date unknown (TBD):** The operational configuration changed from 96 to 64 vertical levels with the hybrid-coordinate BAM-H. The current public run is TQ0666L064.
- **1 January 2016:** BAM became CPTEC's operational global model at TQ666L96 (~20 km, 96 levels), replacing the previous TQ299L64 (~45 km) global model.

---

## Official documentation
- CPTEC/INPE model data server: https://dataserver.cptec.inpe.br/dataserver_modelos/bam/
- CPTECModels documentation: https://cptec-model.readthedocs.io/en/latest/usage.html#modelos-disponiveis
- SMNA (BAM + GSI) source repository: https://github.com/GAD-DIMNT-CPTEC/SMNA-current
- INPE Open Data Plan 2025–2027: https://www.gov.br/inpe/pt-br/acesso-a-informacao/dados-abertos/repositorio-de-arquivos/pda_inpe_25_27_v3.pdf
- CPTEC/INPE: https://www.cptec.inpe.br/

### Key references
- Figueroa, S. N., et al., 2016: The Brazilian Global Atmospheric Model (BAM): Performance for Tropical Rainfall Forecasting and Sensitivity to Convective Scheme and Horizontal Resolution. *Wea. Forecasting*, **31**(5). https://journals.ametsoc.org/view/journals/wefo/31/5/waf-d-16-0062_1.xml
