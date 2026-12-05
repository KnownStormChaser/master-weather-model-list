# <REANALYSIS NAME>

## What this reanalysis is
<Plain-language description: what the reanalysis reconstructs (atmosphere, land surface, near-surface/precipitation, ocean, atmospheric composition), over what period, and for what main purpose (general-purpose, climate monitoring, regional/high-resolution, energy, hydrology). State up front whether it is global or regional, and whether it is a full-input reanalysis (conventional + satellite observations), a conventional-observation-only reanalysis, or a surface reanalysis. If it has a common short name or generation label (e.g., ERA5, JRA-3Q, CORe), introduce it here.>

---

## Who runs it
- **Organization:** <Agency / operator>
- **Country / region:** <Country or multi-national org>
- **Programme (optional):** <e.g., Copernicus Climate Change Service (C3S), NOAA NODD — where the reanalysis is produced or distributed under a larger framework>

---

## What area it covers
- **Coverage:** <Global / Region name>
- **Domain details (optional):** <bounds / delivered grid / notable notes, e.g., CORDEX EUR-11 domain>

---

## Basic details
- **Reanalysis type:** <Full-input / Conventional-observation-only / Surface reanalysis> — <deterministic / ensemble / both>
- **Component:** <Atmosphere / Land / Ocean / Atmospheric composition — or several, e.g., "atmosphere with coupled land surface">
- **Generation / version:** <e.g., ERA5 (5th ECMWF generation) / CaSR v3.2>
- **Period covered:** <start – present / start – end date of current release> (TBD)
- **Extension:** <Ongoing, toward the present / Periodic releases / Production in progress (back-extension under way)>
- **Update cadence and latency:** <e.g., daily, ~5 days behind real time / monthly, ~3 months behind / yearly releases> (TBD)
- **Preliminary vs final data:** <e.g., ERA5T preliminary data replaced by final ERA5 after 2–3 months / no preliminary stream / all data labelled preliminary> (TBD)
- **Horizontal resolution / grid:** <e.g., 0.25° regular lat-lon (native TL639 / ~31 km) / 6 km rotated lat-lon / R3B07 icosahedral> (TBD)
- **Vertical levels:** <model levels, pressure levels, height levels actually distributed> (TBD)
- **Temporal output resolution:** <e.g., hourly / 3-hourly / 6-hourly> (TBD)
- **Output aggregation levels:** <which are actually distributed: hourly, daily, monthly means> (TBD)
- **Ensemble (optional):** <members and resolution of any distributed ensemble, e.g., 10-member EDA at half resolution; omit if none> (TBD)

---

## Production system
- **Forecast model:** <model + cycle/version, e.g., IFS Cy41r2 / GFS-based / ICON / COSMO / GEM> (TBD)
- **Data assimilation:** <e.g., 4D-Var / hybrid 4D-EnVar / EnKF / LETKF / nudging; assimilation window and cycle length> (TBD)
- **Observations assimilated:** <conventional, satellite radiances, AMVs, GNSS-RO, surface stations, precipitation gauges, etc. — note deliberate exclusions, e.g., no satellite radiances> (TBD)
- **Lateral boundary conditions (regional only):** <driving global reanalysis, e.g., ERA5> (TBD)
- **SST / sea ice forcing:** <dataset(s) used> (TBD)
- **Land surface (optional):** <scheme / offline analysis, e.g., CaPA precipitation analysis, CaLDAS> (TBD)

---

## Production streams and discontinuities
<Reanalyses are often produced in several parallel streams that are joined afterwards, and their quality changes with the observing system. Record what the operator documents.>
- **Production streams:** <number of streams, their periods, and overlap/spin-up handling — or "single stream"> (TBD)
- **Known breaks or inhomogeneities:** <e.g., a stream join, a satellite introduced, a reprocessed period, a corrected interval> (TBD)
- **Reprocessing / corrections:** <periods that were rerun or replaced, e.g., ERA5.1 for 2000–2006> (TBD)

---

## What it provides
Reanalysis outputs such as:
- surface and near-surface fields (temperature, humidity, wind, pressure)
- precipitation and snow
- radiation and cloud fields
- upper-air fields on pressure or model levels
- land surface fields (soil moisture, soil temperature, snow water equivalent) (optional)
- uncertainty estimates or ensemble spread (optional, if distributed)
- <add notable specialty variables or derived products, e.g., hub-height wind for energy use>

---

## Data availability
- **Is the data free?** Yes / No / Partial
- **License:** <e.g., CC BY 4.0 / Public domain (U.S. government work; CC0-equivalent) / Open Government Licence – Canada / Copernicus licence (registration and licence acceptance required)> (note attribution or share-alike obligations if applicable; TBD)
- **Is the data downloadable?** Yes / No
- **Data formats:** <GRIB / GRIB2 / NetCDF / Zarr> (include compression notes if relevant)
- **Official download location:**  
  <URL>
- **Access route notes (optional):** <e.g., CDS API request limits; NOMADS recent window vs cloud full archive; free login needed for NCAR GDEX or NASA Earthdata; parameters released on request>

---

## Relationship to other entries
<Reanalyses sit in families. Use relative links to entries in this repository; name systems that are not catalogued without implying a complete list.>
- **Predecessor (optional):** <earlier generation and whether it is still distributed, e.g., COSMO-REA6 (discontinued 2019, not catalogued)>
- **Successor (optional):** <announced or in-production replacement>
- **Driving or input reanalysis (optional):** <for regional or surface reanalyses, e.g., driven by ERA5>
- **Operational forecast sibling (optional):** <the forecast system sharing the same model core, e.g., [IFS](../../../models/...)>

---

## Notes
- <Strengths, intended uses, and known weaknesses documented by the operator or in evaluation papers.>
- <If the public data is a subset of the full reanalysis (selected parameters, fewer levels), note it.>
- <Distinguish the reanalysis from co-located operational analyses or historical model-only simulations from the same operator, which are out of scope.>
- <Anything else: grid quirks, accumulation conventions, file layout, changes in distribution.>

---

## Recent version history (optional)
<Include if the reanalysis has had version releases, reprocessed periods, or distribution changes worth tracking (e.g., CaSR v2.1 → v3.1 → v3.2). Otherwise omit.>

---

## Official documentation
- <URL>
- <URL>
