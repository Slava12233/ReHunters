# Data Sources: USA Reference Appendix & EU Cross-Cutting Feeds
**Plan document:** 13d (supporting Plan 13 — Data Sources)
**Status:** Draft v0.1
**Date:** 2026-05-07
**Author:** Data Source Researcher sub-agent
**Scope note:** USA is OUT OF SCOPE for REHunter v1 (master_plan §3). Part A is a reference appendix only — aspirational benchmark and expansion-prep for Doc 18. Part B covers pan-EU feeds that apply to all four v1 countries (GR/CY/PT/ES) and should be wired up before per-country scrapers.

---

## Part A — USA Reference Appendix

> Purpose: document what a mature urban-data ecosystem looks like so the team has a concrete aspirational target for GR/CY/PT/ES equivalents, and so Doc 18 (Expansion) has a starting checklist if USA is ever added.

---

### A1. Comprehensive Plans / General Plans

| Source | URL | Metro | Coverage | Language | Access | Friction | Confidence |
|---|---|---|---|---|---|---|---|
| NYC PlaNYC / City of Yes | https://www.nyc.gov/site/planning/plans/cityofyes.page | NYC | Citywide long-range planning + zoning reform | EN | Free, anonymous | Low | High |
| NYC ZoLa (Zoning & Land Use Map) | https://zola.planning.nyc.gov | NYC | Parcel-level zoning + land use, linked to plans | EN | Free, anonymous | Low | High |
| LA General Plan / PlanLA | https://planning.lacity.gov/plans-policies/general-plan | LA | Citywide + community plans; framework element | EN | Free, anonymous | Low | High |
| Chicago Dept of Planning (DPD) | https://www.chicago.gov/city/en/depts/dcd.html | Chicago | Community plans, planning regions, TIF districts | EN | Free, anonymous | Low | High |
| SF General Plan | https://generalplan.sfplanning.org | SF | 10 elements + 21 area/sub-area plans, online searchable | EN | Free, anonymous | Low | High |
| Miami 21 Zoning Code | https://www.miami21.org/zoning_code.asp | Miami | Form-based code, full city; also at miami.gov | EN | Free, anonymous | Low | High |

**Key contrast for GR/CY/PT/ES:** US general plans are legally adopted, publicly queryable, and machine-readable at parcel level via linked GIS. In Greece and Cyprus the equivalent (ΓΠΣ / ΣΧΟΟΑΠ) exists but is rarely digitised below municipality scale; Spain (PGOU) is better but inconsistently published; Portugal (PDM) is improving via SNIAmb.

---

### A2. Zoning

| Source | URL | Metro | What it provides | Access | Friction | Confidence |
|---|---|---|---|---|---|---|
| NYC ZoLa | https://zola.planning.nyc.gov | NYC | Interactive zoning map, district regulations, overlays | Free, anonymous | Low | High |
| NYC MapPLUTO (FREE download) | https://www.nyc.gov/site/planning/data-maps/open-data/dwn-pluto-mappluto.page | NYC | 870k+ tax lots, 80+ attributes incl. zoning, FAR, year built, assessed value; bulk GeoJSON/SHP | Free, anonymous | Low | High |
| NYC PLUTO on NYC Open Data | https://data.cityofnewyork.us/City-Government/Primary-Land-Use-Tax-Lot-Output-PLUTO-/64uk-42ks | NYC | Same data, Socrata API | Free, anonymous | Low | High |
| LA ZIMAS | https://zimas.lacity.org | LA | Parcel zoning, general plan designation, permit history, entitlement history | Free, anonymous | Low | High |
| SF Property Information Map (PIM) | https://sfplanninggis.org/pim/ | SF | Zoning, permits, complaints, appeals per parcel | Free, anonymous | Low | High |
| SF Open Data (DataSF) | https://data.sfgov.org | SF | Bulk downloads of parcels, zoning, permits; Socrata API | Free, anonymous | Low | High |
| Chicago Data Portal — Zoning | https://data.cityofchicago.org | Chicago | Zoning boundaries, TIF districts, planned developments | Free, anonymous | Low | High |
| Miami-Dade Open Data Hub | https://gis-mdc.opendata.arcgis.com | Miami | Zoning polygons, land use, parcel data | Free, anonymous | Low | High |

**MapPLUTO is the gold standard** to aspire to: free, bulk-downloadable, parcel-granular, updated quarterly. The closest EU analogue for REHunter is Spain's Catastro (see Part B / INSPIRE) — Portugal's Cadastro is improving, Greece's KTIMATOLOGIO is partially public but far more restricted.

---

### A3. Building Permits Open Data

| Source | URL | Metro | Coverage | API? | Friction | Confidence |
|---|---|---|---|---|---|---|
| NYC DOB NOW: Build – Approved Permits | https://data.cityofnewyork.us/Housing-Development/DOB-NOW-Build-Approved-Permits/rbx6-tga4 | NYC | All DOB-approved permits from 2016+; type, work description, owner, cost | Yes (Socrata) | Low | High |
| NYC DOB Job Application Filings | https://data.cityofnewyork.us/Housing-Development/New-Building-Permits/si9n-ypw6 | NYC | New building applications; earlier filings pre-DOB NOW | Yes (Socrata) | Low | High |
| LA LADBS Permits | https://data.lacity.org/A-Prosperous-City/Building-Permits/nbyu-2ha9 | LA | LA city building permits; also LADBS-Permits dataset | Yes (Socrata) | Low | High |
| Chicago Building Permits | https://data.cityofchicago.org/Buildings/Building-Permits/ydr8-5enu | Chicago | Permits from 2006 to present (excluding voided); work type, contractor, cost | Yes (Socrata) | Low | High |
| SF Building Permits | https://data.sfgov.org/Housing-and-Buildings/Building-Permits/i98e-djp9 | SF | All SF permits with status, type, unit count | Yes (Socrata) | Low | High |
| Miami-Dade Building Permit | https://gis-mdc.opendata.arcgis.com/datasets/MDC::building-permit/about | Miami | County-wide building permits as GIS layer | Yes (ArcGIS REST) | Low | High |

**Contrast for GR/CY/PT/ES:** Building permit open data portals at this granularity essentially do not exist in Greece or Cyprus. Portugal has Eurostat-reported aggregate data. Spain's municipalities vary widely — Madrid and Barcelona have some permit datasets, but nothing approaching US Socrata consistency.

---

### A4. Future Major Projects

| Project | City | Status (as of 2026-05) | Key data source | Confidence |
|---|---|---|---|---|
| Hudson Yards (built) | NYC | Largely complete; Phase 2 (Sunnyside Yard deck) proposed | https://www.hudsonyardsnewyork.com | High |
| Sunnyside Yard | NYC | Master plan stage; Mayor Mamdani seeking federal funding 2026; ~12,000 affordable units proposed | https://edc.nyc/project/sunnyside-yard | High |
| Penn Station redevelopment | NYC | Construction start targeted 2027; $7B federal commitment announced | https://esd.ny.gov/penn-station-area | High |
| Gateway Tunnel (Hudson River) | NYC/NJ | Under construction; 2 new tubes; completion ~2035 | https://www.gatewayprogram.org | High |
| LA 2028 Olympics infrastructure | LA/Inglewood | Inglewood Transit Connector (shuttle bus, 2028); Hollywood Park / SoFi Stadium area build-out | https://la28.org/en/games-plan/venues.html | High |
| SF Treasure Island | SF | Long-term redevelopment (~8,000 units, 20–30yr horizon); construction started 2016 | https://sfplanning.org/project/treasure-island-yerba-buena-island | High |
| Miami Worldcenter | Miami | Grand opening announced May 2025; 27-acre, 10-block mixed-use; second-largest US urban dev after Hudson Yards | https://miamiworldcenter.com | High |
| Magic City Innovation District | Miami | ~18 acres Little Haiti; under planning/approvals | https://www.magiccityinnovationdistrict.com | Medium |

---

### A5. Federal Data Sources

| Source | URL | What it provides | API? | Access | Confidence |
|---|---|---|---|---|---|
| HUD Open Data / HUD User | https://www.huduser.gov/portal/datasets/pdrdatas.html | Fair Market Rents, CHAS housing affordability, multifamily pipeline, CoC homeless data | Yes (free bearer token, 60 req/min) | Free | High |
| HUD eGIS Storefront | https://hudgis-hud.opendata.arcgis.com | HUD geospatial datasets: opportunity zones, LIHTC, public housing footprints | Yes (ArcGIS REST) | Free, anonymous | High |
| US Census Bureau — ACS Housing | https://data.census.gov | American Community Survey: vacancy, tenure, value, units in structure; block-group to national | Yes (Census API) | Free, anonymous | High |
| FEMA National Flood Hazard Layer | https://www.fema.gov/flood-maps/national-flood-hazard-layer | NFHL flood zones (AE, VE, X etc.) as WFS/download | Yes | Free, anonymous | High |
| FHFA House Price Index | https://www.fhfa.gov/data/hpi | Repeat-sales HPI; national, state, metro, county, ZIP, census tract; back to 1975 | CSV download; via FRED API | Free | High |
| FRED (St. Louis Fed) | https://fred.stlouisfed.org | 800k+ time series incl. FHFA HPI, ZHVI, housing starts, mortgage rates | Yes (FRED API, free key) | Free | High |
| USDOT NTAD (National Transport Atlas) | https://geodata.bts.gov/datasets/national-transportation-atlas-database | Road, rail, transit, port, airport networks; infrastructure planned projects | Yes (ArcGIS REST) | Free | High |

---

### A6. City Open-Data Portals

| Portal | URL | City | Platform | API | Confidence |
|---|---|---|---|---|---|
| NYC Open Data | https://data.cityofnewyork.us | NYC | Socrata | Yes | High |
| Data.gov | https://catalog.data.gov | Federal/all US | CKAN | Yes | High |
| LA GeoHub | https://geohub.lacity.org | LA | ArcGIS Hub | Yes | High |
| LA Open Data Portal | https://data.lacity.org | LA | Socrata | Yes | High |
| Chicago Data Portal | https://data.cityofchicago.org | Chicago | Socrata | Yes | High |
| CMAP Data Hub (Chicago metro) | https://datahub.cmap.illinois.gov | Chicago region | ArcGIS Hub | Yes | High |
| DataSF | https://data.sfgov.org | SF | Socrata | Yes | High |
| Miami Open Data / Miami-Dade GIS Hub | https://gis-mdc.opendata.arcgis.com | Miami-Dade | ArcGIS Hub | Yes | High |
| City of Miami Open Data GIS | https://datahub-miamigis.opendata.arcgis.com | Miami city | ArcGIS Hub | Yes | High |

**Maturity benchmark:** All five US metros operate Socrata or ArcGIS Hub platforms with machine-readable APIs, bulk downloads, and programmatic data refresh. In GR/CY/PT/ES, equivalents exist only at national level (e.g. dados.gov.pt, datos.gob.es) and rarely at municipality level. Athens and Lisbon have GIS portals of varying quality; Nicosia and Madrid are improving.

---

### A7. MLS / Listing Access

| Source | URL | Access model | Programmatic access | Confidence |
|---|---|---|---|---|
| Multiple Listing Service (MLS) — national | N/A | **Gated — broker-only.** No free national API. RETS/RESO Web API access requires a broker license and MLS membership agreement. | No free option | High |
| Zillow (Zestimate + listings) | https://www.zillow.com | Browse free; Zestimate historical data ceased free API in 2019. Scraping ToS-restricted. | No public API | High |
| Realtor.com | https://www.realtor.com | Browse free; no public data API | No public API | High |
| Redfin (research data) | https://www.redfin.com/news/data-center/ | Redfin Data Center provides free CSV downloads of market-level stats (median price, days on market, inventory) | CSV download, no API | High |
| ATTOM Data (paid) | https://www.attomdata.com | Nationwide property, sales, deed, AVM, rental | REST API (paid, ~$500/mo+) | High |
| CoreLogic (paid) | https://www.corelogic.com | MLS transaction data, appraisals, flood risk | Enterprise contract | High |

**Key contrast:** In GR/CY/PT/ES, there is no MLS system; listing portals (Idealista, Spitogatos, etc.) are both the listing source and the closest analogue to a transaction database. This is actually easier to scrape than US MLS but harder for historical comp data. See plan docs 13a–13c for per-country listing portals.

---

### A8. Architecture / City-Book Archives

| Source | URL | What it provides | Access | Confidence |
|---|---|---|---|---|
| Digital Public Library of America (DPLA) | https://dp.la | Aggregated digitised collections from US libraries, archives, museums; includes historic city maps, architectural drawings | Free, API available | High |
| Library of Congress — Maps & Geography | https://www.loc.gov/maps | 5.5M maps, 80k atlases; historic city plats, Sanborn fire insurance maps, aerial surveys | Free, anonymous; bulk download varies | High |
| Library of Congress — HABS/HAER/HALS | https://www.loc.gov/collections/historic-american-buildings-surveys-and-historic-american-engineering-records | Historic American Buildings Survey: measured drawings, photos, histories of notable buildings | Free, anonymous | High |
| MoMA Architectural Collection | https://www.moma.org/research/archives | Architecture drawings, models, exhibition records from 1929; 160k+ accession records in GitHub dataset | Free browse; bulk data via GitHub (CC0) | High |
| MoMA Collection GitHub dataset | https://github.com/MuseumofModernArt/collection | Machine-readable collection records including architecture works | Free, CC0 | High |
| Avery Index to Architectural Periodicals | https://library.columbia.edu/libraries/avery/avery-index.html | Indexes 2,000+ journals on architecture, planning, city design from 1860s to present | Free index (full text via institutional subscription) | High |

---

## Part B — EU Cross-Cutting / Pan-European Data Sources

> These sources span all four REHunter v1 countries (GR/CY/PT/ES). Wire these up before per-country scrapers. Coverage quality varies by country — see comparison table at end of Part B.

---

### B1. INSPIRE Geoportal

| Source | URL | Coverage | Granularity | Language | Free? | Access mode | API key? | Cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| INSPIRE Geoportal (EU central) | https://inspire-geoportal.ec.europa.eu | All 27 EU member states; 34 spatial data themes incl. cadastral parcels, land use, buildings, transport, protected sites | Varies: parcel-level for cadastre in compliant states; coarser for others | EN (portal); national languages in datasets | Yes | WMS/WFS/ATOM per dataset; central catalogue via CSW | No | Annual monitoring; datasets updated by member states on own schedules | High | Entry point to ALL national INSPIRE feeds. Annex I themes (cadastral parcels, addresses, transport) mandatory. Spain strongest; Greece partial. |
| INSPIRE Knowledge Base | https://knowledge-base.inspire.ec.europa.eu | Technical documentation, country fiches, validator | Reference docs | EN | Yes | Web browse | No | Annual | High | Includes per-country implementation status reports |

---

### B2. Copernicus Land Monitoring Service

| Source | URL | Coverage | Granularity | Language | Free? | Access mode | API key? | Cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| Urban Atlas 2021 | https://land.copernicus.eu/en/products/urban-atlas/urban-atlas-2021 | 785 Functional Urban Areas (FUAs) >50k pop across EEA38 | 0.25 ha minimum mapping unit; vector polygons, 27 land use classes | EN | Yes (full, open, free — Copernicus data policy) | Copernicus Data Space Ecosystem (CDSE): browser, S3, OData API, STAC API | Free registration for CDSE | 3-yearly (2012, 2018, 2021; next ~2024/25) | High | Covers Athens, Thessaloniki, Nicosia, Lisbon, Porto, Madrid, Barcelona + 20+ ES cities. Most useful for zoning-equivalent land use context. |
| Urban Atlas Change 2018–2021 | https://land.copernicus.eu/en/products/urban-atlas/urban-atlas-change-2018-2021 | Same 785 FUAs | Change polygons at 0.25 ha | EN | Yes | CDSE | Free registration | Released 2024 | High | Delta layer — useful for detecting urban expansion and densification |
| Corine Land Cover (CLC) 2018 | https://land.copernicus.eu/en/products/corine-land-cover | Pan-European, entire territory | 25 ha MMU; 44 land cover classes | EN | Yes | EEA data hub; WMS | No | 6-yearly (1990, 2000, 2006, 2012, 2018; 2024 expected) | High | Coarser than Urban Atlas but full national coverage including rural |
| Coastal Zones Layer | https://land.copernicus.eu/en/products/coastal-zones | EU coastal areas within 10 km of coast | 0.5 ha MMU | EN | Yes | CDSE | Free registration | Irregular | Medium | Relevant for coastal/island property in GR/CY especially |

---

### B3. Eurostat

| Source | URL | Coverage | Granularity | Language | Free? | Access mode | API key? | Cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| House Price Index (HPI) | https://ec.europa.eu/eurostat/web/housing-price-statistics | EU27 + EEA; all four REHunter countries | National; new vs. existing dwelling split from 2010 | EN (portal); data agnostic | Yes | Eurostat Data Browser; REST API (`/api/dissemination/statistics/1.0/data/`) | No | Quarterly (lag ~3 months) | High | Dataset codes: `prc_hpi_inx`, `teicp270`. ECB also mirrors at data.ecb.europa.eu |
| Building Permits Index | https://ec.europa.eu/eurostat/statistics-explained/index.php?title=Building_permit_index_overview | EU27 | National; dwelling count and floor area indices | EN | Yes | Eurostat API | No | Monthly (lag ~2 months) | High | Dataset codes: `sts_cobp_m` (monthly), `sts_cobp_a` (annual) |
| Dwelling Stock Statistics | https://ec.europa.eu/eurostat/web/housing | EU27 | National, some NUTS2 | EN | Yes | Eurostat API / Data Browser | No | Annual | High | Dataset: `ilc_lvho01` and related. Includes vacancy rates |
| Housing in Europe 2025 (interactive) | https://ec.europa.eu/eurostat/web/interactive-publications/housing-2025 | EU27 | National + metro comparison | EN | Yes | Web interactive + data download | No | Annual edition | High | Synthesises HPI, affordability, overcrowding, housing costs across countries |
| GISCO Geographic Data | https://ec.europa.eu/eurostat/web/gisco | EU27; NUTS regions, LAU (municipalities), grids | NUTS0-3, LAU, 1km grid | EN | Yes | WMS, WFS, bulk SHP download | No | Annual NUTS revision | High | NUTS and LAU boundary files for spatial joins to all Eurostat data |

---

### B4. European Environment Agency (EEA)

| Source | URL | Coverage | Granularity | Language | Free? | Access mode | API key? | Cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| Natura 2000 Spatial Data | https://www.eea.europa.eu/data-and-maps/data/natura-14 | EU27 + candidate countries | Site boundaries as polygons; ~27,000 sites | EN | Yes | Shapefile, GeoPackage, WFS download | No | Annual (ref year updates) | High | Critical constraint layer for property near protected areas in GR/CY — many coastal/island sites. Latest: 2021 revision 1 |
| Floods Directive — Flood Hazard Maps | https://www.eea.europa.eu/themes/water/interactive/by-category/floods-directive | EU27 | River basin / coastal flood zones | EN | Yes | WISE-SoE web viewer; national datasets | No | 6-yearly (Directive cycle) | High | Member states submit; quality varies. GR and PT have submitted; ES strong; CY limited |
| Floodplain Statistics Viewer | https://www.eea.europa.eu/en/analysis/maps-and-charts/floodplain-areas-data-viewers | EU27 | Country, river basin, Natura 2000 intersection | EN | Yes | Interactive viewer + CSV export | No | Static (research product) | Medium | Good for macro risk screening |
| Climate Hazard Atlas / EU Climate Adapt | https://climate-adapt.eea.europa.eu | EU27 | National + city profiles | EN | Yes | Web browse; data downloads | No | Irregular | Medium | Heat, drought, sea-level-rise scenarios. Relevant for long-term property risk in ES coastal, GR islands |

---

### B5. EU Cohesion Open Data / Kohesio

| Source | URL | Coverage | Granularity | Language | Free? | Access mode | API key? | Cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| Kohesio | https://kohesio.ec.europa.eu | EU27; 1.5M+ projects across 2014–2020 programming period; 2021–2027 being added | Project-level: location (NUTS), beneficiary, fund, amount, theme | EN + all EU languages | Yes | Web search + bulk CSV/JSON download; API in development | No | Rolling (as managing authorities report) | High | Extremely useful: filter by NUTS region + infrastructure category to find what EU money is building where. GR/CY/PT/ES all included |
| Cohesion Data (programme-level) | https://cohesiondata.ec.europa.eu | EU27 | Programme-level financial data | EN | Yes | Web + REST API | No | Quarterly | High | Complements Kohesio (which is project-level); use together |
| Recovery and Resilience Scoreboard | https://ec.europa.eu/economy_finance/recovery-and-resilience-scoreboard | EU27; RRF national plans | National milestones and investments | EN | Yes | Web + data download | No | Quarterly | High | Tracks €700B RRF spending; housing/infra reforms trackable per country |

---

### B6. TENtec — Trans-European Transport Networks

| Source | URL | Coverage | Granularity | Language | Free? | Access mode | API key? | Cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| TENtec Public Portal | https://transport.ec.europa.eu/transport-themes/infrastructure-and-investment/trans-european-transport-network-ten-t/tentec-information-system-and-ten-t-map-library_en | EU + candidate countries | Corridor level; priority projects listed individually | EN | Yes | Interactive map + map library PDF downloads | No | Irregular (policy cycle) | High | Shows high-speed rail, motorway, port, and airport priority projects. Key for ES (rail corridors), GR (Via Egnatia, ports), PT (rail to Spain), CY (road) |
| TEN-T Maps library | https://transport.ec.europa.eu/transport-themes/infrastructure-and-investment/trans-european-transport-network-ten-t/tentec-information-system-and-ten-t-map-library/ten-t-maps-comprehensive-extended-core-and-core-networks_en | EU27 | Network maps (comprehensive + core + extended core) | EN | Yes | PDF/GIS downloads | No | Updated with regulation revisions | Medium | Useful for property corridors near future TEN-T nodes |

---

### B7. European Investment Bank (EIB) Project Portal

| Source | URL | Coverage | Granularity | Language | Free? | Access mode | API key? | Cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| EIB Projects Portal | https://www.eib.org/en/projects/all/index.htm | Global; strong EU focus | Project-level: sector, country, amount, status, EIB share | EN | Yes | Web search + bulk CSV download | No | Continuous (new signings reported) | High | Filter by country (GR/CY/PT/ES) + sector (urban, transport, housing) to see what the EIB is financing. Real proxy for "serious infrastructure" |
| EIB Open Data Portal | https://opendata.eib.org/explore/ | Same | Multiple datasets; investment survey; EPEC PPP data | EN | Yes | Web + REST | No | Annual/quarterly | High | EIBIS investment survey useful for macro context |

---

### B8. EBRD Project Summary Portal

| Source | URL | Coverage | Granularity | Language | Free? | Access mode | API key? | Cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| EBRD Projects | https://www.ebrd.com/work-with-us/project-finance/project-summary-documents.html | EBRD member countries; for REHunter: GR, CY (limited), PT (limited) — EBRD focus is eastern Europe, not western EU | Project-level PSDs: sector, location, amount, environment category | EN | Yes | Web search; no bulk download API confirmed | No | Continuous | Medium | EBRD relevance is lower for PT/ES (not primary EBRD territory) but GR and CY have had EBRD involvement. Confidence Medium because bulk access unverified. |

---

### B9. Corporate Data — OpenCorporates / BRIS

| Source | URL | Coverage | Granularity | Language | Free? | Access mode | API key? | Cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| BRIS (Business Registers Interconnection System) | https://e-justice.europa.eu/topics/registers-business-insolvency-land/business-registers-search-company-eu_en | All 27 EU member states + IS/LI/NO | Company name, legal form, registered office, registration number, EUID, status | EN + national | Yes | Web search (European e-Justice Portal); no bulk API | No | Real-time per national register | High | Use to check developer/seller corporate status. Does NOT provide financials, ownership, or UBO. ~20M companies |
| OpenCorporates | https://opencorporates.com | 145+ jurisdictions, 235M+ companies; includes GR/CY/PT/ES | Company filing-level records | EN | Free browse; bulk/API via paid plan | Web search free; API paid | Paid for API | Continuous | High | Free web search useful for ad-hoc checks; API too expensive for v1 (defer per master_plan §17) |
| Open BRIS API (unofficial) | https://openbris.eu/api/v1 | EU BRIS data | Structured JSON of BRIS company data | EN | Appears free | REST | Unverified | Unknown | Low | Third-party. Existence unverified at research date — treat as low-confidence until tested |

---

### B10. Wikidata SPARQL

| Source | URL | Coverage | Granularity | Language | Free? | Access mode | API key? | Cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| Wikidata Query Service (SPARQL) | https://query.wikidata.org | Global; every notable building, infrastructure project, urban area, landmark with a Wikidata item | Item-level with properties: coordinates, inception date, architect, use type, occupant, height, official name (multilingual) | 300+ languages including EL/PT/ES/EN | Yes | SPARQL endpoint (GET/POST to https://query.wikidata.org/sparql); also Linked Data interface | No (rate-limited by IP) | Continuous (community edits) | High | Surprisingly powerful for: querying all museums/hospitals/universities in a city; finding urban renewal projects with inception dates; multilingual label lookup for place names. Rate limit: 60 sec timeout per query; large queries need optimization. |

---

### B11. OpenStreetMap + Overpass API

| Source | URL | Coverage | Granularity | Language | Free? | Access mode | API key? | Cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| OpenStreetMap | https://www.openstreetmap.org | Global | Feature-level: buildings, roads, land use, POIs, boundaries | Multilingual tags; EN dominant | Yes (ODbL licence) | Overpass API; Geofabrik bulk download; OSM API | No (Overpass rate-limited) | Continuous (community edits); Geofabrik extracts daily | High | Building footprints for GR/CY/PT/ES exist but coverage quality varies: ES + PT good; GR urban areas moderate; CY partial. `building:levels`, `start_date`, `landuse`, `amenity` tags useful. |
| Overpass API | https://overpass-turbo.eu | Same | Same; queryable by bbox, tag, relation | EN (query language) | Yes | REST (Overpass QL or XML); Overpass Turbo web UI | No | Near-real-time (minutes lag behind OSM) | High | Query examples: all buildings tagged `construction` in Athens bbox; all POIs within 500m of a parcel; public transport nodes. Key tags: `landuse=construction`, `building:condition`, `amenity=*` |
| Geofabrik Downloads | https://download.geofabrik.de | Global by region | Country and sub-region PBF/SHP extracts | EN | Yes | HTTP download | No | Daily | High | Pre-cut country extracts for GR/CY/PT/ES available. Recommended over live Overpass for bulk processing. |

---

### B12. Common European Data Spaces

| Source | URL | Coverage | Granularity | Language | Free? | Access mode | API key? | Cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| Common European Data Spaces (overview) | https://digital-strategy.ec.europa.eu/en/policies/data-spaces | 14 domains in development (health, mobility, agriculture, energy, finance, skills, etc.) | Framework-level policy; specific data depends on domain | EN | Policy docs free | Web | No | Evolving (2022–2027 period) | High | **No dedicated real estate data space exists as of 2026-05.** Real estate-relevant data flows through mobility and urban/built environment adjacent spaces. |
| Common European Mobility Data Space (EMDS) | https://deployemds.eu | EU27; transport/mobility data | Network and flow level | EN | Pilots underway | Via EMDS connectors | Project-specific | Nov 2023 – Nov 2026 deployment | Medium | Indirect REHunter relevance: transport accessibility context for properties. Infrastructure data expected to improve. |

**Assessment:** As of research date (2026-05-07), no Common European Real Estate Data Space is in active development or procurement. The closest operational sources remain INSPIRE (cadastral/land use), Eurostat (statistics), and Copernicus (land monitoring). Monitor for potential inclusion in future Digital Europe Programme calls.

---

## Part B — Cross-Country INSPIRE / Copernicus Participation Comparison

For each of the 12 cross-cutting EU data categories above, the table below rates GR/CY/PT/ES participation quality. Rating scale: **Strong** / **Moderate** / **Partial** / **Weak** / **Unknown**. Confidence in the rating is noted separately.

| Category | Spain (ES) | Portugal (PT) | Greece (GR) | Cyprus (CY) | Notes on variation |
|---|---|---|---|---|---|
| **B1. INSPIRE — Cadastral Parcels** | **Strong** | Moderate | Partial | Moderate | ES Catastro publishes full INSPIRE CP WFS/ATOM for ~95% of territory (excl. Basque Country/Navarre); PT Cadastro improving via SNIAMB; GR Ktimatologio published partially, known service gaps; CY Dept of Lands & Surveys has INSPIRE portal but historical service reliability issues reported (2023 study). Confidence: High (ES), Medium (PT/GR/CY) |
| **B1. INSPIRE — Land Use** | Strong | Moderate | Partial | Partial | ES SIOSE land use INSPIRE compliant; PT SNIAMB operational; GR published but coarse; CY limited. Confidence: Medium |
| **B1. INSPIRE — Buildings** | Moderate | Partial | Partial | Weak | ES building footprints from Catastro via INSPIRE; PT partial (DGT); GR early stage; CY minimal. Confidence: Medium |
| **B2. Copernicus Urban Atlas** | **Strong** | **Strong** | Strong | Moderate | All four countries covered. ES: 30+ FUAs including all major cities. PT: Lisbon, Porto + 6 others. GR: Athens, Thessaloniki + 5 others. CY: Nicosia FUA included. Latest data: 2021. Confidence: High |
| **B2. Copernicus Corine Land Cover** | Strong | Strong | Strong | Strong | Full national coverage all four countries. 2018 data final; 2024 expected. Confidence: High |
| **B3. Eurostat HPI** | Strong | Strong | Strong | Moderate | All four countries report to Eurostat HPI. CY time series shorter and less granular. Confidence: High |
| **B3. Eurostat Building Permits** | Strong | Strong | Moderate | Partial | ES and PT report monthly building permit indices. GR data reported but with gaps. CY series thin. Confidence: High (ES/PT), Medium (GR), Low (CY) |
| **B4. EEA Natura 2000** | Strong | Strong | **Strong** | Strong | GR has the largest Natura 2000 network of the four (islands, mountains). All four countries have well-mapped Natura 2000 boundaries. Critical constraint for GR/CY island properties. Confidence: High |
| **B4. EEA Flood Hazard Maps** | Strong | Moderate | Moderate | Partial | ES strong (SNCZI). PT submitted but coverage uneven. GR submitted preliminary maps. CY limited flood hazard exposure but data minimal. Confidence: Medium |
| **B5. Kohesio / Cohesion Data** | Strong | Strong | Strong | Strong | All four are major cohesion policy recipients. GR and PT among highest per-capita beneficiaries. CY also receives cohesion funds. All project data present in Kohesio. Confidence: High |
| **B6. TENtec / TEN-T** | **Strong** | Strong | Moderate | Weak | ES: major rail and road corridors (Atlantic/Mediterranean); PT: Atlantic corridor (Lisbon-Porto-Vigo). GR: Via Egnatia, port of Piraeus, Thessaloniki rail; some corridors incomplete. CY: not part of core TEN-T network (island); road projects only. Confidence: High (ES/PT), Medium (GR), High (CY = weak by design) |
| **B7–B8. EIB/EBRD Projects** | Strong | Strong | Strong | Moderate | All four countries have EIB project histories; ES and PT most active. GR has significant EIB loans (post-crisis). CY has EIB projects but smaller portfolio. EBRD limited to GR (relevant post-2010) and CY; not primary for ES/PT. Confidence: High |
| **B11. OSM / Overpass Coverage Quality** | **Strong** | Strong | Moderate | Partial | ES: excellent coverage, building footprints in most municipalities. PT: good urban coverage, rural gaps. GR: Athens/Thessaloniki well mapped; islands variable; rural sparse. CY: Nicosia moderate; coastal tourist areas reasonable; rural sparse. Confidence: High |

**Overall data infrastructure ranking for REHunter v1 (descending):**
1. Spain — strongest across nearly all categories; Catastro is a world-class open data source
2. Portugal — strong in Eurostat, Copernicus, and Kohesio; INSPIRE improving; listing portals open
3. Greece — strong in Natura 2000, Kohesio, Eurostat HPI; cadastral and building permit open data weakest
4. Cyprus — good Copernicus/Eurostat basics; INSPIRE/cadastral historically patchy; EBRD/TENtec thin

**Implication for build sequence:** Wire up Eurostat, Copernicus Urban Atlas, INSPIRE Geoportal, EEA Natura 2000, and Kohesio as country-agnostic shared skills before building per-country scrapers. These cover the structural/macro context for all four markets with a single integration effort.

---

## Research notes and caveats

- Research date: 2026-05-07. Public-data landscapes change; URLs should be verified before implementation.
- INSPIRE service availability varies and should be tested programmatically — some national WFS endpoints have been reported as intermittent (especially GR and CY historical issues).
- Copernicus CDSE free registration requirement: create account at https://dataspace.copernicus.eu before accessing Urban Atlas via API.
- Wikidata SPARQL rate limits (60s query timeout) will require query optimization for bulk city-level scans.
- OpenCorporates API is paid in v1 context (deferred per master_plan §17); free web search only.
- No Common European Real Estate Data Space confirmed operational as of research date.
- USA data: MLS remains the biggest gap relative to EU listing portals; everything else (permits, GIS, federal) is markedly more open in the US than in any of the four REHunter v1 countries.
- Part A future-development project statuses (Penn Station start date, Sunnyside Yard federal funding) reflect public reporting as of May 2026 and may shift.

---

*Document control: v0.1 Draft — awaiting review. Do not cite as approved. See master_plan §13 for document status definitions.*
