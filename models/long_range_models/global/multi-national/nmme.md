# NMME (North American Multi-Model Ensemble)

## What this model is
NMME is a multi-model seasonal forecasting system that combines several independently run, fully coupled global models from North American modeling centres into a single, equally weighted ensemble. It has two faces: a real-time experimental-operational seasonal prediction component, run on the NCEP/CPC monthly schedule, and a research hindcast database. Forecasts extend to 12 months. The openly distributed products are gridded full-field and anomaly ensemble-mean forecasts, tercile probabilities, and a hindcast climatology — all NetCDF, global, at 1°.

Note that NMME's membership evolves over time as models are added and retired.

---

## Who runs it
- **Organization:** Coordinated by NOAA/NCEP's Climate Prediction Center (CPC), which runs the real-time application. The hindcast archive was hosted by the International Research Institute for Climate and Society (IRI) at Columbia University in the IRI Data Library, which is being sunset. Its replacement is Columbia's **forecast.ccsr** service (Center for Climate Systems Research), in beta since 2026 — see *Data availability*. Development was led by NOAA/NCEP, NOAA/CTB, and NOAA/WPO.
- **Country / region:** United States (a multi-centre North American collaboration)
- **Coordinating body / programme:** NMME itself; project support from NOAA, NSF, NASA, and DOE. Currently contributing centres are NOAA/NCEP, Environment and Climate Change Canada (ECCC), NASA/GMAO, and NCAR/University of Miami; NOAA/GFDL has contributed historically.

---

## What area it covers
- **Coverage:** Global
- **Domain details:** Distributed on a 1° × 1° regular lat-lon grid

---

## Basic details
- **Model type:** Multi-model ensemble (umbrella) of fully coupled global seasonal models — full-field and anomaly ensemble-mean forecasts plus probabilistic products
- **Model system / core:** Varies by member (see Multi-model composition); the current real-time roster is CFSv2 (NCEP), CanESM5 and GEM5.2-NEMO (ECCC, the two CanSIPS components entered as separate streams), NASA GEOS5v2, and NCAR CCSM4 and CESM1
- **Range class:** Seasonal (monthly-to-seasonal; forecasts to 12 months)
- **Forecast length:** 12 months; distributed anomaly/forecast products cover the following ~7 monthly leads and 5 overlapping 3-month seasons
- **Initialization cadence:** Monthly — member output delivered to CPC by the 8th; run folders are date-stamped `YYYYMM0800` and posted around the 7th–9th
- **Ensemble generation:** Multi-model — six active models, each contributing an ensemble (commonly ~10 realizations), pooled into the multi-model ensemble
- **Ensemble size:** Six models on CPC's roster; pooled member count depends on which models deliver each month (five in November and December 2026 — see *Multi-model composition*). Per-model realization counts on forecast.ccsr (December 2026): CFSv2 32 (early-month samples) or 28 (pentad samples), CanSIPS 40 (CanESM5 + GEM5.2-NEMO combined), GEOS-S2S 10, CCSM4 10, CESM1 10, GFDL SPEAR 30.
- **Temporal output resolution:** Monthly means
- **Output aggregation levels:** Monthly and 3-month (seasonal) means; full forecast fields and anomalies; tercile probabilities

---

## Coupled configuration
Each contributing model is an independently developed, fully coupled atmosphere–ocean–land–sea-ice system; dynamical cores, resolutions, and component models differ by member and are documented in the individual member entries and the live IRIDL tree. There is no common model formulation — only a common delivered grid of 1° × 1°. (The CanESM5 and GEM5.2-NEMO members are described in the CanSIPS entry; CFSv2 in its own entry.)

---

## Initialization
Initialization varies by member: each centre initializes its own model from its own operational analyses and/or reanalyses. There is no shared NMME initialization. (See member entries.)

---

## Hindcasts (reforecasts)
- **Hindcast period:** On the legacy IRI Data Library, 1982–2010 for all members (CFSv1 1982–2009). The forecast.ccsr replacement carries each current model's own hindcast set, with periods that differ by model (verified December 2026): CFSv2 1982 – March 2011 (pentad samples); NASA GEOS-S2S February 1981 – January 2017; ECCC CanSIPS 1990 – June 2024; GFDL SPEAR 1991–2020. NCAR CCSM4 and CESM1 are served as one continuous series from January 1982 to the present, with no forecast/hindcast split.
- **Content:** IRIDL: monthly means of sea-surface temperature, 2-m temperature, and precipitation rate at 1°. forecast.ccsr: the same three variables (`tos`, `tas`, `pr`, with precipitation as a rate in mm/day for all models) plus 500-hPa height (`zg`) for most models, and extra variables for CCSM4 and CESM1 (e.g. `tasmax`, `tasmin`; CESM1 also `psl` and land-surface fields). All are member-level (`S`/`M`/`L`/`Y`/`X` dimensions, 1°).
- **Reference climatology period:** The 1982–2010 hindcasts define each model's climatology for forming CPC's real-time anomalies, and underpin the anomaly-correlation skill maps.
- **Host:** IRI Data Library (sign-in required, being shut down) and forecast.ccsr (open OPeNDAP, beta) — see *Data availability*.
- **Distributed alongside forecasts?** Yes — on forecast.ccsr the hindcasts sit beside each model's forecast set; both are separate from the CPC real-time FTP channels.

---

## Sources of predictability
ENSO is the flagship signal (the Niño-3.4 SST plume is a headline product). The multi-model design is intended to raise skill and characterize forecast uncertainty better than any single constituent model.

---

## Multi-model composition
- **Current real-time members:** CPC's roster (unchanged since June 8, 2025) is CFSv2 (NCEP); CanESM5 and GEM5.2-NEMO (ECCC — the two CanSIPS component models, carried as separate streams since July 2024); NASA GEOS5v2 (GEOS-S2S-2); NCAR CCSM4; NCAR CESM1. An `ENSMEAN` stream provides each model's ensemble mean plus the combined NMME multi-model mean.
- **NASA GEOS5v2 missing since November 2026 (live-verified).** The November and December 2026 CPC runs (`2026110800`, `2026120800`) have empty `NASA_GEOS5v2/` folders, and the NMME mean in `ENSMEAN/` is built from the other five models. The October 2026 run was the last complete one, and forecast.ccsr's GEOS-S2S forecast set also ends at the October 2026 start. No notice was found; the reason and whether GEOS returns are TBD.
- **GFDL SPEAR — partial, outside the NMME mean.** GFDL SPEAR replaced FLOR and CM2.1 from the February 2021 run. CPC's `realtime_anom/GFDL_SPEAR/` holds 60 runs between December 2020 and May 2026, with gaps (e.g. none from February to April 2026), and none after `2026050800`. SPEAR is not on CPC's current roster and is not in the `ENSMEAN` files. forecast.ccsr carries SPEAR forecasts (30 members) to the October 2026 start. Its status as an NMME member is TBD.
- **Historical / retired members:** NCEP CFSv1, IRI ECHAM4p5, GFDL CM2.1 and CM2.5-FLOR (FLORa06/FLORb01; last CPC run February 2021), ECCC CanCM3/CanCM4 and their successors CanCM4i (August 2019 – June 2024), GEM_NEMO (August 2019 – November 2021) and GEM5_NEMO (December 2021 – June 2024).
- **Combination method:** Equal weighting. For anomalies, each model's ensemble mean is computed first, then the model means are averaged into the multi-model mean. For probabilities, all members across all models are pooled with equal member weight (the probabilistic product is shown for the NMME only).
- **Common delivered grid:** 1° × 1°.
- **Per-contributor terms:** Individual centres' outputs may carry their own acknowledgement requirements (the NMME "Table XX" convention lists the models and institutions whose output was used).

---

## What it provides
Openly distributed, all as gridded NetCDF, for the core variables precipitation rate (`prate`), 2-m temperature (`tmp2m`), and surface temperature (`tmpsfc`):
- **Per-model member anomalies** — each member model's full set of ensemble realizations, anomaly only, in one file per variable (e.g. `realtime_anom/CFSv2/{run}/CFSv2.prate.{YYYYMM}.anom.nc`). File size scales with each model's ensemble count (CFSv2 ~72M; CanESM5 and GEM5.2-NEMO ~45M; NASA GEOS5v2, NCAR CCSM4, NCAR CESM1 ~22M).
- **Per-model ensemble-mean forecasts and anomalies** — full field (`.fcst`) and anomaly (`.anom`) for each model, in the `ENSMEAN` folder.
- **Multi-model (NMME) ensemble-mean anomalies** — an extended variable set: `prate`, `tmp2m`, `tmpsfc`, plus max/min 2-m temperature (`tmax`, `tmin`) and 200-hPa geopotential height (`z200`), in the `ENSMEAN` folder.
- **Tercile probability forecasts** — precipitation rate and 2-m temperature, monthly and seasonal, in raw and skill-adjusted variants (CPC `prob/netcdf`).
- **Member-level forecasts and hindcasts (forecast.ccsr)** — full fields for every realization of each current model, forecast and hindcast, for `pr`, `tas`, `tos` and (most models) `zg`, at 1°, via OPeNDAP. This replaces the IRIDL hindcast archive (SST, 2-m temperature and precipitation, 1982–2010).

Viewer-only siblings (out of scope): the CPC anomaly/probability maps, skill maps, and Niño-3.4 plumes, plus the displayed IMME/EuroSIP — the latter is not part of NMME and its raw data is not available.

---

## Data availability
- **Is the data free?** Yes
- **License:** Free and open for public and research use; no formal license identifier. Use requires citing Kirtman et al. (2014) and including the project's specified acknowledgement — that NMME and its data dissemination are supported by NOAA, NSF, NASA, and DOE, with thanks to NCEP, IRI, and NCAR personnel who create, update, and maintain the archive. Individual member outputs may carry additional modeling-centre acknowledgement conditions.
- **Is the data downloadable?** Yes
- **Data formats:** NetCDF
- **Official download location:**  
  - Real-time forecasts and anomalies: https://ftp.cpc.ncep.noaa.gov/NMME/realtime_anom/ — organized as `{Model|ENSMEAN}/{YYYYMM0800}/`. Per-model folders hold member-level anomalies as `{Model}.{var}.{YYYYMM}.anom.nc` (variables `prate`, `tmp2m`, `tmpsfc`); the `ENSMEAN` folder holds per-model means and the NMME multi-model mean as `{Model|NMME}.{var}.{YYYYMM}.ENSMEAN.{anom|fcst}.nc`
  - Real-time probability forecasts: https://ftp.cpc.ncep.noaa.gov/NMME/prob/netcdf/ — files named `{prate|tmp2m}.{YYYYMM}.prob[.adj].{mon|seas}.nc`, a continuous monthly archive from 2019-01
  - Member-level forecasts and hindcasts (beta): https://forecast.ccsr.columbia.edu/data/NMME/ — OPeNDAP, no account. Organized as `{centre}/{model}/[{sample set}/]{forecast|hindcast}/{var}`, e.g. `NOAA-NCEP/CFSv2/pentad_samples/forecast/pr`. Centres: `NOAA-NCEP` (CFSv2, as `early_month_samples` and `pentad_samples`), `ECCC` (`CanSIPS-IC4`), `NASA-GMAO` (`GEOSS2S`), `COLA-RSMAS` (`CCSM4`, `CESM1`) and `NOAA-GFDL` (`SPEAR`), plus an observational reference (`obs/CPC-CMAP-URD`, and `UCSB-CHC` under the separate `/data/obs/` tree). Append `.dds`, `.das` or `.dods` for the OPeNDAP responses. On 2026-12-11 the `.ascii` response returned HTTP 500, and some clients are refused without a browser-like User-Agent.
  - Legacy hindcasts (1982–2010 monthly means): https://iridl.ldeo.columbia.edu/SOURCES/.Models/.NMME/ — **now requires signing in** with a free IRIDL account (or GitHub), and slated for shutdown; see Notes.
- **Access route notes:** The CPC channels are plain HTTPS directory listings. forecast.ccsr is in beta: IRI says backward-incompatible changes (variable names, units, layout) may still occur, and historical NMME archives are still to come (no date given). IRIDL is a faceted data-library tree (append `/dods` for OPeNDAP, with server-side subsetting), now behind a sign-in.
- **forecast.ccsr data licence:** not stated (TBD). The site's terms apply CC BY-ND 4.0 to its forecast *images* only, and say the underlying data is not covered. Until a data licence is published, use the NMME citation and acknowledgement terms below. The fuller multivariable per-member database (~13 variables, daily, ~10 realizations) is **not** reliably openly hosted — the NCEI mirror is partial and stale (latest holdings lag by years).

---

## Notes
- **Umbrella entry.** NMME's NCEP member is documented separately as [CFSv2](../usa/cfsv2.md); the ECCC contribution is documented as [CanSIPS](../canada/cansips.md), though within NMME it appears as its two component models (CanESM5 and GEM5.2-NEMO) as distinct streams. This entry cross-references rather than re-documenting. CFSv2, CanSIPS and NASA GEOS-S2S also contribute to the [APCC MME](apcc-mme.md).
- **Downstream national product.** IDEAM statistically downscales NMME over Colombia to 0.05° (CCA in the Climate Predictability Tool, monthly issues, six-month horizon); see [IDEAM Monthly Climate Prediction](../../regional/colombia/ideam-nmme-downscaling.md).
- **Stale public roster.** The CPC user's-guide model-roster page still lists CanCM3/4, GEOS5, and CCSM3; treat the live `realtime_anom` and IRIDL trees as authoritative for current membership.
- **Out of scope, but worth a wiki note.** The CPC graphical maps (viewer-only) and IMME/EuroSIP (not part of NMME; raw data unavailable) are both candidates for the *Systems Not in the Catalog* page.
- **Subseasonal sibling.** SubC (formerly SubX) is the sub-seasonal-range counterpart; see [SubC](subc.md).
- **IRI Data Library sunset and the move to forecast.ccsr.** IRI's sunset page (last updated 25 August 2026) said full IRIDL shutdown would most likely come by the end of October 2026. As of 11 December 2026 IRIDL is still running, but every request now redirects to a sign-in page. The replacement, forecast.ccsr (Columbia Climate School's Center for Climate Systems Research), has carried all five then-active NMME models since August 2026 — CFSv2 was added last — along with GFDL SPEAR. Historical NMME archives and some observational variables are to follow. Treat IRIDL links as legacy, and expect forecast.ccsr paths to change during the beta.
- **Scope basis.** Included because the distributed products are gridded numerical NetCDF — including raw per-member anomaly fields and full forecast fields (`.fcst`), not only ensemble-mean or categorized-probability products.

---

## Recent version history
NMME has no single versioned release; its membership evolves continuously. The live CPC `realtime_anom` tree reflects which models delivered in a given month.
- **November 2026:** NASA GEOS5v2 absent from the November and December 2026 runs; the NMME mean uses five models (see *Multi-model composition*).
- **2026:** Hindcasts and member-level forecasts move from the IRI Data Library to forecast.ccsr (beta; all five then-active models by August 2026). IRIDL access now requires sign-in.
- **June 8, 2025:** CPC roster confirmed as CFSv2, CanESM5, GEM5.2-NEMO, CESM1, CCSM4 and GEOS-S2S-2.
- **July 2024:** CanESM5 and GEM5.2-NEMO (CanSIPS) replace CanCM4i and GEM5_NEMO.
- **February 2021:** GFDL SPEAR replaces GFDL FLOR and CM2.1.
- **Earlier:** CFSv1, IRI-ECHAM4p5, CanCM3/CanCM4 retired; CMC1/CMC2 replaced by CanCM4i and GEM_NEMO after August 2019; GEM_NEMO upgraded to GEM5_NEMO after November 2021.

---

## Official documentation
- NMME home: https://www.cpc.ncep.noaa.gov/products/NMME/
- User's guide: https://www.cpc.ncep.noaa.gov/products/NMME/users_guide.html
- Data page: https://www.cpc.ncep.noaa.gov/products/NMME/data.html
- NMME news and model list: https://www.cpc.ncep.noaa.gov/products/NMME/about.html
- forecast.ccsr NMME data (beta): https://forecast.ccsr.columbia.edu/data/NMME/
- IRI Data Library sunset notice: https://iri.columbia.edu/resources/data-library/sunset/
- IRIDL NMME root (legacy, sign-in required): https://iridl.ldeo.columbia.edu/SOURCES/.Models/.NMME/
- Kirtman et al. (2014), *The North American Multimodel Ensemble*, BAMS (project description / required citation): https://journals.ametsoc.org/view/journals/bams/95/4/bams-d-12-00050.1.xml
- Becker et al. (2022), *A Decade of the North American Multimodel Ensemble (NMME)*, BAMS: https://journals.ametsoc.org/view/journals/bams/103/3/BAMS-D-20-0327.1.xml
