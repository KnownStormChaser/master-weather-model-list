# IMGW-PIB Radar (Poland — POLRAD: National Composites, Single-Site Products & RainGRS)

## What this is
IMGW-PIB publishes the output of Poland's national weather-radar network, **POLRAD**, through its public data portal (`danepubliczne.imgw.pl`). This entry covers three families:
- the **national composites** (reflectivity CAPPI, column-maximum reflectivity, echo tops, surface rain intensity from single-pol and dual-pol algorithms, and a hail-probability field);
- **single-site products** from each of the ten radars (reflectivity PPI and pseudo-CAPPI, radial-velocity pseudo-CAPPI, rain intensity, echo tops and polarimetric column maxima);
- **RainGRS**, IMGW's hourly multi-source precipitation analysis.

The composites and single-site products are ODIM HDF5, every 5 minutes, with no account. The composites also have a **daily archive going back to 2010**, which is unusually deep for an open national radar feed.

RainGRS is **not raw radar**: it merges telemetric rain gauges, the radar composite and Meteosat satellite estimates. It is included here for the same reason ČHMÚ's MERGE product is included in the [ČHMÚ entry](../czechia/chmi-radar.md). Note that it is distributed as an ESRI ASCII grid (see *Scope note*).

> **Live-verified 2026-12-09** against the operational (`Dane operacyjne`) and archive (`Dane archiwalne`) trees. Fields marked **(verified)** were read from ODIM HDF5 attributes, file listings or downloaded archive tars rather than taken from documentation. Sampled files: one file of every composite and of every single-site product type (all 10 sites for the PPI and polarimetric maximum products), twelve consecutive SRI composites, one RainGRS grid, and archived CAPPI/SRI day tars from 2010, 2012, 2014, 2016, 2018, 2019, 2021, 2023, 2024 and 2025.

---

## Who operates it
- **Operator:** Instytut Meteorologii i Gospodarki Wodnej – Państwowy Instytut Badawczy (IMGW-PIB), Hydrological and Meteorological Measurement and Observation Network Centre (radar network); Centre of Meteorological Modelling (RainGRS)
- **Country / region:** Poland
- **Data distributor:** IMGW-PIB public data portal, `danepubliczne.imgw.pl` (mirrored at `dane.imgw.pl`)
- **Network name:** POLRAD

---

## Network composition
POLRAD is a **ten-radar C-band network**. It was built in 2004 with eight Gematronik (now Leonardo Germany) Doppler radars, modernized in 2009–2015, and modernized again from 2020 with World Bank financing. That last round added a new station at Użranki and brought dual polarization to the whole network; Brzuchania's new dual-pol radar was installed in early 2024. **All ten radars now deliver polarimetric products (verified):** every site publishes ZDR, RhoHV and KDP column maxima.

| Site | Code | Latitude | Longitude | Antenna height (m) | ODIM `source` |
|---|---|---|---|---|---|
| Brzuchania | `brz` | 50.3942 N | 20.0832 E | 434 | `WMO:12514` |
| Gdańsk | `gdy` | 54.5009 N | 18.2718 E | 261 | `WMO:12141` |
| Góra Świętej Anny | `gsa` | 50.4639 N | 18.1532 E | 433 | `WMO:12514` |
| Legionowo | `leg` | 52.4052 N | 20.9611 E | 122 | `WMO:12514` |
| Pastewnik | `pas` | 50.8925 N | 16.0395 E | 691 | `WMO:12514` |
| Poznań | `poz` | 52.4133 N | 16.7970 E | 123 | `WMO:12331` |
| Ramża | `ram` | 50.1513 N | 18.7251 E | 357 | `WMO:12514` |
| Rzeszów | `rze` | 50.1141 N | 22.0370 E | 241 | `WMO:12579` |
| Świdwin | `swi` | 53.7958 N | 15.8368 E | 146 | `WMO:12220` |
| Użranki | `uzr` | 53.8557 N | 21.4123 E | 237 | `WMO:12276` |

*(Positions, heights and source codes verified from the ODIM `/where` and `/what` groups. Wavelength 5.30–5.32 cm, beamwidth 0.94–1.00°, processed with Leonardo Rainbow 5 software, `sw_version` 5.63.11.)*

**Flag:** five different radars (Brzuchania, Góra Świętej Anny, Legionowo, Pastewnik, Ramża) carry the **same** `source = WMO:12514`, so the ODIM source attribute cannot identify the site. Use the `/how/system` attribute (e.g. `GSA`) or the directory name instead.

RainGRS additionally uses IMGW's telemetric rain-gauge network and Meteosat satellite precipitation estimates (see *Products*).

---

## Products

### National composites — every 5 minutes (verified)
All composites use an **azimuthal equidistant** projection centred on 52.3469 N, 19.0926 E (`+proj=aeqd +lon_0=19.0926 +lat_0=52.3469 +ellps=sphere`), ODIM `object = COMP`, built from all ten radars (`/how/nodes` lists `BRZ … UZR`).

| Directory | ODIM product / quantity | Grid | Encoding | Notes |
|---|---|---|---|---|
| `COMPO_CAPPI.comp.cappi` | CAPPI / `DBZH` | 900 × 900, ~1.0 km | uint8, gain 0.502, offset −32 dBZ | CAPPI height not encoded in the file (TBD) |
| `COMPO_CMAX_250.comp.cmax` | MAX / `DBZH` | 900 × 900, ~1.0 km | uint8, same scaling | column-maximum reflectivity |
| `COMPO_ZHAIL.comp.zhail` | ZHAIL / `PROB` | 900 × 900, ~1.0 km | uint8, gain 0.395 | hail probability (%) |
| `COMPO_SRI.comp.sri` | PCAPPI / `RATE` | 800 × 800, ~1.16 km | float32, mm h⁻¹ | Surface Rain Intensity |
| `HVD_COMPO_DPSRI.comp.sri` | PCAPPI / `RATE` | 800 × 800, ~1.16 km | float32, mm h⁻¹ | dual-pol rain intensity; **a distinct field** (differed from SRI at ~4 % of pixels, up to 5.7 mm h⁻¹, in the sampled time step) |
| `HVD_COMPO_EHT.comp.eht` | ETOP / `HGHT` | 800 × 800, ~1.16 km | uint8, gain 0.0771 km | echo-top height |

The composites are published in **two portal folders**:
- **`POLCOMP`** (`/Oper/Polrad/Produkty/POLCOMP/`) holds CAPPI, CMAX, SRI and ZHAIL. Each time step comes as the native Rainbow 5 product file (XML header plus binary payload, e.g. `…dBZ.cmax`), an ODIM HDF5 copy (`.h5`), two rendered PNGs and a thumbnail. About 3 days are kept (873 time steps when checked).
- **`HVD`** (`/Oper/Polrad/Produkty/HVD/`) holds the ODIM HDF5 only, for CAPPI, CMAX, SRI, DPSRI and EHT, kept for about 25 h. **The HVD CAPPI and SRI files are byte-identical to the POLCOMP `.h5` files** (same MD5). DPSRI and EHT exist only under HVD, and ZHAIL only under POLCOMP.

### Single-site products — every 5 minutes (verified)
Each of the ten radars has seven product directories, `HVD_<site>_<product>`. Every product is a **Cartesian image** (ODIM `object = IMAGE`) on an azimuthal equidistant grid centred on the radar. **The number in each directory name is the product's range in km, not a height.**

| Directory suffix | ODIM product / quantity | Grid | Notes |
|---|---|---|---|
| `0_5.ppi` | PPI / `DBZH` | 400 × 400, 1 km (200 km range) | 0.5° elevation reflectivity |
| `compo_pcz.cappi` | PCAPPI / `DBZH` | 400 × 400, 1 km | pseudo-CAPPI at 1000 m |
| `125.cappi` | PCAPPI / **`VRADH`** | 500 × 500, **0.5 km** (125 km range) | **radial-velocity** pseudo-CAPPI at 1500 m, not reflectivity |
| `200.dpsri` | PCAPPI / `RATE` | 400 × 400, 1 km | dual-pol rain intensity, float32 mm h⁻¹ |
| `200_leads.sri` | PCAPPI / `RATE` | 400 × 400, 1 km | rain intensity, apparently for IMGW's LEADS system (by its name); **pixel-for-pixel equal to `200.dpsri`** in the sampled time step (TBD whether always) |
| `200_etz.eht` | ETOP / `HGHT` | 400 × 400, 1 km | echo-top height |
| `250.max` | MAX / `ZDR`, `RhoHV`, `KDP` (+ `PhiDP` at Ramża) | 500 × 500, 1 km (250 km range) | **one file per polarimetric quantity per time step**, 500–18,000 m layer |

**Not distributed:** raw polar volumes (sweeps of reflectivity, velocity and dual-pol moments in radar coordinates). Unlike the [ČHMÚ](../czechia/chmi-radar.md), [SHMÚ](../slovakia/shmu-radar.md) or [DMI](../denmark/dmi-radar.md) feeds, POLRAD's open single-site data are gridded products only.

### Precipitation analysis — RainGRS, hourly (verified)
- **Directory:** `/Oper/Nowcasting/rain_grs/grs_60_asc/`
- **Content:** 60-minute precipitation accumulation (mm) from IMGW's RainGRS system, which merges telemetric rain gauges, the POLRAD composite and Meteosat estimates by quality-weighted conditional merging
- **Format:** ESRI ASCII grid (`.asc`), 900 columns × 800 rows, 1 km cells, header `xllcorner 50000`, `yllcorner 30000`, `NODATA_value -999.00`; about 3.6 MB per file
- **Projection:** **not stated in the file** (no `.prj`). It is the Polish national grid **PUWG-1992, EPSG:2180**, with row 0 at the north. This was verified by mapping the mean of twelve 5-minute SRI composites for the same hour onto the grid: the correlation is 0.64 at zero offset and falls to 0.35–0.55 with 5–20 km shifts.
- **Coverage:** the whole 900 × 800 km rectangle is filled, with no missing-value cells in the sample, including areas well beyond radar range
- **Naming:** `<YYYYMMDDhhmm>_acc0060_grs.asc`, stamped with the end of the hour (inferred from the radar comparison above)
- **Retention:** about 30 hours (30 files when checked); no archive on the portal

---

## Data availability
- **Is the data free?** Yes, no account.
- **Is the data downloadable?** Yes.
- **Access tier:** Open (no account).
- **Data formats:** ODIM HDF5 (`Conventions = ODIM_H5/V2_3`) for composites and single-site products. POLCOMP also carries the native Rainbow 5 product files and PNG renderings. RainGRS is an ESRI ASCII grid.
- **Update cadence:** 5 minutes (composites and single-site products); 60 minutes (RainGRS). The newest composite was about 5 minutes old when checked.
- **Primary access:** the portal's datastore, plain HTTPS.
  - Browse: https://danepubliczne.imgw.pl/pl/datastore (`Dane operacyjne` / `Dane archiwalne` tabs)
  - File URL pattern: `https://danepubliczne.imgw.pl/{pl|en}/datastore/getfiledown/Oper/Polrad/Produkty/<HVD|POLCOMP>/<product-directory>/<file>`, e.g. `…/Oper/Polrad/Produkty/HVD/HVD_COMPO_SRI.comp.sri/2026120919050000dBR.sri.h5`
  - Directory listings: `POST /{pl|en}/datastore/getFilesList` with `productType=oper` (or `arch`) and `path=/Oper/Polrad/Produkty/...`. The response is an HTML fragment of `getfiledown` links. `getProductList` returns the product catalogue.
  - File naming: `<YYYYMMDDhhmmss><NN><quantity>.<product>[.h5]`, e.g. `2026120919100600dBZ.ppi.h5` (scan at 19:10:06). `<NN>` is a two-digit sequence suffix, normally `00`. Some directories also hold `01` duplicates (Ramża's DPSRI and polarimetric maxima), so de-duplicate on the timestamp.
- **New-data notifications:** none.
- **Other mirrors:** the same paths on `https://dane.imgw.pl/datastore/getfiledown/...` (no language prefix), which serves an identical catalogue. The radar data also reach the [OPERA](../eu/opera-composite.md) pan-European composite.
- **Archive depth:**
  - **Live:** about 25 h (HVD folders) or 3 days (POLCOMP folders, and some single-site folders such as Użranki's pseudo-CAPPI)
  - **Long-term (verified):** daily `.tar` files for the four POLCOMP composites:

    | Composite | Archive starts | Days present (to 2026-12-06) |
    |---|---|---|
    | CAPPI | 1 January 2010 | 5,628 |
    | SRI | 1 January 2010 | 5,599 |
    | ZHAIL | 15 May 2012 | 4,802 |
    | CMAX | 10 July 2012 | 4,770 |

    Gaps of a week or more: 10 March – 14 April 2010 (CAPPI and SRI), **1 February – 31 December 2013**, 13 September – 30 November 2015, 14 January – 21 February 2018. A few dozen shorter gaps exist. No archive exists for DPSRI, EHT, the single-site products or RainGRS.
  - **Archive URL pattern:** `…/getfiledown/Arch/Polrad/Produkty/POLCOMP/<product-directory>/<YYYY>/<MM>/<product-directory>_<YYYY-MM-DD>.tar`. **Naming exceptions:** SRI tars up to 13 January 2018 are named `COMPO_SRI.comp_<date>.tar`; a few CAPPI tars use `COMPO_CAPPI.comp_<date>.tar` or `COMPO_CAPPI.comp.cappi.cappi_<date>.tar`; and a few days have an extra `…_<date>-Suplement.tar`. Always take names from the listing.
  - **Archive contents change over time:**
    - 10-minute steps (144 per day) until 2023, then **5-minute steps (288 per day) from the second half of 2023** (a December 2023 tar held 263 steps, a June 2024 tar 288).
    - **ODIM HDF5 copies are not present throughout.** They were absent in the 2010–2016 samples and in the June 2019 CAPPI tar, but present in the June 2018 SRI tar and in every CAPPI sample from 2021 on. Early years carry only the native Rainbow product plus PNG, which needs a Rainbow reader such as wradlib's.
    - 2023–2025 tars also include BUFR (`.buf`) copies of CAPPI.
    - A day tar is about 100 MB (2010–2016 CAPPI/SRI) to 290 MB (2025 CAPPI).
  - **Range requests are ignored**, so a tar can only be listed after downloading it.
- **Licence:** No named licence. The governing document is the portal's **Regulamin udostępniania danych**, grounded in the Polish Act of 11 August 2021 on open data and the re-use of public sector information and in **Commission Implementing Regulation (EU) 2023/138** on high-value datasets (weather radar is an HVD category; the `HVD_` prefix marks these products). §5 permits use of free data for private purposes and, for high-value data, **for any purpose**. **Attribution is mandatory and the wording is prescribed:** *"Źródłem pochodzenia danych jest Instytut Meteorologii i Gospodarki Wodnej – Państwowy Instytut Badawczy"*, plus, where the data have been processed, *"Dane Instytutu Meteorologii i Gospodarki Wodnej – Państwowego Instytutu Badawczego zostały przetworzone"*. These are the same terms as the [ALARO](../../../models/nwp_models/regional/poland/alaro-poland.md), [AROME](../../../models/nwp_models/regional/poland/arome-poland.md) and [COSMO](../../../models/nwp_models/regional/poland/cosmo-poland.md) entries.

---

## Scope note
- **RainGRS container.** This section normally requires a standard gridded binary container. RainGRS is an **ESRI ASCII grid**: plain text, but a standard GIS raster format (GDAL `AAIGrid`) with a georeferencing header and fixed row/column layout. It is not a delimited dump inside a JSON or XML wrapper, the case that keeps [CWA (Taiwan)](../README.md#whats-intentionally-missing-for-now) out. It is included here as a secondary product with that caveat; the missing `.prj` is the main practical drawback.
- **POLCOMP PNGs** sit in the same directories as the data and are **not** the data feed.

---

## Notes
- **Observation, not forecast.** Composites and single-site products are radar observations. RainGRS is a multi-sensor analysis (gauges + radar + satellite), not raw radar. IMGW's precipitation nowcasts (SEiNO) are not on the portal.
- **Relationship to NWP.** IMGW's COSMO-RUC rapid-update run assimilates radar surface rain intensity by latent heat nudging (OPERA SRI at present, with a planned move to 5/10-minute RainGRS-type composites). See [COSMO (Poland)](../../../models/nwp_models/regional/poland/cosmo-poland.md). The public [ALARO](../../../models/nwp_models/regional/poland/alaro-poland.md) and [AROME](../../../models/nwp_models/regional/poland/arome-poland.md) runs do not assimilate radar.
- **Data feed vs viewer.** The portal's front page, IMGW's Meteo app and the `CMM mapy` / PERUN lightning products are images, not this feed.
- **Composite grids differ by product.** CAPPI, CMAX and ZHAIL are 900 × 900 at ~1.0 km; SRI, DPSRI and EHT are 800 × 800 at ~1.16 km over a slightly smaller box (48.0–56.3 N, 12.9–26.6 E). Both use the same projection centre.
- **Single-site file names mislead.** `125.cappi` is radial velocity, not reflectivity; `250.max` holds several polarimetric maxima, not one; and the numbers are ranges in km. Read `/dataset1/what/quantity` and `/product` rather than trusting the directory name.
- **Geolocation of `250.max` files** is in `/dataset1/where` (four corner coordinates), not in the root `/where`, which holds only the radar position. Readers that only look at root `/where` will not find a grid.
- **Empty or unrelated catalogue items:** `COMPO_CAPPI.comp.cappi_buf` (a BUFR folder) and `acc group` were empty when checked. `Brzuchania 200_leads.sri` exists and is populated but is missing from the portal's product list (reach it by path).
- **Missing time steps** happen: single-site folders held 297–300 steps where ~300 were expected for the same window.

---

## Recent version history
- **Second half of 2023:** composite cadence 10 → 5 minutes (from the archive tars).
- **2020–2024:** POLRAD modernization (World Bank-financed): the new Użranki station, network-wide dual polarization, and Brzuchania's new dual-pol radar in early 2024. Legionowo was switched off on 16 May 2022 during the works.
- **2009–2015:** first modernization of the original network.
- **2004:** POLRAD (eight Gematronik radars) put into operational use.

---

## Official documentation
- IMGW-PIB public data portal (datastore): https://danepubliczne.imgw.pl/pl/datastore
- IMGW-PIB public data portal (successor host): https://dane.imgw.pl/datastore
- POLRAD network (IMGW Obserwator, *Modernization of the POLRAD network*, 2022): https://obserwator.imgw.pl/?p=10200
- ODIM HDF5 v2.3 specification (EUMETNET OPERA; the version these files declare): https://www.eumetnet.eu/wp-content/uploads/2019/01/ODIM_H5_v23.pdf

### Key references
- Jurczyk, A., Szturc, J., Otop, I., Ośródka, K., Struzik, P. (2020). *Quality-Based Combination of Multi-Source Precipitation Data.* Remote Sensing, 12(11), 1709. https://doi.org/10.3390/rs12111709 (RainGRS)
- Szturc, J., Jurczyk, A., Ośródka, K., Wyszogrodzki, A., Giszterowicz, M. (2018). *Precipitation estimation and nowcasting at IMGW-PIB (SEiNO system).* Meteorol. Hydrol. Water Manage., 6(1).
- Jurczyk, A., Ośródka, K., Szturc, J., Pasierb, M., Kurcz, A. (2023). *Long-term multi-source precipitation estimation with high resolution (RainGRS Clim).* Atmos. Meas. Tech., 16, 4067. https://doi.org/10.5194/amt-16-4067-2023
