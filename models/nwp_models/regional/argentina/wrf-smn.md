# WRF-SMN Argentina

## What this model is
WRF-SMN Argentina is a high-resolution, convection-permitting regional deterministic numerical weather prediction (NWP) model operated by Argentina's national weather service for short-range forecasting over Argentina and surrounding parts of South America.

It is based on the **WRF-ARW (Advanced Research WRF)** dynamical core. SMN's documentation describes the operational version as WRF 4.0 (with the dynamical core as documented in Skamarock et al. 2019).

---

## Who runs it
- **Organization:** Servicio Meteorológico Nacional (SMN-Arg)
- **Country / region:** Argentina

---

## What area it covers
- **Coverage:** Argentina, Chile, Uruguay, Paraguay, and parts of Bolivia and Brazil, plus adjacent oceans
- **Map projection:** Lambert conformal
- **Grid center:** ~35°S, 65°W
- **Grid dimensions:** 999 × 1249 grid points (x × y), 4 km spacing
- **Extent:** 56.85°S–11.65°S, 94.33°W–35.67°W (from the files' `min_lat`/`max_lat`/`min_lon`/`max_lon` attributes, verified 2026-12-10)

---

## Basic details
- **Model type:** Regional deterministic NWP
- **Model system / core:** WRF-ARW (version 4.0 per SMN documentation and the output files). The public dataset is the deterministic component (**SAP.SMN-DET**) of SMN's *Sistema de Asimilación de datos y Pronóstico numérico* (SAP.SMN), which also has a data-assimilation component (SAP.SMN-ANA) and a 4 km ensemble (SAP.SMN-ENS). The ensemble is not in the public bucket.
- **Dynamical formulation:** Non-hydrostatic
- **Convection-allowing:** Yes (4 km grid; cumulus parameterization disabled, deep convection explicitly resolved)
- **Horizontal resolution:** ~4 km
- **Vertical levels:** 45
- **Model top:** ~10 hPa
- **Forecast length:** Up to 72 hours
- **Update frequency / cycles:** 4× daily (00, 06, 12, 18 UTC) **since 2023-06-01**; only 00 and 12 UTC before that. The AWS Open Data registry still describes "two forecast cycles a day initialized at 00 UTC and 12 UTC" (re-checked 2026-12-10), which matches only the pre-June 2023 archive.
- **Observed publication latency (December 2026):** a cycle's files land in the bucket about **2.4–2.9 h** after initialization (e.g. 00 UTC ≈ 02:25–02:55 UTC). Runs initialized from the GFS fallback (see *Initial and boundary conditions*) publish much earlier, at about T+0.6–1.3 h.
- **Temporal output resolution:** 10-minute precipitation (since 2023-01-01), hourly surface fields, plus daily Tmin/Tmax

---

## Initial and boundary conditions
- **Initial conditions:** normally the **SAP.SMN-ANA regional analysis**. Every output file names its initial condition in the `initial_condition` attribute, and most runs read `SAP.SMN-ANA - <cycle time>`. A minority read **`GFS-DET - <cycle time>`** instead — a GFS fallback, used on about 3% of runs in July 2026, 6% from 10 October to 9 November, and **15% (18 of 118) from 10 November to 9 December 2026**, across all four cycles. Fallback runs publish 1–2 hours earlier than normal ones, too early to use NOAA's GFS analysis for the same cycle, so they probably start from an earlier GFS run's forecast valid at the cycle time (an inference from the timing, **TBD**). Check the attribute if the initial state matters.
- **Lateral boundary conditions:** NCEP GFS (0.25°), hourly, per the documentation; not exposed in the file attributes.
- **Data assimilation:** Yes, through SAP.SMN-ANA, which became part of SMN's operational processes in **December 2024**. It is a **WRF-LETKF** (Local Ensemble Transform Kalman Filter) system at 4 km and 45 levels. It assimilates surface and automatic stations, ships, radiosondes, aircraft, scatterometer and geostationary satellite winds, AIRS/NUCAPS/geostationary temperature and humidity profiles, and radar reflectivity. It runs partial cycles restarted daily at 12 UTC and is driven by GEFS (Maldonado et al.). That paper still described SAP.SMN-DET as initialized from the GFS analysis, with the switch to the regional analysis in progress. The file attributes show the switch had happened by July 2026 at the latest.

---

## Physics configuration
Key physical parameterizations:
- **Microphysics:** WSM6 (single-moment, 6 hydrometeor classes)
- **Longwave radiation:** RRTM
- **Shortwave radiation:** Dudhia
- **Planetary boundary layer:** MYJ (Mellor–Yamada–Janjić)
- **Land surface model:** NOAH 4-layer (0–10 cm, 10–40 cm, 40–100 cm, 1–2 m)
- **Cumulus parameterization:** None (deep convection explicitly resolved)

The model uses a variable time step.

**Discrepancy (TBD):** the list above follows SMN's open-data documentation, which dates from 2022. A more recent SMN paper describing the current operational SAP.SMN-DET configuration (Ramírez et al., on the 16 December 2023 Buenos Aires event) gives **RRTMG** for both longwave and shortwave radiation and **Noah-MP** as the land surface model, with WSM6 and MYJ unchanged. The distributed files do not carry the physics options, so which is current cannot be confirmed from the data.

---

## What it provides
Deterministic forecasts of near-surface and atmospheric fields, distributed as:

**10-minute frequency:**
- Accumulated precipitation (`PP`) — each `10M` file holds the six 10-minute steps within one forecast hour

**Hourly:**
- 2 m temperature and relative humidity
- 10 m wind speed and direction
- Surface pressure
- Accumulated precipitation
- Incoming and outgoing longwave radiation
- Incoming shortwave radiation
- Soil temperature and soil moisture (top 0–10 cm layer)
- Freezing-level height (height AMSL of 0 °C isotherm)

**Daily:**
- Minimum and maximum 2 m temperature (`Tmin`, `Tmax`). The 00, 06 and 18 UTC runs have three daily files (`000`–`002`), each with both fields. The **12 UTC run has four** (`000`–`003`): `000` holds only `Tmax` (the first, partial day) and `003` only `Tmin`, with both fields in `001` and `002`. This has been the pattern since the archive began in 2022.

2 m temperature, 10 m wind speed, and the daily Tmin/Tmax products are **statistically debiased** against in-situ surface observations (Cutraro et al. 2020). If the debiasing procedure fails for a given file, raw model output is delivered instead.

---

## Data availability
- **Is the data free?** Yes
- **License:** Creative Commons Attribution 2.5 Argentina (CC BY 2.5 AR) — a localized port of CC BY 2.5. Allows sharing and adaptation including for commercial use, with attribution to SMN required. License deed: https://creativecommons.org/licenses/by/2.5/ar/deed.en
- **Is the data downloadable?** Yes
- **Data formats:** NetCDF (CF conventions)
- **Official download location:**
  - AWS Open Data Registry: https://registry.opendata.aws/smn-ar-wrf-dataset/
  - S3 bucket: `s3://smn-ar-wrf/` (region `us-west-2`)
  - Browser index: https://smn-ar-wrf.s3.amazonaws.com/index.html
  - CLI: `aws s3 ls --no-sign-request s3://smn-ar-wrf/`

File path convention:
`DATA/WRF/DET/{YYYY}/{MM}/{DD}/{HH}/WRFDETAR_{freq}_{YYYYMMDD}_{HH}_{fhr}.nc`
where `{freq}` is `10M`, `01H`, or `24H`, `{HH}` is the cycle (`00`, `06`, `12`, or `18`), and `{fhr}` is the lead time (3-digit, in hours for `10M`/`01H` and in days for `24H`). A complete cycle is 149 files (150 at 12 UTC): `01H` and `10M` leads 000–072, `24H` 000–002 (000–003 at 12 UTC). *(Verified against the live bucket, 2026-12-10.)*

**Archive:** complete back to **2022-01-01** and not rolling, so this is also a multi-year archive. Coverage grows in steps: 00/12 UTC with `01H` and `24H` files from 2022-01-01; `10M` files from 2023-01-01; 06/18 UTC cycles from 2023-06-01. Individual cycles are occasionally missing — ten in 2026 to date (2026-02-22 00, 06-02 06, 07-21 00, 07-22 00, 07-23 00 and 12, 08-23 12, 09-05 06, 11-19 00, 12-01 18 UTC). The bucket also holds a `DATA/WRF/DET/testing/` prefix with October 2025 test files and an `Unsaved/` prefix of 2022 query outputs; neither is part of the dataset.

---

## Notes
- WRF-SMN Argentina explicitly resolves deep convection and is optimized for high-impact weather over southern South America.
- The WRF version is **4.0**, confirmed from the live output files: every distributed file (all cycles, verified July and December 2026) carries `source = "OUTPUT FROM WRF V4.0 MODEL"`. So although SMN's documentation site dates from ~2022–2023, the operational model still reports V4.0 in its output — the version has not advanced despite the stale docs. (The attribute gives only the major version "V4.0", not a specific patch release.)
- Some surface variables (T2, magViento10, Tmax, Tmin) are post-processed with a statistical debiasing step against surface observations. The methodology is documented in Cutraro et al. 2020 (linked in *Official documentation*).
- The horizontal grid is described in the documentation as a Lambert-conformal projection centered at 35°S, 65°W with x and y coordinates expressed in metres relative to the grid center.
- For comparison with other South American regional WRF systems documented in this repository, see [WRF (IDEAM Regional Forecast System)](../colombia/wrf-ideam.md) for Colombia.

---

## Official documentation
- General information: https://odp-aws-smn.github.io/documentation_wrf_det_en/General_information/
- Data structure: https://odp-aws-smn.github.io/documentation_wrf_det_en/Data_structure/
- Data format: https://odp-aws-smn.github.io/documentation_wrf_det_en/Data_format/
- Data access: https://odp-aws-smn.github.io/documentation_wrf_det_en/Data_access/
- Documentation root (English): https://odp-aws-smn.github.io/documentation_wrf_det_en/
- Documentation root (Spanish): https://odp-aws-smn.github.io/documentation_wrf_det/
- AWS Open Data registry entry: https://registry.opendata.aws/smn-ar-wrf-dataset/
- Skamarock et al. (2019), *A Description of the Advanced Research WRF Model Version 4*, NCAR Technical Note NCAR/TN-556+STR. https://www2.mmm.ucar.edu/wrf/users/docs/technote/v4_technote.pdf
- Cutraro et al. (2020), debiasing methodology (SMN repository): http://repositorio.smn.gob.ar/handle/20.500.12160/1405
- Maldonado, P., F. Cutraro, M. E. Dillon, Y. García Skabar, C. Matsudo, M. Sacco, M. Alvarez Imaz, S. Righetti and S. Osores, *¿Cómo funciona el sistema de asimilación de datos y pronóstico numérico del Servicio Meteorológico Nacional?: Estado actual y retos futuros* (SAP.SMN overview): https://sedici.unlp.edu.ar/bitstream/handle/10915/193416/A1_T115.pdf-PDFA.pdf.pdf?sequence=1
- Ramírez, G. et al., *Evaluación del desempeño de los modelos MPAS y WRF durante el evento de alto impacto* (16 December 2023, Buenos Aires province; includes the current SAP.SMN-DET configuration): https://sedici.unlp.edu.ar/bitstream/handle/10915/193402/Documento_completo.pdf?sequence=1
- SMN model configuration report: http://repositorio.smn.gob.ar/handle/20.500.12160/1402
