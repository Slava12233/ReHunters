# 00 — Research Index: Ecosystem, APIs, MCPs, Skills, City-Plan Data Sources

**Status:** Draft
**Version:** 0.1
**Last updated:** 2026-05-07
**Owner:** Slava (founder), with development team
**Scope:** Aggregates and cross-references the six research sub-documents under `development/plans/research/`. This is the entry point. Read this first; drill into a sub-document when you need detail.
**Relationship to constitution:** This index supports plan docs 13 (Data Sources GR/CY/PT/ES) and 14 (Skills Library) per master_plan §13. It does **not** replace those plan docs; it is upstream reference material gathered before authoring them.

---

## 1. What this document is

In response to the user's request — *"do full research on what APIs, MCPs, and skills we can create or connect to all over the AI and real-estate ecosystem; cover plans, city plans, city books, city architecture, future builds, all per-country, A to Z"* — six parallel research agents were dispatched on 2026-05-07. This index consolidates their output and translates it into actionable recommendations that respect the master_plan constitution (§3 constraints, §4 working method, §17 out of scope).

Six sub-documents live under `development/plans/research/`:

| # | File | Lines | Coverage |
|---|---|---|---|
| 13a | [13a-greece-urban-planning-sources.md](13a-greece-urban-planning-sources.md) | 264 | Greece: cadastre, e-Adeies, ΓΠΣ/ΖΟΕ plans, Hellinikon, Attiko Metro, RRF, archaeological zones, STR caps, RAE wind permits, climate/wildfire |
| 13b | [13b-cyprus-portugal-urban-planning-sources.md](13b-cyprus-portugal-urban-planning-sources.md) | 445 | Cyprus (DLS, Local Plans, Vasiliko, Larnaca port, City of Dreams, Tourism Strategy 2030) + Portugal (PDM/PU/PP, BUPi, SNIT SRUP WFS, new Lisbon airport, TGV, REN/RAN, PIN registry, POOC Algarve) |
| 13c | [13c-spain-urban-planning-sources.md](13c-spain-urban-planning-sources.md) | 363 | Spain: Catastro INSPIRE, SIU, per-CCAA viewers (Andalucía SITU@, RPUC Catalunya, Visor GVA + PATIVEL, IDEIB/MUIB Balears, IDECanarias, SIT CM Madrid, geoEuskadi UDALPLAN), Madrid Nuevo Norte, AVE corridors, BIC heritage, STR moratoria, DPMT |
| 13d | [13d-usa-reference-and-eu-crosscutting.md](13d-usa-reference-and-eu-crosscutting.md) | 305 | USA reference appendix (NYC ZoLa/MapPLUTO, LADBS, Chicago, SF, Miami) + pan-EU layer (INSPIRE, Copernicus Urban Atlas, Eurostat, Kohesio, TENtec, EIB, Wikidata SPARQL, OSM/Overpass) |
| 13e | [13e-city-books-architecture-narrative-sources.md](13e-city-books-architecture-narrative-sources.md) | 811 | Narrative / qualitative — city monographs (4 per priority city), Internet Archive, Europeana, RCAAP, Dialnet, COAM/COAC/TEE, developer IR pages, FT/Mansion Global, MIPIM, photo archives, video genres |
| 14 | [14-ai-ecosystem-mcps-skills-apis.md](14-ai-ecosystem-mcps-skills-apis.md) | 575 | Anthropic + community MCPs, real-estate APIs (Idealista, Spitogatos, Bazaraki coverage notes), geospatial (Overpass/Nominatim/Copernicus), macro (Eurostat/ECB/BIS), GDELT, Wikidata, document AI, build-vs-buy verdicts |

**Total:** 2,763 lines of structured research, ~290 distinct sources catalogued.

---

## 2. Headline findings

These shape every decision in plan docs 11, 12, 13, 14, 16.

### 2.1 The four-country open-data quality ranking

From cross-document evidence (13a / 13b / 13c / 13d):

```
Spain  >  Portugal  >  Greece  >  Cyprus
```

- **Spain** has world-class cadastral INSPIRE feeds (Catastro WFS/WMS/ATOM, no key), the SIU national plan index, RPUC Catalunya as the digitisation gold standard, and a deep statistical layer (INE, Banco de España, Registradores).
- **Portugal** is close behind: SNIT SRUP WFS returns *all* planning conditionantes for any coordinate in one call (highest-leverage automation point in the four-country stack); Lisbon's Geodados CML offers ArcGIS REST permit data; INE GeoHab gives sub-parish prices.
- **Greece** has good national geoportals (geodata.gov.gr, YPEN, Hellenic Cadastre INSPIRE) but only ~20% of municipalities have approved digital ΓΠΣ; **no public transaction-price register** (only Bank of Greece index) — a structural gap.
- **Cyprus** has solid DLS INSPIRE WFS/WMS and data.gov.cy, but Northern Cyprus (TRNC) has no confirmed free planning data, and IPPODAMOS individual permits are login-gated.

**Implication for plan doc 16 (build sequence):** Start agent build with Spain. Portugal second. Greece third (where agents will hit the most walls earliest, validating the build-only-what's-demanded discipline of master_plan §4.2). Cyprus last for v1.

### 2.2 The single-call planning lookup is real for ES + PT

For both Spain and Portugal, a stock Claude Code agent with `web-fetch` can call one OGC WFS endpoint with a parcel coordinate and return planning classification, building parameters, and overlapping protective zones (REN/RAN/Natura/DPMT). This is the **single highest-ROI automation in the entire data stack** — and it does not require building any MCP. It validates master_plan §4.1 (agents-first) immediately.

- Portugal: SNIT SRUP WFS (DGT) — REN, RAN, PDM zones, utility easements.
- Spain: Catastro WFS + SNCZI WMS + DPMT WMS chained. Per-CCAA WFS (RPUC, Visor GVA, IDEIB MapServer, GRAFCAN, geoEuskadi) for plan-level detail.

For Greece this is not yet possible (~20% municipal coverage); for Cyprus partial (DLS WFS exists; Local Plan polygons available as SHP via data.gov.cy).

### 2.3 STR regulation is the dominant yield killer in three of four countries

The Spanish, Greek, and Portuguese (Lisbon central) markets are all under active STR moratoria or freezes. Every investor brief must surface the current STR status for the target zone. Sources:

- **Spain:** Canarias Ley 6/2025 (5-year freeze, 10% municipal cap), Balearics PIAT Mallorca, Catalunya Barcelona ordinance, Madrid almendra central. Track via BOE/BOJA/BOC/BOIB/DOGC/DOGV.
- **Greece:** Law 5170/2025 + AADE freeze zones (Kolonaki, Koukaki, Exarchia, Kypseli expanded 2026 to Thessaloniki, Halkidiki, Paros, Chania). Track via Diavgeia + FEK.
- **Portugal:** Lisbon and Porto historic centres under "contención" zones; Mais Habitação law 56/2023.
- **Cyprus:** lighter touch but tourism saturation policies in development.

**Implication:** A daily-running stock agent monitoring boletines + Diavgeia for STR keywords is achievable on Day 1 with no infrastructure beyond web-fetch. This becomes the prototype workflow for Team 4 (Forward-Looking Intelligence).

### 2.4 Cross-cutting EU layer is the foundation, not per-country

13d confirms that for every REHunter v1 country, **pan-EU sources** answer 70% of the macro/comparative questions before any per-country source is needed:

- **Copernicus Urban Atlas** — every Functional Urban Area in GR/CY/PT/ES at 0.25 ha; free CDSE STAC/OData (registration required, no payment).
- **Eurostat HPI + building permits** — quarterly, NUTS2-comparable across all four.
- **Kohesio + EU Cohesion Open Data** — every ERDF/Cohesion/RRF-funded infrastructure project in GR/CY/PT/ES, machine-readable. Direct answer to "what's being built where with EU money".
- **TENtec** — TEN-T high-speed rail / port / airport priority projects, NUTS-comparable.
- **EEA Natura 2000** — protected zones across all four.
- **INSPIRE Geoportal** — meta-catalogue for all member-state cadastral and planning feeds.
- **Wikidata SPARQL** — structured, multilingual, free, returns timeline + funding + status for every notable urban project / landmark / infrastructure asset. Surprisingly powerful free signal.

**Implication:** Day-1 wire-up is the EU layer, not the per-country layer. This buys broad coverage with low friction. Per-country wire-up follows when an agent provably needs deeper specificity (master_plan §4.2).

### 2.5 No free unified European real-estate listings API exists

Doc 14 confirms (with verified URLs):

- **Idealista API** is partner-only (developers.idealista.com — invitation, not self-serve).
- **Spitogatos / xe.gr** (Greece): no public API.
- **Bazaraki** (Cyprus): no public API.
- **Imovirtual / Casa Sapo** (Portugal): no public API.
- **Fotocasa / Habitaclia** (Spain): no public API.

**Implication:** Plan doc 13's "data sources" must include an honest scraping section. This is not optional; it is the central infrastructure decision. Either:
- (a) Build per-portal scrapers (deferred to plan doc 11, queued only when Team 2 Market Scanner provably needs them), or
- (b) Buy Idealista API access via partnership negotiation (deferred to v1.5 or later — out of v1 scope per master_plan §17).

For v1, Team 2 (Market Scanner) likely operates with stock web-fetch on listing portals, accepting friction and rate limits, and only proves the case for scraper-MCPs by hitting walls.

### 2.6 The "future builds" question has a much better answer than expected

The user emphasised "future plans about places that will be built — this can be a big factor for our decision making." Across the six docs, the answer is layered:

- **EU money pipeline:** Kohesio + EU Cohesion Open Data tells you exactly which infrastructure project is being funded in each NUTS region — machine-readable.
- **National RRF portals:** Greece 2.0, Spain PRTR, Recuperar Portugal, Cyprus RRP — all publish their funded projects and milestones.
- **Project-level government sources:** ADIF (ES), AENA (ES), Attiko Metro (GR), DGT (PT), Lamda Development IR (Hellinikon), HRADF (GR privatisation pipeline), Ports de Balears (ES), APB Barcelona, Aena Palma DORA.
- **Tourism PIN registries:** Turismo de Portugal (PIN map, 55 projects of €25M+ each, ready-made forward-looking layer); Invest Cyprus top-12 investments; Greek HRADF Asset Development Plan.
- **Government gazettes for legal-force tracking:** Diavgeia (GR), BOE+BOJA+BOIB+BOC+BOCM+DOGC+DOGV (ES), Diário da República (PT), Cyprus Gazette.
- **Wikidata SPARQL:** every notable urban project has a Wikidata entity with structured properties for funding / timeline / status — multilingual, free, queryable.

**Implication:** Team 4 (Forward-Looking Intelligence) has more raw material to work with than initially feared. The agents-first prototype is a stock Claude Code session that polls Kohesio + Diavgeia + Diário da República + BOE for recent acts matching geography keywords, summarises in vault notes, and writes a manifest. This works today with zero infrastructure built.

---

## 3. Top-15 "agents-first" wins (Day 1, no MCPs needed)

These are the sources where a stock Claude Code agent with `WebFetch` + `WebSearch` + the Anthropic-published `pdf` skill can extract real value before the first MCP server, scraper, or Postgres table is built. They directly validate master_plan §4.1.

| # | Source | Country/scope | What an agent does today | Team(s) primarily served |
|---|---|---|---|---|
| 1 | **Kohesio + EU Cohesion Open Data** | EU-wide (GR/CY/PT/ES) | Search by NUTS code → list funded infrastructure projects with cost, dates, beneficiary | Team 4 (Forward-Looking) |
| 2 | **Eurostat HPI + Building Permits** | EU-wide | Pull quarterly HPI per country/region into vault narrative + Postgres later | Team 3 (Macro) |
| 3 | **Copernicus Urban Atlas** | EU-wide | Land-cover comparison "what's built where" for any Functional Urban Area | Team 3, Team 4 |
| 4 | **Wikidata SPARQL** | Universal | Every urban project / landmark / metro line has structured timeline + funding + status | Teams 3, 4, 7 |
| 5 | **Diavgeia.gov.gr REST API** | Greece | Daily poll for new planning / archaeological / STR-freeze acts by ministry | Team 4 |
| 6 | **Diário da República** | Portugal | Same — for PDM approvals, POOC revisions, PIN notices | Team 4 |
| 7 | **BOE + BOJA + BOIB + BOC + DOGC + DOGV** | Spain | Daily fetch for STR regulation, PGOU approvals, expropriations | Team 4, Team 6 (Risk) |
| 8 | **Catastro INSPIRE WFS** | Spain | Coordinate → parcel polygon, area, year, use, valor catastral | Team 1 (Property Analyzer) |
| 9 | **DGT SNIT SRUP WFS** | Portugal | Coordinate → all planning + protective layers in one call | Team 1 |
| 10 | **DLS INSPIRE WFS** | Cyprus | Coordinate → parcel + General Valuation reference | Team 1 |
| 11 | **Hellenic Cadastre INSPIRE WMS/WFS** | Greece | Coordinate → parcel polygon (for cadastre-covered ~70% of country) | Team 1 |
| 12 | **EFFIS Wildfire Risk + Copernicus EMS** | EU-wide | Wildfire risk + post-event damage maps for any property's bbox | Team 6 (Risk) |
| 13 | **SNCZI flood WMS (ES) + EEA Floods Directive (EU)** | EU + Spain | Pre-purchase flood-risk check at coordinate | Team 1, Team 6 |
| 14 | **Lamda Development IR + theellinikon.com.gr** | Greece (Hellinikon) | Quarterly milestone tracking; key catalyst for Athenian Riviera | Team 4 |
| 15 | **Turismo de Portugal PIN map** | Portugal | 55 PIN projects (€25M+) with spatial data — ready-made forward-looking layer | Team 4 |

**None of these require any infrastructure beyond what a Claude Code session has out of the box.** This is the demonstrated agents-first path that should drive the first month of build per plan doc 16.

---

## 4. Build queue (when stock agents hit walls)

In strict master_plan §4.2 order. Each item is built **only after** an agent demonstrably hits a wall using the stock approach above.

### 4.1 Likely first wall: portal scraping for listings

Once Team 2 (Market Scanner) is configured and asked to find listings, it will hit the portal-scraping wall immediately because none of Spitogatos / Bazaraki / Imovirtual / Idealista / Fotocasa expose public APIs. Likely first MCP build:

- **Per-portal scraper-MCP** with rate limiting, JS rendering (Playwright-MCP backend), and HTML→structured-listing extraction. One MCP per portal. Begin with whichever portal best covers the first target country (Idealista.pt for Portugal first listings, Spitogatos for Greece, Bazaraki for Cyprus).

### 4.2 Second likely wall: parcel-level building rules in non-WFS portals

For Greek municipalities (TEE SDM, domisi.cityofathens.gr) and Andalucia (SITU@), planning data lives behind JS-heavy SPAs without machine-readable WFS. Once Team 1 (Property Analyzer) is configured and asked for building rules at a Greek/Andalusian parcel, it will hit this wall.

- **TEE SDM scraper-MCP** (Greece): given coordinates, return building factor / coverage / height.
- **domisi.cityofathens.gr scraper-MCP** (Athens specifically): same for the Athens municipality.
- **SITU@ scraper-MCP** (Andalucia): given a municipality, return current PGOU PDF + amendments.

### 4.3 Third likely wall: PostGIS for geometric overlap queries

Once an agent needs to ask "is this parcel inside any Natura 2000 / archaeological zone / DPMT polygon?", iterating WFS calls per layer per query is too slow. This justifies plan doc 12 (Memory & Storage) — Postgres + PostGIS, with one-time bulk ingest of Natura 2000, REN/RAN (PT), DPMT (ES), forest maps (GR).

### 4.4 Fourth likely wall: cross-portal property entity resolution

Once multiple listing portals have been scraped, the agent will need to deduplicate the same property listed on multiple portals. This is a classic entity-resolution problem. Defer until volume justifies it.

### 4.5 Anything beyond is plan doc 11 / 12 / 13 territory

Plan doc 16 (Build Sequence) will sequence these after all 21 plan docs are written.

---

## 5. Cross-team data needs map

Mapping the catalogued sources to the operational teams (master_plan §12).

| Team | Primary sources | Sub-doc references |
|---|---|---|
| **Team 1 — Property Analyzer** | Per-parcel: Catastro WFS (ES), SNIT SRUP WFS (PT), Hellenic Cadastre INSPIRE (GR), DLS WFS (CY); flood WMS; DPMT/REN/coastal layers; archaeological zones; forest maps; building permit history portals | 13a §1, §3, §4, §5; 13b CY-1, CY-2, PT-1, PT-2, PT-8; 13c §1, §2, §6 |
| **Team 2 — Market Scanner** | Listing portals (no public APIs, scraping needed): Spitogatos, xe.gr (GR); Bazaraki (CY); Imovirtual, Casa Sapo, Idealista.pt (PT); Idealista, Fotocasa, Habitaclia (ES). Plus InsideAirbnb for STR signal. | 14 §3 |
| **Team 3 — Macro Researcher** | Eurostat HPI; ECB Data Portal; Bank of Greece + Banco de España + INE/INE.pt + CYSTAT macros; OECD; BIS; IMF; HPI by NUTS2 | 13a §9; 13b CY-5, PT-12; 13c §1.8, §9; 13d Part B §3 |
| **Team 4 — Forward-Looking Intelligence** | EU Cohesion + Kohesio; national RRFs (Greece 2.0, Spain PRTR, Recuperar Portugal); ADIF/AENA/Attiko Metro/DGT projects; Lamda IR; HRADF; gazettes (Diavgeia, BOE-family, Diário da República); Turismo PT PIN; Invest Cyprus; Wikidata SPARQL | 13a §6, §7, §8, §12; 13b CY-4, CY-9, PT-5, PT-6, PT-9; 13c §3, §5, §7; 13d Part B §5, §10 |
| **Team 5 — Property Forensics** | National land registries (CY DLS, PT IRN/BUPi, ES Registradores Nota Simple, GR Ktimatologio + legacy Ypothikofilakio); BRIS / OpenCorporates for developer corporate health | 13a §3; 13b CY-2, PT-3; 13c §1.5; 13d Part B §9 |
| **Team 6 — Risk Analyst** | EFFIS wildfire; Copernicus EMS; SNCZI floods; coastal erosion (CMEMS); STR moratoria (Diavgeia, BOE-family, BOC, BOIB); BIC/heritage; AT/IMI tax tables (PT); valor catastral + valor de referencia (ES) | 13a §14; 13c §3, §6; 13b CY-7, CY-8, PT-7, PT-10, PT-11 |
| **Team 7 — Sentiment & Catalysts** | GDELT DOC 2.0 (multilingual since 1979, no key); RSS from GTP Headlines, Keep Talking Greece, Cyprus Mail RE, Idealista News, Brainsre, Diário Imobiliário; international press (FT, Mansion Global, Bloomberg CityLab); MIPIM/Expo Real announcements | 13a §11; 13e §8, §12; 14 §6 |
| **Team 8 — Calibration** | Eurostat (cross-country sanity); Bank of Greece + Banco de España + INE residual price series; INE/Registradores transaction volumes; tax registry valuations as ground truth | 13a §9; 13c §1.5, §1.6, §1.8 |

---

## 6. Specific user-emphasized topics — pointers

The user explicitly called out: **plans, city plans, city books, city architecture, future plans about places that will be built**. Per topic:

| Topic | Where to look |
|---|---|
| **Statutory urban plans** | 13a §1 (GR ΓΠΣ/ΖΟΕ), 13b CY-1 + PT-1 (Local Plans / PDM/PU/PP), 13c §2 (per-CCAA viewers) |
| **Cadastral / parcel data** | 13a §3, 13b CY-2 + PT-3 (BUPi), 13c §1.1 (Catastro), 13d Part B §1 (INSPIRE) |
| **City "books" — monographs and architecture archives** | 13e §4 (4 representative titles per priority city), 13e §5 (universal archives — Internet Archive, Europeana, HathiTrust, JSTOR Open), 13e §6 (academic repositories — RCAAP, Dialnet, NTUA, etc.), 13e §7 (professional bodies — TEE, ETEK, Ordem dos Arquitectos, COAM, COAC) |
| **City architecture (built fabric, heritage, professional bodies)** | 13e §7, 13c §1.7 (BIC), 13a §5 (archaeological cadastre), 13b PT cultural heritage (DGPC) |
| **Future plans / new builds / pipeline** | 13a §6 + §7 (Hellinikon, Attiko Metro Line 4, Kastelli airport, Egnatia, RRF), 13b CY-4 (City of Dreams, Larnaca port, Vasiliko LNG) + PT-6 (new Lisbon airport, TGV, Porto Pink Line), 13c §3 (Madrid Nuevo Norte, AVE Murcia-Almería, Tren Litoral, Sevilla Metro 3, Valencia L10/11/12), 13d Part B §5–§7 (Kohesio + TENtec + EIB pan-EU pipeline), 13e §8 (developer IR + trade press tracking) |
| **AI ecosystem (MCPs / skills / APIs)** | 14 — entire document; especially §10 (city-plans/architecture cross-cutting), §13 (Day-1 wire-up stack), §14 (Top-10 agents-first wins) |
| **USA reference (asked but out of v1 scope)** | 13d Part A — appendix only; informs aspirations for what GR/CY/PT/ES could look like at maturity (NYC ZoLa + MapPLUTO is the benchmark; Spain Catastro is the closest analogue today) |

---

## 7. Conflicts with master_plan and constraints honored

Per master_plan §3 and §17, every research sub-document was instructed to:
- Stay within geographic scope GR/CY/PT/ES (USA included only as a reference appendix per user's explicit ask, clearly labelled as such).
- Prefer free / open / freemium-with-real-free-tier sources; flag paid with "deferred per §17" and not architect around them.
- Honor agents-first / build-only-what's-demanded; not propose scrapers or MCPs as Day-1 solutions when stock web-fetch suffices.
- Mark confidence honestly; flag thin / Low-confidence areas rather than fabricating URLs.

**Detected conflicts with master_plan:** none material. One taxonomy observation (in 13e) suggests Obsidian vault may benefit from a `Sources/` vs `Signals/` split — flagged as an open question for plan doc 12 (Memory & Storage) review rather than silently extending Philosophy 3.

**Detected conflicts among sub-documents:** none. The country-quality ranking (ES > PT > GR > CY) is consistent across 13a–13d; the no-free-listings-API finding is consistent across 13a, 13b, 13c, 14; the STR-as-yield-killer finding is consistent across 13a, 13b, 13c.

---

## 8. Open questions for Slava

Carry these to the next gate-review session per the gate-cadence memory:

1. **Approve the country-build-sequence implication** (Spain first → Portugal → Greece → Cyprus) for plan doc 16, or override?
2. **Approve Day-1 wire-up of the EU pan-EU layer** (Eurostat, Kohesio, Copernicus, Wikidata, EEA) in advance of per-country wire-up, or insist per-country first?
3. **For listings:** Is v1 acceptable with stock web-fetch + portal scraping deferred to plan doc 11, or is a scraper-MCP investment needed in month one because Team 2 (Market Scanner) is on the critical path?
4. **For STR monitoring:** Is daily polling of Diavgeia + BOE-family + Diário da República + BOC by a stock Claude Code agent acceptable as the v1 mechanism for Team 4, or do we want a dedicated alerting MCP from Day 1?
5. **For listings via Idealista partnership:** Worth pursuing the Idealista API partnership early (commercial negotiation, not technical) given Spain + Portugal coverage? Out of v1 per §17 by default, but it changes the plan-doc-11 roadmap meaningfully if pursued.
6. **For 13e narrative sources:** The proposed Obsidian vault `Sources/` vs `Signals/` split — accept now, or defer to plan doc 12?
7. **For paid land-registry due diligence:** Nota Simple (ES, €9 per parcel) and equivalent in PT, GR, CY — accept that v1.5 Team 5 (Property Forensics) needs a small per-deal paid budget here, or can it wait?

---

## 9. Caveats and known gaps in this research pass

- **Greece islands (Mykonos, Santorini, Corfu, Rhodes):** No island-specific municipal portals identified beyond national systems. A more targeted Greek-island sweep (in Greek) is open work.
- **Northern Cyprus (TRNC):** Confirmed structural data gap. If REHunter ever covers TRNC properties, manual on-the-ground research will be required.
- **Madeira and Azores (PT):** Separate planning administrations (DROT Madeira, SRAM Azores) not covered in depth.
- **Benahavís / Sotogrande (ES Costa del Sol):** Municipal-level portals not individually verified beyond Junta-level SITU@.
- **Some confidence ratings are Med/Low:** mostly for URLs that could not be verified live during the research session. These need a verification pass at wire-up time.
- **No paid sources tested:** Per master_plan §17 — Idealista Data, TINSA, JLL/Savills, AirDNA, full Registradores microdata are documented as "deferred" but not evaluated for v1.5+ sequencing.
- **The agents that returned content inline rather than writing files** (13a Greece, 13b CY+PT — moved from wrong directory, 13c Spain) were misreading a global instruction; their content was persisted verbatim by the parent agent and is fully usable.

---

## 10. Document control

| Field | Value |
|---|---|
| Document number | 00 (research-folder index, references plan docs 13 and 14) |
| Title | Research Index: Ecosystem, APIs, MCPs, Skills, City-Plan Data Sources |
| Status | Draft |
| Version | 0.1 |
| Last updated | 2026-05-07 |
| Authored by | Development team (parent Claude Code session); consolidating output from six data-source-researcher / general-purpose sub-agents dispatched 2026-05-07 |
| Pending Slava review | Yes — primary gate is incorporation into plan doc 13 and plan doc 14 |
| Next action | Plan-author writes plan doc 13 (Data Sources) using 13a–13d as primary inputs; plan doc 14 (Skills Library) using 14 + 13e as primary inputs; both passed to plan-reviewer per master_plan §4 |
| Related memory | rehunter-gate-cadence; slava-prefers-navigator-mode |
