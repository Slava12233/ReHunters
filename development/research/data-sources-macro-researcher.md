---
doc_id: research-data-sources-macro-researcher
purpose: Inventory of free/public macro data sources for the Macro Researcher team (Team 3) across GR, CY, PT, ES. Covers central bank reports, national statistics offices, demographics, employment, tourism, and regulatory/policy context.
research_date: 2026-05-07
researcher: data-source-researcher (agent)
status: Draft — first pass; landscape changes constantly, treat as a living document
scope: Greece, Cyprus, Portugal, Spain. Per master_plan §3 + §17, paid providers are explicitly out of scope in v1.
related:
  - development/research/data-sources-property-analyzer.md (Team 1 inventory, v0.1, 2026-05-06)
  - development/research/data-sources-market-scanner.md (Team 2 inventory, v0.1, 2026-05-07)
constitutional_references:
  - development/plans/master_plan.md (v0.5)
  - development/FounderDesicions/Desicion-task-5.md
  - development/FounderDesicions/Desicion-task-9.md
---

# Data sources for the Macro Researcher team — GR / CY / PT / ES

This document inventories the **free, public** macro-level data sources for Team 3 (Macro Researcher). The consumption pattern here is fundamentally different from Teams 1 and 2: the Macro Researcher maintains authoritative, citation-grade country/region/city macro theses — it does not scan individual listings. Latency, release cadence, series-coverage horizon, and multi-country comparability matter more than per-property granularity.

**Field meanings used throughout (macro-specific):**

- **Coverage** — geographic scope and thematic scope.
- **Language** — primary site language(s); EN noted when an English version exists.
- **Access** — Free anonymous / Free, login required / Free, requires registration / Paid.
- **Friction** — Low / Medium / High for a programmatic or semi-automated pull.
- **Release cadence** — Monthly / Quarterly / Annual / Ad-hoc.
- **Latency** — How stale is "current"? e.g. "~70 days after quarter end."
- **Series coverage horizon** — Start date (and end date if discontinued). Structural breaks noted.
- **Granularity** — National / NUTS-2 / NUTS-3 / Municipality / Neighbourhood.
- **Format** — JSON API / SDMX / CSV / Excel / PDF only / HTML scrape.
- **Multi-country comparability** — Eurostat-harmonised / National-only / BIS-harmonised / None.
- **Confidence** — High / Medium / Low. Low always has explicit reason stated.

---

## 1. Greece (GR)

### 1.1 Central bank housing reports

| Source | URL | Coverage | Language | Access | Friction | Cadence | Latency | Horizon | Granularity | Format | Comparability | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Bank of Greece — RPPI (Residential Property Price Index) | https://www.bankofgreece.gr/en/statistics/real-estate-market/residential-and-commercial-property-price-indices-and-other-short-term-indices | Nationwide quarterly RPPI (apartments: new ≤5 yrs, old >5 yrs) + CPPI (commercial) + prime-yield series. Geographic sub-series: Athens, Thessaloniki, other urban, rest of country. | EL/EN | Free anonymous | Low–Med (HTTP 403 on direct automated fetch of the stats page confirmed in earlier team-2 test; data files accessible once located) | Quarterly | ~60–70 days after quarter end (Q3 2025 announced Nov 2025 per search results) | Q1 2009 onwards (from credit-institution valuation reports under BoG Act 2610/2008); series back-filled with older survey data pre-2009 to some degree | National + 4 sub-regions (Athens, Thessaloniki, other cities, rest) — **not** NUTS-2 | Press releases (PDF + HTML table); underlying data also available via BoG Open Data portal (see below) | National-only; feeding into BIS/Eurostat harmonised series for cross-country | High |
| Bank of Greece — Open Data portal (real estate datasets) | https://opendata.bankofgreece.gr/ | Same RPPI/CPPI series as above plus credit/mortgage aggregates; downloadable datasets. | EL/EN | Free; automated access intermittently returns 403 (anti-bot posture noted in market-scanner test; human browser access confirmed) | Med (anti-bot) | Quarterly | Same as RPPI press releases | Same as RPPI | National + 4 sub-regions (same as above) | CSV / Excel download | National | Med (URL and existence confirmed; automated access flaky — primary data same as RPPI series, this is just a machine-readable route) |
| Bank of Greece — Annual Report (housing chapter) | https://www.bankofgreece.gr/en/publications/annual-report | Annual report typically includes a housing-market chapter with narrative analysis + longer-term data context. | EL/EN | Free anonymous | Low | Annual | ~4–5 months after year-end | From available historical archive; ~2000s onwards | National | PDF | National | High |
| Bank of Greece — Financial Stability Review | https://www.bankofgreece.gr/en/publications/financial-stability-review | Semi-annual; covers mortgage credit quality, household-debt exposure to real estate, LTVs. | EL/EN | Free anonymous | Low | Semi-annual (typically June + December) | ~2 months after period end | ~2010 onwards | National | PDF | National | High |

**Notes on BoG data:** The RPPI is the **only authoritative, free, nationally-published transaction-based index for residential property in Greece**. It is not a listing-price index — it is derived from actual bank-valuation data on collateral for mortgage lending. This means it tracks financed transactions, not cash purchases. True per-property sale prices remain non-public (see gaps section). The 4-region sub-breakdown (Athens, Thessaloniki, other cities, rest) is less granular than NUTS-2 but still the finest free geographic breakdown available for Greece. Q3 2025 data was released November 2025, confirming the series is current.

---

### 1.2 National statistics office (ELSTAT) — real estate

| Source | URL | Coverage | Language | Access | Friction | Cadence | Latency | Horizon | Granularity | Format | Comparability | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ELSTAT — Building Permits | https://www.statistics.gr/en/statistics/-/publication/DKT63/- | Nationwide building permits by region (NUTS-2), use type (residential/other), permit category (new construction, additions, repairs). | EL/EN | Free anonymous | Low | Monthly | ~6–8 weeks after reference month | 1990s onwards; continuous series | NUTS-2 (13 administrative regions) + nationwide | PDF press releases; Excel tables | Eurostat-harmonised (permits data reported to Eurostat) | High |
| ELSTAT — Labour Force Survey (employment/unemployment by region) | https://www.statistics.gr/en/statistics/-/publication/SJO01/ | Nationwide quarterly labour force survey; regional NUTS-2 breakdown for employment/unemployment rates. | EL/EN | Free anonymous | Low | Quarterly (+ monthly estimates released separately) | Quarterly: ~8–10 weeks after quarter end; monthly: ~4 weeks | 1981 onwards (quarterly from 1998); structural break pre/post-1998 | National + NUTS-2 | PDF + Excel tables | Eurostat-harmonised LFS | High |
| ELSTAT — Population estimates (demographics) | https://www.statistics.gr/en/statistics/-/publication/ (search "Population") | Annual resident population estimates; migration flows (arrivals/departures); household formation estimates. Latest: 1 Jan 2025 resident population = 10,372,335. | EL/EN | Free anonymous | Low | Annual (population estimates); Census every ~10 years | Annual: ~6 months after reference year | Population estimates: 2000 onwards; CENSOS 2021 detailed | National + NUTS-2 + NUTS-3 + Municipality | PDF + Excel | Eurostat-harmonised | High |
| ELSTAT — Income / poverty statistics (EU-SILC Greece) | https://www.statistics.gr/en/statistics/-/publication/ (search "income") | Annual income and living conditions survey; median household income, poverty risk, housing cost overburden rates by region. | EL/EN | Free anonymous | Low | Annual | ~10–12 months after reference year (income year lags survey by ~12 months) | 2004 onwards | National + some regional breakdown | PDF + Excel | Eurostat-harmonised EU-SILC | High |
| ELSTAT — Tourism statistics (accommodation establishments) | https://www.statistics.gr/en/statistics/-/publication/STO12/- | Monthly: overnight stays in registered accommodation establishments, by region and accommodation type. | EL/EN | Free anonymous | Low | Monthly | ~6–8 weeks after reference month | 2005 onwards | NUTS-2 (13 regions) | PDF + Excel | Eurostat-harmonised (Eurostat Reg_tour dataset) | High |

---

### 1.3 Demographics — supplementary sources

| Source | URL | Coverage | Language | Access | Friction | Cadence | Latency | Horizon | Granularity | Format | Comparability | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ELSTAT — Population Census 2021 | https://www.statistics.gr/en/census-pop-housing | Detailed age structure, household composition, housing conditions, nationality, migration status. | EL/EN | Free anonymous | Low | Once per ~10 years (next ~2031) | ~2–3 years after census date (detailed tables released 2022–2024) | 2021 (previous: 2011) | Municipality + NUTS-2 + NUTS-3 | PDF + Excel + GIS | Eurostat-harmonised | High |
| ELSTAT — Migration Statistics | https://www.statistics.gr/documents/20181/d8439ad7-d043-2235-f4b4-8466c3c9cd56 | Annual net migration flows (arrivals + departures) by country of origin/destination; foreign-citizen resident population. | EL/EN | Free anonymous | Low | Annual | ~6–8 months after reference year | 2000 onwards | National | PDF + Excel | Eurostat-harmonised | High |

---

### 1.4 Tourism flows

| Source | URL | Coverage | Language | Access | Friction | Cadence | Latency | Horizon | Granularity | Format | Comparability | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| INSETE (Institute of SETE) — Inbound Tourism Data Portal | https://insete.gr/statistical-data-of-incoming-tourism-in-greece/?lang=en | Non-resident arrivals + overnight stays + receipts + per-capita expenditure + length of stay. Based on Bank of Greece Border Survey. Regional breakdown also published (13 regions). | EL/EN | Free anonymous | Low | Annual (primary release); quarterly summary bulletins | Annual: ~3–4 months after year-end (2024 data released April 2025 per search results) | 2010 onwards; national series; some regional back to 2012 | National + 13 Administrative Regions (regional analysis PDF + Excel) | Excel download + PDF reports | Eurostat-compatible (BoG Border Survey data) | High |
| INSETE — Inbound Tourism per Region | https://insete.gr/bi/inbound-tourism-data-per-region/?lang=en | Regional breakdown of inbound arrivals, overnight stays, and receipts by Greece's 13 administrative regions. BI dashboards + Excel. | EL/EN | Free anonymous | Low | Annual (with reference to prior year) | ~3–4 months after year-end | 2012 onwards (regional); 2010 (national) | 13 Administrative Regions (broadly maps to NUTS-2) | Excel + interactive BI | Eurostat-compatible | High |
| ELSTAT — Tourism statistics portal | https://www.statistics.gr/en/exp-tourism | Monthly: overnight stays in registered accommodation (hotels, camping, etc.) by region and type; separate from INSETE (based on accommodation-survey methodology, not border survey). | EL/EN | Free anonymous | Low | Monthly | ~6–8 weeks after reference month | 2005 onwards | NUTS-2 (13 regions) | PDF + Excel | Eurostat-harmonised | High |
| Bank of Greece — Border Survey summary (tourism receipts/expenditure) | https://www.bankofgreece.gr/en/statistics/external-sector/tourism | Monthly tourism receipts, expenditure, arrivals, nights by country of origin. Source data for INSETE reports. | EL/EN | Free anonymous | Low–Med | Monthly | ~6–8 weeks after reference month | 2000 onwards | National (no sub-national breakdown from BoG Border Survey itself) | Excel / CSV | National | High |

---

### 1.5 Regulatory / policy context

| Source | URL | Coverage | Language | Access | Friction | Cadence | Latency | Horizon | Granularity | Format | Comparability | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| AADE — ENFIA (Unified Property Tax) guide | https://www.aade.gr/en/e9enfia | ENFIA legislation, coefficients, zone-level objective values (antikeimenikes axies). The objective values (per-zone €/m² baselines for ~13,808 zones) form the tax base. | EL/EN | Free anonymous | Low | Ad-hoc (objective values updated periodically; last major reform 2021, frozen through 2027 per 2025 legislation) | Ad-hoc | Objective values: 2007 original; major 2021 reform; next revision deferred to 2027 | Per-zone (irregular geography; not NUTS-aligned) | PDF zone tables + interactive map on myAADE portal (myaade.gov.gr) | National | High |
| myAADE portal — Objective Values map | https://www.aade.gr/en/services-information/useful-guides/user-guide-basic-tax-rights-disabled/unified-property-tax-enfia | Per-zone interactive map for locating applicable objective value. Used for ENFIA estimation. | EL (EN partial) | Free; map access requires no login for browse | Med (JS-heavy map) | Updated when zone values change (ad-hoc) | As above | 2021 reform onwards | Per-zone | Interactive map / GIS | National | Med (existence confirmed; machine-readable extraction of zone map requires scraping effort — Confidence: Medium for automated use) |
| Law 5100/2024 — Golden Visa reform + short-term rental restrictions | https://www.taxheaven.gr/news/79534/n-51002024 (Tax Heaven law archive); official Government Gazette: https://www.et.gr | Greece's March 2024 golden visa overhaul: €400k threshold (most areas), €800k (Athens, Thessaloniki, Mykonos, Santorini); STR prohibition on newly golden-visa-acquired properties; ban on new STR licences in specific Athens districts (from Jan 2025). | EL | Free anonymous | Med (Government Gazette PDFs; third-party summaries in EN via legal publishers) | Ad-hoc (legislation-driven) | As enacted | 2024 onwards | National + designated zones | PDF (Government Gazette) + EN summaries on legal/immigration portals | National | High |
| Ministry of Digital Governance / Tourism — Short-term rental (STR) registry | https://www.aade.gr/en/epixeiriseis/mydata (myDATA) | All short-term rental properties must register on the AADE myDATA platform; registry scope and compliance data. STR operators publish their registration number on listings. | EL | Free (public registration search); myDATA platform requires operator login | Med | Ad-hoc | Ongoing | 2017 onwards (registration mandatory from 2018) | National (search by property) | Web search interface (no bulk download) | National | Med (registration system confirmed as mandatory; bulk data on total STR stock is not publicly downloadable — Confidence: Medium) |

---

### 1.6 Paid (deferred — out of scope v1, master_plan §17)

| Source | URL | What it adds | Why deferred |
|---|---|---|---|
| Spitogatos Property Index (SPI) — full historical data | https://www.spitogatos.gr/ | Asking-price index series by neighbourhood/zone; quarterly/monthly breakdown; rental-yield proxies. Free summaries exist; full series requires engagement. | Structural extraction at scale requires anti-bot bypass or commercial arrangement; master_plan §17 |
| RealAdvisor Greece | https://realadvisor.com/ | Automated valuation model estimates at municipality level. | Paid AVM; master_plan §17 |
| IMF World Economic Outlook (WEO) Greece macro tables | https://www.imf.org/en/Publications/WEO | GDP growth, inflation, debt forecasts — useful context but IMF aggregates from national sources; not a primary data provider for real estate | Listed here as reminder: OECD/IMF are derivative, not primary; see §7 (cross-country) for proper use |

---

## 2. Cyprus (CY)

### 2.1 Central bank housing reports

| Source | URL | Coverage | Language | Access | Friction | Cadence | Latency | Horizon | Granularity | Format | Comparability | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Central Bank of Cyprus — Residential Property Price Indices (RPPI) | https://www.centralbank.cy/en/publications/residential-property-price-indices | Quarterly HPI from bank-valuation data (mortgage collateral), constructed in collaboration with Association of Cyprus Banks and KEDIPES. Breakdown: overall index + apartments vs houses. | EN | Free anonymous | Low | Quarterly | ~6–8 weeks after quarter end | Q1 2006 onwards (base 2010Q1=100); structural note: pre-2010 data is limited; Q4 2024 published confirmed | National (no district breakdown in the primary series — see DLS for district-level transaction data) | PDF press releases + Excel tables linked from page | National; BIS/Eurostat harmonised | High |
| Central Bank of Cyprus — Financial Stability Report | https://www.centralbank.cy/en/publications/financial-stability-report | Semi-annual; covers housing loan quality, LTVs, household-debt exposure, NPLs legacy from 2012–2013 crisis. | EN | Free anonymous | Low | Semi-annual (~June + December) | ~2 months after period end | ~2012 onwards (detailed); earlier summary | National | PDF | National | High |
| Department of Lands and Surveys (DLS) — Sales Statistics | https://portal.dls.moi.gov.cy/en/stats_category/enimerosi/statistika/poliseon/ | Monthly and annual: sale-document counts + aggregate values by district (Nicosia, Limassol, Larnaca, Paphos, Famagusta). Closest thing to transaction-level public data in CY. | EL/EN | Free anonymous | Low | Monthly | ~3–4 weeks after reference month | 2000 onwards (monthly district-level from ~2010) | 5 districts | Excel / PDF tables | National (not Eurostat harmonised at this granularity) | High |

**Notes on DLS Sales Statistics:** DLS is **the best free district-level transaction proxy in the four target countries**. Document count + aggregate value per district per month is not per-property pricing, but it is far more granular than anything Greece, Portugal, or Spain offers at equivalent frequency. Confidence in DLS figures is High — it is a government register, not a portal estimate.

---

### 2.2 National statistics office (CYSTAT) — real estate

| Source | URL | Coverage | Language | Access | Friction | Cadence | Latency | Horizon | Granularity | Format | Comparability | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| CYSTAT — House Price Index (HPI) | https://www.cystat.gov.cy/en/SubthemeStatistics?id=47 | Quarterly HPI (CYSTAT methodology, distinct from CBC RPPI — uses different data sources; the two series are complementary). Note: CYSTAT revised its HPI methodology in December 2025 to improve accuracy per search results. | EL/EN | Free anonymous | Low | Quarterly | ~8–10 weeks after quarter end | 2015 Q1 = 100 base; series from ~2006 available; structural break at 2025 methodology revision | National + some type-level breakdowns (apartments vs houses, new vs existing) | PDF + Excel | Eurostat-harmonised | High |
| CYSTAT — Building Permits | https://www.cystat.gov.cy/en/SubthemeStatistics?id=47 | Monthly building permits by district: number of permits, authorised dwelling units, floor area, value. 4,706 residential permits in 2024 (confirmed by search). | EL/EN | Free anonymous | Low | Monthly | ~6–8 weeks after reference month | 2000 onwards | 5 districts | PDF + Excel | Eurostat-harmonised | High |
| CYSTAT — Tourism Statistics | https://www.cystat.gov.cy/en/SubthemeStatistics?id=51 | Monthly: tourist arrivals + overnight stays + purpose of visit + accommodation district. District breakdown (Paphos, Ayia Napa, Larnaca, Limassol, Paralimni, Nicosia). | EL/EN | Free anonymous | Low | Monthly | ~4–6 weeks after reference month | 2000 onwards | 5 districts + town/resort breakdown | Excel (Predefined Tables) + CYSTAT-DB online database | Eurostat-harmonised | High |
| CYSTAT — Labour Force Survey | https://www.cystat.gov.cy/en/SubthemeStatistics?id=43 | Quarterly employment/unemployment rates; Q4 2025: unemployment 4%, employment 65.2%. Some district-level breakdown. | EL/EN | Free anonymous | Low | Quarterly | ~8 weeks after quarter end | 1999 onwards | National + some regional | PDF + Excel + CYSTAT-DB | Eurostat-harmonised LFS | High |
| CYSTAT — Population Statistics | https://www.cystat.gov.cy/en/SubthemeStatistics?id=30 | Annual population estimates by district and demographic characteristics; migration data. | EL/EN | Free anonymous | Low | Annual | ~6 months after reference year | 1960 Census onwards; continuous estimates from 1980s | National + 5 districts | PDF + Excel | Eurostat-harmonised | High |

---

### 2.3 Tourism flows — supplementary

| Source | URL | Coverage | Language | Access | Friction | Cadence | Latency | Horizon | Granularity | Format | Comparability | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Cyprus Tourism Organisation (CTO) — Statistics | https://www.gov.cy/en/economy-and-finance/tourism-statistics-2024/ | Annual tourism statistics report with detailed district, accommodation-type, and country-of-origin breakdown. 2024: 4,040,200 tourist arrivals (+5.1%); Paphos 31.5% of tourists. | EN | Free anonymous | Low | Annual (press releases + full report) | ~2–3 months after year-end | 2000 onwards | 5 districts + resort/town level | PDF + tables | National | High |

---

### 2.4 Regulatory / policy context

| Source | URL | Coverage | Language | Access | Friction | Cadence | Latency | Horizon | Granularity | Format | Comparability | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Cyprus Permanent Residency by Investment ("Golden Visa") — current rules | https://www.moi.gov.cy/en/minister-of-interior-2/ | Residency-by-investment programme still operational but changed: minimum investment €300k; **real estate is no longer eligible** for the residency-by-investment criteria (as of latest rules); citizenship-by-investment abolished entirely in 2020. | EN | Free anonymous | Low | Ad-hoc (policy-driven) | As enacted | Current programme rules | National | Ministry website + official gazette | National | High |
| DLS — General Valuation (official government-assessed values) | https://portal.dls.moi.gov.cy/en/geniki_ektimisi_category/enimerosi/geniki-ektimisi/genikes-plirofories/ | Per-property government-assessed value as at 1 Jan 2021 (the base valuation date). Used for transfer fees, capital-gains-tax basis, and municipal taxes (National IPT was abolished 1 Jan 2017). Accessible via DLS portal property search. | EL/EN | Free anonymous (basic search); formal certified extract via application | Low–Med | Ad-hoc (revaluations occur periodically; next full revaluation date not confirmed) | 2021 base valuation; previous: 1980 base | Per-property / parcel level | Web search interface; certified extracts by application | National | High |
| Short-term rental registry (Deputy Ministry of Tourism) | https://www.tourism.gov.cy/ | STR registration requirements in Cyprus. All STR operators must register. Rules tightened periodically. | EL/EN | Free anonymous | Low | Ad-hoc | Ongoing | 2018 onwards (registration mandatory) | National | Ministry website | National | Med (URL exists; specific STR rules page may vary — Confidence: Medium; verify current rules before citing) |

---

### 2.5 Paid (deferred — out of scope v1, master_plan §17)

| Source | URL | What it adds | Why deferred |
|---|---|---|---|
| KPMG / Big4 Cyprus Real Estate Reports | Various | Annual narrative + market-size estimates with proprietary data | Paid or gated; master_plan §17 |
| IMF Article IV Cyprus 2025 (for housing market commentary) | https://www.imf.org/en/news/articles/2025/06/02/pr-25171-cyprus-imf-concludes-2025-art-iv-consultation | Annual narrative assessment; useful for macro context | IMF is derivative (uses DLS + CBC + CYSTAT data); use as supplementary narrative, not primary data source |

---

## 3. Portugal (PT)

### 3.1 Central bank housing reports

| Source | URL | Coverage | Language | Access | Friction | Cadence | Latency | Horizon | Granularity | Format | Comparability | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Banco de Portugal — Financial Stability Report | https://www.bportugal.pt/en/publicacao/financial-stability-report-may-2025 (and November edition) | Semi-annual; housing market chapter covers: mortgage credit quality, household indebtedness, real estate exposure of banking sector, LTV distributions, systemic risk buffer on residential real estate. May 2024, November 2024, May 2025 editions confirmed live. | EN/PT | Free anonymous | Low | Semi-annual (May + November) | ~6–8 weeks after period cut-off | 2000 onwards; consistent format from ~2012 | National | PDF + accessible data tables | National (discusses Eurostat-harmonised data in context) | High |
| Banco de Portugal — Economic Bulletin | https://www.bportugal.pt/en/publicacao/economic-bulletin-october-2025 | Quarterly; macroeconomic outlook including housing market forecasts; mortgage rate trends, housing-credit growth. | EN/PT | Free anonymous | Low | Quarterly (January, April, July, October) | ~4–6 weeks after quarter end | 2000 onwards | National | PDF + data appendices | National | High |
| Banco de Portugal — Bank Appraisal Values (valor mediano de avaliação bancária) | https://www.bportugal.pt/en/ (search "avaliação bancária") | Monthly bank-appraisal median value per m² for residential properties, by NUTS-2 region. Published by INE on behalf of BdP. This is the INE/BdP joint series; see INE entry below for primary URL. | EN/PT | Free anonymous | Low | Monthly | ~5–6 weeks after reference month | 2009 onwards | NUTS-2 (7 regions) | PDF + Excel via INE | National | High |

---

### 3.2 National statistics office (INE Portugal) — real estate

| Source | URL | Coverage | Language | Access | Friction | Cadence | Latency | Horizon | Granularity | Format | Comparability | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| INE — House Price Index (Índice de Preços da Habitação / IPHab) | https://www.ine.pt/xportal/xmain?xpid=INE&xpgid=ine_indicadores&contecto=pi&indOcorrCod=0009201&selTab=tab0 | Quarterly national + NUTS-2 HPI from notarial transactions (transaction-based, not appraisal-based). Also includes median price per m² and year-on-year rates. New housing vs existing housing breakdowns. | PT/EN | Free anonymous | Low | Quarterly | ~70–90 days after quarter end (Q4 2025 data published April 2026 per search) | Q1 2009 onwards; structural alignment with Eurostat HPI methodology post-2016 | National + NUTS-2 (7 regions) + NUTS-3 (25 sub-regions) + 24 municipalities >100k inhabitants | PDF + Excel (downloadable tables from press release) | Eurostat-harmonised | High |
| INE — Bank Appraisal Values (Indicadores do Mercado Imobiliário) | https://www.ine.pt/ (search "Avaliação Bancária") | Monthly median bank appraisal value (€/m²) for residential properties by NUTS-2 region (and selected municipalities). Companion to the quarterly IPHab; higher frequency. | PT/EN | Free anonymous | Low | Monthly | ~5–6 weeks after reference month | 2009 onwards | NUTS-2 + selected municipalities | PDF + Excel | National (bank-appraisal methodology; not directly comparable to INE transaction-based HPI, but complementary) | High |
| INE — Building Permits (Licenças de Construção) | https://www.ine.pt/ (search "Licenças de Construção") | Monthly: new dwelling permits, rehabilitation permits, by NUTS-2 region. 2024: 25,470 buildings licensed (+7.2%); 34,117 new dwelling units (highest since 2008). | PT/EN | Free anonymous | Low | Monthly | ~6–8 weeks after reference month | 1995 onwards | National + NUTS-2 | PDF + Excel | Eurostat-harmonised | High |
| INE — Real Estate Transactions (Estatísticas dos Preços da Habitação) | https://www.ine.pt/ (search "Estatísticas dos Preços da Habitação") | Quarterly: number and value of dwelling transactions (sale deeds); buyers by tax residence (national vs foreign); new vs existing stock. | PT/EN | Free anonymous | Med (INE search UX) | Quarterly | ~60–90 days after quarter end | 2009 onwards | National + NUTS-2 | PDF + Excel | National | High |
| INE — Tourism Statistics (overnight stays) | https://www.ine.pt/ (search "Turismo") | Monthly: overnight stays and guests in tourist accommodation by NUTS-2 region; resident vs non-resident split. 2024: 80.3M overnight stays (record). | PT/EN | Free anonymous | Low | Monthly | ~4–6 weeks after reference month | 2000 onwards | NUTS-2 (9 NUTS II units under 2024 nomenclature revision) + selected municipalities | PDF + Excel | Eurostat-harmonised (Reg_tour) | High |
| INE — Population and demographic statistics | https://www.ine.pt/ (search "Estimativas da População Residente") | Annual resident population estimates by NUTS-2, NUTS-3, and municipality; age structure; nationality. 2024: 10.7M residents; 1.54M foreign nationals (14.36%); net migration +143,641 in 2024. | PT/EN | Free anonymous | Low | Annual | ~6 months after reference year | 1960 Census onwards; annual estimates from 1981 | NUTS-2 + NUTS-3 + Municipality | PDF + Excel | Eurostat-harmonised | High |
| INE — Labour Force Survey (Inquérito ao Emprego) | https://www.ine.pt/ (search "Inquérito ao Emprego") | Quarterly unemployment rate, employment by region, sectoral employment. Q1 2026: 6.1% national unemployment. | PT/EN | Free anonymous | Low | Quarterly | ~6–8 weeks after quarter end | 1974 onwards; consistent series post-1992; LFS harmonised post-1998 | National + NUTS-2 | PDF + Excel | Eurostat-harmonised LFS | High |

---

### 3.3 Tourism flows — supplementary

| Source | URL | Coverage | Language | Access | Friction | Cadence | Latency | Horizon | Granularity | Format | Comparability | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| TravelBI by Turismo de Portugal | https://travelbi.turismodeportugal.pt/en/tourism-in-portugal/tourism-outlook-2024/ | Official Turismo de Portugal tourism intelligence portal; synthesises INE accommodation data + airport arrivals + border survey; annual outlook reports downloadable. | EN/PT | Free anonymous | Low | Annual (outlook) + monthly flash updates | Monthly flash: ~4 weeks; Annual: ~2–3 months after year end | 2010 onwards (portal); underlying INE series further back | NUTS-2 + selected tourism regions | PDF + interactive dashboards | Eurostat-compatible | High |

---

### 3.4 Regulatory / policy context

| Source | URL | Coverage | Language | Access | Friction | Cadence | Latency | Horizon | Granularity | Format | Comparability | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Portugal Golden Visa programme — current rules | https://imin-portugal.com/blog/portugal-golden-visa-ending/ (secondary; primary: https://aima.gov.pt/) | Golden visa real-estate investment route was abolished in 2023 (no new real-estate-backed applications from 8 Oct 2023). 2024 saw record 4,987 visas granted under grandfathered pipeline (+72% YoY). New routes: funds, job creation, R&D only. | EN | Free anonymous | Low | Ad-hoc (policy-driven) | As enacted | 2012 launch; real-estate route closed Oct 2023; programme ongoing for other investment routes | National | Ministry/AIMA website + legal summaries | National | High |
| NHR 2.0 / IFICI Tax Regime | https://getgoldenvisa.com/non-habitual-resident-portugal (secondary; primary: Portal das Finanças) | Original NHR regime ended March 2025; replaced by IFICI (Tax Incentives for Scientific Research and Innovation) at 20% flat rate for qualifying workers for 10 years. Critical for understanding HNW buyer profiles in PT. | EN | Free anonymous | Low | Ad-hoc | 2024 (IFICI enacted); NHR closed to new entrants Jan 2024 | National | Portal das Finanças + legal summaries | National | High |
| Alojamento Local (short-term rental) rules — RNAL registry | https://www.turismodeportugal.pt/ + https://rnal.turismodeportugal.pt/ | STR operators must register in RNAL (Registo Nacional dos Alojamentos Locais). 2023 More Housing Law (Lei 56/2023): new AL licences banned in "interior-pressure zones" unless municipal council opts in; existing licences have new renewal/transmission rules. | PT | Free anonymous (registry search); registration login-required | Med | Ad-hoc (legislation-driven) | As enacted | 2014 (registry established); 2023 reform | National + municipal variation | Government website + portal | National | High |
| IMI (Imposto Municipal sobre Imóveis) rates | https://www.portaldasfinancas.gov.pt/ | Annual municipal property tax (IMI) rates set by each câmara municipal; published annually on Portal das Finanças. Rate ranges: 0.3%–0.45% for urban property (municipalities can vary within statutory band). | PT | Free anonymous for published rates; per-property VPT requires login | Low (published rate tables); High (per-property VPT) | Annual | Rates published ~end of March for current year | 2003 onwards (IMI reform from contribuição autárquica) | Per-municipality (308 municipalities) | PDF + Portal search | National | High |

---

### 3.5 Paid (deferred — out of scope v1, master_plan §17)

| Source | URL | What it adds | Why deferred |
|---|---|---|---|
| Confidencial Imobiliário (full data) | https://www.confidencialimobiliario.com/ | Granular asking-price and transaction-price indices at parish (freguesia) level; rental-yield series; historical depth to 1988. Free summaries exist; full series is paid subscription. | Paid; master_plan §17 |
| Predial Online certidão predial | https://www.predialonline.pt/ | Per-property live land registry status; €15/year per property — paid e-service | Paid; master_plan §17 |
| INE microdata (custom extract requests) | https://www.ine.pt/ | Transaction-level data for academic/research use; requires institutional application; may carry fee | Application + possible fee; defer to year-2 R&D |

---

## 4. Spain (ES)

### 4.1 Central bank housing reports

| Source | URL | Coverage | Language | Access | Friction | Cadence | Latency | Horizon | Granularity | Format | Comparability | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Banco de España — "Síntesis de Indicadores del Mercado Inmobiliario" (Real Estate Market Synthesis) | https://www.bde.es/webbe/es/estadisticas/compartido/datos/pdf/si_1_5.pdf | Quarterly/semi-annual PDF compiling all major Spanish real estate series: INE IPV, Ministerio tasación, Registradores IPVVR, mortgage data, construction starts, permits. A meta-aggregation, not a primary series — but the most complete free synthesis document for Spain. | ES | Free anonymous | Low | Quarterly (updates ~6–8 weeks after quarter end) | ~6–8 weeks after reference quarter | Series inside it go back to ~2000; structural indicators back to 1995 | National + some autonomous-community breakdown | PDF (no machine-readable structured format directly; must extract tables manually) | National (aggregates from Eurostat-harmonised INE + Registradores + Ministerio) | High |
| Banco de España — Financial Stability Report | https://www.bde.es/wbe/en/publicaciones/analisis-economico-investigacion/estabilidad-financiera/ | Semi-annual; real estate chapter covers: mortgage-credit growth, LTV/DSTI distributions, household balance-sheet exposure, construction-sector credit, systemic risk indicators. | EN/ES | Free anonymous | Low | Semi-annual (Spring + Autumn) | ~2 months after period cut-off | 2001 onwards | National | PDF | National | High |
| Banco de España — Annual Report (housing chapter) | https://www.bde.es/wbe/en/publicaciones/analisis-economico-investigacion/informes-anuales/ | Annual housing-market deep-dive chapter (e.g. 2023 Annual Report Chapter 4 dedicated to housing; 2024 also covers housing in a box). Very detailed narrative + data appendices. | EN/ES | Free anonymous | Low | Annual | ~4–5 months after year-end | 2000 onwards | National + some autonomous-community data | PDF | National | High |

---

### 4.2 National statistics office (INE Spain) — real estate

| Source | URL | Coverage | Language | Access | Friction | Cadence | Latency | Horizon | Granularity | Format | Comparability | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| INE ES — Índice de Precios de Vivienda (IPV) | https://www.ine.es/dyngs/INEbase/en/operacion.htm?c=Estadistica_C&cid=1254736152838&menu=ultiDatos&idp=1254735976607 | Quarterly national + autonomous community HPI from notarial transaction data; new vs second-hand split. Q4 2025: +12.89% YoY. All 17 autonomous communities + 2 cities. | ES/EN | Free anonymous | Low | Quarterly | ~60–75 days after quarter end | Q1 2007 onwards (base 2015=100); some indicators back to 2002 | National + 17 autonomous communities | PDF press releases + downloadable tables via INEbase | Eurostat-harmonised | High |
| INE ES — Estadística de Transmisiones de Derechos de la Propiedad (ETDP) | https://www.ine.es/dyngs/INEbase/en/operacion.htm?c=Estadistica_C&cid=1254736171438&menu=ultiDatos&idp=1254735976607 | Monthly: number of property transfers (sale, inheritance, donation, etc.) by province and property type; timeliest transaction-count signal for Spain. 714,237 dwelling transfers in 2025 (record). | ES/EN | Free anonymous | Low | Monthly | ~5–6 weeks after reference month | 1994 onwards | Province (52) + national | PDF + Excel (INEbase) | Eurostat-harmonised (partial) | High |
| INE ES — Building Permits (Estadística de Visados de Dirección de Obra) | https://www.ine.es/dyngs/INEbase/en/operacion.htm?c=Estadistica_C&cid=1254736153918&menu=ultiDatos&idp=1254735976607 | Monthly: architect-visas for new residential construction + rehabilitation, by province. Leading indicator of supply pipeline (permits lead completions by ~18–24 months). | ES/EN | Free anonymous | Low | Monthly | ~6–8 weeks after reference month | 1990 onwards | Province + national | PDF + Excel | Eurostat-harmonised | High |
| INE ES — Encuesta de Población Activa (EPA) | https://ine.es/dyngs/INEbase/en/operacion.htm?c=Estadistica_C&cid=1254736176918&menu=resultados&idp=1254735976595 | Quarterly labour force survey; unemployment rate by autonomous community and province. | ES/EN | Free anonymous | Low | Quarterly | ~6–8 weeks after quarter end | 1964 onwards; harmonised LFS format from 1999 | National + autonomous community + province | PDF + Excel + microdata | Eurostat-harmonised LFS | High |
| INE ES — Padrón Municipal de Habitantes (Population Census) | https://www.ine.es/dyngs/INEbase/en/operacion.htm?c=Estadistica_C&cid=1254736177095&menu=ultiDatos&idp=1254735976981 | Annual municipal register of inhabitants; population by municipality, age, nationality. Spain: 49.1M residents as at 1 Jan 2025 (50M milestone expected 2025); 14.1% foreign nationality. | ES/EN | Free anonymous | Low | Annual | ~6–8 months after reference date | 1996 onwards (continuous Padrón); 2011 + 2021 full census | National + autonomous community + province + municipality (8,000+ municipalities) | PDF + Excel + INEbase tables | Eurostat-harmonised | High |
| INE ES — FRONTUR (Tourist Movement at Borders) | https://www.ine.es/dyngs/INEbase/en/operacion.htm?c=Estadistica_C&cid=1254736176996&menu=ultiDatos&idp=1254735576863 | Monthly: international tourist arrivals by country of origin, entry point, autonomous community visited. 2024: record ~94M international tourists. | ES/EN | Free anonymous | Low | Monthly | ~5–6 weeks after reference month | 1995 onwards | National + autonomous community + entry point | PDF + Excel | Eurostat-harmonised | High |
| INE ES — Encuesta de Ocupación Hotelera (EOH) — Hotel occupancy | https://www.ine.es/dyngs/INEbase/en/operacion.htm?c=Estadistica_C&cid=1254736177063&menu=ultiDatos&idp=1254735576863 | Monthly: overnight stays in hotel establishments by autonomous community and tourist area; resident vs non-resident split. 2025: 366.7M hotel overnight stays (record). | ES/EN | Free anonymous | Low | Monthly | ~4–5 weeks after reference month | 1999 onwards | National + autonomous community + tourist-area (>100 designated tourism areas) | PDF + Excel | Eurostat-harmonised | High |

---

### 4.3 Comparable-sales / transaction indices (multiple originators)

| Source | URL | Coverage | Language | Access | Friction | Cadence | Latency | Horizon | Granularity | Format | Comparability | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Colegio de Registradores — Estadística Registral Inmobiliaria (IPVVR) | https://www.registradores.org/en/actualidad/portal-estadistico-registral/estadisticas-de-propiedad | Quarterly: repeated-sales HPI (IPVVR), average recorded price per m², transaction counts; from actual registered sales deeds. Province-level breakdown. Most rigorous transaction-derived free index for Spain. | ES/EN | Free anonymous | Low | Quarterly | ~60–75 days after quarter end | 2007 onwards (consistent); some series from 2004 | National + province (52) | PDF + Excel quarterly bulletin | National (not Eurostat-harmonised, but methodologically sound; used by ECB and BdE as reference) | High |
| Ministerio de Transportes (now Ministerio de Vivienda) — Valor tasado de la vivienda | https://www.transportes.gob.es/el-ministerio/informacion-estadistica/vivienda-y-actuaciones-urbanas/estadisticas/valor-tasado-de-la-vivienda | Quarterly: appraisal-based average €/m² for free-market + protected housing, by autonomous community and for municipalities >25k inhabitants (~200+ municipalities). | ES | Free anonymous | Low | Quarterly | ~60–75 days after quarter end | Q1 1987 onwards (very long series; structural break at EU-harmonisation ~2002) | National + autonomous community + municipalities >25k | PDF + Excel | National | High |
| datos.gob.es — Valor tasado dataset (machine-readable) | https://datos.gob.es/es/catalogo/a15002917-estadistica-del-valor-tasado-de-la-vivienda | Same series as Ministerio Transportes valor tasado; available as downloadable CSV + JSON API via Spain's national open-data portal. | ES | Free anonymous | Low | Quarterly | Same as Ministerio series | Same as Ministerio series | Same as Ministerio | CSV + JSON API | National | High |

---

### 4.4 Regulatory / policy context

| Source | URL | Coverage | Language | Access | Friction | Cadence | Latency | Horizon | Granularity | Format | Comparability | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Spain Golden Visa abolished — April 2025 | https://www.globalcitizensolutions.com/spain-golden-visa-changes/ (secondary; primary: https://extranjeros.inclusion.gob.es/) | Golden visa programme definitively ended 3 April 2025. Last applications submitted by that date. Impact on prime urban markets (Barcelona, Madrid, Malaga, Balearics, Alicante) where 90% of visas concentrated. | EN | Free anonymous | Low | N/A (historical; programme closed) | Ended April 2025 | 2013–2025 | National | Web + official gazette | National | High |
| IBI (Impuesto sobre Bienes Inmuebles) rates — per municipality | https://sede.madrid.es/ (Madrid example); rates vary per ayuntamiento ordenanza fiscal | Annual IBI urban tax rate per municipality; urban rate typically 0.4%–1.1% depending on municipality. From 2025/2026: up to 150% IBI surcharge on properties vacant >2 years for owners with 4+ properties. | ES | Free (published municipal ordinances) | Med (must locate per-municipality ordenanza fiscal; 8,000+ municipalities) | Annual | Rates published in October-December for following year | Varies per municipality; IBI exists since 1988 tax reform | Municipality | Municipal official gazette + council websites | National (uniform IBI framework; rates set locally) | High |
| Tourist rental regulations — Decreto-ley / CCAA legislation | https://www.mivau.gob.es/ (Ministerio de Vivienda y Agenda Urbana) | Spain's central Ley de Arrendamientos Urbanos sets framework; each autonomous community regulates tourist rentals (viviendas de uso turístico) separately. 2025: new central rules require municipality/community registration. Key CCAA: Catalonia (ban in Barcelona city centre new licences), Balearics, Canaries (quota systems), Andalucía (open). | ES | Free anonymous | Med (requires checking per-CCAA legislation; patchwork of 17 autonomous community rules) | Ad-hoc (legislation-driven) | Ongoing | 2010s onwards per CCAA | Autonomous community + municipality | Ministry website + CCAA BOE/DOGC/BOJA etc. | National framework; CCAA execution | High |
| Sede Electrónica del Catastro — Valor de Referencia | https://www1.sedecatastro.gob.es/Accesos/SECAccvr.aspx | Per-property "valor de referencia" (since Jan 2022): the tax-floor for ITP/AJD transfer tax. Publicly accessible by cadastral reference. Critical for understanding effective tax base on property transfers. | ES | Free anonymous | Low | Annual (updated annually each 1 January by Catastro) | ~3 months lag (values are based on prior year market data) | 2022 onwards | Per-property | Web interface; machine-extractable with cadastral reference | National | High |

---

### 4.5 Paid (deferred — out of scope v1, master_plan §17)

| Source | URL | What it adds | Why deferred |
|---|---|---|---|
| Idealista Data (commercial) | https://www.idealista.com/en/data/ | Full asking-price series by postcode, neighbourhood; historical depth; rental yields | Paid commercial product; master_plan §17 |
| CBRE / JLL / Savills Spain reports | Various | Investment-grade prime yield series; commercial RE | Paid or gated; master_plan §17 |
| Atlas de Vivienda (pending govt platform) | TBD | Spain's announced national property price database (proposed ~2025); not live as of research date | Not yet operational; revisit when live |

---

## 5. Cross-country / EU-level sources

These sources cover all four target countries (GR, CY, PT, ES) and enable harmonised multi-country comparison. Per the task brief anti-patterns: OECD and IMF should be used as **comparison and narrative tools, not as primary data feeds** — they aggregate from the national sources above.

### 5.1 Eurostat — housing statistics

| Source | URL | Coverage | Language | Access | Friction | Cadence | Latency | Horizon | Granularity | Format | Comparability | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Eurostat — House Price Index quarterly (prc_hpi_q / teicp270) | https://ec.europa.eu/eurostat/databrowser/view/teicp270/default/table?lang=en | All four countries (GR, CY, PT, ES) + EU/euro-area aggregates; quarterly national HPI (2015=100). NUTS-2 sub-national data available via prc_hpi_q dataset but with significant reporting lags and gaps per country. | EN | Free anonymous; SDMX API available | Low | Quarterly | ~90–110 days after quarter end (countries submit 60 days after quarter; Eurostat processes/publishes ~30 days later) | GR: Q1 2005; CY: Q1 2005; PT: Q1 2008; ES: Q4 2005 (all per ECB data portal confirmation) | National (primary); NUTS-2 available for some countries but with gaps | CSV + Excel + SDMX | Eurostat-harmonised (comparability is the point) | High |
| Eurostat — House Price and Sales Index (prc_hpi_inx) | https://ec.europa.eu/eurostat/cache/metadata/en/prc_hpi_inx_esmshpi_mt.htm | HPI + house sales volume data (transaction counts); all EU countries; annual + quarterly breakdown | EN | Free anonymous; SDMX API | Low | Quarterly (index) / Annual (sales) | ~90–110 days for quarterly; ~5–6 months for annual | HPI: see above; sales: 2014 onwards for most | National + NUTS-2 (where available) | SDMX + CSV | Eurostat-harmonised | High |
| Eurostat — Housing Cost Overburden Rate (tespm140) | https://ec.europa.eu/eurostat/databrowser/view/tespm140/default/table?lang=en | Annual: % of population spending >40% of disposable income on housing. GR: 28.9% (2024 — highest in EU); CY: 2.4% (lowest in EU); PT and ES mid-range. From EU-SILC. | EN | Free anonymous; SDMX API | Low | Annual | ~12–18 months after reference year (income year lags survey year) | 2004 onwards | National | CSV + Excel | Eurostat-harmonised (EU-SILC basis) | High |
| Eurostat — "Housing in Europe" interactive publication | https://ec.europa.eu/eurostat/web/interactive-publications/housing-2025 | Annual compilation of all Eurostat housing indicators: price indices, cost burden, vacancy rates, overcrowding, quality, energy, urban-rural. Browser-based interactive; data underlying it accessible via datasets above. | EN | Free anonymous | Low | Annual (editions: 2023, 2024, 2025 confirmed) | ~6–8 months after reference year | Coverage varies by indicator; most from 2010 onwards | National (EU-27) | Interactive (browser) + underlying dataset downloads | Eurostat-harmonised | High |
| Eurostat — Tourism statistics — nights in accommodation (tour_occ_ninat) | https://ec.europa.eu/eurostat/databrowser/view/tour_occ_ninat/default/table?lang=en | Monthly: overnight stays in tourist accommodation by country + NUTS-2 region; all EU countries including all four targets. Seasonality patterns directly usable for STR yield estimation. | EN | Free anonymous; SDMX | Low | Monthly | ~2–3 months after reference month (national data reported to Eurostat; processing adds ~1 month) | 2012 onwards (NUTS-2); some series from 2000 | National + NUTS-2 | CSV + SDMX | Eurostat-harmonised | High |

---

### 5.2 ECB Statistical Data Warehouse

| Source | URL | Coverage | Language | Access | Friction | Cadence | Latency | Horizon | Granularity | Format | Comparability | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ECB Data Portal — Residential Property Prices (RESR) | https://data.ecb.europa.eu/data/data-categories/prices-macroeconomic-and-sectoral-statistics/other-prices-and-costs/property-prices/residential-property-prices | Quarterly HPI for all four countries (GR: 7 series, CY: 6, PT: 6, ES: 128 series). Confirmed data: GR Q4 2025 = 180.99 (2015=100); CY Q4 2025 = 152.91; PT Q4 2025 = 280.21; ES Q4 2025 = 187.45. Sources: national series harmonised via Eurostat. | EN | Free anonymous; JSON/CSV API | Low | Quarterly (some annual) | ~90 days after quarter end | GR: 2005; CY: 2005; PT: 2008; ES: 2005 (all confirmed) | National | CSV + JSON API (ECB Data Portal) | BIS/Eurostat-harmonised | High |
| ECB Data Portal — Housing Transactions and Supply Side | https://data.ecb.europa.eu/data/data-categories/supervisory-and-prudential-statistics/macroprudential-database/residential-real-estate-variables/housing-transactions-and-supply-side | Transaction counts + supply-side indicators (building permits, completions) for all four countries. Part of the macroprudential database. | EN | Free anonymous; API | Low | Quarterly | ~90 days | 2000s for most series | National | CSV + JSON | Eurostat/national-harmonised | High |
| ECB Data Portal — Structural Housing Indicators (RESH) | https://data.ecb.europa.eu/data/data-categories/prices-macroeconomic-and-sectoral-statistics/gdp-output-and-demand/structural-indicators/structural-housing-indicators | Annual structural indicators: homeownership rates, rental-market size, mortgage-market depth, construction investment. CY: 7 series, GR: 12, PT: 10, ES: 11 (confirmed). | EN | Free anonymous; API | Low | Annual | ~6 months after reference year | Various; most from 2005 | National | CSV + JSON | BIS/ECB-harmonised | High |

---

### 5.3 BIS Residential Property Price Statistics

| Source | URL | Coverage | Language | Access | Friction | Cadence | Latency | Horizon | Granularity | Format | Comparability | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| BIS — Residential Property Price Statistics | https://www.bis.org/statistics/pp_residential.htm | Quarterly nominal and real (CPI-deflated) HPI for all four countries; long historical series. Q4 2024 data published May 2025 confirmed. BIS harmonises national series from central banks — GR from BoG, CY from CBC, PT from INE/BdP, ES from INE. | EN | Free anonymous; CSV bulk download | Low | Quarterly | ~3–4 months after quarter end | GR: 2000s; CY: 2000s; PT: 2000s; ES: 1970s (long nominal; real from ~1990s) | National | CSV (bulk download) | BIS-harmonised (gold standard for long-run cross-country comparison) | High |

---

### 5.4 OECD and IMF (supplementary / comparative — not primary feeds)

**Anti-pattern warning:** The task brief explicitly flags OECD and IMF as aggregators-not-originators. Use these for narrative context, affordability ratios, and long-run cross-country comparisons **only**. Do not use them as the primary data source for any individual country — they lag national sources by additional processing time and lose detail in harmonisation.

| Source | URL | Coverage | Language | Access | Friction | Cadence | Latency | Horizon | Granularity | Format | Comparability | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| OECD — Affordable Housing Database (AHD) | https://www.oecd.org/en/data/datasets/affordable-housing-database.html | Annual housing affordability ratios (price-to-income, price-to-rent), supply elasticity, construction investment, social housing share. All four target countries covered. | EN | Free anonymous | Low | Annual | ~8–12 months after reference year (aggregation lag on top of national lags) | ~2000 onwards for most indicators | National | CSV + Excel | OECD-harmonised (less granular than Eurostat, but good for cross-OECD benchmarking) | High |
| IMF — Article IV Consultation Reports (housing sections) | GR (2025): https://www.imf.org/en/news/articles/2025/04/04/pr2589-greece-imf-executive-board-concludes-2025-article-iv-consultation — CY (2025): https://www.imf.org/en/news/articles/2025/06/02/pr-25171-cyprus-imf-concludes-2025-art-iv-consultation — PT (2024): https://www.imf.org/en/News/Articles/2024/09/30/pr-24353-portugal-imf-executive-board-concludes-2024-article-iv-consultation — ES (2025): https://www.imf.org/en/news/articles/2025/04/10/mcs-041025-spain-staff-concluding-statement-of-the-2025-article-iv-mission | Annual; per-country staff assessment with housing market commentary. The most relevant housing-market paragraphs are typically buried in the financial-stability section. | EN | Free anonymous (press releases free; full staff reports require IMF eLibrary — some free, some login) | Low (press releases); Med (full reports via eLibrary) | Annual | ~6–12 months after calendar year-end | Published annually; housing commentary varies in depth per country per year | National | PDF | IMF-internal methodology; uses national + Eurostat data | High (as narrative tool); explicitly not a primary data source per task brief anti-patterns |

---

## 6. Summary

### 6.1 Top 3 highest-confidence sources per country

These are the macro sources the Macro Researcher should load **first** for each country. Selected on: (1) free + public + verified current, (2) highest cadence with lowest latency, (3) covers the most critical macro dimension (price index + transactions + demographics).

**Greece**
1. **Bank of Greece — RPPI** (https://www.bankofgreece.gr/en/statistics/real-estate-market/) — only authoritative, nationally-published, transaction-derived residential property price index for Greece; quarterly; 4 sub-regions; series from 2009; English available. Unavoidable starting point for any GR market thesis.
2. **ELSTAT — Building Permits** (https://www.statistics.gr/en/statistics/-/publication/DKT63/-) — monthly; NUTS-2 breakdown; leading supply indicator; Eurostat-harmonised; the single best free forward-looking signal on GR housing supply.
3. **INSETE — Inbound Tourism Data Portal** (https://insete.gr/statistical-data-of-incoming-tourism-in-greece/?lang=en) — annual; 13-region breakdown; Excel download; sole comprehensive source for regional tourism flows (arrivals + nights + receipts) critical for coastal/island STR yield contexts.

**Cyprus**
1. **DLS — Sales Statistics** (https://portal.dls.moi.gov.cy/en/stats_category/enimerosi/statistika/poliseon/) — monthly; 5 districts; document counts + aggregate values; **best free district-level transaction proxy of all four countries**; low latency (~3–4 weeks).
2. **Central Bank of Cyprus — RPPI** (https://www.centralbank.cy/en/publications/residential-property-price-indices) — quarterly; national HPI from bank valuations; series from 2006; English; the authoritative price index for CY.
3. **CYSTAT — Tourism Statistics** (https://www.cystat.gov.cy/en/SubthemeStatistics?id=51) — monthly; 5-district breakdown (Paphos 31.5% of tourists); essential for resort-area STR yield context (Paphos, Limassol, Larnaca all covered); Excel download.

**Portugal**
1. **INE — House Price Index (IPHab)** (https://www.ine.pt/) — quarterly; NUTS-2 + NUTS-3 + 24 large municipalities; transaction-based; Eurostat-harmonised; series from 2009; available in English. Best-granularity free price index of the four countries.
2. **INE — Bank Appraisal Values** (https://www.ine.pt/) — monthly; NUTS-2 + selected municipalities; complementary to the quarterly IPHab for higher-frequency monitoring; series from 2009.
3. **Banco de Portugal — Financial Stability Report** (https://www.bportugal.pt/en/publicacao/financial-stability-report-may-2025) — semi-annual; housing-sector credit exposure, LTVs, household debt; authoritative narrative on systemic risk context essential for HNW buyer briefings.

**Spain**
1. **Colegio de Registradores — IPVVR** (https://www.registradores.org/en/actualidad/portal-estadistico-registral/estadisticas-de-propiedad) — quarterly; province-level (52 provinces); transaction-derived (from actual registered sales deeds — most rigorous free source); series from 2007; English summary available.
2. **INE ES — IPV** (https://www.ine.es/dyngs/INEbase/en/operacion.htm?c=Estadistica_C&cid=1254736152838) — quarterly; all 17 autonomous communities; notarial-transaction basis; Eurostat-harmonised; English press releases. Best for autonomous-community comparison.
3. **Ministerio de Transportes — Valor tasado / datos.gob.es API** (https://datos.gob.es/es/catalogo/a15002917-estadistica-del-valor-tasado-de-la-vivienda) — quarterly; autonomous community + municipalities >25k (200+ localities); longest free time series in Spain (from 1987); machine-readable via datos.gob.es JSON API; unique in offering sub-CCAA granularity.

---

### 6.2 Top 3 cross-country sources

These cover all four countries with harmonised methodology, enabling meaningful cross-country comparison.

1. **BIS — Residential Property Price Statistics** (https://www.bis.org/statistics/pp_residential.htm) — Quarterly nominal + real HPI for all four countries; longest available series (ES back to 1970s); gold standard for long-run cross-country comparison; bulk CSV download; BIS-harmonised from national sources.
2. **Eurostat — House Price Index (teicp270 / prc_hpi_q)** (https://ec.europa.eu/eurostat/databrowser/view/teicp270/default/table?lang=en) — Quarterly; all four countries; NUTS-2 breakdown where countries report (GR and ES have better sub-national coverage than CY and PT at Eurostat level); SDMX API; Eurostat-harmonised; best for EU-benchmarked cross-country comparison.
3. **ECB Data Portal — RESR series** (https://data.ecb.europa.eu/data/data-categories/prices-macroeconomic-and-sectoral-statistics/other-prices-and-costs/property-prices/residential-property-prices) — Quarterly; all four countries confirmed current through Q4 2025; JSON API; BIS/Eurostat harmonised; easiest programmatic access of the three (REST API, well-documented).

---

### 6.3 Gaps and limitations

These are categories where free macro coverage is thin — likely walls the Macro Researcher will hit.

| Gap | Countries affected | Severity | Nature of limitation |
|---|---|---|---|
| **Neighbourhood-level price data** | All four | High | No national statistics office publishes neighbourhood/postcode-level price indices for free. The finest granularity available free: INE PT reaches NUTS-3 + 24 large municipalities (best); Ministerio ES reaches municipalities >25k (~200); BoG GR stops at 4 sub-regions; CYSTAT CY stops at 5 districts. Neighbourhood-level data (Airbnb yield, street-by-street prices) is only available via paid providers (Confidencial Imobiliário PT, Idealista Data ES) or by scraping listing portals at scale. This is a hard gap for the Macro Researcher's neighbourhood-thesis work. |
| **Greece cadastre fragmentation / data quality** | GR | High | Greek cadastre rollout is still incomplete; mixed digital + paper system. ELSTAT's RPPI aggregates from bank valuations, which biases towards financed transactions. Cash purchases (common for HNW international buyers) are not captured. The index understates price growth in cash-heavy segments. Confidence ceiling for GR property-market theses is medium, not high. |
| **Per-property transaction prices** | All four | High | No country publishes individual sale prices in a browseable database. Even the best sources (DLS CY, Registradores ES) provide only aggregate indices and counts. Per-property price discovery requires either listing-price inference (Teams 1/2 territory) or paid notarial/registry extract services. |
| **Real-time / high-frequency macro signal** | All four | High | All official sources are quarterly at best (RPPI, HPI, LFS). Monthly series exist for permits, tourism, and bank appraisals (PT) but with 5–8 week latency. No free real-time macro signal exists for residential real estate in any target country. |
| **Rental yield data (free)** | All four | High | No national statistics office in any of the four countries publishes residential rental-yield series for free. BoG publishes prime-yield estimates for commercial real estate (not residential). Rental yields must be estimated from: (a) asking rents on listing portals (Teams 1/2) + price indices (Team 3 inputs), or (b) paid sources (Confidencial Imobiliário, Idealista Data). |
| **Per-municipality permit data in Spain** | ES | Med | INE ES and Ministerio Transportes publish permits at province level (52 provinces); they do not disaggregate to municipality level publicly. Local ayuntamiento data is scattered across 8,000+ individual council portals with no national aggregation. This means supply-pipeline analysis for, e.g., Marbella or Palma separately from their province is not possible from free national sources. |
| **Greek tourism at sub-regional granularity (monthly)** | GR | Med | ELSTAT Tourism publications reach NUTS-2 (13 regions) monthly. INSETE provides 13-region breakdown annually. There is no free monthly sub-regional data for specific islands (Mykonos, Santorini, Corfu) separately — they are subsumed into South Aegean, Ionian Islands regions. For island-specific STR yield analysis, either aggregate regional data must be used, or INSETE's annual island-level breakdowns (available in their regional PDF reports) must be supplemented with listing-portal signals. |
| **Cyprus sub-district granularity** | CY | Med | DLS and CYSTAT publish at the 5-district level. There is no free official data for sub-district analysis (e.g., Limassol Marina vs Limassol city centre; Paphos Kato vs Paphos Polis). Town/resort-level tourism data exists in CTO reports but is not structured in machine-readable form. |
| **Historical rental-price series for all four countries** | All four | Med | There is no free, consistent, historical time-series of residential rents anywhere in the four countries that goes back more than a few years. Eurostat's housing cost data uses expenditure shares, not rent-level series. The gap is significant for yield-trend analysis. |
| **Employment income at municipality level (Greece, Cyprus)** | GR, CY | Med | ELSTAT LFS publishes at NUTS-2; CYSTAT LFS publishes at national + some district level. Municipality-level income data (to understand local ability-to-pay) is available only via census (2021) — updated once per decade. Income data is less granular than needed for neighbourhood-level affordability analysis. |

---

### 6.4 Overlap vs divergence — comparison with docs 01/02 source inventories

**Sources that appear in doc 01 (Property Analyzer) and doc 02 (Market Scanner) and are now analysed in depth here:**

| Source | Docs 01/02 use | Doc 03 (this document) deeper analysis |
|---|---|---|
| Bank of Greece RPPI | Listed as macro context source (snap-check) | Full characterisation: 2009 horizon, 4-region sub-breakdown, quarterly cadence, 60–70 day latency, bank-valuation methodology note (biased toward financed transactions), English available |
| INE Portugal HPI | Listed as authoritative free macro source | Full characterisation: NUTS-3 granularity (deeper than doc 01 noted), monthly bank appraisal companion series, series from 2009, Eurostat-harmonised, 70–90 day latency |
| INE Spain IPV | Listed as one of three primary comparables sources | Confirmed quarterly cadence; autonomous-community breakdown (not province-level); Eurostat-harmonised; 60–75 day latency; base year 2015 |
| Colegio de Registradores IPVVR | Listed as most rigorous free transaction-derived HPI for ES | Confirmed province-level (52 provinces — more granular than autonomous community for ES); from registered sale deeds (not appraisals); 2007 horizon |
| Central Bank of Cyprus RPPI | Listed as free quarterly HPI for CY | Full characterisation: 2006 horizon, national-only (no district), bank-valuation methodology, structural note on pre-2010 data quality |
| Eurostat HPI (teicp270) | Listed in Team 2 cross-country table | Confirmed SDMX API access; NUTS-2 available for some countries; 90–110 day latency note; series start dates confirmed per country via ECB portal |
| ECB Data Portal RESR | Listed in Team 2 EU-level table | Confirmed with current values (Q4 2025 data live); 128 ES series vs 6–7 series for other countries; JSON API confirmed |

**Sources new to doc 03 (not in docs 01/02):**

| Source | Reason new to Team 3 |
|---|---|
| ELSTAT Labour Force Survey | Team 3 needs regional employment rates for demand-side analysis; Teams 1/2 do not use LFS |
| ELSTAT Population / Census / Migration | Demographic drivers of rental demand; not per-listing territory |
| INSETE tourism portal (regional data) | Teams 1/2 use tourism only for snap-check; Team 3 needs full regional breakdown for STR yield thesis |
| Bank of Greece Border Survey (tourism receipts) | Primary source data for INSETE; Teams 1/2 don't cite this directly |
| CYSTAT Labour Force Survey, Population Statistics | Same rationale as ELSTAT equivalents for CY |
| CTO (Cyprus Tourism Organisation) annual report | Annual detail beyond what Teams 1/2 need for snap-checks |
| Banco de Portugal Financial Stability Report (both editions) | Systemic risk context; mortgage-credit conditions; Teams 1/2 cite macro context only occasionally |
| Banco de España Síntesis de Indicadores / Annual Report housing chapter | Full synthesis document; detail on supply pipeline and credit conditions; Teams 1/2 cite headline series only |
| BIS Residential Property Price Statistics | Long-run cross-country comparison; Teams 1/2 do not need 1970s historical series |
| Eurostat EU-SILC housing cost overburden (tespm140) | Affordability macro indicator; not per-listing territory |
| Eurostat Tourism overnight stays by NUTS-2 (tour_occ_ninat) | Regional seasonality for STR yield context; Team 3's mandate |
| OECD Affordable Housing Database | Cross-country affordability ratios; Team 3 narrative context |
| IMF Article IV reports | Annual housing commentary for all four countries; macro thesis citation-grade provenance |
| TravelBI (Turismo de Portugal) | PT-specific tourism intelligence synthesising INE data |
| INE ES Encuesta Ocupación Hotelera + FRONTUR | ES hotel occupancy + arrivals by autonomous community monthly; Team 3's STR yield context |
| INE ES ETDP (property transfers monthly) | Monthly transaction-count leading indicator; Teams 1/2 don't need this frequency |
| INE PT Building Permits, Employment, Population | Full demographic + supply pipeline for PT macro thesis |
| INE ES EPA (employment quarterly CCAA) | Regional employment for ES demand-side analysis |
| INE ES Padrón Municipal | Municipality-level population with age/nationality breakdown for ES |
| datos.gob.es JSON API for valor tasado | Machine-readable route for ES appraisal data; Teams 1/2 don't need programmatic access |
| Regulatory context sources (Law 5100/2024 GR, NHR 2.0 PT, IBI surcharge ES, CCAA tourist rental rules ES) | Regulatory environment affects investment thesis directly; Teams 1/2 cite these only when property-specific |

**Sources in docs 01/02 not relevant to Team 3:**
- Listing portals (Spitogatos, XE.gr, Idealista, BuySell, etc.) — per-listing territory; Team 3 does not scan individual listings
- Per-property cadastral lookups (Ktimatologio, DLS property search, Sede Catastro) — property-forensics territory
- Per-property planning permit portals — Team 5 (Property Forensics) territory
- Floor plan / orthophoto sources — irrelevant at macro level
- Off-market auction portals (iAuction, BOE subastas, e-Leilões) — Team 2 scanning territory

---

## 7. Country with thinnest macro coverage

**Greece is the country with the thinnest free macro coverage at the granularity level Team 3 needs.**

Reasons:
1. **RPPI stops at 4 sub-regions** (Athens, Thessaloniki, other urban, rest) — no province or NUTS-3 breakdown from any free official source.
2. **Tourism data is annual at 13-region level** (INSETE) or monthly at 13-region level (ELSTAT) — no island-level monthly data for key markets like Mykonos, Santorini, Corfu, Rhodes.
3. **No free rental-price series** (unlike Portugal where Confidencial Imobiliário at least has a partial free tier, Greece has nothing comparable).
4. **Income/employment data stops at NUTS-2** from ELSTAT LFS — municipality-level income only via the 2021 Census.
5. **Cadastre fragmentation** means even supply-side signals are noisier than in Spain (Catastro) or Cyprus (DLS).

Cyprus has the best free coverage relative to its market size (DLS district-level monthly transactions + CTO district-level tourism + CYSTAT district-level permits = a complete district-level macro picture). Spain has the broadest coverage in absolute terms (province-level for permits + transactions + appraisal values; CCAA for HPI) but the most fragmented regulatory landscape. Portugal is well-served by INE (NUTS-3 HPI, monthly bank appraisals, monthly permits, monthly tourism overnight stays) — the weakest PT link is that neighborhood-level data requires paid sources.

---

## 8. Research date and disclaimer

**Research date: 2026-05-07**

This is not a complete inventory. The public-data landscape changes constantly — statistical offices revise methodology, government portals migrate URLs, legislation changes. Specific notes:

- CYSTAT revised its HPI methodology in December 2025; the 2025 series has a structural break relative to the 2006–2024 series. Flag this in any CY price-trend analysis.
- Spain's IPV is rebasing to 2025=100 from Q1 2026 onwards (per INE press releases); series comparability across the base year requires splicing.
- Portugal's NHR regime ended March 2025 (replaced by IFICI); any analysis of PT HNW buyer demand that relies on historical NHR data must be rebased to the new regime.
- Spain's golden visa ended April 2025; its suppression effect on prime urban supply (Barcelona, Madrid) may not yet be visible in published indices.
- Greece's golden visa restrictions (€800k floor in prime areas) and STR ban in designated Athens districts (from Jan 2025) are material to Athens neighbourhood theses.
- Any URL in this document should be live-verified before being used in a deal-relevant macro thesis. Treat entries marked Confidence: Medium with particular care.
- OECD and IMF sources are listed as supplementary narrative tools, not as primary data feeds. The anti-patterns from the task brief apply: do not cite OECD/IMF as the authoritative data source for any individual country when the national source (ELSTAT, CYSTAT, INE, BdE) is available and more current.

---

## 9. Document control

| Field | Value |
|---|---|
| Document ID | research-data-sources-macro-researcher |
| Version | 0.1 |
| Author | data-source-researcher (agent) |
| Research date | 2026-05-07 |
| Reviewer | (pending) plan-author for 03-macro-researcher.md |
| Status | Draft, awaiting review |
| Linked task | development/tasks/03-macro-researcher/task-01-research-data-sources.md |
| Linked plan | development/plans/03-macro-researcher.md (to be drafted) |
| Overlaps with | development/research/data-sources-property-analyzer.md (v0.1, 2026-05-06); development/research/data-sources-market-scanner.md (v0.1, 2026-05-07) |
| Constitutional references | development/plans/master_plan.md (v0.5); development/FounderDesicions/Desicion-task-5.md; development/FounderDesicions/Desicion-task-9.md |
