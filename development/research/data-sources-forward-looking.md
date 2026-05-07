---
doc_id: research-data-sources-forward-looking
purpose: Inventory of free/public announcement-driven data sources for the Forward-Looking Intelligence team (Team 4) across GR, CY, PT, ES. Covers government gazettes, planning ministries, tax/fiscal portals, transport authorities, tourism authorities, golden-visa portals, STR regulation portals, and EU-level sources.
research_date: 2026-05-07
researcher: data-source-researcher (agent)
status: Draft — first pass; regulatory landscape changes constantly and gazette content is inherently irregular. Treat as a living document.
scope: Greece, Cyprus, Portugal, Spain. Per master_plan §3 + §17, paid providers are explicitly out of scope in v1.
related:
  - development/research/data-sources-property-analyzer.md (Team 1 inventory, v0.1, 2026-05-06)
  - development/research/data-sources-market-scanner.md (Team 2 inventory, v0.1, 2026-05-07)
  - development/research/data-sources-macro-researcher.md (Team 3 inventory, v0.1, 2026-05-07)
constitutional_references:
  - development/plans/master_plan.md (v0.5)
  - development/FounderDesicions/Desicion-task-5.md
  - development/FounderDesicions/Desicion-task-9.md
  - development/FounderDesicions/Desicion-task-13.md
---

# Data sources for the Forward-Looking Intelligence team — GR / CY / PT / ES

This document inventories the **free, public** announcement-driven data sources for Team 4 (Forward-Looking Intelligence). The consumption pattern here is fundamentally different from Teams 1–3:

- **Team 1:** Deep single-listing pulls and comparables
- **Team 2:** Fast list-page scanning at scale
- **Team 3:** Authoritative macro indicators with periodic release cadence
- **Team 4 (this document):** Event tracking — gazettes publish irregularly; regulatory consultations have public comment periods; infrastructure projects move through procurement → gazetted contract award → construction → opening. The signal is the announcement event, not the time series.

The distinction matters for data engineering: Teams 1–3 pull on schedule. Team 4 must detect new events in irregular-cadence sources, evaluate lead time (how far in advance is this announced?), and flag the announcement with a forward date for the forecast horizon.

**Field meanings used throughout (forward-looking-specific, beyond standard fields):**

- **Coverage** — geographic and topical scope.
- **Language** — primary language(s).
- **Access** — Free anonymous / Free, login required / Free, captcha-prone.
- **Friction** — Low / Medium / High for automated or semi-automated pull.
- **Announcement cadence** — Irregular / Daily / Weekly / Quarterly / Annual. Gazettes are typically daily publication but with irregular content relevant to real estate.
- **Notice latency** — How quickly after a regulatory or political decision is the announcement public? (E.g. laws typically gazetted same-day of enactment; ministerial decrees may follow weeks later.)
- **Lead time** — How far in advance are events typically announced before they take effect? (E.g. Spain golden visa abolition was announced ~6 months before the programme closed.)
- **Format** — Gazette PDF / Structured XML / RSS / Press release HTML / Web portal.
- **Searchability** — Full-text search / Metadata-only / Historical archive available.
- **Multi-language** — Whether content is available in a language other than the primary official language.
- **Confidence** — High / Medium / Low. Low always has explicit reason stated.

---

## 1. Greece (GR)

### 1.1 National Government Gazette (ΦΕΚ — Φύλλο Εφημερίδας της Κυβερνήσεως)

| Source | URL | Coverage | Language | Access | Friction | Cadence | Notice latency | Lead time | Format | Searchability | Multi-language | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| National Printing House — ΦΕΚ Search Portal | https://search.et.gr/el/ | All laws, presidential decrees, ministerial decisions published in any ΦΕΚ series (A: Acts of general regulatory scope; B: Secondary legislation / ministerial decisions — most RE-relevant; C: Judicial; D: Urban planning / expropriation decrees — **directly relevant**; Β' Series contains most property and STR regulations) | EL | Free anonymous | Medium (Greek-only interface; PDF-centric; no bulk RSS) | Irregular (daily publication schedule, but relevant RE content is irregular) | Same-day for enacted laws; 1–4 weeks for ministerial implementation decrees after enabling law | Varies: law itself may announce effective date 30–180 days forward; planning decrees often effective immediately on gazette date | Gazette PDF (A4 scanned PDFs for older content; digitally native PDFs from ~2000s) | Full-text search by keyword + ΦΕΚ issue number + date range. Historical archive available from 1900. No bulk download API. | EL only | High |
| gov.gr ΦΕΚ portal (convenience mirror) | https://www.gov.gr/en/ipiresies/dikaiosune/nomothesia/phulla-ephemeridas-tes-kuberneses-phek | Mirror / index linking to et.gr search. Provides English-language navigation wrapper around the same ΦΕΚ content. | EL/EN (navigation EN; content EL) | Free anonymous | Low | Same as et.gr | Same as et.gr | Same as et.gr | HTML index → PDF download | Metadata search only at gov.gr level; full-text at et.gr | Navigation EN; content EL only | High |

**Notes on GR gazette for forward-looking work:** Series Δ' (Delta) is the single most important gazette series for urban planning and real estate: it publishes Presidential Decrees on zoning designation, settlement boundary changes, expropriation orders, and building restriction decisions. Series Β' (Beta) carries ministerial decisions including ENFIA objective value updates, STR regulation changes, and golden visa ministerial implementation circulars. Series Α' (Alpha) carries primary legislation. There is no RSS or machine-readable feed from et.gr; monitoring requires periodic scraping or manual polling of the daily ΦΕΚ index. This is a significant gap vs comparable EU sources.

---

### 1.2 Planning Ministry / Urban Development Portal

| Source | URL | Coverage | Language | Access | Friction | Cadence | Notice latency | Lead time | Format | Searchability | Multi-language | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| YPEN — Ministry of Environment and Energy (Υπουργείο Περιβάλλοντος και Ενέργειας) | https://ypen.gov.gr/ | Primary authority for: spatial planning legislation, building code (Νέος Οικοδομικός Κανονισμός), urban plan approvals, environmental permitting, coastal zone management, heritage building designations. Publishes legislative circulars, planning proposals, and public consultation announcements. | EL (EN partial) | Free anonymous | Medium (JS-heavy; press releases not structured; no RSS) | Irregular (ministerial news/press releases) | Days after decision; legislative consultation documents published 15–30 days before public comment close | Public consultation: 15–30 days before close; legislation: days after enactment | Press release HTML + linked PDF documents | No full-text search of YPEN site; press releases browseable by date; PDFs not indexed | EL primarily; some EN news items | High |
| TEE SDM Portal — Urban Planning Data (Τεχνικό Επιμελητήριο Ελλάδος) | https://sdigmap.tee.gov.gr/sdmportal/en/ | National database of building permits and property card data maintained by the Technical Chamber of Greece (TEE). Building permit submissions must go through e-adeies.ypen.gov.gr; approval status visible here. | EL/EN | Free (public access for basic data); full data requires TEE membership | Medium | Irregular (permit submissions ongoing) | Real-time permit status | N/A — permits are point-in-time events | Web portal | Per-building search by address/parcel; no bulk export | EN interface available | Medium (existence confirmed; coverage completeness uncertain — Confidence: Medium) |
| Κτηματολόγιο — Hellenic Cadastre | https://www.ktimatologio.gr/ | Per-parcel ownership, encumbrances, and zoning designation database. Critical for understanding existing use status before evaluating forward-looking rezoning signals. Not an announcement source per se, but essential lookup for context. | EL/EN | Free for basic search; certified extracts require payment/registration | Medium (JS-heavy) | Static (updated on transaction/decree) | N/A | N/A | Web portal + PDF extracts | Per-parcel search by coordinates or cadastral reference | EN available | High |

---

### 1.3 Tax and Fiscal Regime Portal

| Source | URL | Coverage | Language | Access | Friction | Cadence | Notice latency | Lead time | Format | Searchability | Multi-language | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| AADE — Unified Property Tax (ENFIA) and Objective Values | https://www.aade.gr/en/e9enfia | ENFIA legislation, objective-value (αντικειμενική αξία) zone tables, ENFIA payment schedule announcements. Objective values form the ENFIA tax base and are also used for transfer tax calculations. Published per zone across ~13,808 tax zones. | EL/EN | Free anonymous (zone tables publicly posted); per-property ENFIA assessment requires myAADE login | Low (static pages); Medium (zone map is JS-heavy) | Irregular (objective value updates are ad-hoc by legislation; ENFIA bills issued annually March–April) | Same-day gazette publication when objective values change; ENFIA bill portal opens ~March | Objective value changes: typically 0–3 months notice before new base takes effect; ENFIA bill: annual cycle, known well in advance | PDF zone tables + interactive map at myAADE; legislative announcement via ΦΕΚ | Zone-level lookup; no bulk download; full ENFIA matrix requires manual cross-reference | EL primarily; EN page exists but limited | High |
| AADE — Short-Term Rental (STR) Registry (myDATA / AMA portal) | https://www.aade.gr/en/short-term-rental | Registry of all STR properties in Greece; operators must register and obtain an AMA (Αριθμός Μητρώου Ακινήτου — property registration number). Registry also carries geographic STR ban zones (e.g. central Athens districts 1–3 banned from new AMA registrations in 2025). New rules effective October 1, 2025 under Law 5170/2025. | EL/EN | Free for AMA lookup (search by property); bulk data not publicly downloadable; operator portal requires login | Low (search interface); Medium (no bulk export) | Irregular (policy changes via ΦΕΚ; registry compliance ongoing) | Policy change: same-day gazette; implementation: 3–10 months after gazette depending on Law | Law 5170/2025 announced January 2025; new standards effective October 2025 (10 months lead time) | Web search interface + PDF guidance circulars | Per-property AMA number lookup; no statistical bulk access | EN guidance available | High |

---

### 1.4 Transport Authorities

| Source | URL | Coverage | Language | Access | Friction | Cadence | Notice latency | Lead time | Format | Searchability | Multi-language | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Elliniko Metro S.A. (formerly Attiko Metro) — Press Releases | https://www.emetro.gr/?lang=en | Athens Metro Lines 1–4 + Thessaloniki Metro construction updates, procurement awards, opening date announcements, EIB financing announcements. Line 4 (13 km, 15 stations) under construction; tunnels to be completed 2026; opening expected 2027–2028. Glyfada–Elliniko extension studies started Oct 2025. | EL/EN | Free anonymous | Low (static WordPress-style site) | Irregular (press releases on project milestones) | Press release issued within days of milestone | Varies: major milestones announced 6–24 months in advance (e.g. opening dates projected years ahead) | Press release HTML + linked PDFs | Browseable archive by date; no full-text search; no RSS confirmed | EN language option available | High |
| Ministry of Infrastructure and Transport (Υπουργείο Υποδομών και Μεταφορών) | https://www.yme.gr/ | Road network development, port investments, airport concessions, motorway extensions. Press releases on procurement awards, EIB/RRF-funded project approvals. | EL (EN partial) | Free anonymous | Medium (no structured feed; press releases browseable) | Irregular | Days after decision | Varies per project type; major motorway projects: 12–36 months from procurement award to construction start | Press release HTML | No search function; browseable by date | EL primarily | Medium (site exists; press release archiving quality uncertain — Confidence: Medium) |

---

### 1.5 Tourism Authorities

| Source | URL | Coverage | Language | Access | Friction | Cadence | Notice latency | Lead time | Format | Searchability | Multi-language | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Greek National Tourism Organisation (GNTO / ΕΟΤ) | https://www.gnto.gov.gr/ | Official tourism promotion and policy announcements; cruise ship cap decisions (Santorini 8,000/day cap); tourism zone designations; STR-related tourism policy. Tourism arrivals press releases (2025: 38M visitors; 2024 cruise record 5,490 calls). | EL/EN | Free anonymous | Low | Irregular (press releases) | Days after decision | Tourism season announcements: 2–4 months in advance; policy decisions: irregular | Press release HTML | Browseable; no structured search | EN version available | High |
| Enterprise Greece — Tourism and Investment Announcements | https://www.enterprisegreece.gov.gr/ | Foreign direct investment facilitation body; publishes golden-visa programme statistics, investment pipeline announcements, and tourism-related FDI news. Tracks incoming hotel/resort investment projects. | EN/EL | Free anonymous | Low | Irregular | Days after decision | Varies | Press release HTML; newsletter | Browseable | EN primary | High |

---

### 1.6 Golden-Visa / Foreign-Buyer Portal

| Source | URL | Coverage | Language | Access | Friction | Cadence | Notice latency | Lead time | Format | Searchability | Multi-language | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Ministry of Migration and Asylum — Golden Visa page | https://migration.gov.gr/en/golden-visa/ | Official description of current golden visa rules. As of August 31, 2024 tiered structure: €800k (Athens/Thessaloniki/Mykonos/Santorini/islands >3,100 residents); €400k (all other areas); €250k (commercial-to-residential conversions / heritage). STR prohibited on golden-visa-acquired properties. New startup route introduced under Law 5162/2024. Record 9,289 applications in 2024. | EL/EN | Free anonymous | Low | Irregular (policy-driven updates) | Same-day gazette + Ministry website update within days | Golden visa threshold changes in 2024 were announced August 31, 2024 with immediate effect (minimal lead time); STR restriction had earlier notice via gazette | Static web page (updated on policy change) + linked ΦΕΚ gazette references | No search; single static page | EN available | High |

---

### 1.7 Short-Term Rental Regulation

| Source | URL | Coverage | Language | Access | Friction | Cadence | Notice latency | Lead time | Format | Searchability | Multi-language | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| AADE — STR Portal (AMA Registry + zone bans) | https://www.aade.gr/en/short-term-rental | (Same source as §1.3 above.) Zone-specific STR bans (central Athens districts 1–3 since Jan 2025); new standards enforcement from Oct 2025 under Law 5170/2025; AMA registration system. Key for forward-looking signal: monitoring gazette for new district ban extensions and licence limits. | EL/EN | Free | Low | Irregular | Same-day gazette publication | Law 5170/2025: 10 months notice (January to October 2025); zone bans: announced via ΦΕΚ with immediate or 30-day effect | Web portal + gazette | AMA number lookup | EN available | High |
| KeepTalkingGreece.com (monitoring aggregator — secondary) | https://www.keeptalkinggreece.com/ | English-language secondary source that monitors GR gazette and ministry announcements and summarises in EN. Useful as an alert layer for GR-language-only gazette content. Not a primary source; use only to identify gazette issues to then verify directly. | EN | Free anonymous | Low | Irregular (news feed) | 1–7 days after gazette publication | N/A (derivative) | HTML news feed; some RSS | Searchable by keyword | EN only | Medium (useful as secondary alert only; confirm all findings at et.gr — Confidence: Medium as primary; High as alert layer) |

---

### 1.8 Paid (deferred — out of scope v1, master_plan §17)

| Source | URL | What it adds | Why deferred |
|---|---|---|---|
| Lexology / Mondaq Greece RE regulatory monitoring | Various | Aggregated English-language summaries of GR legislative changes, including property law updates | Paid monitoring service; master_plan §17 |
| Taxheaven.gr (full database) | https://www.taxheaven.gr/ | Comprehensive Greek tax law archive with legislative history; some free content but full access is paid subscription | Partially gated; master_plan §17 |

---

## 2. Cyprus (CY)

### 2.1 National Government Gazette (Επίσημη Εφημερίδα της Δημοκρατίας)

| Source | URL | Coverage | Language | Access | Friction | Cadence | Notice latency | Lead time | Format | Searchability | Multi-language | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Government Printing Office — Official Gazette | https://www.mof.gov.cy/mof/gpo/gazette.nsf/officialgazette-en/officialgazette-en | All Cypriot laws, subsidiary legislation (Regulations, Orders, Notifications), and government announcements. Key sections for RE: town-planning regulations, immovable property laws, transfer fee schedules, STR regulations, golden-visa investment thresholds. | EL (Greek Cypriot dialect) | Free anonymous | High (Lotus Notes-based legacy interface; difficult navigation; no bulk download; no RSS) | Irregular (published when needed; typically several times per week) | Same-day or next-day for enacted legislation | Varies: some subsidiary legislation effective immediately on gazette date; major policy changes may have 30–90 day implementation period | PDF documents (typically scanned or digitally-produced) | Metadata search only (by date range, part number); no full-text search of gazette content | EL only; some official documents have EN translations on ministry websites | Medium (existence confirmed; interface quality and searchability are poor — significant friction for automated monitoring — Confidence: Medium) |
| cylaw.org — Cyprus Law Archive | http://www.cylaw.org/ | Third-party consolidated archive of Cyprus laws and regulations with an improved search interface versus the official gazette. Links back to official gazette PDFs where available. Covers constitutional provisions, laws, and subsidiary legislation. | EL/EN (bilingual for many laws) | Free anonymous | Low | Irregular (mirrors official gazette updates) | Days after official gazette publication | Same as official gazette | HTML consolidated texts + links to PDFs | Full-text search available; historical coverage from independence (1960) | EL/EN bilingual coverage for major laws | Medium (third-party; useful as secondary access layer; confidence in completeness: Medium) |

**Notes on CY gazette:** The Cypriot Official Gazette has notably poor digital infrastructure compared to other EU member states. The Lotus Notes-based interface (mof.gov.cy/gpo) makes automated monitoring difficult. cylaw.org provides a materially better search experience for historical law research, but is a third-party site. For forward-looking monitoring (detecting new STR regulations, golden-visa rule changes, planning amendments), manual or semi-automated monitoring of the gazette at low frequency (weekly) is the realistic approach in v1.

---

### 2.2 Planning Ministry / Urban Development Portal

| Source | URL | Coverage | Language | Access | Friction | Cadence | Notice latency | Lead time | Format | Searchability | Multi-language | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Department of Town Planning and Housing (DTPH) — Hippodamus Portal | https://hippodamus.tph.moi.gov.cy/ | Electronic submission and tracking of planning permits and building permits. Since July 1, 2024, all applications mandatory through Hippodamus. The portal tracks permit pipeline per district. Public-facing component shows permit status; statistics on permit volumes published periodically by CYSTAT. | EL/EN | Free (public status lookup); applicant-level portal requires registration | Medium (login required for full functionality) | Irregular (permit submissions ongoing) | Real-time permit status updates | N/A — permits are point-in-time events | Web portal | Per-application status lookup; no bulk statistical view | EN available | High |
| Ministry of Interior — Town Planning and Housing (main portal) | https://www.moi.gov.cy/moi/urbanguard/urbanguard.nsf/dmltph_en/dmltph_en | Planning policy announcements, area development plans (Local Plans), public consultation notices for new development schemes. Local Plans are the primary forward-looking zoning instrument in CY (Limassol Local Plan, Paphos Local Plan, etc.). | EL/EN | Free anonymous | Medium (legacy portal; no RSS) | Irregular (planning consultations) | Days after ministerial decision | Public consultation: 30–60 days before close; Local Plan adoption: months to years from draft to gazette | PDF documents + HTML announcements | No structured search | EN partially available | Medium (portal confirmed; currency of content uncertain — Confidence: Medium) |
| data.gov.cy — Town Planning and Housing datasets | https://www.data.gov.cy/en/group/41 | Cyprus open data portal with datasets from the Department of Town Planning and Housing: building permits by district/year, planning applications, land-use statistics. Machine-readable CSV/XLSX. | EL/EN | Free anonymous | Low | Annual/quarterly updates | Months after reference period | N/A | CSV / XLSX | Full dataset download | EN available | Medium (portal confirmed; dataset freshness varies — Confidence: Medium) |

---

### 2.3 Tax and Fiscal Regime Portal

| Source | URL | Coverage | Language | Access | Friction | Cadence | Notice latency | Lead time | Format | Searchability | Multi-language | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Cyprus Tax Department — Official Portal | https://www.mof.gov.cy/mof/TAX/taxdep.nsf/index_en/index_en | Tax legislation announcements including: Immovable Property Tax (IPT — abolished since January 2017 but legacy data), transfer fee schedules, capital gains tax on immovable property, annual immovable property valuations. | EL/EN | Free anonymous | Medium (legacy interface) | Irregular (legislative changes) | Same-day gazette; Tax Department circular within days | Varies: transfer fee changes typically gazetted with 30–90 day lead | PDF circulars + HTML guidance | No structured search | EN guidance available | High |
| Ministry of Interior — Residency by Investment (Golden Visa) | https://www.moi.gov.cy/moi/crmd/crmd.nsf/index_en/index_en | Current residency-by-investment rules: €300k minimum property investment; income requirement €50k/year + €15k/spouse + €10k/dependent. Real estate eligible (unlike Portugal post-2023). Citizenship-by-investment abolished 2020. Note: Parliament debating reduction to €250k as of 2025. | EN | Free anonymous | Low | Irregular (policy-driven) | Same-day announcement when rules change | Recent changes: announced via official website + gazette; lead time before effect: varies, typically 30–90 days | HTML + linked gazette PDF | No search; single rules page | EN available | High |

---

### 2.4 Transport Authorities

| Source | URL | Coverage | Language | Access | Friction | Cadence | Notice latency | Lead time | Format | Searchability | Multi-language | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Hermes Airports — Official Site | https://www.hermesairports.com/ | Larnaca and Paphos international airports. Key announcement: December 2024 concession extension to 2033; €170M expansion programme (€95M Larnaca + €75M Paphos); financing signed March 2025; construction commencing Q1 2025; target capacity 17M passengers/year. | EN | Free anonymous | Low | Irregular (corporate press releases) | Days after board decision or signing | Major expansion: 2024 announcement with 24–36 month construction horizon | Press release HTML | Browseable; no RSS | EN primary | High |
| Department of Public Works (Ministry of Transport) | https://www.mcw.gov.cy/ | Road construction, bridge projects, port improvements, government building projects. Annual investment programme published. €112M public works programme confirmed for 2024 including road upgrades and anti-flood works. | EL/EN | Free anonymous | Low | Irregular (annual programme + project milestones) | Annual programme: ~January each year; individual project awards: within days | Annual: 12 months in advance; individual project: varies | PDF programme document + press releases | No search | EN available | Medium (site confirmed; completeness of project announcements uncertain — Confidence: Medium) |

---

### 2.5 Tourism Authorities

| Source | URL | Coverage | Language | Access | Friction | Cadence | Notice latency | Lead time | Format | Searchability | Multi-language | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Deputy Ministry of Tourism | https://www.tourism.gov.cy/ | STR registration rules, cruise port policy, hotel licensing policy, tourist accommodation standards. Key for detecting: changes to STR requirements, cruise port investment announcements (Limassol port development), licensing moratoria in specific resort areas. | EL/EN | Free anonymous | Low | Irregular | Days after ministerial decision | Policy decisions: varies; major changes typically 30–90 days before effective date | HTML press releases + PDF regulations | No structured search | EN available | Medium (existence confirmed; specific STR/cruise content currency uncertain — Confidence: Medium) |

---

### 2.6 Golden-Visa / Foreign-Buyer Portal

*Covered under §2.3 above (Ministry of Interior — Residency by Investment page). No separate dedicated investment promotion portal equivalent to Enterprise Greece exists for CY at the same scale; the CIPA (Cyprus Investment Promotion Agency) at https://www.cipa.gov.cy/ covers FDI broadly but golden-visa rules are administered through Ministry of Interior.*

| Source | URL | Coverage | Language | Access | Friction | Cadence | Notice latency | Lead time | Format | Searchability | Multi-language | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| CIPA — Cyprus Investment Promotion Agency | https://www.cipa.gov.cy/ | FDI incentives, investment-zone designations, enterprise zones, and investment-grade project pipeline. Not the primary golden-visa authority but covers broader investor-relevant policy context. | EN | Free anonymous | Low | Irregular | Days | Varies | HTML | No search | EN | Medium (site confirmed; relevance for RE announcements is indirect — Confidence: Medium) |

---

### 2.7 Short-Term Rental Regulation

| Source | URL | Coverage | Language | Access | Friction | Cadence | Notice latency | Lead time | Format | Searchability | Multi-language | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Deputy Ministry of Tourism — STR rules | https://www.tourism.gov.cy/ | (Same as §2.5.) STR registration requirements, permitted zones, compliance rules. CY mandates STR registration for all operators. Rules updated periodically via subsidiary legislation gazetted in the Official Gazette. | EL/EN | Free | Low | Irregular | Same-day gazette | Typically 30–90 days notice | HTML + gazette PDF | No search | EN available | Medium (rules exist; specific page for STR content may vary — verify URL before citing — Confidence: Medium) |

---

### 2.8 Paid (deferred — out of scope v1, master_plan §17)

| Source | URL | What it adds | Why deferred |
|---|---|---|---|
| Eurofast Cyprus regulatory bulletins | https://eurofast.eu/cyprus/ | English summaries of CY tax and regulatory changes | Paid advisory; master_plan §17 |

---

## 3. Portugal (PT)

### 3.1 National Government Gazette (Diário da República)

| Source | URL | Coverage | Language | Access | Friction | Cadence | Notice latency | Lead time | Format | Searchability | Multi-language | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Diário da República Eletrónico | https://diariodarepublica.pt/dr/home | All Portuguese laws (Série I), regulations and ministerial orders (Série II), which includes: housing law changes, Alojamento Local (STR) rules, IMI rate announcements, golden-visa/AIMA policy, urban rehabilitation area (ARU) designations, building code changes. Série II is published multiple times daily; Série I less frequently. | PT | Free anonymous | Low (well-designed modern portal) | Daily (multiple publications per day for Série II; Série I as enacted) | Same-day for enacted legislation; Série II orders within days of ministerial signature | Varies: IMI rates announced ~October for following year (2–3 months lead); housing law changes often with 30–90 day implementation period; Alojamento Local changes had variable lead time (Lei 56/2023 effective immediately on gazette date) | Digitally-native PDFs + HTML versions. Modern structured format since July 2006 reform. | Full-text search available at diariodarepublica.pt. Historical archive from 1820. RSS feed available for Série II-L (procedimentos): https://files.diariodarepublica.pt/rss/serie2&parte=l-html.xml | PT only | High |

**Notes on PT gazette:** The Diário da República is among the best-designed government gazettes in the four target countries. Free, full-text search, structured HTML versions alongside PDFs, and at least one confirmed RSS feed for a gazette subsection. The RSS feed for Série II-L (procedimentos) is a low-friction monitoring point for administrative procedure announcements. For housing legislation (Série I), no RSS is confirmed — periodic scraping or monitoring via the main portal search is required.

---

### 3.2 Planning Ministry / Urban Development Portal

| Source | URL | Coverage | Language | Access | Friction | Cadence | Notice latency | Lead time | Format | Searchability | Multi-language | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| DGT — Direção-Geral do Território (Directorate-General of Territory) | https://www.dgterritorio.gov.pt/ | National spatial planning authority. Publishes: Municipal Master Plans (PDM), Special Plans, Urban Rehabilitation Area (ARU) designations, SNIT territorial information. Key for forward-looking: ARU designations unlock rehabilitation tax benefits in specific urban areas. | PT | Free anonymous | Low | Irregular (when plans/designations are approved) | Weeks after approval decision | Plan approval: published in Diário da República; public consultation: 30–90 days before adoption. ARU designations often months in advance of tax-benefit effective date | HTML news + linked PDF instruments | Site search available; SNIT geoportal has GIS-based search | PT primarily | High |
| SNIT — Sistema Nacional de Informação Territorial (Geoportal) | https://snit-mais.dgterritorio.gov.pt/PortalSNIT/ | All Municipal Master Plans (PDM), Special Plans, and other Territorial Management Instruments (IGT) in force across continental Portugal. For each plan: written documents, graphic maps (zoning), metadata, and plan lifecycle status (draft / public consultation / approved / revision). | PT | Free anonymous | Medium (GIS portal; requires map navigation; no bulk download) | Irregular (updated when plans change status) | Varies: plan status changes gazetted in Diário da República | Public consultation: 30–90 days; plan approval to effect: typically gazetted same-day | Interactive GIS map + PDF documents per IGT | GIS-based geographic search; no text search of plan content | PT only | High |
| dados.gov.pt — DGT datasets | https://dados.gov.pt/en/organizations/direcao-geral-do-territorio/ | Machine-readable datasets from DGT available via Portugal's open data portal. Includes territorial boundary data, land use data, and spatial planning datasets in GIS formats. | PT/EN | Free anonymous | Low | Irregular (dataset updates) | Varies | N/A | CSV / GeoJSON / Shapefile | Catalogue search | EN portal interface | Medium (portal confirmed; dataset freshness and RE-specific coverage uncertain — Confidence: Medium) |

---

### 3.3 Tax and Fiscal Regime Portal

| Source | URL | Coverage | Language | Access | Friction | Cadence | Notice latency | Lead time | Format | Searchability | Multi-language | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Portal das Finanças — IMI and VPT (Valor Patrimonial Tributário) | https://www.portaldasfinancas.gov.pt/ | Annual IMI (municipal property tax) rate announcements; per-property VPT (assessed value for tax purposes) accessible with login; IMI rate range for urban property: 0.3%–0.45%; municipal councils set within band; published ~March each year. From 2025: vacant property surcharge for large-owner vacant properties also administered here. | PT | Free for published rate tables; per-property VPT requires taxpayer login | Low (rate tables); High (per-property VPT) | Annual (IMI rates); Irregular (VPT changes on transaction/assessment) | IMI rates: published annually; VPT: updated on transaction | IMI rates: announced ~October; effective from 1 January following year. Lead time: ~2–3 months | HTML tables + PDF official notices | Published rate tables browseable; no gazette-style search | PT only | High |
| AIMA — Agência para a Integração, Migrações e Asilo (Golden Visa portal) | https://aima.gov.pt/ | Current golden-visa rules and application process. PT golden-visa real estate route abolished October 2023 (Law 56/2023); remaining routes: venture capital funds (€500k), R&D (€500k), job creation (10 jobs), cultural heritage (€250k). Record 4,987 grandfathered visas processed in 2024. | PT/EN | Free anonymous | Low | Irregular (policy-driven) | Same-day gazette | Golden-visa real estate abolition: announced via Lei 56/2023 on October 7, 2023, effective same day (very short lead time for this change); future changes would similarly be gazetted | HTML + linked Diário da República references | No dedicated search | PT/EN | High |
| Portal das Finanças — IFICI / NHR 2.0 registration | https://www.portaldasfinancas.gov.pt/ | IFICI (Incentivo Fiscal à Investigação Científica e Inovação) — replacement for NHR (closed to new entrants January 2024; fully closed March 2025). 20% flat rate on qualifying income for 10 years. Application tracked via Portal das Finanças. Key for understanding PT HNW buyer attractiveness. | PT | Free (guidance); application requires login | Low | Irregular (IFICI was introduced by OE 2024/Decreto-Lei 108-G/2023) | Days after gazette | IFICI introduced December 2023 for fiscal year 2024; NHR applications accepted until March 2025 | HTML guidance + linked Diário da República legislation | No search; static guidance pages | PT primarily | High |

---

### 3.4 Transport Authorities

| Source | URL | Coverage | Language | Access | Friction | Cadence | Notice latency | Lead time | Format | Searchability | Multi-language | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Infraestruturas de Portugal (IP) — Official Site | https://www.infraestruturasdeportugal.pt/ | Rail and road infrastructure manager for Portugal. Key announcements: Lisbon–Porto high-speed rail (Porto–Oiã concession signed October 2024; EIB €875M first tranche); Lisbon Metro Red Line extension (São Sebastião–Alcântara, €330M, expected 2026); Circular Line (Estrela–Santos, €331M, tunnel complete 2025). Press releases on all major project milestones. | PT | Free anonymous | Low | Irregular (corporate press releases) | Days after signing/milestone | HSR: Porto–Oiã completion target 2030 (announced years in advance); metro extensions: 2–3 year horizon | HTML press releases + linked PDF contracts/environmental assessments | Browseable archive; no RSS confirmed | PT primary; some EN for international announcements | High |
| Metropolitano de Lisboa — Official Site | https://www.metrolisboa.pt/ | Lisbon Metro project announcements: Red Line extension to Alcântara, Circular Line (Yellow Line extension), station renovations. Both extensions have construction timelines publicly communicated. | PT | Free anonymous | Low | Irregular (project milestones) | Days after decision | Project timelines publicly stated years in advance | Press release HTML + PDF | Browseable | PT primarily | High |
| Porto Metro — Official Site | https://www.metros.pt/ | Porto Metro extensions and service changes. Relevant for Porto real estate impact analysis. | PT | Free anonymous | Low | Irregular | Days | Projects announced 12–36 months in advance | HTML + PDF | Browseable | PT | Medium (confirmed; frequency of relevant RE-impact announcements uncertain — Confidence: Medium) |

---

### 3.5 Tourism Authorities

| Source | URL | Coverage | Language | Access | Friction | Cadence | Notice latency | Lead time | Format | Searchability | Multi-language | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Turismo de Portugal — Official Portal | https://www.turismodeportugal.pt/ | STR (Alojamento Local) licensing rules, tourism zone designations, accommodation standards, cruise port policy, mega-event hosting (e.g. Lisbon hosting international events). Administers the RNAL registry. Also publishes annual tourism statistics and strategic tourism plans. | PT/EN | Free anonymous | Low | Irregular (policy-driven press releases) | Days after ministerial decision | Policy changes: typically 30–90 days lead; RNAL registry: changes under Lei 56/2023 / Construir Portugal programme | HTML + PDF | Browseable; no RSS | PT/EN | High |
| RNAL — Registo Nacional dos Alojamentos Locais | https://rnal.turismodeportugal.pt/ | Public search of all registered Alojamento Local (STR) properties in Portugal. Registration number (RNAL) is mandatory. Post-2025 reforms (Construir Portugal): new licences resuming nationally; cities retain power to impose local restrictions; licences now perpetual and transferable; condominium rules clarified. | PT | Free anonymous (search); operator registration requires login | Low | Irregular (policy changes via Diário da República + RNAL portal announcements) | Same-day gazette for policy; RNAL portal updated within days | Lei 56/2023 (October 2023): immediate effect; Construir Portugal reversals: January 2025 effective | Web search interface | Per-property RNAL number lookup; no bulk statistics | PT only | High |

---

### 3.6 Golden-Visa / Foreign-Buyer Portal

*Covered under §3.3 (AIMA portal). The AIMA is the primary PT authority for residency-by-investment.*

---

### 3.7 Paid (deferred — out of scope v1, master_plan §17)

| Source | URL | What it adds | Why deferred |
|---|---|---|---|
| Cuatrecasas / Vieira de Almeida legal alerts | Various | English-language summaries of PT legislative changes with legal analysis | Paid advisory; master_plan §17 |

---

## 4. Spain (ES)

### 4.1 National Government Gazette (BOE — Boletín Oficial del Estado)

| Source | URL | Coverage | Language | Access | Friction | Cadence | Notice latency | Lead time | Format | Searchability | Multi-language | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| BOE — Boletín Oficial del Estado | https://www.boe.es/ | All Spanish state laws, royal decrees, ministerial orders, and state-level announcements. Key RE-relevant sections: Section I (general legislative provisions — housing law, ITP/AJD tax base rules, golden-visa legislation); Section III (other governmental dispositions — ministerial orders). BOE publishes daily Monday–Saturday. Note: autonomous community regulations are NOT in BOE — they publish in their own official gazettes (DOGC for Catalonia, BOJA for Andalucía, etc.). | ES | Free anonymous | Low (well-designed, modern portal) | Daily (Monday–Saturday) | Same-day for enacted state legislation | Varies: IBI and ITP changes may be announced months before effective date; golden visa termination (April 2025) was announced months ahead; STR regulations had variable lead | Digitally-native PDFs + HTML. API functionality available for BOE data access via boe.es. | Full-text search (simple and advanced) available at boe.es. Historical archive from 1661. | ES only | High |
| BOE — RSS Feeds | https://www.boe.es/rss/ | RSS subscriptions for BOE content by thematic channel. Includes a "Vivienda y urbanismo" (Housing and Urban Planning) legislative channel — directly relevant for RE-forward-looking monitoring. Also covers public procurement (useful for tracking infrastructure contract awards at state level). | ES | Free anonymous | Low | Daily (same as BOE) | Same-day | Same as BOE | RSS feeds (XML) | Subscribe by thematic channel; no full-text in feed (links to BOE documents) | ES only | High |
| BOE — Email Alerts (Alertas BOE) | https://www.boe.es/alertas/alerta.php?tipo=PER | Keyword-based email alerts for new BOE publications. "Vivienda," "catastro," "valor de referencia," "arrendamiento," "alquiler turístico" are useful keywords. Free to subscribe. | ES | Free; registration required (email) | Low | Daily | Same-day | Same as BOE | Email digest | Keyword-matched; per-alert | ES | High |

**Notes on ES gazette ecosystem:** Spain has a multi-tier gazette system. The BOE covers state-level legislation. Each autonomous community has its own official gazette (DOGC — Catalonia; BOJA — Andalucía; BOCM — Madrid; BOIB — Balearics, etc.) for community-level STR regulations, urban plans, and local planning rules. A comprehensive forward-looking Spain strategy requires monitoring BOE PLUS the relevant CCAA gazettes for target markets (Andalucía, Catalonia, Balearics, Valencia most relevant for REHunter). This is a structural complexity not present in PT or CY.

---

### 4.2 Planning Ministry / Urban Development Portal

| Source | URL | Coverage | Language | Access | Friction | Cadence | Notice latency | Lead time | Format | Searchability | Multi-language | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Ministerio de Vivienda y Agenda Urbana (MIVAU) — Press Room | https://www.mivau.gob.es/el-ministerio/sala-de-prensa | National housing policy announcements, State Housing Plan (Plan Estatal de Vivienda 2026–2030 — €7B over 5 years approved 2025), urban rehabilitation subsidies, urban planning regulatory changes. Key for: forward-looking supply-side signals at national level; VPO (protected housing) programme changes; urban licencing guidelines. | ES | Free anonymous | Low | Irregular (ministerial press releases) | Days after cabinet decision | Plan Estatal de Vivienda 2026–2030: announced well in advance of gazette publication; individual programme calls: typically 30–90 days notice | HTML press releases + linked BOE references | Browseable by date and topic; no RSS | ES primarily | High |
| Ministerio de Vivienda y Agenda Urbana — Statistics | https://www.mivau.gob.es/vivienda | Housing statistics page: links to the valor tasado series, building permit statistics, and housing-related regulatory data managed by the ministry. Bridges between Doc 03 (macro statistics) and Doc 04 (policy announcements). | ES | Free anonymous | Low | Quarterly (valor tasado) + Irregular (new announcements) | 60–75 days (statistics); Days (policy) | Statistics: data release schedule; Policy: varies | HTML + Excel + PDF | No search | ES | High |
| Autonomous Community Gazettes (CCAA BOJAs/DOGCs/BOIBs) — key examples | BOJA: https://www.juntadeandalucia.es/boja | CCAA-level urban planning laws, STR regulations, housing price caps, urban plan approvals, development zones. Each CCAA has its own gazette. Andalucía's BOJA is critical for Marbella/Costa del Sol/Seville markets; Catalonia's DOGC for Barcelona; Balearics' BOIB for Palma/Ibiza/Mallorca. | ES (Catalan/Basque/Galician in respective CCAA) | Free anonymous | Medium (must monitor 17 separate portals for full coverage; each has different interface) | Daily | Same-day | Varies by CCAA and legislation type | PDF + HTML | BOJA: full-text search available; DOGC: full-text available; others vary | ES + regional language | High (existence confirmed); note: monitoring all 17 CCAA gazettes is high-effort — High confidence for the existence; Medium confidence in v1 automated coverage ability |

---

### 4.3 Tax and Fiscal Regime Portal

| Source | URL | Coverage | Language | Access | Friction | Cadence | Notice latency | Lead time | Format | Searchability | Multi-language | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Sede Electrónica del Catastro — Valor de Referencia | https://www1.sedecatastro.gob.es/Accesos/SECAccvr.aspx | Per-property "valor de referencia" (reference value for ITP/AJD tax floor since January 2022). Updated annually on January 1 based on prior-year market data (approximately 3-month lag). Free lookup by cadastral reference. Critical for understanding effective tax base; changes in reference values are announced via BOE/catastro press release in October–December for the following January 1 effective date. | ES | Free anonymous | Low | Annual (updated 1 January each year) | ~October–December announcement for 1 January effect | ~3 months from announcement to effective date | Web portal per-property lookup | Per-cadastral-reference search | ES | High |
| Agencia Tributaria — IBI and property tax guidance | https://sede.agenciatributaria.gob.es/ | State-level guidance on property tax matters (ITP, AJD, IRPF on rental income). IBI rates are set by municipalities — AEAT provides the legal framework; actual rates must be found at each ayuntamiento. From 2025/2026: IBI surcharge up to 150% on properties vacant >2 years for owners with 4+ properties — implemented via ayuntamiento option-in. | ES | Free anonymous | Low | Irregular (legislative changes) | Days after BOE publication | Legislation: BOE announcement well in advance; municipal IBI ordinances: October–November for following year | HTML guidance + linked BOE | Guidance browseable | ES | High |
| Spain Investment Visa — Secretaría de Estado de Migraciones | https://extranjeros.inclusion.gob.es/ | Investor visa rules. Spain's golden visa programme definitively ended April 3, 2025. Relevant now as historical reference for prior market demand; any potential reinstatement would be announced via BOE and this portal. | ES | Free anonymous | Low | Historical (programme closed April 2025) | Programme closure was announced months in advance via ministerial statements before formal BOE gazetted ending | ~6 months advance notice of closure | HTML | No search | ES | High |

---

### 4.4 Transport Authorities

| Source | URL | Coverage | Language | Access | Friction | Cadence | Notice latency | Lead time | Format | Searchability | Multi-language | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ADIF — Administrador de Infraestructuras Ferroviarias | https://www.adif.es/en | Spain's railway infrastructure manager. Key announcements: capacity offers (new HSR slots), line openings, concession awards, maintenance investment programme. In 2024: record €4.5B investment; Barcelona Sants €115M expansion (EIB signed 2025); Mediterranean Corridor €2.9B (2024–2026); Burgos–Vitoria HSR (€1.7B EIB approved Nov 2025); Y vasca HSR (€430M EIB signed July 2024). Network statement published annually. | ES/EN | Free anonymous | Low | Irregular (press releases); Annual (network statement) | Days after decision | Network statement: annual (1–12 months in advance); individual project openings: 12–36 months in advance | HTML press releases + PDF network statement | Browseable; no RSS | ES/EN (EN section available) | High |
| Puertos del Estado — Spanish Port Authority | https://www.puertos.es/es-es/ | State port authority overseeing 28 major ports including Barcelona, Valencia, Algeciras, Palma. Key for forward-looking: Barcelona cruise terminal restructuring (7→5 terminals by 2030; MSC Terminal H opened April 2025); port master plan updates; concession awards. | ES | Free anonymous | Low | Irregular (press releases) | Days | Port master plan: years in advance; individual concession: months | HTML + PDF | Browseable | ES primarily | High |

---

### 4.5 Tourism Authorities

| Source | URL | Coverage | Language | Access | Friction | Cadence | Notice latency | Lead time | Format | Searchability | Multi-language | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Turespaña — Instituto de Turismo de España | https://www.tourspain.es/en-us/ | Spain's national tourism authority. Key for forward-looking: cruise tourism policy (Barcelona port changes), tourism zone designations, mega-event hosting. Spain 2024: record ~94M international tourists. Also publishes tourism statistics but primary stats are via INE FRONTUR (Doc 03 territory). | ES/EN | Free anonymous | Low | Irregular (press releases) | Days | Policy decisions: 30–180 days; event hosting: years in advance | HTML + PDF | Browseable; no RSS | ES/EN | High |

---

### 4.6 Short-Term Rental Regulation

| Source | URL | Coverage | Language | Access | Friction | Cadence | Notice latency | Lead time | Format | Searchability | Multi-language | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| MIVAU — National STR Registration (NRUA) | https://www.mivau.gob.es/vivienda | From January 2, 2025: national mandatory registration number for all STR properties (Número de Registro Único de Arrendamiento — NRUA), replacing regional systems. All STR operators must register nationally by July 1, 2025. Platform obligations (Airbnb, Booking) to enforce from same date. Announced months before effective date. | ES | Free anonymous | Low | Irregular (Legislation-driven; announced 2024, effective Jan 2025) | Gazetted via BOE; announced several months before July 2025 deadline | ~6 months advance notice for July 2025 compliance deadline | HTML + linked BOE | Browseable | ES | High |
| Junta de Andalucía — Viviendas de Uso Turístico (VUT) | https://www.juntadeandalucia.es/turismoydeporte/ | Andalucía's tourist rental regulations — Decreto 31/2024 (effective February 22, 2024): updated requirements for VUT (renamed from VFT); community approval required from April 3, 2025 for properties in multi-unit buildings. Gazetted in BOJA. | ES | Free anonymous | Low | Irregular (BOJA gazette) | BOJA same-day; Decreto 31/2024 had ~3 weeks between gazette and effective date | Community approval rule: gazetted ~3 months before effective date | HTML + BOJA PDF | BOJA full-text searchable | ES | High |
| DOGC — Catalonia STR Regulation (Barcelona city centre ban) | https://dogc.gencat.cat/ | Catalonia's official gazette. Barcelona city centre STR new licences banned (ongoing); new Catalan housing regulations via DOGC. Key source for Barcelona market forward-looking. | CA/ES | Free anonymous | Low | Daily | Same-day | Varies; Barcelona ban was announced well in advance via city council vote before DOGC publication | PDF + HTML | Full-text search at DOGC | CA/ES | High |
| BOIB — Balearics STR Regulation | https://boib.caib.es/ | Balearic Islands' official gazette. Key STR regulations for Mallorca, Ibiza, Menorca: quota system for tourist rental licences (ETV); moratoria on new licences in tourist zones. Balearics has some of the most restrictive STR rules in Spain. | CA/ES | Free anonymous | Low | Irregular | Same-day | Varies; quota systems announced months before implementation | PDF | Metadata search | CA/ES | High |

---

### 4.7 Paid (deferred — out of scope v1, master_plan §17)

| Source | URL | What it adds | Why deferred |
|---|---|---|---|
| Garrigues / Cuatrecasas Spain regulatory alerts | Various | English-language legal summaries of Spanish housing and real estate legislation | Paid advisory; master_plan §17 |
| Idealista Data — regulatory impact analytics | https://www.idealista.com/en/data/ | Correlates regulatory changes with asking-price shifts at neighbourhood level | Paid data product; master_plan §17 |

---

## 5. Cross-Country / EU-Level Sources

### 5.1 EUR-Lex — EU Official Journal

| Source | URL | Coverage | Language | Access | Friction | Cadence | Notice latency | Lead time | Format | Searchability | Multi-language | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| EUR-Lex — EU Official Journal (OJ) | https://eur-lex.europa.eu/ | All EU regulations, directives, decisions, and notices published in the OJ — including: energy performance of buildings directive (EPBD), mortgage credit directive, short-term rental EU regulation proposals, state-aid rules affecting housing programmes. Covers all member states including GR, CY, PT, ES. Note: EU OJ carries EU-level legislation; national implementation is only in national gazettes. | All 24 official EU languages (EN, PT, EL, ES all available) | Free anonymous | Low (modern portal) | Daily (L series — legislation; C series — communications and notices) | Same-day gazette | Varies: directives set national transposition deadline (typically 18–24 months from adoption); regulations effective on stated date (often immediate or 6–12 months) | Digitally-native PDFs + HTML. CELLAR API (REST + SPARQL endpoint) for programmatic access at https://publications.europa.eu/webapi/rdf/sparql | Full-text search. Historical archive from 1952. CELLAR API supports full-text + metadata queries. Atom notification feeds ("Pillar IV") for near-real-time monitoring of new OJ documents. | All 24 EU languages | High |
| EUR-Lex — CELLAR API | https://publications.europa.eu/webapi/rdf/sparql | Programmatic access to all EUR-Lex metadata and full-text content via SPARQL 1.1 endpoint + REST API. Free, no authentication required. R package `eurlex` available for structured queries. Query timeout: 60 seconds; use LIMIT/OFFSET for pagination. | All 24 official EU languages | Free anonymous | Low (well-documented API) | Same as EUR-Lex | Same as EUR-Lex | Same as EUR-Lex | SPARQL, REST, CSV, JSON, XML | Full-text + metadata query | All 24 EU languages | High |

**Important note on EUR-Lex vs national gazettes:** EUR-Lex carries EU-level legislation — the regulation or directive itself. It does NOT carry national implementation decrees, implementing rules, or country-specific policy announcements. For example, EUR-Lex carries the Short-Term Rental Regulation (EU) 2024/1028 (which requires STR platforms to share data with EU authorities), but the national rules implementing it are in national gazettes (Diário da República, BOE, ΦΕΚ, CY Official Gazette). This division of labour must be respected — EU sources are inputs to national implementation tracking, not substitutes.

---

### 5.2 European Commission — Recovery and Resilience Facility (RRF) / DG REGIO

| Source | URL | Coverage | Language | Access | Friction | Cadence | Notice latency | Lead time | Format | Searchability | Multi-language | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| EC — Recovery and Resilience Scoreboard | https://ec.europa.eu/economy_finance/recovery-and-resilience-scoreboard/index.html | Per-country RRF implementation progress: milestones met, payments disbursed, plan amendments. All four target countries covered. Jan 2025: EU Council greenlighted amended plans for GR, CY, and ES. PT's plan: €22.2B (€16.3B grants + €5.9B loans). GR: infrastructure-heavy programme with metro (Athens Line 4 EIB-backed) and motorway components. RRF runs until December 31, 2026. | EN | Free anonymous | Low | Irregular (dashboard updates when payment decisions made) | Days after Commission decision | RRF milestone disbursements announced months before actual fund release | Interactive dashboard + country-level data downloads | Dashboard; no API documented; data downloadable | EN | High |
| EC — Reforms and Investments Portal (national RRP content) | https://reforms-investments.ec.europa.eu/ | Per-country national recovery and resilience plan content: specific reform commitments, investment targets, housing components. Housing-related investments in RRPs: GR (~metro extensions, EIB-backed); PT (~social housing, transport infrastructure); ES (~social housing, rail); CY (~public works). Forward-looking: milestones and disbursement conditions drive national policy timelines. | EN | Free anonymous | Low | Irregular | Days after updates | RRP milestones have explicit target dates | HTML + PDF RRPs | Per-country browseable | EN | High |

---

### 5.3 European Investment Bank (EIB) — Project Disclosure

| Source | URL | Coverage | Language | Access | Friction | Cadence | Notice latency | Lead time | Format | Searchability | Multi-language | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| EIB — All Projects Database | https://www.eib.org/en/projects/all/index | Searchable database of all EIB-financed projects since 1958. Filterable by country (GR, CY, PT, ES) and sector (transport, urban development, social infrastructure). Key forward-looking signal: EIB project announcements typically come 12–36 months before infrastructure completion. Confirmed active projects: Athens Metro Line 4 (€580M + additional EIB loan 2022); Portugal HSR Porto–Oiã (€875M tranche 1); ADIF Spain (€350M 2025; €430M Y vasca 2024; €1.7B Burgos-Vitoria 2025); Larnaca/Paphos airports via Hermes (€170M). | EN | Free anonymous | Low | Irregular (project announcements on loan signing) | Days after EIB board approval or loan signing | Projects announced at loan signing; construction typically 24–48 months after signing | Press releases + searchable project database | Full-text + sector/country filter search | EN | High |
| EIB — Country pages (GR, CY, PT, ES) | https://www.eib.org/en/projects/country/ (append country code: greece, cyprus, portugal, spain) | Country-specific project listings and financing totals. Greece: €730M for Athens Metro Line 4 (30-year loan announced 2022); subsequent additional financing 2023. Cyprus: airport financing via Hermes (€170M construction financing 2025). | EN | Free anonymous | Low | Irregular | Same as above | Same as above | HTML + linked project pages | Country filter | EN | High |

---

## 6. Summary

### 6.1 Top 3 highest-confidence sources per country

**Greece (GR)**
1. **ΦΕΚ — National Printing House (et.gr)** (https://search.et.gr/el/) — The only authoritative source for all enacted Greek legislation, planning decrees, and regulatory announcements. No substitute exists. Searchable full-text from 1900. Primary friction: Greek-only, PDF-centric, no RSS. For forward-looking RE work, monitor Series Β' (ministerial decisions) and Series Δ' (urban planning/expropriation decrees) with keyword focus on "βραχυχρόνια μίσθωση" (STR), "αντικειμενικές αξίες" (objective values), "χρυσή βίζα" (golden visa), and zone/OT designations.
2. **AADE — STR Registry (AMA portal)** (https://www.aade.gr/en/short-term-rental) — High confidence, EN available, current (updated through Law 5170/2025 effective October 2025). Directly tracks zone-level STR restrictions and compliance requirements. Key signal source for STR market capacity changes in Athens and other designated zones.
3. **Elliniko Metro S.A. press releases** (https://www.emetro.gr/?lang=en) — Only authoritative source for Athens Metro Line 4 construction progress and opening timeline. EN available. Line 4 opening (2027–2028 target) is a material forward-looking signal for Kolonaki, Evangelismos, Goudi, Galatsi neighbourhood values.

**Cyprus (CY)**
1. **Hermes Airports — Press Releases** (https://www.hermesairports.com/) — Highest confidence for Cyprus infrastructure forward-looking work. Airport expansion is the clearest near-term infrastructure signal for CY property markets (Larnaca, Paphos). EN, free, low friction. €170M expansion with 24–36 month construction horizon firmly announced.
2. **DLS — Sales Statistics** (https://portal.dls.moi.gov.cy/en/stats_category/enimerosi/statistika/poliseon/) — While this is primarily a Doc 03 (Macro) source, for forward-looking work the monthly district-level transaction counts provide the fastest-available leading indicator of how regulatory announcements (golden visa, STR, Hippodamus) are flowing through to actual transaction volume. High confidence, monthly cadence.
3. **Ministry of Interior — Residency by Investment** (https://www.moi.gov.cy/moi/crmd/crmd.nsf/index_en/index_en) — Authoritative, EN, current. CY golden visa rules (€300k threshold; real estate eligible; citizenship abolished) are stable as of 2025, but Parliament considering €250k reduction — this page is the first place official changes will appear. Low friction.

**Portugal (PT)**
1. **Diário da República Eletrónico** (https://diariodarepublica.pt/dr/home) — Best-designed gazette of the four countries for automated monitoring. Full-text search, modern portal, historical archive from 1820, confirmed RSS feed for Série II-L subsection. The canonical source for all PT regulatory events (Alojamento Local, IFICI, IMI, AIMA golden visa). High confidence, high functionality.
2. **Infraestruturas de Portugal** (https://www.infraestruturasdeportugal.pt/) — Authoritative for Portugal's transformational rail infrastructure programme (HSR, Lisbon Metro extensions). High confidence, current through 2025 with multiple confirmed milestone announcements. Key for Lisbon and Porto neighbourhood-level forward-looking analysis.
3. **RNAL — Registo Nacional dos Alojamentos Locais** (https://rnal.turismodeportugal.pt/) — Direct registry of all STR operators in PT. Key for understanding STR supply trajectory following Lei 56/2023 / Construir Portugal regulatory swing. High confidence, free, public search.

**Spain (ES)**
1. **BOE + BOE RSS** (https://www.boe.es/ + https://www.boe.es/rss/) — Spain's BOE is among the best-managed official gazettes in Europe. RSS feed for "Vivienda y urbanismo" channel is the single most efficient forward-looking monitoring mechanism for Spain at state level. EN alerts available. High confidence.
2. **ADIF press releases** (https://www.adif.es/en) — Authoritative for Spain's massive rail infrastructure programme (€4.5B investment in 2024 alone; Mediterranean Corridor, Y vasca, Burgos–Vitoria, Barcelona Sants). EN available. Record investment creates sustained property market impact along new HSR corridors. High confidence.
3. **Sede Electrónica del Catastro — Valor de Referencia** (https://www1.sedecatastro.gob.es/Accesos/SECAccvr.aspx) — Annual per-property tax base update, announced October–December for January 1 effective date. Directly relevant for modelling effective acquisition costs (ITP/AJD floor). High confidence, free, low friction.

---

### 6.2 Top 3 cross-country sources

1. **EUR-Lex EU Official Journal + CELLAR API** (https://eur-lex.europa.eu/ + https://publications.europa.eu/webapi/rdf/sparql) — The only source covering all four countries simultaneously at EU-legislative level. REST + SPARQL API with no authentication requirement; Atom/RSS notification feeds for near-real-time monitoring. Critical for: EPBD transposition timelines, STR data-sharing regulation (EU 2024/1028), mortgage credit directive changes, state-aid decisions on national housing programmes. High confidence.
2. **EIB — Project Database** (https://www.eib.org/en/projects/all/index) — Covers all four countries; EN; free; searchable. EIB project announcements are the earliest-available formal signal for major infrastructure investments that materially affect property values (metros, HSR, airports, ports). As demonstrated: Athens Metro (€730M+), PT HSR (€3B), ADIF ES (multiple tranches), Hermes CY (€170M) all announced via EIB press releases well before project completion. High confidence.
3. **EC Recovery and Resilience Scoreboard** (https://ec.europa.eu/economy_finance/recovery-and-resilience-scoreboard/) — All four countries with confirmed RRF programmes (GR, CY, PT, ES). RRF milestone deadlines create forward-looking policy enforcement calendar: countries must meet reform milestones to receive disbursements, creating regulatory pressure that drives real policy changes. Useful for understanding *why* countries are implementing specific housing or infrastructure reforms at particular moments. High confidence.

---

### 6.3 Gaps

| Gap | Countries affected | Severity | Nature of limitation |
|---|---|---|---|
| **Machine-readable / RSS feed for primary gazettes** | GR, CY | High | Greece's ΦΕΚ (et.gr) has no RSS or structured feed — monitoring requires periodic polling of a Greek-only web interface or PDF scraping. Cyprus's Official Gazette (Lotus Notes interface) has no digital feed whatsoever. Portugal's DRE has partial RSS (Série II-L only). Spain's BOE has comprehensive RSS by thematic channel. This creates a three-tier monitoring burden: ES (easy), PT (moderate), GR/CY (high manual effort). |
| **Consolidated permit database for Spain ayuntamientos** | ES | High | Spain's building permit applications are submitted to individual ayuntamientos (8,000+ municipalities). There is no national aggregation of individual permit applications at municipality level. INE publishes architect-visa statistics at province level (Doc 03 territory), but forward-looking analysis of specific neighbourhoods (e.g. Marbella, Palma de Mallorca) requires either checking the local council's planning website or observing the visa statistics with a 6–8 week lag. |
| **NLP-friendly full-text search for GR gazette content** | GR | High | The ΦΕΚ is searchable at et.gr, but the interface is Greek-only, PDF-centric, and returns documents rather than structured data. There is no API, no JSON response, no entity-extraction pipeline. Automated forward-looking monitoring of the GR gazette requires OCR + NLP pipeline on downloaded PDFs — significant engineering investment not justifiable until the wall is hit per master_plan §4.2. |
| **Forward-looking planning consultation aggregator** | All four | High | No country provides a single aggregated feed of all active public planning consultations. In PT, municipal plan consultations are posted on municipal websites and occasionally notified via Diário da República. In ES, CCAA-level plan consultations are in 17 separate gazette websites. In GR, YPEN posts some consultations on its website with no feed. In CY, DTPH posts consultations with no aggregation. This means monitoring for planning consultations requires country-specific, source-by-source coverage. |
| **Lead-time predictability for Greek golden visa changes** | GR | Medium | Greek golden visa rule changes in 2024 (August 31, 2024 threshold increases) were announced effectively the same day they took effect — minimal lead time for the market. Future changes may similarly come with very short notice, limiting forward-looking utility unless media/parliamentary monitoring is added as a secondary layer. |
| **English-language monitoring layer for CY Official Gazette** | CY | Medium | The CY Official Gazette is in Greek only (Greek Cypriot dialect). cylaw.org provides some EN translations for major laws, but does not provide comprehensive monitoring. No equivalent to KeepTalkingGreece.com exists specifically for Cyprus regulatory monitoring in English. |
| **Transport project completion data** | All four | Medium | While infrastructure project announcements are trackable (EIB loans, procurement awards, ministerial press releases), actual completion/opening dates often slip from initial announcements. There is no centralised database of infrastructure completion dates that can be cross-referenced against announced timelines. This creates calibration uncertainty for forward-looking real estate impact models. |
| **CCAA-level STR regulatory fragmentation in Spain** | ES | Medium | Spain's STR regulation is split across: national NRUA (January 2025); 17 CCAA regulations (each with own official gazette); municipal restrictions (city-level decisions not always in CCAA gazette). A property in Marbella sits under national NRUA + Junta de Andalucía Decreto 31/2024 + Marbella ayuntamiento local rules. No single source aggregates all three layers. |

---

### 6.4 Overlap vs divergence — prior docs' inventories

#### What overlaps with Doc 03 (Macro Researcher) and needs deeper analysis here

Doc 03's §1.5, §2.4, §3.4, §4.4 cover "regulatory / policy context" for each country. Those sections in Doc 03 characterise the *current state* of regulations (e.g. ENFIA frozen at 2022 values, PT golden visa real estate route closed, Spain golden visa ended). Doc 04's job is different: detecting *change events* and characterising their announcement mechanics.

| Doc 03 source | Doc 03 use | Doc 04 deeper dimension |
|---|---|---|
| AADE ENFIA (GR) | Current rule / objective values frozen through ~2027 | Cadence: objective value updates are ad-hoc ΦΕΚ Β' events; notice latency: same-day gazette; lead time: typically 30–90 days from gazette to effective date; monitoring requires Series Β' gazette watch |
| GR Golden Visa (Law 5100/2024) | Current thresholds stated | Announcement mechanics: Aug 31, 2024 threshold changes had minimal lead time; future changes will follow same ΦΕΚ Β'/Α' pattern; migration.gov.gr updates within days of gazette |
| PT NHR/IFICI | Current regime described | IFICI was gazetted via Decreto-Lei 108-G/2023 (December 2023); NHR phase-out had ~3-month notice; monitoring Diário da República Série I for future regime changes |
| PT Alojamento Local (Lei 56/2023) | Current restrictions noted | Lei 56/2023 effective immediately on gazette (Oct 7, 2023); Construir Portugal reversal effective January 2025; shows that Portuguese STR law can change quickly; DRE monitoring is essential |
| Spain Golden Visa (ended April 2025) | Historical reference | April 2025 closure had ~6 months advance notice from ministerial announcement to gazette; BOE RSS "Vivienda y urbanismo" channel would have captured this |
| Spain IBI / valor de referencia | Annual update noted | Valor de referencia: annual January 1 update announced Oct–Dec prior year; IBI surcharge (150% vacant >2yr): legislated via housing law but implemented via ayuntamiento opt-in — monitoring requires both BOE and municipal gazette layer |
| Cyprus golden visa / DLS | Current rules / transaction data | CY golden-visa rule changes come via Official Gazette (difficult to monitor); Parliament deliberating €250k threshold — this is a forward-looking signal to track via parliamentary debate monitoring (not covered by any free source reviewed) |

#### Sources new to Doc 04 (not in Docs 01/02/03)

| Source | Why new |
|---|---|
| ΦΕΚ Series Δ' (urban planning decrees) | Docs 01–03 reference the gazette for specific laws already enacted; Doc 04 monitors for new planning decree events as they appear |
| BOE RSS / Alertas BOE | Automated monitoring mechanism; not needed for Docs 01–03 which reference already-enacted legislation |
| YPEN press releases | Planning consultation monitoring; not a macro statistics source |
| Elliniko Metro press releases | Infrastructure forward-looking signal; not a listing or macro source |
| Infraestruturas de Portugal project announcements | Rail infrastructure forward signal; Doc 03 uses INE data for building permits but not IP press releases |
| EIB project database | Cross-country forward-looking infrastructure signal; not needed for Docs 01–03 |
| EC RRF Scoreboard | Policy reform calendar; cross-country; Doc 03 uses macro statistics outputs of RRF spending, not the forward-looking milestone calendar |
| EUR-Lex CELLAR API | EU-level regulatory event feed; not needed for property-level or macro-stats analysis |
| Hippodamus (Cyprus planning portal) | Forward-looking planning pipeline indicator; not a macro or listing source |
| ADIF press releases | Spain rail infrastructure pipeline; not a statistics source |
| CCAA gazettes (BOJA, DOGC, BOIB) | STR and planning regulation at regional level; national sources (BOE, INE) don't carry regional regulation detail |
| RNAL (PT STR registry) | Monitoring STR licence stock trajectory post-regulation changes |
| AAMA / AMA (GR STR registry) | Monitoring STR zone bans and compliance trajectory |

---

### 6.5 Country with thinnest forward-looking coverage

**Cyprus (CY)** has the thinnest forward-looking coverage of the four countries, for the following compounding reasons:

1. The Official Gazette interface (Lotus Notes, Greek-only) is the most difficult of the four to monitor programmatically
2. No equivalent to BOE RSS, DRE Série II-L RSS, or EUR-Lex SPARQL exists for CY content
3. cylaw.org is a helpful secondary layer but is third-party and not machine-readable
4. The planning department (DTPH / Hippodamus) only became fully digital as of July 2024
5. The tourism authority (Deputy Ministry of Tourism) has limited structured digital publishing
6. Parliamentary monitoring (for golden-visa threshold debates) has no free structured data source
7. English-language monitoring is limited compared to GR (which has KeepTalkingGreece.com, GNTO EN portal, etc.)

Greece (GR) is second-thinnest on the machine-readable / automation dimension (no ΦΕΚ RSS, Greek-only interface), but partially compensated by English-language secondary sources and a better-structured web presence for key agencies (AADE EN portal, migration.gov.gr EN, Elliniko Metro EN).

---

*Research date: 2026-05-07. This inventory is a first-pass snapshot. Regulatory data-source landscapes change constantly — gazette interfaces, RSS availability, and portal structures should be re-verified before any agent is built to consume them. This document does not claim to be comprehensive.*
