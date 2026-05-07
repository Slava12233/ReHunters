# Data Sources: Urban Planning, Future Development & Infrastructure
## Cyprus (CY) and Portugal (PT)

**Document number:** 13b (partial — CY + PT urban-planning slice)
**Status:** Draft v0.1
**Date:** 2026-05-07
**Author:** Data Source Researcher (agent)
**Purpose:** Forward-Looking Intelligence team (Team 4) and Data Sources inventory (Plan doc 13)
**Scope note:** Free/public sources only as primary recommendations. Paid sources listed under "Paid (deferred)" per master_plan §17.

---

## Research notes and caveats

- Research conducted 2026-05-07 via live web search and page fetch.
- Cyprus: Republic of Cyprus government-controlled territory is the primary scope. Northern Cyprus (TRNC) treated separately under §6 as a special-case category.
- Portugal: Continental Portugal is the primary scope; Madeira and Azores have autonomous regional administrations with separate plan hierarchies — noted where relevant.
- "Confidence" reflects the researcher's certainty that the source exists, is current, and works as described — not the quality of the underlying data.
- URLs verified by fetch or confirmed in official search results at research date. URLs for deep pages within portals (e.g. WMS endpoints) are provided where found; some may require further navigation from the root portal.
- No paid data providers are included as primary sources.

---

---

# CYPRUS (CY)

**Geographic priority:** Limassol, Paphos, Larnaca, Nicosia, Ayia Napa/Protaras

---

## CY-1 Statutory Plans

The Cyprus planning hierarchy has three tiers: (1) Island Plan / Policy Statement (Δήλωση Πολιτικής) covering the whole government-controlled territory; (2) Local Plans (Τοπικό Σχέδιο) for each major urban area; (3) Area Schemes (Σχέδιο Περιοχής) for specific smaller localities. The Department of Town Planning and Housing (DTPH), under the Ministry of Interior, is the authoring body.

| Source name | URL | What it covers | Geographic granularity | Language | Free? | Access mode | API key? | Update cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| DTPH — Department of Town Planning and Housing (main portal) | https://www.moi.gov.cy/moi/tph/tph.nsf/home_en/home_en | Policy portal: legislation, planning objection procedures, contact details, links to plans | Island-wide | EL / EN | Yes | UI (browser) | No | Irregular | High | Entry point for all statutory plan documents. Actual plan PDFs require navigation within the site; not all are directly linked from the home page. |
| Policy Statement for the Countryside (Δήλωση Πολιτικής) | https://www.moi.gov.cy/moi/tph/tph.nsf/home_en/home_en | Covers all government-controlled territory outside formal Local Plan areas; defines land-use zones for rural settlements and protected areas | Island-wide (outside Local Plan areas) | EL / EN | Yes | UI / PDF download | No | Revised periodically; last major revision 2022 | Medium | The Policy Statement exists and is referenced officially but the direct PDF download link was not confirmed at research date. Navigate from DTPH main portal under "Development Plans". |
| Local Plan — Limassol | https://www.moi.gov.cy/moi/tph/tph.nsf/home_en/home_en | Limassol urban area: land-use zones, building density coefficients, permitted uses, coastal strip designations | Limassol municipality and surrounding areas | EL (primary), EN (partial) | Yes | UI / PDF download | No | Revised ~every 10 years | Medium | Navigate from DTPH portal. Plan text in Greek; English summaries for some sections. Direct URL not confirmed; requires portal navigation. |
| Local Plan — Nicosia | https://www.moi.gov.cy/moi/tph/tph.nsf/home_en/home_en | Nicosia urban area planning zones | Nicosia municipality | EL (primary) | Yes | UI / PDF | No | Periodic | Medium | Same access route as Limassol Local Plan. |
| Local Plan — Larnaca | https://www.moi.gov.cy/moi/tph/tph.nsf/home_en/home_en | Larnaca urban area planning zones | Larnaca municipality | EL (primary) | Yes | UI / PDF | No | Periodic | Medium | Same access route. |
| Local Plan — Paphos | https://www.moi.gov.cy/moi/tph/tph.nsf/home_en/home_en | Paphos urban area planning zones | Paphos municipality | EL (primary) | Yes | UI / PDF | No | Periodic | Medium | Same access route. |
| Planning Zones Map (SHP/KMZ) — data.gov.cy | https://www.data.gov.cy/en/group/41 | Published planning zones of the Republic of Cyprus in vector format; CC-BY licence | Island-wide | EL (attribute labels) | Yes | Download (SHP, KML, KMZ, XLSX) | No | Irregular; dataset version noted on portal | High | Direct shapefile download confirmed. Critical layer for GIS overlay work. Produced by DTPH. |
| Land Use (INSPIRE) — data.gov.cy | https://www.data.gov.cy/en/group/41 | Planning zones in polygon form, INSPIRE-compliant; WMS and REST endpoints available | Island-wide | EL / INSPIRE standard | Yes | WMS, REST, GML, JSON | No | Irregular | High | INSPIRE-compliant WMS; can be consumed directly in QGIS or similar. Four formats confirmed available. |
| DTPH Open Data group | https://www.data.gov.cy/en/group/41 | Four datasets: Land Use (INSPIRE), Planning Zones Map, Local Authority Boundaries, Annual Planning Application Statistics | Island-wide | EL / EN (portal interface) | Yes | Download (SHP, CSV, XLSX, KML) | No | Annual (statistics); irregular (cartography) | High | All four datasets confirmed at research date. Annual statistics show permit application volumes by district — useful for market activity proxies. |

**Agent integration note:** The Planning Zones SHP from data.gov.cy is the most actionable layer for automated zone lookups. The INSPIRE WMS endpoint from data.gov.cy can be queried against a coordinate pair to retrieve the planning zone designation without a UI.

---

## CY-2 Department of Lands and Surveys (DLS) / Land Registry

The DLS is the sole authoritative land registry in the Republic of Cyprus. It holds cadastral parcel records, title deeds, encumbrances, valuations (General Valuation), and survey plans. Significant portions are accessible free via the geoportal.

| Source name | URL | What it covers | Geographic granularity | Language | Free? | Access mode | API key? | Update cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| DLS Portal (main) | https://portal.dls.moi.gov.cy/en/ | Central hub for all DLS services: interactive maps, INSPIRE feeds, application forms, fees schedule, statistics, legislation | Island-wide | EL / EN | Yes (for viewing); fees apply for official certificates | UI / links to sub-systems | No | Continuous | High | Public browsing of map viewer and INSPIRE services confirmed free. Official title deed extracts are paid. |
| DLS Interactive Map Viewer / INSPIRE Geoportal | https://eservices.dls.moi.gov.cy/#/national/inspiregeoportalmapviewer | Free public viewer: cadastral parcels, buildings, aerial photos, planning zones, topographic sheets, General Valuation values | Parcel-level island-wide | EL / EN | Yes, anonymous | UI (map viewer) | No | Continuous for cadastral; periodic for aerials | High | Confirmed publicly accessible. Shows parcel boundaries, block boundaries, land use zones, and General Valuation (assessed value). High-value free layer. |
| Cadastral Parcels WMS — INSPIRE | https://weba.dls.moi.gov.cy/arcgis/rest/services/INSPIRE/CP_CadastralParcels/MapServer/exts/InspireView/service | INSPIRE-compliant WMS for cadastral parcels | Parcel-level island-wide | EN (INSPIRE standard) | Yes | WMS | No | Continuous | High | Direct WMS endpoint confirmed via data.gov.cy metadata. Consumable in QGIS without API key. |
| Cadastral Parcels WFS — INSPIRE | https://weba.dls.moi.gov.cy/arcgis/rest/services/INSPIRE/CP_CadastralParcels/MapServer/exts/InspireFeatureDownload/service | WFS download of cadastral parcel polygons with attributes | Parcel-level island-wide | EN (INSPIRE standard) | Yes | WFS | No | Continuous | High | Direct WFS endpoint confirmed. Enables bulk parcel data download for specific areas. |
| Cyprus INSPIRE Geoportal (gov.cy gateway) | https://www.gov.cy/en/service/cyprus-inspire-geoportal/ | Government landing page for INSPIRE compliance; links to DLS map viewer and national INSPIRE catalogue | Island-wide | EN | Yes | UI / links | No | Maintained | High | Gateway page; navigate from here to map viewer and download services. |
| DLS e-Services (paid services) | https://eservices.dls.moi.gov.cy/ | Title deed searches, encumbrance certificates, official cadastral plan copies, immovable property registration | Parcel-level | EL / EN | Paid (fee schedule on portal) | UI / logged-in portal | Login required | Continuous | High | Official certificates require login and fees. Free viewers show the same parcel geometry. |
| Annual Statistics (DLS) | https://portal.dls.moi.gov.cy/en/ | Property transaction statistics, sale volumes, mortgage registrations by district | District level | EL / EN | Yes | PDF / UI | No | Annual | Medium | Navigate to "Statistics" section from DLS Portal. Useful for transaction volume proxies. |

**Agent integration note:** The INSPIRE WMS/WFS endpoints are the core machine-readable access points. A coordinate lookup against the WMS returns the cadastral parcel polygon and block reference. General Valuation values are visible in the interactive map viewer but not exposed via a confirmed public API — scraping the UI would be required.

---

## CY-3 Building Permits

From 1 July 2024, building permit authority was transferred from municipalities to Local Government Organisations (LGOs) and the IPPODAMOS (HIPPODAMUS) electronic system became mandatory for all applications.

| Source name | URL | What it covers | Geographic granularity | Language | Free? | Access mode | API key? | Update cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| DTPH / IPPODAMOS Portal (application submission) | https://hippodamus.tph.moi.gov.cy/ | Electronic submission and tracking of planning permits and building permits; mandatory from July 2024 | Island-wide | EL | Login required for submission; limited public view | UI | No | Continuous | High | Applicants must register. Public search of submitted/approved applications not confirmed at research date — this appears primarily a submission workflow tool, not a public permit register. |
| Building Permits (gov.cy official service page) | https://www.gov.cy/en/service/building-permits/ | Official guidance on building permit process; links to IPPODAMOS and LGO contacts | Island-wide | EN | Yes | UI (informational) | No | Maintained | High | Explains the post-July 2024 system. Good orientation but no raw permit data. |
| Planning Permits (gov.cy official service page) | https://www.gov.cy/en/service/planning-permits/ | Official guidance on planning permit process | Island-wide | EN | Yes | UI (informational) | No | Maintained | High | Parallel to building permits page. |
| Building Permits Statistics — gov.cy (monthly) | https://www.gov.cy/en/economy-and-finance/building-permits-april-2025/ | Monthly statistical releases: number of permits, floor area, value, by district and type | District level | EN | Yes | UI / PDF | No | Monthly, ~6-8 week lag | High | Monthly series going back years. Key macro signal for construction pipeline. Published by Statistical Service of Cyprus (CYSTAT). |
| CYSTAT — Statistical Service of Cyprus (building permit series) | https://www.cystat.gov.cy/ | Full statistical series for building permits, including historical data | District level | EL / EN | Yes | UI / Excel / PDF | No | Monthly | High | Navigate to "Construction" theme. Full historical series available for download. |

**Agent integration note:** There is no confirmed public API or bulk download for individual permit records (applicant, address, permit type, approval status). The gov.cy monthly statistical releases are the best free machine-readable aggregate signal. Individual permit searches would require direct contact with LGOs or IPPODAMOS login access.

---

## CY-4 Major Infrastructure Plans

| Source name | URL | What it covers | Geographic granularity | Language | Free? | Access mode | API key? | Update cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| City of Dreams Mediterranean (Limassol) — Wikipedia | https://en.wikipedia.org/wiki/City_of_Dreams_Mediterranean | Europe's largest integrated resort (500-room hotel, 7,500 sqm casino, Limassol Zakaki); opened July 2023; Phase 2 developments ongoing | Limassol west (Zakaki) | EN | Yes | UI | No | As events occur | High | Fully opened 2023. Confirmed 3M+ visitors in 2024. Primary reference for location and scale; check Melco Resorts official site for current expansion plans. |
| Melco Resorts — City of Dreams Mediterranean | https://www.melco-resorts.com/en/properties-cod-Mediterranean.html | Official operator's page; expansion plans and amenities | Limassol | EN | Yes | UI | No | Irregular | High | Source for upcoming Phase 2 components and investment scale. |
| Larnaca Port and Marina Redevelopment — Cyprus Mail coverage | https://cyprus-mail.com/2025/05/14/transport-minister-confirms-progress-on-larnaca-marina-and-port-redevelopment | €1.2bn redevelopment; original Kition Ocean Holdings concession terminated May 2024; state-directed programme underway; marina dredging targeting late 2025 | Larnaca seafront | EN | Yes | UI | No | As events occur | High | Kition concession terminated; state is now managing sub-projects directly. Monitor Cyprus Mail for status updates. Official government communications at https://www.gov.cy |
| Vasiliko LNG Terminal — Ministry of Energy | https://hydrocarbons.gov.cy/en/energy-infrastructures/lng-terminal | FSRU-based LNG receiving terminal at Vasiliko (Limassol district); CMC-LNG consortium; status: construction advanced | Vasiliko, Limassol district | EN | Yes | UI | No | Periodic | High | Official ministry page. CMC-LNG operator site: https://cmc-lng.com.cy/ — affects industrial land values in Vasiliko area. |
| EastMed Pipeline — OilCyprus | https://oilcyprus.com/infrastructure/eastmed-pipeline | Proposed offshore pipeline: Israel/Cyprus/Greece/Italy; complementary to Vasiliko LNG; currently on hold (US withdrew support 2022) | Offshore + Vasiliko onshore | EN | Yes | UI | No | As events occur | Medium | Project status uncertain as of research date. Follow for potential reinstatement. |
| Paphos–Polis Motorway (A7) — update | https://blog.anisad.com/paphos-polis-motorway-transforming-travel-and-boosting-cyprus-economy/ | Planned 4-lane motorway linking Paphos city with Polis Chrysochous; original contractor terminated; re-tendered 2025; completion target ~2031 | Paphos district northwest | EN | Yes | UI | No | As events occur | High | 30% complete as of 2024. New contractor appointment in progress 2025. Significant impact on Paphos–Latchi corridor property values. |
| Cyprus Road Network — EIB €100m programme | https://www.eib.org/en/press/all/2024-523-cyprus-receives-eur100-million-eib-loan-for-extensive-road-upgrades | EIB-backed €100m loan for motorway, regional and rural road upgrades; 4th EIB road loan to Cyprus | Island-wide | EN | Yes | UI | No | Project lifecycle | High | Lists broad programme; specific project-level GIS data not publicly available. Monitor via Cyprus Roads Department: https://www.mcw.gov.cy |
| Larnaca and Paphos Airport Expansion — Hermes Airports Phase II | https://www.hermesairports.com/corporate/press-office/media-releases/hermes-airports-the-foundation-stone-for-phase-ii-development-works-of-larnaka-and-pafos-airports-h | €170m expansion; Larnaca: +20,000 sqm, capacity to 12.4M pax; Paphos: concurrent works; foundation stone laid June 2025 | Larnaca and Paphos airports | EN | Yes | UI | No | Project lifecycle | High | Foundation stone laid June 5, 2025. Completion estimated ~30 months from launch. Affects catchment-area property demand in both cities. |
| Cyprus Transport Ministry — policies and projects 2025 | https://www.kiprinform.com/en/cyprus_news/transport-minister-outlines-cyprus-transport-policies-and-projects-for-2025/ | Overview of 2025 transport programme: highways, ports, airports, public transport, electromobility | Island-wide | EN | Yes | UI | No | Annual | High | Useful annual summary. Official ministry releases via: https://www.mcw.gov.cy |
| Ayia Napa Marina | https://www.tourinvestcyprus.org.cy/invest-in-cyprus/ | €220m marina development at Ayia Napa; private development; completion stages ongoing | Ayia Napa, Famagusta district | EN | Yes | UI | No | As events occur | Medium | Official marina site: check Ayia Napa Marina Ltd. Affects property values on the Protaras–Paralimni–Ayia Napa corridor. |

---

## CY-5 Republic of Cyprus Open Data

| Source name | URL | What it covers | Geographic granularity | Language | Free? | Access mode | API key? | Update cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| data.gov.cy — National Open Data Portal | https://www.data.gov.cy/en | 1,200+ datasets from 94 organisations; covers planning zones, cadastral data, permits statistics, addresses (INSPIRE), socioeconomic data | Varies: island-wide to parcel-level | EL / EN | Yes | UI / download (CSV, SHP, JSON, KML, XML) | No (CKAN API available without key) | Dataset-dependent | High | CKAN-based portal; supports API queries. Department of Town Planning and Housing has 4 confirmed datasets (see CY-1 above). |
| Geospatial Information Portal (geoportal.gov.cy) | https://www.geoportal.gov.cy/MOI/DLS/geoportal/geoportal.nsf/index_en/index_en?OpenDocument= | Spatial data catalogue and map viewer gateway; links to INSPIRE services, DLS map viewer, EuroGeonames | Island-wide | EL / EN | Yes | UI / WMS links | No | Maintained | High | Acts as the national geoportal gateway. Navigate to DLS interactive map viewer and INSPIRE catalogue from here. |
| Cyprus INSPIRE GeoPortal (gov.cy) | https://www.gov.cy/en/service/cyprus-inspire-geoportal/ | INSPIRE-compliant national spatial data infrastructure; cadastral parcels, addresses, land use, administrative units | Island-wide | EN | Yes | UI / WMS / WFS | No | Continuous | High | Official government gateway page for INSPIRE services. Aggregates DLS and other ministry spatial feeds. |
| INSPIRE Addresses Download Service | https://www.data.gov.cy/en/resource/1500 | Authoritative address point dataset (INSPIRE Annex I) | Island-wide, address-level | EL / EN | Yes | WFS / ATOM | No | Periodic | High | Useful for geocoding property listings. |
| Local Authority Boundaries Map | https://www.data.gov.cy/en/group/41 | Municipal and community boundary polygons; reflects 2024 LGO reform | Island-wide | EL / EN | Yes | KMZ / KML download | No | Updated post-LGO reform | High | Essential reference layer for any local-authority-scoped analysis. |

---

## CY-6 Buffer Zone and Northern Cyprus

**Critical legal context:** The Republic of Cyprus does not recognise the "Turkish Republic of Northern Cyprus" (TRNC). Property in the north belongs legally to displaced Greek Cypriot owners in most cases. Purchasing or using property in the north without proper legal advice carries serious legal risk under ROC law.

| Source name | URL | What it covers | Geographic granularity | Language | Free? | Access mode | API key? | Update cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| UNFICYP — About the Buffer Zone | https://unficyp.unmissions.org/en/about-buffer-zone | Official UN description of the 180km buffer zone, Civil Use Areas, crossing points, and civilian access rules | Buffer zone (Paralimni to Kato Pyrgos) | EN | Yes | UI | No | As events occur | High | Authoritative source on the buffer zone geography. Properties adjacent to or within the zone have special planning and access considerations. |
| TRNC TAKBIS (land registry digitisation) | https://the-northcyprus.com/trnc-goes-digital-turkiye-launches-advanced-land-registry-system-in-northern-cyprus/ | TAKBIS system (Turkey's land registry platform deployed in TRNC): parcel data, mobile inquiry; 3D city models under development | Northern Cyprus (not ROC) | TR (primary) | Unknown / likely partially free for inquiry | UI / mobile app | Unknown | As developed | Low | TRNC system deployed with Turkish TKGM support. No confirmed public API or open data feed at research date. Not recognised by ROC or EU. |
| TRNC Property Title Deed Types — reference | https://en.velesproperty.agency/titul-na-nedvizhimost-na-severnom-kipre/ | Explanation of TRNC deed types (TRNC title, TMD exchange deed, pre-1974 ROC equivalent title) | Northern Cyprus | EN | Yes | UI | No | Maintained | Medium | Important due-diligence reference for REHunter when a client enquires about northern Cyprus property. ROC law risk must be flagged. |
| ROC Immovable Property Commission (IPC) | https://www.hkk.gov.cy/ | Compensation/exchange/restitution mechanism for pre-1974 Greek Cypriot properties in the north; decisions are binding on TRNC | Northern Cyprus (displacement claims) | EL / EN / TR | Yes | UI | No | Ongoing (case-by-case) | High | Useful for checking whether a specific parcel in the north has an active IPC claim. |

**Agent integration note:** For properties in government-controlled territory near the buffer zone boundary, the INSPIRE cadastral data from DLS includes zone designations that indicate proximity to the buffer zone. Properties within or adjacent to the buffer zone require legal sign-off before any valuation.

---

## CY-7 Coastal Zone Management

| Source name | URL | What it covers | Geographic granularity | Language | Free? | Access mode | API key? | Update cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| Foreshore Protection Law (reference) | https://www.spitakimou.com.cy/en/discover/first-time-buyer/zoning-laws-cyprus | 91.44m (100 yards) no-build strip from the high-water mark; public foreshore under Foreshore Protection Law (Cap. 56); applies island-wide | Coastal strip island-wide | EN | Yes (reference article) | UI | No | Law is long-standing | Medium | The law itself is in the Cyprus Gazette. This third-party article explains it clearly. The DLS interactive map viewer shows the coastal protection strip designation in planning zones. |
| Maritime Spatial Planning (MSP) — EU Platform | https://maritime-spatial-planning.ec.europa.eu/msp-roadmap/msp-around-the-world/europe/cyprus/ | Cyprus MSP framework (Law 114(I)/2017, amended 2021); maritime spatial plan boundaries and Exclusive Economic Zone | Territorial waters + EEZ | EN | Yes | UI | No | As plan evolves | Medium | The maritime spatial plan affects offshore energy and port development that influences coastal real estate. Plan document published in Official Gazette. |
| Cyprus Planning Zones — coastal designations | https://www.data.gov.cy/en/group/41 | Coastal zone planning designations embedded in Planning Zones SHP (see CY-1) | Parcel-level coastal | EL | Yes | SHP download | No | Irregular | High | The Planning Zones shapefile from DTPH includes coastal zone categories. Cross-reference with DLS parcel viewer to see coastal restrictions on a specific parcel. |
| Town and Country Planning Law — SBA Ordinance 2022 (reference) | https://www.sbaadministration.org/home/legislation/01_02_09_05_ORDINANCES/01_02_09_05_63_ORD_2022/20220513_ORD-10_G2023.pdf | Planning regulations as applied in the Sovereign Base Areas; useful comparative reference for TCP Law interpretation | SBAs (Akrotiri, Dhekelia) | EN | Yes | PDF | No | Statutory | Medium | Covers TCP Law provisions applicable in the SBAs; useful for understanding the base legislation behind coastal restrictions. |

---

## CY-8 Tourism Strategy 2030 and Tourism Development Plans

| Source name | URL | What it covers | Geographic granularity | Language | Free? | Access mode | API key? | Update cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| National Tourism Strategy 2030 — full document | https://www.visitcyprus.com/wp-content/uploads/files/National_Tourism_Strategy_2030.pdf | Full strategy: year-round tourism, quality upgrading, digital/sustainability targets; investment priority areas; marina and golf course development targets | Island-wide | EN | Yes | PDF download | No | Strategy issued ~2021; reviewed periodically | High | Direct PDF link confirmed. Contains investment pipeline map for marinas, golf courses, and resort developments. Critical for Forward-Looking Intelligence team. |
| Deputy Ministry of Tourism — programmes portal | https://www.fundingprogrammesportal.gov.cy/en/programs/programmes-of-the-deputy-ministry-of-tourism/ | Funding programmes for tourism enterprises; rural and remote area support; PRR-linked tourism investments | Island-wide | EN | Yes | UI | No | Programme-cycle based | High | Lists current incentivised development areas. RRF €20M+ directed to tourism businesses. |
| TourInvest Cyprus — investment pipeline | https://www.tourinvestcyprus.org.cy/invest-in-cyprus/ | Official investment promotion for tourism sector; lists major resort, marina, and golf developments under development | Island-wide | EN | Yes | UI | No | Irregular | Medium | Maintained by the Deputy Ministry. Some project data may lag; cross-reference against news sources for current status. |
| Ayia Napa Marina project | https://sunshadowinvest.com/larnaca-new-marina-investment-opportunity/ | €220M Ayia Napa Marina; private development affecting Famagusta district coastal property | Ayia Napa | EN | Yes | UI | No | As events occur | Medium | Third-party investment site; useful for project parameters. Official marina developer communications more authoritative. |
| Tourism Policy (3km coastal zone rule) | https://www.cyprusnet.com/article/cyprus-town-planning-and-housing.html | Under the Hotel Accommodation Law and TCP Law: 3km coastal tourism development zone affecting hotel densities | 3km inland from all coastlines | EN | Yes | UI (reference article) | No | Ongoing regulatory | Medium | The 3km zone is referenced in law; it is embedded in the Local Plans. See DLS map viewer for zone-level confirmation. |

---

## CY-9 Cyprus Investment Promotion Agency (Invest Cyprus)

| Source name | URL | What it covers | Geographic granularity | Language | Free? | Access mode | API key? | Update cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| Invest Cyprus — official agency | https://www.investcyprus.org.cy/ | FDI pipeline, investment facilitation, sector focus areas; periodic "top investments" lists | Island-wide | EN | Yes | UI | No | Irregular (news/press) | High | Official investment promotion body. Lists major confirmed FDI projects. Annual summary (e.g. "12 investments that defined 2024") is a useful structured source. |
| Invest Cyprus — top 12 investments 2024 | https://www.investcyprus.org.cy/the-12-foreign-investments-that-have-defined-2024-in-cyprus/ | Named major real estate and business FDI projects for 2024 | Island-wide | EN | Yes | UI | No | Annual | High | Includes Limassol Hills (€400M), golf resort (€400M), historic cinema tower (€45M). Specific enough to trigger Forward-Looking Intelligence analysis. |
| CIP Registry — former citizenship programme | https://cipregistry.mof.gov.cy/en/ | Registry of service providers for the now-cancelled Cyprus Investment Programme (citizenship-by-investment, terminated Nov 2020) | Island-wide | EN | Yes | UI | No | Historical / static | High | Programme is closed. Registry useful for historical reference of which areas received CIP-driven development. |

---

## CY-10 Citizenship / Permanent Residency Programmes

| Source name | URL | What it covers | Geographic granularity | Language | Free? | Access mode | API key? | Update cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| Cyprus Investment Programme — Wikipedia (historical) | https://en.wikipedia.org/wiki/Cyprus_Investment_Programme | Full history of the golden passport scheme (€2M+ investment requirement, min. €500k residential property; terminated Nov 2020); geographic distribution of qualifying developments | Historical (all districts) | EN | Yes | UI | No | Historical | High | Programme closed. Historically drove luxury residential demand in Limassol, Paphos, Larnaca. Useful context for current resale market in former CIP-qualifying stock. |
| Cyprus Golden Visa / Permanent Residency (current scheme) | https://www.moi.gov.cy/moi/crmd/crmd.nsf/home_en/ | Current scheme: Regulation 6(2) — min. €300,000 investment in new residential property; Civil Registry and Migration Department (CRMD) is the application body | Island-wide; qualifying property must be new | EN | Yes | UI (information) | No | Ongoing; threshold may increase (€500k under discussion) | High | CRMD is the processing body. Application forms and requirements at the CRMD portal. Note: threshold increase to €500k has been discussed as of 2025. |
| CRMD — Civil Registry and Migration Department | http://www.moi.gov.cy/moi/crmd/crmd.nsf/home_en/ | Application procedures for permanent residency, EU citizen registration, and related migration services | Island-wide | EL / EN | Yes (information); login required for applications | UI | No | Ongoing | High | Primary official source for current PR-via-property scheme rules and forms. |
| Global Citizen Solutions — Cyprus PR guide | https://www.globalcitizensolutions.com/cyprus-golden-visa/ | Plain-English summary of current PR scheme requirements, property criteria, processing times, and renewals | N/A (aggregator) | EN | Yes | UI | No | Updated as rules change | High | High-confidence third-party secondary source; useful for quick rules summary. Always verify against CRMD official. |

---

---

# PORTUGAL (PT)

**Geographic priority:** Lisbon (Cascais / Sintra), Porto, Algarve (Faro / Lagos / Albufeira / Vilamoura), Madeira, Azores, Silver Coast (Caldas / Óbidos / Nazaré), Alentejo coast (Comporta)

---

## PT-1 Statutory Plans — PDM, PU, PP, PROT, PNPOT

Portugal's planning hierarchy: PNPOT (national, 2019 revision) → PROT (regional) → PDM (Plano Diretor Municipal — every municipality must have one) → PU (Plano de Urbanização — specific urban areas) → PP (Plano de Pormenor — detailed area plans). All plans must be registered in SNIT (Sistema Nacional de Informação Territorial) at DGT.

| Source name | URL | What it covers | Geographic granularity | Language | Free? | Access mode | API key? | Update cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| SNIT — Sistema Nacional de Informação Territorial (DGT) | https://snit-mais.dgterritorio.gov.pt/portalsnit/ | All PDMs, PUs, PPs, PROTs, PNPOT in force; national registry of territorial management instruments; WFS services for easements and restrictions (SRUP) | Municipality-level to parcel-level | PT | Yes | UI map viewer / WFS | No | Updated as plans approved | High | Central authoritative registry for all plans. WFS for SRUP (easements and public utility restrictions) confirmed available. PDF plan documents downloadable. |
| DGT — main portal | https://www.dgterritorio.gov.pt/ | Home of SNIT, SNIG, COS (land cover), open data downloads, CC-BY datasets | National | PT / EN (some sections) | Yes | UI / WMS / WFS / download | No | Continuous | High | Entry point for all DGT data services. Navigate to "Visualizadores" for map tools, "Dados abertos" for free downloads. |
| DGT — Dados Abertos (open data) | https://www.dgterritorio.gov.pt/dados-abertos | Free downloads: cartography, land cover, administrative boundaries, territory instruments; CC-BY licence | National | PT | Yes | Download (SHP, GeoJSON, CSV, GML) | No | Annual / as produced | High | Confirmed CC-BY 4.0 licence on all downloads. Includes CAOP (official administrative boundaries), COS (land cover/use), and other base layers. |
| PNPOT — National Territorial Strategy | https://pnpot.dgterritorio.gov.pt/pcat/pcatsite/ | National Spatial Planning Policy Programme 2019; strategic options, territorial model, action plan to 2030 | National | PT | Yes | UI / PDF | No | Valid to 2030; reviewed | High | Official PNPOT site with full document download. Defines national development priorities affecting all municipalities. |
| SNIT Geoportal — PDM viewer | https://snit-mais.dgterritorio.gov.pt/portalsnit/ | Interactive map showing all PDM plan boundaries, designations, and linked documents | Municipality → zone level | PT | Yes | UI | No | As plans updated | High | Navigate to individual municipality PDM from the national overview. Plan documents (regulamentos, plantas) downloadable as PDFs. |
| Consultar Planos em Vigor — gov.pt | https://www2.gov.pt/servicos/consultar-os-planos-de-ordenamento-do-territorio-em-vigor | Official service page for consulting territorial planning plans in force; links to DGT SNIT | National | PT / EN | Yes | UI (links to SNIT) | No | Maintained | High | Good entry point for non-specialists. Redirects to SNIT for actual plan data. |
| PDM Faro (2024 revision) | https://www.cm-faro.pt/pt/menu/1067/pdm.aspx | Faro municipality master plan; revised 2024 (Notice 20948/2024); regulates Faro urban area and Algarve coastline within Faro | Faro municipality | PT | Yes | UI / PDF | No | 2024 revision | High | Direct link to Faro municipality PDM page. Regulation PDF confirmed at mapas.cm-faro.pt. |
| PDM Faro — geoportal | https://mapas.cm-faro.pt/geoportal/mapa/pmot | Interactive map of Faro PDM: zoning, condicionantes, plant layers | Faro municipality | PT | Yes | UI map viewer | No | As PDM updated | High | Confirmed geoportal for Faro PDM. Direct URL may require navigation; root is mapas.cm-faro.pt |
| PDM — PCGT database (all municipalities) | https://pcgt.dgterritorio.gov.pt/FDE8616 | Faro PDM entry in the national Plan Characteristics and Geographic Tracking database; links to all active plan documents | Faro municipality (same pattern for all) | PT | Yes | UI | No | As plans updated | Medium | PCGT provides metadata, dates, Diário da República references for every IGT. Pattern for other municipalities: pcgt.dgterritorio.gov.pt |
| PDM Lisboa — GeoPortal CML | https://geodados-cml.hub.arcgis.com/ | Lisbon municipality open geodata: PDM zones, building permits, demographics, heritage, urban rehabilitation areas (ARU) | Lisbon municipality, sub-parish level | PT / EN | Yes | UI / ArcGIS REST / download (GeoJSON, CSV, SHP) | No | Continuous | High | ArcGIS Hub — high-quality open data. Key layers: PDM zoning, ARU boundaries, building footprints. REST API accessible without key. |
| WebSIG Lisboa — CML | https://websig.cm-lisboa.pt/ | Interactive planning map for Lisbon: PDM, condicionantes, heritage overlays, urban rehabilitation zones | Lisbon municipality | PT | Yes | UI | No | Continuous | High | Geocortex-based viewer. More comprehensive than the static download portal for planning zone queries. |
| Geo-Cascais | https://www.cascais.pt/geo-cascais | Cascais municipality GIS: PDM, oblique imagery, thematic cartography, planning zones | Cascais municipality | PT | Yes | UI | No | Continuous | High | Google Maps base layer with municipal planning overlays. 550+ visits/day. |
| Sintra PDM SIG Visualizer | https://cm-sintra.pt/territorial/plano-diretor-municipal/visualizadorsig | Sintra municipality PDM interactive viewer | Sintra municipality | PT | Yes | UI | No | As PDM updated | High | Direct URL confirmed for Sintra PDM GIS viewer. Sintra–Cascais Natural Park protection regime SHP also on dados.gov.pt. |
| PDM Sintra–Cascais Natural Park overlay | https://dados.gov.pt/en/datasets/pdm-regime-protecao-parque-natural-sintra-cascais-ordenamento/ | Protection regime layer for the Sintra-Cascais Natural Park within PDMs; development restrictions | Sintra / Cascais overlap with natural park | PT | Yes | Download | No | Plan-cycle | High | Shapefile on dados.gov.pt. Critical overlay for any development feasibility in the Sintra–Cascais area. |
| PROT Algarve — CCDR Algarve | https://www.ccdr-alg.pt/ | Regional territorial plan for the Algarve; tourism zoning, coastal policy, development constraints | Algarve region (all 16 municipalities) | PT | Yes | UI / PDF / maps | No | Plan under revision (PROT Algarve is being updated) | Medium | Navigate to "Ordenamento do Território" on the CCDR Algarve site. PROT documents downloadable. Note: PROT Algarve revision underway as of research date. |

**Agent integration note:** The SNIT SRUP WFS service exposes legal restrictions and easements for any location in Portugal. This is the most actionable automated layer: query with a coordinate, receive the set of planning conditionantes (REN, RAN, PDM zone designation, utility easements) that constrain development. No API key required.

---

## PT-2 DGT / Direção-Geral do Território

| Source name | URL | What it covers | Geographic granularity | Language | Free? | Access mode | API key? | Update cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| SNIG — National Geographic Information System | https://snig.dgterritorio.gov.pt/ | Metadata catalogue for all geographic data produced by public and private bodies in Portugal; WMS and WFS service registry | National | PT | Yes | UI / WMS / WFS / WCS / ATOM | No | Continuous | High | Indexes 100s of spatial datasets. Search by theme, INSPIRE category, or format. Free access; no registration required to search or access public services. |
| SNIG — WMS catalogue | https://snig.dgterritorio.gov.pt/rndg/srv/search?format=WMS | Direct search filtered to WMS services registered in SNIG | National | PT | Yes | UI (links to WMS endpoints) | No | Continuous | High | Use this to find all available WMS layers for a given theme (e.g. planning, land cover, cadastre). |
| DGT Visualizadores | https://www.dgterritorio.gov.pt/visualizadores | Map viewers for: administrative boundaries, land cover (COS), territory instruments (SNIT), cadastre | National | PT | Yes | UI | No | Continuous | High | Hub for all DGT interactive viewers. Entry point for non-GIS users. |
| DGT — Loja (paid cartographic products) | https://www.dgterritorio.gov.pt/loja/ordenamento | Some DGT cartographic products require purchase (large-scale topographic sheets etc.) | National | PT | Paid (some products) | UI / download | No | As produced | High | Note: most territorial planning data is free; topographic survey at 1:10k scale may be paid. |
| COS — Carta de Uso e Ocupação do Solo | https://www.dgterritorio.gov.pt/dados-abertos | Land cover/use map; 2018 edition available free download; 48 land use classes including urban, agricultural, forest, wetland | National, 20m minimum mapping unit | PT | Yes | Download (SHP, GeoJSON) | No | Every ~5 years (2010, 2015, 2018, 2021 editions) | High | Crucial layer for understanding what land is legally urban vs rural vs ecological. CC-BY 4.0. |
| CAOP — Carta Administrativa Oficial de Portugal (2025) | https://snig.dgterritorio.gov.pt/rndg/srv/api/records/198497815bf647ecaa990c34c42e932e/formatters/snig-view | Official administrative boundary map 2025: municipalities, parishes, districts, NUTS | National, parish level | PT | Yes | Download (SHP) | No | Annual | High | 2025 edition confirmed available. Essential base layer for any municipality-scoped analysis. |

---

## PT-3 Cadastro / Predial

| Source name | URL | What it covers | Geographic granularity | Language | Free? | Access mode | API key? | Update cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| BUPi — Balcão Único do Prédio | https://bupi.gov.pt/pt | National cadastre rollout for rustic and mixed properties; free online identification and registration; public map showing identified parcels | Rural/rustic parcels nationally; urban coverage via IRN (see below) | PT | Yes (public map free; registration free to 30 Sep 2026) | UI / public map viewer | No | Continuous (as parcels added) | High | Public map viewer confirmed free and anonymous. Participation by municipality is opt-in; check https://bupi.gov.pt/pt/municipios-aderentes for coverage. Gap: urban parcels are in the conservatórias / Predial register, not BUPi. |
| Cadastro Rústico (BUPi map) | https://cadastro.bupi.gov.pt/ | Public viewer for registered rustic properties; parcel polygons, identification status | Rural parcels nationally (by participating municipality) | PT | Yes | UI (map viewer) | No | Continuous | High | Confirmed public map. Parcel boundaries visible without login for already-identified parcels. |
| IRN — Instituto dos Registos e do Notariado | https://justica.gov.pt/Registos/Predial | Land registry (conservatórias / registo predial) for urban and rustic properties; title, encumbrances, ownership history | Property-level (all types) | PT | Paid (official certificates); free to search basic | UI / conservatória | Login for certificates | Continuous | High | Ownership and encumbrance searches require login and fees. Basic property existence confirmation is free. Official registration certificates (certidão predial) available via IRN e-portal. |
| IRN e-portal (Predial Online) | https://www.predialonline.mj.pt/ | Online access to land registry: ownership, charges, descriptions; official certificates | Property-level | PT | Paid (per certificate) | UI | Login required | Continuous | High | Widely used by lawyers and agents. Fees ~€15-20 per certificate. Free alternative does not exist for full official extracts. |
| BUPi — participating municipalities | https://bupi.gov.pt/pt/municipios-aderentes | List of municipalities enrolled in BUPi; determines whether free cadastre map viewer covers a given area | Municipality-level | PT | Yes | UI | No | Updated as municipalities join | High | Check this before assuming BUPi coverage for a target municipality. Algarve and Alentejo municipalities vary in enrolment. |

**Agent integration note:** For rural and peri-urban parcels in the Alentejo coast (Comporta area) and Silver Coast, BUPi is the primary free parcel geometry source. For urban parcels in Lisbon and Porto, the municipal SIG portals (Geodados CML, PortoSIG) provide better coverage than BUPi.

---

## PT-4 SIRJUE / Câmaras Municipais Building Permit Portals

| Source name | URL | What it covers | Geographic granularity | Language | Free? | Access mode | API key? | Update cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| Geodados CML — Lisbon open data hub | https://geodados-cml.hub.arcgis.com/ | Lisbon municipality open geodata including building permits dataset (via ArcGIS Hub); PDM zones, ARU boundaries, heritage | Lisbon municipality, address level | PT / EN | Yes | ArcGIS REST / UI / download (GeoJSON, CSV, SHP) | No (REST API open) | Continuous | High | ArcGIS Hub confirmed. Building permit data available for download. Layer includes permit type, address, approval date. REST endpoint accessible without key. |
| WebSIG Lisboa (CML) | https://websig.cm-lisboa.pt/ | Interactive planning map for Lisbon: PDM, heritage, urban rehabilitation areas, condicionantes | Lisbon municipality | PT | Yes | UI | No | Continuous | High | Geocortex-based. Good for human review; not designed for automated scraping. |
| Lisbon Parcel Viewer | https://webapps2.cgis-solutions.com/lisbon/ | Parcel-level viewer for Lisbon; zoning and ownership lookups | Lisbon municipality | PT | Yes | UI | No | Maintained | Medium | Third-party tool overlaying CML data. Not an official source but confirmed functional at research date. |
| PortoSIG — Porto GIS | https://sigweb.cm-porto.pt/portosig/ | Porto municipality GIS system: PDM, building permits, urban plans, infrastructure, topography | Porto municipality | PT | Yes | UI | No | Continuous | High | Porto has one of the more mature municipal GIS systems. Navigate directly to PDM and permit layers. Note: the exact current URL pattern may vary; root domain is cm-porto.pt. |
| Geo-Cascais | https://www.cascais.pt/geo-cascais | Cascais PDM, planning zones, oblique imagery; 550+ daily visits | Cascais municipality | PT | Yes | UI | No | Continuous | High | Google Maps-based. Planning zone lookup confirmed available including PDM condicionantes. |
| Sintra SIG Visualizer | https://cm-sintra.pt/territorial/plano-diretor-municipal/visualizadorsig | Sintra PDM interactive map | Sintra municipality | PT | Yes | UI | No | As PDM updated | High | Direct URL confirmed. |
| CM Faro — Sistema de Informação Geográfica | https://www.cm-faro.pt/pt/menu/330/sistema-de-informacao-geografica.aspx | Faro municipality GIS including PDM layers and location plans | Faro municipality | PT | Yes | UI | No | As PDM updated (2024 revision active) | High | 2024 PDM revision in force. Navigate to SIG from this page. Geoportal: mapas.cm-faro.pt |
| Balcão Digital de Faro — location plans | https://balcao.cm-faro.pt/menu/1467/plantas-de-localizacao | Online location plan service for Faro properties; confirms planning zone for a specific parcel | Faro municipality, parcel level | PT | Yes | UI | No | Continuous | High | Practical tool: enter a property address, get the planning zone. Key for Algarve due-diligence workflow. |
| CCDR Algarve — interactive map | https://www.ccdr-alg.pt/site/info/mapa-interativo | Regional planning map for the Algarve: REN, RAN, POOC, PDM boundaries, PROT layers | Algarve region (all 16 municipalities) | PT | Yes | UI | No | Maintained | High | Aggregates regional planning layers including coastal plans. Entry point for Algarve-wide multi-municipality analysis. |
| IDEAlg — Algarve Spatial Data Infrastructure | https://idealg.ccdr-alg.pt/ | REN map for Algarve, POOC, regional plans | Algarve region | PT | Yes | UI / WMS | No | As datasets updated | Medium | More technical GIS interface than CCDR Algarve main site. WMS services available. |
| WebSIG Municípios — ArcGIS Hub inventory | https://hub.arcgis.com/items/3801d24f76d246adb134d43a7a222b2c | Inventory of WebSIG implementations across Portuguese mainland municipalities; provides direct links to municipal GIS portals | All continental municipalities | PT | Yes | UI | No | As maintained | Medium | Useful discovery tool for finding the SIG URL for a specific municipality not listed above. |

---

## PT-5 PRR and Portugal 2030 / EU Funds

| Source name | URL | What it covers | Geographic granularity | Language | Free? | Access mode | API key? | Update cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| Recuperar Portugal — PRR portal | https://recuperarportugal.gov.pt/ | Official portal for the €22.2B Plano de Recuperação e Resiliência; 44 reforms, 117 investments; progress tracking; infrastructure project updates | National, project-level | PT / EN | Yes | UI | No | Continuous | High | Milestones and investment execution tracked publicly. Relevant for rail, road, housing, and digital infrastructure projects affecting real estate corridors. |
| PRR — Infrastructure component | https://recuperarportugal.gov.pt/prr-resiliencia/infraestruturas/ | Transport and infrastructure investments under PRR: rail signalling, road upgrades, port works | National, corridor-level | PT | Yes | UI | No | Continuous | High | Confirms rail modernisation projects (Linha do Norte, Algarve electrification, etc.). |
| Portugal 2030 — main portal | https://portugal2030.pt/en/ | €23B EU structural funds 2021–2027: transport, housing, climate, digital, social cohesion programmes | National, programme-level | PT / EN | Yes | UI | No | Continuous | High | Framework within which major infrastructure investment decisions are made. Five regional programmes relevant to Lisbon, Porto, Norte, Centro, Alentejo, Algarve, Madeira, Azores. |
| EU Cohesion Open Data — Portugal ERDF projects | https://cohesiondata.ec.europa.eu/funds/erdf/ | EU-level database of ERDF-funded projects in Portugal; beneficiary, amount, location, category | Project-level nationally | EN | Yes | UI / download | No | Updated with payment requests | High | EU-side transparency. Filter by Portugal and NUTS region to find infrastructure investments affecting property corridors. |
| Transparência — PT2030 open data | https://transparencia.gov.pt/en/fundos-europeus/pt2030/sobre-portugal-2030/ | Portuguese government transparency portal for EU fund expenditure; project-level breakdowns | Project-level | PT / EN | Yes | UI / download | No | Continuous | High | Useful for identifying specific funded infrastructure projects by region. |
| Infraestruturas de Portugal (IP) — investment programme | https://www.infraestruturasdeportugal.pt/pt-pt/infraestruturas/investimentos/programas/planos-estrategicos/plano-de-recuperacao-e-resiliencia | IP's PRR programme page: rail and road projects being implemented; timelines, contracts | National, corridor-level | PT | Yes | UI | No | Project lifecycle | High | IP is the delivery body for rail and national road infrastructure. Key source for timeline updates on TGV, Algarve rail, and metro extensions. |

---

## PT-6 Major Infrastructure Projects

| Source name | URL | What it covers | Geographic granularity | Language | Free? | Access mode | API key? | Update cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| New Lisbon Airport (Luís de Camões, Alcochete) — official announcement | https://www.portugal.gov.pt/en/gc24/communication/news-item?i=government-picks-alcochete-to-house-the-new-airport | Site confirmed: Alcochete firing range (Campo de Tiro); named Luís de Camões; €6.1B total cost; first runway target 2030; operational ~2034–2037; major value driver for south bank of Tagus (Alcochete, Barreiro, Montijo, Setúbal corridor) | Alcochete / south bank Tagus | EN | Yes | UI | No | As project advances | High | Official government announcement. Environmental assessment (AIA) expired and must be renewed. Real estate impact: south bank of Tagus, IC21/A2 corridor, Montijo to Alcochete. |
| New Lisbon Airport — Wikipedia (project tracking) | https://en.wikipedia.org/wiki/Lisbon_Lu%C3%ADs_de_Cam%C3%B5es_Airport | Aggregated tracking: timeline, costs, political decisions, alternative-site history, current status | Alcochete | EN | Yes | UI | No | As events occur | High | Good secondary reference for timeline updates. |
| TGV / Alta Velocidade Lisboa–Porto — EIB project page | https://www.eib.org/en/projects/all/20230799 | €4.9B high-speed rail: Porto–Oiã (phase 1, 2028), Oiã–Carregado (phase 2, 2030), Carregado–Lisboa (post-2030); 300km/h, 1h15m journey time | Lisbon–Porto corridor (passing Coimbra, Aveiro) | EN | Yes | UI | No | Project lifecycle | High | EIB financing page with confirmed funding tranches (€3B total EIB commitment). Property impact: Oiã, Coimbra, Aveiro station corridors. |
| Porto–Oiã groundbreaking — EIB press release | https://www.eib.org/en/press/all/2025-305-portugal-signs-concession-and-first-tranche-of-financing-for-new-lisbon-porto-high-speed-line | Construction started; €875M first tranche signed; 71km Porto–Oiã section | Porto to Oiã | EN | Yes | UI | No | Project milestone | High | Confirmed construction start. |
| Porto Metro Pink Line (Line G) | https://theportugalpost.com/posts/underground-breakthrough-how-portos-twin-metro-lines-will-shrink-commutes | 3.1km circular underground link; 4 new stations: Hospital Santo António, Galiza, Liberdade (S. Bento), Boavista (Casa da Música); €304.7M; tunnel breakthrough Aug 2025; opening target March–July 2026 | Porto city centre | EN | Yes | UI | No | Project lifecycle | High | Property impact: Boavista area, Bonfim/Batalha precinct, hospital zone. |
| Lisbon Metro Red Line extension to Alcântara | https://theportugalpost.com/posts/alcntara-finally-gets-metro-link-as-red-line-breaks-ground | Red Line extended west via Campolide/Amoreiras, Campo de Ourique, Avenida Infante Santo to Alcântara; €405M; works start Dec 2025; completion target 2027 | Lisbon (Campo de Ourique, Alcântara) | EN | Yes | UI | No | Project lifecycle | High | Major property value driver for Campo de Ourique, Amoreiras, Alcântara — currently underserved by metro. |
| Algarve Line electrification | https://www.railwaypro.com/wp/investment-announced-for-portuguese-railway-network-in-2024/ | 140km Algarve Line (Faro–Lagos–Vila Real de Santo António) electrification; completion expected 2024–2025 per earlier announcements; reduces journey times and enables modern rolling stock | Algarve rail corridor | EN | Yes | UI | No | Project lifecycle | Medium | Electrification improves rail accessibility across the Algarve. Confirm current completion status via Infraestruturas de Portugal. |
| Infraestruturas de Portugal — official | https://www.infraestruturasdeportugal.pt/ | All national road and rail infrastructure: project database, investment programme, interactive map (road network, rail network) | National | PT | Yes | UI / interactive map | No | Continuous | High | Primary official source for all transport infrastructure projects. PRR and PNI 2030 project statuses tracked here. |

---

## PT-7 Habitação — IHRU / Mais Habitação / Construir Portugal

| Source name | URL | What it covers | Geographic granularity | Language | Free? | Access mode | API key? | Update cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| IHRU — Instituto da Habitação e da Reabilitação Urbana | https://www.ihru.pt/ | National housing policy body; manages public housing stock, rehabilitation grants, affordable rental programme (PAA); €1.8B programme to 2030 | National; project sites mainly Lisbon and Porto initially | PT | Yes (general info); application portals require login | UI | No | Continuous | High | IHRU is the primary body. EIB framework loan of €1.34B (2025) for ~12,000 affordable units. Target: ~59,000 new public housing units by 2030. |
| Mais Habitação — Law 56/2023 | https://www.ybom.eu/mais-habitacao-program/?lang=en | Plain-English summary of the 2023 housing programme: supply measures, rent controls, affordable housing tenders, ARU changes | National | EN | Yes | UI | No | As law amended | High | Law entered force October 2023. Key provisions: affordable housing tenders (Porto: Quinta do Viso ~70 units; Lisbon: Quinta da Alfarrobeira ~350 units); local lodging licence restrictions (AL). |
| Construir Portugal — new housing strategy | https://rocaestate.com/construir-portugal-how-portugals-new-housing-strategy-will-impact-real-estate-investment-and-property-prices/ | Successor to Mais Habitação under 2024–2026 government; focus on supply-side deregulation including rural land reclassification | National | EN | Yes (third-party summary) | UI | No | As policy develops | Medium | Government changed in 2024; new strategy emphasises supply. Follow portugal.gov.pt for official documents. |
| Affordable Housing Programme PAA — EIB project page | https://www.eib.org/en/projects/all/20230897 | EIB financing details for Portugal's PAA (€1.34B framework loan 2025); eligible investments: new build and renovation of affordable rental units | National | EN | Yes | UI | No | Project lifecycle | High | Confirms scale and target geography of public affordable housing pipeline. |
| IHRU — apply for housing (gov.pt) | https://www2.gov.pt/en/servicos/candidatar-a-uma-habitacao-do-ihru-ip | Applicant information page; links to current housing stock available from IHRU | National | PT / EN | Yes | UI | No | Continuous | High | Confirms IHRU stock locations; useful for identifying areas of concentrated public housing development. |

**Agent integration note:** Large-scale affordable housing insertions (e.g. 350 units at Quinta da Alfarrobeira in Lisbon) shift local demand patterns and can compress private market premiums in adjacent blocks. Monitoring IHRU tender publications at ihru.pt and Diário da República (dre.pt) is the primary feed for site-specific alerts.

---

## PT-8 REN / RAN — Development Prohibition Zones

| Source name | URL | What it covers | Geographic granularity | Language | Free? | Access mode | API key? | Update cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| SNIT-SRUP — REN layer (DGT) | https://snit-sgt.dgterritorio.gov.pt/ren | National REN (Reserva Ecológica Nacional) layer via SNIT; WFS service for automation; INSPIRE-compliant | National, parcel-level resolution | PT | Yes | UI / WFS | No | As REN revised by municipalities | High | WFS confirmed available. REN covers coastal protection strips, flood plains, dunes, cliffs, wetlands. Most coastal and rural areas of interest for REHunter overlap significantly with REN. |
| dados.gov.pt — SRUP-REN dataset | https://dados.gov.pt/en/datasets/srup-reserva-ecologica-nacional/ | REN national shapefile download; all REN polygons across Portugal | National | PT | Yes | Download (SHP) | No | As updated | High | Direct download confirmed on dados.gov.pt. Essential undevelopable-land overlay. |
| RAN — DGADR portal | https://www.dgadr.gov.pt/pt/cartografia/reserva-agricola-nacional | National Agricultural Reserve cartography; WFS and WMS services; SHP downloads | National | PT | Yes | WFS / WMS / download | No | As revised | High | DGADR (Direção-Geral de Agricultura e Desenvolvimento Rural) is the RAN authority. WFS confirmed available. |
| agricultura.gov.pt — RAN WFS | https://agricultura.gov.pt/portal/en/infogeo-reserva-agricola-nacional | WFS service for RAN; downloadable shapefiles | National | PT | Yes | WFS / download | No | As revised | High | Direct WFS service page for RAN. |
| IDEAlg REN — Algarve | https://idealg.ccdr-alg.pt/ren.aspx | REN-specific viewer for Algarve region; CCDR Algarve regional WMS | Algarve region | PT | Yes | UI / WMS | No | As updated | High | Regional WMS recommended for Algarve queries (national WFS can time out on large bounding boxes). |
| CCDR-N REN — Norte region | https://www.ccdr-n.pt/pagina/servicos/ordenamento-de-territorio/reserva-ecologica-nacional | REN information and WFS for Norte region (Porto metropolitan area) | Norte region | PT | Yes | UI / WFS | No | As updated | High | Use regional CCDR WFS for Porto-area queries to avoid national service timeouts. |
| CCDR-LVT REN — Lisbon and Tagus Valley | https://www.ccdr-lvt.pt/ordenamento-do-territorio/ren/ | REN information and contacts for the Lisbon region; links to regional WMS | Lisbon Metropolitan Area + Tagus Valley | PT | Yes | UI / WMS | No | As updated | High | Covers Lisbon, Cascais, Sintra, Setúbal (Alcochete) REN designations. |

**Agent integration note:** Cross-referencing a parcel against REN + RAN + POOC (coastal) layers is the minimum development-feasibility check. All three are available as WFS with no API key. A combined spatial query against these three layers determines whether a plot is legally developable.

---

## PT-9 Tourism — Turismo de Portugal / PIN Projects

| Source name | URL | What it covers | Geographic granularity | Language | Free? | Access mode | API key? | Update cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| Turismo de Portugal — PIN projects map | https://dadosabertos.turismodeportugal.pt/maps/turismoportugal::projetos-de-interesse-nacional-em-acompanhamento | Interactive map of 55 current PIN (Projetos de Interesse Nacional) tourism projects under CPAI monitoring; hotel, resort, marina, golf approvals | National, point/polygon level | PT | Yes | UI / map | No | As projects updated | High | Official Turismo de Portugal open data map. PIN projects represent €25M+ investments with 50+ jobs. 55 currently tracked (as of research date). Key value-impact signals. |
| Turismo de Portugal — PIN projects portal | https://business.turismodeportugal.pt/pt/Investir/projetos-turisticos-acompanhados-cpai/projetos-pin-outros-projetos-investimento/Paginas/default.aspx | Institutional description and list of PIN and other tourism investment projects under CPAI | National | PT | Yes | UI | No | As projects updated | High | Business portal of Turismo de Portugal. Apply from here for PIN status or search existing projects. |
| Turismo 2030 — strategy portal | https://turismo2030.pt/ | Portugal's national tourism strategy to 2030; priority investment areas, sustainability targets, geographic focus | National | PT / EN | Yes | UI | No | Strategy-cycle | High | Spatial priorities include Algarve resort upgrading, Madeira, Azores eco-tourism, urban tourism in Lisbon and Porto. |
| Incentivos ao Turismo — PT2030 | https://turismo-incentivos.pt/ | Tourism-specific EU fund incentives under Portugal 2030; eligible project types, geographic eligibility, open calls | National | PT | Yes | UI | No | As calls open | High | Key source for tracking which types of resort, hotel, and tourism infrastructure are being subsidised and where. |
| Turismo de Portugal — open data portal | https://dadosabertos.turismodeportugal.pt/ | Open datasets: accommodation registrations (AL/hotels), tourism statistics, project maps | National, municipality level | PT | Yes | UI / download | No | Periodic | High | Includes AL (alojamento local) registration map — critical for Algarve, Lisbon, Porto rental market analysis. |

---

## PT-10 Algarve Specifically — POOC, Coastal Plans, Golf

| Source name | URL | What it covers | Geographic granularity | Language | Free? | Access mode | API key? | Update cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| APA — POOC portal | https://apambiente.pt/agua/planos-de-ordenamento-da-orla-costeira-0 | All Portuguese Coastal Management Plans (POOC); legal framework, plan documents, map layers; Algarve covered by two POOCs: Burgau–Vilamoura and Vilamoura–Vila Real de Santo António | Algarve coastline (and all Portuguese coast) | PT | Yes | UI / PDF | No | Plan-cycle (POOCs being updated to POOC-Praias) | High | Primary official source for all coastal plans. Affected areas: all beachfront and near-coastal properties. APA is the approving authority. |
| CCDR Algarve — POOC Burgau–Vilamoura | https://www.ccdr-alg.pt/site/info/plano-de-ordenamento-da-orla-costeira-pooc-burgau-vilamoura | POOC covering Lagos, Portimão, Lagoa, Albufeira, Loulé coast including Vilamoura; development restrictions on coastal strip | Western and central Algarve coast | PT | Yes | UI / PDF / maps | No | Plan under revision | High | Direct CCDR Algarve page for this POOC. Development setbacks, beach classification (urban, semi-urban, natural). |
| dados.gov.pt — POOC datasets | https://dados.gov.pt/en/datasets/planos-de-ordenamento-da-orla-costeira-pooc/ | Synthesis map downloads for POOC plans; POOC zone boundaries | National coast | PT | Yes | Download (SHP) | No | As plans updated | High | Direct shapefile download of POOC synthesis zones on dados.gov.pt. |
| ICNF GIS — POOC layer | https://sig.icnf.pt/portal/home/item.html?id=1d966a9b181c4162b0c7041c69a1df11 | POOC zones as GIS layer via Instituto da Conservação da Natureza e das Florestas | National coast | PT | Yes | UI / REST | No | As updated | Medium | ICNF GIS portal. Useful for overlaying with Natura 2000 and natural park boundaries. |
| Algarve golf courses — Algarve Tourism Commission | https://www.visitalgarve.pt/ | Regional tourism authority; lists existing and planned golf courses; golf is a protected land use under special planning instruments | Algarve region | PT / EN | Yes | UI | No | As updated | Medium | Golf course development in the Algarve often has associated residential components. Cross-reference with POOC for coastal proximity constraints. |
| AHRESP — accommodation and food service statistics | https://www.ahresp.com/ | Sectoral statistics: hotel occupancy, restaurant activity; not spatial but useful for rental yield context | National / regional | PT | Yes (some stats) / Paid (detailed) | UI | No | Periodic | Medium | AHRESP publishes free sector bulletins. Detailed municipality-level data may require membership. |

---

## PT-11 AT / Autoridade Tributária — IMT / IMI / VPT

| Source name | URL | What it covers | Geographic granularity | Language | Free? | Access mode | API key? | Update cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| Portal das Finanças — Caderneta Predial | https://www.portaldasfinancas.gov.pt/pt/menu.action?pai=657 | Caderneta Predial (fiscal property record): VPT (Valor Patrimonial Tributário), location, area, IMI rate, ownership, building description | Property-level | PT | Free for owner/authorised; restricted to third parties | UI / login | Login required (NIF + password) | Continuous | High | Not freely accessible to third parties due to GDPR. VPT is the government-assessed value used for IMI/IMT calculation. Agents and lawyers can obtain via power of attorney. |
| IMI municipal rates — AT tables | https://info.portaldasfinancas.gov.pt/pt/apoio_contribuinte/tabelas_praticas/Pages/taxas-imt-imi.aspx | Annual IMI rate tables by municipality (0.3%–0.45% urban, up to 0.8% rustic); published by AT | Municipality-level | PT | Yes | UI / download | No | Annual (fixed by each municipality) | High | Public table; updated annually. Useful for computing holding costs in investment analysis. |
| IMT rate schedule | https://info.portaldasfinancas.gov.pt/pt/apoio_contribuinte/tabelas_praticas/Pages/taxas-imt-imi.aspx | IMT transfer tax rates by property type and purchase price bracket | N/A (national rate table) | PT | Yes | UI | No | Annual | High | Public table. Enables buyer cost modelling. |
| INE — property transaction prices (AT-based) | https://www.ine.pt/xportal/xmain?xpid=INE&xpgid=ine_tema&tema_cod=1610&xlang=pt | Quarterly local-level housing price statistics; median price/m² to NUTS 3 and municipality level; based on AT transaction data | Municipality / NUTS 3 | PT / EN | Yes | UI / Excel / PDF | No | Quarterly (~6-8 week lag) | High | INE collaborates with AT to produce transaction-based price indices. Most reliable comparable sales proxy in Portugal (no public title search). |
| GeoHab — INE housing map | https://geohab.ine.pt/ | Interactive housing price map: median sale price/m² at statistical section (sub-parish) and 500m grid level; cities with 100k+ inhabitants | Sub-parish (Lisbon, Porto, Gaia, Amadora, Braga, Funchal, Coimbra) | PT / EN | Yes | UI | No | Annual | High | Free public access confirmed. High geographic granularity for covered cities. Key tool for neighbourhood-level price benchmarking. |

---

## PT-12 Open Data — dados.gov.pt, INE, IRN

| Source name | URL | What it covers | Geographic granularity | Language | Free? | Access mode | API key? | Update cadence | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|---|
| dados.gov.pt — National Open Data Portal | https://dados.gov.pt/ | Portal for all Portuguese public administration open data; 10,000+ datasets; REN, RAN, POOC, PDMs, socioeconomic, addresses, building stock | Varies | PT / EN | Yes | UI / API (CKAN) | No (CKAN API open) | Dataset-dependent | High | CKAN-based. Supports API queries. Key datasets: SRUP-REN, POOC, PDM extracts, CAOP boundaries, INE statistics. |
| INE — Statistics Portugal (main portal) | https://www.ine.pt/ | Official statistics: housing price indices, construction permits, household surveys, population, GDP, migration; full time series | National / NUTS / municipality | PT / EN | Yes | UI / API (BdP API compatible) | No | Quarterly/annual | High | Primary macro statistics source for Portugal. Housing price indices, construction stats, rental data. Most data downloadable as CSV/Excel. |
| INE — Construction and Housing Statistics | https://www.ine.pt/xportal/xmain?xpid=INE&xpgid=ine_tema&tema_cod=1610&xlang=pt | Building permits (monthly), housing transactions, house price index, rent statistics, bank valuations, construction costs | Municipality / NUTS 3 | PT / EN | Yes | UI / Excel / PDF | No | Monthly (permits); quarterly (prices) | High | Confirmed most comprehensive free housing statistics source for Portugal. |
| PORDATA — Statistics Database | https://www.pordata.pt/ | Aggregated social, economic and demographic statistics for Portugal and municipalities; housing indicators, population, income | Municipality / NUTS | PT / EN | Yes | UI / CSV | No | Annual | High | Cleaned, cross-referenced statistical database. Easier to use than INE for non-specialists. Free download. |
| Diário da República (DRE) — legislation and plan approvals | https://diariodarepublica.pt/ | Official gazette: approvals of PDMs, urban plans, DPPs, REN revisions, housing programme decisions; full legal text | National | PT | Yes | UI / search / download | No | Daily | High | Essential for tracking when a new PDM revision enters force, when a PIN project receives planning approval, or when REN boundaries are modified. Full-text search. |
| IRN — Registo Predial (land registry summary) | https://justica.gov.pt/Registos/Predial | Describes the land registry system; links to Predial Online for official certificate access | Property-level | PT | Info free; certificates paid | UI | Login for certificates | Maintained | High | Official description. Certificates (certidão do registo predial) cost ~€15–20 per property via Predial Online. |
| Eurostat — Housing (PT data) | https://ec.europa.eu/eurostat/web/housing | EU-harmonised housing price indices, overcrowding rates, housing cost burden, vacancy rates; Portugal included | NUTS 2 / national | EN | Yes | UI / API | No | Annual | High | Eurostat's housing data module. HPI (House Price Index) for Portugal goes back to 2010. Cross-country comparability. |
| ECB — Residential Property Price Indicators | https://www.ecb.europa.eu/stats/ecb_statistics/escb/html/table.en.html?id=JOV_MMS_PRRT_S_PRIC | Euro area residential property price indicators; Portugal (aggregate and disaggregated by new/existing) | National | EN | Yes | UI / CSV | No | Quarterly | High | ECB harmonised series. Useful for calibrating PT against CY, GR, ES in macro research context. |

---

## MCP / Agent Integration Recommendations

### Cyprus

**Priority 1 — Planning zone lookup (core)**
- Layer: DTPH Planning Zones SHP from `data.gov.cy` (CY-1) or the INSPIRE WMS from DLS (`weba.dls.moi.gov.cy/arcgis/rest/services/INSPIRE/...`)
- Method: Load SHP once into local PostGIS or query the WMS with a bounding box. Given a lat/lon, return the planning zone code.
- No API key. No login. Medium friction (INSPIRE WMS response times can be slow).

**Priority 2 — Parcel geometry and General Valuation**
- Layer: DLS INSPIRE WFS for cadastral parcels.
- WFS endpoint: `weba.dls.moi.gov.cy/arcgis/rest/services/INSPIRE/CP_CadastralParcels/MapServer/exts/InspireFeatureDownload/service`
- General Valuation is visible in the interactive map viewer but not confirmed as a machine-readable API output. The viewer at `eservices.dls.moi.gov.cy` would need to be scraped (Medium friction, anti-bot risk).

**Priority 3 — Building permit statistics (macro signal)**
- Source: CYSTAT monthly building permits releases on gov.cy.
- Method: Monitor the gov.cy economy page for monthly PDF releases; parse PDF table for district-level permit counts and floor area.

**Priority 4 — Major project monitoring**
- No structured API exists. Recommended approach: RSS/scraping Cyprus Mail (`cyprus-mail.com`) for named project keywords (Larnaca port, IPPODAMOS, City of Dreams Phase 2, Paphos motorway). Supplement with Invest Cyprus annual releases.

### Portugal

**Priority 1 — PDM zone and condicionantes lookup (core)**
- Layer: SNIT SRUP WFS at `snit-sgt.dgterritorio.gov.pt`
- Method: Query with a coordinate; returns all applicable legal restrictions (REN, RAN, PDM zone, utility easements, heritage). Single call covers the most critical development-feasibility constraints.
- No API key. Low friction for single-point queries.

**Priority 2 — REN / RAN overlay**
- WFS: DGADR RAN service at `agricultura.gov.pt`; DGT SNIT REN WFS at `snit-sgt.dgterritorio.gov.pt/ren`
- For Algarve queries: use IDEAlg regional WFS (`idealg.ccdr-alg.pt`) to avoid national service timeouts.
- No API key.

**Priority 3 — Housing price benchmarking**
- Source: INE GeoHab (`geohab.ine.pt`) for sub-parish price/m² in major cities. INE quarterly housing statistics for municipality-level.
- Method: GeoHab is a UI tool only — no confirmed API. For automation, use INE's BdP-compatible API or download quarterly CSV releases.

**Priority 4 — PIN project and infrastructure monitoring**
- Source: Turismo de Portugal PIN map (`dadosabertos.turismodeportugal.pt`); Infraestruturas de Portugal project updates; Diário da República for plan approvals.
- Method: Diário da República has full-text search; monitor for PDM approval references, POOC revision notices, PIN approvals. Low friction.

**Priority 5 — Municipal permit data**
- Lisbon: ArcGIS Hub (`geodados-cml.hub.arcgis.com`) — REST API without key; best free permit data available in Portugal.
- Porto: PortoSIG (`sigweb.cm-porto.pt/portosig`) — UI only; no confirmed REST API.
- Other municipalities: WebSIG inventory at ArcGIS Hub covers all continental municipalities but quality varies substantially.

**Priority 6 — AT / VPT data**
- VPT for third-party properties is not freely accessible (owner-only access). Proxy: INE quarterly price statistics derived from AT transaction data. For individual property VPT, clients or agents must obtain caderneta predial directly.

---

## Coverage Assessment

| Country | Category | Depth | Weakest point |
|---|---|---|---|
| Cyprus | Statutory plans | Medium | Plan PDFs exist but no single-click download URL for all Local Plans; Greek-only content for detailed plan text |
| Cyprus | Land registry (DLS) | High | INSPIRE endpoints confirmed; General Valuation not confirmed as machine-readable outside the map viewer |
| Cyprus | Building permits | Medium | Aggregate statistics available; individual permit records require IPPODAMOS login (not public) |
| Cyprus | Infrastructure | High | All major projects researched with status confirmed at research date |
| Cyprus | Open data | High | data.gov.cy CKAN API well-covered; four DTPH datasets confirmed |
| Cyprus | Buffer zone / North | Low | TRNC data sources are sparse and legally complex; no confirmed open data API |
| Cyprus | Coastal management | Medium | No single standalone coastal plan document; protections embedded in Local Plans and Foreshore Law |
| Cyprus | Tourism / residency | High | National Tourism Strategy 2030 PDF confirmed; CRMD residency scheme well-documented |
| Portugal | Statutory plans | High | DGT SNIT is excellent; most major municipal SIGs confirmed |
| Portugal | DGT / SNIG | High | WMS/WFS endpoints confirmed; CC-BY data downloads confirmed |
| Portugal | Cadastre (BUPi/IRN) | Medium | BUPi covers rural parcels free; urban parcel title data requires paid IRN access |
| Portugal | Municipal permit portals | High | Lisbon (ArcGIS Hub) is excellent; Porto and Algarve municipalities have SIGs but depth varies |
| Portugal | PRR / PT2030 | High | Both portals well-covered with open data |
| Portugal | Infrastructure | High | Airport, TGV, metro, Algarve rail all confirmed with current status |
| Portugal | Housing programmes | Medium | IHRU programme confirmed; specific site-level data requires monitoring of Diário da República |
| Portugal | REN / RAN | High | Both WFS services confirmed; CCDR regional alternatives identified for timeout mitigation |
| Portugal | Tourism / PIN | High | Turismo de Portugal PIN map confirmed as public |
| Portugal | AT / tax | Medium | IMI/IMT rate tables are public; VPT for individual properties is owner-only access |
| Portugal | Open data | High | dados.gov.pt, INE, PORDATA, Eurostat all well-covered |

### Countries where coverage feels thin
- **Cyprus — Northern Cyprus / Buffer zone:** The TRNC planning system (TAU) has no confirmed free public data portal or API as of research date. The TAKBIS land registry digitisation is underway but access is unclear. This is an inherent structural gap, not a research gap.
- **Cyprus — Building permit individual records:** The IPPODAMOS system (from July 2024) handles all permits electronically but public permit search is not confirmed. This is a meaningful gap for any project that needs to monitor new supply in a submarket.
- **Portugal — Madeira and Azores autonomous regions:** These have separate planning administrations. Madeira's PDM and planning instruments are under the Direção Regional do Ordenamento do Território (DROT); Azores under the Secretaria Regional do Ambiente. These portals were not researched in depth in this document. Treatment as a separate slice is recommended.

---

*Research date: 2026-05-07. Public data landscapes change. URLs and data availability should be re-verified at the start of any implementation sprint. All sources were either directly fetched or confirmed via multiple search results at research date. "Confidence: Medium" entries have at least one confirming search result but the specific URL or data format was not independently fetched and verified.*
