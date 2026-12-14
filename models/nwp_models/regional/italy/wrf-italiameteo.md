# WRF (ItaliaMeteo, Italy)

## What this model is
The ItaliaMeteo WRF chain is a **high-resolution, convection-permitting regional numerical weather prediction (NWP) system** based on the WRF (Weather Research and Forecasting) model, run over Italy and the central Mediterranean at **1.5 km**. It is an operational chain run by Agenzia ItaliaMeteo with the **WRF Consortium** (CIMA Research Foundation and Consorzio LaMMA), and is published on MeteoHub under the dataset ID `WRF`.

This entry covers the **raw open cycle archive** at `/nwp/WRF/`. MeteoHub also lists two CIMA-run WRF datasets (`WRF_OL` and `WRF_DA_ITA`) that are only offered through the extraction service. They are not covered here (see *Notes*).

---

## Who runs it
- **Organization:** Agenzia ItaliaMeteo, with the WRF Consortium (CIMA Research Foundation and Consorzio LaMMA). The MeteoHub dataset card credits the chain to "ItaliaMeteo, CIMA and LaMMA", with the attribution string `ItaliaMeteo-CIMA-LaMMA` ("Agenzia ItaliaMeteo-WRF consortium (CIMA-LaMMA)")
- **Country / region:** Italy
- **Model core developed by:** NCAR, with NOAA and partner institutions (WRF community model)

The split of roles inside the chain (who runs it, where it runs, who maintains the configuration) is **not documented (TBD)**. LaMMA describes a convention with ItaliaMeteo on national modelling work, and lists the WRF Consortium (CIMA–LaMMA) as one of the two national modelling consortia it belongs to, alongside the MOLOCH Consortium.

---

## What area it covers
- **Coverage:** Italy, the central and western Mediterranean, the Alps, much of France and the Balkans, and the North African coast (Tunisia, northern Algeria and Libya)
- **Domain details (verified from the distributed GRIB2):**
  - Grid type: **Lambert conformal**, LoV **11.0°E**, Latin1 / LaD **43.421665°N**, Latin2 **37.21344°N**
  - Dimensions: **1399 × 1399** = 1,957,201 points
  - Grid spacing: **1500 m** (Dx = Dy)
  - First grid point (SW corner): **31.01°N, 0.09°E**
  - **Computed corners** (eccodes `latitudes`/`longitudes`, file-verified): SW 31.01°N 0.09°E · SE 31.01°N 21.90°E · NW 49.63°N 3.44°W · NE 49.63°N 25.44°E
  - **Computed extent:** ≈ **31.01°N – 50.39°N**, **3.44°W – 25.44°E**. Because the grid is a Lambert cone, the northern edge bows north between the corners and the domain is wider in the north than in the south.

---

## Basic details
- **Model type:** Deterministic NWP (convection-permitting)
- **Model system / core:** WRF. The dynamical core is not stated by ItaliaMeteo; WRF-ARW is CIMA's documented core for its Italian configurations, but for this chain it is **TBD**
- **Code version:** TBD
- **Dynamical formulation:** Non-hydrostatic (WRF-ARW is fully compressible and non-hydrostatic; TBD for this chain, see above)
- **Convection-allowing:** Yes (1.5 km grid)
- **Horizontal resolution:** **1.5 km** (file-verified; matches the dataset card)
- **Grid dimensions:** 1399 × 1399 (see *What area it covers*)
- **Vertical levels:** TBD (not documented for this chain; pressure-level output is on 12 levels — see *What it provides*)
- **Model top:** TBD
- **Forecast length:** **72 hours** for both cycles (hourly steps 0–72, 73 messages per parameter/level file; file-verified on the 13 Dec 2026 00 and 12 UTC runs)
- **Update frequency / cycles:** **2× daily (00 and 12 UTC)**
- **Temporal output resolution:** Hourly

---

## Data assimilation
- **Data assimilation:** TBD. No analysis or assimilation system is documented for the `WRF` chain. CIMA's separate `WRF_DA_ITA` configuration (2.5 km) assimilates radar CAPPI data from the Civil Protection radar network; nothing indicates that the 1.5 km `WRF` chain does.

---

## Initial and boundary conditions
- **Initial conditions:** TBD
- **Boundary conditions:** TBD

For context only: CIMA's earlier 1.5 km open-loop configuration over Italy (described for 2018 in Apicella et al., 2021) ran from **NCEP GFS at 0.25°** with hourly boundary updates, nested 13.5 → 4.5 → 1.5 km. The current chain has a larger grid (1399 × 1399 against 943 × 883), a longer range (72 h against 48 h) and an extra 12 UTC cycle, so that setup can't be assumed to carry over.

---

## What it provides
Deterministic forecasts on a single 1.5 km domain. Output is split into one GRIB2 file per parameter per level, each file holding all 73 hourly steps.

**Pressure levels (1000, 975, 950, 925, 900, 850, 800, 700, 600, 500, 300, 200 hPa):**
- Temperature (`t`), geopotential height (`gh`), relative humidity (`r`), specific humidity (`q`), dewpoint (`dpt`), potential temperature (`pt`), wind components (`u`, `v`), vertical velocity (`w`, **pressure vertical velocity in Pa s⁻¹**, not m s⁻¹)

**Near-surface / height levels:**
- 2 m temperature (`2t`), dewpoint (`2d`), relative humidity (`2r`), specific humidity (`2sh`)
- 10 m wind (`10u`, `10v`) and **hourly maximum 10 m wind speed** (directory `10si`, shortName `max_10si`)
- Height of the 0 °C isotherm (`gh` on `isothermZero`)

**Surface / column:**
- Mean sea level pressure (`prmsl`), total precipitation (`tp`, **run-total accumulation** — see *Notes*), snow water equivalent (`sdwe`), snowfall rate water equivalent (`srweq`)
- CAPE (`cape`), convective inhibition (`cin`), surface lifted index (`lftx`), precipitable water (`pwat`)
- Cloud cover: total (`tcc`), high/medium/low (`hcc`/`mcc`/`lcc`)
- Wind gust (`gust`), visibility (`vis`), boundary layer height (`hpbl`)
- Radiation: downward and upward shortwave and longwave at the surface (`dswrf`, `uswrf`, `dlwrf`, `ulwrf`)
- Sea surface temperature (`sst`), surface temperature (`t` on `surface`), orography (`orog`)
- Evaporation (in `unknown/`) — **published but empty** (see *Notes*)

---

## Data availability
- **Is the data free?** Yes
- **License:** **CC BY 4.0** (attribution required), per the MeteoHub dataset card (`License: CCBY4.0`; attribution `ItaliaMeteo-CIMA-LaMMA`). See https://meteohub.agenziaitaliameteo.it/app/license. The open data catalog record says CC BY-SA, which conflicts with this — see *Notes*.
- **Is the data downloadable?** Yes. The raw archive needs no account
- **Data formats:** GRIB2 (edition 2). Files are stamped with originating centre `kwbc` (NCEP) and generating process 116, which are the defaults of the post-processor and **not** a real NCEP origin (see *Notes*)
- **Official download location (raw cycle archive):**
  - https://meteohub.agenziaitaliameteo.it/nwp/WRF/
  - Parameter list: https://meteohub.agenziaitaliameteo.it/nwp/WRF/WRF_shortname_parameter_index.txt
  - Filtered/custom subsets: MeteoHub data extraction service (dataset `WRF`; a free account is needed for extraction)
  - Open data catalog record: https://dati.agenziaitaliameteo.it/dataset/previsioni-meteorologiche-modello-wrf

Cycle directories follow the `YYYYMMDDHH/` format (e.g. `2026121312/`). Each one holds 38 parameter subdirectories, and each file is named `WRF_<YYYYMMDDHH>_<typeOfLevel>-<level>.grib`. A full cycle is about **15.9 GB** (13 Dec 2026 12 UTC run). Single files run from about 18 MB (`unknown/`) to about 168 MB (pressure-level `w`), and 2 m temperature is about 129 MB.

---

## Notes
- **Licence: dataset card vs. open data catalog.** The MeteoHub dataset card for `WRF` (the chain in `/nwp/WRF/`) gives **CC BY 4.0**, attributed to ItaliaMeteo-CIMA-LaMMA. The CKAN record `previsioni-meteorologiche-modello-wrf` on dati.agenziaitaliameteo.it gives **CC BY-SA**. Its text, however, describes CIMA's two configurations (`WRF_OL` and `WRF_DA_ITA`), whose own MeteoHub cards also say **CC BY-SA 4.0**, attributed to CIMA alone. The likeliest reading is that the CKAN record was written for the CIMA datasets (it was created in February 2025) and was never updated for the ItaliaMeteo chain. That reading is **not confirmed (TBD)**. Users who want to be safe can credit ItaliaMeteo, CIMA and LaMMA, and treat share-alike as possible until ItaliaMeteo clarifies.
- **Related CIMA datasets on MeteoHub (not catalogued).** MeteoHub lists `WRF_OL` ("WRF at 1.5 km, run by CIMA Foundation – Italy area") and `WRF_DA_ITA` ("WRF at 2.5 km, run by CIMA Foundation, including assimilation of RADAR CAPPI data – Italy area"), both CC BY-SA 4.0. They have no raw `/nwp/` directory and can only be reached through the extraction service, and listing their fields needs a login. Whether they are still updated, and whether `WRF_OL` is simply an older label for this chain, is **TBD**. Both can be checked with the existing MeteoHub account before deciding whether they need entries or Systems Not in the Catalog notes.
- **Not the LaMMA WRF.** LaMMA also runs its own WRF-ARW over Italy at **3 km**, driven by ECMWF IFS, four times daily. That is a different chain and is not distributed here.
- **GRIB origin keys are misleading.** All files carry `centre = kwbc` (NCEP, Washington) with `generatingProcessIdentifier = 116`, which are the stock values of the WRF post-processor (UPP). Don't use them to identify where the data came from, and don't filter on them when this data is mixed with real NCEP output.
- **Precipitation is a run total.** `tp` is accumulated from the start of the run (`stepRange` 0-1, 0-2, … 0-72; `typeOfStatisticalProcessing = 1`). That is the opposite of [MOLOCH-AIM](./moloch-aim.md) on the same server, which uses hourly accumulations. Difference consecutive steps for hourly totals.
- **`10si/` holds a maximum, not an instant.** The directory is named `10si`, but its contents are `max_10si`, the time-maximum 10 m wind speed over each hour (`stepRange` 0-1, 1-2, … 71-72).
- **Empty evaporation field.** `unknown/WRF_*_surface-0.grib` holds evaporation (`0-1-6`, accumulated), which eccodes can't name, so the producer's split-by-shortName tooling files it under `unknown/`. Every message in it is fully masked (bitmap present, no valid points at steps 0-1, 0-24 or 0-72). That was observed on the 13 Dec 2026 12 UTC run, and whether it is always empty is TBD.
- **Parameter index doesn't match the directories.** `WRF_shortname_parameter_index.txt` (last changed 24 Feb 2026) uses names that differ from the directories: `blh` → `hpbl/`, `max10_10si` → `10si/`, `sdswrf`/`sdlwrf`/`suswrf`/`sulwrf` → `dswrf/`/`dlwrf/`/`uswrf/`/`ulwrf/`. It also leaves out `sst/`. Go by the directory listing.
- **Short rolling archive.** The raw archive held only the latest **four cycles (two days)** on 13 Dec 2026. Cycles also land late: the 00 UTC run was posted about 09:35 UTC and the 12 UTC run about 20:35 UTC. Anyone who needs continuity should download cycles as they appear. Older runs may still be reachable through the extraction service (TBD).
- **Lineage.** CIMA has supplied 1.5 km and data-assimilation WRF output over Italy to the Civil Protection Department and ARPA Liguria since 2018. Its 2018 open-loop setup used YSU PBL, RRTMG radiation, the RUC land surface model, and New Simplified Arakawa–Schubert convection on the 13.5 km outer domain only, with 50 vertical levels. How much of that carries over to this chain is **TBD**.
- **Ecosystem.** It runs alongside [ICON-2I](./icon-2i.md) (ItaliaMeteo's primary national NWP), [ICON-2I-RUC](./icon-2i-ruc.md) and [MOLOCH-AIM](./moloch-aim.md) on MeteoHub, and shares its 1.5 km nominal resolution and 72 h range with MOLOCH-AIM.

---

## Recent version history
- **Since 2018:** CIMA supplies 1.5 km WRF forecasts over Italy (open loop, 00 UTC to 48 h, GFS-driven) to the Civil Protection Department for operational use.
- **Date TBD:** the ItaliaMeteo / CIMA / LaMMA operational chain (1.5 km, 00 and 12 UTC to 72 h) is published on MeteoHub as dataset `WRF`. The parameter index file in the raw archive dates from 24 Feb 2026, and the MeteoHub news page (items from late July 2026 on) has no WRF announcement.

---

## Official documentation
- MeteoHub raw archive: https://meteohub.agenziaitaliameteo.it/nwp/WRF/
- MeteoHub datasets and licences: https://meteohub.agenziaitaliameteo.it/app/datasets · https://meteohub.agenziaitaliameteo.it/app/license
- ItaliaMeteo open data catalog record: https://dati.agenziaitaliameteo.it/dataset/previsioni-meteorologiche-modello-wrf
- CIMA WRF configurations (Dewetra wiki): https://mydewiki.cimafoundation.org/it/myDW3/Dewetra3/Previsioni/WRF_Italia_OL
- Apicella et al. (2021), WRF evaluation over Italy for 2018 (CIMA configurations): https://link.springer.com/article/10.1007/s42865-021-00032-x
- WRF model (NCAR): https://www2.mmm.ucar.edu/wrf/users/
