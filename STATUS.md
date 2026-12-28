# Model Status Tracker

This page tracks major lifecycle events for models documented in this repository — upcoming implementations, scheduled retirements, experimental systems, and version upgrades.

The goal is to give users a single place to check "what is changing" without having to browse individual model entries. Each item links to the relevant entry where detailed information lives.

**Only changes from the last three months are listed.** Older changes are removed from this page and remain in the version history of each model entry. Upcoming changes stay listed until they happen, whatever their date.

For UFS-related transitions specifically, see [UFS.md](./UFS.md), which provides the full programme context. UFS items are listed here briefly; UFS.md has the detailed narrative.

Last updated: December 2026.

---

## Imminent or recent changes

### ICON-EPS and ICON-ART resolution upgrade (DWD) — operational October 6, 2026 (06 UTC)
DWD refined its global ensemble and its mineral-dust system on the same run. **ICON-EPS** went from 26 km to 20 km globally (grid #36 → **#39**, 737,280 → 1,310,720 cells) and from 13 km to 10 km in the European nest distributed as ICON-EU-EPS (grid #37 → **#63**, 164,984 → 342,428 cells). **ICON-ART** (deterministic and its 10-member ensemble) moved to the same global grid #39, and its Europe / North Africa / North Atlantic nest ("ICON-ART-EU-NA²") from 13 km to 10 km (grid #51 → **#61**, 571,088 → 1,013,404 cells). At the same time the **ICON-EU nest domain was enlarged**, mostly to the south, with a few rows added in the west and north to cover Iceland and Norway fully. That moves deterministic ICON-EU from grid #27 to **#62** (768,608 cells, 1.15×) at an unchanged ~6.5 km. The ICON-ART nest, already much larger, was not affected. Vertical resolution is unchanged everywhere, and so is the horizontal resolution of deterministic ICON and ICON-EU. DWD reports CRPS reductions for ICON-EPS of typically 1–3% at the surface and in the lower troposphere and about 1% higher up, mainly from better-resolved orography. The domain enlargement had no measurable effect on quality, and no dust-specific scores were given.
- **Entries:** [ICON-EPS](./models/ensemble_models/global/germany/icon-eps.md) · [ICON-EU-EPS](./models/ensemble_models/regional/germany/icon-eu-eps.md) · [ICON-EU](./models/nwp_models/regional/germany/icon-eu.md) · [ICON-ART](./models/air_quality_models/global/germany/icon-art.md) · [ICON-ART-EPS](./models/air_quality_models/global/germany/icon-art-eps.md) · [ICON-ART-EU](./models/air_quality_models/regional/germany/icon-art-eu.md) · [ICON-ART-EU-EPS](./models/air_quality_models/regional/germany/icon-art-eu-eps.md)
- **Authority:** DWD ICON-EPS model-change notice of October 6, 2026 (`pdf_icon_eps_06_10_2026.pdf`, on DWD's ICON-EPS change-notices page); DWD Open Data newsletter, [28 July 2026](https://www.dwd.de/DE/leistungen/opendata/neuigkeiten/opendata_juli2026_2.html)
- **Data impact:** The cell-coordinate fields `CLAT`/`CLON`/`ELAT`/`ELON` changed with the grids, so cached copies must be re-downloaded. **Every affected archive splits at this date.** Check `numberOfGridUsed` before stacking data across it. Test data for the 2026-07-15 00 UTC run were offered beforehand under `/test/weather/nwp/`. The change applies to both the legacy and v1 download trees.
- **Verification note:** Grid numbers, cell counts and `uuidOfHGrid` values confirmed from live GRIB2 headers on the 2026-10-18 runs, for all seven products. The new ICON-ART-EU cell centres span 0.20°S–82.18°N, 70.55°W–70.55°E, matching the old domain to within the finer cell spacing. **Several catalogue entries had ICON-ART wrong before this upgrade, and it isn't new.** Global ICON-ART has always shared the *ensemble* grid (#36, then #39), not deterministic ICON Global's 13 km grid #26. ICON-ART-EU was never the ~6.5 km ICON-EU nest. Both entries have been corrected.

### HAFS v2.2 — operational October 13, 2026 (12 UTC)
NOAA's operational hurricane system moved from v2.1 (July 2025) to v2.2 on schedule, with the 12 UTC cycle. No updated SCN was issued, and NOAA has published no completion notice: as of October 21, NCO's [Model Changes](https://www.nco.ncep.noaa.gov/pmb/changes/) page has no HAFS v2.2 row at all. The date is confirmed from the live data (see the verification note). Science changes: model code resynced to the **February 12, 2026 UFS revision** — v2.1 had been built on the July 3, 2024 revision, so this is a nineteen-month jump in the underlying UFS code base; scale-aware 3D-TKE EDMF planetary boundary layer scheme; Noah-MP land surface model; **radiation transition RRTMG → RRTMGP**; PBL mixing length made a function of wind speed and PBL height; latest MOM6 and WW3 submodules; vortex-initialization and DA refinements (adjusted warm-cycling threshold, storm perturbation smoothing, GSI submodule sync to February 4, 2026, adjusted IAU window, `hafs_datool` fixes for `uv_rotation` and MPI use, TDR superobbing); **new observation types — commercial GPS radio occultation and sUAS (small uncrewed aircraft) data**; and an updated GFDL hurricane tracker in post-processing. This is the upgrade proposed under PNS 26-15 (comment period closed April 5, 2026) reaching operations.
- **Entry:** [HAFS](./models/tropical_cyclone_models/hafs.md)
- **Authority:** [NWS SCN 26-76](https://www.weather.gov/media/notification/pdf_2026/scn26-76_HAFSv2.2.pdf) (September 9, 2026)
- **Product change:** One new variable — **10 m wind gust** — added to the GRIB2 output. In the distributed `parent.atm` and `storm.atm` files this takes the message count from **749 to 750**, with `GUST:10 m above ground` at record 688. Everything else is unchanged: delivery times, the NOMADS path (`/pub/data/nccf/com/hafs/prod/`), the S3 layout, forecast length (f126), and the per-storm file set. The event-driven parallel feed at `/hafs/para/` ran from October 9 and has returned HTTP 403 since the cutover.
- **Telling the versions apart:** the files carry no version string. A `parent.atm` or `storm.atm` inventory with 750 lines, or a `GUST:10 m above ground` record, is v2.2.
- **S3 archive caveat:** the switch is clean from 13 October 12 UTC onward, but eleven HFSA file series from the 12 October 06 UTC to 13 October 06 UTC cycles were re-uploaded during the switchover (12:54–14:38 UTC on October 13) and are v2.2. Within those cycles one storm can be v2.1 and another v2.2, and in three cases the parent and storm grids of the same storm differ. Check each file's inventory rather than going by cycle date. Details and a per-cycle table are in the [HAFS entry](./models/tropical_cyclone_models/hafs.md#cutover-on-the-nodd-bucket).
- **Verification note:** Implementation date confirmed on 2026-10-21 three ways. (1) Inventories of the f006 `.idx` files for every HFSA and HFSB cycle from October 11 to October 21 on the NODD bucket, plus the current cycle on NOMADS: every file from 13 October 12 UTC onward is v2.2, and every file uploaded on schedule before it is v2.1. (2) NCO's operational source listing (`/pmb/codes/nwprod/`) shows `hafs.v2.2.8/` and no v2.1 directory. (3) The NCO SDM messages show no Critical Weather Day in force on October 13: the Isaias CWD ended on October 10, and the next (Guam) began at 05 UTC on October 15. The earlier comparison of the published sample files still stands for the file family the public channels don't carry: **in the `nhc` AWIPS subset files the count is unchanged at 96, and `GUST:surface` is replaced by `GUST:10 m above ground` rather than joined by it.** That is a breaking change for anything keying on surface gust in the NHC subset, and the SCN doesn't mention it. The `nhc` files are on neither NOMADS nor S3, so this can't be checked against operational output. The HFSA-ocean question this item previously raised is resolved: the entry was corrected in September 2026, and both configurations run MOM6.
- **Catalogue correction:** the HAFS entry previously said S3 kept about a week of cycles. The bucket is in fact a full archive back to **June 19, 2023** (the first HAFS v1.0 cycles), so the mixed-version window above is permanent in the archive. The entry has been corrected.

### ECMWF Open Data — 0.1° IFS tier, plus 0.25° and AIFS distribution changes — live October 20, 2026 (06 UTC)
ECMWF delivered the free 9 km Open Data subset it announced on 1 October 2025. From the **06 UTC run on 20 October 2026**, the IFS streams (`oper`, `enfo`, `wave`, `waef`) are also published on a **0.1° grid** (3600 × 1801, ~11 km), under `ifs/0p1/` alongside the existing `ifs/0p25/`. The 0.1° files arrive **exactly 2 hours after** the 0.25° ones. For `oper` that is T+9h34m at 00/12 UTC rather than T+7h34m. **The 0.25° tier continues**, unchanged in timing and paths. **AIFS has no 0.1° tier.** Parameters, levels, members and steps are identical between the two tiers. In the 0.1° tier, each step is split into separate surface (`-sfc`) and pressure-level (`-pl`) files, and it has no tropical cyclone BUFR files. The same run brought three changes that ECMWF has not announced. See *Format and distribution changes* for details.
- **Lower packing precision** on most fields in the 0.25° IFS tier and in all AIFS streams. Files are about a third smaller (atmosphere) to a half smaller (waves). For example, 2 m temperature is now quantised in 0.25 K steps instead of 0.03 K.
- **Seven surface parameters added** to IFS `oper` and `enfo` in both tiers: `cp`, `lcc`, `mcc`, `hcc`, `tclw`, `tciw`, `tcrw`.
- **AIFS is now released step by step** instead of as one batch, so the full AIFS run now completes at the same time as IFS.
- **Entries:** [IFS](./models/nwp_models/global/eu/ifs.md) · [IFS ENS](./models/ensemble_models/global/eu/ifs-ens.md) · [ECWAM](./models/wave_models/global/eu/ecwam.md) · [ENS-WAM](./models/wave_models/global/eu/ecwam-ens.md) · [AIFS Single](./models/nwp_models/global/eu/aifs-single.md) · [AIFS ENS](./models/ensemble_models/global/eu/aifs-ens.md) · [AIFS Wave](./models/wave_models/global/eu/aifs-single-wave.md) · [AIFS ENS Wave](./models/wave_models/global/eu/aifs-ens-wave.md)
- **Authority:** ECMWF Confluence, [ECMWF open data: what's new at 0.1°](https://confluence.ecmwf.int/spaces/DAC/pages/738041087/ECMWF+open+data+what+s+new+at+0.1%C2%B0) (dated "from 20 October 2026"); ECMWF news, [entire Real-time Catalogue open to all](https://www.ecmwf.int/node/29497) (1 October 2025), which first promised the 9 km subset "later in 2026" with a 2-hour latency. No ECMWF news release for the go-live has been found. Launch-day third-party coverage: [GribStream](https://gribstream.com/blog/ecmwf-ifs-0p1-forecasts).
- **Verification note:** The start cycle was confirmed on the AWS mirror. No `0p1` directory exists on any cycle from 2026-10-15 to 2026-10-20 00z. From 06z every cycle is present, and the per-stream file counts match across the portal, AWS, Azure and GCS through 2026-10-21 06z. **"2-hour latency" is relative to the 0.25° data, not to the model run.** ECMWF's own page says so, but the 2025 announcement is easy to misread. **ECMWF's page says the 0.1° tier carries extra fields for Forecast in a Box and limited-area model initialisation. The live data does not.** Full index comparisons find identical inventories in both tiers, with no model-level fields.

### CIP2 (Current Icing Product v2) — operational October 22, 2026 (12 UTC)
NCEP upgraded the Current Icing Product to version 2 on the scheduled date. CIP2 replaces the 13 km RAP background with 3 km HRRR, adds GOES-19 ABI bands 5 and 6, uses HRRR liquid water content instead of total water content, and uses GLM lightning instead of NLDN. For the first time, the 3 km GRIB2 output (60 altitude levels, hourly) is published on NOMADS.
- **Entry:** [CIP](./models/nowcasting_models/regional/usa/cip.md)
- **Authority:** [NWS SCN 26-87](https://www.weather.gov/media/notification/pdf_2026/scb26-87_Upgrade_Current_Icing_Product.pdf) (September 22, 2026)
- **Data impact:** New NOMADS path `com/cip/prod/` (also `com/cip/v2.0/`), two-day rolling window, no `.idx` files. The legacy CIP1 TGFTP feed (`DS.cip20`) ended with files dated 22 October 13:15 UTC. On the SBN, the 13 km CIP2 grid moves to the KWBB header, and icing severity is renumbered from parameter 234 to 37.

### STOFS-3D-Pacific SHEF bulletin units corrected — November 2, 2026 (12 UTC)
SCN 26-98 corrected the units of the STOFS-3D-Pacific SHEF bulletins to feet above MLLW from the 12 UTC cycle of November 2, 2026. Pacific SHEF bulletins from before that date carry the same header but different values. STOFS-3D-Pacific itself went operational with STOFS v3.1 on August 17, 2026; see the entry for that upgrade.
- **Entry:** [STOFS-3D-Pacific](./models/storm_surge_models/regional/usa/stofs-3d-pacific.md)
- **Authority:** [NWS SCN 26-98](https://www.weather.gov/media/notification/pdf_2026/scn26-98_STOFS_SHEF__bug_fix.pdf) (November 2, 2026)

### HYSPLIT 9.1 — RRFS coupling live (RRFS inputs present from November 2, 12 UTC)
NOAA's operational HYSPLIT transport and dispersion system is now coupled to RRFS, and the **NAM and HREF couplings are retired**. HYSPLIT 9.0 → 9.1 adds RRFS-derived ARL-packed meteorological input files for the 00/06/12/18 UTC cycles:
- `hysplit.tCCz.rrfs.${domain}`
- `hysplit.tCCz.rrfsfHH.${domain}`, where HH runs 00–42 in 6 h steps
- `hysplit.tCCz.rrfsa.${domain}`, archived

It removes the full `hysplit.tCCz.nam*` set and the regional-ensemble inputs `hysplit.tCCz.rens.{hiresw,hrrr,nam}.m0M`. SCN 26-78 sets November 3 as the effective date, but **the RRFS input files are already present from the 12 UTC cycle on November 2**, a day early.
- **Entry:** [HYSPLIT-Dust](./models/air_quality_models/regional/usa/hysplit-dust.md)
- **Authority:** [NWS SCN 26-78 AAA](https://www.weather.gov/media/notification/pdf_2026/scn26_78_Updated_HYSPLIT_%20v9.1_aaa.pdf) (October 2, 2026; moved the date from October 14). Original notice September 9, 2026: https://www.weather.gov/media/notification/pdf_2026/scn26-78_HYSPLIT_v9.1.pdf
- **Product timing change (affects catalogued output):** Per the SCN, the higher-resolution RRFS input delays the NAQFC dust files under `dustcs.YYYYMMDD/`:
  - **~11–15 minutes late at 06 UTC**
  - **~45–50 minutes late at 12 UTC**
  - `canned_wfo` products ~45–50 minutes late

  On November 3 the `dustcs.t06z.sfc.1hr.grib2` file landed at 09:09 UTC and the 12 UTC file at 15:45 UTC. No pre-upgrade cycle is still on NOMADS to measure the delay against, so the SCN's figures stand unverified. Anyone polling `dustcs.tCCz.{sfc,pbl}.1hr{,_227}.grib2` on a fixed schedule needs to widen their window.
- **Verification note:** Checked against `/pub/data/nccf/com/hysplit/prod/` on 2026-11-03.
  - The `hysplit.20261102/` directory has no regional-model inputs at 00 or 06 UTC and RRFS inputs from 12 UTC. **No `nam*` or `rens.*` file exists in either retained day.** Because NOMADS keeps only two days, whether the NAM inputs stopped at 06 UTC on November 2 or earlier cannot be established.
  - **The SCN's filename lines are correct, and its prose is not.** The prose lists `na, hi, ak, pr, firewx`. The files live are:
    - `rrfs.{firewx,hi,na,pr}`
    - `rrfsa.{ak,hi,na,pr}`
    - `rrfsfHH.{ak,conus}`

    So Alaska is carried only through `rrfsfHH` and the archive file, as the filename lines said.
  - The SCN's closing line, that Alaska and Hawaii "will continue using CMAQ v4", still reads as carried-over boilerplate. CMAQ belongs to the [AQM](./models/air_quality_models/regional/usa/aqm.md) component, and HYSPLIT-Dust is CONUS-only regardless.

### RRFSv1 and REFS — operational November 3, 2026 (12 UTC)
NOAA's next-generation convection-allowing system for North America went operational on schedule with the 12 UTC cycle. The legacy NAM, NAM Nest, HREF, SREF and HiresW (all domains except Guam) were retired on the same cycle; see *Recent retirements* below. November 3 was the fifth target date, and the first one held. The notices last changed on October 15, when SCN 26-48 was updated to AAF. That was a content-only update that left the date alone: it replaced the precipitation-type diagnosis, removed the `FRZR`/`FROZR` accumulations, changed three REFS products and added the fire-weather nest location file. SCN 26-47 stayed at AAC. No postponement notice was issued, and SCN 26-100 (issued 15:05 UTC on November 3, about the EMC verification graphics) describes the implementation as taking effect that day. **The model output is unchanged across the cutover, but the distribution paths are not**; see the November 3 item under *Format and distribution changes*. **See [UFS.md](./UFS.md) for the full UFS context.**
- **Entries:** [RRFS](./models/nwp_models/regional/usa/rrfs.md) · [REFS](./models/ensemble_models/regional/usa/refs.md)
- **Authority:** [NWS SCN 26-48 AAF](https://www.weather.gov/media/notification/pdf_2026/scn26-048_Updated_RRFS_and_REFS_Implementation.aaf.pdf) (RRFS/REFS implementation; October 15, 2026) + companion [SCN 26-47 AAC](https://www.weather.gov/media/notification/pdf_2026/scn26-47_Updated_Retirement_of_NAM_SREF_HREF_HiresW_NAM_MOS_aac.pdf) (terminations; October 2, 2026). SCN 26-48 was originally issued May 12, 2026 and updated July 6, August 24, September 9, October 2 and October 15, 2026.
- **Verification note:** Implementation confirmed from the live data on 2026-11-03:
  - Every RRFS hourly cycle on November 3 is present under `/rrfs/prod/`.
  - The 12 UTC synoptic cycle carries the full set of 947 GRIB2 files, 947 sidecars and 2 BUFR files, the same file names as the 12 UTC cycle of November 2.
  - The five members (488 GRIB2 files each) and the 1,740-file REFS `ensprod` set are complete.
  - The `.idx` record inventories of every RRFS, member and REFS file family checked are identical before and after the cutover.
  - So are the GRIB2 identification keys: `productionStatusOfProcessedData` 0, and `generatingProcessIdentifier` 134 for deterministic RRFS and 136 for members and REFS.

  Date history: early 2026 (PNS 25-41), then August 31, October 6 (AAB, July 6), October 14 (AAD, September 9) and November 3 (AAE, October 2). The August 24 update (AAC) did not change the date. No update gave a reason for a move.

### NBM v5.1 — operational November 3, 2026 (12 UTC)
The National Blend of Models moved to v5.1 on the RRFS/REFS cutover cycle. The release brings [RRFS](./models/nwp_models/regional/usa/rrfs.md) and the five RRFS ensemble members (labelled REFS) in as inputs, and drops the retired NAM (parent and nest) and the three HiResW members on the CONUS, Alaska, Hawaii and Puerto Rico domains. The formal notice, SCN 26-89, gives the change no version number; **the v5.1 label comes from MDL's NBM Versions page.** The planning decks had expected it as an interim "v5.0.1". Per MDL's v5.1 briefing:
- **No REFS time-lagged members are used.** "REFS" here means the five RRFS members, and HRRR usage is unchanged.
- **Guam keeps its two HiResW members** (ARW and FV3), since RRFS/REFS do not cover it. See [HiresW Guam](./models/nwp_models/regional/usa/hiresw-guam.md).
- **The weights from the removed systems were spread evenly across RRFS and REFS.** They are expert-weighted heavily for short-range precipitation, ptype and winter elements, resolution-weighted for 6–72 h precipitation, weighted equally for temperature, wind and humidity, and weighted dynamically for sky cover and precipitable water.
- **The domain seams at the edges of the old CAM domains are largely gone,** because RRFS runs on a single North American domain. Faint seams remain before about f036, where HRRR still contributes.
- **Two products are discontinued:** the CONUS core `DRYTPROB` (dry thunderstorm probability) record, and the `YYA*** KWEI` SBN header.
- **Entry:** [NBM](./models/nwp_models/regional/usa/nbm.md#nbm-v51-operational-november-3-2026)
- **Authority:** [NWS SCN 26-89](https://www.weather.gov/media/notification/pdf_2026/scn26-89_RRFS_Downstream.pdf) (October 2, 2026); MDL [NBM Versions](https://vlab.noaa.gov/web/mdl/nbm-versions) page and its linked briefing *NBM v5.1 — Changes related to RRFS/REFS usage*; MDL [NBM Model Inputs](https://vlab.noaa.gov/web/mdl/nbm-model-inputs) page (both read 2026-11-03)
- **Verification note:** Confirmed from the live data on 2026-11-03.
  - **`DRYTPROB` is gone from the NBM core CONUS files.** It is present at the 12 and 18 UTC cycles of November 2 and the 00 and 09 UTC cycles of November 3, and absent from the 12 and 18 UTC cycles of November 3.
  - **The input switch itself cannot be seen in the distributed files.**
  - **The NBM Model Inputs table now reflects v5.1.** RRFS and REFS are present, and NAM, HiResW, HREF and NAM MOS are absent. That answers the two points SCN 26-89 left open: HREF and NAM MOS are no longer inputs.
  - **The table has three oddities.** It omits the HiResW Guam members that the briefing says are kept. Its footer still says "v5.0". And it now lists HAFS-A/B as the tropical-cyclone inputs in place of HWRF/HMON, on a date not recorded (TBD).
  - **Separately, the NBM COG stream on AWS stopped at the cutover and resumed on November 9;** see *Format and distribution changes*.

### Other SCN 26-89 changes (ObsProc, MAG) — in effect November 3, 2026 (12 UTC)
SCN 26-89 also covers two non-NBM knock-on changes from the RRFS implementation and the NAM/SREF/HiresW/HREF retirements, on the same cycle:
- **ObsProc:** The NAM observation dumps under `obsproc/prod/nam.YYYYmmDD` are discontinued.
- **MAG website:**
  - NAM-HIRES, NAM-FireWx, NAM storm tracks and HREF switch to RRFS, RRFS-FireWx, RRFS storm tracks and REFS.
  - NAM, SREF (with storm tracks), HRW-ARW, HRW-ARW2, HRW-FV3 and NAM-SND are removed.
- **Authority:** [NWS SCN 26-89](https://www.weather.gov/media/notification/pdf_2026/scn26-89_RRFS_Downstream.pdf) (October 2, 2026)
- **Verification note:** **The NAM ObsProc dumps end with the 12 UTC dump of November 3.** That dump is a reduced set (90 files, against 105 at 00 and 06 UTC), and there is none at 18 UTC. The MAG changes are website graphics and cannot be checked from distributed files.

### C-LAEF AlpeAdria (GeoSphere Austria) — sole open-data feed from November 4, 2026; legacy 2.5 km endpoints shut down
GeoSphere Austria's 1 km **C-LAEF AlpeAdria** system replaces the 2.5 km **AROME-Aut** deterministic model and the 2.5 km **C-LAEF** ensemble. It is a 16+1-member convection-permitting ensemble, jointly developed and operated with ARSO (Slovenia) and DHMZ (Croatia), and its control member is published separately as the deterministic feed. The switch happened in two steps:
- **June 2026:** the model was swapped behind the old endpoints. From about mid-June, `nwp-v1-1h-2500m` and `ensemble-v1-1h-2500m` carried C-LAEF AlpeAdria output *interpolated to the old 2.5 km grid*, with the old parameter set, so existing users got the new model without changing anything. The native 1 km datasets `nwp-v2-1h-1km` and `ensemble-v2-1h-1km` followed on August 24, and GeoSphere announced the system as operational on September 22.
- **November 4, 2026:** the legacy endpoints were shut down on schedule. The last legacy deterministic run was **03 UTC** and the last legacy ensemble run was **00 UTC**. All four legacy datasets (`nwp-v1-1h-2500m`, `ensemble-v1-1h-2500m` and the interpolated `nwp-v2-1h-2500m` / `ensemble-v2-1h-2500m`) are now marked deprecated, with their update frequency set to "never".

What users gain on the 1 km feeds: a grid 2.5× finer (1300 × 945 points, against 594 × 492), **eight full ensemble runs a day instead of two**, all 17 raw ensemble members (previously only P10/P50/P90 were published), and new fields including MSLP, precipitation type and lightning density. The published area is nearly unchanged at about 43.0–51.5 °N, 5.0–22.6 °E. See *Format and distribution changes* for what breaks in migration.
- **Entries:** [C-LAEF AlpeAdria deterministic](./models/nwp_models/regional/austria/c-laef-alpeadria-deterministic.md) · [C-LAEF AlpeAdria](./models/ensemble_models/regional/austria/c-laef-alpeadria.md)
- **Authority:** GeoSphere Austria news, [A more powerful forecasting system for the Alps-Adriatic region](https://www.geosphere.at/en/news-and-events/news/geosphere-austria-a-more-powerful-forecasting-system-for-the-alps-adriatic-region) (September 22, 2026); shutdown notices on the Data Hub landing pages for [nwp-v2-1h-1km](https://data.hub.geosphere.at/dataset/nwp-v2-1h-1km) and [ensemble-v2-1h-1km](https://data.hub.geosphere.at/dataset/ensemble-v2-1h-1km) ("older versions of this dataset will be shut down on 4 November 2026")
- **Verification note:** Shutdown confirmed on 2026-11-04 from the live data. Legacy files exist up to the runs above and none after them, and the 1 km feeds carried every run from 06 UTC onward. At the time of checking, the final legacy runs were still downloadable and the Dataset API still listed both v1 datasets, but frozen. The two interpolated 2.5 km datasets already return 404 from the API. **The June swap was never announced on the legacy pages**, which kept describing the old AROME and C-LAEF models until they were deprecated. It was found from the successor-DOI chain between datasets and confirmed by comparing v1 and v2 forecasts for the same run, which agreed to within 1 °C out to +53 h. The 1 km grid, variable sets and ensemble member files were re-verified from the 2026-11-04 runs.

### NWPS v1.5 — operational November 9, 2026 (12 UTC)
NOAA's Nearshore Wave Prediction System, the on-demand SWAN runs for 36 NWS coastal forecast offices, moved to v1.5.
- **Hazard guidance:** probabilistic rip current and wave runup guidance (text files plus nine hazard fields in the CG1 GRIB2) extended to 11 more offices: LOX, MTR, EKA, MFR, PQR, SEW, SGX, BRO, LCH, LIX, CRP.
- **Meshes:** 12 offices moved to unstructured meshes. For nine offices the separate nested-grid runs and nested spectra were dropped in favour of interpolation from the mesh.
- **Nested grids:** Eureka gained a Humboldt Bay grid, and the Grays Harbor nest moved from Portland OR to Seattle.
- **File names:** all files renamed to all-lowercase NCO-standard names (e.g. `nwps.tCCz.cg1.<wfo>.grib2`, formerly `<wfo>_nwps_CG1_YYYYMMDD_CC00.grib2`), and the forcing staging directory renamed from `estofs` to `stofs`.
- **Entry:** [NWPS](./models/wave_models/regional/usa/nwps.md) (new)
- **Authority:** [NWS SCN 26-91](https://www.weather.gov/media/notification/pdf_2026/scn26-91_nwps_1.5.0.pdf)
- **Verification note:** Confirmed on NOMADS on 2026-11-19.
  - **Rollout:** all 11 new offices publish rip and runup files and the new grids exist. 27 offices now have runup and 31 rip probability.
  - **Feeds closed:** the parallel feed `nwps/para/` returns HTTP 403, and the polar.ncep.noaa.gov development feed is gone.
  - **Naming discrepancy:** the tracking-file name differs from the SCN (`cg0_trkng`, not `cg0.trkng`).
  - **No cloud archive:** NWPS has no cloud archive; NOMADS keeps about five days.

### ICON-EU-EPS (DWD) — `PMSL` added, November 10, 2026 (unannounced)
Mean sea level pressure appeared in the v1 ICON-EU-EPS tree as a new parameter directory, created November 10, 2026. It covers all 40 members and all four cycles with the standard 91-step schedule (hourly to +75 h, then 3-hourly to +120 h), and decodes as `prmsl` on grid #63. That brings the feed to 29 parameters and adds 3,640 files per run. The global ICON-EPS feed still has no `PMSL`.
- **Entry:** [ICON-EU-EPS](./models/ensemble_models/regional/germany/icon-eu-eps.md)
- **Authority:** none — no DWD newsletter or change notice mentions it. Found by directory listing and GRIB decoding on 2026-12-13.

### ICON (DWD) — Meteosat-12 AMVs replace Meteosat-10 in global data assimilation, November 11, 2026 (09 UTC assimilation)
Atmospheric motion vector winds from Meteosat-12 (MTG-I1) replace those from Meteosat-10. DWD reports slightly better forecasts up to 4 days in all regions, most clearly in the upper tropical troposphere, which it attributes to a better height-assignment algorithm. No output changes.
- **Entries:** [ICON Global](./models/nwp_models/global/germany/icon-global.md) · [ICON-EU](./models/nwp_models/regional/germany/icon-eu.md)
- **Authority:** DWD ICON change notice, [11 November 2026](https://www.dwd.de/DE/fachnutzer/forschung_lehre/numerische_wettervorhersage/nwv_aenderungen/_functions/DownloadBox_modellaenderungen/icon/pdf_2026/pdf_icon_11_11_2026.pdf?__blob=publicationFile)

### CEMS Fire Seasonal — updates suspended from November 16, 2026
Updates to the GEFF seasonal fire danger dataset on the CEMS Early Warning Data Store stopped on November 16, 2026, "until further notice", while ECMWF restructures the MARS archive behind its Global Wildfire datasets. The latest initialisation available is **2026-10-01**. The 2026-11-01 start, normally published on December 5, will not appear until the work finishes. The companion ERA5-driven `cems-fire-historical-v1` dataset, normally updated daily, also stopped, at 2026-11-14.

ECMWF describes these stages:
- **Retrieval:** all data is retrieved from MARS, estimated at "a few weeks".
- **Removal:** the existing data is removed and the dataset pages become unavailable for a time.
- **Re-archiving:** the data is re-archived under the new structure, and older data may take a few days to reappear.

Data values are stated to be identical, but **GRIB keys change**. In ECMWF's sample from the historical dataset, `expver` goes from `0001` to `9999`, and new `forcing`, `timespan` and `modelVersion` (`v4.0`) keys appear. The exact keys for the seasonal dataset after re-ingestion are TBD. Expect a gap in availability, and check ingest code that filters on `expver`.
- **Entry:** [CEMS Fire Seasonal](./models/fire_danger_models/global/eu/cems-fire-seasonal.md)
- **Authority:** EWDS dataset notice of November 12, 2026, shown on the dataset page and returned with every API request; ECMWF Confluence, [Upgrade of the Global Wildfire Mars structure](https://confluence.ecmwf.int/spaces/CEMS/pages/738062330/Upgrade+of+the+Global+Wildfire+Mars+structure)
- **Verification note:** Checked 2026-11-29. The seasonal catalogue was last updated on 2026-11-05 and runs to the 2026-10-01 start, and the historical catalogue was last updated on 2026-11-16 and runs to 2026-11-14. Files retrieved on 2026-11-29 still carry the old keys (`expver` `0001`, `origin` `ecmf_od`).

### Bris (MET Norway) — 12-hourly stream raised from 30 to 50 members, autumn 2026 (unannounced)
The ten-day stream of MET Norway's AI ensemble now has 50 members instead of 30. The six 850 hPa fields it carried in September are gone, leaving surface fields only. The two radiation fields were also missing from the 13 December 00 UTC to 15 December 00 UTC files and returned with the 15 December 12 UTC run. The 3-hourly 16-member stream is unchanged.
- **Entry:** [Bris](./models/ensemble_models/regional/norway/bris.md)
- **Authority:** MET Norway's [Bris wiki page](https://github.com/metno/NWPdocs/wiki/Bris), changed from 30 to 50 members on November 16, 2026. No status notice was posted, and the 850 hPa and radiation changes are not mentioned anywhere.
- **Verification note:** Checked against the live files on 2026-12-15. The exact switch dates are TBD, because the feed keeps only about three days.

### GEOS-FP upgraded to GEOS-5.44.6 (NASA GMAO) — operational November 18, 2026 (06 UTC)
NASA's near-real-time global forecast moved from GEOS-5.43.0 to **GEOS-5.44.6**. GMAO's GEOS System News index lists an item titled "GEOS Forward Processing (GEOS-FP) Upgrade on October 29, 2026", but its text could not be retrieved, and the live cutover came about three weeks after that date. Science changes are TBD.
- **Entry:** [GEOS-FP](./models/nwp_models/global/usa/geos-fp.md)
- **Authority:** none retrievable. The date and version come from the files themselves.
- **Product change:** eight new variables in `inst3_3d_ext_Np` (`duextcoef002/003`, `niextcoef002/003`, `ssextcoef002/003`, `suextcoef002/003`, all labelled only "extinction coefficient"; wavelengths TBD). Variable sets of the other 21 OPeNDAP collections, file counts per run, grids and paths are unchanged.
- **Telling the versions apart:** the global attribute `Source` in every NetCDF-4 file reads `GEOSadas-5_44_6` from the 2026-11-18 06 UTC run onward and `GEOSadas-5_43_0` before it.
- **Verification note:** Checked 2026-12-03 on the HTTPS tree, reading `Source` for every cycle from 2026-11-18 to 2026-11-23 (00 UTC on the 18th is the last 5.43.0 run). The variable comparison was done on OPeNDAP DDS for the 2026-11-17 00 UTC and 2026-12-02 00 UTC runs. GEOS-FP keeps only about 16 days of forecasts, so the last pre-upgrade runs will roll off the server by about 2026-12-05.

### CAMS European air quality forecasts — upgrade U11, live from November 25, 2026
The CAMS regional multi-model ensemble (11 models plus the ENSEMBLE median) moved to upgrade U11. Changes:
- **New anthropogenic emissions:** CAMS_REG v9.1 for reference year 2025, with CAMS-REG-TEMPO v6.1 temporal profiles.
- **Two new output levels:** 20 m and 8000 m, making 12 in total.
- **Hazel pollen added**, the seventh pollen type.
- **Deposition fluxes added:** wet and dry deposition of oxidised sulphur, oxidised nitrogen and reduced nitrogen, surface only.
- **Surface definition changed:** gas conversion now uses standard temperature and pressure (293 K, 1013 hPa), while aerosols use local conditions. Surface gas concentrations are therefore not strictly homogeneous across the date.
- **Entry:** [CAMS Regional](./models/air_quality_models/regional/eu/cams-regional.md)
- **Authority:** ECMWF Confluence, [CAMS Regional: European air quality analysis and forecast data documentation](https://confluence.ecmwf.int/display/CKB/CAMS+Regional%3A+European+air+quality+analysis+and+forecast+data+documentation) (upgrade table, "U11 — November 2026"; no day given)
- **Verification note:** The start date comes from the live ADS request constraints, checked 2026-11-29. The 20 m and 8000 m levels, hazel pollen and the deposition variables are all offered from the **2026-11-25** forecast onward and for no earlier date. The previous upgrade, U10b (May 2026, adaptation to IFS/CAMS Cycle 50r1), is older than this page's three-month window and is recorded in the entry.

### DWD ICON Open Data — legacy download trees ended after November 30, 2026
DWD's old flat download trees for ICON, ICON-EU, ICON-D2, ICON-EPS, ICON-EU-EPS and ICON-D2-EPS were discontinued after **November 30, 2026**. These models are now available only under the `/weather/nwp/v1/m/` URL scheme, on the native triangular grid. The **regular lat–lon products for ICON-EU (0.0625°) and ICON-D2 (0.02°) ended with the old trees**, and DWD offers no replacement. Visibility (`VIS`) was withdrawn from all ICON open data, and `/weather/lib/cdo/` (grid files and prebuilt CDO weights) was deleted. See *Format and distribution changes* for the full breakdown.
- **What users need now:** grid files from MPI-M (http://icon-downloads.mpimet.mpg.de/dwd_grids.xml — the plain `http://` address DWD gives; the `https://` form reset the connection when tested), and DWD's cdo regridding guide (https://gitlab.opencode.de/dwd/open-data/regrid-native-icon-grid) for anyone who needs a regular grid. DWD says the guide reproduces the old ICON-D2 lat–lon data, but **not exactly the old ICON-EU product**, which used other interpolation methods than nearest-neighbour for some fields; DWD points to the "Available Output Fields" tables of the ICON Database Reference Manual for the method per field and suggests Python's `scipy.interpolate` where cdo can't do it. DWD also published an example tool for bulk-downloading large numbers of v1 files, aimed mainly at the per-member ensemble layout: https://gitlab.opencode.de/dwd/open-data/download-inventory-example.
- **Entries:** [ICON Global](./models/nwp_models/global/germany/icon-global.md) · [ICON-EU](./models/nwp_models/regional/germany/icon-eu.md) · [ICON-D2](./models/nwp_models/regional/germany/icon-d2.md) · [ICON-EPS](./models/ensemble_models/global/germany/icon-eps.md) · [ICON-EU-EPS](./models/ensemble_models/regional/germany/icon-eu-eps.md) · [ICON-D2-EPS](./models/ensemble_models/regional/germany/icon-d2-eps.md); also [ICON-D2-RUC](./models/nwp_models/regional/germany/icon-d2-ruc.md) · [ICON-D2-RUC-EPS](./models/ensemble_models/regional/germany/icon-d2-ruc-eps.md) · [ICON-ART-EU](./models/air_quality_models/regional/germany/icon-art-eu.md) (VIS removal only)
- **Authority:** DWD Open Data newsletters of [2 September](https://www.dwd.de/DE/leistungen/opendata/neuigkeiten/opendata_september2026_1.html), [3 November](https://www.dwd.de/DE/leistungen/opendata/neuigkeiten/opendata_november2026_1.html) and [25 November 2026](https://www.dwd.de/DE/leistungen/opendata/neuigkeiten/opendata_november2026_4.html)
- **Verification note:** The old trees were still served for a short time into December. When checked on 2026-12-13, `/weather/nwp/` held only `v1/`, `snow4/` and the manifest; the six old paths and `/weather/lib/cdo/` returned HTTP 404, and no v1 tree had a `VIS` directory. Grids, parameter lists and step patterns in the v1 trees were unchanged apart from the new ICON-EU-EPS `PMSL` (see its item above).

### ICON-CH1-EPS, ICON-CH2-EPS and KENDA-CH1 (MeteoSwiss) — operational December 2, 2026 (12 UTC)
MeteoSwiss upgrades its ICON model system as a single package: KENDA-CH1 from the 10 UTC analysis cycle, and both forecast ensembles from the 12 UTC run. The headline change is **direct assimilation of 3-D reflectivity volume scans** from the five Swiss C-band radars, with latent heat nudging kept alongside. Other changes:
- a dedicated bulk **urban parameterisation**;
- recalibrated subgrid-scale orography to reduce 10 m wind underestimation in the Alps;
- turbulence, trace-gas, Rayleigh-damping and snow changes.

Two **diagnostics change definition**, so their series are not homogeneous across the date:
- **`VMAX_10M` gusts:** now computed from a 10-minute mean 10 m wind, with a limiter when the wind is strong.
- **`VIS` night visibility:** the conversion factor is recalibrated, lowering diagnosed night visibility below 500 m.

No parameters are added or removed, and the encoding is unchanged. The one output change is the `localNumberOfExperiment` GRIB key (641 for ICON-CH1-EPS, 743 for ICON-CH2-EPS, 821 for KENDA-CH1), which can be used to tell the configurations apart. The notice calls it new, but the key was already in the files with the value 1. No user action is required. The precipitation-type diagnostic (PTYPE) that the COSMO GM 2026 report had listed for this release is not in the notice.
- **Entry:** [ICON-CH-EPS](./models/nwp_models/regional/switzerland/icon-ch-eps.md)
- **Authority:** MeteoSwiss [ICON Info, 2 December 2026](https://opendatadocs.meteoswiss.ch/assets/files/2026-12-02%20ICON-Info-d599b4df5be92abc440457a463ef4192.pdf), listed under "Upcoming changes" on the [ICON-CH1/2-EPS changelog page](https://opendatadocs.meteoswiss.ch/e-forecast-data/e2-e3-numerical-weather-forecasting-model-changelog). ICON commit `5248980f`.
- **Verification note:** Confirmed on time from the live data on 2026-12-02, by decoding the control `T_2M` files from the STAC API:
  - **ICON-CH1-EPS:** `localNumberOfExperiment` is 1 in the 06 and 09 UTC runs and 641 from 12 UTC.
  - **ICON-CH2-EPS:** 1 at 06 UTC and 743 at 12 UTC.
  - **KENDA-CH1:** 1 at 09 UTC and 821 from 10 UTC.
  - **Reading the key:** it sits in GRIB2 section 2, local definition 253 for the forecasts and 254 for KENDA. Because the centre is `lssw`, stock ecCodes does not decode it and needs the COSMO definitions. Without them, read bytes 18–19 of section 2 as a big-endian integer.
  - **Not checked:** whether the parameter set is unchanged.

### GloFAS v5.0 — operational December 9, 2026 (00 UTC); EWDS datasets switched December 10
The Global Flood Awareness System moved from v4.5 to v5.0 with the 00 UTC run of December 9, 2026 (ECMWF latest-release page). The CEMS Early Warning Data Store switched over the next day. Model changes:
- **Hydrological model:** open-source LISFLOOD v5.0.0.
- **Inputs:** revised 0.05° input maps, including soil hydraulic properties, and updated lake and reservoir inputs.
- **Calibration:** recalibrated at **5,378** in-situ gauging stations, up from 1,995 at v4.0.
- **Thresholds:** new return-period thresholds with trend adjustment, based on a 1979–2025 climatology. ECMWF's technical table gives 1980–2025, without explaining the difference.
- **Reporting points:** 18,414, with the minimum upstream area lowered to 150 km².
- **Unchanged:** the grid stays at 0.05°.

**v4.0 keeps running in parallel for 10 months**, but its runs after December 8 are not yet on EWDS. **The release changed far more on the data store than the November notices described.** In particular, the 30-day forecast product is gone and a new 46-day dataset replaces it — see *Format and distribution changes* and *Recent retirements*. EFAS, which has its own version series (v5.6 since February 2026), is not affected.
- **Entries:** [GloFAS Forecast](./models/hydrological_models/global/eu/cems-glofas-forecast.md) · [GloFAS Sub-seasonal](./models/hydrological_models/global/eu/cems-glofas-subseasonal.md) (new) · [GloFAS Seasonal](./models/hydrological_models/global/eu/cems-glofas-seasonal.md)
- **Authority:** ECMWF Confluence, [Latest operational GloFAS release](https://confluence.ecmwf.int/display/CEMS/Latest+operational+GloFAS+release) (v5.0 "launched on 09 December 2026 00z"); EWDS dataset messages of December 10, 2026
- **Verification note:** Verified live on December 10, 2026 by decoding GRIB2 retrieved from all three datasets with an account key. v5.0 files carry `generatingProcessIdentifier` **42**, and v4.0 files carry **41** — the only version marker in the headers, since the v4.0 archive was re-encoded to the new scheme as well. The medium-range ensemble and the sub-seasonal ensemble are bit-for-bit identical for days 1–15.

### GEFS v12.3.25 — GEFS-Aerosols dust fix, December 9, 2026
NCEP updated the `rdrag.dat` fix files of the GEFS aerosol (`chem/`) run to correct under-produced dust emissions over Asia. The total and dust values of `PMTC`, `PMTF`, `AOTK`, `ASYSFK`, `COLMD`, `SCTAOTK` and `SSALBK` change in both the `a2d_0p25` and `a3d_0p50` products. File names, timing and dissemination are unchanged, and the meteorological ensemble is not affected.
- **Entries:** [GEFS-Aerosols](./models/air_quality_models/global/usa/gefs-aerosols.md) · [GEFS](./models/ensemble_models/global/usa/gefs.md)
- **Authority:** [NWS SCN 26-107](https://www.weather.gov/media/notification/pdf_2026/scn26-107_GEFS_12.3.25.pdf) (December 9, 2026)
- **Data impact:** Dust and AOD time series have a discontinuity at this date.

### P-ETSS v1.4.6 (with ETSS) — operational December 2026 (scheduled for December 22, 12 UTC)
A bug-fix release for the station products of NOAA's extra-tropical storm surge models. The notice lists no changes to the gridded GRIB2 products.
- **SHEF window:** extended from 0–101 to 0–102 hours, so each station now has 103 values instead of 102.
- **SHEF time shift:** series that ran one hour early at stations using the FFT bias correction are fixed.
- **Hours 101–102:** the same stations no longer fall back to the 5-day average bias in CSV and SHEF.
- **Entries:** [P-ETSS](./models/storm_surge_models/regional/usa/petss.md) · [ETSS](./models/storm_surge_models/regional/usa/etss.md)
- **Authority:** [NWS SCN 26-115](https://www.weather.gov/media/notification/pdf_2026/scn26-115__PETSS_v1.4.6.pdf) (December 21, 2026)
- **Data impact:** SHEF data from before the fix has wrong times at about 21–23 of 451 stations. The [P-ETSS notes](./models/storm_surge_models/regional/usa/petss.md#notes) list them.
- **Verification note:** Both bugs were present in v1.4.5 output on 2026-12-21. All seven cycles from 00 UTC on December 25 to 12 UTC on December 26 have the fixes: all 451 stations carry 103 SHEF values that match the CSV exactly, with no jump at hour 101. No implementation confirmation was found, and NOMADS keeps only two days, so the exact first cycle couldn't be checked.

### NBM v5.2 — scheduled for January 25, 2027 (12 UTC)
An upgrade of the National Blend of Models that targets winter spread, short-range precipitation and the Pacific domains.
- **Winter:** wider spread in the 24, 48 and 72 h snow and ice percentiles. Winter products arrive up to 10 minutes later.
- **6-hour precipitation (CONUS and Alaska):** raw convection-allowing model precipitation is restored to fix a dry bias.
- **Guam, Hawaii and Oceanic:** changes to precipitation, PoP and wind, with more use of NHC's gridded tropical cyclone forecast.
- **ACCESS (BoM) is removed** as an input to all fields.
- **Text bulletins:** the version number, missing since v5.1, returns to the station header line.
- **Entry:** [NBM](./models/nwp_models/regional/usa/nbm.md#upcoming-changes)
- **Authority:** [NWS SCN 26-116](https://www.weather.gov/media/notification/pdf_2026/scn26-116_NBMv5.2.pdf) (December 28, 2026). The notice says "Tuesday, January 25 2027", but January 25 is a **Monday**, so the date may be corrected to Tuesday, January 26. It moves to a later weekday in the event of a Critical Weather Day, Enhanced Caution Event or significant weather.
- **Verification note:** The parallel feed on AWS (`s3://noaa-nbm-para-pds/`) already carries the change. For the 12 UTC cycle of December 28, 2026, oceanic U wind there matches speed and direction as described, and 6-hour precipitation is higher than in v5.1 over CONUS and Alaska.

### HARMONIE-AROME Cy43 → Cy46 (KNMI / UWC-West) — scheduled for March 16, 2027
UWC-West's shared HARMONIE-AROME configuration moves from Cycle 43 to Cycle 46. **KNMI
has set the transition for 16 March 2027**, replacing its earlier "from mid-January 2027".
A full pre-operational run (e-suite), including the ensemble, has been running at UWC-West
since 14 December 2026, and KNMI's procedures require three months of it. **Cy43 data
continues in parallel until 16 April 2027.** DMI, which distributes the same model, expects
its own file format to change in **Q2 2027** (see *Format and distribution changes*). The headline change for data users is the
encoding: Cy46 writes WMO-compliant **GRIB2** directly, replacing Cy43's GRIB1 with KNMI
local table 253. The test streams also show **undocumented content changes**, most
importantly relative humidity and cloud cover moving from fractions to percent (see
*Format and distribution changes*). Scientifically the cycle itself brought little new; the improvements come from
UWC-West's own additions on top of it — shallow convection scheme changes, new
physiography (GLO-90 DEM at 150 m, updated ECOCLIMAP-SG maps), reduced evaporation and
roughness for low vegetation, ECUME6 air-sea fluxes, forecast SST as surface boundary
condition, and assimilation of T2m/RH2m plus low-peaking microwave channels.

Test-phase data streams are live on the KNMI Data Platform for **P1** (Netherlands, since
6 August 2026, `harmonie_arome_cy46_p1`) and for **P3 and P5** (Europe/DINI, published
11 September 2026, `harmonie_arome_cy46_p3` and `harmonie_arome_cy46_p5`), and since 10 November 2026 also for
**L20** (North Sea forcing, native DINI grid, `harmonie_arome_cy46_l20`). All four use
CC BY 4.0 and the same Open Data API and MQTT access as the operational datasets. **The
ensemble packages (P2a, P2b, P4a, P4b) are due on the platform from 15 January 2027**, which
KNMI describes as an aim. They and the Caribbean BES domains had no test stream yet when
re-checked on 26 December 2026. No separate entry is catalogued for
the test streams; the existing entries will be revised at cutover.

- **Entries:** [HARMONIE-AROME Netherlands (P1)](./models/nwp_models/regional/netherlands/harmonie-arome-netherlands.md) · [HARMONIE-AROME Europe/DINI (P3/P5)](./models/nwp_models/regional/netherlands/harmonie-knmi.md) · [HARMONIE-AROME North Sea Forcing (L20)](./models/nwp_models/regional/netherlands/harmonie-knmi-l20.md) · [HARMONIE-AROME EPS Netherlands (P2a)](./models/ensemble_models/regional/netherlands/harmonie-eps-knmi-nl.md) · [HARMONIE-AROME EPS Europe (P4a)](./models/ensemble_models/regional/netherlands/harmonie-eps-knmi-eu.md) · [HARMONIE DINI and IG (DMI)](./models/nwp_models/regional/denmark/harmonie-dmi.md) (Q2 2027) · [DINI-EPS derived products (DMI)](./models/ensemble_models/regional/denmark/harmonie-dini-eps-dmi.md) · [HARMONIE-AROME Ireland (Met Éireann)](./models/nwp_models/regional/ireland/harmonie-arome-ireland.md) (no date found)
- **Authority:** KNMI Data Platform news, [Transition to Harmonie 46 in March 2027](https://english.knmidata.nl/latest/news/2026/12/17/transition-to-harmonie-46-in-march-2027) (17 December 2026, current schedule), [Transition to Harmonie 46 in early 2027](https://english.knmidata.nl/latest/news/2026/10/14/transition-to-harmonie-46-in-early-2027) (15 October 2026, superseded schedule), [Test data available for Harmonie 46](https://english.knmidata.nl/latest/news/2026/04/15/test-data-available-for-harmonie-46) (15 April 2026, superseded schedule) and [Test data stream available for Harmonie 46](https://english.knmidata.nl/latest/news/2026/08/11/test-data-stream-available-for-harmonie-46) (11 August 2026); UWC-West "HARMONIE CY46 Evaluation" verification report and P1/P3 content manifests, https://surfdrive.surf.nl/s/4XGmiN9i68PPjZy; HIRLAM [Harmonie 46h1.1 release notes](https://github.com/Hirlam/Harmonie/wiki/Harmonie-46h1.1-release-notes)
- **Verification note:** KNMI's schedule of 17 December 2026 gives testing until 16 March
  2027, transition from 16 March to 16 April, and follow-up from March to May. It gives no run
  time for the switch. The date has slipped four times: from autumn 2025, April 2026, November
  2026 and mid-January 2027. Unlike the last one, this is an exact date. The notice does not
  mention L20 or the KNMI-operated Caribbean (BES) domains, so whether they move on the same
  date is not confirmed. The verification report also lists DINI-EPS with updated SPP settings
  as an outstanding task, so the EPS entries may need changes beyond the encoding switch.

### GFSv17 — moved to late 2027
NOAA's coupled GFS/GDAS v17 upgrade is no longer planned for October 2026. The updated PNS 26-29 (AAA, October 28, 2026) ties the implementation to the move of NWS high-performance computing operations to the commercial cloud, **now anticipated in late 2027**. The science package is unchanged in outline:
- C1152 (~9 km) FV3 atmosphere, up from C768
- MOM6 ocean, CICE6 sea ice and WAVEWATCH III waves, coupled through CMEPS
- JEDI-based assimilation for ocean, sea ice and snow

There is no SCN yet. **See [UFS.md](./UFS.md).**
- **Entries:** [GFS](./models/nwp_models/global/usa/gfs.md) · [GEFS](./models/ensemble_models/global/usa/gefs.md)
- **Authority:** [NWS PNS 26-29 AAA](https://www.weather.gov/media/notification/pdf_2026/pns26-29_Updated_Science_for_GFSv17_aaa.pdf) (October 28, 2026); original [PNS 26-29](https://www.weather.gov/media/notification/pdf_2026/pns26-29_Science_for_GFSv17.pdf) (April 15, 2026)

### NBM winter-guidance and Southwest Pacific package — planned, unnumbered, no formal schedule
A later NBM package, expected after v5.2. Its planned scope:
- 12-hour winter products
- fixes for "blocky" percentile and precipitation-type (ptype) fields
- remaining post-v5.0 winter-weather guidance work
- a new Southwest Pacific domain, a coverage expansion rather than a methodology change

**The early-2026 decks called this package "v5.1", but that number has since gone to the RRFS/REFS input release of November 3, 2026** (see the NBM v5.1 item above), and v5.2 is the January 2027 release above, so the package currently has no version label. SCN 26-116 (v5.2) mentions none of the scope listed here except winter guidance, where it fixes the percentile spread. No NWS Service Change Notice or PNS has been issued and it does not appear on the NBM versions page. This is a planning signal only, and no implementation date is recorded here until a formal notice is issued.
- **Entry:** [NBM](./models/nwp_models/regional/usa/nbm.md#planned-future-versions)
- **Source:** NBM user webinar (April 15, 2026) and WPC/HMT "NBMv5 Winter Overview" (February 10, 2026) — presentation decks, not authoritative notices

---

## Recent retirements

### NAM, NAM Nest, HREF, SREF, HiresW (except Guam), NAM MOS — retired November 3, 2026 (12 UTC)
Retired on the cycle that brought RRFSv1 and REFS into operations, under NWS SCN 26-47 (termination; AAC update of October 2, 2026). The set was first proposed in NWS PNS 25-41 (June 26, 2025). Their catalogue entries have been removed, in line with the catalogue's practice of not keeping discontinued datasets. **See [UFS.md](./UFS.md) for the consolidation context.**

Last cycles on NOMADS, verified 2026-11-03. None of these systems produced a 12 UTC cycle that day.

| System | Last cycle | Replacement |
|---|---|---|
| NAM (12 km parent and all 3 km nests, including fire weather) | 06 UTC, November 3 | [RRFS](./models/nwp_models/regional/usa/rrfs.md) |
| HREF | 06 UTC, November 3 | [REFS](./models/ensemble_models/regional/usa/refs.md) (60 h, 4× daily on all domains) |
| SREF | 09 UTC, November 3 | [REFS](./models/ensemble_models/regional/usa/refs.md) |
| HiresW CONUS and Hawaii | 00 UTC, November 3 | [RRFS](./models/nwp_models/regional/usa/rrfs.md) / [REFS](./models/ensemble_models/regional/usa/refs.md) |
| HiresW Alaska and Puerto Rico | 06 UTC, November 3 | [RRFS](./models/nwp_models/regional/usa/rrfs.md) / [REFS](./models/ensemble_models/regional/usa/refs.md) |
| NAM MOS | retired alongside NAM | — |

- **HiresW Guam continues.** RRFS does not reach Guam, so that domain was explicitly preserved, and its 12 UTC cycle ran normally on both cores. See [HiresW Guam](./models/nwp_models/regional/usa/hiresw-guam.md).
- **Old output is still listed for now.** The `nam/`, `href/`, `sref/` and `hiresw/` NOMADS trees still list the final days of output until they age out. Do not mistake a populated directory for a running system.
- **NARRE is not part of this wave.** NARRE-TL was decommissioned on or about January 7, 2026 under [NWS SCN 25-87](https://www.weather.gov/media/notification/pdf_2025/scn25-87_EMC_services_termination.pdf). That is why it is absent from SCN 26-47.
- **Same-day changes under other notices:**
  - The NAM and HREF couplings into HYSPLIT were retired under SCN 26-78 (see the HYSPLIT 9.1 item).
  - The NBM input change became NBM v5.1 (see the NBM v5.1 item), and the ObsProc and MAG consequences fall under SCN 26-89 (see the item after it).
  - The NAM-Nest and WRF-ARW drivers that the [National Water Model](./models/hydrological_models/regional/usa/nwm.md) documents for its Hawaii and Puerto Rico forcing were retired, with no NWM notice. Forcing files are still produced, with no source metadata.
- **Authority:** [NWS SCN 26-47 AAC](https://www.weather.gov/media/notification/pdf_2026/scn26-47_Updated_Retirement_of_NAM_SREF_HREF_HiresW_NAM_MOS_aac.pdf) (October 2, 2026); [NWS PNS 25-41](https://www.weather.gov/media/notification/pdf_2025/pns25-41_RRFS_legacy_model_cessation.pdf) (June 26, 2025)

### AROME-Aut and C-LAEF 2.5 km (GeoSphere Austria) — retired from open data; endpoints shut down November 4, 2026
The models themselves left the public feed in June 2026, when C-LAEF AlpeAdria output started flowing through their endpoints. The endpoints were shut down on November 4. The former `arome-austria.md` and `c-laef.md` entries were renamed and rewritten as the C-LAEF AlpeAdria entries, which carry the predecessors' version history (C-LAEF operational from November 2019, cy43t2 from December 2021).

| System | Last legacy run | Replacement |
|---|---|---|
| AROME-Aut, 2.5 km deterministic (`nwp-v1-1h-2500m`) | 03 UTC, November 4 | [C-LAEF AlpeAdria deterministic](./models/nwp_models/regional/austria/c-laef-alpeadria-deterministic.md) (`nwp-v2-1h-1km`) |
| C-LAEF, 2.5 km ensemble percentiles (`ensemble-v1-1h-2500m`) | 00 UTC, November 4 | [C-LAEF AlpeAdria](./models/ensemble_models/regional/austria/c-laef-alpeadria.md) (`ensemble-v2-1h-1km`) |

- **The "last legacy runs" are AlpeAdria output, not AROME-Aut or C-LAEF.** The 2.5 km endpoints had carried interpolated AlpeAdria data since about mid-June. The last genuine AROME-Aut and C-LAEF forecasts were distributed around then, and the exact date has not been published.
- **Old output is still listed for now.** The final legacy files and the v1 API datasets remained reachable on November 4 but receive no new runs.
- **Authority:** see the C-LAEF AlpeAdria item under *Imminent or recent changes*.

### GloFAS 30-day forecast — withdrawn from the CEMS Early Warning Data Store, December 10, 2026
With GloFAS v5.0, `cems-glofas-forecast` stopped offering the 30-day product: IFS ENS for days 1–15 spliced onto one-day-old extended-range meteorology for days 16–30. ECMWF had kept it on EWDS for "continued access" after the portal moved to 46 days at v4.3. Both the v5.0 and the legacy v4.0 series now stop at 15 days. The extended range is the new 46-day [GloFAS Sub-seasonal](./models/hydrological_models/global/eu/cems-glofas-subseasonal.md) dataset. Pre-v4.0 forecasts (2019-11-05 to 2023-07-25) were also dropped from the dataset.
- **Entries:** [GloFAS Forecast](./models/hydrological_models/global/eu/cems-glofas-forecast.md) · [GloFAS Sub-seasonal](./models/hydrological_models/global/eu/cems-glofas-subseasonal.md)
- **Knock-on:** NOAA's [STOFS-3D-Pacific](./models/storm_surge_models/regional/usa/stofs-3d-pacific.md) stages `GLOFAS-global-30day_YYYYMMDD.nc` files from this product. The latest when checked (23:17 UTC on December 10, just after the feed's usual daily upload time of about 23:16 UTC) was the December 8 run. Whether its river forcing moves to another dataset is not yet known.

---

## Scheduled retirements

No model retirement affecting this catalogue currently has a formal notification (NWS notification index re-checked 2026-11-03).

---

## Expected future retirements

These systems are publicly signaled but have **no formal retirement notification** as of early November 2026 (NWS notification index re-checked 2026-11-03). They are expected to be retired with RRFSv2 (MPAS-based). **See [UFS.md](./UFS.md) for the second-wave retirement context.**

- [HRRR](./models/nwp_models/regional/usa/hrrr.md) — expected with RRFSv2
- [RAP](./models/nwp_models/regional/usa/rap.md) — expected with RRFSv2

Outside NOAA:

- [BAM (CPTEC/INPE)](./models/nwp_models/global/brazil/bam-cptec.md) — expected after the transition to [MONAN](./models/nwp_models/global/brazil/monan-cptec.md), which became INPE's operational NWP model in September 2026. INPE has said only that BAM forecasts will continue "temporarily", with no end date. The public BAM feed was still complete as of 8 December 2026.
- [NAVGEM (FNMOC)](./models/nwp_models/global/usa/navgem.md) — expected to be replaced by NRL's nonhydrostatic NEPTUNE model. A November 2026 NRL release says NEPTUNE's first operational implementation will replace the Navy's global atmospheric prediction system, but gives no date and does not mention public data. Whether the [FNMOC Ensemble](./models/ensemble_models/global/usa/fnmoc-ensemble.md) and [FNMOC Wave Ensemble](./models/wave_models/global/usa/fnmoc-wave-ensemble.md) are affected is not stated. The NOMADS `navgem.YYYYMMDD/` feed was still complete as of 10 December 2026.

---

## Experimental and pre-operational systems

### [CAPS (ECCC)](./models/nwp_models/regional/canada/caps.md)
Experimental coupled atmosphere-ocean-sea ice prediction system at ~3 km resolution covering a large pan-Arctic domain (northern Canada, Alaska, Greenland, Iceland, Scandinavia, Baltic countries, eastern Russia). GEM atmospheric component (configuration inherited from the decommissioned HRDPS-North) two-way coupled to NEMO v3.6 ocean and CICE v6.2.0 sea ice via the GOSSIP coupler at 5-minute exchange frequency. Provides forecast guidance to Canadian Storm Prediction Centres, DND, CCG, and DFO. Distributed via the standard MSC datamart but explicitly designated as experimental. Current version 3.0.0 implemented June 18, 2025.

### [Bris (MET Norway)](./models/ensemble_models/regional/norway/bris.md)
AI ensemble at 2.5 km over the Nordic region: 16 members to 90 hours every 3 hours, and 50 members to 258 hours every 12 hours. MET Norway runs it operationally but labels it experimental. An archive of operational runs and a rerun archive are planned; neither exists yet.

### [HRDPS-West (ECCC)](./models/nwp_models/regional/canada/hrdps-west.md)
Experimental kilometric-scale (~1 km) deterministic NWP system covering Southern British Columbia. GEM v5.2.0 atmospheric model piloted by HRDPS national v7.0.0, with surface initial conditions from CaLDAS. Distributed via the MSC alpha datamart (separate from the standard operational MSC datamart). Intended to better resolve mesoscale features in BC's complex topography than the operational 2.5 km HRDPS. Current version 1.5.0 released November 6, 2024.

---

## Format and distribution changes

### RRFS ensemble members — dissemination began September 9, 2026
The five RRFS ensemble members, previously produced but not distributed, are now public.
SCN 26-48 AAD (September 9, 2026) documents them for the first time, and output appeared
on the same day: the first object under `s3://noaa-rrfs-ops-pds/rrfsens.20260909/` landed
at **13:40:14 UTC**, i.e. at the 12 UTC cycle. This supersedes the earlier finding, based
on SCN 26-48 AAC, that member output should be treated as not publicly available.

Verified layout (full object listing of `rrfsens.20260909/`, 9,760 objects):

- **Five members** `m001`–`m005`, under `rrfsens.YYYYMMDD/CC/m00#/`, for the
  **00/06/12/18 UTC synoptic cycles only**. The 00 and 06 UTC cycles of September 9 are
  absent because dissemination started mid-day; 12 and 18 UTC are both complete.
- **Two file types per member**, `prslevnomads` and `2dfldnomads` — note the `nomads`
  suffix, which does not appear in the deterministic filenames.
- **Four domains at two resolutions**: `conus` and `ak` at 3 km, `hi` and `pr` at 2.5 km.
- **f000–f060 hourly**, 61 steps, matching the REFS 60 h horizon rather than the
  deterministic 84 h.
- **`.idx` sidecars from the start** — every GRIB2 file has one. That is 488 GRIB2 + 488
  `.idx` per member per cycle, 2,440 + 2,440 per cycle across the five members.
- **No BUFR.** The AAD listed `rrfsens.…class1.bufr` and `bufrsnd.CC/bufr.*` but marked both
  lines with a literal `(??)` in the notice text, and neither is present in the bucket.
  The AAE update of October 2, 2026 removed both lines. Treat ensemble BUFR as not
  distributed.

The AAD also says it adds "13 km North America output" — but this is documentation catching
up, not a new stream. `rrfs.tCCz.{prslev,2dfld}.13km.fFFF.na.grib2` has been present on
`s3://noaa-rrfs-ops-pds` since the bucket opened, with the earliest 13 km object at
2026-08-13T21:46:10Z, and appears at 340 objects per synoptic cycle (f000–f084, two file
types, each with `.idx`) on every date checked from August 13 onward.

- **Entries:** [RRFS](./models/nwp_models/regional/usa/rrfs.md) · [REFS](./models/ensemble_models/regional/usa/refs.md)
- **Authority:** [NWS SCN 26-48 AAD](https://www.weather.gov/media/notification/pdf_2026/scn26-048_Updated_RRFS_and_REFS_Implementation_aad.pdf) (September 9, 2026); direct object listing of `s3://noaa-rrfs-ops-pds`
- **Verification note:** Originally verified on the NODD bucket only. NOMADS presence was
  **confirmed on 2026-10-19**: `rrfsens.YYYYMMDD/` was present under `/rrfs/para/` with all
  five members and 488 GRIB2 files per member at 12 UTC, matching the bucket. It moved to
  `/rrfs/prod/rrfsens.YYYYMMDD/` with the rest of the feed on November 3, 2026, unchanged.

### RRFS and REFS — SBN/NOAAPORT WMO headers published, October 2, 2026
SCN 26-48 AAE adds a section on Satellite Broadcast Network dissemination for the first
time. Only a subset of RRFS/REFS output goes over SBN/NOAAPORT because of bandwidth
limits. REFS is disseminated on all four domains under `KWDB` — `A*[A-Q]*##` (Alaska,
3 km), `Y*[A-Q]*##` (CONUS, 3 km), `H*[A-Q]*##` (Hawaii, 2.5 km) and `P*[A-Q]*##` (Puerto
Rico, 2.5 km). RRFS goes out on the North America grid only, under `KWDA` — `Y*A*##` at
3 km and `Y*H*##` at 13 km. These replace the discontinued NAM (`KWBE`), HREF (`KWBH`) and
HiresW (`KWBS`) headers listed in SCN 26-47. Per SCN 26-47, REFS SBN products are 3-hourly
f03–f48 and then 6-hourly to f60.
- **Entries:** [RRFS](./models/nwp_models/regional/usa/rrfs.md#noaaport-sbn-subset) · [REFS](./models/ensemble_models/regional/usa/refs.md#data-availability)
- **Authority:** NWS SCN 26-48 AAE (October 2, 2026); full header list at https://www.nco.ncep.noaa.gov/pmb/products/noaaport/
- **Verification note:** The SCN does not say which 3 km North America geometry the RRFS SBN
  product uses, so whether it is the 4680 × 2830 AWIPS subset grid is open. The NOMADS
  `para/noaaport/` directories were never decoded against the header list, and they stopped
  at the 06 UTC cycle of November 3, 2026, with no public production equivalent found. The
  question may not stay relevant for long: PNS 26-63 proposes retiring SBN/NOAAPort as early
  as August 31, 2027.

### ECMWF Open Data — 0.1° tier and re-packing, October 20, 2026 (06 UTC)
The summary is under *Imminent or recent changes*. These are the details that affect ingest code. All were verified against live files on 2026-10-20 and 2026-10-21.

**New 0.1° IFS tier**
- **Paths and names:** `[date]/[HH]z/ifs/0p1/[stream]/[date][HH]0000-[step]h-[stream]-[type]-[sfc|pl].grib2`. Each split file has its own `.index`. Soil fields are in `-sfc`. The wave streams have `-sfc` files only. Code that builds names from the 0.25° pattern (`...-[type].grib2`) finds no 0.1° files.
- **Timing:** exactly 2 hours behind the 0.25° data at every cycle. `oper`/`wave` land at T+9h34m (00/12 UTC) and T+8h27m (06/18 UTC). `enfo` runs from T+9h40m to T+10h02m. `waef` is last, finishing at about T+10h05m.
- **Volume:** about **5.8 TB/day** for the 0.1° tier, against about 2.1 TB/day for the whole 0.25° tree. The 0.1° `enfo` stream alone is about 5.3 TB/day, and `oper` about 124 GB/day.
- **Mirror lag:** the 0.1° ensembles can take hours to finish copying to GCS and Azure. On 2026-10-21, GCS twice had none of a run's 49 `waef` files after the portal and AWS were complete. For the latest run, check the expected file count before reading from a mirror.
- **Not included:** no tropical cyclone BUFR, and no AIFS.

**Precision reduced across the 0.25° IFS tier and all AIFS streams**
- Bits per value dropped on most fields, and the 0.1° tier uses the same values. On the `oper` +24 h file, 2026-10-20 00z vs 2026-10-21 00z:
  - `2t`: 12 → 9 bits (quantisation step 0.03 → 0.25 K)
  - `tp`: 16 → 12 bits (IFS 0.008 → 0.12 mm)
  - `t` 500 hPa: 12 → 9 bits
  - Wave `swh` and `mwp`: 16 → 10 bits (`swh` step about 0.02 mm → 1.6 cm)
  - Unchanged: `msl` and `z` 500 hPa
- The same reductions apply to AIFS. Step files shrank by about a third in the atmospheric streams and about a half in the wave streams. **Every 0.25° and AIFS archive splits at this run**, so anything differencing small quantities across the date mixes two quantisation regimes. ECMWF's 0.1° page mentions the 0.25° "bits-per-value reduction" as if it were already in place, but gives no date for it.

**IFS parameters added**
- `cp`, `lcc`, `mcc`, `hcc`, `tclw`, `tciw` and `tcrw` were added to `oper` and `enfo` in both tiers. `oper` now has 194 messages at step 0 (was 187) and 191 at other steps (was 184). `enfo` has 177 records per member (was 170). The wave and AIFS inventories are unchanged.

**AIFS released per step**
- Until the 2026-10-20 00z run, the whole AIFS run reached AWS within minutes. AIFS Single arrived at about T+5h23m–5h40m and AIFS ENS at about T+5h48m–6h05m.
- From 06z, steps arrive about 1.8 minutes apart for Single and one minute apart for ENS:
  - AIFS Single: T+5h45m to **T+7h34m**
  - AIFS ENS: T+6h40m to **T+8h01m**, including the `-ep` files
- The last files now arrive alongside the IFS 0.25° files. At 06/18 UTC, AIFS Single now finishes about an hour *after* IFS `oper`. Pollers that treat the first file as a complete run will find it incomplete for up to two hours.
- **TBD:** on the 20 Oct 00z run the portal's `Last-Modified` stamps were already staggered per step while AWS held every file within minutes. The portal may always have released on this schedule, and only mirror arrival changed.

- **Entries:** as in the summary item above
- **Authority:** ECMWF Confluence, [what's new at 0.1°](https://confluence.ecmwf.int/spaces/DAC/pages/738041087/ECMWF+open+data+what+s+new+at+0.1%C2%B0). The re-packing, the added parameters and the AIFS release change are documented only by direct inspection of the files.

### RRFS and REFS — parallel feed becomes production, November 3, 2026
The model output did not change at implementation. File names, the per-cycle file sets, record inventories and GRIB2 encoding are identical before and after. **The distribution changed in four ways**, all verified on 2026-11-03:

- **NOMADS `para/` is gone, about ten hours before the cutover.**
  - `/pub/data/nccf/com/rrfs/para/` and `/refs/para/` no longer exist.
  - `/rrfs/prod/` was created at 01:49 UTC and `/refs/prod/` at 02:05 UTC on November 3. Both already held the November 2 dates, so the parallel tree was moved rather than restarted.
  - Code still polling `para/` lost the 00 and 06 UTC cycles of November 3, not just the post-implementation ones.
  - Retention is unchanged at two days.
- **The versioned paths are public.** `/rrfs/v1.0/` and `/refs/v1.0/` mirror `prod/` exactly, with identical listings and timestamps. Either works; `prod/` is the stable name across future version changes.
- **The NODD bucket paused during the switch and has backfilled.** `s3://noaa-rrfs-ops-pds` stopped ingesting RRFS deterministic, member and fire-weather output partway through the 19 UTC cycle of November 2 (about 20:20 UTC). It resumed at 15:28 UTC on November 3, when it backfilled every missing cycle. The object counts are now complete.
  - REFS kept flowing through the 00 and 06 UTC cycles.
  - The REFS 12 UTC cycle arrived about three hours later than the day before (first object 17:07 UTC, against 14:04 UTC). On NOMADS the same cycle was only about 16 minutes later.
  - For anything time-critical on cutover day, NOMADS was the reliable channel.
- **The NOAAPORT parallel directories have stopped.** `/pub/data/nccf/com/para/noaaport/{rrfs,refs}/` carry nothing after the 06 UTC cycle of November 3, and no public production equivalent has been found: `/rrfs/prod/noaaport/` returns 403. Separately, PNS 26-63 is soliciting comments on retiring SBN/NOAAPort itself as early as August 31, 2027.

One channel difference **predates the cutover but was not recorded until now**. Every NOMADS synoptic cycle carries a `bufrsnd.tCCz/` directory with **1,875 per-station BUFR files**. That is the exploded sounding layout the AWS prototype had and that the RRFS entry described as on neither channel. It is present on November 2, so it is not a cutover change; with two-day retention its start date cannot be recovered. The NODD bucket still carries only the tarball and `class1.bufr`.

- **Entries:** [RRFS](./models/nwp_models/regional/usa/rrfs.md#data-availability) · [REFS](./models/ensemble_models/regional/usa/refs.md#data-availability)
- **Authority:** Direct verification of NOMADS and `s3://noaa-rrfs-ops-pds` on 2026-11-03; [NWS PNS 26-63 AAA](https://www.weather.gov/media/notification/pdf_2026/pns26-63_Updated_NOAAPort_retire_feedback_aaa.pdf) (September 18, 2026)
- **Verification note:** Unchanged across the cutover, comparing the 12 UTC cycles of November 2 and November 3:
  - the deterministic file list (identical);
  - the `.idx` inventories of `prslev`, `2dfld`, `2dfld … subh`, `2dfld_awipsubset`, fire-weather `2dfld`, both member families and eight REFS `ensprod` products;
  - the GRIB2 identification keys of deterministic, member and REFS files.

  The S3 pause was established from object `LastModified` times. The rewritten cycles carry the backfill timestamps, so `LastModified` on that bucket cannot be used to date when those cycles actually ran.

### NBM COG stream — six-day gap at the v5.1 cutover, resumed November 9, 2026
The Cloud-Optimized GeoTIFF NBM feed on AWS, `s3://noaa-nbm-pds/`, stopped when NBM v5.1 was implemented and came back under a new `blendv5.1/` prefix:
- **Gap:** `blendv5.0/` ends with the **11 UTC cycle of November 3**, and `blendv5.1/` starts with the **12 UTC cycle of November 9** on all seven domains. The cycles in between were not backfilled.
- **Path change:** scripts that still point at `blendv5.0/` get no new data. Expect another new prefix at v5.2.
- **Not affected:** the GRIB2 bucket `s3://noaa-nbm-grib2-pds/` and NOMADS, which can fill the gap.
- **Entry:** [NBM](./models/nwp_models/regional/usa/nbm.md#data-availability)
- **Authority:** Direct listing of `s3://noaa-nbm-pds/`; no notice mentions the COG stream.
- **Verification note:** Stop checked on 2026-11-03; restart, start cycles and gap checked on 2026-12-28.

### GeoSphere Austria — v1 (2.5 km) to v2 (1 km) endpoint migration, November 4, 2026
Anyone still pulling `nwp-v1-1h-2500m` or `ensemble-v1-1h-2500m` must move to `nwp-v2-1h-1km` and `ensemble-v2-1h-1km`. This is not a drop-in path change. Per GeoSphere's migration help document and the files themselves:
- **Short names changed** to GRIB/ECMWF style, for example `2t`, `10u`, `tp`, `msl` (deterministic) and `2t_p50` (ensemble), instead of `t2m`, `u10m`, `rr_acc` and `t2m_p50`. Some **units** changed too, so read them from the metadata.
- **Precipitation, sunshine and radiation are de-accumulated only.** The accumulated fields are gone.
- **Raw files are ordered north-to-south** instead of south-to-north.
- **Fields are float32 with gzip compression** instead of scaled 16-bit integers. A deterministic or member file is now about 9.2 GB per run, and a statistics file about 7.2 GB.
- **New grid and pressure levels:** the grid is 1300 × 945 at 0.0135° × 0.009° (it was 594 × 492 at 0.028° × 0.018°). Pressure-level output covers **11 levels, 1000–300 hPa**, against 23 levels to 100 hPa before.
- **Ensemble files:** each run now has `ensemble_stats_<run>.nc` (P10/P50/P90) plus `ensemble_mem00`–`ensemble_mem16`. `mem00` is byte-identical to the deterministic file for the same run. The Dataset API serves only the statistics.
- **Code lists** for `pt` (precipitation type) and `sy` (weather symbol) are documented only in the help PDF and the NetCDF attributes.
- **Quirk:** the `spatial_resolution` global attribute still reads `0.028` in the 1 km files. Use the coordinate arrays instead.
- **Entries:** [C-LAEF AlpeAdria deterministic](./models/nwp_models/regional/austria/c-laef-alpeadria-deterministic.md) · [C-LAEF AlpeAdria](./models/ensemble_models/regional/austria/c-laef-alpeadria.md)
- **Authority:** GeoSphere Austria, [migration help document (German)](https://public.hub.geosphere.at/public/resources/misc/Hilfestellung_DE.pdf); file contents verified on 2026-10-03 and re-checked on 2026-11-04

### DWD ICON family — move to the `/weather/nwp/v1/` URL scheme (legacy trees ended after November 30, 2026)
DWD moved its ICON Open Data onto the URL scheme it introduced in April 2025 for ICON-ART, ICON-D2-RUC and AICON. The v1 trees for ICON, ICON-EU, ICON-D2 and the three ensembles ran in parallel with the old ones from late August 2026 (ICON-EU's v1 directory was created August 21, ICON-D2-EPS's August 24). The old trees were discontinued after November 30, 2026 and were gone when checked on 2026-12-13, so the v1 trees are now the only ones.

| Product | Former legacy tree (ended after Nov 30, 2026) | v1 tree |
|---|---|---|
| ICON Global | `/weather/nwp/icon/grib/` | `/weather/nwp/v1/m/icon/` |
| ICON-EU | `/weather/nwp/icon-eu/grib/` | `/weather/nwp/v1/m/icon-eu/` |
| ICON-D2 | `/weather/nwp/icon-d2/grib/` | `/weather/nwp/v1/m/icon-d2/` |
| ICON-EPS | `/weather/nwp/icon-eps/grib/` | `/weather/nwp/v1/m/icon-eps/` |
| ICON-EU-EPS | `/weather/nwp/icon-eu-eps/grib/` | `/weather/nwp/v1/m/icon-eu-eps/` |
| ICON-D2-EPS | `/weather/nwp/icon-d2-eps/grib/` | `/weather/nwp/v1/m/icon-d2-eps/` |
| ICON-D2-RUC, ICON-D2-RUC-EPS, ICON-ART, ICON-ART-EPS, ICON-ART-EU, ICON-ART-EU-EPS | — (v1 only since launch) | `/weather/nwp/v1/m/<model>/` |

**Path pattern:** `/weather/nwp/v1/m/<model>/p/<PARAM>/[lvt1/<levelType>/lv1/<level>/]r/<YYYY-MM-DDTHH%3A00>/[e/<member>/]s/PT<hhh>H<mm>M.grib2`. Here `<levelType>` is the GRIB2 `typeOfFirstFixedSurface` (100 = pressure in Pa, 106 = soil depth in m, 150 = model level), the run and step are ISO 8601 tokens with the colon percent-encoded, and `e/` appears only for ensembles. The ICON-ART backscatter fields add a `wvl1/<nm>/` wavelength segment. Example: `https://opendata.dwd.de/weather/nwp/v1/m/icon-eu/p/T_2M/r/2026-10-18T12%3A00/s/PT024H00M.grib2`.

What changed for users:
- **Native grid only.** The ICON-EU 0.0625° and ICON-D2 0.02° regular lat–lon products, and the `RLAT`/`RLON` fields that came with them, were not carried over. ICON-EU is published on its native mesh for the first time (v1 directory created August 21, 2026). Cell coordinates come from the new `CLAT`/`CLON`/`ELAT`/`ELON` fields or from MPI-M's grid list, and DWD points to a cdo-based regridding guide at https://gitlab.opencode.de/dwd/open-data/regrid-native-icon-grid (exact for the old ICON-D2 grid, approximate for ICON-EU — see the November 30 item above).
- **One message per file, no bzip2.** Files are plain CCSDS-packed GRIB2 (CCSDS packing has applied to all ICON output since June 16, 2026). Each ensemble member and each 15-minute step has its own file. The legacy ICON-D2 and ICON-D2-EPS trees had packed four quarter-hour steps into each hourly file.
- **Parameter set changes.** ICON Global gains `DEN` (density of moist air, model levels) and `SMI` (soil moisture index, analysis only). ICON-EU gains `MH` (mixed-layer depth) on the native mesh. ICON-D2 gained `FRZ_RAIN` (accumulated freezing rain) on September 9, 2026, which DWD's newsletter does not mention. `VIS` is not carried into the v1 trees of ICON-EU, ICON-D2 or ICON-D2-EPS.
- **Ensembles are reshaped.** ICON-EPS and ICON-EU-EPS now carry `HHL` on the lowest levels only, so the full-column `HHL` files ended with the legacy trees.
- **Volume and latency.** Per-member splitting multiplies file counts: ICON-EPS goes from about 1,000 files per run in the legacy tree to 66,520 per 00/12 UTC run in v1. ICON Global is about 1.4 TB/day in v1. ICON-D2-EPS completes about 28 minutes earlier in v1 than in the legacy tree.

- **Entries:** [ICON Global](./models/nwp_models/global/germany/icon-global.md) · [ICON-EU](./models/nwp_models/regional/germany/icon-eu.md) · [ICON-D2](./models/nwp_models/regional/germany/icon-d2.md) · [ICON-D2-RUC](./models/nwp_models/regional/germany/icon-d2-ruc.md) · [ICON-EPS](./models/ensemble_models/global/germany/icon-eps.md) · [ICON-EU-EPS](./models/ensemble_models/regional/germany/icon-eu-eps.md) · [ICON-D2-EPS](./models/ensemble_models/regional/germany/icon-d2-eps.md) · [ICON-D2-RUC-EPS](./models/ensemble_models/regional/germany/icon-d2-ruc-eps.md) · [ICON-ART](./models/air_quality_models/global/germany/icon-art.md) · [ICON-ART-EPS](./models/air_quality_models/global/germany/icon-art-eps.md) · [ICON-ART-EU](./models/air_quality_models/regional/germany/icon-art-eu.md) · [ICON-ART-EU-EPS](./models/air_quality_models/regional/germany/icon-art-eu-eps.md)
- **Authority:** DWD Open Data newsletter, [2 September 2026](https://www.dwd.de/DE/leistungen/opendata/neuigkeiten/opendata_september2026_1.html); ICON-ART launch newsletter, [8 April 2025](https://www.dwd.de/DE/leistungen/opendata/neuigkeiten/opendata_april2025_1.html)
- **Verification note — the "unchanged" claim does not hold.** The September newsletter says parameter sets, forecast ranges and time resolution are unchanged apart from `VIS`, `DEN` and `SMI`. A full census of both trees on 2026-10-18 shows the v1 output is **denser** in several places, and that none of these changes are announced:
  - **ICON Global:** `VMAX_10M` is hourly to +180 h in v1, against 112 steps in the legacy tree.
  - **ICON-EU:** in the main cycles, `U_10M`, `V_10M`, `VMAX_10M`, `ASWDIR_S` and `ASWDIFD_S` are hourly to +120 h (121 steps, against 93). In the intermediate cycles, most fields are hourly to +51 h (52 steps, against 34, which had stopped at +48 h).
  - **ICON-EPS:** the 00/12 UTC cycles have 111 steps, hourly to +75 h (against 70), and `VMAX_10M` is hourly throughout.
  - **ICON-EU-EPS:** the 00/12 UTC cycles have 91 steps (against 65).
  - **Less output:** the only reduction found was in `HHL` in the ensembles, which now has fewer levels.

  ICON-D2's step count is unchanged, but its 15-minute fields are now addressable as separate files. Each entry has a field-by-field table. MPI-M's grid list (`dwd_grids.xml`) could not be reached over HTTPS at the time; it was read over plain HTTP on 2026-12-13, which confirmed the grid files the entries had inferred: `icon_grid_0039_R02B07_G.nc` (ICON-EPS, ICON-ART), `icon_grid_0061_R02B08_N02.nc` (ICON-ART-EU), `icon_grid_0062_R03B08_N02.nc` (ICON-EU) and `icon_grid_0063_R02B08_N02.nc` (ICON-EU-EPS).

### DWD — `VIS` withdrawn and `/weather/lib/cdo/` deleted after November 30, 2026
**Visibility (`VIS`) was removed from all DWD ICON open data** after November 30, 2026, following an assessment by DWD's aviation weather service that the field is unsuitable for visual-flight-rules visibility forecasting. For ICON-EU, ICON-D2 and ICON-D2-EPS it was simply not carried into the v1 trees, so it ended when the legacy trees shut down. For **ICON-ART-EU, ICON-D2-RUC and ICON-D2-RUC-EPS**, which were already on v1, the `/v1/m/<model>/p/VIS/` directories were removed (none left when checked on 2026-12-13; parameter counts now 131, 113 and 98). ICON Global, the global ensembles and the other ART feeds never carried `VIS`.

At the same time DWD deleted **`https://opendata.dwd.de/weather/lib/cdo/`** (HTTP 404 on 2026-12-13), which had held a few ICON grid description files (e.g. `icon_grid_0026_R03B07_G`) and prebuilt CDO remapping weights (`ICON_GLOBAL2WORLD_*_EASY`, `ICON_GLOBAL2EUAU_*_EASY`). Grid files are now available only from MPI-M (http://icon-downloads.mpimet.mpg.de/dwd_grids.xml). Its only grid files had been for grids #26, #36 and #37 — nothing for the grids now in use by ICON-EPS, ICON-ART, ICON-EU, ICON-EU-EPS or ICON-ART-EU (#39, #61, #62, #63).
- **Entries:** [ICON-EU](./models/nwp_models/regional/germany/icon-eu.md) · [ICON-D2](./models/nwp_models/regional/germany/icon-d2.md) · [ICON-D2-EPS](./models/ensemble_models/regional/germany/icon-d2-eps.md) · [ICON-D2-RUC](./models/nwp_models/regional/germany/icon-d2-ruc.md) · [ICON-D2-RUC-EPS](./models/ensemble_models/regional/germany/icon-d2-ruc-eps.md) · [ICON-ART-EU](./models/air_quality_models/regional/germany/icon-art-eu.md) (VIS); [ICON Global](./models/nwp_models/global/germany/icon-global.md) · [ICON-EPS](./models/ensemble_models/global/germany/icon-eps.md) · [ICON-ART](./models/air_quality_models/global/germany/icon-art.md) (lib/cdo)
- **Authority:** DWD Open Data newsletter, [2 September 2026](https://www.dwd.de/DE/leistungen/opendata/neuigkeiten/opendata_september2026_1.html), which lists the six affected `VIS` paths explicitly; reminders on [3 November](https://www.dwd.de/DE/leistungen/opendata/neuigkeiten/opendata_november2026_1.html) and [25 November 2026](https://www.dwd.de/DE/leistungen/opendata/neuigkeiten/opendata_november2026_4.html)

### GloFAS on the CEMS Early Warning Data Store — v5.0 forms and datasets, December 10, 2026
The GloFAS datasets switched to v5.0 on December 10. **API requests written for the old forms no longer work.** An old-style forecast request is accepted, then fails with `MultiAdaptorNoDataError`.
- **All GloFAS datasets:**
  - `system_version` is now `version_5_0` (operational) or `version_4_0` (legacy). `operational`, `version_2_x` and `version_3_1` are gone.
  - Discharge is renamed `average_river_discharge_in_the_last_24_hours`.
  - A required `timespan` key must match the variable: `time_mean` for discharge and runoff, `instantaneous` for soil wetness and snow.
  - The format value is now `grib`, not `grib2`.
  - The catalogue bounding boxes are corrected to −180/180, −60/90.
- **GRIB re-encoded, back-archive included:**
  - class `ce` → **`gf`**;
  - discharge `dis24` (240024) → **`avg_dis` (235270)**;
  - streams `wfas` → **`enfo`** (medium range), **`eefo`** (sub-seasonal, new) and `wfse` → **`mmsf`** (seasonal).

  Version marker: `generatingProcessIdentifier` 41 (v4.0) / 42 (v5.0).
- **`cems-glofas-forecast` is now 15 days, not 30.** The 30-day spliced product was withdrawn for both versions — see *Recent retirements*. The dataset also gained:
  - a required `forcing` key (`ecmwf_ifs` / `ecmwf_aifs`);
  - an `aifs_single_forecast` product type (v5.0 only), which makes the AIFS-forced run downloadable for the first time;
  - static fields, including a new local drain direction. These come as NetCDF-4 whatever format is requested.

  Its archive now starts 2023-07-26 (v4.0), not 2019-11-05.
- **New dataset `cems-glofas-subseasonal`:** 46 days, 51 members, daily at 00 UTC, v5.0 only, archive from 2026-12-09, DOI 10.24381/ec3214ea. It carries on the same run as the medium-range ensemble past day 15.
- **`cems-glofas-seasonal`:**
  - The seasonal reforecast is merged in, so the archive now starts in 1981. A December 10 notice says much of the v5.0 back-series (most starts from 1981 to 2005, some later) and some v4.0 non-discharge variables are still being archived.
  - One variable per request.
- **`cems-glofas-reforecast`:** reference date plus hindcast date, with v4.0 reference dates from August 29, 2025 to December 5, 2026 still being migrated.
- **`cems-glofas-seasonal-reforecast` is deprecated.** Requests are refused, and the record is kept, hidden, for traceability.

`efas-seasonal` is unaffected — its form was unchanged on December 10.
- **Entries:** [GloFAS Forecast](./models/hydrological_models/global/eu/cems-glofas-forecast.md) · [GloFAS Sub-seasonal](./models/hydrological_models/global/eu/cems-glofas-subseasonal.md) · [GloFAS Seasonal](./models/hydrological_models/global/eu/cems-glofas-seasonal.md)
- **Authority:** EWDS catalogue records, request forms, constraints and dataset messages, checked December 10, 2026; earlier EWDS notices of November 26, 2026

### NOMADS — moving to the cloud at a new address, from January 2027
NCEP is moving NOMADS to cloud infrastructure and a new address, from `nomads.ncep.noaa.gov` to **`nomads.hpc.noaa.gov`**, starting in January 2027. No exact date is set. Both sites will run in parallel for a period whose length hasn't been announced. **Nothing needs to change yet, but every script and bookmark using the old address will eventually have to move.**
- **Still to come:** a Service Change Notice will give the launch date, GRIB Filter variable additions, updated rate limits and other technical details.
- **Not stated:** whether directory paths and retention stay the same, and when the old address shuts down.
- **Entries:** all entries that list NOMADS as a source. Their links stay on the old address until the new site is live and its paths are checked.
- **Authority:** [NWS PNS 26-81](https://www.weather.gov/media/notification/pdf_2026/pns26-81_NOMADS_to_Cloud.pdf) (December 22, 2026)
- **Verification note:** On 2026-12-26, https://nomads.hpc.noaa.gov/ showed only a placeholder page saying NOMADS will soon be available there.

### HRRR and HRRRDAS `nwges/` files on NOMADS — 08 UTC replaced by 17 UTC, January 26, 2027 (12 UTC)
On or about January 26, 2027, NOMADS starts carrying the 1-hour HRRR surface file and the 36 HRRRDAS member files from the **17 UTC** cycle, and stops carrying the **08 UTC** set. The available cycles go from 02/08/14/20 UTC to **02/14/17/20 UTC**, each kept for about 12 hours. Paths and file names are unchanged, and the regular HRRR forecast output is not affected.
- **Entry:** [HRRR](./models/nwp_models/regional/usa/hrrr.md#distribution-channels)
- **Authority:** [NWS SCN 26-113 AAA](https://www.weather.gov/media/notification/pdf_2026/scn26-113_UPDATED_HRRR_HRRRDAS_NOMADS_Prod_Changes_aaa.pdf) (December 21, 2026; corrected the effective date). Proposed in PNS 26-70 (September 30, 2026).
- **Verification note:** On 2026-12-21, AWS carried the same four cycles as NOMADS, as did GCS and Azure for the surface files. The notice doesn't mention the cloud mirrors, so whether they will switch too is TBD.

### KNMI HARMONIE-AROME — GRIB1 to GRIB2 at the Cy46 cutover, March 16, 2027
Every KNMI HARMONIE dataset currently ships GRIB **edition 1** with KNMI local
`table2Version` 253, meaning parameters resolve as `unknown` under stock ecCodes and
require KNMI's published code table. Cy46 output is GRIB **edition 2** (master tables v35)
and decodes with stock ecCodes tables, removing the local-table dependency entirely.
First verified against the `harmonie_arome_cy46_p1` test stream on 2026-08-15. **Re-verified
on 2026-11-04 for P1, P3 and P5**, comparing the 16 UTC run of 4 November from both cycles:

- **Packaging is unchanged.** Each package is one uncompressed tar per hourly run, holding
  61 files from +00 h to +60 h. Tars are named `HARM46_V1_P{1,3,5}_YYYYMMDDHH.tar`. The
  files inside are `HA46_N20_…` (P1), `HA46_N55_…` (P3) and `HA46_N55ML_…` (P5), replacing
  the `HA43_` prefix. Tar sizes are about the same for P3 and P5. P1 is about 11% smaller.
- **Grids, horizon and cadence are unchanged in all three packages.** No regridding work
  is needed downstream.
  - P1: 390 × 390 `regular_ll`, 49.0–56.002°N / 0.0–11.281°E, 0.029° × 0.018°.
  - P3 and P5: 676 × 564 `rotated_ll` at 0.05°, with the same rotated pole (35°S, 8°W).
    Cy46 writes the longitudes as 0–360 (first point 346.5°, pole 352°) where Cy43 used
    −180–180. They describe the same grid.
  - The Cy46 P1 *dataset metadata* on the Data Platform has the south and east bounds
    swapped (south 11.281, east 49). The files themselves are correct.
- **P1 loses exactly three fields**: the ISBA nature-tile soil temperatures (GRIB1
  `indicatorOfParameter` 11 at levels 800/801/802, i.e. 0 cm / −7 cm / −50 cm). 49
  messages per step becomes 46. P3 keeps 76 messages per step (corrected 2026-12-14 from 71; six pressure levels including 1000 hPa) and P5 keeps 363.
- **P5 is unchanged in structure.** It still carries `t`, `u`, `v` and `q` on hybrid levels
  1–90, plus surface pressure, geopotential and temperature. The 182 hybrid-level
  coefficients are identical to Cy43's.
- **Relative humidity and cloud cover change from fractions to percent.** Cy43 stores 2 m
  RH, pressure-level RH and total, low, medium and high cloud cover as fractions (0–1),
  even though KNMI's Cy43 code table lists them as %. Cy46 stores them as 0–100 %. **This
  is a 100× change that KNMI has not documented**, and it applies to P1 and P3.
- **Column-integrated graupel changes meaning.** In Cy43 it is an instantaneous value
  (`timeRangeIndicator` 0). In Cy46 it is the maximum over the past hour (PDT 8,
  `typeOfStatisticalProcessing` 2, `max_tcolg`).
- **Snow depth drops its fill value.** Cy43 writes 9999 over large parts of the domain.
  Cy46 writes real values, with 0 where there is no snow.
- **Cloud base handling differs.** Cy43 values top out around 13 km. Cy46 runs from 0 to
  exactly 20,000 m, which looks like a new "no cloud" value. Unconfirmed; check before
  relying on it.
- **Forecast time is encoded in minutes**, not hours (`indicatorOfUnitOfTimeRange` 0), and
  filenames carry a five-digit `HHHMM` step field. KNMI's documentation mentions 15-minute
  output for a few parameters, but **no package has sub-hourly steps yet**: all 61 files
  per run are hourly.
- **The other accumulations and maxima keep their meaning** but are now explicit: PDT 8
  with `typeOfStatisticalProcessing` 1 for from-run-start accumulations (precipitation,
  radiation, fluxes) and 2 for past-hour maxima (10 m gusts). Gusts were already
  past-hour maxima in Cy43 (`timeRangeIndicator` 2).
- **Standard short names now resolve**, such as `2t`, `10u`, `tp` and `tcc`. The one
  exception is instantaneous surface graupel (0/1/75, PDT 0), which still decodes as
  `unknown`.
- **`generatingProcessIdentifier` is now 46** in Cy46 files, against 43 in Cy43. On
  2026-08-15 the P1 test stream still carried 43, so KNMI has changed it since. Branching
  on GRIB edition or filename prefix also works.
- **The April 2026 static test samples do not match the live stream.** The samples added
  `min_visp` and downward long-wave `strd` and omitted the 10 m gust components; the live
  stream drops the two additions, restores the gusts, and swaps ceiling → cloud base and
  minimum-visibility → instantaneous visibility. Anyone who coded against the April ZIPs
  should re-check against the stream.
- **Instantaneous precipitation units are ambiguous.** GRIB2 codes 0/1/65, 0/1/66 and
  0/1/75 decode as rates (`rprate`, `sprate`, kg m⁻² s⁻¹), while KNMI's parameter table
  documents them as kg m⁻². Unresolved; raised as a question to KNMI.
- **Access is unchanged** — Open Data API plus MQTT notification, CC BY 4.0, API key
  required. Note the anonymous key rotates annually (the previous one expired 1 July 2026);
  entries should link the Developer Portal rather than embed a key value.
- **L20 is the exception to the GRIB2 move** (checked 2026-12-14 against the
  `harmonie_arome_cy46_l20` test stream). Each step is split into a GRIB2 file (`_G2_`,
  10 fields) and a GRIB1 file (`_GB_`, the u/v momentum fluxes), and the Cy43 sea/lake
  flux levels 760 and 770 are dropped. See the [L20 entry](./models/nwp_models/regional/netherlands/harmonie-knmi-l20.md).

### DMI HARMONIE (DINI and IG) — new GRIB2 grid template, packing and grids at cycle 46, expected Q2 2027
DMI expects the format of its HARMONIE SF, PL and ML files to change in Q2 2027, with no exact date. Its guide lists grid definition template **3.33** instead of 3.30, **CCSDS** instead of simple packing, and a larger IG area, with `grib_set` commands to convert the first two back. DMI's sample files show more that the guide does not mention:
- **IG gets a new projection** as well as a larger grid (1339 × 1589 → 1717 × 1909, centred on 70°N / 40°W instead of 72°N / 36°W). Cropping does not bring back the old grid points.
- **DINI grows slightly** (1906 × 1606 → 1909 × 1609).
- **Many surface fields change level type**, so filters on `typeOfLevel` will miss them.
- **Entry:** [HARMONIE DINI and IG (DMI)](./models/nwp_models/regional/denmark/harmonie-dmi.md#recent-version-history)
- **Authority:** DMI, [Converting HARMONIE DINI and IG model files](https://www.dmi.dk/friedata/dokumentation/guides/converting-harmonie-dini-and-ig-model-files) and [Documentation for DMI Open data](https://www.dmi.dk/friedata/dokumentation-paa-engelsk) (both undated, read 2026-12-26); [sample files](https://download.dmi.dk/public/opendata/cycle46/)
- **Verification note:** Sample headers (run of 20 November 2026 06 UTC) compared with live files on 2026-12-26. The surface samples hold about half the current fields and may be incomplete, so the final field list is TBD.

### IFS Cycle 50r2 — postponed to Q2 2027
ECMWF's migration page now gives **Q2 2027** for Cycle 50r2, which it describes as the move to "full GRIB2 data only". It previously said Q4 2026. The cycle completes ECMWF's migration to GRIB2-native **parameter encoding**. All Open Data files are already GRIB edition 2 with CCSDS packing. The change concerns the six IFS `oper` parameters still described with ECMWF local tables: `tp`, `sf`, `sd`, `tcc`, `ro` and `asn`. **`tp` is among them**, so filters keyed on local-table numbers will break, while `shortName` matching should survive. It affects the 0.25° and 0.1° tiers equally. The IFS wave streams and all AIFS streams already use WMO-standard encoding and are unaffected.
- **Entries:** [IFS](./models/nwp_models/global/eu/ifs.md#upcoming-changes) · [IFS ENS](./models/ensemble_models/global/eu/ifs-ens.md)
- **Authority:** ECMWF [Migration to GRIB edition 2](https://confluence.ecmwf.int/spaces/MTG2US/pages/327661652/Migration+to+GRIB+edition+2+Information+page) page (Q2 2027 date read 2026-11-28). The page does not list the six parameters by name; that list comes from inspection of the files.

---

## How to read this page

**Imminent or recent changes** are events that have happened in the last three months or are still to come. These need the most active attention from catalog users.

**Recent retirements** are systems that have been retired in the last three months. Their catalogue entries are removed at retirement, so these items are the record of what went, when, and what replaced it.

**Scheduled retirements** are events with authoritative NWS/ECMWF/ECCC notifications confirming the change. These are locked in pending operational implementation.

**Expected future retirements** are events that are publicly signaled by operators (through roadmap documents, press releases, or downstream product announcements) but have not yet received formal retirement notifications. These are directionally certain but lack specific dates.

**Experimental and pre-operational systems** exist today but are not the operational primary system for their role. They may become operational, be superseded, or remain experimental indefinitely.

**Format and distribution changes** are events that don't change the underlying model but do change how users consume it. The same three-month window applies to past changes here.

---

## Contributing

If you notice a missing status change — a new SCN, a retirement notification, an operational implementation date — please add it to the appropriate section above with a link to the authoritative source. For UFS-related changes, please also update [UFS.md](./UFS.md) so the two files stay synchronized.
