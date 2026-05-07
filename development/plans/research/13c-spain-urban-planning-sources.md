# Spain — Urban Planning, Future Development, Architecture & Infrastructure: Free/Public Data Sources

**Document number:** 13c (sub-document of plan 13 — Data Sources)
**Status:** Draft
**Version:** 0.1
**Last updated:** 2026-05-07
**Research method:** Web search + direct URL verification, May 2026
**Caveat:** Public-data landscapes change. Every URL was reachable or confirmed via search as of the research date. Verify before depending on any endpoint in production.
**Note on persistence:** Authored by the data-source-researcher sub-agent (acb69584e718fc29c) which returned the content inline; persisted here verbatim by the parent agent.

---

## 1. National-Level Sources

### 1.1 Cadastre & Parcel Data

| Source | URL | Coverage | Granularity | Language | Free? | Access mode | API key? | Cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| Sede Electrónica del Catastro (SEC) | https://www.sedecatastro.gob.es | All Spain excl. Navarra and País Vasco (own systems) | Parcel, building, address, cadastral reference | ES | Yes — free, anonymous browse; download requires Cl@ve/cert for own properties | Web viewer + INSPIRE WMS/WFS/ATOM + bulk download | No — INSPIRE endpoints are open | 2× per year (ATOM bulk); WMS near-real-time | High | WMS: `http://ovc.catastro.meh.es/cartografia/INSPIRE/spadgcwms.aspx` — no key. WFS parcels: `http://ovc.catastro.meh.es/INSPIRE/wfsCP.aspx`. Valor catastral (IBI tax base) is public per parcel. R package CatastRo wraps the API. Excludes Navarra (own Catastro) and Euskadi (Diputaciones Forales own registries). |
| Catastro INSPIRE Services | https://www.catastro.hacienda.gob.es/webinspire/index.html | All Spain (same exclusions) | Cadastral Parcels (CP), Addresses (AD), Buildings (BU) | ES | Yes — fully open | WMS, WFS, ATOM | No | ATOM bulk: 2×/year; WFS: on-demand | High | Three ATOM feeds: CP, AD, BU. WFS allows feature-level queries by bbox or reference. Well-documented. |
| CNIG / IGN Download Centre | https://centrodedescargas.cnig.es | All Spain | MTN topographic maps, PNOA ortho (25 cm–50 cm GSD), LiDAR, DEM, city street plans | ES | Yes | Download portal + WMS/WMTS + WFS | No | PNOA: 3-year cycle per tile; some urban tiles annual | High | PNOA Máxima Actualidad WMS: `https://www.ign.es/wms-inspire/pnoa-ma`. Attribution required. WMS is heavily used and generally reliable. |
| IDEE National Geoportal | https://www.idee.es | All Spain — aggregates all CCAA and national nodes | Catalogue of WMS/WFS/WCS/ATOM services from all public administrations | ES | Yes | Web catalogue + OGC standard endpoints | No | Varies by layer/service | High | The master catalogue. Search by CCAA or ministry. Use to discover any missing regional WMS. |

### 1.2 Urban Planning — National Index

| Source | URL | Coverage | Granularity | Language | Free? | Access mode | API key? | Cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| SIU — Sistema de Información Urbana | https://www.mivau.gob.es/urbanismo-y-suelo/sistema-de-informacion-urbana | 5,898 municipalities; 98.6% of population | Type of planning instrument, date of current plan, cartographic viewer, links to CCAA plan portals | ES | Yes — free, anonymous | Web viewer + open-data download on datos.gob.es | No | Annual (last refresh May 2025) | High | **The single most important national urban-plan index.** Shows which PGOU/NNSS/NNUU is in force per municipality, with links out to CCAA registers (RPUC, SITU@, etc.). Does not contain plan documents themselves — it indexes them. |
| Observatorio de Vivienda y Suelo (OVS) | https://www.mivau.gob.es/urbanismo-y-suelo/suelo/observatorio-de-vivienda-y-suelo | National + provincial | Building permits, housing starts, completions, transactions, land prices, rental reference index | ES | Yes | Web statistical bulletins + Excel downloads | No | Quarterly | High | Quarterly bulletins cover new construction, rehabilitation, building permits, social housing. SIRPV reference rental price index for rent-regulated zones. |

### 1.3 Flood Risk / Environmental Constraints

| Source | URL | Coverage | Granularity | Language | Free? | Access mode | API key? | Cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| SNCZI — Sistema Nacional de Cartografía de Zonas Inundables | https://sig.miteco.gob.es/snczi/ | All Spain | Flood zones T=10, 50, 100, 500 years; Dominio Público Hidráulico (DPH) | ES | Yes | Web viewer (geoportal) + WMS + datos.gob.es download | No | Updated when new flood studies published (irregular) | High | Direct viewer URL: `https://sig.mapama.gob.es/snczi/index.html?herramienta=DPHZI`. **Post-DANA Valencia 2024:** flood risk now scrutinised by buyers and lenders. Required check for any coastal/riverine property. |
| MITECO — DPMT / Coastal Demarcation | https://www.miteco.gob.es/en/costas/temas/procedimientos-gestion-dominio-publico-maritimo-terrestre.html | All Spanish coastline | DPMT boundary, servidumbre de protección (100m), servidumbre de tránsito (6m public access strip) | ES | Yes | Web viewer + datos.gob.es WMS | No | Updated as deslinde proceedings conclude | High | **Critical for Costa del Sol, Balearics, Canaries.** Properties within DPMT are technically on public land. The servidumbre de protección (first 100m landward) restricts construction. |
| MITECO — Red Natura 2000 / ENP | https://www.miteco.gob.es/en/biodiversidad/temas/espacios-protegidos.html | All Spain | Protected natural areas: ZEC, ZEPA, LIC, Parques Nacionales, Parques Naturales | ES | Yes | WMS via MITECO + datos.gob.es | No | Irregular (new designations) | High | Costa del Sol (Cerro Gordo), Balearics (Tramuntana), Canaries (Teide, Caldera de Taburiente) all have significant overlap with target zones. |

### 1.4 Infrastructure Planning — National

| Source | URL | Coverage | Granularity | Language | Free? | Access mode | API key? | Cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| MITMA — Ministerio de Transportes y Movilidad Sostenible | https://www.mitma.gob.es | National | PEIT, PITVI 2012-2024, current investment plans, AVE map, road network plans | ES | Yes | Web + PDF documents | No | Major plans updated each budget cycle | High | Individual project pages have estudios informativos in PDF. For AVE: `https://www.transportes.gob.es` under "Ferroviario". |
| ADIF — Administrador de Infraestructuras Ferroviarias | https://www.adif.es | National rail network | Project-level detail for each AVE/rail line: status, contracts awarded, EIS completed | ES | Yes | Web + project pages + press releases | No | Per-project (irregular) | High | Better granularity than MITMA for live project status. Project phase: estudio informativo → proyecto constructivo → obra en curso → en servicio. |
| AENA — Airport infrastructure | https://www.aena.es | All Spanish airports | Master plans, expansion projects, investment per airport | ES | Yes | Web + annual reports (PDF) | No | Annual plans | High | Barcelona El Prat €3.2bn expansion (runway extension + satellite terminal) approved June 2025, target 2033; La Ricarda lagoon environmental challenge still active. Palma expansion programmes in DORA. |

### 1.5 Land Registry Statistics

| Source | URL | Coverage | Granularity | Language | Free? | Access mode | API key? | Cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| Registradores de España — Portal Estadístico Registral | https://www.registradores.org/actualidad/portal-estadistico-registral | All Spain | Quarterly: transactions by province, property type, nationality of buyer, mortgage data, prices per m² | ES/EN | Yes — summary tables free; microdata download free on datos.gob.es | Web tables + Excel + datos.gob.es dataset | No | Quarterly (lag ~6-8 weeks) | High | **Estadística Registral Inmobiliaria** is the gold standard for transaction volumes and registered prices. Foreign buyer share by nationality. Note: shows registered price (some historical under-declaration in southern Spain). |
| INE — Estadística de Transmisiones de Derechos de la Propiedad (ETDP) | https://www.ine.es/dyngs/INEbase/en/operacion.htm?c=Estadistica_C&cid=1254736171438 | All Spain | Monthly: property transmissions by type and province | ES/EN | Yes | INE web + API | No | Monthly (lag ~45 days) | High | Volume data; complements Registradores for price data. |
| INE — Índice de Precios de Vivienda (IPV) | https://www.ine.es/dyngs/INEbase/en/operacion.htm?c=Estadistica_C&cid=1254736152838 | National + CCAA | House price index, new vs second-hand | ES/EN | Yes | INE web + JSON-stat API | No | Quarterly | High | Headline index. CCAA breakdown for all REHunter regions. |

### 1.6 Tax Valuations

| Source | URL | Coverage | Granularity | Language | Free? | Access mode | API key? | Cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| Catastro — Valor Catastral (IBI base) | https://www.sedecatastro.gob.es | All Spain excl. Navarra / Euskadi | Per-parcel cadastral value, used as IBI tax base | ES | Free per-parcel lookup; bulk only for owners | Web query by address or reference | No | Updated by ponencia catastral (typically every 10 years per municipality) | High | The valor catastral is public for any parcel. The valor de referencia (since Jan 2022, used for TPO/ISD tax base) is also queryable per parcel. |
| AEAT — Valor de Referencia | https://www.sedecatastro.gob.es (same portal) | All Spain | Per-parcel reference value for property transfer tax (TPO) and inheritance tax (ISD) | ES | Yes | Web query | No | Annual reset | High | Introduced Ley 11/2021. Forces buyers to pay tax on at least the valor de referencia even if purchase price is lower. Directly relevant to transaction cost modelling. |

### 1.7 Heritage / BIC

| Source | URL | Coverage | Granularity | Language | Free? | Access mode | API key? | Cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| Ministerio de Cultura — Registro BIC | https://www.cultura.gob.es/bienes/cargarFiltroBienesInmuebles.do | All Spain | BIC: monuments, ensemble zones, archaeological sites, historical gardens | ES | Yes | Web search + filters | No | Updated as new declarations made | High | National-level registry. Each CCAA also has its own BPCAA register. BIC designation severely restricts renovation and adjacent new construction. Buffer zones affect property values. |

### 1.8 Macro Statistics

| Source | URL | Coverage | Granularity | Language | Free? | Access mode | API key? | Cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| Banco de España — Housing & Financial Stability Reports | https://www.bde.es | National | House price overvaluation estimates, mortgage market, household debt, credit standards; Financial Stability Report (biannual) | ES/EN | Yes | PDF reports + BDE statistical database | No | Biannual (FSR); quarterly data | High | Working papers on housing valuation, overvaluation estimates. Key source for bubble-risk framing. |
| Eurostat — Housing Price Statistics | https://ec.europa.eu/eurostat/web/housing-price-statistics | EU-level + national | HPI, owner-occupied HPI, housing cost overburden, vacancy rates, housing starts | EN | Yes | Eurostat Data Browser + SDMX API | No | Quarterly (HPI); annual (structural) | High | Cross-country comparison for PT/ES/GR/CY. NUTS2 regional breakdowns for some indicators. |
| datos.gob.es | https://datos.gob.es | National aggregator | Aggregates datasets from all ministries, INE, Catastro, IGN, CCAA, Ayuntamientos | ES/EN | Yes | Search + download (CSV, JSON, RDF) | No | Per-dataset cadence | High | Use as discovery layer. Search "vivienda", "urbanismo", "planeamiento", "licencias" for relevant datasets. |

---

## 2. Per Autonomous Community — Urban Plan Viewers

### 2.1 Andalucía

Priority zones: Costa del Sol (Marbella, Estepona, Benahavís, Málaga, Sotogrande/San Roque), Sevilla.

| Source | URL | Coverage | Granularity | Language | Free? | Access mode | API key? | Cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| SITU@ — Consulta Planeamiento Urbanístico de Andalucía | https://ws132.juntadeandalucia.es/situadifusion/pages/search.jsf | All 800 Andalucian municipalities | Scanned PGOU documents, NNSS, NNUU, modifications; downloadable PDFs | ES | Yes — free, anonymous | Web search + PDF download | No | Updated as plans approved by Junta | High | **Primary source for Andalucía.** Marbella (1986 PGOU; 2010 plan annulled by TS), Estepona, Benahavís, Málaga, Sevilla, etc. Document quality varies. |
| IDEAndalucía — Visor | https://www.ideandalucia.es/visor/ | All Andalucía | WMS layers: ortophoto, topography, land classification, protected areas, environmental data | ES | Yes | Web GIS viewer + WMS/WFS | No | Layer-dependent | High | Suelo clasificado, zonas inundables, DPMT, RENPA. |
| REDIAM — Red de Información Ambiental de Andalucía | https://portalrediam.cica.es | All Andalucía | RENPA protected areas, flora/fauna, hydrological domains, climate | ES | Yes | Web catalogue + WMS | No | Irregular | High | Environmental impact layer. Overlaps with DPMT/coastal constraints for Costa del Sol. |
| LISTA — Ley 7/2021 (Impulso Sostenibilidad Territorio Andalucía) | https://www.juntadeandalucia.es/organismos/fomentoarticulaciondelterritorioyvivienda/areas/urbanismo/lista-urbanismo.html | All Andalucía | Replaces LOUA. Regularises some historically illegal rural buildings ("cortijos"); simplifies development on urbanizable land. | ES | Yes | PDF + BOE/BOJA | No | In force since Dec 2021; implementing regs Dec 2022 | High | BOE: `https://www.boe.es/buscar/act.php?id=BOE-A-2021-20916`. **Game-changer for Andalucía.** |
| POT Costa del Sol Occidental | https://www.juntadeandalucia.es (search "POT Costa del Sol") | Marbella, Estepona, Benahavís, Manilva, Casares, Mijas, others | Supramunicipal: land zoning, coastal setbacks, urban growth limits | ES | Yes | PDF + IDEAndalucía WMS | No | Approved 2006; under revision | Medium | Defines protected coastal corridors. Under LISTA, all POTs being reviewed; broader Málaga coastal POT in preparation. |
| PGOU Marbella — SITMA | https://urbanismo.marbella.es/sistema-de-informacion-territorial-de-marbella.html | Marbella municipality | Land classification, zoning, individual plot data, planning documents | ES | Yes | Web viewer (GIS) | No | Updated with plan modifications | High | **Critical:** 2010 PGOU annulled by Supreme Court; 1986 PGOU in force. New plan (PGOM) at https://nuevoplan.marbella.es. |
| Ayuntamiento Málaga — Urbanismo | https://www.malaga.eu/es/transparencia/urbanismo/ | Málaga city | PGOU 2011 in force, modifications, licencias de obras statistics | ES | Yes | Web + PDF | No | Annual / per-modification | High | Metro extension to Hospital Civil informative study tendered June 2025. |

### 2.2 Cataluña

Priority zone: Barcelona metropolitan area.

| Source | URL | Coverage | Granularity | Language | Free? | Access mode | API key? | Cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| RPUC — Registre de Planejament Urbanístic de Catalunya | https://planejamenturbanisme.territori.gencat.cat/rpucportal/#/inici | All 947 Catalonian municipalities | Full plan document text, cartography (PDF + GIS), modifications, urban management agreements | CA/ES | Yes — fully open | Web portal + map viewer (MUC) | No | Updated within weeks of Generalitat approval | High | **Gold standard in Spain.** Best digitisation. Every PGOU, modificacions puntuals, PAU, PMU. |
| Mapa Urbanístic de Catalunya (MUC) | https://territori.gencat.cat/ca/06_territori_i_urbanisme/observatori_territori/planejament_urbanistic/rpuc/ | All Catalonia | Interactive map; click parcel for RPUC planning file | CA/ES | Yes | Web GIS | No | Real-time (linked to RPUC) | High | Click any zone to see classification, applicable plan, link to plan PDF. |
| Ajuntament de Barcelona — Informació Urbanística | https://ajuntament.barcelona.cat/ecologiaurbana/ca/serveis/la-ciutat-funciona/urbanisme-i-gestio-del-territori/informacio-urbanistica | Barcelona city | PGM 1976 and modifications, PE special plans, PEPPA heritage catalogue, 22@ plans | CA/ES | Yes | Web + PDF | No | Per-modification | High | PGM 1976 base plan. PEPPA restricts facade alterations. 22@ regeneration ongoing. |
| Barcelona — Consulta Expedient Urbanístic | https://seuelectronica.ajuntament.barcelona.cat/oficinavirtual/es/tramit/20100000619 | Barcelona city | Status of individual planning/building permit expedients | CA/ES | Free; cert for own | Electronic office | No | Real-time | High | Pipeline monitoring for pending licences. |
| AMB — Àrea Metropolitana de Barcelona | https://www.amb.cat | 36 AMB municipalities | PDUM under major revision | CA/ES | Yes | Web + PDF + GIS | No | Per-modification | Medium | Tracks housing demand projections, strategic infrastructure, mobility corridors. |

**STR regulation — Barcelona/Catalunya:** No new STR licences since 2015 (PEUAT 2017); Supreme Court confirmed all ~9,500 apartment licences expire by Nov 2028. Tourist apartments in mixed-use buildings already prohibited.

### 2.3 Comunitat Valenciana

Priority zones: Alicante, Jávea, Dénia, Moraira, Valencia city.

| Source | URL | Coverage | Granularity | Language | Free? | Access mode | API key? | Cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| Generalitat Valenciana — Visor Cartogràfic | https://visor.gva.es/visor/ | All CV | Ortophoto, topography, PATIVEL coastal layer, land classification, protected areas, flood zones | CA/ES | Yes | Web GIS + WMS | No | Layer-dependent | High | Layer "Planejament urbanístic" shows land classification. PATIVEL is selectable layer. |
| RAIP — Registre Autonòmic d'Instruments de Planejament Urbanístic | https://mediambient.gva.es/es/web/urbanismo/registro-autonomico-de-instrumentos-de-planeamiento-urbanistico | All CV municipalities | PGOU, modifications, PAI, urban management plans; PDFs | ES/CA | Yes | Web search + PDF | No | Per Generalitat approval | High | Equivalent to RPUC for Valencia. Covers all 542 municipalities. |
| PATIVEL — Plan de Acción Territorial de la Infraestructura Verde del Litoral | https://idev.gva.es/va/noticias/-/asset_publisher/dOxBs2UiXZhI/content/nueva-capa-cartografica-del-pativel | Costa Blanca + CV coast | Coastal green infrastructure protection: limits building within 500m of coast in many areas | CA/ES | Yes | WMS via Visor GVA + PDF | No | Approved 2018; modifications tracked | High | **Critical for Costa Blanca.** Many plots zoned urbanizable in old PGOU are frozen under PATIVEL. Must overlay before any coastal site analysis. |
| IDEV — Infraestructura de Dades Espacials de la Comunitat Valenciana | https://idev.gva.es | All CV | WMS/WFS catalogue; links to all Generalitat spatial data | CA/ES | Yes | Web catalogue + OGC services | No | Varies | High | Discovery layer for CV. |

### 2.4 Illes Balears

Priority zones: Mallorca (Palma, Calvià, Sóller, Pollença), Ibiza (Sant Joan, Sant Josep, Santa Eulalia), Menorca, Formentera.

| Source | URL | Coverage | Granularity | Language | Free? | Access mode | API key? | Cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| IDEIB — Infraestructura de Dades Espacials de les Illes Balears | https://ideib.caib.es/visor/ | All Balearic Islands | Ortophoto, topography, cadastre, MUIB planning layers, PTI layers, DPMT, protected areas | CA/ES | Yes | Web GIS + WMS | No | Layer-dependent | High | "Planejament" layer shows MUIB land classification. |
| MUIB — Mapa Urbanístic de les Illes Balears | https://caib.es/sites/muib/es/aplicaciones_de_consulta-69600/ | All Balearic Islands | Harmonised PGOU digitisation for all 67 municipalities; classification and qualification of land | CA/ES | Yes | Web viewer + GIS download | No | Updated as plans approved | High | Informative — must cross-check with official plan documents. MapServer: `https://ideib.caib.es/geoserveis/rest/services/public/GOIB_MUIB/MapServer`. |
| PTI Mallorca — Consell de Mallorca | https://pterritorial.conselldemallorca.es/es/pla-territorial-insular-de-mallorca | Mallorca island | Island territorial plan: land use zoning, protected natural areas, urban growth boundaries, transport | CA/ES | Yes | Web + PDF | No | Approved 2004; under revision | High | Binding on all 53 Mallorca municipalities. Growth limits in àrees de transició restrict residential development outside urban nuclei. Critical for villa development analysis. |
| PIAT Mallorca | https://pterritorial.conselldemallorca.es/es/piat | Mallorca island | Tourist accommodation intervention plan: saturated zones, STR caps, hotel bed limits | CA/ES | Yes | Web + PDF (BOIB published) | No | Approved July 2020 | High | **Key for STR yield analysis.** Reduces total accommodation 550k→430k places. Existing STR limited to 60 days/year (30 in summer). |
| PTI Eivissa (Ibiza) | https://www.conselldeivissa.es/es/departamentos/territorio-infraestructuras-intrusismo-oturistica/area/gestion-del-territorio/pti | Ibiza island | Island territorial plan; Modification 2 approved Aug 2025 | CA/ES | Yes | Web + PDF | No | Last modified Aug 2025 | High | Stricter than Mallorca PTI for rural construction. |
| PTI Menorca | https://www.consellinsularmenorca.com (search "PTI") | Menorca island | Territorial plan; UNESCO Biosphere Reserve — most stringent protection | CA/ES | Yes | Web + PDF | No | Active version | Medium | Strictest controls of all Balearic islands. |
| BOIB — Butlletí Oficial de les Illes Balears | https://www.caib.es/eboibfront/ | Illes Balears | All regulatory publications: plan approvals, STR regulations, PIAT modifications | CA/ES | Yes | Web search + PDF | No | Daily | High | Search "planeamiento", "vivienda turística", "PIAT". |

### 2.5 Canarias

Priority zones: Tenerife (south: Adeje, Arona; north: Puerto de la Cruz), Gran Canaria, Lanzarote, Fuerteventura.

| Source | URL | Coverage | Granularity | Language | Free? | Access mode | API key? | Cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| IDECanarias / GRAFCAN Visor | https://visor.grafcan.es/visorweb | All Canary Islands | Ortophoto, topography, PIOT layers, PGO layers, protected natural areas, roads | ES | Yes | Web GIS + WMS | No | Varies by layer | High | 984+ harmonised planning instruments. Click parcel for planning classification. |
| Planeamiento Vigente — IDECanarias | http://www.idecanarias.es/listado_servicios/planeamiento-vigente | All 88 Canarian municipalities | All definitively-approved, non-repealed PGO + Plans for Protected Natural Spaces | ES | Yes | WMS via GRAFCAN | No | Updated per approval | High | WMS for current planning. |
| Gobierno de Canarias — Planeamiento | https://www.gobiernodecanarias.org/planificacionterritorial/ | All Canary Islands | PIOT (Island Territorial Plans), directrices de ordenación, normativa | ES | Yes | Web + PDF | No | Per-approval | High | Each island has own PIOT. |
| BOC — Boletín Oficial de Canarias | https://www.gobiernodecanarias.org/boc/ | Canary Islands | Plan approvals, STR regulations, environmental declarations | ES | Yes | Web + PDF | No | Daily | High | **Ley 6/2025** (Ordenación Sostenible del Uso Turístico de Viviendas) BOC 2025/246. 5-year STR moratorium; 10% municipal cap. |

### 2.6 Comunidad de Madrid

| Source | URL | Coverage | Granularity | Language | Free? | Access mode | API key? | Cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| SIT CM — Visor de Planeamiento Urbanístico | https://idem.madrid.org/cartografia/sitcm/html/visor.htm | All 179 Madrid CCAA municipalities | General plans, modifications, development plans — 99% coverage; 4-layer GIS cartography | ES | Yes | Web GIS + PDF | No | Annual cartography update | High | **Primary source for Madrid CCAA.** CartoMadrid annual urban planning maps. |
| Geoportal Ayuntamiento de Madrid — Visor Urbanístico | https://servpub.madrid.es/IDEAM_WBGEOPORTAL/visor_din.iam?clave=VSURB | Madrid city | PGOU 1997 + modifications; land use classification at parcel level | ES | Yes | Web GIS viewer | No | Updated per modification | High | Current zoning, applicable plan, protection levels per parcel. |
| Madrid Sede Electrónica — CONEX (licencias) | https://sede.madrid.es/portal/site/tramites/ (search CONEX) | Madrid city | Status of individual building permit expedients | ES | Yes (status); login for detailed | Electronic office | No | Real-time | High | Allows checking status by expedient number. |

### 2.7 País Vasco (Euskadi)

| Source | URL | Coverage | Granularity | Language | Free? | Access mode | API key? | Cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| geoEuskadi | https://www.geo.euskadi.eus | All Euskadi | Orthophoto, topography, UDALPLAN, environmental, infrastructure | ES/EU | Yes | Web viewer + WMS/WFS + download | No | UDALPLAN: annual | High | Strong data quality. |
| UDALPLAN — Cartografía Planeamiento Municipal | https://www.euskadi.eus/udalplan_es/web01-a3lurpla/es/ | All 251 Basque municipalities | Land classification and qualification per municipality | ES/EU | Yes | Web GIS + download | No | Annual | High | **Cleanest planning data in Spain.** Includes all general plans and modifications. |
| GeoBizkaia | https://www.bizkaia.eus/es/web/geobizkaia | Province of Bizkaia (Bilbao) | Provincial GIS: planning, infrastructure, environment | ES/EU | Yes | Web GIS viewer | No | Per-update | High | Provincial level for Bilbao. |

### 2.8 Murcia

| Source | URL | Coverage | Granularity | Language | Free? | Access mode | API key? | Cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| SITMurcia — Sistema de Información Territorial | https://sitmurcia.carm.es | All 45 Murcia municipalities | General plans, modifications, land use; WMS and viewer | ES | Yes | Web GIS + WMS | No | Annual update (some lag) | High | Caveat: not all municipalities have digital plans. New data model rolling out through 2026. |
| Geoportal Ayuntamiento de Murcia | https://geoportal.murcia.es | Murcia city | PGOU Murcia, modifications, land use | ES | Yes | Web GIS | No | Per-modification | High | City-level portal. |

### 2.9 Galicia

| Source | URL | Coverage | Granularity | Language | Free? | Access mode | API key? | Cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| SIOTUGA — Sistema de Información Ordenación Territorio y Urbanismo Galicia | https://siotuga.xunta.gal | All 313 Galician municipalities | Urban planning instruments, territorial plans, POL Galicia, normativa consolidada | GL/ES | Yes | Web viewer + GIS | No | Per-approval | High | POL Galicia is direct constraint for coastal property. POL dataset on datos.gob.es. |
| IDEGalicia — Mapas Xunta | https://mapas.xunta.gal | All Galicia | Ortophoto, topography, urban planning, environment | GL/ES | Yes | Web GIS + WMS | No | Layer-dependent | High | WMS/WFS for planning data. |

---

## 3. Major Future Infrastructure Projects — Property Value Impact Matrix

Status as of May 2026.

| Project | Official Source URL | Region(s) affected | Status (May 2026) | Key milestone/timeline | Property value implication | Confidence |
|---|---|---|---|---|---|---|
| **Madrid Nuevo Norte (Chamartín)** | https://creamadridnuevonorte.com/en/project/ | Madrid: Chamartín, Hortaleza, Fuencarral | Construction started (foundations 2025). Las Tablas Oeste urbanisation Q2 2026. 20-year build-out. | 11,700 apartments; 348 office buildings; Metro L1 extension (3 new stations) under study | Largest urban operation in Spain. Already pricing-in premium 500m–2km from station complex. **Single most important urban project in REHunter Spain scope.** | High |
| **AVE Murcia–Almería (Corredor Mediterráneo)** | https://www.adif.es + https://railway-news.com/adif-advances-construction-of-murcia-almeria-high-speed-line/ | Murcia, Almería, Lorca, Vera | Active construction. 125/200 km contracted. Lorca tunnel target Dec 2026. Full line target 2027. | Vera–Almería €31.5m contract Nov 2025 | Almería has been rail-isolated. Multi-year structural catalyst. Coastal properties relatively cheap. | High |
| **Barcelona Airport El Prat expansion** | https://www.aena.es + https://www.catalannews.com/politics/item/barcelona-airportexpansion-announcement-june-10 | Barcelona, L'Hospitalet, El Prat | €3.2bn, runway extension + satellite terminal, target 2033. La Ricarda lagoon environmental challenge pending EU scrutiny. | Approved June 2025 | Increased capacity lifts Barcelona tourism demand. Proximity zones (El Prat, Gavà Mar) keep noise stigma. | Medium |
| **Tren Litoral Costa del Sol (Algeciras–Nerja)** | https://www.mitma.gob.es + https://www.thespanisheye.com/2025/09/29/costa-del-sol-train | Marbella, Estepona, Fuengirola, Málaga, Algeciras | Feasibility study tendered Dec 2024; 18-month period. Earliest possible opening: early 2040s. | 195 km, €1.2m feasibility study | **Long-promised, perpetually deferred.** Monitor; do not value. | Medium |
| **Málaga Metro extensions** | https://www.teleprensa.com/articulo/malaga/junta-anuncia-adjudicacion-estudio-informativo-ampliacion-metro-malaga | Málaga city | Informative study tendered June 2025. Hospital Civil works announced before end 2025. | Extension to Hospital Civil (Line 2 north) is near-term priority. | Modest positive for northern Málaga residential corridor. | Medium |
| **Madrid–Lisbon AVE (via Extremadura)** | https://transport.ec.europa.eu/news-events/news/commission-adopts-plan-complete-madrid-lisbon-high-speed-connection-2034-2025-10-30_en | Extremadura, Madrid, PT border | EU Commission decision Oct 2025. Évora–Caia (PT) 2026. Plasencia–Talayuela (ES) 2028. ~5h by 2030, ~3h by 2034. | Night train Madrid–Lisbon resumed 2025 (interim). | Raises Extremadura corridor attractiveness. Relevant for Madrid-based investor mobility to Portugal. | High |
| **Gran Canaria Railway** | https://www.canarianweekly.com/posts/The-Gran-Canaria-train-is-one-stop-closer-to-becoming-reality | Gran Canaria | Favourable EIS April 2026 (after 16-year process). Construction expected from end-2027. | Phased: Airport–Vecindario first. Tripartite protocol signed. | Structural catalyst for southern Gran Canaria connectivity. Long-term positive. | Medium |
| **Tenerife Island Train** | https://vectio.com/blog/the-canary-islands-want-to-jump-on-the-train | Tenerife | Institutional protocol signed 2025. Feasibility/ideas competition. Horizon 2045. | 79 km island ring; 22 km tunnels. | 2045 horizon = no near-term property impact. | Low |
| **Mallorca Tren de Llevant reactivation** | https://pterritorial.conselldemallorca.es + https://www.ultimahora.es/noticias/local/2026/04/04/2602393/govern-retoma-tren-llevant-pero-reformulara-proyecto-del-pacte.html | Mallorca east (Manacor, Artà) | Govern resumed project April 2026; €5m for studies. Most advanced: Airport/Llucmajor (target 2032), Sa Pobla–Alcúdia (target 2031). | Existing SFM Palma–Manacor; Llevant extension is the gap. | Airport–Llucmajor connects airport to southern resort corridor. East Mallorca residential zones car-dependent today. | Medium |
| **Ibiza Marina developments** | https://www.portsdebalears.com + https://megayachtnews.com/2025/07/igy-ibiza-marina-superyacht-slips/ | Ibiza port | APB €19m works at Port of Ibiza, low season. IGY €5m superyacht slips completed 2025. Marina Ibiza concession extended. | Photovoltaic pergola Q1 2025; berth reconfiguration ongoing. | Indirect positive for luxury property in Botafoc, Talamanca. | High |
| **Palma Portitxol Redevelopment** | https://www.portsdebalears.com/en/noticias/portitxol-port-redevelopment-palma-spain | Palma de Mallorca | APB + Palma Ajuntament redevelopment plan. | Planning phase; no construction date confirmed. | Positive for Portitxol and El Molinar adjacent. | Medium |
| **Valencia Metrovalencia (L10, L11, L12)** | https://www.fgv.es/conoce-fgv/new-projects/new-metrovalencia-projects/?lang=en | Valencia city + metro area | L10 north studies (Orriols, Torrefiel). L11 (Cabanyal/port) and L12 (La Fe hospital) in planning. €840m programme 2026-2030. | New central tunnel completing late 2025. | L11 to Cabanyal: positive (gentrification). L12 to La Fe: positive for Malilla. Now-funded with realistic timelines. | High |
| **Sevilla Metro Line 3 North** | https://www.railwaypro.com/wp/seville-metro-line-3-construction-begins/ + https://www.lantania.com/en/lantania-begins-work-on-the-third-section-of-seville-metro-line-3-north/ | Sevilla | Construction ongoing (2023). Section 3 north (San Lázaro to Ronda Histórica, 1,013m), €173m, 46 months → ~2028. Full Line 3 target 2030. | Extension along A-49 (5 new stations) proposed but unfunded. | Connects Pino Montano + Macarena. Positive for residential zones north of Alameda. | High |

---

## 4. Building Permits / Licencias — City Portals

| City | Portal | URL | Coverage | Language | Free? | Confidence | Notes |
|---|---|---|---|---|---|---|---|
| Madrid | Sede Electrónica — CONEX + Licencias | https://sede.madrid.es | Expedient status, comunicaciones previas | ES | Yes (status); Cl@ve own | High | CONEX public expedient query. |
| Barcelona | Seu Electrònica — Llicències d'Obra | https://seuelectronica.ajuntament.barcelona.cat/oficinavirtual | Licence status; Portal d'Informació Urbanística | CA/ES | Yes (status); cert own | High | Portal allows parcel-level check of impacts and active licences. |
| Málaga | Ayuntamiento Málaga — Urbanismo | https://www.malaga.eu/es/transparencia/urbanismo/ | PGOU, building stats | ES | Yes | High | Annual statistical data. |
| Marbella | SITMA — Urbanismo Marbella | https://urbanismo.marbella.es | PGOU 1986, classification, permit info; new PGOM in preparation | ES | Yes | High | https://nuevoplan.marbella.es — public participation. |
| Sevilla | Urbanismo Sevilla | https://www.urbanismo.sevilla.org | PGOU 2006, modifications, permit stats | ES | Yes | Medium | Not all expedients online. |
| Valencia | Ajuntament — Urbanisme | https://www.valencia.es/cas/urbanisme | PGOU Valencia, licencias, consulta urbanística | CA/ES | Yes | Medium | PGOU under revision. |
| Palma | Ajuntament Palma — Urbanisme | https://www.palma.cat/portal/PALMA/ | PGOU Palma, modifications, licencias | CA/ES | Yes | Medium | PGOU under revision; PTI/PIAT add supramunicipal layers. |
| Alicante | Ayuntamiento Alicante — Urbanismo | https://www.alicante.es/es/contenidos/urbanismo | PGOU Alicante, licencias | ES | Yes | Medium | Cross-reference with RAIP/CV. |

---

## 5. STR (Short-Term Rental) Regulation — Per Community

**The single highest yield-killer risk factor in Spanish property analysis.** Every investor brief must include current STR status for the target municipality.

| Community | Current regulation | Official source / Boletín | Key restrictions | Confidence |
|---|---|---|---|---|
| **Andalucía** | Decree 31/2024 (Feb 2024) — Vivienda con Fines Turísticos (VFT). Registration in RTA. | BOJA + BOE | No absolute ban; registration required; community of owners can vote 50%+1 to prohibit STR in building. | High |
| **Catalunya / Barcelona** | Barcelona: no new licences since 2015 (PEUAT 2017); Supreme Court confirmed; ~9,500 licences expire by Nov 2028. Outside Barcelona: CCAA framework under revision. | DOGC | **Barcelona effectively banned for new apartments by 2028.** Hotel-only city centre. Catalan coast under pressure. | High |
| **Illes Balears** | PIAT 2020 (Mallorca) — STR capped at 115k places island-wide; saturated zones no new licences; 60 days/year; fees up to €14k. ITS up 66-200% peak summer. New moratorium on multi-family apartment STR in 2025 measures. | BOIB | Only single-family unifamiliar can get new licences subject to PIAT caps. | High |
| **Canarias** | Ley 6/2025 (Dec 2025) — 5-year moratorium on new STR registrations; 10% municipal cap (20% green islands); municipalities take lead role. | BOC: https://www.gobiernodecanarias.org/boc/2025/246/4229.html | **Most restrictive new law in Spain (2025).** New STR blocked until ~2030. Existing can apply for "consolidated tourist use" within 5-year window. | High |
| **Comunitat Valenciana** | No island-style cap; registration with Turisme CV; Ayuntaments can impose local moratoria. Valencia city studying restrictions. | DOGV | Less restrictive at CCAA level; watch municipal restrictions in Alicante, Dénia, Jávea. | Medium |
| **Madrid CCAA** | Moratorium on new STR licences for "almendra central" of Madrid city; community of owners veto power. | BOCM | Partial moratorium; rest of CCAA largely unrestricted at CCAA level. | Medium |
| **País Vasco** | Registration required; no blanket ban; Ayuntaments can restrict by zone. | BOPV | Relatively permissive vs Balears/Canaries. | Medium |

---

## 6. Coastal Protection — Ley de Costas / DPMT

| Instrument | URL | Coverage | Confidence |
|---|---|---|---|
| Ley de Costas (Ley 22/1988 + Ley 2/2013 + RD 876/2014) | https://www.boe.es/buscar/act.php?id=BOE-A-1988-18762 | DPMT, servidumbre de protección (100m), servidumbre de tránsito (6m public) | High |
| MITECO — Deslinde DPMT geoportal | https://www.miteco.gob.es/en/costas/temas/procedimientos-gestion-dominio-publico-maritimo-terrestre.html | Completed deslinde lines, pending proceedings, concessiones; WMS via datos.gob.es | High |
| SNCZI Coastal Flood Zones | https://sig.miteco.gob.es/snczi/ | Coastal + riverine flood risk T=10/50/100/500 | High — post-DANA Valencia 2024 mandatory check |

---

## 7. EU Funds / Next Generation EU / PRTR

| Source | URL | Coverage | Confidence | Notes |
|---|---|---|---|---|
| Spain PRTR | https://www.lamoncloa.gob.es/temas/fondos-recuperacion | National — €69.5bn | High | Componente 2: €3.42bn for 510k home renovations; PREE500, PIREP urban regeneration. |
| Portal PRTR — MTDFP | https://digital.gob.es/en/ministerio/prtr | National | High | Tracks milestones per component. |
| Junta de Andalucía — PRTR | https://www.juntadeandalucia.es/haciendayadministracionpublica/fondoseuropeos | Andalucía | Medium | Each CCAA has equivalent page. |
| EU CINEA project page | https://cinea.ec.europa.eu | EU | High | CEF transport grants: €750m+ Extremadura-Madrid HSR; €235m Évora-Caia. |

---

## 8. City "Books" / Architectural Archives

| Source | URL | Coverage | Confidence | Notes |
|---|---|---|---|---|
| COAM — Biblioteca y Servicio Histórico | https://www.coam.org/servicios/servicios/biblioteca-y-servicio-historico/ | Madrid metro | High | 26,500 book titles, 2,100 periodicals, 100k+ articles. Madrid urban transformation documentation. |
| COAC — Arxiu Històric | https://www.centreobertarquitectura.com/en/explore/historical-archive/ | Catalonia + Barcelona | High | 2M documents from 180+ architects. One of Europe's most important architecture archives. |
| arquitecturacatalana.cat | https://www.arquitecturacatalana.cat/en | Catalonia | High | Catalan architecture 1714-present. |
| ETSAM | https://etsam.aq.upm.es | National | Medium | UPM affiliation for full library access. |
| Portal Virtual Fotográfico (Fundación Arquitectura COAM) | https://portalvirtualfotografico.es/en/archive/servicio-historico-fundacion-arquitectura-coam/ | Madrid | Medium | Historical Madrid photographs of urban transformation. |

---

## 9. Open Data Hubs / Statistical Portals

| Source | URL | Coverage | API | Confidence |
|---|---|---|---|---|
| datos.gob.es | https://datos.gob.es | National aggregator | REST CKAN | High |
| INE | https://www.ine.es/en/ | National + provincial + municipal | JSON-stat (INEbase) | High |
| Eurostat — Housing Data | https://ec.europa.eu/eurostat/web/housing-price-statistics | EU + national | SDMX/REST | High |
| ECB Data Portal — Residential Property | https://data.ecb.europa.eu/data/datasets/RESR | Euro area | REST | High |
| Banco de España — Statistical Database | https://www.bde.es/webbe/en/estadisticas/ | Spain | Open data download | High |

---

## 10. MCP / Agent Integration Recommendations

| Source | Recommended integration | Priority | Friction | Notes |
|---|---|---|---|---|
| **Catastro INSPIRE WFS / WMS** | Direct HTTP calls to OVC WFS endpoints (no key, no auth). Parse GML/GeoJSON for parcel polygons, area, use, year of construction. | P1 — use immediately | Low | R package CatastRo as reference. ATOM bulk for large areas. |
| **SIU** | Fetch from datos.gob.es (CSV/JSON). Index by municipio code. Use to know which CCAA portal to consult. | P1 | Low | Static, annual refresh; cache locally. |
| **RPUC (Catalunya)** | Web scrape + PDF parsing per municipality. Cartography via MUC WMS. | P1 for Barcelona | Medium (JS portal) | No public WFS for documents; cache plans on first retrieval. |
| **SNCZI flood WMS** | OGC WMS call for bbox of target property. | P1 — pre-purchase check | Low | MITECO endpoint documented. |
| **DPMT WMS (coastal)** | OGC WMS bbox query. Return DPMT yes/no + zone type. | P1 for coastal | Low | datos.gob.es WMS endpoint. |
| **IDEIB / MUIB (Balears)** | MapServer REST endpoint supports ArcGIS REST API queries. | P1 for Balearic | Low–Medium | Returns JSON. More ergonomic than WMS. |
| **IDECanarias / GRAFCAN WMS** | Standard OGC WMS. | P1 for Canaries | Low | Layer enumeration upfront. |
| **Registradores Estadística Registral** | Quarterly Excel/CSV from datos.gob.es. | P1 | Low | Province-level price + volume. |
| **INE APIs (IPV, ETDP, Padrón)** | INE JSON-stat — no key. e.g. `https://servicios.ine.es/wstempus/js/ES/DATOS_TABLA/25171?nult=8`. | P1 | Low | Generous rate limits. |
| **SIT CM + geoEuskadi + SITMurcia** | WMS GetFeatureInfo at coordinate. | P2 | Low–Medium | Per-CCAA layer-name configuration. |
| **Visor GVA / PATIVEL** | WMS from `https://visor.gva.es`. | P2 | Medium | IDEV catalogue lists endpoints. |
| **SITU@ (Andalucía)** | Web scrape + PDF download. JSF SPA — POST mimicry or Selenium. | P2 | High (JSF SPA) | Worth investing given Costa del Sol priority. |
| **BOE / BOJA / BOC / BOIB / DOGC / DOGV** | Web fetch + PDF parse for STR regulation. | P2 | Low | Search "vivienda turística", "vivienda vacacional", "uso turístico". |
| **ADIF project pages** | Web fetch + parsing of project status pages. | P3 | Medium | For Forward-Looking Intelligence. Track phases. |
| **Registradores full registry (microdata)** | Paid; deferred. | Deferred | N/A | |
| **Idealista / Fotocasa** | Block bots (DataDome / Cloudflare). Idealista API exists but invitation-only. | P3 (assess v1.5) | Very High | Listing data is the holy grail; INE/Registradores comparables likely sufficient for v1. |
| **geoEuskadi UDALPLAN** | Annual GIS dataset (shapefile/GeoJSON) download. | P3 | Low | Cleanest data in Spain. |
| **COAM / COAC archives** | Manual research only. | P4 | Very High | Deep due-diligence on specific buildings. |

---

## Paid (Deferred — Out of Scope v1)

Per master_plan §17.

| Source | URL | What it adds | Why deferred |
|---|---|---|---|
| Registradores.org — full transaction microdata | https://www.registradores.org | Individual transactions with price, buyer type, financing | Quarterly aggregates sufficient for v1 |
| Idealista Data / Intelligence | https://www.idealista.com/data/ | Listing-level historical price series, rental yield maps, demand indices | No free API; commercial product |
| Fotocasa Pro | https://www.fotocasa.es | Listing analytics | Same |
| TINSA / Tecnocasa | https://www.tinsa.es | Professional AVM | Paid API |
| JLL / Savills market reports | Various | Institutional-grade analysis, prime yield | Paid; institutional only |
| Nota Simple (Registro de la Propiedad) | https://www.registradores.org | Property ownership chain, charges, liens | €9.02 per nota simple; v1.5 essential for due diligence |

---

## 11. Summary

**Total sources identified:** 62 distinct, plus 13 future-infrastructure projects.

**Top 3 highest-confidence, highest-value sources:**

1. **Catastro INSPIRE WFS** — Open, no key, machine-readable, nationwide parcel + building data. Foundation of any Spanish property data pipeline.
2. **SIU (Sistema de Información Urbana)** — Authoritative national index of municipal planning instruments. Routing layer for agents.
3. **Registradores — Estadística Registral Inmobiliaria** — Best free transaction price series in Spain. Quarterly, province-level.

**Coverage by priority zone:**

- Madrid: Strong (SIT CM, Geoportal, CONEX, SIU, Catastro, Registradores).
- Barcelona: Excellent (RPUC best-in-class; AMB; city portals).
- Costa del Sol: Good for plans (SITU@ with friction; SITMA Marbella); Tren Litoral planning-phase. DPMT critical.
- Costa Blanca: Good (RAIP CV, Visor GVA, PATIVEL). Flood-risk check essential post-DANA.
- Balearics: Good (IDEIB/MUIB, PTI, PIAT Mallorca); Menorca PTI URL needs verification.
- Canaries: Good (GRAFCAN, IDECanarias, BOC for STR); infrastructure still study-phase.
- País Vasco: Good (geoEuskadi/UDALPLAN — cleanest data in Spain).
- Galicia: Adequate (lower priority).
- Murcia: Adequate (data model rolling out through 2026).

**Thin coverage:**
- Benahavís, Sotogrande/San Roque municipal portals not individually confirmed.
- Ibiza individual Ayuntament portals not verified beyond IDEIB/PTI.
- Menorca PTI direct URL needs live verification.

**Critical agent-design warning:** Spain's planning system is asymmetrically autonomous. The same legal question ("can I build here?") requires checking:
1. National Catastro + DPMT + SNCZI
2. CCAA-level plan (RPUC/RAIP/SIT/UDALPLAN)
3. Municipal PGOU/NNSS
4. Supramunicipal instruments (PTI/POT/PATIVEL)

No single source answers the question. Agent architecture must compose these in sequence.

---

## Document Control

| Field | Value |
|---|---|
| Document number | 13c |
| Title | Spain — Urban Planning, Future Development, Architecture & Infrastructure: Free/Public Data Sources |
| Status | Draft |
| Version | 0.1 |
| Last updated | 2026-05-07 |
| Authored by | data-source-researcher sub-agent (acb69584e718fc29c); persisted by parent agent |
| Pending Slava review | Yes |
| Known gaps | Benahavís/Sotogrande municipal portals; Ibiza individual Ayuntaments; Menorca PTI URL verification |
| Next action | Incorporate into plan doc 13 alongside GR/CY/PT research |
