---
doc_id: research-data-sources-market-scanner
purpose: Inventory of free/public real-estate data sources for the Market Scanner team (Team 2) across GR, CY, PT, ES — focused on breadth-not-depth scanning, list-page access, recency signals, anti-bot posture, and volume estimation.
research_date: 2026-05-07
researcher: data-source-researcher (agent)
status: Draft — first pass; landscape changes constantly, treat as a living document
scope: Greece, Cyprus, Portugal, Spain. Per master_plan §3 + §17, paid providers are explicitly out of scope in v1.
related: development/research/data-sources-property-analyzer.md (Team 1 inventory, v0.1, 2026-05-06)
---

# Data sources for the Market Scanner team — GR / CY / PT / ES

This document inventories the **free, public** data sources the Market Scanner (Team 2) draws on when scanning listing portals at breadth across all four target countries. The consumption pattern here is fundamentally different from Team 1 (Property Analyzer): the scanner needs to paginate list pages, detect new or recently-changed listings, monitor for "sold / withdrawn" signals, and operate under repeated-scan conditions — not fetch a single listing deeply.

**Field meanings used throughout:**

- **Coverage** — geographic and scope ("nationwide listings", "Athens metro only", etc.).
- **Language** — primary site language(s).
- **Access** — Free anonymous / Free login / Free but heavy JS / Public records but paywalled / Paid.
- **Friction (general)** — Low / Medium / High for a single casual fetch.
- **Anti-bot (scan posture)** — Low / Medium / High / Very High: the portal's resistance to repeated automated list-page scanning specifically. Distinct from general friction because even a low-friction portal can rate-limit aggressive bots.
- **List-page accessibility** — Can the portal be paginated? Does it expose a "new this week" filter, RSS/Atom feed, XML sitemap with `<lastmod>` tags, or a public JSON API?
- **Recency / change-detection** — Does the source expose listing-modified timestamps? Does removing a listing produce a 404 (useful for "sold/withdrawn" inference)?
- **Volume estimate** — Order-of-magnitude active listings per country (for cadence planning).
- **Confidence** — High / Medium / Low: how certain we are the source exists, is current, and behaves as described. Uncertain entries are flagged with an explicit reason.

---

## 1. Greece (GR)

### 1.1 Listing portals

| Source | URL | Coverage | Language | Access | Friction (general) | Anti-bot (scan posture) | List-page accessibility | Recency / change-detection | Volume estimate | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|
| Spitogatos | https://www.spitogatos.gr/en | Nationwide; Greece's largest property site; owns the Tospitimou, Spiti24, and HomeGreekHome brands (shared DB). | EL/EN | Free anonymous | Low–Med | Medium — JS-heavy SPA; known to rate-limit at scale; third-party scrapers exist (Apify actor) indicating it is scrapeable but not trivially so | Paginated list pages; URL parameter-based pagination; no public RSS feed confirmed; sitemap.xml returns bot-check page in automated fetch (confirmed in test) | No published `<lastmod>` in sitemap; sold listings eventually disappear (404 inference viable with longitudinal checks); no "new today" filter publicly exposed | ~750,000 active listings (combined network); ~200,000–300,000 estimated for sale specifically | High |
| XE.gr Property | https://www.xe.gr/en/property | Nationwide; #1 classifieds site in Greece by all-categories traffic; ~500,000+ property ads; independent DB from Spitogatos. | EL/EN | Free anonymous | Low–Med | Medium — classifieds-style JS; less aggressive than Spitogatos but still dynamic | Paginated list pages; URL-based pagination; no confirmed RSS; 1.5M monthly visitors searching property; sitemap not confirmed accessible to bots | Similar to Spitogatos: sold/removed listings return 404; no explicit timestamp filter | ~500,000+ total property ads (sale + rent); ~150,000–250,000 for sale estimated | High |
| Tospitimou | https://en.tospitimou.gr/ | Nationwide; agent-listings-only (no FSBO); same underlying DB as Spitogatos. | EL/EN | Free anonymous | Low | Medium — shares Spitogatos infra | Same pagination as Spitogatos network; **treat as the same corpus** | Same as Spitogatos | Shared with Spitogatos network — not additive | High |
| Spiti24 / HomeGreekHome | https://www.spiti24.gr/en — https://www.homegreekhome.com | Nationwide; Spitogatos group; same DB. | EL/EN | Free anonymous | Low | Medium — shares Spitogatos infra | Same as Spitogatos | Same as Spitogatos | Not additive; same corpus | Med (confirmed DB overlap; separate scan adds no new listings) |

**Scanning note (GR listing portals):** For Market Scanner purposes, Spitogatos + XE.gr constitute the two genuinely independent list-page corpora in Greece. The Spitogatos network (Tospitimou / Spiti24 / HomeGreekHome) should be scanned via the canonical Spitogatos domain only; the sister sites add zero net new listings.

### 1.2 New-listing signals and aggregators

| Source | URL | Coverage | Language | Access | Anti-bot (scan posture) | List-page accessibility | Recency signal | Volume estimate | Confidence |
|---|---|---|---|---|---|---|---|---|---|
| Spitogatos Property Index (SPI) blog | https://en.spitogatos.gr/blog/ | Greece-wide; editorial market reports (Q3/Q4 2024 market analysis published). Not a listing feed. | EL/EN | Free anonymous | Low | Not a list-page source; blog pagination only | Publication date on blog posts; quarterly cadence | N/A (macro signal, not listing signal) | High |
| Apify Spitogatos actor (third-party) | https://apify.com/fayoussef/spitogatos-scraper | Wraps Spitogatos list-page access; not an official Spitogatos product. | EN | Paid (Apify credits) | Low (via proxy layer) | Full pagination via the actor | Actor polls on schedule; provides listing-level data | ~750k Spitogatos network | Med (third-party; reliability depends on Apify actor maintenance — Confidence: Medium because actor could go stale) |

**Scanning note:** No official Spitogatos RSS feed or sitemap accessible to automated fetching was confirmed. Scanning will require direct list-page pagination with polite crawl delays.

### 1.3 Off-market / niche channels — auctions and bank REOs

| Source | URL | Coverage | Language | Access | Anti-bot (scan posture) | List-page accessibility | Recency signal | Volume estimate | Confidence |
|---|---|---|---|---|---|---|---|---|---|
| Landea.gr — judicial auction aggregator | https://www.landea.gr/en | Nationwide; official judicial auction feed; updated daily per self-description; all categories including residential. | EL/EN | Free anonymous (browse); registration for bidding | Low–Med (403 on direct automated fetch in test) | Paginated list pages; updated daily | Claims daily update; auction close dates visible | Tens to low hundreds of active property auctions at any time | Med (site exists and is widely referenced; direct automated fetch returned 403 — Confidence: Medium; manual browse confirmed functional) |
| Prosperty Auctions | https://theprosperty.com/auctions/ | Nationwide; wraps judicial auctions; private platform overlay. | EL/EN | Free browse (registration for bidding) | Low | Limited list pages; small inventory | Auction dates visible | Very small — under 100 active listings | Med (site exists; small volume; not a primary scan target) |
| e-PublicRealEstate.gr (HPPC / HRADF) | https://www.e-publicrealestate.gr/?lang=en | Nationwide; government / state-owned property auctions (HPPC = Hellenic Public Properties Co., HRADF = privatisation agency). | EL/EN | Free anonymous | Low | Small list (6 properties visible in test fetch); no pagination controls in current view | Auction dates shown; very low volume | Very small — government sell-off pipeline, not a residential market | High (site is real and functional; but volume too low to be a primary scan target) |
| RealEstate Online.gr — bank REO auctions | https://www.realestateonline.gr/en | Nationwide; lists auctions from National Bank of Greece and other banks. | EL/EN | Free anonymous (HTTP 418 anti-bot response in test; site is human-browseable) | Med–High (HTTP 418 anti-teapot response to automated fetcher) | Small list; pagination unclear; volume small | Auction announcement dates listed | Low tens of active auctions at any time | Med (site exists, well-known; automated fetch was rejected — Confidence: Medium) |
| Piraeus Real Estate / properties4sale.gr | https://www.pbre.gr/en — https://www.properties4sale.gr | Nationwide; Piraeus Bank Group REO auctions; free to browse, registration for bidding. | EL/EN | Free anonymous (browse) | Low | Browseable list; small inventory | Auction dates listed | Low tens of active auctions | Med (site confirmed; HTTP 403 on direct automated fetch — Confidence: Medium) |
| iAuction.gr marketplace | https://marketplace.iauction.gr/residential/auction | Nationwide; Greek judicial e-auction marketplace. | EL | Free anonymous | Low–Med | Paginated (page parameter confirmed in URL) | Sort by weight/recency | Low hundreds of active listings estimated | Med (URL with pagination parameter confirmed in search results; direct fetch not tested — Confidence: Medium) |

### 1.4 Macro signals (snap-check tier for Market Scanner)

| Source | URL | Coverage | Language | Access | Anti-bot | Update cadence | Confidence |
|---|---|---|---|---|---|---|---|
| Bank of Greece — Real Estate Statistics | https://www.bankofgreece.gr/en/statistics/real-estate-market | Nationwide; RPPI + CPPI quarterly. | EL/EN | Free anonymous | Low | Quarterly | High |
| Bank of Greece — Open Data portal | https://opendata.bankofgreece.gr/en/items?query=%7B%22DataSetSorting%22%3A0%2C%22PageNum%22%3A1%2C%22DataSetCategoryIds%22%3A%2210%22%7D | Same series; downloadable datasets. | EL/EN | Free; automated access flaky (403 in earlier test) | Med | Quarterly | Med |
| Eurostat HPI — GR series | https://ec.europa.eu/eurostat/databrowser/view/teicp270/default/table?lang=en | EU-level quarterly HPI including GR, CY, PT, ES | EN | Free anonymous; downloadable CSV/SDMX | Low | Quarterly | High |

---

## 2. Cyprus (CY)

### 2.1 Listing portals

| Source | URL | Coverage | Language | Access | Friction (general) | Anti-bot (scan posture) | List-page accessibility | Recency / change-detection | Volume estimate | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|
| BuySell Cyprus | https://www.buysellcyprus.com/ | **Primary portal, islandwide.** 71–82% market share of active for-sale listings per IMR/University of Nicosia 2025 study. Limassol (~40k) and Nicosia (~20k) dominant. | EN/EL/RU | Free anonymous | Low | Low–Med — modern SPA; HTTP 403 on direct automated fetch (confirmed); human-browseable without friction; no identified DataDome/Cloudflare; more modest bot posture than Idealista | Paginated search results; no confirmed RSS; URL-parameter pagination standard; sort/filter by type, district, price | Listings updated daily per platform; sold listings eventually removed (404 inference viable); no explicit "new today" filter confirmed | ~100,000–130,000 active for-sale listings islandwide (130,000 total active listings recorded in March 2026 study across BuySell + Bazaraki + FB Marketplace) | High |
| Bazaraki | https://www.bazaraki.com/real-estate-for-sale/ | Nationwide classifieds; agents + private FSBO; 18–29% market share. Limassol/Nicosia/Larnaca/Paphos/Famagusta coverage. | EL/EN/RU | Free anonymous | Low | Low–Med — HTTP 403 on direct automated fetch; however, a GitHub scraper bot polls it every 5 minutes without reported blocks (suggesting modest anti-bot posture); more permissive than major EU portals | Paginated list pages; URL-based; no confirmed official RSS; community scraper (github.com/lounah/bazaraki-scrapper-bot) exists and polls every 5 min suggesting low resistance | Ads posted with publication timestamp (implied by scraper bot use case); sold/removed return 404 | ~20,000–40,000 active for-sale real estate listings estimated (18–29% of ~130k total) | High |
| Zyprus | https://www.zyprus.com/ | Independent portal; smaller inventory; useful tertiary source. | EN/EL | Free anonymous | Low | Low | Standard pagination | Standard | Low thousands of listings | Med (smaller portal; useful for coverage completeness) |

**Scanning note (CY):** BuySell is the dominant corpus for Cyprus. Bazaraki adds incremental FSBO coverage. The combined scan of both covers >95% of the digitally-visible market. Facebook Marketplace CY is a third channel with real volume (part of the 130k active listings study) but is not a viable free/public automated scan target.

### 2.2 New-listing signals

| Source | URL | Coverage | Language | Access | List-page accessibility | Recency signal | Confidence |
|---|---|---|---|---|---|---|---|
| DLS — Transfers of Sales statistics | https://portal.dls.moi.gov.cy/en/stats_category/enimerosi/statistika/poliseon/ | Monthly nationwide and per-district sale-document counts. Not listing-level. | EL/EN | Free anonymous | Table-based; downloadable | Monthly release | High |
| CYSTAT — Price Indices | https://www.cystat.gov.cy/en/SubthemeStatistics?id=47 | Quarterly HPI | EL/EN | Free anonymous | Downloadable | Quarterly | High |
| Central Bank of Cyprus — Residential Property Price Indices | https://www.centralbank.cy/en/publications/residential-property-price-indices | Quarterly HPI from mortgage valuations | EN | Free anonymous | Publication-date driven | Quarterly | High |

### 2.3 Off-market / niche channels

| Source | URL | Coverage | Language | Access | Anti-bot | List-page accessibility | Recency signal | Volume estimate | Confidence |
|---|---|---|---|---|---|---|---|---|---|
| Hellenic Bank Auctions (Themis Portfolio) | https://www.themisportfoliomanagement.com/hellenic-bank-auctions | Island-wide; Hellenic Bank REOs | EN/EL | Free anonymous | Low | Simple list; very small | Auction date | Very small — under 50 active at any time | Med (site exists; small volume; not a primary scan target) |
| DLS Portal — general (includes bank REO via DLS filings) | https://portal.dls.moi.gov.cy/en/ | Nationwide cadastral + general valuation; not a listing portal per se | EL/EN | Free anonymous | Low | Not a listing list-page | N/A | N/A | High (cadastral context; not a listing source) |

---

## 3. Portugal (PT)

### 3.1 Listing portals

| Source | URL | Coverage | Language | Access | Friction (general) | Anti-bot (scan posture) | List-page accessibility | Recency / change-detection | Volume estimate | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|
| Idealista PT | https://www.idealista.pt/en/ | Nationwide market leader; >9M monthly visits; EN UI. | PT/EN | Free anonymous | Med | **Very High** — DataDome bot management (confirmed); monitors mouse movements, browser fingerprints, request patterns; search results capped at 60 pages (~1,800 results) per search; residential proxies required for sustained access; detected and blocked standard datacenter IPs immediately | Paginated via `pagina` parameter; 30 listings/page; 60-page hard cap per search (deep-filter strategy required to cover full corpus); no official RSS; no public API without partner arrangement | DataDome blocks make reliable recency detection hard without anti-bot bypass; listing removal (sold) creates 404 with delay; no explicit "new today" filter accessible without anti-bot bypass | ~1M+ combined PT+ES listings; PT-specific estimate: ~200,000–400,000 for sale | High |
| Imovirtual | https://www.imovirtual.com/ | Nationwide; OLX Group; second-largest; some listings unique to it; ads placed on Imovirtual also auto-post to OLX PT. | PT/EN | Free anonymous | Low–Med | Med — OLX Group infrastructure; moderate bot management; scraping actors exist (Apify) suggesting scrapeable; less aggressive than Idealista/DataDome tier | Paginated list pages; URL-based; up to 1,000 results per query via pagination per scraper documentation | Publication dates available (OLX infrastructure exposes listing age); sold listings removed; OLX-family platforms typically expose `since` date in listings | ~300,000+ total properties (sale + rent + holiday); ~120,000–180,000 for sale estimated | High |
| Casa SAPO | https://casa.sapo.pt/ | Nationwide; shares DB with SUPERCASA; oldest PT portal (since 2001); ~400,000 properties in circulation. | PT/EN | Free anonymous | Low | Low–Med — less aggressive than Idealista; SAPO/Altice infrastructure; scrapeable based on third-party evidence | Paginated; standard URL-based | Listing age and dates available; sold signal via 404 | ~200,000 for sale estimated (shared with SUPERCASA) | High |
| SUPERCASA | https://supercasa.pt/en-gb | Nationwide; same DB as Casa SAPO; EN UI; ~200,000 properties. | PT/EN + others | Free anonymous | Low | Low–Med — same as Casa SAPO (shared infra) | Paginated; standard URL-based | Same as Casa SAPO | Not additive vs Casa SAPO (shared DB) | High |
| OLX PT | https://www.olx.pt/imoveis/ | Nationwide classifieds incl. private FSBO; Imovirtual listings auto-post here; OLX Group. | PT | Free anonymous | Med | Med — OLX family; OLX anti-bot is moderate; not DataDome-class; scraping tools documented | Paginated; OLX standard pagination | Publication timestamp exposed in OLX format; strong recency signal; "Hoje" (today) and date-stamped listings visible | High overlap with Imovirtual (same group; auto-cross-post) | High |

**Scanning note (PT):** The four portals collapse to three genuinely independent corpora: (1) Idealista PT — largest, hardest to scan; (2) Imovirtual + OLX PT — same underlying group, additive for FSBO coverage; (3) Casa SAPO + SUPERCASA — one shared DB, lower friction. For a free-tier scanner, the recommended primary target is Casa SAPO (lower friction than Idealista, meaningful volume) supplemented by Imovirtual for FSBO coverage. Idealista PT requires anti-bot infrastructure investment before reliable repeated scanning.

### 3.2 New-listing signals and aggregators

| Source | URL | Coverage | Language | Access | List-page accessibility | Recency signal | Confidence |
|---|---|---|---|---|---|---|---|
| Feedspot — Portugal Real Estate RSS feeds | https://rss.feedspot.com/portugal_real_estate_rss_feeds/ | Curates public RE news/blog RSS feeds from PT portals and media. Not a listing RSS. | EN | Free | RSS-capable | Publication date on news articles | Med (useful for news monitoring; not listing-level scanning) |
| INE PT — Housing Price Index | https://www.ine.pt/xportal/xmain?xpid=INE&xpgid=ine_indicadores&contecto=pi&indOcorrCod=0009201&selTab=tab0 | Nationwide quarterly HPI | PT/EN | Free anonymous | Downloadable table | Quarterly release | High |

### 3.3 Off-market / niche channels — auctions and bank REOs

| Source | URL | Coverage | Language | Access | Anti-bot (scan posture) | List-page accessibility | Recency signal | Volume estimate | Confidence |
|---|---|---|---|---|---|---|---|---|---|
| e-Leilões.pt — official judicial auction platform | https://www.e-leiloes.pt/ | Nationwide; official platform per Portuguese Code of Civil Procedure (Art. 837); run by Order of Solicitors (OSAE); real estate is largest segment (€593.5M sold in 2024). | PT | Free anonymous browse; registration for bidding | Low–Med (connection refused on direct automated fetch in test; site is publicly browseable) | /listagem.aspx endpoint exists; pagination unclear (connection refused in fetch); human-accessible | Auction close dates listed; new auctions added continuously | Hundreds to low thousands of active property auctions at any time; 2024 saw very high volume by value | High (platform is well-documented and legally mandated; direct automated access may need polite delay / session handling — Confidence: High for existence, Medium for easy automated access) |
| Casa SAPO — Bank Properties section | https://casa.sapo.pt/en_gb/bank-properties/ | Nationwide; bank-owned properties listed via SAPO; accessible without login | PT/EN | Free anonymous | Low | Browseable; no results returned in our test fetch ("No properties found") — may be seasonal or section inactive | Listing dates standard | Unknown; section may have low active inventory | Med (section exists; no active listings found in test — Confidence: Medium; needs live re-check) |
| Millennium BCP — Imóveis | https://ind.millenniumbcp.pt/en/Particulares/solutions/Pages/REx_Imobiliario.aspx | Nationwide; Millennium BCP REO properties; free to browse | PT/EN | Free anonymous | Low | Browseable list; small inventory; no login required per fetch | REO dates not confirmed | Small — bank REO pipeline; likely tens to low hundreds | Med (page confirms property types listed; no inventory count available — Confidence: Medium) |
| Centro de Leilões — Bank Auctions | https://centrodeleiloes.pt/bank-auctions/?lang=en | Nationwide; private auctioneer handling bank portfolios | EN | Free anonymous | Low | Browseable | Auction dates | Small — private auction house | Med (site exists; niche volume — Confidence: Medium) |

### 3.4 Macro signals

| Source | URL | Coverage | Language | Access | Anti-bot | Update cadence | Confidence |
|---|---|---|---|---|---|---|---|
| INE PT — Housing Price Index | https://www.ine.pt/xportal/xmain?xpid=INE&xpgid=ine_indicadores&contecto=pi&indOcorrCod=0009201&selTab=tab0 | Nationwide quarterly HPI | PT/EN | Free anonymous | Low | Quarterly | High |
| INE PT — Real Estate Transactions | https://www.ine.pt/ (search "Estatísticas dos Preços da Habitação") | Quarterly transaction counts | PT/EN | Free anonymous | Med | Quarterly | High |

---

## 4. Spain (ES)

### 4.1 Listing portals

| Source | URL | Coverage | Language | Access | Friction (general) | Anti-bot (scan posture) | List-page accessibility | Recency / change-detection | Volume estimate | Confidence |
|---|---|---|---|---|---|---|---|---|---|---|
| Idealista ES | https://www.idealista.com/en/ | Nationwide market leader; ~40–57% of Spanish portal traffic; ~1.1M listings. | ES/CA/EN/PT/IT/FR/DE | Free anonymous | Med | **Very High** — DataDome (confirmed); same posture as Idealista PT: mouse/fingerprint/pattern monitoring; 60-page cap; residential proxies required; standard IPs blocked immediately | Paginated via `pagina` parameter; 30 listings/page; 60-page cap; deep-filter strategy essential; no official RSS; official API available (partner/commercial request required — see §4.2) | Same as Idealista PT: sold/removed listings eventually 404; no easily-accessible recency filter without anti-bot bypass | ~1.1M+ listings (ES); ~500,000–700,000 estimated for sale | High |
| Fotocasa | https://www.fotocasa.es/en/ | Nationwide; #2 portal; ~1.5M listings (incl. duplicates); Adevinta group; same group as Habitaclia + Milanuncios. | ES/CA/EN | Free anonymous | Med | **High** — Cloudflare CDN confirmed; anti-bot measures present; third-party scrapers exist (Apify Fotocasa actor) but require bypass tooling | Paginated; sort by publication date (confirmed feature: "ordering by publication date, price, or rating" per app metadata); recency filter available | Publication date sort confirmed; date-based filtering for recent listings confirmed | ~600,000–800,000 for sale (deduped estimate across Fotocasa/Habitaclia group) | High |
| Habitaclia | https://www.habitaclia.com/ | Strong in Catalonia, Balearics, Andorra; same group as Fotocasa; shared DB. | ES/CA/EN | Free anonymous | Low–Med | Med — same Adevinta group infra; less aggressive than Idealista; scraping tools documented (xupopter crawler targets it) | Paginated; standard | Standard | Not additive vs Fotocasa if same DB; regional focus has uniqueness in Catalonia | High |
| Pisos.com | https://www.pisos.com/ | Nationwide; ~300,000–500,000 listings; Vocento group (being acquired by Immobiliare.it as of 2024). | ES | Free anonymous | Low | **Low** — lower anti-bot posture than Idealista/Fotocasa; confirmed as a target in xupopter multi-portal crawler; historical analysis of this portal available | Paginated; standard URL-based; filtering available | Standard listing dates; sold signal via 404 | ~300,000–500,000 listings | High |
| Yaencontre | https://www.yaencontre.com/ | Nationwide; Idealista sister portal. | ES | Free anonymous | Low | Low–Med — smaller site; less aggressively protected than main Idealista | Paginated | Standard | Shares some Idealista group listings but smaller corpus | High |
| Milanuncios | https://www.milanuncios.com/ | General classifieds; FSBO RE section; Adevinta group (Fotocasa group). | ES | Free anonymous | Med | Med — Adevinta infra; Cloudflare | Paginated | Standard; classifieds-style with listing age | Real estate is subset of general classifieds; tens of thousands | High |

**Scanning note (ES):** Spain has four genuinely independent corpora: (1) Idealista + Yaencontre (same group, very high anti-bot, largest volume); (2) Fotocasa + Habitaclia + Milanuncios (Adevinta group, high anti-bot, large volume); (3) Pisos.com (independent, low anti-bot, medium volume); (4) The Catastro and other structural sources (not listing portals). For free-tier scanning, Pisos.com is the most accessible primary scan target at national scale. Fotocasa is the next viable option with browser-automation bypass. Idealista ES requires serious anti-bot infrastructure investment.

### 4.2 Official API (conditional free access)

| Source | URL | Coverage | Language | Access | Anti-bot | List-page accessibility | Recency signal | Volume | Confidence |
|---|---|---|---|---|---|---|---|---|---|
| Idealista Search API (official partner) | https://developers.idealista.com/access-request | ES + PT + IT; live sale and rental listings; JSON API with filters for location, price, type | EN | **Conditional** — requires registration and project description; API key + OAuth; access granted at Idealista's discretion; no confirmed free tier; essentially a commercial/partner access product | N/A (API handles it) | Full JSON pagination; no 60-page cap (API bypasses the web cap); filters include "new listings since date" potentially | Strong (API-native recency) | Full Idealista corpus | Med (API exists and is documented; access is not confirmed free for a v1 REHunter context; treat as Paid/deferred — Confidence: Medium that a free tier exists; flagged in Paid section) |

### 4.3 New-listing signals

| Source | URL | Coverage | Language | Access | List-page accessibility | Recency signal | Confidence |
|---|---|---|---|---|---|---|---|
| Subastas BOE.es — official government auction portal | https://subastas.boe.es | Nationwide; judicial + tax-authority property auctions; currently 1,217+ active real-estate listings; new listings added continuously | ES | Free anonymous browse; registration for bidding | Paginated search results; category + geographic filter; new listings added daily; searchable without login; GitHub scrapers exist confirming HTML accessibility | Auction start/end dates; "new" auctions visible in recency sort | High |
| datos.gob.es — INE IPV dataset | https://datos.gob.es/es/catalogo/a15002917-estadistica-del-valor-tasado-de-la-vivienda | Nationwide quarterly appraisal-based €/m²; downloadable CSV/API | ES | Free anonymous | CSV + API via catalog | Quarterly release | High |
| Feedspot — Spain Real Estate RSS | https://rss.feedspot.com/spain_real_estate_rss_feeds/ | Curates public RE news/blog RSS feeds; not listing-level | EN | Free | RSS | Publication date on news | Med |

### 4.4 Off-market / niche channels — auctions and bank REOs

| Source | URL | Coverage | Language | Access | Anti-bot (scan posture) | List-page accessibility | Recency signal | Volume estimate | Confidence |
|---|---|---|---|---|---|---|---|---|---|
| Subastas BOE.es | https://subastas.boe.es | Nationwide; 1,217+ active property auction listings (confirmed in test fetch); judicial + tax authority; all provinces; legal description + starting bid + close date | ES | Free anonymous | Low — government portal; no aggressive bot protection confirmed; GitHub scraper and Apify actor exist | Paginated; category filter (inmuebles); geographic filter; search interface | Auction dates clearly shown; new listings added when courts publish; daily additions possible | ~1,200+ active property auctions at any time | High |
| Subastasprocuradores.com | https://www.subastasprocuradores.com/en/subastas | Nationwide; official Consejo General de Procuradores de España auction portal | ES | Free anonymous | Low | Paginated list | Auction dates | Hundreds of active auctions | High |
| addmeet.com — commercial RE auctions | https://en.addmeet.com/real-estate-investments/auctions | Nationwide; commercial/investment RE auctions aggregator | EN | Free anonymous | Low | Paginated | Standard | Niche — commercial focus; tens of listings | Med |

### 4.5 Macro signals

| Source | URL | Coverage | Language | Access | Anti-bot | Update cadence | Confidence |
|---|---|---|---|---|---|---|---|
| INE ES — Índice de Precios de Vivienda (IPV) | https://www.ine.es/dyngs/INEbase/en/operacion.htm?c=Estadistica_C&cid=1254736152838&menu=ultiDatos&idp=1254735976607 | Nationwide + autonomous communities; quarterly | ES/EN | Free anonymous | Low | Quarterly | High |
| Colegio de Registradores — Estadística Registral Inmobiliaria | https://www.registradores.org/en/actualidad/portal-estadistico-registral/estadisticas-de-propiedad | Nationwide + per-province quarterly transaction-derived HPI | ES/EN | Free anonymous | Low | Quarterly | High |
| Ministerio de Transportes — Valor tasado | https://www.transportes.gob.es/el-ministerio/informacion-estadistica/vivienda-y-actuaciones-urbanas/estadisticas/valor-tasado-de-la-vivienda | Per-province quarterly appraisal-based €/m² | ES | Free anonymous | Low | Quarterly | High |
| datos.gob.es — Valor tasado dataset | https://datos.gob.es/es/catalogo/a15002917-estadistica-del-valor-tasado-de-la-vivienda | Same series; API access | ES | Free anonymous | Low | Quarterly | High |

---

## 5. EU-level macro signals (cross-country)

| Source | URL | Coverage | Language | Access | Anti-bot | Update cadence | Confidence |
|---|---|---|---|---|---|---|---|
| Eurostat — House Price Index quarterly (teicp270) | https://ec.europa.eu/eurostat/databrowser/view/teicp270/default/table?lang=en | GR + CY + PT + ES (all four countries); quarterly; downloadable CSV/SDMX | EN | Free anonymous | Low | Quarterly (Q2 2025 data as of research date) | High |
| Eurostat — Housing in Europe 2024 | https://ec.europa.eu/eurostat/web/interactive-publications/housing-2024 | EU-wide housing statistics | EN | Free anonymous | Low | Annual | High |
| ECB Data Portal — Real Estate Statistics | https://data.ecb.europa.eu/data/datasets/RESR | GR included (RESR.Q.GR…) | EN | Free anonymous; API available | Low | Quarterly | High |

---

## 6. Paid (deferred — out of scope v1, master_plan §17)

Listed for completeness only. **Not recommended** for v1 build.

| Source | URL | Country | What it adds for scanning | Why deferred |
|---|---|---|---|---|
| Idealista Search API (commercial tier) | https://developers.idealista.com/access-request | ES/PT | Full Idealista corpus via JSON API; bypasses DataDome and 60-page cap; date-filter for new listings; real-time | Partner/commercial access; no confirmed free tier; master_plan §17 — defer until value proven on free data |
| Idealista Data (bulk historical) | https://www.idealista.com/en/data/ | ES/PT/IT | Historical asking prices, rental yields, full corpus | Paid commercial product; master_plan §17 |
| Apify Spitogatos actor | https://apify.com/fayoussef/spitogatos-scraper | GR | Managed scraping with proxy layer; avoids anti-bot | Apify credits required = paid; master_plan §17 |
| Apify Fotocasa actor | https://apify.com/ahmed_hrid/fotocase-real-estate-scraper | ES | Managed Fotocasa scraping | Apify credits required = paid; master_plan §17 |
| BrightData / ZenRows / ScrapFly residential proxies | Various | All | Enables reliable scanning of Idealista, Fotocasa at scale by routing via residential IP pool | Paid infrastructure; out of scope v1; only justified when the wall is demonstrably hit and Slava approves per OQ #3 closure in Desicion-task-5.md |
| Confidencial Imobiliário (full data) | https://www.confidencialimobiliario.com/ | PT | Granular PT asking-price index + transactions | Paid subscription; master_plan §17 |

---

## 7. Summary

### 7.1 Top 3 list-page sources per country (highest-confidence, free, scan-viable)

These are the sources the Market Scanner should rely on **first** for list-page scanning. Selection criteria: free + public + paginated list pages + meaningful volume + lowest anti-bot posture relative to coverage provided.

**Greece**
1. **Spitogatos** (https://www.spitogatos.gr/en) — largest independent corpus in GR (~200k–300k for-sale listings); JS-heavy but medium anti-bot posture; paginated URL-based; polite-crawl scan viable.
2. **XE.gr Property** (https://www.xe.gr/en/property) — genuinely independent from Spitogatos; ~150k–250k for-sale listings; classifieds infrastructure typically more permissive than dedicated real-estate SPAs; medium anti-bot posture.
3. **iAuction.gr** (https://marketplace.iauction.gr/residential/auction) — best free scan target for off-market judicial auctions; paginated; low hundreds of active listings; URL pagination parameter confirmed.

**Cyprus**
1. **BuySell Cyprus** (https://www.buysellcyprus.com/) — dominant corpus (71–82% market share); ~75,000–100,000 for-sale listings; low–medium anti-bot; daily listing updates.
2. **Bazaraki** (https://www.bazaraki.com/real-estate-for-sale/) — independent from BuySell; FSBO + agent coverage; low anti-bot (community scraper polls every 5 min without reported blocks); ~20,000–40,000 for-sale listings.
3. **DLS Transfers of Sales statistics** (https://portal.dls.moi.gov.cy/en/stats_category/enimerosi/statistika/poliseon/) — best free macro transaction signal of the four countries; monthly; directly supports "is this listing priced sensibly" snap-check at scan tier.

**Portugal**
1. **Casa SAPO / SUPERCASA** (https://casa.sapo.pt/) — lowest anti-bot posture of the major PT portals; ~200,000+ for-sale listings; free anonymous; SAPO/Altice infrastructure more permissive than Idealista/DataDome tier. Scan SAPO only (same DB as SUPERCASA).
2. **Imovirtual** (https://www.imovirtual.com/) — OLX Group; medium anti-bot; independent from SAPO; ~120k–180k for-sale; OLX infrastructure exposes listing publication dates (strong recency signal); includes FSBO not on SAPO.
3. **e-Leilões.pt** (https://www.e-leiloes.pt/) — official judicial auction platform; legally mandated use; real estate dominated €593.5M in 2024; free public browse; valuable off-market signal.

**Spain**
1. **Subastas BOE.es** (https://subastas.boe.es) — 1,200+ active property auctions; government portal; low anti-bot; fully paginated; no login for browse; GitHub/Apify scrapers confirm HTML accessibility. Best free off-market scan source for Spain.
2. **Pisos.com** (https://www.pisos.com/) — lowest anti-bot posture of the major ES listing portals; 300k–500k listings; confirmed as target in multi-portal crawlers; free anonymous; national coverage.
3. **Fotocasa** (https://www.fotocasa.es/en/) — second largest ES portal; Cloudflare protection (High friction for automated scan); sort-by-publication-date filter confirmed; ~600k–800k listings (Fotocasa+Habitaclia group). Viable with browser-automation tooling; first to escalate to infrastructure when wall is hit.

### 7.2 Gaps and infrastructure triggers (specific to scanning at scale)

These are the walls the Market Scanner is most likely to hit. Each is a **future-infrastructure trigger** per master_plan §4.2 — build only when demonstrably needed.

| Gap | Affects | Severity | Infrastructure trigger |
|---|---|---|---|
| **Idealista DataDome protection** | PT (primary), ES (primary) | **Critical for coverage** | Idealista is the market leader in both PT and ES. Repeated list-page scanning at free-tier without anti-bot bypass will be blocked. Trigger: Market Scanner hits DataDome wall on Idealista; Slava decides whether to (a) accept reduced coverage from non-Idealista portals, (b) request Idealista API partner access (conditional), or (c) build/procure residential-proxy MCP. Per OQ #3 closure in Desicion-task-5.md, this is explicitly a build-on-demand decision. |
| **Fotocasa Cloudflare protection** | ES | High | Fotocasa is Spain's #2 portal. Cloudflare bot management blocks naive scrapers. Trigger: Fotocasa returns 403/captcha during scan; escalate to browser-automation scraper or proxy MCP. |
| **No "new listings" RSS/feed on any major portal** | All four countries | High | None of the major portals (Spitogatos, XE.gr, BuySell, Bazaraki, Idealista, Fotocasa, SAPO, Imovirtual) expose an official "new listings" RSS feed or real-time webhook. The scanner must implement **full list-page re-scan + diff comparison** as its change-detection mechanism, or use sitemap `<lastmod>` where accessible (not confirmed on any of these portals). This is a design constraint, not an infrastructure gap per se — but it means the scanner's "find new listings" logic requires persistent state (listing ID set from previous scan) and diff logic. This is the key architectural implication for Team 2's skill design. |
| **Sold/withdrawn signal latency** | All four countries | Med | Major portals remove sold/withdrawn listings with a delay (hours to days). 404 on a previously-seen URL is a viable "sold/withdrawn" inference, but the scanner needs to persist URLs between runs to use it. Requires a persistent listing-URL store (Postgres `scanned_listings` table). |
| **Bazaraki / BuySell direct automated access** | CY | Med | Both portals return 403 on direct automated fetch (confirmed in tests). However, Bazaraki community scraper (5-min polling) works without reported blocks — suggesting session management and polite delays resolve this. Trigger: if polite-crawl scanner is still blocked, escalate to Playwright/Puppeteer browser automation. |
| **RealEstate Online.gr HTTP 418 anti-bot** | GR (REO channel) | Low–Med | Returns HTTP 418 ("I'm a teapot" — anti-bot indicator). Landea.gr also 403. Greek judicial/REO portals have modest but non-zero bot posture. Trigger: escalate to browser automation for these niche channels; low priority given small volume. |
| **e-Leilões.pt connection refused** | PT (off-market channel) | Low–Med | Connection refused on direct automated fetch in test. Site is publicly browseable. Likely session/TLS fingerprint issue rather than aggressive bot management. Trigger: retry with browser automation (low effort fix). |
| **Volume scale — Idealista ES** | ES | Med | ES Idealista corpus is ~1M+ listings. Even with Pisos.com (300k–500k) as primary scan target, ~40–60% of the Spanish market may be invisible without Idealista access. The scanner must declare its coverage gap explicitly in every manifest. |
| **Cadastro-level new-development signals** | ES | Low | Spain's Catastro (https://www.sedecatastro.gob.es/) is an excellent property-level source for deep analysis but is not a listing portal and exposes no "new listings" feed. Not a scanning source; a forensics/comps source. |
| **Longitudinal sold-price inference** | All four countries | High | Per-property transaction prices are non-public in all four countries. Inferring "sold at approximately asking price" requires matching a delisted listing with a registry transaction at the aggregate level. No free data source enables this at property level. Long-term infrastructure trigger: build a longitudinal scraping store that captures listing history (URL + price + date seen) to enable before/after analysis. This is Team 1's comps gap as well (shared trigger). |

### 7.3 Overlap vs divergence — comparison with Property Analyzer source inventory (doc 01 / data-sources-property-analyzer.md)

**Overlap (same sources, different access pattern):**

| Source | In Team 1 inventory | Team 1 use | Team 2 use | Divergence |
|---|---|---|---|---|
| Spitogatos | Yes | Deep-fetch single listing HTML + photos + floor plan | List-page pagination to find new listings; track removed listings (404 diff) | Team 1 fetches one URL deeply; Team 2 iterates many list-page URLs lightly |
| XE.gr Property | Yes | Deep-fetch single listing | List-page scan | Same divergence |
| BuySell Cyprus | Yes | Deep-fetch single listing | List-page scan | Same divergence |
| Bazaraki | Yes | Deep-fetch single listing | List-page scan + use community scraper's 5-min cadence pattern as design model | Same divergence; Team 2 additionally needs to track listing IDs across runs |
| Idealista PT | Yes | Deep-fetch single listing | List-page scan — immediately hits DataDome 60-page cap; Team 2 needs deep-filter strategy | Team 2 faces the 60-page cap problem that Team 1 does not (single URL fetch is not rate-limited the same way) |
| Idealista ES | Yes | Deep-fetch single listing | List-page scan — same DataDome wall | Same |
| Fotocasa | Yes | Deep-fetch single listing | List-page scan — Cloudflare posture | Same divergence |
| Pisos.com | Yes | Deep-fetch single listing | List-page scan — primary free-tier target for ES | Team 2 benefits more from Pisos.com's low anti-bot than Team 1 |
| Casa SAPO / SUPERCASA | Yes | Deep-fetch single listing | List-page scan — lower friction primary target for PT | Team 2 prioritises SAPO over Idealista PT due to friction |
| Imovirtual | Yes | Deep-fetch single listing | List-page scan + OLX publication date signal (strong recency) | Team 2 values Imovirtual's publication timestamp more than Team 1 |
| Bank of Greece RPPI | Yes | Macro context per analysis | Snap-check: "is this listing in a market that's trending up/down?" | Both use it; Team 2 uses it as lightweight context, Team 1 uses it more deeply |

**Sources new to Team 2 (not in Team 1 inventory):**

| Source | Why new to Team 2 |
|---|---|
| Subastas BOE.es | Team 1 focuses on listed-property analysis; judicial auctions are an off-market scanning channel unique to Team 2's mission |
| e-Leilões.pt | Same — PT off-market scanning |
| iAuction.gr / Landea.gr | GR judicial auction scanning |
| properties4sale.gr / RealEstate Online.gr (GR bank REOs) | GR bank REO scanning |
| Themis Portfolio CY | CY bank REO scanning |
| Subastasprocuradores.com | ES off-market auction |
| datos.gob.es API | Team 2 benefits from machine-readable macro data for snap-checks |
| Eurostat HPI multi-country | Cross-country macro context for scan-tier prioritisation |

**Sources in Team 1 inventory not relevant to Team 2:**
- Per-property cadastral lookups (Ktimatologio, DLS property search, Catastro Búsqueda de inmuebles) — Team 2 does not deep-dive individual properties; these are Team 1 territory.
- Floor plan / orthophoto sources — irrelevant at scan tier.
- Portal das Finanças VPT, AADE ENFIA tables — per-property tax analysis is Team 1 work.
- Per-municipality planning portals — Team 1 deep-dive; Team 2 does not consult these per listing.

### 7.4 Coverage assessment

| Country | Primary listing portals scanned | Off-market channels | Macro signal | Coverage feel |
|---|---|---|---|---|
| **GR** | Spitogatos (large, medium friction) + XE.gr (large, medium friction) | iAuction.gr (low anti-bot, usable) + small bank REO sites (medium friction) | Bank of Greece RPPI (quarterly) + Eurostat | **Adequate but not excellent.** Two independent listing corpora cover the market well. No portal exposes native recency signals; full re-scan + diff is required. Judicial auction portals are partially accessible. Greek cadastral depth is Team 1 territory. |
| **CY** | BuySell (dominant, medium friction) + Bazaraki (independent, low friction) | Themis/Hellenic Bank (very small) | DLS monthly stats + CYSTAT/CBC quarterly | **Good.** Best of the four countries for free-tier scanning. BuySell dominance means one portal covers ~75% of the market. Bazaraki adds FSBO. Low anti-bot posture across both. |
| **PT** | Casa SAPO (low friction, meaningful volume) + Imovirtual (medium friction, independent) | e-Leilões.pt (large judicial auction volume, access TBD) | INE PT quarterly | **Adequate.** Idealista PT (market leader) is behind DataDome — a significant gap. SAPO + Imovirtual cover perhaps 50–60% of listed supply without Idealista. Gap is real and should be declared in every scan manifest. |
| **ES** | Pisos.com (low anti-bot, meaningful volume) + Fotocasa (Cloudflare, viable with tooling) | Subastas BOE.es (excellent — low anti-bot, 1,200+ listings, paginated) | INE ES + Registradores + Transportes (all quarterly) | **Thinnest at primary listing tier.** Idealista ES is the market leader (~57% of traffic) and is behind DataDome. Pisos.com is the best free-tier scan target but covers perhaps 20–30% of the market. Spain is the country where the anti-bot infrastructure trigger is most likely to be hit first and where the coverage gap is largest without Idealista access. |

**Country where coverage feels thinnest:** Spain. The concentration of market share in Idealista ES, combined with DataDome protection, means the free-tier Market Scanner sees at most 40–50% of listed supply in Spain even combining Pisos.com + Fotocasa (with anti-bot bypass) + Habitaclia + Milanuncios. Portugal is second-thinnest for the same reason (Idealista PT dominance + DataDome). Greece and Cyprus are relatively well-served by free-tier scanning.

---

## 8. Document control

| Field | Value |
|---|---|
| Document ID | research-data-sources-market-scanner |
| Version | 0.1 |
| Author | data-source-researcher (agent) |
| Research date | 2026-05-07 |
| Reviewer | (pending) plan-author for 02-market-scanner.md |
| Status | Draft, awaiting review |
| Linked task | development/tasks/02-market-scanner/task-01-research-data-sources.md |
| Linked plan | development/plans/02-market-scanner.md (to be drafted) |
| Overlaps with | development/research/data-sources-property-analyzer.md (v0.1, 2026-05-06) |
| Constitutional references | development/plans/master_plan.md (v0.5); development/FounderDesicions/Desicion-task-5.md |

**Disclaimer:** This is not a complete inventory. Public-data landscapes evolve constantly — portals change anti-bot posture, government services migrate URLs, new portals launch. Any URL in this document older than 90 days should be treated as needing a live re-check before being relied on for production scanning logic. Entries marked Confidence: Medium or Low must be verified before building against them. Paid providers were assessed only enough to isolate them under §6; per master_plan §17 they are not recommended for v1.
