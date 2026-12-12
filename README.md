# master-weather-model-list

This repository is a **simple, human-readable catalog of publicly available forecast models and the observational data that feeds them**.

Its primary focus is **numerical weather prediction (NWP) and related atmospheric forecast systems** whose data can be **freely downloaded** by anyone. It also includes a smaller catalog of **operational observation systems with openly distributed raw data — weather satellites and radar networks** — since these are foundational inputs to the models documented here, and a catalog of **actively maintained reanalyses** for users who need consistent historical gridded data.

The goal is to make it easy to discover:
- which forecast models exist
- who produces them
- what regions they cover
- where their data can be downloaded
- and which weather satellites and radar networks provide raw data that can be freely accessed
- which reanalyses provide a freely downloadable gridded record of past weather

No meteorology background is required to use this repository.

---

## What this repository includes
- **Numerical Weather Prediction (NWP) models** (deterministic)
- **Ensemble forecast models** (global and regional)
- **Nowcasting systems** (0–6 h prediction by observation extrapolation, seamless extrapolation–NWP blending, or machine learning)
- **Wave forecast models** (deterministic and ensemble)
- **Ocean physics models** (temperature, salinity, currents, sea level, sea ice — distinct from wave models)
- **Storm surge and coastal water level models** (deterministic and ensemble)
- **Tropical cyclone / hurricane models**
- **Air quality and atmospheric composition models** (deterministic and ensemble)
- **Hydrological models** (river discharge, runoff, and flood forecasting)
- **Fire danger models** (fire danger indices and fire behaviour)
- **Space weather models** (Earth-referenced ionosphere, thermosphere, aurora, and ground-level geomagnetic effects)
- **Long-range forecast systems** (sub-seasonal, seasonal, and interannual prediction)
- **AI-based and hybrid physics–AI forecast systems**
- **Operational weather satellites** with openly distributed raw data (Level 1 calibrated radiances, Level 2 retrievals)
- **Operational weather radar networks and composites** with openly distributed gridded data (e.g., reflectivity mosaics and radar-derived precipitation estimation); rendered radar imagery and viewer-only web loops remain out of scope
- **Reanalyses** that are still actively maintained by their operator (see *A note on reanalyses* below)
- **Free and publicly downloadable data**, including:
  - Data with no account required (e.g., NOAA NOMADS, AWS Open Data buckets)
  - Data requiring free registration or a free API key (e.g., EUMETSAT Data Store, KNMI Data Platform, Météo-France public API)
  - Data distributed under free open licenses (e.g., Creative Commons Attribution 4.0, Etalab Open Licence, Copernicus Marine Service licence, NOAA public domain)
- Models provided by government, publicly funded, or military institutions that distribute output openly
- **Global**, **regional**, **coastal**, and **storm-centered** forecast systems
- **Experimental and pre-operational systems** that are publicly distributed by their operating agency. These are clearly labelled as experimental in their entries (see [`STATUS.md`](./STATUS.md) for the current list)
- A separate companion list of **model software you can run yourself**, kept apart from the catalog of model output (see [`RUN_YOUR_OWN_MODEL.md`](./RUN_YOUR_OWN_MODEL.md))

---

## What this repository does NOT include
- Models, satellite data, or radar data behind paywalls, commercial licensing, or usage-fee structures
- Data that requires approval gates, vetted-user programs, or commercial-use restrictions beyond simple registration
- Models or observation systems that only provide maps or viewers without downloadable data — including nowcasting products distributed only as web radar loops, and rendered radar imagery or tile services (e.g. RIDGE-style viewers) where no gridded feed is offered
- Research-only or one-off model runs that are not distributed by an operating agency
- **Superseded or discontinued reanalyses whose record starts no earlier than the current reanalysis** (e.g., JRA-55, which starts in 1958 while its successor JRA-3Q starts in 1947) — see *A note on reanalyses* for the one exception
- **Other historical-only datasets** that are not reanalyses: model-only retrospective simulations (e.g., the National Water Model retrospective, GloFAS historical runs), reforecasts/hindcasts distributed as standalone datasets, and real-time operational analyses (e.g., the CFSv2 `cdas.*` analysis)
- Commercial weather satellites and Earth observation missions outside the operational weather/atmospheric scope
- **Sun-referenced space weather models** — heliospheric systems such as WSA-Enlil grid a spherical volume in heliocentric coordinates from roughly 0.1 to 2 AU, in which Earth is a single moving point. Only Earth-referenced terrestrial-effect models are documented, under `models/space_weather_models/`

A note on free registration: some operators (notably EUMETSAT and KNMI) require a free account to download data. These are not paywalls — there is no fee, no approval gate, and no commercial-use restriction. Entries clearly note when registration is required so users know what to expect.

A note on reanalyses: a reanalysis reruns a fixed, modern forecast model and data assimilation system over past decades, assimilating the historical observations, to produce a consistent gridded record of past weather. Only **true reanalyses** — products that assimilate observations — are included, and normally only while they are **still supported**: the current generation is being extended toward the present or is the operator's current release. When an operator replaces a reanalysis with a new generation, the older one is removed, **unless its record starts earlier than the current one's**. In that case it is the only source for those early years, so it stays listed and its entry is flagged as no longer extended. For example, COSMO-REA6 (1995–2019) stays listed because its successor COSMO-R6G2 starts in 2002, while JRA-55 (from 1958) is excluded because JRA-3Q starts in 1947. Where a retired reanalysis has no direct successor, it is compared with the same operator's current reanalysis. Only the start date counts: a retired reanalysis that starts at the same time as, or later than, the current one is excluded even if its record ends at a different time. The same access and licence rules apply as for the rest of the repository. Reanalyses live in their own top-level `reanalyses/` folder, separate from the forecast models under `models/`.

A note on experimental systems: some entries document systems their operators explicitly label as experimental. These are included when the operating agency distributes the data through an operational or near-operational channel (e.g., ECCC's MSC datamart, NOAA NOMADS). Pure research code, one-off runs, and systems without ongoing public distribution are not included.

---

## Repository structure

Forecast models are organized by:
- **Model type** (weather, ensemble, nowcasting, wave, storm surge, ocean, tropical cyclone, air quality, hydrological, fire danger, space weather, long-range)
- **Geographic scope** (global vs regional)
- **Country or organization of origin**

> **Ensembles are filed by phenomenon, not by ensemble status.** Wave, storm surge, and
> air quality ensembles live alongside their deterministic siblings under
> `models/wave_models/`, `models/storm_surge_models/`, and `models/air_quality_models/`,
> cross-linked in both directions. `models/ensemble_models/` is reserved for ensembles of
> the atmospheric *state* itself — GEFS, IFS ENS, ICON-EPS and similar.

> **Seasonal forecasts are filed by phenomenon too, not by forecast range.** A seasonal
> river discharge or fire danger forecast is an impact model driven by a long-range
> atmospheric system, standing in the same relation to that system as a wave model does to
> its driving NWP model. These live under `models/hydrological_models/` and
> `models/fire_danger_models/` beside their medium-range siblings, cross-linked upstream to
> the driving system's entry. `models/long_range_models/` is reserved for long-range forecasts
> of the atmospheric or coupled *state* itself, including downscalings of it.

Each model has its own file describing:
- what the model is
- who runs it
- what area it covers
- basic resolution and update information
- where to download the data

- **Satellites** (`observations/satellites/`) — organized by **orbit type** (geostationary vs polar-orbiting) and **country or organization of origin**. Each entry covers a constellation or series (e.g., GOES-R Series rather than separate GOES-16 and GOES-19 entries).
- **Radar** (`observations/radar/`) — operational weather-radar networks and composites, organized by **country or organization of origin**. Each entry covers a network or composite product (e.g., MRMS, OPERA) rather than individual radars.

- **Reanalyses** (`reanalyses/`) — organized by **component** (atmosphere first; land, ocean, and atmospheric composition folders are added as entries arrive), then **geographic scope** (global vs regional), then **country or organization of origin**, mirroring the `models/` layout.

These observation and reanalysis entries follow the same general format as the model entries. See [`observations/satellites/README.md`](./observations/satellites/README.md) for the index of documented satellite systems.

---

## Finding models by topic

In addition to the directory structure, several index files make specific slices easier to discover:

- [`AI_MODELS.md`](./AI_MODELS.md) — index of all AI-based and hybrid physics–AI forecast systems documented in the repository, organized by how AI is used (standalone deterministic, standalone ensemble, hybrid, input-consumer)
- [`STATUS.md`](./STATUS.md) — tracker for upcoming implementations, scheduled retirements, experimental systems, version upgrades, and format changes
- [`COPERNICUS.md`](./COPERNICUS.md) — index of all products distributed through the Copernicus programme, spanning the Marine Service, Atmosphere Monitoring Service, Climate Change Service, and Emergency Management Service, organized by operator and coverage
- [`UFS.md`](./UFS.md) — index of all NOAA models that are part of, being consolidated into, or being retired by the Unified Forecast System, with the full programme context and rollout sequencing
- [`RUN_YOUR_OWN_MODEL.md`](./RUN_YOUR_OWN_MODEL.md) — companion list of actively maintained, freely downloadable weather, ocean, wave, climate and AI model code you can run yourself, from a single PC to a supercomputer, with licence, hardware and starting-data notes for each
- [`models/long_range_models/README.md`](./models/long_range_models/README.md) — index of sub-seasonal, seasonal and interannual systems, including the sub-seasonal runs of medium-range ensembles (GEFS, GEPS) documented in other folders
- [`observations/satellites/README.md`](./observations/satellites/README.md) — index of operational weather satellites with openly downloadable raw data, with quick-reference tables for access tiers
- [`observations/radar/README.md`](./observations/radar/README.md) — index of operational weather-radar networks and composites with openly downloadable gridded data, with quick-reference tables for access tiers and endpoints

These exist because the country-and-type directory structure doesn't surface every useful view on its own. Users arriving with "show me all the AI models" or "what's being retired this year" or "which satellites have no-account-needed S3 access" or "what can I run on my own computer" can go straight to the relevant index.

---

## Why this exists

Information about forecast models, weather satellites, and radar networks is often:
- scattered across many websites
- written for experts only
- difficult to compare or discover

This repository aims to provide a **clear, neutral, and beginner-friendly index** of what is publicly available.

---

## Supporting this project

This repository is maintained as independent research. Everything stays free and openly accessible — no paywalls, accounts, ads, or affiliate links.

If you've found the catalog useful in your work or research, you can optionally support ongoing maintenance through any of the following:

- [GitHub Sponsors](https://github.com/sponsors/KnownStormChaser)
- [Ko-fi](https://ko-fi.com/knownstormchaser)
- [Buy Me a Coffee](https://buymeacoffee.com/sebastianpd)
- [Liberapay](https://liberapay.com/KnownStormChaser)

Sponsorship helps support the time this takes: tracking operational changes, verifying sources, documenting upgrades and retirements, and adding new systems as they become publicly available. Even small contributions are meaningful and appreciated — but the catalog will always be free for everyone.

---

## Disclaimer

This repository is for **information and discovery only**.
Always consult the official provider's documentation for:
- data usage terms
- licensing
- operational or safety-critical use

---

## A note on accuracy

I try to document each entry as accurately as possible based on
official product user manuals, technical documentation, agency publications, and
peer-reviewed references. However, **information in this repository may be
incomplete, out of date, or inaccurate.** This is particularly true for:

- Systems with limited English-language documentation
- Systems operated by agencies that do not publish detailed technical
  specifications publicly
- Recent operational upgrades that may not yet be reflected in published
  documentation
- Data distribution details (access URLs, file formats, update schedules) that
  change without announcement
- Operational role assignments for satellite constellations, which rotate over
  time as new spacecraft commission and older ones retire

Operational forecast and observation systems evolve continuously. Resolution changes,
physics upgrades, ensemble size changes, instrument decommissioning, and
distribution channel changes can happen with little public notice, and the gap
between documented and operational configurations can be months or years for
some systems.

If you spot an error, know of a more recent version of a model's documentation,
or have corrections to contribute, please see the [Contributions](#contributions)
section — corrections and updates are genuinely welcome and are the main way this
catalogue stays useful over time.

---

## Contributions

Corrections, additions, and improvements are welcome.

If you add a model, satellite, or radar entry, please ensure:
- the data is genuinely free and downloadable (free registration is acceptable; paywalls and approval gates are not)
- links point to official sources
- descriptions remain simple, factual, and non-promotional
- the entry uses one of the templates in [`templates/`](./templates/) as a starting point
