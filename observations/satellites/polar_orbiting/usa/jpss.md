# JPSS (Joint Polar Satellite System)

## What this is
The Joint Polar Satellite System (JPSS) is NOAA's series of polar-orbiting weather satellites in the early-afternoon sun-synchronous orbit, providing twice-daily global coverage of atmospheric, oceanic, and terrestrial conditions. The constellation now consists of two operational satellites — NOAA-21 (primary) and NOAA-20 (secondary) — flying in the same orbit and delivering VIIRS imagery for most of the globe at least four times per day, with mid- and high-latitude locations sensed substantially more often through swath overlap. The former tertiary satellite, Suomi NPP, was retired: NOAA stopped delivering its data on 2 November 2026 (15:40 UTC) and began lowering its orbit on 1 December 2026 for a controlled reentry over the South Pacific, planned through about 12 December 2026.

JPSS observations are foundational inputs to numerical weather prediction worldwide. ATMS microwave soundings and CrIS hyperspectral infrared soundings provide the bulk of the satellite data assimilated into operational global NWP models including GFS, IFS, GEM, and others; VIIRS imagery supports nowcasting, fire detection, and aerosol monitoring. JPSS-4 (to become NOAA-22 in orbit) is the next follow-on spacecraft, with JPSS-3 held in storage for a later launch.

NOAA distributes JPSS data openly via AWS through per-satellite S3 buckets, plus a separate development bucket. This is the most data-intensive of the AWS-hosted weather satellite feeds — the constellation generates several terabytes per day across all four instruments.

---

## Who operates it
- **Operator:** NOAA / NESDIS (with NASA as development partner)
- **Country / region:** United States
- **Spacecraft built by:** Ball Aerospace (Suomi NPP, NOAA-20); Northrop Grumman / Orbital ATK (NOAA-21, JPSS-3, JPSS-4)
- **International data-sharing agreements:** EUMETSAT, JAXA, and others provide reciprocal data access

---

## Constellation status

| Satellite | Role | Launched | Notes |
|---|---|---|---|
| NOAA-21 | Primary | November 10, 2022 | Promoted to primary in early 2024; formerly JPSS-2 |
| NOAA-20 | Secondary | November 18, 2017 | Formerly JPSS-1 |
| Suomi NPP | Retired | October 28, 2011 | Originally a NASA/NOAA technology pathfinder; primary 2014–2018. CrIS ended operational use 23 December 2025; all data delivery ceased 2 November 2026; deorbit from 1 December 2026 (reentry planned about 12 December 2026) |
| JPSS-4 | Upcoming | Planned September 1, 2027 | Next to launch; to be renamed NOAA-22 in orbit; will add the Libera energy-budget instrument |
| JPSS-3 | Upcoming | Planned late 2032 | In long-term storage after construction |

NOAA-21 and NOAA-20 fly in the same sun-synchronous orbit at ~824 km altitude, crossing the equator at 13:30 local solar time (ascending node), separated in phase so that their overpasses are staggered. Two satellites give users at least four VIIRS overpasses globally per day, with substantially more frequent observation at mid- and high latitudes due to swath overlap. (The six-per-day figure and "16–20 times per day over parts of Alaska" quoted for the three-satellite constellation no longer apply; current figures TBD.)

---

## Instruments (per spacecraft)

Both operational satellites carry the same core four instruments (as did the retired Suomi NPP). NOAA-21 omits the CERES energy-budget instrument that flies on NOAA-20 (and flew on Suomi NPP).

### VIIRS (Visible Infrared Imaging Radiometer Suite)
- **Type:** Multispectral imager
- **Channels:** 22 bands (16 moderate-resolution "M-bands", 5 imagery "I-bands", 1 Day-Night Band)
- **Spatial resolution:** 750 m (M-bands), 375 m (I-bands), 750 m (Day-Night Band)
- **Spectral range:** 0.4 to 12.5 µm
- **Swath:** ~3000 km
- **Distinctive capability:** The Day-Night Band detects very low light levels — moonlit clouds, city lights, fires, lightning, gas flares — at near-constant resolution across the swath

### CrIS (Cross-track Infrared Sounder)
- **Type:** Hyperspectral infrared sounder
- **Channels:** 2,211 spectral channels in three bands (longwave, midwave, shortwave IR)
- **Spectral range:** 3.92 to 15.38 µm
- **Spatial resolution:** ~14 km at nadir
- **Use:** Vertical temperature and water vapor profiles assimilated into operational NWP models

### ATMS (Advanced Technology Microwave Sounder)
- **Type:** Cross-track microwave radiometer
- **Channels:** 22 (temperature and humidity sounding, plus surface and precipitation channels)
- **Spectral range:** 23 to 183 GHz
- **Spatial resolution:** 16–75 km depending on channel
- **Use:** All-weather temperature and humidity sounding (sees through clouds); a primary input to global NWP data assimilation

### OMPS (Ozone Mapping and Profiler Suite)
- **Type:** UV/visible spectrometer suite
- **Components:** Nadir Mapper, Nadir Profiler, Limb Profiler (NOAA-21 only among the operational satellites; also flew on Suomi NPP)
- **Spectral range:** 250–380 nm
- **Use:** Total column ozone, ozone profiles, sulfur dioxide, volcanic ash detection

### CERES (Clouds and Earth's Radiant Energy System)
- **On:** NOAA-20 (not NOAA-21); also flew on the retired Suomi NPP
- **Type:** Broadband scanning radiometer
- **Use:** Earth radiation budget — reflected shortwave and emitted longwave fluxes

### Libera
- **On:** JPSS-4 (future)
- **Type:** Successor energy-budget instrument
- **Use:** Continues the CERES-class measurement record with improved capabilities

---

## Data products
- **Level 1 (SDR — Sensor Data Records):** Calibrated radiances from all instruments
- **Level 2 (EDR — Environmental Data Records):**
  - VIIRS: Cloud properties, sea surface temperature, land surface temperature, vegetation indices, active fires, aerosol optical depth, true-color imagery, snow cover, ice concentration, ocean color
  - CrIS / NUCAPS: Atmospheric temperature and moisture profiles, trace gases
  - ATMS: Microwave temperature and humidity sounding products
  - OMPS: Total column ozone, ozone profiles, SO₂, volcanic ash
- **Near-real-time products:** Active fire detection, flood mapping, blended hydrological products
- **Direct-broadcast data:** Available via X-band downlink to local antennas (HRD — High Rate Data)

---

## Data availability
- **Is the data free?** Yes
- **Is the data downloadable?** Yes
- **Access tier:** Open S3 (no account, no registration)
- **Data formats:** NetCDF-4 and HDF5
- **Primary access (AWS Open Data, all in `us-east-1`):**
  - NOAA-21: `s3://noaa-nesdis-n21-pds/` — https://noaa-nesdis-n21-pds.s3.amazonaws.com/index.html
  - NOAA-20: `s3://noaa-nesdis-n20-pds/` — https://noaa-nesdis-n20-pds.s3.amazonaws.com/index.html
  - Suomi NPP (archive only): `s3://noaa-nesdis-snpp-pds/` — https://noaa-nesdis-snpp-pds.s3.amazonaws.com/index.html. No new data since 2 November 2026 (last VIIRS granule 15:34 UTC); CrIS-FS-SDR ends 23 December 2025. The bucket has no NUCAPS products. Verified by bucket listing, December 2026.
  - JPSS Development bucket: `s3://noaa-jpss/` — https://noaa-jpss.s3.amazonaws.com/index.html
  - CLI example: `aws s3 ls --no-sign-request s3://noaa-nesdis-n21-pds/`
- **New-data notifications (SNS, Lambda/SQS only):**
  - `arn:aws:sns:us-east-1:709902155096:NewNOAA21Object`
  - `arn:aws:sns:us-east-1:709902155096:NewNOAA20Object`
  - `arn:aws:sns:us-east-1:709902155096:NewSNPPObject` (no new objects since Suomi NPP data delivery ended)
  - `arn:aws:sns:us-east-1:709902155096:NewJPSSObject`
- **Full-archive search:** NOAA CLASS — https://www.aev.class.noaa.gov/
- **Direct-broadcast data:** Locally received via X-band antennas; processing tools available through the Community Satellite Processing Package (CSPP) at SSEC/Wisconsin
- **Licence:** NOAA public domain — open use, attribution requested, no implied endorsement

---

## Successor
JPSS-4 and JPSS-3 are direct continuations of the constellation. JPSS-4 launches next, with a planned launch date of 1 September 2027 (per NESDIS, May 2026). It will be renamed NOAA-22 in orbit and adds the Libera energy-budget instrument alongside the four standard JPSS instruments. JPSS-3 has been built in a similar configuration but is in long-term storage, with launch planned for late 2032.

The longer-term successor architecture beyond JPSS-4 has not been finalized publicly.

---

## Notes
- **Operational role rotation matters.** The primary satellite gets first-priority data processing and spacecraft maneuver scheduling. Pre-2024 operational data is in the Suomi NPP and NOAA-20 buckets; post-2024 primary data is in NOAA-21. Long-term studies should be aware that "operational primary" has shifted across all three buckets over time.
- **Sub-orbit coordination.** Phasing the satellites along the shared orbit is a deliberate operational design: it minimizes observation gaps and provides redundancy if one satellite has an outage. With Suomi NPP gone, only NOAA-21 and NOAA-20 share this until JPSS-4 launches.
- **Suomi NPP retirement.** Designed for a 5-year mission, Suomi NPP served for 15 years. NOAA announced on 3 August 2026 that data delivery would end; the cutoff slipped from 1 November to 2 November 2026 (a weekday) and to 15:40 UTC. Its CrIS had already ended operational use on 23 December 2025. The historical archive remains on AWS and through NOAA CLASS / NASA Earthdata. NOAA and NASA direct former Suomi NPP users to the equivalent NOAA-21 and NOAA-20 products.
- **VIIRS vs MODIS.** VIIRS is the operational successor to NASA's MODIS (Aqua/Terra), with broadly similar spectral coverage but improved spatial resolution, near-constant ground sampling across the swath, and a unique Day-Night Band. The two instruments are sometimes treated as a continuous record for climate applications.
- **For decoded imagery:** RAMMB/CIRA SLIDER, NASA Worldview, and the JPSS Data Explorer (https://coliveir-aer.github.io/jpss-data-explorer/) provide quicklook visualization. The NASA SPoRT VIIRS product page is particularly useful for fire and convection applications.
- **Python tooling:** The JPSS NODD GitHub organization (https://github.com/jpss-nodd) provides scripts and notebooks for downloading and working with JPSS data on AWS.

---

## Official documentation
- JPSS program: https://www.jpss.noaa.gov/
- NESDIS JPSS overview: https://www.nesdis.noaa.gov/our-satellites/currently-flying/joint-polar-satellite-system
- AWS Open Data registry: https://registry.opendata.aws/noaa-jpss/
- NODD documentation: https://github.com/NOAA-Big-Data-Program/bdp-data-docs/tree/main/JPSS
- JPSS spacecraft status: https://www.ospo.noaa.gov/operations/jpss/status.html
- JPSS training resources: https://www.jpss.noaa.gov/training_resources.html
