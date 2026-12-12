# Geospace (SWMF — SWPC Operational Magnetosphere Model)

## What this model is
Geospace is NOAA's operational physics-based model of the Earth's magnetosphere. It simulates how the solar wind drives currents in near-Earth space and the upper atmosphere, and from those currents it calculates the disturbance to the magnetic field at ground level. The quantity a user retrieves from this catalog's in-scope stream is the **ground magnetic perturbation (delta-B)** in nanotesla, the north, east and downward departures from the normal field on a global 5° grid, about 40–45 minutes ahead. Power grid operators use it to judge whether a storm is likely to induce currents in their region.

The model is a configuration of the University of Michigan's Space Weather Modeling Framework (SWMF), which couples several separate component models (see *Basic details*).

---

## Who runs it
- **Organization:** NOAA Space Weather Prediction Center (SWPC), run on NCEP's operational computers and distributed through NOMADS
- **Country / region:** United States
- **Model origin:** University of Michigan (SWMF, BATS-R-US and RIM) and Rice University (Rice Convection Model)

---

## Scope qualification

- **Reference body:** **Earth.** The model's working domain is the magnetosphere around Earth, and its ground output is on a geographic latitude/longitude grid covering the whole planet. Solar wind enters only as an upstream boundary condition measured at L1; no heliospheric volume is computed or distributed.
- **Forecast or specification:** **Short-lead forecast.** The lead comes from the solar wind's travel time between L1 and Earth: the model runs as far ahead as the time-shifted solar wind input reaches. Verified 2026-12-12: at 05:43 UTC, the last time-shifted solar wind record in `IMF.dat` was stamped 06:27, and the newest ground grid (valid 06:24) had been posted at 05:41, a lead of about **43 minutes** beyond its posting time. Earlier the same morning, at 05:36 UTC the newest grid was valid for 06:17. SWPC's product page gives no fixed lead time and says it depends on solar wind speed.

---

## What area it covers
- **Coverage:** Global
- **Altitude or vertical extent:** The in-scope output is ground level only. The model itself covers the magnetosphere from an inner boundary at 2.5 Earth radii outward; the gap between there and the ionosphere (about 1 Earth radius) is bridged by calculating currents rather than simulating them directly.
- **Latitude limits (verified):** The ground grid runs from **85°S to 85°N**; the poles themselves are not included.

---

## Basic details
- **Model type:** Physics-based (coupled MHD, ionospheric electrodynamics, ring-current and radiation belt components)
- **Core model:** SWMF, coupling four components, as listed in the run's `PARAM.in`:
  - **GM** — BATS-R-US magnetohydrodynamic model of the global magnetosphere (University of Michigan)
  - **IE** — Ridley Ionosphere Model (RIM), ionospheric electrodynamics (University of Michigan)
  - **IM** — Rice Convection Model (RCM), inner magnetosphere and ring current (Rice University)
  - **RB** — a radiation belt component. SWPC's product page doesn't mention it; it appears only in the run configuration (TBD which model).
- **Forecast length:** About 40–45 minutes ahead of real time, set by the solar wind's travel time from L1 (see *Scope qualification*)
- **Update frequency / cycles (verified):** Runs continuously rather than in fixed cycles. A run normally spans 6 hours (360 one-minute output times) and a new run starts when the previous one ends, but start times drift and runs can be cut short. On 2026-12-06 there were twelve runs, several only a few minutes long, while 2026-12-09 had four full 6-hour runs. SWPC's v1.5 notes say gaps in solar wind data of 15 minutes to 2 hours trigger a warm restart and longer gaps a cold restart (see *Version history*), which probably explains the irregular days (TBD).
- **Posting cadence (verified):** New files land in batches about every 5 minutes (listing times 05:11, 05:16, 05:21 … 05:41 UTC on 2026-12-12).
- **Temporal output resolution (verified):** **1 minute** for the ground grid (`DtSaveMagGrid` 60 s in `PARAM.in`)

---

## Reference frame and grid geometry
- **Horizontal coordinate system (verified):** Geographic latitude and longitude (`TypeCoordMagGrid GEO` in `PARAM.in`; the file header reads "Magnetometer grid (GEO)"). Longitude 0 to 355 east; latitude −85 to +85.
- **Grid dimensions (verified):** **72 × 35** = 2,520 points
- **Horizontal resolution (verified):** **5° × 5°**
- **Point order (verified):** Longitude varies fastest. The first row is longitude 0 at 85°S, then 5°E at 85°S, and so on, ending with 355°E at 85°N.
- **Vertical coordinate:** None for the ground grid
- **Conversion requirements:** None. The ground grid is already geographic. The model's internal simulation runs in GSM coordinates (`#COORDINATES GSM`), but that applies only to the magnetospheric cuts (see *Notes*), not to the ground grid.
- **Simulation grid (documentation):** about 1.9 million cells in v2.0, up from about 1 million in earlier versions

---

## Drivers and inputs
- **Solar wind input (verified):** Real-time L1 solar wind, already time-shifted to Earth, read from `IMF.dat` and re-read as it updates (`#SOLARWINDFILE` and `#REFRESHSOLARWINDFILE` in `PARAM.in`). The file holds magnetic field, velocity, density and temperature in GSM coordinates. Which spacecraft supplies the data and how it is propagated aren't stated on SWPC's product page (TBD).
- **Geomagnetic and solar indices used:** F10.7, which sets the ionosphere's conductance (111.0 in the 2026-12-12 run's `PARAM.in`)
- **Assimilated observations:** None. The model isn't adjusted toward ground magnetometer measurements.
- **Upstream model dependency:** None. No heliospheric model is involved.

---

## What it provides

**Ground effects (in scope, gridded)**
The `mag_grid` files hold 15 fields at every grid point, all in nanotesla, in north-east-down components:
- `dBn`, `dBe`, `dBd` — total ground magnetic perturbation
- `dBnMhd`, `dBeMhd`, `dBdMhd` — the part from magnetospheric currents
- `dBnFac`, `dBeFac`, `dBdFac` — the part from field-aligned currents in the gap region
- `dBnHal`, `dBeHal`, `dBdHal` — the part from ionospheric Hall currents
- `dBnPed`, `dBePed`, `dBdPed` — the part from ionospheric Pedersen currents

The four contributions add up to the total, which makes it possible to see which current system drives the disturbance in each place.

**Auroral and magnetospheric indices (point data, out of scope by themselves)**
- `geoindex` files carry model-estimated Kp and regional K values, plus the AE family (AL, AU, AE, AO), once per minute. Kp is computed over a 180-minute window. These are time series, not grids.

---

## Data availability
- **Is the data free?** Yes. Anonymous, no registration.
- **License:** U.S. Government work, public domain
- **Registration required:** No
- **Is the data downloadable?** Yes
- **Output geometry (verified):** Gridded field, a complete regular 5° mesh
- **Data formats (verified):** Plain text (SWMF's own ASCII format), about 756 KB per file, one file per minute. Each file starts with a 4-line header:
  1. a title line: `Magnetometer grid (GEO) [deg] dB (North-East-Down) [nT]`
  2. step count, elapsed simulation time in seconds, and counts of dimensions, parameters and variables (`0  3.42E+03  2  0 15` in the 06:17 file)
  3. the grid size (`72  35`)
  4. column names
  
  Then 2,520 rows of 17 columns: longitude, latitude and the 15 fields listed above.
- **File naming (verified):** `mag_grid_<RUN>_<VALID>.txt`, both as `YYYYMMDDTHHMM`. The second time is the valid time. The first labels the run; it doesn't match the run's simulation start (the 0435 run started at 05:20 UTC per its log), and may mark when its solar wind input began (TBD).
- **Retention (verified):** A rolling **7 days** of daily folders (`swmf.YYYYMMDD/`), Dec 6–12 on 2026-12-12. SWPC's product page says the last 48 hours, which is out of date. NCEI's SWPC model archive does not hold Geospace output (its model folders are D-RAP, ENLIL, GloTEC and US-TEC, as listed on 2026-12-11).
- **Official download location:**
  https://nomads.ncep.noaa.gov/pub/data/nccf/com/swmf/prod/
- **Path to the ground grids:** `swmf.YYYYMMDD/GM/IO2/mag_grid_*.txt`

> **Verification status.** The file structure, grid size and order, fields, coordinate system, output cadence, posting cadence, lead time, run pattern and retention were all checked against the live NOMADS server on 2026-12-12, by decoding a `mag_grid` file and reading the run's `PARAM.in`, log and `IMF.dat`. The version history and model components come from SWPC's product page. The radiation belt component's identity, the solar wind spacecraft and the meaning of the run label are marked TBD.

---

## Notes

- **NOMADS needs HTTP/1.1.** On 2026-12-12, `curl` over HTTP/2 failed against this directory with an invalid `content-length` header error. Forcing `--http1.1` fixed it.

- **Valid times are ahead of the clock, and later files can replace earlier ones.** Because the model keeps running whenever new solar wind data arrive, the newest valid times are always in the future. When a new run starts, it covers times the previous run may already have covered, so the same valid time can exist under two run labels. Use the run label to pick the latest one.

- **Files are only in the day folder of their run.** A run that starts late in the UT day continues writing into that day's folder after midnight; on 2026-12-12 the folder held files from both the 2026-12-11 22:38 run (281 files) and the 2026-12-12 04:35 run.

- **Other files in the same folder, out of scope:**
  - `mag_stations_*` — the same perturbations at individual magnetometer station locations (point data)
  - `geoindex_*` — Kp and AE indices (time series)
  - `y0_*`, `z0_*` — binary cuts through the simulated magnetosphere in GSM coordinates (plasma density, flow, field, pressure, currents). These are gridded but in space coordinates, not over Earth's surface.
  - `lcb_*`, `shl_*` — further magnetospheric outputs (TBD contents)
  - `RB/plots/*.fls` — output from the radiation belt component (TBD contents)
  - `log_*`, `PARAM_SR.txt` — run logs and settings

- **SWPC's maps are rendered from this grid.** The Ground Magnetic Perturbation Maps product (North America, global and polar views, with the previous two hours shown in animations) and the Geomagnetic Activity Plot both display this model's output. They are images and are not catalogued separately.

- **The ground field is calculated, not simulated directly.** SWPC notes that the model computes currents and derives the ground perturbation from them, and calls these maps the first generation of products from the model.

- **Relationship to other entries.** [OVATION Prime](./ovation-prime.md) is SWPC's other short-lead forecast driven by L1 solar wind and has a similar lead time; the two are separate models, not configurations of one system. [WAM-IPE](./wam-ipe.md) also forecasts Earth's upper atmosphere, but has a longer lead and is driven by indices rather than by Geospace. SWPC's real-time geoelectric field maps use magnetometer measurements, not Geospace output.

- **AI relationship.** None identified.

---

## Recent version history
- **v2.0 — January 25, 2021:** The simulation grid grew from about 1 million to 1.9 million cells; better auroral oval; new tail composition settings for the Dst estimate; new method for estimating Kp.
- **v1.5 — November 8, 2017:** Minor physics improvements, new output parameters, move to a Cray computer. Allowed a warm restart after solar wind data gaps of 15 minutes to 2 hours; longer gaps trigger a cold restart, which takes 2–3 hours to settle.
- **v1.0 — October 2016:** First operational version.

---

## Official documentation
- Ground Magnetic Perturbation Maps: https://www.spaceweather.gov/products/geospace-ground-magnetic-perturbation-maps
- SWPC models list: https://www.spaceweather.gov/models
- NOMADS output: https://nomads.ncep.noaa.gov/pub/data/nccf/com/swmf/prod/
- SWMF (University of Michigan): https://github.com/SWMFsoftware

### Contacts
- SWPC customer support: SWPC.CustomerSupport@noaa.gov
