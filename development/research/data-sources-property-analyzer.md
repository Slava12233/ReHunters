---
doc_id: research-data-sources-property-analyzer
purpose: Inventory of free/public real-estate data sources for the Property Analyzer team across GR, CY, PT, ES.
research_date: 2026-05-06
researcher: data-source-researcher (agent)
status: Draft — first pass; landscape changes constantly, treat as a living document
scope: Greece, Cyprus, Portugal, Spain. Per master_plan §3 + §17, paid providers are explicitly out of scope in v1.
---

# Data sources for the Property Analyzer team — GR / CY / PT / ES

This document inventories the **free, public** data sources the Property Analyzer would draw on when doing a deep analysis of a single listing in any of the four target countries. It is intentionally conservative: every row has a working URL where possible; uncertain entries are flagged Confidence: Low.

**Field meanings used throughout:**

- **Coverage** — geographic + scope ("nationwide listings", "Athens metro only", etc.).
- **Language** — primary site language(s); EN noted only when an English version exists.
- **Access** — Free anonymous / Free login / Free but heavy JS / Public records but paywalled / Paid.
- **Friction** — Low / Medium / High. High friction means CAPTCHAs, anti-bot, login walls, paid extracts, or in-person-only steps.
- **Confidence** — High / Medium / Low — degree of certainty the source exists, is current, and behaves as described.

---

## 1. Greece (GR)

### 1.1 Listing portals

| Source | URL | Coverage | Language | Access | Friction | Confidence |
|---|---|---|---|---|---|---|
| Spitogatos | https://www.spitogatos.gr/en | Nationwide; tens of thousands of listings; largest GR portal. Owns Tospitimou, Spiti24, HomeGreekHome (shared DB). | EL/EN | Free anonymous browse | Low–Med (heavy JS, anti-bot at scale) | High |
| XE.gr Property | https://www.xe.gr/en/property | Nationwide; ~500k ads across categories; ~200k for sale; #1 classified-origin site. | EL/EN | Free anonymous browse | Low–Med | High |
| Tospitimou | https://en.tospitimou.gr/ | Nationwide; agent-listings-only (no FSBO); 600k+ records claimed. Same DB as Spitogatos. | EL/EN | Free anonymous browse | Low | High |
| Spiti24 | https://www.spiti24.gr/en | Nationwide; sister site of Spitogatos; same DB. | EL/EN | Free anonymous browse | Low | Med (likely duplicates) |
| HomeGreekHome | https://www.homegreekhome.com | Nationwide; Spitogatos group; same DB. | EL/EN | Free anonymous browse | Low | Med (likely duplicates) |

Practical note: Spitogatos / Tospitimou / Spiti24 / HomeGreekHome share an underlying database. Treat them as one source for deduplication purposes. XE.gr is genuinely independent.

### 1.2 Comparable-sales / transaction data

| Source | URL | Coverage | Language | Access | Friction | Confidence |
|---|---|---|---|---|---|---|
| Bank of Greece — Real Estate Statistics | https://www.bankofgreece.gr/en/statistics/real-estate-market | Nationwide quarterly RPPI (residential), CPPI (commercial), prime-yields series. Aggregates only — no per-property data. | EL/EN | Free anonymous | Low | High |
| Bank of Greece — Open Data portal | https://opendata.bankofgreece.gr/ | Same series as above, also downloadable as datasets. | EL/EN | Free, but the page returned 403 to automated fetch in our test (anti-bot) | Med | Med (URL exists, automated access flaky) |
| Spitogatos Property Index (SPI) | https://www.spitogatos.gr/ (linked from main site) | Asking-price index by area, residential/commercial/land. Asking prices, not transaction prices. | EL/EN | Free anonymous | Low | Med (well-known, but exact landing path shifts) |
| Greek Cities Open Data Census — building permits dataset | http://gr-city.census.okfn.org/dataset/building-permits.html | City-level open data inventory (varies by municipality). | EL/EN | Free | Med (coverage uneven) | Low (coverage thin and dated) |

**Hard gap:** *true* per-property transaction prices are **not publicly available** in Greece. Notarial deeds register at the Land Registry but are not browseable as a public price database. The Bank of Greece publishes only aggregated indices. This is a wall the Property Analyzer will hit early.

### 1.3 Cadastral / land registry

| Source | URL | Coverage | Language | Access | Friction | Confidence |
|---|---|---|---|---|---|---|
| Hellenic Cadastre (Ktimatologio) — main | https://www.ktimatologio.gr/ | Nationwide cadastral records; coverage rollout still in progress. | EL (some EN) | Free public-info pages; full extracts/certificates require application at a Cadastral Office. ~33% of DB available to interested parties online. | High (in-person and/or paid certificate often required) | High |
| Gov.gr — "Check your property in the cadastre" | https://www.gov.gr/en/ipiresies/polites-kai-kathemerinoteta/ellenes-tou-exoterikou/to-ktematologio-mou | Self-service access for property-owners to view their own cadastral entries. | EL/EN | Free, but requires Greek TaxisNet credentials (i.e. the agent itself can't log in for an arbitrary property). | High | High |
| Gov.gr — Land registration service hub | https://www.gov.gr/en/ipiresies/periousia-kai-phorologia/ktematographese | Index of e-services around cadastre (declarations, errors, appeals). | EL/EN | Most behind TaxisNet login | High | High |
| EU e-Justice — GR land registers page | https://e-justice.europa.eu/topics/registers-business-insolvency-land/land-registers-eu-countries/el_en | Authoritative description of how GR cadastre/land-registry access works for foreigners. | EN | Free anonymous | Low | High |

**Key constraint:** Greek cadastre is mixed — digital + paper — and **digital title searches alone are not legally sufficient**. A physical visit by a lawyer to the competent registry office is still required for high-confidence due diligence. Property Analyzer can only produce a *preliminary* cadastral indication.

### 1.4 Planning / permits

| Source | URL | Coverage | Language | Access | Friction | Confidence |
|---|---|---|---|---|---|---|
| e-Άδειες (e-Adeies) — national e-permits | https://www.gov.gr/en/upourgeia/upourgeio-periballontos-kai-energeias/tekhniko-epimeleterio-elladas-tee/ekdose-oikodomikon-adeion-e-adeies | Nationwide; all building permits since rollout flow through TEE's "My TEE" platform. | EL (limited EN) | Login-walled (My TEE / engineer credentials); permit numbers are posted publicly when issued, but full files aren't browseable. | High | High |
| Mitos — public-services registry entry | https://en.mitos.gov.gr/index.php/%CE%94%CE%94:Issue_of_Building_Permits_(e-adeies) | Documentation of how the e-Adeies process works (procedural reference, not a data source). | EN | Free | Low | High |

**Practical implication:** for a specific listing, the Property Analyzer typically cannot retrieve the building permit file directly. It can confirm a permit number's existence if quoted by the seller and reason about it from public posting indices, but full permit dossiers are engineer-portal-only.

### 1.5 Property tax / official valuations

| Source | URL | Coverage | Language | Access | Friction | Confidence |
|---|---|---|---|---|---|---|
| AADE — ENFIA (Unified Property Tax) guide | https://www.aade.gr/en/services-information/useful-guides/user-guide-basic-tax-rights-disabled/unified-property-tax-enfia | Definition of ENFIA + coefficients used. Reference, not a per-property lookup. | EL/EN | Free | Low | High |
| Antikeimenikes Axies (Objective Values) tables | Published by Min. of Finance; per-zone PDFs distributed via various tax-advisor and government sites; primary index hosted on AADE/ministry pages | Per-zone €/m² baselines for 13,808 areas (2021 reform). The Property Analyzer can derive an ENFIA estimate from listing characteristics + zone value. | EL | Free (PDFs); poorly indexed | Med (no clean machine-readable national table) | Med (system is real and well-known; specific URL routes shift; a stable canonical CSV/API does not exist publicly) |

### 1.6 Photos / floor plans (typical sources beyond the listing itself)

| Source | URL | Coverage | Language | Access | Friction | Confidence |
|---|---|---|---|---|---|---|
| Listing portals' own galleries | (per listing on Spitogatos / XE / Tospitimou) | Whatever the seller uploaded; rarely includes floor plans for resale stock. | EL/EN | Free | Low | High |
| Google Street View / Earth | https://www.google.com/maps | Exterior, neighborhood context. | Multi | Free | Low | High |
| Hellenic Cadastre orthophotos | https://www.ktimatologio.gr/ (orthophoto layer) | Aerial imagery for parcel context. | EL | Free anonymous (basic viewer) | Low–Med | Med (URL routes inside the viewer change) |

**Floor plans are largely not public in Greece.** When present, they're embedded in the listing only.

---

## 2. Cyprus (CY)

### 2.1 Listing portals

| Source | URL | Coverage | Language | Access | Friction | Confidence |
|---|---|---|---|---|---|---|
| Bazaraki | https://www.bazaraki.com/real-estate-for-sale/ | #1 classifieds site islandwide; agents + private sellers. Limassol/Nicosia/Larnaca/Paphos/Famagusta breakdown roughly 35/24/21/13/7. | EL/EN/RU | Free anonymous browse | Low | High |
| BuySell Cyprus | https://www.buysellcyprus.com/ | Major agency-driven aggregator; ~116k properties for sale claimed (combined houses + apartments + plots + commercial). | EN/EL/RU | Free anonymous browse | Low | High |
| Zyprus | https://www.zyprus.com/ | Independent agency-aggregator + owner valuation tools. | EN/EL | Free anonymous browse | Low | Med (smaller than the above two but a useful third source) |
| Cyprus Property Finder | https://cypruspropertyfinder.com/ | Brokerage-portal hybrid; smaller inventory. | EN | Free anonymous browse | Low | Low (brokerage front first; not a true marketplace by volume) |

### 2.2 Comparable-sales / transaction data

| Source | URL | Coverage | Language | Access | Friction | Confidence |
|---|---|---|---|---|---|---|
| DLS — Transfers of Sales statistics | https://portal.dls.moi.gov.cy/en/stats_category/enimerosi/statistika/poliseon/ | Monthly nationwide and per-district sale-document counts and aggregate values. Aggregates only. | EL/EN | Free anonymous | Low | High |
| Central Bank of Cyprus — Residential Property Price Indices | https://www.centralbank.cy/en/publications/residential-property-price-indices | Quarterly HPI from bank-mortgage valuations since 2006 (base 2010Q1=100). | EN | Free anonymous | Low | High |
| CYSTAT — Price Indices | https://www.cystat.gov.cy/en/SubthemeStatistics?id=47 | Quarterly HPI (CYSTAT methodology) plus sales statistics. | EL/EN | Free anonymous | Low | High |
| Cyprus Property News (third-party analysis) | https://news.cyprus-property-buyers.com/ | Editorialized district-level transaction analysis, often quoting DLS. Not a primary source but useful narrative companion. | EN | Free anonymous | Low | High (as a tertiary source) |

Cyprus is the strongest of the four countries for **public sales transaction signals** at district level, although per-property prices remain non-public.

### 2.3 Cadastral / land registry

| Source | URL | Coverage | Language | Access | Friction | Confidence |
|---|---|---|---|---|---|---|
| DLS Portal | https://portal.dls.moi.gov.cy/en/ | Nationwide cadastre + General Valuation. Online viewer for parcels, scanned cadastral plans (PDF), aerial imagery, planning zones. | EL/EN | Free anonymous for navigation/preview; e-applications for formal extracts. | Low–Med | High |
| Geoportal of Cyprus | https://www.geoportal.gov.cy/ | GIS layers (parcels, zoning, hydrography, etc.). | EL/EN | Free anonymous | Low | High |
| EU e-Justice — CY land registers | https://e-justice.europa.eu/topics/registers-business-insolvency-land/land-registers-eu-countries/cy_en | Procedural reference. | EN | Free | Low | High |

Cyprus has the **best public cadastral access of the four target countries** by a clear margin. The DLS portal alone gives the Property Analyzer parcel ID, scanned plan PDF, and the General Valuation in one place.

### 2.4 Planning / permits

| Source | URL | Coverage | Language | Access | Friction | Confidence |
|---|---|---|---|---|---|---|
| HIPPODAMUS / IPPODAMOS — e-permits portal | Linked from https://www.gov.cy/en/service/planning-permits/ | Mandatory since 1 July 2024 for all planning + building permit applications nationwide. | EL/EN | Login-walled for applicants; status posting may be partial | High (full files not publicly browseable) | High |
| Gov.cy — Planning Permits service page | https://www.gov.cy/en/service/planning-permits/ | Procedural index. | EN | Free | Low | High |
| District Local Government Organisations (EOA) | per-district websites e.g. https://eoalemesos.org.cy/en/faqs-licensing | District-level licensing FAQs and forms. | EL/EN | Free | Low | Med (per-district variability) |

### 2.5 Property tax / official valuations

| Source | URL | Coverage | Language | Access | Friction | Confidence |
|---|---|---|---|---|---|---|
| DLS — General Valuation (1.1.2021 base) | https://portal.dls.moi.gov.cy/en/geniki_ektimisi_category/enimerosi/geniki-ektimisi/genikes-plirofories/ | Per-property government-assessed value, accessible via DLS portal property search. | EL/EN | Free anonymous (basic property navigation) | Low | High |
| DLS — General Valuation FAQ | https://portal.dls.moi.gov.cy/en/geniki_ektimisi_category/enimerosi/geniki-ektimisi/synitheis-erotiseis/ | Methodology explanation. | EL/EN | Free | Low | High |

**Note:** national IPT was abolished from 1 Jan 2017. Municipal taxes, transfer fees, and capital-gains-tax basis still rely on the DLS valuation.

### 2.6 Photos / floor plans

| Source | URL | Coverage | Language | Access | Friction | Confidence |
|---|---|---|---|---|---|---|
| Listing portals' galleries | per listing on Bazaraki / BuySell / Zyprus | Seller-uploaded; new-build developments often include floor plans. | EL/EN/RU | Free | Low | High |
| DLS scanned cadastral plans | https://portal.dls.moi.gov.cy/en/alles-ypiresies/saromena-ktimatika-schedia/ | Parcel-level cadastral plans as PDF (footprint/boundary, not architectural floor plan). | EL/EN | Free anonymous | Low | High |
| Google Street View / Earth | https://www.google.com/maps | Context. | Multi | Free | Low | High |

---

## 3. Portugal (PT)

### 3.1 Listing portals

| Source | URL | Coverage | Language | Access | Friction | Confidence |
|---|---|---|---|---|---|---|
| Idealista PT | https://www.idealista.pt/en/ | Nationwide; market leader in PT; >1M total listings (PT+ES); proper EN site. | PT/EN/ES + others | Free anonymous browse | Med (anti-bot, rate-limit; CAPTCHAs at scale) | High |
| Imovirtual | https://www.imovirtual.com/ | Nationwide; OLX Group; second-largest by reach; some listings unique to it. | PT/EN | Free anonymous browse | Low–Med | High |
| Casa SAPO | https://casa.sapo.pt/ | Nationwide; oldest portal (since 2001); shares DB with SUPERCASA. | PT/EN | Free anonymous browse | Low | High |
| SUPERCASA | https://supercasa.pt/en-gb | Nationwide; same DB as Casa SAPO; ~200k properties. | PT/EN + 8 others | Free anonymous browse | Low | High |
| OLX PT | https://www.olx.pt/imoveis/ | Nationwide classifieds incl. private FSBO; high traffic. | PT | Free anonymous browse | Med (anti-bot) | High |

Cross-checking Idealista + Imovirtual + Casa SAPO/SUPERCASA + OLX is standard practice; no single portal has a monopoly.

### 3.2 Comparable-sales / transaction data

| Source | URL | Coverage | Language | Access | Friction | Confidence |
|---|---|---|---|---|---|---|
| INE — House Price Index | https://www.ine.pt/xportal/xmain?xpid=INE&xpgid=ine_indicadores&contecto=pi&indOcorrCod=0009201&selTab=tab0 | Quarterly nationwide + NUTS-2 HPI; year-on-year + median bank-appraisal value €/m². Aggregates only. | PT/EN | Free anonymous | Low | High |
| INE — Real-estate transactions / dwelling sales | https://www.ine.pt/ (search "Estatísticas dos Preços da Habitação") | Quarterly transaction-count tables (new vs secondary). Aggregates only. | PT/EN | Free anonymous | Med (INE search UX) | High |
| Confidencial Imobiliário — IPR (Housing Price Indexes) | https://www.confidencialimobiliario.com/en/base-de-dados/indices-de-precos-residenciais/ | Private-sector index methodology; some series free, deeper data subscription. | PT/EN | Mixed: aggregate summaries free; full data paid | Med | Med (free tier exists but the deeper data is a paid subscription — see Paid section) |

**Per-property transaction prices are not publicly browseable in Portugal.** Notarial sale acts are filed but not aggregated for public lookup.

### 3.3 Cadastral / land registry

| Source | URL | Coverage | Language | Access | Friction | Confidence |
|---|---|---|---|---|---|---|
| Predial Online | https://www.predialonline.pt/PredialOnline/ | Nationwide; permanent registry certificate (certidão permanente predial) by predial number. | PT | Free public landing; full certificate is a **paid e-service** (€15/year subscription per the EU e-Justice page). | Med | High |
| Casa Pronta | https://www.casapronta.pt/ | One-stop service for sale/donation/exchange transactions. Procedural service rather than data lookup. | PT | Login-walled for transactions | High | High |
| Justiça.gov.pt — registo predial portal | https://justica.gov.pt/Servicos/Pedir-registo-predial | Hub page for all registo predial e-services. | PT | Free landing | Low | High |
| BUPi — Balcão Único do Prédio | https://bupi.gov.pt/ | Cadastral identification system (rural cadastre rollout). Currently partial coverage (rural focus, expanding). | PT/EN | Free landing; full submission requires login | Med | High |
| SNIG — Sistema Nacional de Informação Geográfica | https://snig.dgterritorio.gov.pt/ | National GIS catalog with parcel/orthophoto layers. | PT | Free anonymous | Med (catalog UX) | High |
| EU e-Justice — PT land registers | https://e-justice.europa.eu/topics/registers-business-insolvency-land/land-registers-eu-countries/pt_en | Procedural reference. | EN | Free | Low | High |

**Key constraint:** Portugal's per-parcel certidão (certidão permanente predial) is *technically* online but gated by a €15/year per-property subscription on Predial Online. Treat it as a paid touchpoint per master_plan §17 even though the gateway portal is "free." The agent can read the listing predial number but cannot pull the live registry status without paying.

### 3.4 Planning / permits

| Source | URL | Coverage | Language | Access | Friction | Confidence |
|---|---|---|---|---|---|---|
| SIRJUE — national framework | Hub-style; entry typically via individual câmara municipal sites; e.g. https://www.cm-matosinhos.pt/urbanismo/gestao-urbanistica/normas-de-instrucao-de-processos-plataforma-do-sirjue | Nationwide framework; submission portals are per-municipality. | PT | Login-walled for applicants; some municipalities expose status look-up. | High | High |
| Lisbon — Urbanismo services | https://informacoeseservicos.lisboa.pt/servicos/cat/Urbanismo | Lisbon-only urbanism services + permit info. | PT | Mostly login-walled; some look-ups public | Med | High |
| Sintra Online — Urbanismo | https://cm-sintra.pt/digital/sintra-online-urbanismo | Per-municipality digital portal example. | PT | Free landing; submission login-walled | Med | High |
| Sesimbra — Plataforma Digital | https://www.sesimbra.pt/viver/urbanismo/plataforma-digital | Per-municipality digital portal example. | PT | Free landing; submission login-walled | Med | High |

There is no single national permit-search portal in Portugal. Each câmara municipal has its own. Property Analyzer must look up the relevant câmara per listing.

### 3.5 Property tax / official valuations

| Source | URL | Coverage | Language | Access | Friction | Confidence |
|---|---|---|---|---|---|---|
| Portal das Finanças — VPT (Valor Patrimonial Tributário) | https://www.portaldasfinancas.gov.pt/ | Per-property tax-assessed value via Caderneta Predial. | PT | Login-walled with Portuguese NIF; not accessible for arbitrary properties to a third-party agent | High | High |
| SIGIMI — Sistema de Informação Geográfica do IMI | Linked from Portal das Finanças (no stable public deep link) | Per-zone IMI location coefficients. The agent can derive a VPT estimate from listing characteristics + zone coefficient. | PT | Free anonymous (simulator) | Med | Med (URL routes shift; a stable public landing for SIGIMI's simulator is moved periodically) |

### 3.6 Photos / floor plans

| Source | URL | Coverage | Language | Access | Friction | Confidence |
|---|---|---|---|---|---|---|
| Listing portals' galleries | per listing on Idealista / Imovirtual / Casa SAPO / SUPERCASA | Seller/agent-uploaded; floor plans more common in PT than GR — many agencies include 2D plans. | PT/EN | Free | Low | High |
| Google Street View / Earth | https://www.google.com/maps | Context. | Multi | Free | Low | High |
| SNIG / DGT orthophotos | https://snig.dgterritorio.gov.pt/ | Aerial imagery. | PT | Free | Med | High |

---

## 4. Spain (ES)

### 4.1 Listing portals

| Source | URL | Coverage | Language | Access | Friction | Confidence |
|---|---|---|---|---|---|---|
| Idealista ES | https://www.idealista.com/en/ | Nationwide market leader; ~1.1M listings; 40–60M monthly visits. | ES/CA/EN/PT/IT/FR/DE | Free anonymous browse | Med–High (aggressive anti-bot, rate-limit, CAPTCHAs) | High |
| Fotocasa | https://www.fotocasa.es/en/ | Nationwide; #2; ~1.5M listings (incl. duplicates). Adevinta group. | ES/CA/EN | Free anonymous browse | Med (anti-bot) | High |
| Habitaclia | https://www.habitaclia.com/ | Strong in Catalonia, Balearics, Andorra; same group as Fotocasa. | ES/CA/EN | Free anonymous browse | Low–Med | High |
| Pisos.com | https://www.pisos.com/ | Nationwide; #3; ~300–500k listings; Vocento (media-group-owned). | ES | Free anonymous browse | Low | High |
| Yaencontre | https://www.yaencontre.com/ | Nationwide; idealista sister portal. | ES | Free anonymous browse | Low | High |
| Milanuncios | https://www.milanuncios.com/ | General classifieds incl. private FSBO; same group as Fotocasa. | ES | Free anonymous browse | Med (anti-bot) | High |

Practical note: Idealista + Yaencontre share group; Fotocasa + Habitaclia + Milanuncios share group. Plan for two genuinely-independent corpora plus Pisos.com.

### 4.2 Comparable-sales / transaction data

| Source | URL | Coverage | Language | Access | Friction | Confidence |
|---|---|---|---|---|---|---|
| Colegio de Registradores — Estadística Registral Inmobiliaria | https://www.registradores.org/en/actualidad/portal-estadistico-registral/estadisticas-de-propiedad | Quarterly Repeated-Sales HPI (IPVVR), average recorded prices, per-province. From actual registered sales. Aggregates only. | ES/EN | Free anonymous (PDFs/portal) | Low | High |
| INE — Índice de Precios de Vivienda (IPV) | https://www.ine.es/dyngs/INEbase/es/operacion.htm?c=Estadistica_C&cid=1254736152838&menu=ultiDatos&idp=1254735976607 | Quarterly nationwide + autonomous-community HPI from notarial deeds. Aggregates only. | ES/EN | Free anonymous | Low | High |
| Ministerio de Transportes y Movilidad Sostenible — Valor tasado de la vivienda | https://www.transportes.gob.es/el-ministerio/informacion-estadistica/vivienda-y-actuaciones-urbanas/estadisticas/valor-tasado-de-la-vivienda | Quarterly per-province (and per-municipality > 25k inhabitants) appraisal-based €/m² for free-market and protected housing. | ES | Free anonymous | Low | High |
| datos.gob.es — Estadística del valor tasado dataset | https://datos.gob.es/es/catalogo/a15002917-estadistica-del-valor-tasado-de-la-vivienda | Same series via national open-data portal. | ES | Free anonymous | Low | High |
| idealista18 (academic open dataset, 2018) | https://github.com/paezha/idealista18 | One-time geo-referenced micro-dataset of asking prices for Madrid/Barcelona/Valencia (2018). Asking, not sale. Frozen. | EN | Free, public repo | Low | High |

**Per-property transaction prices are not public.** Spain's PM proposed a national price-database in mid-2025 but it's not live. The Colegio de Registradores publishes the most rigorous public transaction-derived index (IPVVR), but only as aggregates.

### 4.3 Cadastral / land registry

| Source | URL | Coverage | Language | Access | Friction | Confidence |
|---|---|---|---|---|---|---|
| Sede Electrónica del Catastro | https://www.sedecatastro.gob.es/ | Nationwide (excl. Basque Country + Navarre, which run their own — see notes). Per-property search by reference catastral, address, polygon/parcel, or coordinates. | ES | Free anonymous for non-protected data; certified extracts require digital ID. | Low | High |
| Catastro — Búsqueda de inmuebles | https://www1.sedecatastro.gob.es/CYCBienInmueble/OVCBusqueda.aspx | Direct property search interface. | ES | Free anonymous | Low | High |
| Catastro — Valor de Referencia | https://www1.sedecatastro.gob.es/Accesos/SECAccvr.aspx | The "valor de referencia" (since 2022 — the floor-value used for transfer-tax base). | ES | Free anonymous | Low | High |
| Portal del Catastro | https://www.catastro.hacienda.gob.es/ | Documentation hub. | ES | Free | Low | High |
| Registro de la Propiedad — Coordinación con Catastro | https://www.mjusticia.gob.es/es/ciudadania/registros/propiedad-mercantiles/coordinacion-registro-catastro | Procedural reference. Actual nota simple / certificación retrieved via https://www.registradores.org/ — paid (≈€9 for nota simple). | ES | Free landing; certificate paid | High (for actual extract) | High |
| Basque Country — Diputaciones cadastres | https://www.bizkaia.eus/, https://www.gipuzkoa.eus/, https://www.araba.eus/ | Cadastres run by provincial diputaciones (not by Catastro). | ES/EU | Free | Med | Med (each diputación has its own portal; URLs and APIs vary) |
| Navarre — SITNA Cadastre | https://catastro.navarra.es/ | Navarre runs its own cadastre. | ES/EU | Free | Med | Med |

Spain is **the strongest of the four for free cadastral self-service**: a foreign agent can pull cadastral reference, surface, year built, classification, and the official valor de referencia for an arbitrary address with no login. The Registro de la Propiedad (legal title) is separate and per-extract-paid.

### 4.4 Planning / permits

| Source | URL | Coverage | Language | Access | Friction | Confidence |
|---|---|---|---|---|---|---|
| Madrid — Visor Urbanístico del Geoportal | https://www.madrid.es/portales/munimadrid/es/Inicio/Vivienda-urbanismo-y-obras/Urbanismo/Visor-Urbanistico-del-Geoportal/ | PGOU layer viewer for Madrid municipality. | ES | Free anonymous | Low | High |
| Madrid — CONEX (consulta de licencias y expedientes) | https://sede.madrid.es/portal/site/tramites/menuitem.62876cb64654a55e2dbd7003a8a409a0/?vgnextoid=08c7fba51ce63310VgnVCM1000000b205a0aRCRD | Madrid municipality license-file lookup. | ES | Free anonymous (status-level info) | Med | High |
| Zaragoza — Urbanismo | https://www.zaragoza.es/sede/portal/urbanismo/ | Per-year licences viewer + PGOU cartography. | ES | Free anonymous | Low | High |
| Sevilla — Información Urbanística | https://www.sevilla.org/transparencia/informacion-urbanistica | Plans, regulations. | ES | Free | Low | High |
| Andalucía — Consulta del Planeamiento Urbanístico | https://ws132.juntadeandalucia.es/situadifusion/pages/search.jsf | Region-wide planning instrument archive (scanned). | ES | Free anonymous | Med | High |
| Marbella — Urbanismo | https://urbanismo.marbella.es/ | Municipal urbanism site (relevant for HNW Costa del Sol). | ES | Free | Low | High |

There is **no single national permits portal in Spain**. Coverage is per-municipality with very uneven quality. Madrid, Barcelona, Zaragoza, Sevilla, and most Andalusian/Catalan capitals are good. Smaller municipalities are paper-only or login-walled. Andalucía's regional planning catalog is a useful regional fallback.

### 4.5 Property tax / official valuations

| Source | URL | Coverage | Language | Access | Friction | Confidence |
|---|---|---|---|---|---|---|
| Catastro — Valor catastral / IBI base | https://www1.sedecatastro.gob.es/CYCBienInmueble/OVCBusqueda.aspx | Per-property assessed value drives IBI. Owner sees full value with ID; non-owner sees most data without protected fields. | ES | Free anonymous (most fields); login for full | Low | High |
| Catastro — Valor de Referencia (since 2022) | https://www1.sedecatastro.gob.es/Accesos/SECAccvr.aspx | Tax-floor value for ITP/AJD transfer tax. | ES | Free anonymous (with cadastral ref) | Low | High |
| Per-municipality IBI rate tables | per ayuntamiento ordenanza fiscal site (e.g. https://sede.madrid.es/) | IBI tax-rate (urbana) varies by municipality and year. | ES | Free | Med (must locate the right ordenanza per municipality) | High |

### 4.6 Photos / floor plans

| Source | URL | Coverage | Language | Access | Friction | Confidence |
|---|---|---|---|---|---|---|
| Listing portals' galleries | per listing on Idealista / Fotocasa / Habitaclia / Pisos.com | Seller-uploaded; floor plans common for higher-end listings, less for cheap stock. | ES/CA/EN | Free | Low | High |
| Catastro — building footprint and parcel polygon | https://www1.sedecatastro.gob.es/ | Authoritative footprint, surface, year, internal subdivision per cadastral unit. Not architectural, but very informative. | ES | Free anonymous | Low | High |
| Google Street View / Earth | https://www.google.com/maps | Context. | Multi | Free | Low | High |
| PNOA orthophotos (IGN) | https://pnoa.ign.es/ | National aerial-photo program. | ES | Free | Med | High |

---

## 5. Paid (deferred — out of scope v1, master_plan §17)

Listed for completeness only. **Not recommended** for v1 build.

| Source | URL | Country | What it adds | Why deferred |
|---|---|---|---|---|
| Confidencial Imobiliário (full data) | https://www.confidencialimobiliario.com/ | PT | Granular price/yield series, asking-price index. | Subscription product; master_plan §17 |
| Predial Online — full certidão | https://www.predialonline.pt/PredialOnline/ | PT | Live registo predial certificate per parcel (€15/yr subscription). | Paid; master_plan §17 |
| Registradores.org — nota simple | https://www.registradores.org/ | ES | Per-property registry extract (~€9 each). | Paid; master_plan §17 |
| Idealista Data | https://www.idealista.com/en/data/ | ES/PT/IT | Idealista's commercial data product; full historical & API. | Paid; master_plan §17 |
| INE microdata custom requests | https://www.ine.es / https://www.ine.pt / https://www.cystat.gov.cy | ES/PT/CY | Researcher-grade microdata (transaction-level). | Application + sometimes fee; even when free, requires institutional access. Defer to year-2 R&D. |
| RICS / commercial appraisal databases | various | All | Independent valuations. | Out-of-scope per §17 |

---

## 6. Summary

### 6.1 Top-3 highest-confidence sources per country

These are the sources the Property Analyzer should **start every analysis with**. They are free, public, and verified live as of the research date.

**Greece**
1. **Spitogatos** (https://www.spitogatos.gr/en) — primary listing inventory, with sister-DB sites for completeness.
2. **XE.gr Property** (https://www.xe.gr/en/property) — independent listing corpus to cross-check Spitogatos.
3. **Bank of Greece — Real Estate Statistics** (https://www.bankofgreece.gr/en/statistics/real-estate-market) — only authoritative, free macro source for residential and commercial price indices.

**Cyprus**
1. **DLS Portal** (https://portal.dls.moi.gov.cy/en/) — cadastre, plans, General Valuation in one place; best free cadastral access in v1 scope.
2. **Bazaraki** (https://www.bazaraki.com/real-estate-for-sale/) — primary listing inventory islandwide.
3. **DLS Transfers of Sales statistics** (https://portal.dls.moi.gov.cy/en/stats_category/enimerosi/statistika/poliseon/) — best free transaction data of the four countries.

**Portugal**
1. **Idealista PT** (https://www.idealista.pt/en/) — primary listing inventory with EN UI.
2. **INE — House Price Index** (https://www.ine.pt/) — authoritative free macro source.
3. **Imovirtual** (https://www.imovirtual.com/) — independent corpus to deduplicate against Idealista (Casa SAPO/SUPERCASA share their own DB so they count as one).

**Spain**
1. **Sede Electrónica del Catastro** (https://www.sedecatastro.gob.es/) — best free per-property cadastral lookup in the EU; gives footprint, surface, year, valor de referencia.
2. **Idealista ES** (https://www.idealista.com/en/) — primary listing inventory.
3. **Colegio de Registradores — Estadística Registral Inmobiliaria** (https://www.registradores.org/en/actualidad/portal-estadistico-registral/estadisticas-de-propiedad) — most rigorous free transaction-derived HPI.

### 6.2 Gaps — categories where free coverage is thin

These are the walls the Property Analyzer is most likely to hit. Each is a **future-infrastructure trigger** per master_plan §4.2 — when an agent demonstrably needs one of these and the wall is real, it justifies building scraping/integration/manual-look-up tooling.

| Gap | Affects | Severity | Implication |
|---|---|---|---|
| **Per-property transaction (sale) prices** | GR, PT, ES (and CY at per-property granularity) | High | All four countries publish only aggregate HPIs. Per-deal prices live in notarial deeds and registry records and are not browseable. Agent will need scraped asking-price comps + bank-appraisal proxies as a substitute. Probable infrastructure trigger: a "comps engine" service that pulls listings + sold-listings (Idealista/Spitogatos remove sold listings, so requires longitudinal scraping over time). |
| **Floor plans for resale stock** | All four | Med | Floor plans are not in any public registry. They appear inconsistently in listings — usually for new-build, rarely for resale. Agent will need a vision pipeline to derive plans from photos, or rely on cadastral footprints (CY/ES — yes; GR/PT — partial). |
| **Building permits / dossiers per listing** | GR, PT, partly ES | Med-High | GR (e-Adeies) and PT (SIRJUE) are login-walled at file level. ES is per-municipality and uneven. CY is best of the four (gov.cy + EOA portals) but still login-walled at file level. Probable trigger: a "permit-file fetcher" requiring engineer-portal credentials, OR a manual-lookup queue routed to local lawyers. |
| **Legal title (charges, liens, exact ownership)** | All four | High | Free portals show indications, but authoritative status requires paid certificates: PT Predial Online (€15/yr), ES nota simple (~€9 each), CY DLS extract (fee), GR cadastral office visit. Property Analyzer can flag indications but cannot certify. v1 should treat title-clearing as a human/lawyer step, not an agent step. |
| **Greek cadastre fragmentation** | GR | High | Coverage rollout still incomplete; mixed digital + paper system; many areas still require physical land-registry visits. The agent's confidence ceiling for GR cadastral status is fundamentally lower than for the other three countries. |
| **Spanish per-municipality permits coverage** | ES | Med | Madrid/Barcelona/Andalucía good; smaller municipalities thin. Spans 8,000+ ayuntamientos; no national portal. Agent must encode per-city look-ups; likely a long-tail problem. |
| **Photos beyond what the listing shows** | All four | Low-Med | Workable substitutes: Google Street View (exterior), national orthophotos (aerial), Catastro footprint diagrams (ES). Floor plans remain the hardest gap. |
| **Comparable-sales deduplication across portals** | PT, ES (and partly GR) | Med | Same property is often listed on Idealista, Imovirtual, Casa SAPO/SUPERCASA, and OLX simultaneously, with different agents and different photos. Deduplication requires fuzzy matching on address/coordinates/surface/photos. Probable trigger: a dedup service. |

### 6.3 Caveats and disclaimer

- **This is not a complete inventory.** Public-data landscapes evolve constantly — new portals launch, government services migrate URLs, paywalls go up and come down.
- Several entries are flagged Confidence: Med because the source provably exists and is widely referenced, but the *exact* deep-link route can shift (this is especially true for INE-style statistical bureaus and per-municipality permit portals).
- The agent should treat any URL in this document older than 90 days as **needing a live re-check** before relying on it for a deal-relevant analysis.
- Any source not in this document does not necessarily mean "doesn't exist" — it means we did not find it in this research pass. Add to this document, don't assume absence.
- Paid providers were investigated only enough to isolate them under §5; per master_plan §17 they are not recommended for v1.

---

## 7. Document control

| Field | Value |
|---|---|
| Document ID | research-data-sources-property-analyzer |
| Version | 0.1 |
| Author | data-source-researcher (agent) |
| Research date | 2026-05-06 |
| Reviewer | (pending) plan-author for 01-property-analyzer.md |
| Status | Draft, awaiting review |
| Linked task | development/tasks/01-property-analyzer/task-01-research-data-sources.md |
| Linked plan | development/plans/01-property-analyzer.md (to be drafted) |
