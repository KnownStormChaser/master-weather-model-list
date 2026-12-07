# Tropical Cyclone Models

This folder has two jobs. It holds the **tropical-cyclone-specific model entries**: storm-following systems built only to forecast hurricanes and typhoons, such as [HAFS](./hafs.md). It is also the catalog's reference for **forecast track and cone products**, meaning the files that give a storm's forecast path, intensity and wind radii instead of a gridded field.

Track products don't fit the one-entry-per-system template. One a-deck file can carry 140+ models, and a single global model can publish its tracks through three channels. So this README covers them in one place, split by kind:

1. **Multi-model track files**: many models' tracks for one storm in one file
2. **Single-centre model tracks**: one centre's model or ensemble, published by that centre
3. **Official forecasts and cones**: forecaster-issued tracks, cones and warnings

Section 3 is the one deliberate exception to the catalog's "model data" scope. Official cones are made by forecasters, not models. They are listed because they are the reference that every model track gets compared against, and the standard thing to draw on a forecast map.

Everything here is **forecast** data. Best tracks, b-decks, IBTrACS and other historical/observed track archives are out of scope, except where a forecast product happens to include the observed track for comparison.

---

## Entries in this folder

| Model | Operator | Status | Coverage |
|---|---|---|---|
| [HAFS](./hafs.md) | NOAA / NCEP | Primary operational hurricane model (v2.2, October 2026); HFSA + HFSB | Global (HFSA) / NHC basins (HFSB) |
| [HWRF](./hwrf.md) | NOAA / NCEP | Legacy, frozen at its last pre-HAFS configuration, still run for active storms | Global |
| [HMON](./hmon.md) | NOAA / NCEP | Legacy, frozen at its last pre-HAFS configuration, still run for active storms | NHC basins |

All three appear in the 2026 public a-decks under their ATCF IDs (`HFSA`/`HFSB`, `HWRF`, `HMON`, plus interpolated variants). Forecasts run from mid-June to late October 2026 in the Atlantic files checked, which matches the HWRF and HMON entries' "legacy but still running" status.

---

## What the track section includes

- **ATCF a-deck files** that bundle many models' forecasts for each storm
- **Model-native tracker output** published by the centre that runs the model (BUFR, CSV, NetCDF, text bulletins)
- **AI model tracks**, alongside physics-based ones, in line with the rest of the catalog
- **Official forecast tracks and cones** from warning centres (section 3)
- Both deterministic and ensemble tracks, including genesis tracks (storms the model forecasts before they exist)

## What it does NOT include

- **Historical / best-track archives**: b-decks, IBTrACS, HURDAT2
- **Rendered images**: cone PNGs, spaghetti-plot websites and viewer-only products with no downloadable data (Tropical Tidbits, Windy and similar are front ends to sources listed here, not sources themselves)
- **Commercial APIs** that repackage official NHC/JTWC forecasts for business use (OpenWeather Storm Tracker, Xweather and similar)
- **Gridded model output with no tracker run on it**: storms are present in the fields, but extracting tracks is left to the user (see *What's intentionally missing*)

---

## Quick reference: all sources

| Source | Section | Operator | Models / content | Format | Access | Licence |
|---|---|---|---|---|---|---|
| NHC `aid_public` a-decks | 1 | NOAA / NHC | ~90 IDs: official forecast, GFS/GEFS, GEM/GEPS mean, NAVGEM, HAFS, HWRF, HMON, COAMPS-TC, Google DeepMind, consensus, statistical | ATCF a-deck text (gzip) | Open (no account) | Public domain |
| UCAR/RAL `adecks_open` | 1 | NSF NCAR / RAL | Everything in NHC's files plus GEPS members, Navy ensemble, CHIP, UKM; all basins | ATCF a-deck text | Open (no account) | UCAR data terms (CC BY 4.0 default); NOAA content public domain |
| ECMWF open data, `tf` files | 2 | ECMWF | IFS HRES, IFS ENS, AIFS Single, AIFS ENS | BUFR | Open (no account) | CC BY 4.0 + ECMWF Terms of Use |
| NCEP `ens_tracker` (NOMADS) | 2 | NOAA / NCEP | GFS, GEFS, AIGFS, AIGEFS (31 members), HGEFS mean, plus NCEP-tracked GEM/GEPS and Navy ensemble; genesis tracks and probabilities | ATCF-style text, CXML | Open (no account); 2-day rolling | Public domain |
| ECCC GDPS / GEPS / RDPS storm tracks | 2 | ECCC | GDPS and RDPS (deterministic), GEPS (21 members): tropical and extratropical tracks | GeoJSON | Open (no account); ~30-day archive | ECCC Data Servers End-use Licence |
| ECMWF TC Track Archive | 2 | ECMWF | IFS ENS (control + members + HRES), 2010 onward | BUFR | Open (no account) | CC BY 4.0 + ECMWF Terms of Use |
| Google Weather Lab | 2 | Google DeepMind | WeatherNext Cyclones: operational, WN3, WN2 r1/r2, 1000-member r2 | CSV / ATCF / NetCDF | Open (no account) | CC BY 4.0 once ≥ 1 h old; real-time data under GDM terms |
| [TJ-NWP](../nwp_models/non_governmental/tj-nwp.md) typhoon track | 2 | Tianji Weather | TJ-NWP ensemble-derived track, Western North Pacific | NetCDF4 | Open (no account) | CC BY 4.0 |
| Met Office TC guidance | 2 | UK Met Office | Met Office global model (deterministic) | Plain-text bulletin | Open (no account) | TBD |
| NHC GIS forecast files | 3 | NOAA / NHC | Official track, cone, watches/warnings, wind radii | Shapefile (zip) / KMZ | Open (no account) | Public domain |
| ECCC Canadian Hurricane Centre | 3 | ECCC / CHC | Official CHC tracks (Atlantic tracks for storms threatening Canada) | GeoJSON | Open (no account) | ECCC Data Servers End-use Licence |
| RSMC La Réunion warnings | 3 | Météo-France | Official SW Indian Ocean forecasts (`WTIO30`) | PDF | Open (no account); latest only | TBD |
| RSMC Tokyo CAP feed | 3 | JMA | Official W. Pacific advisories with 70% probability circles (experimental) | CAP XML in Atom | Open (no account); latest only | JMA terms (PDL 1.0, CC BY 4.0-compatible) |
| JTWC warnings | 3 | US Navy / JTWC | Official JTWC forecasts (W. Pacific, Indian Ocean, S. Hemisphere) | Text / `.tcw` / KMZ | Open (no account); blocks some cloud IPs | TBD |

---

## 1. Multi-model track files

ATCF a-decks are the standard multi-model format: one comma-separated text file per storm, one line per model × forecast hour × wind-radius threshold. Most spaghetti-plot sites (Tropical Tidbits included) draw from a-decks.

### NHC `aid_public`

- **Endpoint:** https://ftp.nhc.noaa.gov/atcf/aid_public/ (current season); `…/atcf/archive/YYYY/` (past seasons, verified for 2025)
- **Files:** `a{basin}{NN}{YYYY}.dat.gz`, where basin is `al` (Atlantic), `ep` (East Pacific) or `cp` (Central Pacific), and `NN` 90–99 are invests
- **Content (2026 Atlantic storms 01–10, checked 2026-12-05):** 93 distinct model IDs, including:
  - NHC official forecast (`OFCL`, `OFCI`)
  - GFS (`AVNO`/`AVNI`) and the full 30-member GEFS (`AC00`, `AP01`–`AP30`, `AEMN`)
  - GEM deterministic (`CMC`) and GEPS mean (`CEMN`); no GEPS members
  - NAVGEM (`NVGM`), COAMPS-TC (`CTCX`)
  - HAFS (`HFSA`, `HFSB`), HWRF, HMON
  - Google DeepMind ensemble mean (`GDMN`, `GDMI`, `GDM2`), the only AI model in the public files
  - UKMET through NOAA's tracker (`UKX`), not the Met Office's own track
  - Consensus aids (`TVCN`, `IVCN`, `HCCA`) and statistical models (`SHIP`, `DSHP`, `LGEM`, `CLP5`)
- **Restricted models:** NHC states that public access to some models is limited by agreements with the data provider. In practice **no ECMWF tracks** (`EMX`, `EEMN`, `EN`/`EP` members) and **no Met Office tracks** (`EGRR`, MOGREPS-G `UE*` members) appear in the public files.

### UCAR / RAL `adecks_open`

- **Endpoint:** https://hurricanes.ral.ucar.edu/repository/data/adecks_open/ (current year at root; `2003/`–`2025/` year folders)
- **Files:** plain `.dat`, not gzipped, same naming as NHC plus `awp` (W. Pacific), `aio` (N. Indian) and `ash` (S. Hemisphere)
- **Content:**
  - **Atlantic:** 144 IDs, a superset of NHC's 93. The extras are the 20 GEPS members (`CC00`, `CP01`–`CP20`), the 20-member FNMOC Navy ensemble (`NC00`, `NP01`–`NP20`), `CHIP`, and `UKM`.
  - **W. Pacific** (`awp012026`): 88 IDs. Mostly global models and ensembles (GEFS, GEPS, Navy ensemble, CHIP, UKM). No HAFS, HWRF, official-forecast or consensus lines.
- **Same restriction as NHC:** no ECMWF or Met Office tracks.
- **Licence:** the server has no dataset-specific statement, so the general [UCAR data terms](https://www.ucar.edu/terms-of-use/data) apply. They license copyrighted material under CC BY 4.0 "unless otherwise stated", and allow material not protected by copyright to be used for any lawful purpose. Most of the content is NOAA/ATCF guidance (US government, public domain). The terms don't address third-party data, and `adecks_open` has no recommended citation, so attribute "NSF NCAR/RAL Tropical Cyclone Guidance Project" plus the original model providers.
- **Timestamp quirk:** every file on the server carried the same modification date on 2026-12-06, so the server's timestamps can't be used to judge freshness.

A browsable KML/shapefile rendering of the same a-deck data is published by UW–Milwaukee (https://web.uwm.edu/hurricane-models/). It is a convenience layer on top of the a-decks, not an independent source.

---

## 2. Single-centre model tracks

### ECMWF: open data `tf` files (real time)

ECMWF's open data server carries a BUFR trajectory file (`type=tf`) per cycle for four systems. The per-model details (message and subset counts, step lengths) are already in those models' entries:

| System | Path (0.25° tier) | Cycles | Entry |
|---|---|---|---|
| IFS HRES | `ifs/0p25/oper/…-360h-oper-tf.bufr` (`144h` at 06/18Z) | 00, 06, 12, 18 | [IFS](../nwp_models/global/eu/ifs.md) |
| IFS ENS | `ifs/0p25/enfo/…-360h-enfo-tf.bufr` (`144h` at 06/18Z) | 00, 06, 12, 18 | [IFS ENS](../ensemble_models/global/eu/ifs-ens.md) |
| AIFS Single | `aifs-single/0p25/oper/…-360h-oper-tf.bufr` (`360h` at all four cycles) | 00, 06, 12, 18 | [AIFS Single](../nwp_models/global/eu/aifs-single.md) |
| AIFS ENS | `aifs-ens/0p25/enfo/…-360h-enfo-tf.bufr` (`360h` at all four cycles) | 00, 06, 12, 18 | [AIFS ENS](../ensemble_models/global/eu/aifs-ens.md) |

- **Base URL:** `https://data.ecmwf.int/forecasts/YYYYMMDD/HHz/…`, with the same mirrors as the gridded open data (AWS, Azure, Google Cloud)
- **Rolling window:** about four days (00Z `enfo` files present back to 2026-12-03 and gone for 2026-12-02 when checked on 2026-12-06). Use the archive below for anything older.
- **Genesis tracks are included.** Files are produced whenever a storm exists or is forecast to form.
- **0.25° tier only.** The 0.1° directories carry no BUFR (see the IFS entry).
- **Documentation conflict:** ECMWF's Set IX page still says AIFS ensemble output is not openly available, yet the AIFS ENS track file (about 1 MB) is on the open data server alongside the IFS one. The live server is treated as authoritative.

### ECMWF: Tropical Cyclone Track Archive (2010 onward)

- **Bucket:** `s3://ecmwf-static-datasets/tropical-cyclone-tracks/YYYY/MM/` (no account, `--no-sign-request`, or plain HTTPS via `https://ecmwf-static-datasets.s3.amazonaws.com/…`)
- **Content:** IFS ENS track forecasts four times daily from 1 January 2010, with up to 52 subsets per storm message (control, perturbed members and HRES). 00/12Z files run to 360 h, 06/18Z to 144 h.
- **Latency:** close to real time. The 2026-12-06 06Z file was already present when checked.
- **Licence:** CC BY 4.0 plus the ECMWF Terms of Use. Citation: Lerner-Vilu et al. (2026), *ECMWF Tropical Cyclone Track Archive: IFS ensemble forecast tracks, 2010 onwards*.
- **Naming discrepancy:** ECMWF's documentation gives the pattern `ecm_wf_<base>_<valid>_ifs-ens_od_enfo_tf_<len>h.bufr`, but every file checked (2024-09, 2026-06, 2026-12) is actually named:

      ecm_wf_ifs-ens_od_enfo_tf_<base>_<valid>_<len>h.bufr
      e.g. ecm_wf_ifs-ens_od_enfo_tf_20261206T000000Z_20261221T000000Z_360h.bufr

  Scripts built from the documented pattern will not match.
- **IFS ENS only.** AIFS tracks are not in the archive (checked by filename), so AIFS track history is limited to the open data rolling window.

### NOAA / NCEP: `ens_tracker` on NOMADS

NCEP runs the GFDL vortex tracker on its own global models and ensembles, plus the Canadian and Navy ensembles it receives, and publishes the output per model and cycle. This is the only open source found for NOAA's **operational AI models' tracks** (AIGFS, AIGEFS, HGEFS), which don't appear in the public a-decks. The files are **global**, covering every basin with JTWC-style IDs (e.g. `SI 05` for TC 05S Bertrand, `WP 92`, `BB 93`).

- **Path:** `https://nomads.ncep.noaa.gov/pub/data/nccf/com/ens_tracker/prod/{model}.{YYYYMMDD}/{HH}/{tctrack|genesis}/`. `v1.3/` held identical content when checked; `prod/` is the stable path across version changes.
- **Retention:** 2 daily directories (rolling), the same as the AI model output itself. There's no archive, so pull daily to keep history.
- **Access:** open, no account, public domain. NOMADS listings came back empty to some scripted clients; forcing HTTP/1.1 (`curl --http1.1`) worked.

| `{model}` | Cycles | `tctrack/` files (ATCF IDs) | `genesis/` |
|---|---|---|---|
| `gfs` | 00, 06, 12, 18 | `avno` (`AVNO`), `avnop` (extra parameters), `avnx` (`AVNX`), CXML | Yes (`gfso`) |
| `gefs` | 00, 06, 12, 18 | `ac00`, `ap01`–`ap30`, `aemn`, CXML | Yes, plus track probabilities |
| `aigfs` | 00, 06, 12, 18 | `agfs` (`AGFS`), `agfsp` (extra parameters) | — |
| `aigefs` | 00, 06, 12, 18 | `a000`–`a030` (`A000`–`A030`, 31 members), each with a `p` variant, plus `aimn` (`AIMN`, mean) | — |
| `hgefs` | 00, 06, 12, 18 | `ahmn` (`AHMN`, mean only) | — |
| `cmce` | 00, 12 | `cmc`, `cc00`, `cp01`–`cp20`, `cemn`, CXML (deterministic + ensemble) | Yes, plus track probabilities |
| `fens` | 00, 12 | `ngx` (NAVGEM), `nc00`, `np01`–`np20`, `nemn` (FNMOC Navy ensemble) | Yes, plus track probabilities |

- **File types:**
  - `{id}.t{HH}z.cyclone.trackatcfunix`: ATCF a-deck-style lines for existing storms and invests, out to **240 h**
  - `{id}p.t{HH}z.cyclone.trackatcfunix`: the same tracks with extra columns (about 43 rather than 20), including a `THERMO PARAMS` block for cyclone phase-space parameters (the values were mostly `-9999` in the files checked)
  - `kwbc_{YYYYMMDDHH}0000_{GFS|GEFS|CMC|CENS}_glob_prod_{sttr|esttr}_glo.xml`: **CXML**, the THORPEX/TIGGE cyclone XML format. Some header metadata is stale: the GFS file still describes a T574 resolution.
  - `genesis/storms.{id}.atcf_gen.altg.{YYYYMMDDHH}`: every feature the tracker follows, including **genesis tracks** for systems that don't exist yet (`TG` IDs with a genesis-time/position tag, and `HC` hypothetical cyclones), with extra structure columns
  - `genesis/{mean}.trkprob.{storm}.65nm.{YYYYMMDDHH}.indiv.gene`: **ensemble track probabilities** within 65 nmi, one file per storm or genesis candidate, from the ensemble-mean perspective (`aemn`, `cemn`, `nemn`), out to 120 h
- **Relationship to the a-decks:** the GFS, GEFS, GEM/GEPS and Navy-ensemble IDs match the a-decks (`AVNO`, `AP01`–`AP30`, `CMC`, `CP01`–`CP20`, `NC00`/`NP01`–`NP20`), so these files appear to be the a-decks' source for those models. The AI IDs (`AGFS`, `A000`–`A030`, `AIMN`, `AHMN`) are found only here.
- **Not included:** ECMWF and Met Office tracks (restricted, as in the a-decks)

### ECCC: GDPS, GEPS and RDPS storm tracks

ECCC runs its own tracker on [GDPS](../nwp_models/global/canada/gem-global.md), [GEPS](../ensemble_models/global/canada/geps.md) and [RDPS](../nwp_models/regional/canada/rdps.md) output (REPS and HRDPS have no storm-track product) and publishes the results as GeoJSON on the MSC Datamart. These tracks are separate from the `CMC`, `CEMN` and `CP01`–`CP20` lines in the a-decks: they use a different tracker, include genesis tracks, and cover extratropical lows too.

- **Path:** `https://dd.weather.gc.ca/today/model_{gdps|geps|rdps}/storm-tracks/{HH}/{hhh}/`. The dated archive is `https://dd.weather.gc.ca/{YYYYMMDD}/WXO-DD/model_{gdps|geps|rdps}/storm-tracks/…`, kept for about 30 days (2026-11-07 to 2026-12-07 when checked). Note that `today/` follows the **UTC** date, so it empties out at 00 UTC until the first run lands.
- **Files:** `{YYYYMMDD}T{HH}Z_MSC_{GDPS|GEPS|RDPS}-StormTracks_{tracker}_PT{hhh}H.json`, where `{tracker}` is:
  - `TropicalCyclone`: a dedicated TC algorithm (850 hPa vorticity, 250–850 hPa thickness, surface wind, low-level baroclinicity), with each point classed as tropical depression, tropical storm, hybrid, extra-tropical or remnant
  - `Pressure-MSL`, `GradientWindVorticity-IsbL-1000`, `GradientWindVorticity-IsbL-0500`: extratropical cyclone tracks (out of scope here, but useful for winter storm maps)
- **One file per lead time.** Each file holds, for every storm (and every member for GEPS), a `Point` at that lead plus a `LineString` of the track up to it. For the full track, use the latest lead's `LineString`s, or collect the points across files.
- **Point properties:** MSLP (hPa), maximum surface wind (kt), vorticity, thickness and structure parameters, `classification`, `storm_duration`, and `member` (GEPS only)
- **Storm IDs are model-generated** from the genesis time and position (e.g. `GDPS-TROPIC-2026120600_50S_848E` is TC 05S Bertrand), not official names or numbers. Matching them to real storms is up to the user.
- **Tracks are linked** with Sinclair's (1997) method, and only systems lasting at least 24 h are kept.

| | GDPS | GEPS | RDPS |
|---|---|---|---|
| Forecast runs | 00, 12 UTC | 00, 12 UTC | 00, 06, 12, 18 UTC |
| Lead folders | `000`–`240`, every 3 h | `000`–`240`, every 3 h (the documentation says 6 h; 3-hourly folders are present) | `000`–`084`, every 3 h (the documentation says 6 h; 3-hourly folders are present) |
| `TropicalCyclone` files to | **168 h** | **240 h** | **84 h** |
| Members | — | 21 (`member` 0–20) | — |
| Coverage | Global | Global | RDPS output domain only: North America and adjacent oceans to the Caribbean and Mexico (extratropical tracks on 2026-12-06 spanned about 163°W–24°W, 33°N–67°N) |
| Extras | Lagged **analysis** tracks (`GDPS-Analysis48H-…`, `GDPS-Analysis96H-…`) at 00/06/12/18, which are observed-style tracks, so out of scope here | — | — |

- **Size:** small. One GEPS `TropicalCyclone` file at 48 h was about 150 KB with 126 features; GDPS was about 5 KB.
- **Empty files aren't empty:** when no storm exists, a file still has one feature, with `"geometry": null` and empty `properties` (seen in RDPS `TropicalCyclone` files on 2026-12-06). Parsers need to skip null geometries.
- **Documentation:** [GDPS storm tracks](https://eccc-msc.github.io/open-data/msc-data/nwp_gdps/readme_gdps-stormtrack-datamart_en/), [GEPS storm tracks](https://eccc-msc.github.io/open-data/msc-data/nwp_geps/readme_geps-stormtrack-datamart_en/), [RDPS storm tracks](https://eccc-msc.github.io/open-data/msc-data/nwp_rdps/readme_rdps-stormtrack-datamart_en/)
- **Licence:** ECCC Data Servers End-use Licence (attribution; commercial use permitted)

### Google DeepMind: Weather Lab (WeatherNext Cyclones)

Experimental AI cyclone forecasts with scriptable download URLs. Files download with plain `curl`/`wget` and no account, cookies or API key (verified from a cloud server on 2026-12-06). The Weather Lab viewer is at https://deepmind.google.com/science/weatherlab. This catalog has no separate WeatherNext entry.

**URL pattern:**

    https://deepmind.google.com/science/weatherlab/download/cyclones/
        {MODEL}/{ensemble_mean|ensemble}/{paired|cyclogenesis}/{csv|atcf|netcdf}/{MODEL}_{YYYY}_{MM}_{DD}T{HH}_00_{suffix}

    suffixes:  _paired.csv  |  _atcf_a_deck.txt  |  _cyclogenesis.csv
               _cumulative_probability_fields.nc.gz.base64
               _instantaneous_probability_fields.nc.gz.base64

**Models** (00Z 2026-12-06 ensemble files unless noted; archive depth from spot checks of 1 September each year):

| Selector name | `{MODEL}` | ATCF IDs (mean / members) | Members | Max lead | Earliest found |
|---|---|---|---|---|---|
| WeatherNext Cyclones Operational | `OPER` (alias) | `FNV3` / `F000`–`F049` | 50 | 354 h | Sep 2025 |
| WeatherNext 3 Cyclones (r0) | `WNV3` | `WNV3` / `W000`–`W063` | 64 | 360 h | Sep 2024 |
| WeatherNext 2 Cyclones (r2) | `FNV3P2` | `FNV3` / `F000`–`F049` | 50 | 354 h | TBD |
| WeatherNext 2 Cyclones (r2, 1000 members) | `FNV3_LARGE_ENSEMBLE` | `F000`–`F999` | 1000 | 360 h | after Sep 2025, by Jun 2026 |
| WeatherNext 2 Cyclones (r1) | `FNV3P1` | `FNV3` / `F000`–`F049` | 50 | 360 h | Sep 2023 |
| WeatherNext 2 Cyclones (r0) | `FNV3P0` | `FNV3` | — | — | **No longer produced**: last found Sep 2025, nothing for Jun or Dec 2026 |

- **Cycles:** 00, 06, 12, 18 UTC. The 1000-member run comes out a few hours after the others. Its 2026-12-06 00Z files were missing at about 07:00 UTC and present by 07:30 UTC.
- **`OPER` is a moving alias.** It currently serves FNV3P2 (the download is named `FNV3P2_…`). Its 2025-09-01 file is byte-identical in size to `FNV3P0`'s, so archived `OPER` files come from whichever model was operational on that date. Scripts that use `OPER` keep working across upgrades, but the model behind them changes.
- **Same ATCF ID across versions.** r1, r2 and the operational model all write `FNV3`, so when files are merged the filename is the only way to tell them apart.
- **Paired vs. cyclogenesis:**
  - `paired`: only tracks matched to existing storms and invests, with JTWC-style IDs (e.g. `IO052026`). Available as CSV and ATCF, ensemble mean and members.
  - `cyclogenesis`: every track every member produces, including storms that don't exist yet (numeric IDs). **CSV only, members only.** There's no ATCF or ensemble-mean version.
- **Probability NetCDFs:** 1000-member run only. Global 0.25° grid (721 × 1440), 61 lead times to 360 h, with `track_probability` and `34`/`50`/`64_knot_strike_probability`. Delivered as **base64-encoded gzip**: decode the base64, then gunzip. About 9 MB to download, but **about 2 GB unpacked**.
- **Sizes per cycle (ensemble):** about 0.7 MB (50-member paired ATCF), about 1 MB (WNV3), about 14–15 MB (1000-member paired CSV/ATCF), about 22 MB (1000-member cyclogenesis CSV).
- **Basin labels:** storms carry JTWC numbering, so a storm at about 5°S, 85°E appears as `IO 05`, not as a Southern Hemisphere ID.
- **Licence (from the file headers):** data relating to a time **less than 1 hour ago or in the future** falls under the Google DeepMind real-time experimental terms of use (https://storage.googleapis.com/weathernext-public/terms-of-use.pdf). Data **1 hour or more in the past** is CC BY 4.0, and real-time data switches over automatically. The older README PDF in the `weathernext-public` bucket gives a 48-hour cutoff; the file headers and current developer guide say 1 hour.
- **Raw bucket is restricted.** The `gs://weather-trusted-testers/` bucket named in Google's README returns 401 without credentials. The website URLs above are the open route.
- **In the a-decks too:** the ensemble mean appears in NHC's and UCAR's Atlantic a-decks as `GDMN`/`GDMI`/`GDM2`, and the IDs there don't say which WeatherNext version produced them.

### TJ-NWP typhoon track (Tianji Weather)

Documented in the [TJ-NWP entry](../nwp_models/non_governmental/tj-nwp.md#data-availability). In short:

- **Path:** `s3://tj-nwp/typhoon-track/YYYY/MM/YYYYMMDD/{00z,12z}/tc_WNP_{STORMNAME}_track.nc`
- **Content:** ensemble-derived track, Western North Pacific only, out to 240 h at 6-hourly steps
- **Archive:** June 2026 onward on the live bucket. The latest file found on 2026-12-06 was `CEMPAKA` on 2026-11-11, and there's nothing yet for invest 92W, so files apparently appear only for named storms (**TBD**).
- **Placement:** this README answers the TJ-NWP entry's open question about filing the track product here. It is listed and linked here, and the product stays documented in the TJ-NWP entry, since it shares that entry's bucket and provider.

### Met Office: tropical cyclone guidance bulletins

Plain-text track forecasts from the Met Office global model, one bulletin per basin, linked from https://www.metoffice.gov.uk/research/weather/tropical-cyclones/warnings.

| Bulletin | Basin |
|---|---|
| `WTNT82_EGRR` | North-east Pacific and Atlantic |
| `FXXT13_EGRR` | North-west Pacific |
| `FXIO41_EGRR` | North Indian Ocean |
| `FXXT12_EGRR` | South-west Indian Ocean |
| `FXXT11_EGRR` | South Pacific and south-east Indian Ocean |

- **URL:** `https://data.consumer-digital.api.metoffice.gov.uk/v1/tropcyclone/{BULLETIN}.txt` (no account)
- **Content:** analysed position, then 12-hourly forecast positions with central pressure and maximum wind out to 144–168 h, plus genesis forecasts. The 2026-12-06 bulletins carried the 1200 UTC run.
- **Latest only:** each bulletin is a fixed URL overwritten in place. There's no archive, so to keep history you have to collect the files yourself.
- **Deterministic only.** This partly fills the UKMET gap in the public a-decks, but there's no MOGREPS-G ensemble.
- **Not a cone:** viewers that show a "UKM" cone (e.g. Windy) presumably draw it themselves around this track.
- **Licence:** **TBD**. The bulletins carry no licence statement, and the Met Office notes they are guidance for regional centres, not a final product.

---

## 3. Official forecasts and cones

### NHC GIS forecast files

- **Per-advisory archive:** https://www.nhc.noaa.gov/gis/forecast/archive/
  - `{storm}_5day_{adv}.zip`: shapefiles for the forecast cone (`_5day_pgn`), track line (`_5day_lin`), forecast points (`_5day_pts`) and watches/warnings (`_ww_wwlin`)
  - `{STORM}_{adv}adv_CONE.kmz`, `_TRACK.kmz`, `_WW.kmz`: the same as KMZ
- **Per-storm API tree:** `https://www.nhc.noaa.gov/api/archive/storms/{YYYY}/{storm}/`, with one folder per product: `CONE/` and `TRACK/` (KMZ), `5day/` and `fcst/` (zipped shapefiles, `fcst/` holding forecast and initial wind radii), plus wind-speed probabilities, arrival-time products and text advisories (`tcm/`, `tcd/`, `tcp/`). Note that `5day_cone/` holds **PNG images**, not data.
- **Active storms:** https://www.nhc.noaa.gov/CurrentStorms.json lists the current product links for each active storm.
- **Basins:** Atlantic, East Pacific; Central Pacific via CPHC
- **Licence:** public domain

### ECCC: Canadian Hurricane Centre

- **Endpoint:** https://dd.weather.gc.ca/today/hurricanes/ (MSC Datamart), also via AMQP
- **Files:** `{YYYYMMDD}T{HHmm}Z_MSC_Hurricane_{NAME}.json` (GeoJSON)
- **Content:** CHC track forecasts for tropical and post-tropical cyclones that threaten Canada, June–November, with Atlantic tracks from NHC republished by CHC. The documentation does not list which geometries (points, lines, cone, radii) the files contain. **TBD** until a file can be inspected during the season.
- **Retention:** the Datamart's dated folders went back about 30 days when checked (to 2026-11-07). The folder was empty out of season, with no storms in that window.
- **Also on MSC GeoMet** as WMS layers (e.g. `HURRICANE_RESPONSE_ZONE`). Those are rendered maps, not data.
- **Licence:** ECCC Data Servers End-use Licence (https://eccc-msc.github.io/open-data/licence/readme_en/)
- **Not model output.** For GDPS/GEPS/RDPS model tracks, see [ECCC: GDPS, GEPS and RDPS storm tracks](#eccc-gdps-geps-and-rdps-storm-tracks) and the a-decks (`CMC`, `CEMN`, `CC00`/`CP01`–`CP20`).

### JTWC warnings

- **Feed:** https://www.metoc.navy.mil/jtwc/rss/jtwc.rss lists the current product links for each active storm.
- **Product URLs:** `https://www.metoc.navy.mil/jtwc/products/{storm}{suffix}`, where `{storm}` is basin + number + 2-digit year (e.g. `sh0527` = 05S, 2026–27 season; `wp9226` = invest 92W)
- **Access:** open, no account. Products download fine from a home connection (checked 2026-12-06 with TC 05S Bertrand). From a cloud server the product files and the JTWC home page returned **HTTP 403** while the RSS feed loaded, so automated pulls from cloud hosts may be blocked.
- **Cadence:** warnings every 12 hours (the 06Z-position warning was issued at 09Z), forecasts out to 120 h
- **Products per storm:**

| Suffix | Content |
|---|---|
| `.tcw` | **Machine-readable warning** (`WTXS51`, ATCG format). Header line, then one line per forecast hour (`T000`–`T120`) with position in tenths of a degree, max wind (kt), and 34/50/64-kt radii per quadrant (nmi). Then the full warning text, then the storm's **best-track history** (6-hourly position and intensity since genesis). The easiest JTWC file to parse. |
| `web.txt` | Warning text (`WTXS31`): the same forecast as the `.tcw` in plain language, with gusts and motion vectors |
| `prog.txt` | Prognostic reasoning (`WDXS31`): the forecaster discussion, including which models the forecast leans on |
| `.kmz` | Forecast points with 34/50/64-kt wind-radius polygons, the forecast track line, a **34-knot danger swath** (JTWC's equivalent of a cone, though it is built from wind radii, not track error), and previous best-track positions |
| `fix.txt` | Position fixes |
| `.gif`, `sair.jpg` | Rendered graphic and satellite image, not data |

- **Basins:** Western North Pacific, North Indian Ocean, Southern Hemisphere (the regions NHC doesn't cover)
- **Licence:** **TBD** (a US government product, likely public domain; no licence statement in the files)
- **Not in the public a-decks:** the `JTWC` official-forecast ID doesn't appear in UCAR's W. Pacific file either.

### Météo-France: RSMC La Réunion

- **Basin:** South-West Indian Ocean, from the Equator to 40°S and from the African coast to 90°E
- **Forecast warning (`CMRSA`):** the official RSMC forecast (GTS header `WTIO30 FMEE`) as a PDF, e.g. `http://www.meteo.fr/temps/domtom/La_Reunion/webcmrs9.0/anglais/activiteope/bulletins/cmrs/CMRSA_202612061912.pdf`. Content: analysed position, Dvorak analysis, central pressure, radius of maximum winds, then forecasts at 12, 24, 36, 48, 60 and 72 h plus a 96–120 h outlook, each with position, maximum wind and wind radii per quadrant, followed by the forecaster discussion.
- **Units differ from NHC/JTWC:** winds are **10-minute averages** (JTWC uses 1-minute, so the same storm reads lower; Bertrand was 80 kt here versus 90 kt from JTWC at 06Z on 2026-12-06). Radii are in **km**, with **28, 34, 48 and 64 kt** thresholds rather than ATCF's 34/50/64.
- **Cyclonic activity bulletin (`ZCITA`, `AWIO20 FMEE`):** a daily basin discussion and 5-day genesis likelihood, under `…/bulletins/zcit/`. It has no track data, so it's context only.
- **Access:** open, no account; files download from a cloud server too (checked 2026-12-06). **No directory listing** (403), and the timestamp in the filename doesn't match the bulletin time (the `…1912` file holds the 1838Z bulletin for 18Z), so URLs can't be built in advance. The files have to be found via the RSMC's bulletin web pages. Older bulletins were not found at guessed URLs, so treat it as latest-only.
- **Format:** PDF only for the English bulletins seen so far. The text is extractable (`pdftotext`) and the layout is regular, but there's no machine-readable track file. **TBD** whether a KML/GIS or text version exists.
- **Licence:** **TBD**

### JMA: RSMC Tokyo-Typhoon Center (CAP feed)

- **Basin:** Western North Pacific and the South China Sea
- **Feed:** https://www.data.jma.go.jp/cap-rsmctk/atom.xml, an Atom feed with the TC advisory (GTS `WTPQ20`–`25 RJTD`) embedded as CAP 1.2 XML. The profile is documented at https://www.jma.go.jp/jma/jma-eng/jma-center/rsmc-hp-pub-eg/cap-rsmctk.html (PDF: `…/cap-rsmctk.pdf`).
- **Content:** one CAP message per analysis or forecast time, each with position, movement, central pressure, max sustained wind and gust, and 30/50-kt wind radii (max/min radius with direction, in km). Forecast positions come with a **70% probability circle**, which is JMA's equivalent of a cone (the profile notes no cone polygon is provided, so you have to connect the circles yourself). Each storm is identified by the `TC_Number` parameter.
- **Lead times:** the profile (2012) describes analysis plus 24/48/72 h forecasts, updated every 3 h (24 h) and every 6 h (48/72 h). JMA has since extended its advisories to 120 h. **TBD** whether the CAP feed carries the longer leads: the feed held only an analysis message when checked.
- **Status:** labelled **experimental**, "not intended for operational use", with no availability guarantee. It is still live, though: on 2026-12-06 the feed (reachable from a cloud server, no account) held the final advisory for CEMPAKA (2632), last updated 2026-11-11.
- **Latest only:** the feed holds only the most recent messages, and there's no archive, so you have to poll it (JMA suggests every 10 minutes) to keep history.
- **Units:** 10-minute sustained winds (like La Réunion, unlike JTWC's 1-minute); radii in km
- **Licence:** JMA's [terms of use](https://www.jma.go.jp/jma/en/copyright.html), based on the [Public Data License 1.0](https://www.digital.go.jp/en/resources/open_data/public_data_license_v1.0) (PDL 1.0) and compatible with CC BY 4.0: commercial use and modification are allowed, with a source credit (e.g. "Source: Japan Meteorological Agency website (URL)") and a note if the content was edited. The terms don't name `data.jma.go.jp` or RSMC products specifically, but the feed carries no separate rights notice, so the site-wide terms apply. Use is still subject to Japan's Meteorological Service Act, which mainly restricts running forecasting services and issuing warnings inside Japan, not reusing the data.
- **Best tracks** (JMA's RSMC best-track archive and viewer) are out of scope for this README as historical data.

---

## Format notes

### ATCF a-deck

- Comma-separated, one line per **model × forecast hour × wind-radius threshold** (34/50/64 kt). A single forecast time can therefore have up to three lines with the same position and intensity.
- Key columns: basin, storm number, initial time (`YYYYMMDDHH`), technique number, **model ID** (column 5), forecast hour, latitude/longitude in tenths of a degree with hemisphere (`53S`, `848E`), maximum wind (kt), MSLP (hPa), wind-radius threshold and quadrant radii (nmi).
- **Interpolated IDs** (ending `I` or `2`, e.g. `AVNI`, `HFAI`, `AVN2`) are *early* versions: the previous run, shifted 6 or 12 hours so it lines up with the current advisory time. For map-making, the raw IDs (`AVNO`, `HFSA`) are usually the right choice.
- **ATCF ID lists are full of retired models.** NHC's technique list still carries GFDL, NOGAPS, NAM, FIM, UW-NMS and HWRF-era variants, many not flagged as retired. Check against the IDs actually present in a recent file rather than the master list. Newer IDs can also be missing from older lists (e.g. `HFSA`/`HFSB` and Google DeepMind's `GDM*`).
- Weather Lab's ATCF files follow the same layout, with a licence header in `#` comment lines that must be skipped.

### ECMWF BUFR (`tf`)

- One BUFR message per storm and one subset per track (ensemble member). Decode with ecCodes (`bufr_dump`, or `eccodes`/`pdbufr` in Python).
- Message and subset counts differ by system. See the IFS ENS and AIFS ENS entries for the 51- vs 52-subset question.

### Weather Lab CSV

- One row per track × sample × lead time. `sample = -1` is the ensemble mean; members are 0-based.
- Radii are in **km** (`radius_34_knot_winds_ne_km`, …), not the nautical miles used in ATCF, and rows have full-precision floats.
- Same `#` licence header as the ATCF files.

---

## What's intentionally missing (for now)

- **Met Office's own tracks and MOGREPS-G**: `EGRR` and `UE00`–`UE35` are restricted in the public a-decks. The deterministic track is partly covered by the text bulletins above, but there's no open MOGREPS-G track source.
- **ECMWF in the a-decks**: restricted. The ECMWF BUFR sources in section 2 cover the same systems directly.
- **JMA** (GSM / GEPS tracks): no open source found. `JGSM` is not in the public a-decks.
- **BoM (Australia)**: BoM says its CXML track products (including TC ensemble tracks) are on its public FTP alongside its warnings, and lists TC Statistical Ensemble Tracks and Real-Time Event Data products. Not verified: the FTP wasn't reachable from the test environment, and BoM's licence terms need checking. Candidate for section 3.
- **NOAA AI models in the a-decks**: AIGFS, AIGEFS and HGEFS (and GraphCast's `GRPH`) are absent from the 2026 public a-decks. The operational AI tracks are covered by [NCEP `ens_tracker`](#noaa--ncep-ens_tracker-on-nomads) instead. JTWC's prognostic reasoning for TC 05S (2026-12-06) names AI-GFS, AIFS, Google DeepMind, a JTWC consensus (`CONW`) and an AI-model mean (`AICN`) among its guidance.
- **WindBorne WeatherMesh-6**: runs a tracker across all 128 ensemble members, but data is restricted to partners and clients.
- **NOAA/CIRA AIWP archive** (`noaa-oar-mlwp-data`): gridded Aurora, FourCastNet, GraphCast and Pangu runs ([see AI_MODELS.md](../../AI_MODELS.md)). It has no track files. Its `Derived/` folder holds derived gridded fields, so tracks would need a user-run tracker (e.g. TempestExtremes).
- **BMKG TCWC Jakarta** (official warnings for roughly 0–10°S, 90–125°E): publishes a "TCWC API Public Data" (OpenAPI 3.0, documented at https://tropicalcyclone.bmkg.go.id/doc/source-data) with endpoints for current and historical storms, trajectories, forecast warnings by analysis time, and per-storm GeoJSON, served from `https://tropicalcyclone.bmkg.go.id/cms/service-api/…` (alternate server `https://tcwc.geo.id/cms`). Despite the name, the endpoints need authorization. Unauthenticated requests got **HTTP 401** from a home connection and **403** from a cloud server (2026-12-06), and the Swagger docs show an Authorize step. **TBD** how credentials are issued and whether international users can get them.
- **Other warning centres** (IMD, Fiji): not yet checked for downloadable track files.

---

## Related entries

- **Tropical cyclone models in this folder:** [HAFS](./hafs.md), [HWRF](./hwrf.md), [HMON](./hmon.md)
- **Models with their own published track files:** [GFS](../nwp_models/global/usa/gfs.md), [GEFS](../ensemble_models/global/usa/gefs.md), [AIGFS](../nwp_models/global/usa/aigfs.md), [AIGEFS](../ensemble_models/global/usa/aigefs.md), [HGEFS](../ensemble_models/global/usa/hgefs.md) (NCEP `ens_tracker`), [GDPS](../nwp_models/global/canada/gem-global.md), [GEPS](../ensemble_models/global/canada/geps.md), [RDPS](../nwp_models/regional/canada/rdps.md), [IFS](../nwp_models/global/eu/ifs.md), [IFS ENS](../ensemble_models/global/eu/ifs-ens.md), [AIFS Single](../nwp_models/global/eu/aifs-single.md), [AIFS ENS](../ensemble_models/global/eu/aifs-ens.md), [TJ-NWP](../nwp_models/non_governmental/tj-nwp.md)
- **Global models whose tracks are in the a-decks:** [GFS](../nwp_models/global/usa/gfs.md) (`AVNO`), [GEFS](../ensemble_models/global/usa/gefs.md) (`AP01`–`AP30`), [GDPS](../nwp_models/global/canada/gem-global.md) (`CMC`), [GEPS](../ensemble_models/global/canada/geps.md) (`CC00`/`CP01`–`CP20`), [NAVGEM](../nwp_models/global/usa/navgem.md) (`NVGM`)
- **AI models:** [`AI_MODELS.md`](../../AI_MODELS.md); [AIGFS](../nwp_models/global/usa/aigfs.md), [AIGEFS](../ensemble_models/global/usa/aigefs.md), [HGEFS](../ensemble_models/global/usa/hgefs.md) (tracks via NCEP `ens_tracker`)
- **Storm surge:** [`../storm_surge_models/`](../storm_surge_models/), surge forecasts driven by these tracks

---

## Contributing

1. **Model entries** (storm-following TC models like HAFS) use the [tropical cyclone model template](../../templates/tropical-cyclone-model.template.md) and go in this folder.
2. **Track and cone sources** are added to this README, not as separate entries, unless the track product is the only open output of a system that has no other entry.
3. Verify the source is free and downloadable through a permanent open channel, and record the licence. Several sources above are open to access with the licence still unconfirmed, and they're marked TBD rather than assumed.
4. Check a real file. Model IDs, member counts and file naming have repeatedly differed from documentation (see the ECMWF archive naming and the ATCF ID list).

---

## A note on seasonality

Most track sources only produce files when a storm exists, so whether a feed is live depends on the season. This README was verified in early December 2026: Atlantic, Pacific and Canadian feeds were checked from their archives and 2026 season files, while the live checks drew on the Southern Hemisphere and North Indian Ocean storms active at the time. The real-time behaviour of NHC's GIS feed, the CHC GeoJSON and the Atlantic a-decks should be re-checked during the next Atlantic season (June 2027).
