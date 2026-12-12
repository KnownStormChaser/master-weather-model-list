# SubC (The Subseasonal Consortium) — formerly SubX

## What this model is
SubC is a multi-model subseasonal prediction system that pools several independently run global models into a single multi-model ensemble (MME) at the weeks-1-to-4 range. It began in 2015 as The Subseasonal Experiment (SubX), a NOAA Climate Testbed project providing guidance to NOAA's week-3-4 temperature and precipitation outlooks, and was reorganized in 2023 into the Subseasonal Consortium. It maintains a research hindcast archive (1999–2015) and weekly real-time forecasts (since July 2017). The openly posted products are gridded temperature and precipitation anomalies by lead week, plus the full multi-model ensemble anomaly database and a fuller multivariable per-model archive — all NetCDF.

Note that SubC is an *operational-facing subseasonal prediction* experiment. It sits at the sub-seasonal end of this category's range.

---

## Who runs it
- **Organization:** The Subseasonal Consortium — a group of academic, government, and non-profit partners, led from the University of Oklahoma (ESPLab / K. Pegion). The data archive is hosted at the IRI Data Library, Columbia University, which now requires sign-in and is being sunset. SubC is due to move to Columbia's forecast.ccsr service, but has not yet (see Notes).
- **Country / region:** United States (a multi-centre, multi-national collaboration)
- **Coordinating body / programme:** Originated as a NOAA/Climate Testbed project within the NOAA/MAPP S2S Task Force; contributes guidance to NOAA/CPC week-3-4 outlooks.

---

## What area it covers
- **Coverage:** Global
- **Domain details:** Predominantly 1° × 1°; some members at 0.5° × 0.5° (e.g. GMAO GEOS_V3, and the CPC observed climatologies). The IRIDL database carries pressure-level fields (between 10 hPa and 1000 hPa, varying by model) in addition to surface fields. The OU feed additionally provides regional clips (North America, Mexico, Venezuela, Central Asia, Iran, and since 3 September 2026 East Africa) alongside the global fields.

---

## Basic details
- **Model type:** Multi-model ensemble (umbrella) of global subseasonal models — anomaly products, deterministic and ensemble-statistic
- **Model system / core:** Varies by member (see Multi-model composition)
- **Range class:** Sub-seasonal (weeks 1–4; underlying forecasts run to ~32–45 days, model-dependent)
- **Forecast length:** ~32–45 days; products delivered at weekly leads (Week 1, 2, 3, 4) plus a combined Weeks-3-4 product
- **Initialization cadence:** Weekly (real-time feed in date-stamped folders, e.g. `20260618`)
- **Ensemble generation:** Multi-model — each member model contributes its own ensemble, pooled into the SubC MME
- **Ensemble size:** Per-model ensemble sizes range from 1 to ~30 members (see Multi-model composition)
- **Temporal output resolution:** Daily underlying output, delivered as weekly means
- **Output aggregation levels:** Weekly means (weeks 1–4), combined weeks 3–4; anomalies; ensemble max/mean/min

---

## Coupled configuration
The member models are a mix of fully coupled and atmosphere-focused global systems; dynamical cores, resolutions, and component models differ by member and are documented in the SubX/SubC technical record and the live IRIDL tree. There is no common formulation — only a common (predominantly 1°) delivered grid.

---

## Initialization
Initialization varies by member: each centre initializes its own model from its own analyses and/or reanalyses. There is no shared SubC initialization.

---

## Hindcasts (reforecasts)
- **Hindcast period:** January 1999 – December 2015 (17 years) of retrospective forecasts.
- **Content:** Per-model reforecasts on the common grid; used for lead-dependent bias correction, model climatology, and skill estimation. CPC observed climatologies for 1999–2015 are provided as the verification reference.
- **Real-time forecasts:** Began July 2017 (weekly), continuing under SubC.
- **Host:** IRI Data Library (sign-in required; SubC not yet on the forecast.ccsr replacement — see Notes).
- **Distributed alongside forecasts?** Yes — the database holds both reforecasts and real-time forecasts; per-model availability of forecast vs hindcast varies (see Multi-model composition).

---

## Sources of predictability
The MJO is the flagship subseasonal driver (skillful MJO prediction to ~4 weeks), with the NAO contributing at ~2 weeks and ENSO providing background signal. The multi-model mean is more skillful overall than any individual member.

---

## Multi-model composition
**Real-time contributors (OU feed, from each run's `manifest.json`):** The real-time MME is built from whichever models delivered that week. Since May 2026 the core every week has been ECCC GEPS8, EMC GEFSv12_CPC, ESRL FIMr1p1 and NCEP CFSv2. GMAO GEOS_V2p1 (to 1 October 2026), GMAO GEOS_V3 (from July 2026) and RSMAS CCSM4 join intermittently. The 10 December 2026 run used only the four core models. NRL NESM has not appeared in any manifest since they began (26 March 2026). Check `manifest.json` per run rather than assuming a fixed roster.

**Archive members in the IRIDL `.SubX` tree** (as recorded before IRIDL moved behind a sign-in; not re-verified December 2026), grouped by contributing centre (resolution 1° unless noted; "F" = forecast, "H" = hindcast):
- **NCAR (CESM):** 30LCESM1 (H), 46LCESM1 (H) — members 0–9
- **ECCC:** GEM (F/H), GEPS5 (F/H), GEPS6 (F/H), GEPS7 (F + forecast_weekly / H), GEPS8 (F/H) — forecasts members 0–20, hindcasts ~4 members
- **EMC (NCEP):** GEFS (F/H), GEFSv12 (older issues; F/H), GEFSv12_CPC (current issues served by CPC; F/H) — forecasts members 0–20 to 0–30
- **ESRL (NOAA):** FIMr1p1 (forecast_weekly / H) — members 4
- **GMAO (NASA):** GEOS_V2p1 (F/H), GEOS_V2p1_5daily (F/H), GEOS_V3 (F only; 0.5°, 15 members)
- **NCEP:** CFSv2 (F/H)
- **NRL:** NESM (F/H) — 1 member
- **RSMAS (University of Miami):** CCSM4 (F/H) — forecast 9 members, hindcast 3
- **observed:** CPC observed climatologies, 1999–2015 (0.5°), as reference
- **Combination method:** Multi-model ensemble on the common grid; a SubC multi-model ensemble mean is the headline product.
- **Per-contributor terms:** Covered under the project-wide CC BY 4.0 license; the required acknowledgement names the contributing modeling groups.

---

## What it provides
Openly posted, all NetCDF:
- **OU weekly feed** (`forecasts/data/{YYYYMMDD}/`):
  - 2-m temperature anomalies, global and regional (North America, Mexico, Venezuela, Central Asia, Iran, East Africa), at weekly leads (`Week1`–`Week4`) and combined `Weeks34` (`2mTemp{Region}Week{N}.nc`, `2mTemp{Region}Weeks34.nc`)
  - Surface precipitation anomalies as ensemble maximum, mean, and minimum (`fcst_{date}.anom.pr_sfc.e{max|mean|min}.nc`)
  - **Extreme-event exceedance probabilities (since 7 May 2026):** MME probability of weekly precipitation below its 5th percentile or above its 95th, and of 2-m temperature above its 95th, for each region and weeks 1–4 (`exceed_SUBC-MME_{pr|tas}_{p5_below|p95_above}_{Region}_{date}_wk{N}.nc`; 84 files per run since September 2026). The set of thresholds and regions changed several times between May and September 2026.
  - The full multi-model ensemble anomalies, weeks 1–4 (`subx_mme_anoms_wk_1-4_{date}.nc`). Size varies with how many models delivered: ~2.0–3.5 GB in May–December 2026 (2.2 GB on 10 December), against ~4.3 GB in earlier runs.
  - Per-run `manifest.json` (contributing models; since 26 March 2026) and `validation_manifest.json`
- **IRIDL `.SubX` database:** the fuller multivariable per-model and MME hindcast + real-time archive, including pressure-level fields (10–1000 hPa, model-dependent), predominantly at 1° — now behind an IRIDL sign-in

Viewer-only siblings (out of scope): the SubC static and interactive forecast maps.

---

## Data availability
- **Is the data free?** Yes. The OU feed needs no registration; the IRIDL database now requires a free IRIDL account (email or GitHub sign-in).
- **License:** CC BY 4.0. The SubC documentation states the SubC datasets are licensed under CC BY 4.0. Attribution: refer to the data as "the SubC data," cite DOI 10.1175/BAMS-D-18-0270.1 (Pegion et al. 2019), and include the project acknowledgement naming the contributing modeling groups (Environment Canada, NASA, NOAA/NCEP, NRL, University of Miami) and coordinating support (NOAA/MAPP, ONR, NASA, NOAA/NWS).
- **Is the data downloadable?** Yes
- **Data formats:** NetCDF
- **Official download location:**  
  - OU weekly real-time feed: https://weather.ou.edu/~kpegion/subc/forecasts/data/
  - IRIDL SubX database (hindcasts + forecasts): https://iridl.ldeo.columbia.edu/SOURCES/.Models/.SubX/ — **sign-in required; scheduled for shutdown, with no replacement for SubC yet; see Notes**
- **Access route notes:** The OU feed is plain HTTPS in weekly date-stamped folders (Thursday initializations; archive from 4 May 2023, 182 runs to 10 December 2026). IRIDL is a faceted data-library tree (append `/dods` for OpenDAP, with server-side subsetting); every request now redirects to a sign-in page. Processing tools are published at the consortium's GitHub (`ou-esplab/SubX`).

---

## Notes
- **IRIDL shutdown / CCSR migration (time-sensitive).** IRI's sunset page (last updated 25 August 2026) said full IRIDL shutdown would most likely come by the end of October 2026. That date has passed: as of 11 December 2026 IRIDL is still running, but only behind a sign-in. Its replacement, forecast.ccsr at Columbia Climate School's Center for Climate Systems Research, will host NMME, SubC and S2S. NMME has moved (see [NMME](nmme.md)), but SubC and S2S are listed only as coming "later", with no date, and forecast.ccsr's `/data/` tree has no SubC folder yet. Until it appears, the OU feed is the only no-account SubC source, and it holds real-time forecasts only, not the 1999–2015 hindcasts.
- **Name change.** SubX → SubC in 2023; the IRIDL data tree is still rooted at `.SubX`, and `subx_*` naming persists in the feed.
- **Academic hosting.** Like NMME, the operational feed is hosted by academic institutions (OU + Columbia) rather than a national met service — included on the same basis.
- **Distinct from the S2S Prediction Project database.** The WWRP/WCRP [S2S](./s2s.md) database (on ECDS, with a copy on IRIDL also slated for CCSR) is a *separate* system: individual ensembles from 13 centres at 1.5°, with a 48-hour or 1-week real-time delay and a licence split between CC BY 4.0 and CC BY-NC 4.0. ECCC GEPS and NCEP CFSv2 contribute to both.
- **Member overlap.** NCEP CFSv2 (own entry) and ECCC GEM/GEPS appear as SubC members; this entry cross-references rather than re-documenting.

---

## Recent version history
- **2015:** Launched as The Subseasonal Experiment (SubX), a NOAA Climate Testbed project.
- **2023:** Reorganized into the Subseasonal Consortium (SubC). Membership continues to evolve; each run's `manifest.json` on the OU feed records the active set.
- **26 March 2026:** Per-run `manifest.json` (contributing models) added to the OU feed.
- **7 May 2026:** MME extreme-event exceedance-probability files added to the OU feed (precipitation below the 5th / above the 95th percentile, temperature above the 95th).
- **3 September 2026:** East Africa added as a regional clip.
- **2026:** IRIDL moves behind a sign-in ahead of its shutdown; SubC's move to forecast.ccsr is pending.

---

## Official documentation
- SubC home: https://weather.ou.edu/~kpegion/subc/
- IRIDL SubX database (with overview and license docs): https://iridl.ldeo.columbia.edu/SOURCES/.Models/.SubX/
- Code / tools: https://github.com/ou-esplab/SubX
- IRIDL sunset / CCSR migration notice: https://iri.columbia.edu/resources/data-library/sunset/
- Pegion et al. (2019), *The Subseasonal Experiment (SubX)*, BAMS: https://doi.org/10.1175/BAMS-D-18-0270.1
