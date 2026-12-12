# Long-Range Models

This folder holds the catalog's **long-range forecast systems**: sub-seasonal, seasonal and interannual forecasts of the atmospheric or coupled *state*, including statistical downscalings of them. Medium-range systems that also produce long-range output are filed elsewhere.

Several medium-range ensembles run some of their cycles out to a month or more. GEFS goes to 35 days at 00 UTC, and GEPS goes to 39 days on Mondays and Thursdays. These are extensions of the same system, not separate models, so each one is documented once, in its main entry under `ensemble_models/`, and not again here. This README lists the entries in this folder and points to the sub-seasonal output kept elsewhere, so the long range can be browsed from one place.

---

## Entries in this folder

### Single-centre systems

| Model | Operator | Range | Issued | Coverage |
|---|---|---|---|---|
| [BESM](./global/brazil/besm-cptec.md) | CPTEC / INPE | Seasonal to interannual (~13 months) | Daily | Global |
| [CanSIPS](./global/canada/cansips.md) | ECCC | Seasonal to interannual (12 months), 40 members from two models | Monthly | Global |
| [CFSv2](./global/usa/cfsv2.md) | NOAA / NCEP | Sub-seasonal to seasonal: 9-month control run, plus perturbed members to one season (00 UTC) or 45 days (06/12/18 UTC) | 4× daily | Global |
| [SEAS5](./global/eu/seas5.md) | ECMWF | Seasonal (7 months), 13 months in the annual configuration | Monthly | Global |

### Multi-model sets

| Model | Operator | Range | Issued | Contents |
|---|---|---|---|---|
| [APCC MME](./global/multi-national/apcc-mme.md) | APEC Climate Center | Seasonal (3- and 6-month outlooks; individual systems 3–11 months) | Monthly | MME products plus individual-model data from Asia-Pacific and other centres |
| [C3S Seasonal](./global/multi-national/c3s-seasonal.md) | Copernicus (ECMWF) | Seasonal (~6–7 months) | Monthly | Nine coupled systems on a common grid |
| [NMME](./global/multi-national/nmme.md) | NOAA / CPC | Seasonal (12 months) | Monthly | North American models (CFSv2, the two CanSIPS models, NASA GEOS, NCAR) |
| [S2S](./global/multi-national/s2s.md) | ECMWF (WWRP/WCRP S2S archive) | Sub-seasonal (34–65 days) | Daily to weekly, by centre; 48 h or 1-week delay | Individual ensembles from 13 centres (12 active) on a common 1.5° grid, incl. the IFS sub-seasonal ensemble; 7 centres non-commercial (CC BY-NC 4.0) |
| [SubC](./global/multi-national/subc.md) | Subseasonal Consortium | Sub-seasonal (weeks 1–4; runs of ~32–45 days) | Weekly | GEPS, GEFS, CFSv2, FIM and other models, pooled at 1° |

### Regional downscalings

| Product | Operator | Driven by | Range | Coverage |
|---|---|---|---|---|
| [IDEAM NMME downscaling](./regional/colombia/ideam-nmme-downscaling.md) | IDEAM | NMME (statistical, CCA) | 6 months | Colombia, 0.05° |
| [ItaliaMeteo SEAS5 downscaling](./regional/italy/italiameteo-seas5-downscaling.md) | Agenzia ItaliaMeteo | SEAS5 (quantile mapping) | 4 months | Italy, 0.1° |

---

## Sub-seasonal output from entries in other folders

These systems run some of their cycles past the medium range. Configuration, file paths and parameter lists are in each entry; this table only shows which runs go long.

| System | Entry | Runs that go long | Length | Members | Notes |
|---|---|---|---|---|---|
| GEFS | [ensemble_models/global/usa/gefs.md](../ensemble_models/global/usa/gefs.md) | 00 UTC, daily | **35 days** (840 h) | 31 (all members, mean and spread) | 06/12/18 UTC stop at 16 days. Full fields at 0.5° only. [GEFS-Wave](../wave_models/global/usa/gefs-wave.md) stays at 16 days. |
| GEPS | [ensemble_models/global/canada/geps.md](../ensemble_models/global/canada/geps.md#raw--the-39-day-extension) | 00 UTC, **Monday and Thursday** | **39 days** (936 h) | 21 | Raw members only, with a reduced 75-parameter set after 384 h. The `products/` tree stops at 384 h, so sub-seasonal probabilities must be computed by the user. |

Checked 2026-12-12: the GEFS 2026-12-11 00 UTC run had `f840` files and the 06 UTC run did not; GEPS reached `936/` on the Thursday 2026-12-10 00 UTC run and stopped at `384/` on 2026-12-11.

**Related, in this folder:** CFSv2's perturbed 06/12/18 UTC members run to exactly 45 days, which makes them a sub-seasonal source too (2026-12-11 06 UTC member `02` ends at +45 days, checked 2026-12-12). SubC also pools GEFS, GEPS and CFSv2 every week at 1°, and [S2S](./global/multi-national/s2s.md) carries GEPS and CFSv2 (but not GEFS) at 1.5°, for anyone who wants them on a common grid without processing the native files.

### The IFS sub-seasonal ensemble

ECMWF's 101-member, 46-day sub-seasonal ensemble (daily at 00 UTC, ~32 km) is a separate system from the medium-range [IFS ENS](../ensemble_models/global/eu/ifs-ens.md#sub-seasonal-extended-range-ensemble--separate-system), and it has no entry of its own. It isn't on the ECMWF open data server: the 0.25° `ifs/` tree holds only `enfo` and `oper` (checked 2026-12-12). The free route is the [S2S](./global/multi-national/s2s.md) database, which has all 101 members to 46 days, but regridded to 1.5°, with a reduced parameter set and a 48-hour delay (CC BY 4.0 plus ECMWF's Terms of Use; free ECMWF account). The same system drives [GloFAS Sub-seasonal](../hydrological_models/global/eu/cems-glofas-subseasonal.md) from day 16 to day 46.

---

## Long-range forecasts of other phenomena

Under the catalog's [filing rule](../../README.md#repository-structure), seasonal and sub-seasonal forecasts of rivers, fire danger and similar phenomena go in that phenomenon's folder, cross-linked to the system that drives them.

| Product | Entry | Range | Driven by |
|---|---|---|---|
| GloFAS Sub-seasonal | [hydrological_models/global/eu/cems-glofas-subseasonal.md](../hydrological_models/global/eu/cems-glofas-subseasonal.md) | 46 days | IFS ENS (days 1–15), IFS sub-seasonal ensemble (days 16–46) |
| GloFAS Seasonal | [hydrological_models/global/eu/cems-glofas-seasonal.md](../hydrological_models/global/eu/cems-glofas-seasonal.md) | 215 days | [SEAS5](./global/eu/seas5.md) |
| EFAS Seasonal | [hydrological_models/regional/eu/efas-seasonal.md](../hydrological_models/regional/eu/efas-seasonal.md) | 215 days | [SEAS5](./global/eu/seas5.md) |
| CEMS Fire Seasonal | [fire_danger_models/global/eu/cems-fire-seasonal.md](../fire_danger_models/global/eu/cems-fire-seasonal.md) | 215 days | [SEAS5](./global/eu/seas5.md) (updates suspended since November 16, 2026; see [STATUS.md](../../STATUS.md)) |
| National Water Model, long range | [hydrological_models/regional/usa/nwm.md](../hydrological_models/regional/usa/nwm.md) | 30 days (CONUS) | [CFSv2](./global/usa/cfsv2.md) members |
