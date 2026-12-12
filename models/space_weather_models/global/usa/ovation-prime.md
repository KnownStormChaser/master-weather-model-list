# OVATION Prime (SWPC Aurora Short-Term Forecast)

## What this model is
OVATION Prime is the model behind NOAA's short-term aurora forecast. It predicts where the aurora will be and how bright it will be, about an hour ahead, for both hemispheres. The quantity a user retrieves is a single integer per grid point, a measure of auroral intensity that SWPC also uses to estimate the chance of seeing the aurora (see *What it provides*).

OVATION (Oval Variation, Assessment, Tracking, Intensity, and Online Nowcasting) is an empirical model, not a physics model. It was built from years of satellite measurements of particles falling into the upper atmosphere, and it maps upstream solar wind conditions directly to an auroral pattern. The lead time comes from the solar wind's travel time between the L1 monitoring point and Earth, not from integrating a model forward.

---

## Who runs it
- **Organization:** NOAA Space Weather Prediction Center (SWPC)
- **Country / region:** United States
- **Model origin:** Developed by Patrick Newell and co-workers at the Johns Hopkins University Applied Physics Laboratory; the real-time version was built by NOAA (NCEI and SWPC).

---

## Scope qualification

- **Reference body:** **Earth.** The output is a global grid in geographic latitude and longitude covering both auroral zones. Solar wind enters only as upstream input measured at L1; no heliospheric volume is computed or distributed.
- **Forecast or specification:** **Short-lead forecast, with a fallback to zero lead.** The lead time is the solar wind's travel time from L1 to Earth, so it varies with solar wind speed. SWPC describes the product as a 30- to 90-minute forecast. Across all 275 runs on 2026-12-11 (00:00–22:50 UT), the hemispheric power table gave leads of **55 to 66 minutes**. The JSON grid itself always shows exactly 60 minutes, which is not the real lead (see *Notes*). When real-time solar wind data are missing or unreliable, SWPC drives the model with the current Kp index instead, and **the output then has no lead time at all.** Neither file was seen flagging this case (TBD: not observed during verification).

---

## What area it covers
- **Coverage:** Global grid; non-zero values are concentrated in the northern and southern auroral zones
- **Altitude or vertical extent:** Single layer (column-integrated auroral intensity; no vertical dimension)
- **Latitude limits:** None on the grid itself, which runs pole to pole. In the 2026-12-11 23:02 UT sample (quiet conditions), the main northern oval sat between about 55°N and 88°N. See *Notes* for low-level values elsewhere.

---

## Basic details
- **Model type:** Empirical
- **Core model:** OVATION Prime, in the version SWPC calls OVATION 2020
- **Forecast length:** One valid time per run, about 1 hour ahead (55–66 minutes measured on 2026-12-11; see *Scope qualification*)
- **Update frequency / cycles (verified):** A new run every **5 minutes**, on even 5-minute marks of UT (:00, :05, :10 …) by the hemispheric power table's observation times. Confirmed from the 2026-12-11 table (all 274 gaps were 5 minutes) and by polling the JSON file.
- **Publication latency (verified):** Under a minute. Polled 2026-12-11: the runs stamped 22:55, 23:00 and 23:05 UT in the table appeared in the JSON file by 22:56:44, 23:00:56 and 23:05:35.
- **Temporal output resolution:** One grid per run, so effectively 5 minutes, but only the latest grid is published (see *Data availability*).

---

## Reference frame and grid geometry
- **Horizontal coordinate system (verified):** Geographic longitude and latitude, integer degrees. Longitude runs **0 to 359** (east-positive, 0–360 convention); latitude runs **−90 to +90** inclusive.
- **Grid dimensions (verified):** **360 × 181** = 65,160 points, every point present in every file
- **Horizontal resolution (verified):** **1° × 1°**
- **Point order (verified):** Longitude-major. All 181 latitudes (−90 upward) for longitude 0, then all 181 for longitude 1, and so on. The flat list reshapes directly to a (360, 181) array indexed [lon, lat].
- **Vertical coordinate:** None
- **Conversion requirements:** None for placement on a map. The model works internally in geomagnetic coordinates, but the published grid is already in geographic coordinates. SWPC said the 2020 version uses an "improved geomagnetic field model" without naming it (TBD).

---

## Drivers and inputs
- **Solar wind input:** Real-time solar wind velocity and interplanetary magnetic field measured at the L1 point. The spacecraft feed currently used is not stated on the product page (TBD).
- **Geomagnetic and solar indices used:** Kp, but only as the fallback driver when solar wind data are unavailable or contaminated
- **Assimilated observations:** None. This is not a data-assimilative model.
- **Upstream model dependency:** None. No heliospheric model is involved.

---

## What it provides

**Auroral**
- `Aurora`: one integer per grid point. Observed range 0–16 in the samples decoded on 2026-12-11 (quiet geomagnetic conditions).

**What the number means.** SWPC's product page does not define the units. It describes the model as predicting auroral intensity and says a viewing probability can be derived by assuming a linear relationship to that intensity. The values are widely treated as the percent chance of seeing the aurora (Cartopy's gallery example describes them that way), and their 0-based integer range fits that reading. Treat them as a probability-style index rather than a calibrated physical quantity until SWPC documents the field (TBD).

**Companion product (point data, not in scope by itself):** a daily text table of **Hemispheric Power**, the total auroral energy input for each hemisphere in gigawatts, one row per run with the same observation and forecast times. It is useful for checking run cadence and lead time but is a scalar time series, not a grid.

---

## Data availability
- **Is the data free?** Yes. Anonymous, no registration, no API key.
- **License:** U.S. Government work, public domain. No SWPC-specific attribution terms were found on the product page (TBD).
- **Registration required:** No
- **Is the data downloadable?** Yes
- **Output geometry (verified):** Gridded field, a complete regular 1° mesh
- **Data formats (verified):** JSON, about 900 KB per file. The top-level object has five keys:
  - `Observation Time` — ISO 8601 UTC; always exactly 60 minutes before `Forecast Time` in the files checked, so not the true input time (see *Notes*)
  - `Forecast Time` — ISO 8601 UTC, the valid time of the grid
  - `Data Format` — the literal string `[Longitude, Latitude, Aurora]`
  - `type` — `MultiPoint`
  - `coordinates` — 65,160 `[lon, lat, value]` triplets, all integers
- **Retention (verified):** **Latest grid only.** The file is overwritten every 5 minutes, and no time-stamped JSON copies exist on the server: `ovation_aurora_latest.json` is the only OVATION file in `/json/`. NCEI does not archive the grid either: its SWPC model archive (`archive.data.noaa.gov/satellite-spaceweather/SWPC/Models/`) holds D-RAP, ENLIL, GloTEC and US-TEC, but no OVATION, as listed on 2026-12-11. Anyone needing a history must poll and save the file themselves.
- **Official download location:**
  https://services.swpc.noaa.gov/json/ovation_aurora_latest.json
- **Companion table:** https://services.swpc.noaa.gov/text/aurora-nowcast-hemi-power.txt (current UT day, 5-minute rows)

> **Verification status.** The file structure, grid size and order, value range, timestamps (including the JSON/table mismatch), run cadence, publication latency, lead-time range and retention were all checked against the live server on 2026-12-11, by decoding the JSON and polling it once a minute for about ten minutes and by parsing that day's hemispheric power table. The value units, the magnetic field model and the solar wind spacecraft rest on documentation or are marked TBD.

---

## Notes

- **The file is GeoJSON-shaped, but GeoJSON readers will misread it.** `type: MultiPoint` with a `coordinates` array is a valid GeoJSON geometry, so GIS tools will open it. But GeoJSON defines the third number in each position as **elevation**, so those tools will treat the aurora value as a height and show 65,160 points with no attribute. Parse it as plain JSON and reshape it to a grid instead.

- **Key on `Observation Time`, not on the HTTP Last-Modified header.** While polling on 2026-12-11, the server rewrote the file about every 1.5 minutes, but the content only changed every 5 minutes. A client that re-downloads on every Last-Modified change will fetch each run three or four times.

- **The JSON's `Observation Time` is not the real observation time.** For the same runs, the JSON and the hemispheric power table give identical forecast times but different observation times. Checked 2026-12-11 on four consecutive runs valid 23:47, 23:52, 23:57 and 00:02 UT: the table's observation times were 22:50, 22:55, 23:00 and 23:05 (a real lead of 57 minutes), while the JSON's were 22:47, 22:52, 22:57 and 23:02, exactly 60 minutes earlier each time. Over the full day the table's lead varied from 55 to 66 minutes while the JSON's stayed at 60 in every file checked. `Forecast Time − Observation Time` in the JSON therefore always gives 60 minutes and should not be used as the lead. To get the actual lead, match the JSON's `Forecast Time` to the same row in the hemispheric power table. The JSON's observation time also can't tell you when the run happened: a grid stamped 23:02 was published at 23:05:35.

- **SWPC's own labels for the lead time disagree.** The product page is titled "30 Minute Forecast" and describes 30 to 90 minutes. The hemispheric power table's header says each timestamp is "the valid time of a 30 minute forecast". The data showed 55–66 minutes on 2026-12-11.

- **Low-level values outside the auroral zones.** The 23:02 UT sample on 2026-12-11 had scattered values of 1 within about 10° of the equator (for example a run of points at 1°S from 240°E eastward), and values up to 8 over the whole south polar cap. The low-latitude values are probably background from the model's empirical fit rather than real aurora (TBD). A plotting threshold of a few units avoids drawing them.

- **Daylight is not masked.** The grid gives auroral intensity whether or not it is dark. SWPC's maps shade the sunlit side separately, and the aurora cannot be seen in daylight, so anyone turning the values into viewing chances needs to apply a day/night mask themselves.

- **Single operator, not a redistribution.** SWPC runs the model itself. The UK Met Office received the operational IDL code from SWPC in 2016 and converted it to Python; its aurora maps are rendered images and are not in scope.

- **The older text grid is gone.** Around 2017, SWPC offered the auroral grid as a text file (`aurora-nowcast-map.txt`). That path returned HTTP 404 on 2026-12-11. The JSON file is now the only gridded channel.

- **Rendered products are out of scope.** SWPC also publishes northern and southern hemisphere images (`latest.jpg`), 24-hour image loops listed in `products/animations/ovation_north_24h.json`, and the "viewline" maps for tonight and tomorrow night, which drive OVATION with the 3-day Kp forecast. All of these are images only.

- **Relationship to other entries.** [Geospace](./geospace.md) is SWPC's other short-lead forecast driven by L1 solar wind, with a similar lead time; the two are separate models. [WAM-IPE](./wam-ipe.md) uses northern and southern hemispheric power as inputs in its driver file. OVATION's hemispheric power table is a separate output stream, and the two are not formally linked as model and driver (TBD).

- **AI relationship.** None identified.

---

## Recent version history
- **OVATION 2020 — 2020:** NOAA SWPC implemented the new version of OVATION Prime into operations. It rests on the 2013 upgrade, uses an improved geomagnetic field model for more accurate auroral location, introduced the gridded JSON output, and was rewritten from IDL to Python.
- **2016:** SWPC shared the operational IDL code with the UK Met Office.
- **Early 2014:** OVATION moved to operations at SWPC.
- **2013:** Newell upgraded OVATION Prime to handle large storms. The original version, built on DMSP satellite data alone, was reliable only up to Kp 7; adding NASA TIMED/GUVI data extended it to Kp 8 and 9.
- **2011:** NOAA (NCEI and SWPC) built the real-time version.
- **2009:** Newell et al. developed the OVATION Prime model.

---

## Official documentation
- Product page: https://www.spaceweather.gov/products/aurora-30-minute-forecast
- SWPC news, improved aurora forecasts (OVATION 2020): https://www.spaceweather.gov/news/improved-aurora-forecasts-at-the-space-weather-prediction-center
- Aurora Dashboard (experimental): https://www.swpc.noaa.gov/communities/aurora-dashboard-experimental
- JSON directory: https://services.swpc.noaa.gov/json/
- Model reference: Newell, P. T., T. Sotirelis, and S. Wing (2009), Diffuse, monoenergetic, and broadband aurora: The global precipitation budget, *J. Geophys. Res.*, 114, A09207, doi:10.1029/2009JA014326

### Contacts
- SWPC customer support: SWPC.CustomerSupport@noaa.gov
