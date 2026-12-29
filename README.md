<p align="center"><img src="assets/banner.svg" width="100%" alt="Jordan: 598 API endpoints for AI agents. agentpopulation.com."></p>

# Jordan API endpoints

**598 API endpoints that answered a keyless GET with a data body in the December 2026 run.** From 1 services. Part of [AgentPopulation](https://agentpopulation.com).

> ⭐ **If this list saves you time, please star this repository.** Stars are how other builders find it.
>
> 📦 **Want more?** This is one pack of the [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) collection: every country, topic and service pack is listed there. Search millions more at [agentpopulation.com/apis](https://agentpopulation.com/apis).

## Use it in one minute

```python
import csv, urllib.request
rows = list(csv.DictReader(open("data/Jordan_API_Endpoints_AgentPopulation_Sample.csv", encoding="utf-8")))
print(len(rows), "endpoints in the sample")
print(urllib.request.urlopen(rows[0]["url"], timeout=30).read()[:300])
```

The sample file holds 598 rows; the `part` files hold all 598.

Selection rule: rows where `country` is `JO` (the country code of the host, or the region the ArcGIS Online organisation gives for itself).

## What "passed" means

Between 2026-12-25 and 2026-12-25 (IST), AgentPopulation sent one plain GET to each address, with no key or password, and got HTTP 2xx and a non-empty data body back (JSON, CSV, GeoJSON or XML). Error pages, error messages sent with HTTP 200 and empty results (for example a map layer with no records) are not in this pack; empty results are counted separately. This is a test result for that date, not a promise that the address answers today. Licences, terms, rate limits, accuracy and freshness were not reviewed.

## Files

| File | Rows |
|---|---:|
| `data/Jordan_API_Endpoints_AgentPopulation_part01.csv.gz` | 598 |
| `data/Jordan_API_Endpoints_AgentPopulation_Sample.csv` | 598 |
| `data/Jordan_API_Services_AgentPopulation.csv` | 1 |

Columns: `url, title, service, host, country, category, subcategory, format, tags, last_tested`. `tags` holds `no-key`, the format, and `coursework-org` where the organisation's name points to a school, college or university.

## Largest services in this pack

| Service | Host | Endpoints |
|---|---|---:|
| jorinfo.dos.gov.jo | jorinfo.dos.gov.jo | 598 |

## Examples

- [Table 5:Consumption of Oil Products (1995-2025)](https://jorinfo.dos.gov.jo/Databank/api/v1/en/Environment/Environmental_Resources/EnergyResources/Production%20and%20consumption%20of%20energy/Energy_05.px) · jorinfo.dos.gov.jo · 2026-12-25
- [Table 2: Number of educational schools by sector, sex, and governorate (2016-202](https://jorinfo.dos.gov.jo/Databank/api/v1/en/GenderStatistcs/Gender-Indicators/Education/School_infr/Table2_Edu.px) · jorinfo.dos.gov.jo · 2026-12-25
- [Number of New Born and Mortality of Livestock 1995 - 2025](https://jorinfo.dos.gov.jo/Databank/api/v1/en/DOS_Database/07/AGR_BORN) · jorinfo.dos.gov.jo · 2026-12-25
- [Table 30: Main Indicators Extracted from survey Result by Economic Activity 2011](https://jorinfo.dos.gov.jo/Databank/api/v1/en/DOS_Database/10/1001/1103/ECO_T30) · jorinfo.dos.gov.jo · 2026-12-25
- [Table 3: Percentage of children of age between12 & 23 mounth who received vaccin](https://jorinfo.dos.gov.jo/Databank/api/v1/en/GenderStatistcs/Gender-Indicators/Health/Child_Health/Vaccines/Child_03.px) · jorinfo.dos.gov.jo · 2026-12-25

## Known limits

- Endpoints are addresses, not separate APIs; many share one service.
- Most rows are map layers on ArcGIS Online, where anyone can publish. Each such row is a whole-layer query that asks for a few records.
- At most 20,000 addresses per host were tested (per organisation on ArcGIS Online), so large services are not complete.
- Rows already in earlier AgentPopulation packs may appear here again; overlap between packs is not removed.
- Formats in this pack: json 598.

## Licence and credit

CC BY 4.0: credit AgentPopulation and link https://agentpopulation.com

## More packs, corrections, and a small ask

- All packs in one place: [10M+ open API endpoints for AI agents](https://github.com/agentpopulation/10m-open-apis-for-ai-agents).
- Spotted a wrong row or a dead address? Tell us on X: [@agentpopulation](https://x.com/agentpopulation), or open an issue here.
- A ⭐ on this repository and on the [main collection](https://github.com/agentpopulation/10m-open-apis-for-ai-agents) helps other builders find them. Thank you.

---

Compiled by [AgentPopulation](https://agentpopulation.com).
