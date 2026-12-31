<p align="center"><img src="assets/banner.svg" width="100%" alt="Education: 16,049 API endpoints for AI agents. agentpopulation.com."></p>

# Education API endpoints

**16,049 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 1,384 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Education_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 1,000 rows; the `part` files hold all 16,049.

Selection rule: rows whose title contains one of these words: `education, educational`; rows of organisations tagged `coursework-org` and rows with test, draft or copy titles are left out.

## What "passed" means

Between 2026-12-16 and 2026-12-26 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Education_API_Endpoints_AgentPopulation_part01.csv.gz` | 16,049 |
| `data/Education_API_Endpoints_AgentPopulation_Sample.csv` | 1,000 |
| `data/Education_API_Services_AgentPopulation.csv` | 1,384 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| api.uis.unesco.org | api.uis.unesco.org | 3,420 |
| data.ssb.no | data.ssb.no | 1,706 |
| Virginia Tech (ArcGIS Online) | services2.arcgis.com | 604 |
| api.scb.se | api.scb.se | 557 |
| pxweb.stat.si | pxweb.stat.si | 508 |
| andmed.stat.ee | andmed.stat.ee | 336 |
| statfin.stat.fi | statfin.stat.fi | 319 |
| malegislature.gov | malegislature.gov | 256 |
| www.data.va.gov | www.data.va.gov | 233 |
| fohm-app.folkhalsomyndigheten.se | fohm-app.folkhalsomyndigheten.se | 228 |

## Examples

- [Texas Special Education Students with Visual Impairments Registration Summary](https://data.texas.gov/resource/29u6-7amc.json?$limit=5) · data.texas.gov · 2026-12-16
- [LER14: HOUSEHOLDS BY EDUCATIONAL LEVEL OF THE HEAD OF THE HOUSEHOLD (REFERENCE P](https://andmed.stat.ee/api/v1/en/stat/Lepetatud_tabelid/Sotsiaalelu.%20Arhiiv/Leibkonnad.%20%20Arhiiv/LER14.PX) · andmed.stat.ee · 2026-12-16
- [Educational Premises](https://services-eu1.arcgis.com/QZAGIh5sxgti26x6/arcgis/rest/services/Educational_Premises/FeatureServer/0/query?where=1%3D1&outFields=*&resultRecordCount=5&f=json) · ArcGIS organization QZAGIh5sxgti26x6 · 2026-12-20
- [07949: Credits awarded by universities and colleges, by sex, immigration categor](https://data.ssb.no/api/v0/en/table/in/in12/eksuvh/SBMENU4152/StudPoeng4) · data.ssb.no · 2026-12-25
- [UNESCO UIS Score on greening education in environment and sustainability](https://api.uis.unesco.org/api/public/data/indicators?indicator=SGE.ENVSUST&start=2023&end=2023) · api.uis.unesco.org · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 15,233, xml 419, csv 271, geojson 126.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [13M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
