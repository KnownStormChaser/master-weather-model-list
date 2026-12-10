# IDEAM Monthly Climate Prediction (NMME downscaling, 0.05° Colombia)

## What this model is
This is **not an independent seasonal prediction system**. It is IDEAM's **statistical downscaling of the North American Multi-Model Ensemble ([NMME](../../global/multi-national/nmme.md))** over Colombia, the gridded basis of IDEAM's monthly *Informe de predicción climática a corto, mediano y largo plazo*. It covers precipitation, temperature (mean, maximum, minimum and absolute extremes), number of rain days, cloud cover, relative humidity and wind.

The downscaling uses **canonical correlation analysis (CCA)** in IRI's Climate Predictability Tool (CPT). NMME precipitation or surface temperature is the predictor, and observation-based fields over Colombia (stations, CHIRPS, ERA5, the IRI Data Library for Colombia) are the predictand. Output is one **deterministic estimate** per grid point (forecast, anomaly, percentage change) plus, for precipitation, **tercile and extreme-event probabilities**. It is issued **monthly** with a **six-month horizon**, on a **0.05° grid**.

The physics come entirely from the NMME member models; IDEAM's contribution is the statistical calibration and downscaling. Colombia runs no dynamical seasonal model of its own in this chain.

---

## Who runs it
- **Organization:** Instituto de Hidrología, Meteorología y Estudios Ambientales (IDEAM), Grupo de Modelamiento Numérico del Tiempo y el Clima, Subdirección de Meteorología
- **Country / region:** Colombia
- **Coordinating body / programme:** None directly. The driving forecasts come from NMME (via NOAA/CPC's international NMME products), so the product sits downstream of NMME without being an NMME contribution.

---

## What area it covers
- **Coverage:** Colombia and surrounding area (northwest South America, southern Caribbean, eastern Pacific)
- **Domain details:** Regular latitude–longitude grid, cell centres **4.975°S–14.975°N, 85.0°W–65.05°W**, **0.05° spacing, 400 × 400 points** (live-verified, 2026-12-09). Wind uses a coarser **0.25° grid, 81 × 81 points** (4.975°S–15.025°N, 85°W–65°W).
- **Masking differs by variable:** precipitation, cloud cover, relative humidity and wind cover the whole box, sea included. Mean / maximum / minimum temperature, the absolute extremes and the rain-day count are **masked to Colombian land** (about 38,600–39,800 of 160,000 points valid), consistent with their station-based predictand.

---

## Basic details
- **Model type:** Statistically downscaled long-range forecast — post-processed derivative of a multi-model ensemble; deterministic estimate plus tercile probabilities
- **Model system / core:** CCA in the Climate Predictability Tool, applied to NMME output. The precipitation predictand blends CHIRPS, ERA5, the IRI Data Library – Colombia and national stations; the temperature predictand uses the IRI Data Library – Colombia and national stations.
- **Range class:** Seasonal (monthly target periods out to six months)
- **Forecast length:** **6 monthly target periods** per issue (e.g. the November 2026 issue covers December 2026 → May 2027), plus **4 overlapping 3-month periods** for precipitation (DJF, JFM, FMA, MAM in the same issue). IDEAM labels month 1 "short term", months 2–3 "medium term" and months 4–6 "long term".
- **Initialization cadence:** **Monthly.** Files are written on about the **8th–14th** of each month (mostly the 9th–12th), after the NMME real-time release. The written report follows about a week later.
- **Ensemble generation:** Not applicable at this level. NMME's members feed the CCA, but no member fields are distributed.
- **Ensemble size:** None distributed — one deterministic field plus probabilities
- **Temporal output resolution:** Monthly (and 3-monthly for precipitation)
- **Output aggregation levels:** Monthly totals / means only; no daily or sub-monthly fields

---

## Downscaling method
*(This section replaces the template's "Coupled configuration" block. The coupled configurations belong to the NMME member models; see [NMME](../../global/multi-national/nmme.md), [CFSv2](../../global/usa/cfsv2.md) and [CanSIPS](../../global/canada/cansips.md). Nothing in those systems is re-run here.)*

- **Technique:** Canonical correlation analysis in CPT, with cross-validated selection of the number of predictor and predictand modes; precipitation is treated as **gamma-distributed**
- **Predictor:** NMME precipitation (for the precipitation products) or NMME surface mean temperature (for the temperature products). The predictor domain used in IDEAM's skill study is 5°S–15°N, 85°W–65°W, the same box as the output grid.
- **Predictand:** observed precipitation (stations, CHIRPS, ERA5, IRI Data Library – Colombia) or temperature (stations, IRI Data Library – Colombia)
- **Training period:** NMME hindcasts **1991–2020**; IDEAM's published skill assessment splits this into 1991–2005 (training) and 2006–2020 (test)
- **NMME models used:** IDEAM's 2025 skill study lists CFSv2, CanCM4i, GEM5-NEMO, GFDL, NASA, NCAR-CCSM4 and the NMME ensemble mean. That list predates the current NMME roster (see the NMME entry), so which models feed the live product, and how they are weighted, is **TBD**.
- **Cloud cover and relative humidity:** the files describe these predictions as "estimated with ERA5 reanalysis data" rather than "by the model ensemble", so their method may differ from the CCA chain (**TBD**)
- **Resolution change:** NMME's 1° grid → 0.05° (0.25° for wind)

---

## Initialization
Not applicable to this product directly. Atmosphere, ocean, sea-ice and land initialization are inherited from the NMME member models; see the [NMME](../../global/multi-national/nmme.md) entry.

**The NetCDF files record neither the issue date nor the target month.** Both are carried only by the file name and the server timestamp; see *File structure*.

---

## Hindcasts (reforecasts)
- **Hindcast period:** NMME hindcasts 1991–2020, used to train the CCA
- **Reference climatology period:** 1991–2020 in IDEAM's reports. The files label the climatology fields as **1992–2020** (stations / CHIRPS / ERA5) and **1992–2014** (ENACTS) for precipitation, and **1992–2020** (stations) / **1992–2014** (ENACTS) for temperature.
- **Distributed alongside forecasts?** **No.** Only real-time issues are published; the downscaled hindcasts are not on the server. Each forecast file does carry the reference climatology field, so anomalies can be reproduced from the file itself.

---

## What it provides

One NetCDF4 file per variable and target month. Variable names are in Spanish and include units in parentheses (verified on the November 2026 issue):

| Directory | Quantity | Fields per file | Grid / mask |
|---|---|---|---|
| `PREC/` | Monthly precipitation (mm) | `Prediccion(mm)`, `Climatologia(mm)`, `Anomalia(mm)`, `Cambio(%)`, `Prob_val_det(%)`, `Por debajo(%)`, `Normal(%)`, `Por encima(%)`, `Cond_mas_prob(%)`, `Prob_extremos(%)`, `SPI(mm)` | 0.05°, full box |
| `PREC_TRIM/` | 3-month precipitation | `Cambio(%)`, `ConProb(%)`, `Anomalia(mm)`, `SPI(mm)`, each suffixed with the season (e.g. `…DEF`) | 0.05°, full box |
| `TMED/`, `TMAX/`, `TMIN/` | Mean / max / min air temperature (°C) | `Prediccion(°C)`, `Climatologia(°C)`, `Anomalia(°C)` | 0.05°, land only |
| `TMAX_ABS/`, `TMIN_ABS/` | Absolute maximum / minimum temperature (°C) | `Prediccion(°C)` only | 0.05°, land only |
| `NDIASPRCP/` | Number of rain days | `Prediccion(dias)`, `Climatologia(dias)`, `Anomalia(dias)` | 0.05°, land only |
| `NUBOSIDAD/` | Cloud cover (%) | `Prediccion(%)`, `Climatologia(%)` | 0.05°, full box |
| `RELH/` | Relative humidity (%) | `Prediccion(%)`, `Climatologia(%)` | 0.05°, full box |
| `VIENTO/` | Wind speed and gust (km/h) | `Climatologia_vel`, `Climatologia_raf`, `Anomalia_vel`, `Anomalia_raf` — **no forecast field**; forecast = climatology + anomaly | 0.25°, full box |

**Precipitation probability fields:**
- `Por debajo` / `Normal` / `Por encima` are the tercile probabilities, relative to the reference climatology.
- `Cond_mas_prob` is the probability of the most likely tercile, **signed**: negative = below normal, positive = above normal, as on IDEAM's maps.
- `Prob_extremos` is the probability of falling below the 10th percentile (negative) or above the 90th (positive).
- `Prob_val_det` is the probability that the deterministic value occurs.

---

## File structure

```
/wrfideam/new_modelo/CPT/netcdf/{VAR}/ENSAMBLE_{VAR}_MENSUAL_{MM}_{YYYY}.nc
/wrfideam/new_modelo/CPT/netcdf/PREC_TRIM/ENSAMBLE_PREC_TRIMESTRAL_{MM}_{YYYY}.nc
                                                                    ^^^^^^^^^
                                                     target month (or first month of the 3-month period)
```

- **Files are keyed by target month, and each issue overwrites the files for the six months it covers.** Once a target month has passed, its file keeps the **last forecast issued for it** — the one-month-lead version. The directory is therefore an archive of shortest-lead forecasts, not of every issue. Earlier leads for the same month are lost, and the issue date can be recovered only from the server timestamp.
- **Archive depth (2026-12-09):** precipitation from target month May 2025; 3-month precipitation from JJA 2025; mean and minimum temperature from August 2025; maximum temperature and rain days from November 2025; cloud cover, humidity and wind from December 2025; absolute extremes from October 2026. Variables were added to the issue progressively over that period.
- **No CF metadata.** The files have no global attributes, no time dimension, and no units on the `latitude`/`longitude` coordinates. Variable names contain spaces and parentheses (`Por debajo(%)`), which some tools (CDO, older NCO) handle badly. xarray and netCDF4-python read them fine.
- **Schema change:** the oldest precipitation file (May 2025, 2.5 MB) carries only `Prediccion` and `Climatologia` with a 1991–2020 label; from June 2025 on, files carry the full field set above (~13 MB).
- **File sizes:** ~13 MB (precipitation), ~5 MB (3-month precipitation), ~3.7 MB (temperature, rain days), ~2.5 MB (cloud, humidity), ~1.2 MB (absolute extremes), ~0.2 MB (wind)

---

## Data availability
- **Is the data free?** Yes
- **License:** TBD. No licence is stated on IDEAM's modeling portal or in the files. IDEAM's general open-data documents describe its open datasets as published without legal restriction, but that is not attached to this portal — treat as unverified, as for the other IDEAM entries.
- **Is the data downloadable?** Yes — anonymous HTTP directory listing, no registration
- **Data formats:** NetCDF-4
- **Official download location:**
  https://bart.ideam.gov.co/wrfideam/new_modelo/CPT/netcdf/
- **Related material on the same server:** station-point text files (`CPT/txt/`), map images (`CPT/gif/`), the monthly reports (`CPT/informe/`, with `Informe.pdf` always the latest), presentations, and a geodatabase (`CPT/Geodabase/`).

---

## Notes
- **Category placement.** Like the [ItaliaMeteo seasonal downscaling](../italy/italiameteo-seas5-downscaling.md), this is a statistical post-processing layer over a dynamical seasonal system, documented with the long-range template. The *Coupled configuration* and *Initialization* blocks are replaced by pointers to the parent system.
- **Why this warrants a separate entry from NMME.** It differs in operator (IDEAM vs the NMME centres), domain and resolution (Colombia at 0.05° vs global 1°), method (CCA calibration against Colombian observations rather than raw model output), variable set (rain days, absolute temperature extremes, cloud, humidity, gusts), and output type (one calibrated deterministic field plus probabilities rather than member anomalies).
- **A second downscaled NMME product exists on the same server.** `NMME/NOAA/{NUBO,TMED,TMIN,WIND}/COLOMBIA/NetCDF/` (duplicated under `NMME/noaa-ire-era5/`) holds `Tabla_regular_*_0.05deg_{MM}_{YYYY}.nc` files: CF-1.8, 401 × 401 at 0.05°, forecast / climatology / anomaly. Their global title describes a combination of NMME, ERA5, the data cube and stations. It appeared in August 2026, covers seven target months, and was updated on 2026-11-19 and 2026-12-09. It looks like a parallel or next-generation pipeline (IDEAM's 2025 skill study refers to a "NextGen" methodology) and is undocumented, so it is noted here rather than catalogued (**TBD**).
- **Viewer and report products** (the monthly *Informe*, maps, and the CFSv2-based sub-seasonal images under `NMME/S2S_CFSv2/`) are rendered products and out of scope.
- **Same portal as** IDEAM's [WRF](../../../nwp_models/regional/colombia/wrf-ideam.md) and [GFS redistribution](../../../nwp_models/regional/colombia/gfs-ideam.md).

---

## Official documentation
- IDEAM modeling portal: https://bart.ideam.gov.co/wrfideam/
- Latest monthly report (*Informe de predicción climática a corto, mediano y largo plazo*): https://bart.ideam.gov.co/wrfideam/new_modelo/CPT/informe/Informe.pdf
- Ruiz Murcia, J. F. & Melo Franco, J. Y. (2025), *Habilidad predictiva de los modelos de la NOAA para predecir la precipitación en Colombia*, IDEAM, ISBN 978-958-5489-41-7: https://bart.ideam.gov.co/wrfideam/new_modelo/DOCUMENTOS/2025/HabilidadNOAA_V3%20publicado.pdf
- Ruiz Murcia, F. & Melo Franco, J. (2020), *Aspectos metodológicos de la predicción climática mensual de la precipitación en Colombia* (Nota Técnica IDEAM–METEO/001-2020): https://bart.ideam.gov.co/wrfideam/new_modelo/DOCUMENTOS/2020/NT_001_2020.pdf
- Ruiz, J.F. & Melo, J.Y. (2025), *Guía rápida de usuario para consultar el portal de modelación numérica de tiempo y clima del IDEAM*: https://bart.ideam.gov.co/wrfideam/new_modelo/DOCUMENTOS/2025/Guia_portal_modelos.pdf
- Parent system: [NMME](../../global/multi-national/nmme.md)

---

*Live-verified against the November 2026 issue (target months December 2026 – May 2027) and the archived files back to May 2025, on 2026-12-09.*
