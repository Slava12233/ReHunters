# Greece — Urban Planning, Future Development & Infrastructure Data Sources

**Document number:** 13a (sub-document of plan 13 — Data Sources)
**Status:** Draft
**Version:** 0.1
**Last updated:** 2026-05-07
**Research method:** Web search only (public sources); no paid data providers accessed
**Country:** Greece (GR)
**Total sources catalogued:** 68 across 14 categories
**Note on persistence:** This document was authored by the data-source-researcher sub-agent on 2026-05-07; the agent returned its findings inline (declining to write the file under a misread instruction). The parent agent persisted the content here verbatim.

---

## 1. Statutory Urban Plans (ΓΠΣ, ΖΟΕ, ESChASE / ESChAAP, Master Plan RSA)

| Source name | URL | What it covers (specific) | Geographic granularity | Language | Free? | Access mode | API key needed? | Update cadence | Confidence | Notes / gotchas |
|---|---|---|---|---|---|---|---|---|---|---|
| e-Poleodomia GIS portal (YPEN) | http://gis.epoleodomia.gov.gr/ | General Urban Plans (ΓΠΣ), ZOE zoning maps, approved regulatory plans, spatial planning layers for all municipalities | Municipality / parcel (where plan exists) | EL | Y | Web UI + WMS/WFS (GeoNode stack) | No | Irregular — as plans are approved | High | Only covers municipalities with an approved plan. ~20% of municipal units had coverage as of 2023; ongoing reform targeting 80%. HTTP (not HTTPS) — certificate issues possible |
| YPEN Maps Portal | https://mapsportal.ypen.gr/ | Ministry of Environment & Energy thematic layers: Corine Land Cover, DEM, planning overlays, environmental zones | Country / region | EL | Y | Web UI + WMS/WFS/REST (GeoNode) | No | Annual to irregular | High | Well-maintained; GeoNode stack means direct WMS endpoint access at mapsportal.ypen.gr/gs/wms |
| YPEN INSPIRE Geoportal | http://geoportal.ypen.gr/geonetwork | Metadata catalogue for all INSPIRE-compliant datasets from YPEN; links to WMS/WFS endpoints | Country | EL/EN | Y | Web UI (CSW), WMS, WFS | No | Continuous | High | ~10,000 daily WMS requests served; 4,000 daily WFS connections. GeoServer at geoportal.ypen.gr/geoserver |
| TEE Unified Digital Map (SDM / Ενιαίος Ψηφιακός Χάρτης) | https://sdigmap.tee.gov.gr/sdmportal/en/ | Spatial planning regulations, land uses, building factor overlays, permits history — integrated from all urban plan types | Municipality / parcel | EL/EN | Y — public tier exists; full access engineers-only | Web UI — public read layer; engineers need registered login | No (public tier) | Real-time as permits filed | High | Public can view; engineers have write/query access. Interfaces with e-Adeies. Critical source for building-rule parameters per parcel |
| Government Gazette (FEK/ΦΕΚ) — National Printing Office | https://search.et.gr/en/simple-search/ | All presidential decrees and ministerial decisions gazetting spatial plans, ZOE, ESChASE, planning amendments, expropriations | Country (each gazette act is spatial-specific) | EL | Y | Web search + PDF download | No | Daily | High | FEK Series Δ' = land use / planning; Series ΑΑΠ = expropriations / city plans. Free to download all issues. Full-text search works. Essential for tracing legal status of any plan |
| Athens Master Regulatory Plan (RSA 2014) — YPEN published | https://ypen.gov.gr/ | Athens–Attiki metropolitan regulatory plan governing land use strategy; basis for all local Athens-area plans | Athens metropolitan region | EL | Y | PDF download from YPEN / FEK | No | Revised infrequently (last major: 2014; review ongoing) | High | No interactive map; text + diagrams only. New RPA reform underway as of 2026 |
| ESChASE / ESChAAP Special Spatial Plans — individual plan pages | Gazette via search.et.gr + SUPCO examples at https://supco.gr/en/portfolio/spatial-development-plan/ | Strategic investment spatial plans (ESChASE under L.3986/2011, L.4608/2019) on private land; ESChAAP on public land | Site-specific / parcel cluster | EL | Y (gazette) | PDF via FEK search | No | Per-approval | Medium | No centralised registry of all active ESChASE. Must search FEK or track individual projects. Hellinikon is the highest-profile ESChASE |
| ARL-International Greece Country Profile | https://www.arl-international.com/knowledge/country-profiles/greece | Narrative explanation of the full Greek spatial planning hierarchy (ΓΠΣ → ΣΧΟΟΑΠ → Local Urban Plans → Special Plans) | Country | EN | Y | Web (narrative) | No | Periodic academic updates | Medium | Useful orientation document; not a data source per se — good for vault narrative |

---

## 2. Building Permits & e-Adeies

| Source name | URL | What it covers (specific) | Geographic granularity | Language | Free? | Access mode | API key needed? | Update cadence | Confidence | Notes / gotchas |
|---|---|---|---|---|---|---|---|---|---|---|
| e-Adeies (Electronic Building Permits) — TEE | https://www.gov.gr/en/upourgeia/upourgeio-periballontos-kai-energeias/tekhniko-epimeleterio-elladas-tee/ekdose-oikodomikon-adeion-e-adeies | Public gateway describing the system; actual permit filings via TEE | Country | EL/EN | Y (browse); engineers need login to file | Web UI (TEE portal); public query possible | No | Real-time | High | Online since Oct 2018. Public can query permit status; filing requires certified engineer credentials. No bulk-export API for public users |
| TEE SDM — Building Permits Public Layer | https://sdigmap.tee.gov.gr/sdmportal/en/gia-polites | Historical and current building permits mapped spatially; digitized archive from Urban Planning Departments | Municipality | EL/EN | Y | Web UI + map | No | Continuous | High | Permits either digitised from paper archive or sourced live from e-Adeies. Coverage varies by municipality. High friction for bulk extraction |
| ELSTAT Building Permits Statistics | https://www.statistics.gr/en/statistics/-/publication/SBR01/ | Monthly/annual aggregate counts of permits by type, surface, volume, value — all Greece; regional breakdowns | Country / NUTS 2 region | EL/EN | Y | Web + Excel/PDF download | No | Monthly (4-week lag) | High | Goes back to 1964. Not permit-level micro-data — aggregate statistics only. Useful for macro trend monitoring |

---

## 3. Hellenic Cadastre / Land Registry (Ktimatologio)

| Source name | URL | What it covers (specific) | Geographic granularity | Language | Free? | Access mode | API key needed? | Update cadence | Confidence | Notes / gotchas |
|---|---|---|---|---|---|---|---|---|---|---|
| Hellenic Cadastre main portal | https://www.ktimatologio.gr/ | Ownership lookup, registered rights, mortgage status — requires payment for certified extracts | Parcel | EL | Browse free; certified extract = paid (€6–€15) | Web UI (manual lookup) | No | Continuous (operating cadastre) | High | ~30% of Greece still under legacy land registry (Ypothikofilakio); remainder in "operating cadastre". Free browse shows parcel status but not full ownership chain without paid extract |
| Cadastre Digital Map + Building Rules | https://maps.ktimatologio.gr/ | Parcel geometry, boundaries, property identifiers (KAEK); from March 2026 also building rules (FAR, coverage ratio, height) per parcel via TEE integration | Parcel | EL/EN | Y | Web UI + WMS | No | Continuous | High | Major upgrade March 2026: building parameters now overlaid per parcel. WMS endpoint accessible. Integration with TEE SDM for building rules |
| INSPIRE WMS — Cadastral Parcels | http://gis.ktimanet.gr/inspire/rest/services/cadastralparcels/CadastralParcelWMS/MapServer/WMSServer | INSPIRE-compliant parcel geometry; 1:1,000 and 1:5,000 scale | Parcel (operating cadastre areas) | EL/EN | Y | WMS | No | Periodic (sync from operating cadastre) | High | ~4,000 connections/day served. Data is informational only, not legally valid. Areas not yet in operating cadastre not covered |
| INSPIRE WFS — Cadastral Parcels | https://gis.ktimanet.gr/inspire/rest/services/cadastralparcels/CadastralParcel/MapServer/WFSServer | Same parcel data as WMS but queryable vector features; can return geometry + attributes for an area | Parcel | EN | Y | WFS | No | Periodic | High | GetCapabilities returns full schema. Rate limit enforced — do not hammer. Contact: inspire@ktimatologio.gr for data agreements |
| Cadastre Forest Map WMS | https://gis.ktimanet.gr/wms/forestobjections | Forest / non-forest character overlay for parcels — citizen check tool | Parcel | EL | Y | WMS | No | Updated per gazette-approved forest map | High | Separate from the full dasikoi chartes portal; specifically for objection checking. See also category 4 below |
| Legacy Land Registry (Ypothikofilakio) | https://www.gov.gr/en/ipiresies/periousia-kai-phorologia/ktematographese | Areas not yet in operating cadastre; physical offices hold paper records | Municipality | EL | Y (physical visit) / partial digitisation | Manual / in-person | N/A | Varies | Medium | Major friction source for island properties and rural areas. Partial digitisation underway. No public web query for unregistered areas |

---

## 4. Forest Maps (Dasikoi Chartes)

| Source name | URL | What it covers (specific) | Geographic granularity | Language | Free? | Access mode | API key needed? | Update cadence | Confidence | Notes / gotchas |
|---|---|---|---|---|---|---|---|---|---|---|
| Hellenic Cadastre Forest Map viewer (Gov.gr gateway) | https://www.gov.gr/en/upourgeia/upourgeio-psephiakes-diakuberneses/elleniko-ktematologio-ae/dasikoi-khartes | Citizen portal to check if a parcel has forest or non-forest character; links to full WMS | Parcel | EL/EN | Y | Web UI + WMS backend | No | Updated per gazette ratification | High | Critical for permitting: forest-character land = development ban in most cases. Islands like Corfu, Crete heavily affected |
| Systada Forest Map Objections portal | https://dasikosxartis.systada.gr/en/ | Tracks status of forest map objections; shows areas under dispute | Country | EL/EN | Y | Web UI | No | Irregular | Medium | Useful for identifying areas where forest character is legally contested — investment risk signal |
| Forest Map WMS via Ktimanet | https://gis.ktimanet.gr/wms/forestobjections | Direct WMS for forest map layers | Parcel | EL | Y | WMS | No | Per gazette update | High | Use alongside cadastre WMS. GetCapabilities at that endpoint |
| QGIS Greek Open Data plugin | https://plugins.qgis.org/plugins/GreekOpenData/ | Aggregates multiple WMS/WFS sources including forest maps, cadastre, Natura 2000 into a single QGIS plugin | Country | EN | Y | QGIS plugin | No | Maintained by community | Medium | Extremely useful for agent/analyst who needs to cross-reference multiple layers. Layer list may lag official endpoint changes |

**Why forest maps matter for REHunter:** On Corfu, Crete, Rhodes, and Mykonos, a significant share of attractive coastal land carries provisional or ratified forest character. A property in a forest zone is legally unbuildable regardless of cadastral registration. This is a high-priority flag in property analysis.

---

## 5. Archaeological Zones & Protected Areas

| Source name | URL | What it covers (specific) | Geographic granularity | Language | Free? | Access mode | API key needed? | Update cadence | Confidence | Notes / gotchas |
|---|---|---|---|---|---|---|---|---|---|---|
| Archaeological Cadastre GIS Portal (Ministry of Culture) | https://www.arxaiologikoktimatologio.gov.gr/en | Interactive map of 17,000 immovable monuments, 3,520 archaeological sites, 844 protection zones, 220 museums; shapefile export available | Site / zone (polygon) | EL/EN | Y | Web UI + shapefile export | No (registration optional) | Updated as new sites declared | High | Users can export protection zone polygons to shapefile. Full-text search by location. Development within protection zones requires Ministry of Culture permit — major constraint on islands and Peloponnese |
| Natura 2000 dataset — GEODATA.gov.gr | http://geodata.gov.gr/en/dataset/to-diktuo-natura-2000-kai-prostateuomenes-periokhes | Greek Natura 2000 SPA + SCI boundaries | Country / site polygon | EL/EN | Y | Shapefile download + WMS | No | Per EU notification cycle | High | 202 SPAs + 241 SCIs in Greece. Many island habitats. Overlaps with prime coastal property zones |
| YPEN INSPIRE Protected Sites (CDDA) | http://beta.geoportal.ypen.gr/geonetwork/srv/api/records/f68f0e21-982f-47a1-8d43-830f1c31da5d | Nationally designated protected areas (beyond Natura 2000); WFS endpoint available | Country | EN | Y | WFS | No | Per designation | High | WFS endpoint: beta.geoportal.ypen.gr/geoserver/nature-cdda-wms/ows |
| Odysseus — Ministry of Culture cultural sites | http://odysseus.culture.gr/h/3/eh30.jsp | Archaeological sites list with descriptions and location data | Site | EL/EN | Y | Web browse + search | No | Periodic | Medium | No GIS export; good for lookup. Not machine-readable in bulk |
| Diavgeia (Transparency Portal) — protection zone declarations | https://diavgeia.gov.gr/ | Presidential decrees and ministerial decisions declaring archaeological zones; legally binding once published | Country | EL | Y | Web search + REST API (JSON) | No | Continuous (16,000 acts/day uploaded) | High | API documented; can filter by issuing body (Ministry of Culture) and act type. Crucial for tracking new zone declarations that emerge post-purchase |

---

## 6. Major Infrastructure & Transport Future Plans

| Source name | URL | What it covers (specific) | Geographic granularity | Language | Free? | Access mode | API key needed? | Update cadence | Confidence | Notes / gotchas |
|---|---|---|---|---|---|---|---|---|---|---|
| Attiko Metro S.A. (emetro.gr) — Line 4 & extensions | https://www.emetro.gr/?page_id=8633&lang=en | Line 4 (38.2 km, 35 stations, sections A–E); route maps, station locations, construction updates | Athens metro area / station-level | EL/EN | Y | Web (narrative + PDFs + maps) | No | Irregular news releases | High | Section A (Alsos Veikou–Goudi, 12.8 km) tunnels completed by end-2026; opening ~2027. Extensions to Glyfada and Elliniko under study (studies began 2025). Direct impact on Kolonaki, Exarchia, Zografou, Kaisariani values |
| Athens Metro Line 4 extension studies — Athens Times reporting | https://athens-times.com/metro-studies-begin-for-line-4-extension-from-ilion-to-elliniko-and-glyfada/ | Proposed future extensions of Line 4 to Ilion, Elliniko, Glyfada — pre-feasibility | Athens south coastal corridor | EN | Y | Web (news) | No | As announced | Medium | Studies only as of 2025; not yet approved projects. Value signal for Glyfada / Elliniko corridor |
| Kastelli Airport (New Heraklion International Airport) | https://airport-kastelli.gr/ | Construction progress, timeline (target: 2027 opening), masterplan details | Heraklion / Kastelli, Crete | EN | Y | Web + press releases | No | Monthly updates | High | 60% complete as of mid-2025; 72,000 m² terminal, 3.2 km runway. Project: Greek State 45.9% + GEK TERNA 32.46% + GMR Group 21.64%. Will affect Heraklion property market substantially |
| Tram network — Athens Tram S.A. / STASY | https://en.wikipedia.org/wiki/Athens_Tram | Tram line extensions; Line 7 extension to Akti Poseidonos (Piraeus) opened Feb 2026; future Faliro–Perama extension proposed | Athens coastal corridor | EN | Y | Web (Wikipedia / press) | No | As opened/announced | High | Coastal tram opened Piraeus terminus Feb 2026. Faliro–Perama extension stalled; metro alternative proposed. Direct impact on Neo Faliro, Piraeus waterfront |
| Proastiakos / Suburban Rail — TrainOSE / ERGOSE | https://www.trainose.gr/ | Suburban rail network (Athens–Corinth–Kiato, Athens–Chalcis, airport line); upgrade plans | Attica / Peloponnese / Boeotia | EL/EN | Y | Web | No | As announced | Medium | Major upgrade programmes under Greece 2.0 RRF include rail electrification and new rolling stock. No dedicated future-plans map; must monitor press |
| Egnatia Odos — Nea Egnatia Odos (GEK TERNA/Egis concession) | https://neodos.gr/en/egnatia-odos/ | 658 km motorway Igoumenitsa–Kipoi; 35-year concession from Dec 2025; €1.8bn maintenance programme; three vertical axes | Northern Greece corridor | EL/EN | Y | Web | No | Per concession milestones | High | Vertical axes connect to Thessaloniki, Kavala, Alexandroupoli. Concession operator site has project details. Value signal for northern Greece investment zones |
| HRADF Asset Development Plan (public property assets) | https://hradf.com/en/asset-development/ | Privatisation pipeline including ports (Lavrio), marinas, real estate assets; semi-annual ADP updates | Country | EN | Y | Web + PDF download | No | Semi-annual | High | ADP June 2024 available as PDF. Lavrio port privatisation ongoing. Marina privatisations across Attica and islands. Critical source for identifying public-land development triggering area price moves |
| Greece 2.0 National Recovery Plan | https://greece20.gov.gr/en/ | 106 investments + 68 reforms: roads (E65, North Crete Axis), rail, reforestation, digital; €31.16bn total | Country | EN | Y | Web + full plan PDF | No | Per milestone reporting | High | North Crete Axis road = major value catalyst for Heraklion–Rethymno–Chania corridor. E65 motorway = central Greece value corridor |
| EU Cohesion Open Data Platform (Greece slice) | https://cohesiondata.ec.europa.eu/countries/GR | All ERDF/ESF/CF funded projects in Greece 2014-2020 and 2021-2027; downloadable CSV/JSON | Country / NUTS 2 / municipality | EN | Y | Web UI + CSV/JSON download | No | Quarterly | High | Machine-readable. Filter by intervention category (transport, urban development). Direct link to funded infrastructure visible by region |

---

## 7. Hellinikon Project (The Ellinikon)

| Source name | URL | What it covers (specific) | Geographic granularity | Language | Free? | Access mode | API key needed? | Update cadence | Confidence | Notes / gotchas |
|---|---|---|---|---|---|---|---|---|---|---|
| The Ellinikon official project site — Lamda Development | https://theellinikon.com.gr/en | Master plan overview, phase timelines, building typologies, park plans, sustainability vision; press releases | Hellinikon site (6.2 km²) | EN | Y | Web (narrative + images) | No | Ongoing (quarterly news) | High | Official public-facing site. Contains masterplan summary documents but not technical FEK-level plans. Phase 1 target completion 2026 |
| Lamda Development investor relations | https://www.lamdadev.com/en/portfolio/theellinikon | Financial progress updates, phase-by-phase delivery, investment figures (€9.5bn+) | Hellinikon site | EN | Y | Web + annual reports (PDF) | No | Quarterly/annual | High | Annual reports contain detailed delivery schedules. Publicly listed company (ASE:LAMDA) so obligatory disclosures |
| Foster + Partners Ellinikon Masterplan project page | https://www.fosterandpartners.com/projects/ellinikon-masterplan/ | Design intent, masterplan diagrams, massing, coastal park layout | Hellinikon site | EN | Y | Web (narrative + renderings) | No | Updated with design milestones | High | Design drawings at concept level only; not engineering plans. Useful for vault narrative |
| Skyscraper Center — Ellinikon complex | https://www.skyscrapercenter.com/complex/3850 | Tracks individual tall buildings in the Ellinikon complex (Riviera Tower etc.) with status, height, floor counts | Building level | EN | Y | Web | No | Updated as buildings progress | High | Good for monitoring individual building approvals and construction start — leading indicator of phasing |
| ArchDaily — Ellinikon urban regeneration | https://www.archdaily.com/1036590/urban-regeneration-in-greece-the-ellinikon-master-plan-and-beyond | Editorial analysis of the masterplan and its urban planning context | Site + regional | EN | Y | Web (narrative) | No | Static article | Medium | Good vault/narrative source; not a live data source |
| FEK search for Hellinikon ESChASE decree | https://search.et.gr/en/simple-search/ (search: "Ελληνικό" + planning) | Presidential decrees ratifying the ESChASE spatial plan for Hellinikon | Site legal boundary | EL | Y | PDF download | No | Static (ratified) | High | The legal backbone. Search FEK Series Δ' for the original ESChASE approval. Critical for understanding development rights boundaries |

**Note:** The Hellinikon project is the single highest-impact real-estate catalyst in Greece. Lamda Development's quarterly filings (listed on Athens Stock Exchange) are arguably the most actionable forward-looking signal for the entire Athenian Riviera from Alimos to Vouliagmeni.

---

## 8. EU Structural & Cohesion Funds / Recovery Fund (RRF / Greece 2.0)

| Source name | URL | What it covers (specific) | Geographic granularity | Language | Free? | Access mode | API key needed? | Update cadence | Confidence | Notes / gotchas |
|---|---|---|---|---|---|---|---|---|---|---|
| Greece 2.0 (Official RRF portal) | https://greece20.gov.gr/en/ | Full NRRP text, milestone tracking, key investments by pillar (green / digital / employment / private investment) | Country | EN | Y | Web + PDF | No | Per EC milestone review | High | Pillars include North Crete Road Axis, E65 motorway, railway, reforestation, digital. Infrastructure investments = direct property catalyst |
| ESPA.gr — National ESRF management | https://www.espa.gr/ | ESPA 2014-2020 programme data; 2021-2027 programme links; beneficiary database | Country / region | EL/EN | Y | Web + data downloads | No | Annual | Medium | Primary language EL. Beneficiary data shows which municipalities/projects received funding. Friction: navigation in Greek |
| EU Cohesion Open Data Platform | https://cohesiondata.ec.europa.eu/countries/GR | Machine-readable project data for all EU-funded programmes in Greece; CSV/JSON downloads; filterable by programme, fund, category | Country / NUTS 2 | EN | Y | Web UI + API (Socrata) | No | Quarterly | High | Best machine-readable source for EU infrastructure spend per region. Filter by "Greece" + category code 45 (transport) or 01 (urban) |
| European Commission RRF Greece page | https://commission.europa.eu/business-economy-euro/economic-recovery/recovery-and-resilience-facility/country-pages/greeces-recovery-and-resilience-plan_en | Official EC tracking of Greece's RRF milestones, disbursement tranches, supported project descriptions | Country | EN | Y | Web | No | Per disbursement review (biannual) | High | Good for tracking which tranche of funding covers which infrastructure commitment |

---

## 9. Open Data Hubs

| Source name | URL | What it covers (specific) | Geographic granularity | Language | Free? | Access mode | API key needed? | Update cadence | Confidence | Notes / gotchas |
|---|---|---|---|---|---|---|---|---|---|---|
| data.gov.gr (Greek Open Data Portal) | https://data.gov.gr/ | 10,500+ datasets across 17 topics; real estate, permits, expropriations, public property registry, coastal zones registry | Country | EL/EN | Y | Web UI + REST API (JSON) | No | Continuous | High | API at data.gov.gr/api/v1/. Includes Ministry of Finance property datasets. Some datasets thin on real-estate specific content; metadata quality varies |
| geodata.gov.gr (Open Geospatial Portal) | https://geodata.gov.gr/en/ | Vector + raster geospatial datasets; administrative boundaries, land cover, transport networks, elevation; WMS/WFS auto-generated | Country | EL/EN | Y | Web UI + WMS/WFS/GeoJSON | No | Irregular per publisher | High | INSPIRE-compliant. Powered by PublicaMundi/GeoNode. Direct OGC service generation for any uploaded dataset. Best single aggregation point for Greek geodata |
| Diavgeia Transparency Portal | https://diavgeia.gov.gr/ | All government acts and decisions since 2010 (31M+ documents); planning decisions, ZOE approvals, expropriation orders, archaeological zone declarations | Country | EL | Y | Web search + REST API (JSON/XML) | No | Continuous (16,000 acts/day) | High | REST API documented at diavgeia.gov.gr/api. Each act has IUN (Internet Uploading Number). Search by issuing ministry + act type. Invaluable for tracking new planning decisions |
| ELSTAT (Hellenic Statistical Authority) | https://www.statistics.gr/en/home | Building permits monthly/annual; population census; housing stock; construction cost indices; migration; income | Country / NUTS 2 / municipality | EL/EN | Y | Web + Excel/CSV download | No | Monthly (permits); 10-year (census) | High | Building Activity Survey: monthly permits by type, surface, volume, value since 1964. Regional breakdown available. No parcel-level data |
| Bank of Greece Open Data Portal — Real Estate | https://opendata.bankofgreece.gr/en/ | Residential + commercial price indices; rent index; construction cost index; investment in construction; building activity indices | Country (Athens sub-index available) | EN | Y | Web + Excel/CSV download | No | Quarterly (price indices) | High | Time series from 2006. Athens-specific sub-index. Best free macro benchmark for Greece |
| Eurostat Housing Price Statistics | https://ec.europa.eu/eurostat/web/housing-price-statistics | HPI for Greece in EU comparative context; owner-occupier cost index; housing affordability | Country (EU-comparable) | EN | Y | Web + API (SDMX/JSON) | No | Quarterly | High | SDMX API documented at ec.europa.eu/eurostat/api. Dataset: prc_hpi_q. Comparable across PT/ES/CY/GR |
| ECB Data Portal — Residential Property Prices | https://data.ecb.europa.eu/data/datasets/RESR | ECB's residential real estate statistics by country; Greece series RESR.Q.GR | Country | EN | Y | Web + REST API | No | Quarterly | High | Series: RESR.Q.GR._T.N.RTF.TVAL.GR2.TB.N.IX. Free JSON/CSV download |

---

## 10. Municipal & Regional Plans

| Source name | URL | What it covers (specific) | Geographic granularity | Language | Free? | Access mode | API key needed? | Update cadence | Confidence | Notes / gotchas |
|---|---|---|---|---|---|---|---|---|---|---|
| Athens Municipality Urban Planning Map (domisi.cityofathens.gr) | https://www.daem.gr/en/domisi_cityofathens/ (gateway) / https://beta.gis.cityofathens.gr/ (live GIS) | Full municipal urban plan layers: land use, building factors (FAR, coverage, height), listed buildings, planning restrictions; automated building-terms printout | Municipality of Athens / block / parcel | EL | Y | Web UI (GIS browser) | No | Updated with plan amendments | High | Launched March 2026 for public access. Most comprehensive urban data layer for Athens municipality. Produces printable building-terms excerpts. High-value source |
| Athens Municipality Geoportal (gis.cityofathens.gr) | http://gis.cityofathens.gr/ | Spatial datasets published by Athens municipality: neighbourhood boundaries, infrastructure, demographics | Municipality | EL/EN | Y | Web UI + WMS/WFS (GeoNode) | No | Irregular | Medium | GeoNode stack — WMS accessible. Coverage of planning layers thinner than domisi platform |
| Thessaloniki Open Data Portal | https://opendata.thessaloniki.gr/en | ~90 open datasets: built environment, transport, demographics, environmental; INSPIRE-compliant SDI | Municipality | EL/EN | Y | Web + WMS/WFS + CSV | No | Near real-time for dynamic datasets | High | Most advanced municipal open data platform in Greece. Copernicus satellite data integration. Planning data available; depth of coverage evolving |
| Athens Social Atlas | https://www.athenssocialatlas.gr/en/ | Urban research: income groups, deprivation, segregation, sprawl, housing stock maps by URANU census tract | Athens metropolitan area / census tract | EN | Y | Web (interactive maps + articles) | No | Research project updates | Medium | Academic source — NTUA-affiliated. Excellent for neighbourhood-level socioeconomic context. Not a planning data source per se; vault/narrative material |
| Heraklion Municipality | https://www.heraklion.gr/ | Municipal plans and permit information — primarily in Greek; no dedicated open GIS portal found | Municipality | EL | Y | Web (manual browse) | N/A | Irregular | Low | No structured GIS portal identified. Urban planning queries require physical visit or contact with Technical Service. Low confidence on digital access |
| Piraeus "Gate" Masterplan — media tracking | https://www.benoitproperties.com/news/piraeus-gate-the-impressive-masterplan-transforming-greeces-main-port-city/ | Piraeus waterfront regeneration masterplan; port-city interface redevelopment | Piraeus municipality | EN | Y | Web (press) | No | As announced | Medium | No single official portal; track via GTP Headlines + Keep Talking Greece. Major catalyst for Piraeus real estate |

---

## 11. Urban Studies, Architecture Archives & Research Portals

| Source name | URL | What it covers (specific) | Geographic granularity | Language | Free? | Access mode | API key needed? | Update cadence | Confidence | Notes / gotchas |
|---|---|---|---|---|---|---|---|---|---|---|
| NTUA School of Architecture — Urban Planning Research | https://www.arch.ntua.gr/index.php/dpms_programma/urban-and-regional-planning/?lang=en | Academic research on Greek urban planning, spatial policy, housing — often with GIS data and maps | Country / cities | EL/EN | Y (publications free) | Web + PDF download | No | Per academic year | Medium | Source for understanding planning frameworks; not a live data feed. Good vault material |
| Athens Social Atlas | https://www.athenssocialatlas.gr/en/ | (see also category 10) Urban research data with interactive maps, census-tract level analysis | Athens metro | EN | Y | Web | No | Research updates | Medium | Best free narrative-plus-data resource for Athens socioeconomic geography |
| Benaki Museum / Pireos Annex — Architecture Archive | https://www.benaki.gr/ | Historical architecture + urban development archives of Athens | Athens | EL/EN | Y (public museum) | In-person / some digital | No | Static historical | Low | Not a live data source; useful for historical urban morphology context. Low priority for REHunter v1 |
| ArchDaily Greece coverage | https://www.archdaily.com/search/projects/country/greece | Architecture projects, urban regeneration schemes, new developments; includes Ellinikon, Thessaloniki waterfront etc. | Country | EN | Y | Web | No | Continuous | Medium | Useful for tracking significant architectural/development projects that precede price moves. Not structured data |
| GTP Headlines — Real estate & infrastructure | https://news.gtp.gr/ | Greek tourism and property news; covers infrastructure projects, planning decisions, real estate transactions | Country | EN | Y | Web + RSS | No | Daily | High | Best English-language monitoring source for infrastructure announcements. RSS feed available for automation |
| Keep Talking Greece | https://www.keeptalkinggreece.com/ | Greek news in English; covers STR regulation, planning decisions, major projects | Country | EN | Y | Web | No | Daily | High | Complements GTP Headlines; specifically strong on regulatory changes affecting STR and property market |

---

## 12. Tourism Master Plans & STR Regulation

| Source name | URL | What it covers (specific) | Geographic granularity | Language | Free? | Access mode | API key needed? | Update cadence | Confidence | Notes / gotchas |
|---|---|---|---|---|---|---|---|---|---|---|
| AADE Short-Term Rental Registry | https://www.aade.gr/en/short-term-rental | AMA (Property Registration Number) system; Law 5170/2025 compliance requirements; registration portal | Country | EL/EN | Y (informational pages) | Web (registration requires taxpayer login) | No | Continuous | High | Registration freeze (no new AMA) in Kolonaki, Koukaki, Exarchia, Kypseli from Jan 2025; extended 2026; expanding to Thessaloniki, Halkidiki, Paros, Chania. 90-day night cap (60 days small islands) |
| AADE STR Freeze Zones — Diavgeia & FEK | https://diavgeia.gov.gr/ + https://search.et.gr/en/simple-search/ | Ministerial decisions designating STR-frozen neighbourhoods (>5% STR density threshold) | Neighbourhood / municipality | EL | Y | Web search | No | Per ministerial decision | High | Freeze decisions published as FEK acts. Track via Diavgeia (Ministry of Tourism acts) for new freeze designations |
| Ministry of Tourism (mintour.gr) | https://www.mintour.gov.gr/ | Tourism strategic framework, hotel classification, STR policies, GNTO licensing | Country | EL/EN | Y | Web + PDF | No | Annual policy updates | Medium | No structured open data; policies in PDF form. Monitor for new tourism spatial frameworks |
| GNTO (Greek National Tourism Organisation) | https://www.gnto.gov.gr/en | Tourism statistics, accommodation registry, strategic plans; GNTO classification of tourist areas | Country | EN | Y | Web + reports | No | Annual | Medium | Accommodation data not parcel-level. Better for macro occupancy / tourism-demand signals |
| Shorttermrentalz.com — Greece tracker | https://shorttermrentalz.com/ | Trade press tracking Greek STR regulation changes in real time | Country | EN | Y | Web | No | As announced | High | Most reliable English-language source for STR regulatory changes. No API but monitorable via RSS/Google Alerts |
| Law 5170/2025 text — FEK | https://search.et.gr/en/simple-search/ (search: 5170/2025) | Full text of the STR regulation law enacted 2025 | Country | EL | Y | PDF download | No | Static (enacted) | High | Governs safety standards, caps, registration — operative from Oct 1 2025 |

---

## 13. Energy & Renewables (RAE/RAAEY, DEDDHE)

| Source name | URL | What it covers (specific) | Geographic granularity | Language | Free? | Access mode | API key needed? | Update cadence | Confidence | Notes / gotchas |
|---|---|---|---|---|---|---|---|---|---|---|
| RAAEY (Regulatory Authority for Energy, Waste & Water) — RES Infrastructure | https://www.raaey.gr/energeia/en/res/infrastructure/ | Overview of RES licensing framework; links to permit databases | Country | EN | Y | Web | No | Per licence updates | Medium | Narrative overview; actual licence data in GeoPortal |
| RAE GeoPortal (geo.rae.gr) | https://geo.rae.gr/ | Geographic locations of wind farms, solar farms, other RES projects by licence status (production/installation/operational/rejected); map viewer | Country / parcel vicinity | EL/EN | Y | Web UI (GIS map viewer) | No | Updated per licence changes | High | Critical for identifying wind farm permits near properties. Status categories: Production Permit, Installation Licence, Operational Licence, Rejected, Under Evaluation. Developed with 1:50,000 HMGS base maps |
| Global Energy Monitor — Greece entries | https://www.gem.wiki/ (search "Greece") | Individual wind and solar farm profiles with location, capacity, developer, status | Country / site | EN | Y | Web + CSV export | No | Community-updated | Medium | Covers large projects. Less comprehensive for small/medium farms. Useful cross-reference for RAE GeoPortal |
| MSP Knowledge Catalogue — Wind Power Stations Greece | http://catalogue.msp-supreme.eu/dataset/wind-power-station/ | Dataset of wind power stations sourced from RAE GeoPortal; includes location data | Country | EN | Y | Web + data download | No | Static snapshot | Medium | Snapshot of RAE data; use RAE GeoPortal directly for current status |
| DEDDHE (Distribution Network Operator) | https://www.deddie.gr/ | Grid connection capacity maps; where grid capacity constrains new connections; affects solar-farm viability of rural/island properties | Country / regional grid | EL | Y | Web (limited public data) | No | Annual capacity reports | Low | Grid capacity data not freely published in spatial format. Main website in Greek. Mainly relevant for large solar-on-land investments. Low confidence on accessible structured data |

**Why this matters for REHunter:** Wind farms within 500–1,500 m of a property reduce resale value and rental premium. Industrial solar parks on adjacent parcels affect views. RAE GeoPortal lets an agent flag this risk at the property-analysis stage.

---

## 14. Climate Adaptation / Coastal Zone Management

| Source name | URL | What it covers (specific) | Geographic granularity | Language | Free? | Access mode | API key needed? | Update cadence | Confidence | Notes / gotchas |
|---|---|---|---|---|---|---|---|---|---|---|
| EFFIS Wildfire Risk Viewer (Copernicus/JRC) | https://forest-fire.emergency.copernicus.eu/apps/fire.risk.viewer/ | Pan-European wildfire risk index; current situation; historical fire perimeters | Country / grid cell (~1 km) | EN | Y | Web GIS viewer + WMS | No | Daily (current situation); annual (risk) | High | Free, no login. Download historical fire perimeters. EFFIS Annual Stats for Greece at effis.emergency.copernicus.eu/apps/effis.statistics/estimates/GRC |
| BEYOND EO Centre — Daily Fire Risk Map | https://riskmap.beyond-eocenter.eu/ | Next-day AI-based fire risk forecast for Greece; forest-area focus | Country / pixel (~500m) | EL/EN | Y | Web viewer | No | Daily | High | Greek-specific AI model; higher resolution than EFFIS for Greece. Open to public |
| Copernicus Emergency Management Service — On Demand Mapping | https://mapping.emergency.copernicus.eu/ | Post-fire damage maps, flood inundation maps, activation products for Greece; shapefile downloads | Event / site | EN | Y | Web + shapefile download | No | Per activation | High | Historical activations for Greek wildfires (2021 Attica, 2023 Evros etc.) freely downloadable. Fire severity, affected area, land cover damage |
| Copernicus Marine Service (CMEMS) — Greek coastal data | https://marine.copernicus.eu/ | Sea level, wave height, current, coastal erosion proxies for Greek seas (Aegean/Ionian) | Regional seas / grid | EN | Y | Web + API (Python/REST) | No (registration free) | Daily | High | Free after registration. Supports coastal erosion assessment. Used in academic studies of Greek shoreline change |
| Climate Change Post — Greece Coastal Erosion | https://www.climatechangepost.com/greece/coastal-erosion/ | Summary of coastal erosion vulnerability data for Greece; scenario projections | Country / regional summary | EN | Y | Web (narrative) | No | Periodic academic updates | Medium | 28.6% of Hellenic coastline eroding. ~70% of beaches retreating. Not GIS data but good quantitative narrative for vault |
| YPEN Water Framework Directive GeoPortal | https://wfdver.ypeka.gr/en/geoportal-en/ | River basin management plans; water body status; hydrological data | River basin / country | EN | Y | Web GIS + WMS/WFS | No | Per WFD reporting cycle (6-year) | Medium | Relevant for flood-risk context near rivers; less directly relevant for coastal residential properties |
| Global Forest Watch — Greece | https://www.globalforestwatch.org/map/country/GRC/ | Tree cover loss by year; deforestation alerts; forest extent | Country / pixel (30m Landsat) | EN | Y | Web viewer + API | No | Annual (Hansen) / near-real-time (GLAD alerts) | High | Useful for tracking long-term forest character changes in areas under forest map dispute |

---

## 15. Summary: Top Sources by Confidence and Priority

### Top 3 highest-confidence sources per category

- **Statutory planning:** TEE Unified Digital Map / SDM; YPEN INSPIRE Geoportal; Government Gazette (FEK).
- **Building permits:** ELSTAT monthly series; TEE SDM public layer; e-Adeies gateway.
- **Cadastre:** maps.ktimatologio.gr (parcel geometry + building rules post-March 2026); INSPIRE WMS/WFS; Ktimanet Forest WMS.
- **Archaeological / protected:** Archaeological Cadastre GIS (shapefile export); GEODATA Natura 2000; Diavgeia for new declarations.
- **Infrastructure / future plans:** emetro.gr Line 4; greece20.gov.gr RRF pipeline; hradf.com ADP.
- **Hellinikon:** theellinikon.com.gr; Lamda investor relations; FEK ESChASE decree.
- **Open data:** Bank of Greece opendata; cohesiondata.ec.europa.eu; geodata.gov.gr.
- **Municipal:** domisi.cityofathens.gr; opendata.thessaloniki.gr; gis.cityofathens.gr.

### Coverage gaps / thin areas

- **Islands (Mykonos, Santorini, Corfu, Rhodes):** No island-specific municipal open data portals identified. Coverage via national TEE SDM and FEK only.
- **Peloponnese:** ~80% of municipalities lack an approved ΓΠΣ; most parcels governed by 1985 default presidential decree.
- **Heraklion municipality:** No dedicated open GIS portal.
- **STR density spatial maps:** No free spatial dataset showing STR concentration by neighbourhood.
- **Comparable sales / transaction prices:** No free public transaction price register equivalent to Portugal's IMT or Spain's Registradores. Bank of Greece publishes index only; parcel-level sale prices not publicly disclosed. **This is the most significant structural gap in the Greek data landscape.**

---

## 16. MCP / Agent Integration Recommendations

| Source | Recommended integration mode | Rationale |
|---|---|---|
| TEE Unified Digital Map (SDM) | (b) Thin scraper-MCP | JS-heavy SPA; no public bulk API. A scraper-MCP querying building rules for a given parcel coordinates is high-value. Medium friction. |
| maps.ktimatologio.gr | (b) Thin scraper-MCP or (c) Postgres ingest | WMS endpoint accessible; parcel geometry + building rules can be fetched by KAEK (parcel ID). Ingest parcel + building parameters into Postgres for cross-reference. |
| Hellenic Cadastre INSPIRE WMS/WFS | (c) Postgres ingest | Standard OGC services; Python `owslib` can ingest. Parcel geometry into PostGIS is the right move. Rate-limited — batch overnight. |
| Government Gazette (FEK) search.et.gr | (a) Stock web-search agent | Text search sufficient to find relevant acts. A stock agent with web-fetch can retrieve specific FEK PDFs. Low friction. |
| Diavgeia.gov.gr | (b) Thin scraper-MCP | REST API available; filter by Ministry of Culture/Ministry of Environment + act type. Build an MCP that polls for new planning/archaeological zone acts matching target municipalities. |
| Archaeological Cadastre GIS | (b) Thin scraper-MCP | Web UI with shapefile export; a scraper-MCP can query by bounding box and return zone polygons. Medium friction. Register an account for session persistence. |
| GEODATA.gov.gr / Natura 2000 | (c) Postgres ingest | Shapefile downloads available; one-time ingest of Natura 2000 polygons into PostGIS. Refresh annually. |
| YPEN INSPIRE Geoportal | (c) Postgres ingest | WMS/WFS via GeoServer; batch ingest protected sites, land cover layers. Low friction once endpoints mapped. |
| Forest map WMS (Ktimanet) | (c) Postgres ingest | WMS query by bounding box; ingest forest-character polygons into PostGIS for fast parcel intersection queries. |
| emetro.gr (Line 4) | (a) Stock web-search agent + (d) Vault | Static project information; a stock agent can fetch latest press releases. Key facts (station locations, opening dates) go into Obsidian vault as infrastructure-entity notes. |
| Hellinikon (theellinikon.com.gr + Lamda IR) | (a) Stock web-search agent + (d) Vault | Monitor quarterly news; extract milestone dates. Narrative vault note for the project entity with forward-looking timeline. |
| greece20.gov.gr / cohesiondata.ec.europa.eu | (a) Stock web-search agent + (c) partial Postgres | EC cohesion data has a Socrata API — periodic ingest of Greek infrastructure projects into Postgres. Greece 2.0 milestones via web-search agent. |
| Bank of Greece Open Data | (c) Postgres ingest | CSV/Excel downloads; ingest quarterly price index time series. Simple table: date, index_type, value, region. |
| Eurostat / ECB Data Portal | (c) Postgres ingest | SDMX/JSON APIs documented; automate quarterly ingest of HPI for GR. |
| ELSTAT building permits | (c) Postgres ingest | Monthly Excel downloads; ingest permit counts by region for trend monitoring. |
| RAE GeoPortal (geo.rae.gr) | (b) Thin scraper-MCP | Map viewer — no documented public API. Scraper-MCP to query wind/solar farm locations by bounding box. Medium friction. |
| EFFIS / Copernicus wildfire | (a) Stock web-search agent + (c) WMS ingest | WMS for risk layer into PostGIS; stock agent for current-situation monitoring. |
| Copernicus Marine Service | (c) Postgres ingest | Python API (motuclient); ingest wave/sea-level time series for target coastal zones. Registration required but free. |
| opendata.thessaloniki.gr | (c) partial Postgres | CKAN-based; download planning datasets as shapefiles for ingest. Low friction. |
| domisi.cityofathens.gr | (b) Thin scraper-MCP | Best Athens planning data but JS-heavy. High-value MCP: given a parcel address in Athens, return land use + building factors. |
| GTP Headlines / Keep Talking Greece | (a) Stock web-search agent | RSS feeds; stock agent can monitor daily for keywords (Ellinikon, Line 4, STR caps, Kastelli). |
| Diavgeia REST API | (b) Thin scraper-MCP | Polling MCP: check daily for new acts from {YPEN, Ministry of Culture, Ministry of Finance} matching target keywords. Very high ROI for Forward-Looking Intelligence team. |

---

## Document Control

| Field | Value |
|---|---|
| Document number | 13a |
| Title | Greece — Urban Planning, Future Development & Infrastructure Data Sources |
| Status | Draft |
| Version | 0.1 |
| Last updated | 2026-05-07 |
| Authored by | data-source-researcher sub-agent (a6c17a1e148db9854); persisted by parent agent |
| Pending Slava review | Yes |
| Known gaps | Island-specific municipal portals; comparable transaction-price registry (structural); Heraklion municipality digital access; STR density spatial data |
| Next action | Incorporate into plan doc 13 alongside CY/PT/ES research |
