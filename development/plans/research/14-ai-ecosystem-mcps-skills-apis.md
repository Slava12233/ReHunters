# Plan 14 — AI Ecosystem Inventory: MCPs, Skills, APIs, Open-Source Tools

**Status:** Draft v0.1 — Awaiting Slava sign-off
**Date:** 2026-05-07
**Author:** Development team
**Phase:** D — Infrastructure (research input)
**Constitution:** `development/plans/master_plan.md` (v0.5)
**Type:** Research / inventory document feeding plans 11 (MCP layer), 13 (Data sources), 14 (Skills library), and 16 (Build sequence).

---

## 0. Purpose & method

This document is a **breadth-first inventory** of the AI / data ecosystem REHunter could plug into for real-estate research in Greece, Cyprus, Portugal, Spain. It is *not* a build plan — it does not commit to wiring anything up. It exists so plan 16 (build sequence) and plan 11 (MCP layer) can pick from a known menu rather than rediscovering options.

**Method.** Web research + existing knowledge. Where I am unsure, the entry is marked Low confidence. URLs are quoted verbatim from reputable sources or marked unverified. No paid contracts assumed.

**Constraints applied throughout** (master_plan §3, §17):

- Free / open-source / freemium-with-real-free-tier preferred.
- No enterprise contracts in v1.
- Geographic coverage relevance: Greece, Cyprus, Portugal, Spain. Where coverage is US/UK only, I still list it (per user request) but mark scope.
- Agents-first / build-only-on-demand (master_plan §4.1, §4.2): every entry gets a Build/Buy/Wire-up/Defer recommendation in §13.

**Schema for every entry.** Tables across §§1–10 use these columns:

| Column | Meaning |
|---|---|
| **Name** | Tool / server / API name |
| **Type** | MCP / skill / API / library / agent framework / dataset |
| **URL** | Canonical home (best effort; unverified URLs flagged) |
| **What it does** | One line |
| **License/cost** | OSS license + price tier |
| **Anthropic-blessed?** | Y / N (Y = published / endorsed by Anthropic; N = community) |
| **Maturity** | production / beta / experimental |
| **REHunter use-case** | Concrete fit |
| **Confidence** | High / Med / Low (about the entry itself, not the use-case) |
| **Notes** | Anything else worth flagging |

---

## 1. Anthropic-published MCP servers & skills

The official MCP reference repo is [github.com/modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers). The Anthropic plugin marketplace ([claude.com/plugins](https://claude.com/plugins)) packages these and a small set of partner servers. The official registry at [registry.modelcontextprotocol.io](https://registry.modelcontextprotocol.io/) is the discovery surface.

| Name | Type | URL | What it does | License/cost | Anthropic-blessed? | Maturity | REHunter use-case | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|
| filesystem | MCP | github.com/modelcontextprotocol/servers/tree/main/src/filesystem | Sandboxed file I/O with allow-list paths | MIT, free | Y | production | Read/write `shared/`, `vault/`, run dirs | High | Core for every team. |
| fetch | MCP | github.com/modelcontextprotocol/servers/tree/main/src/fetch | HTTP fetch + HTML→Markdown | MIT, free | Y | production | Stock web reads for any team in agents-first phase | High | First thing every team gets. |
| brave-search | MCP | github.com/modelcontextprotocol/servers/tree/main/src/brave-search | Web search via Brave API | MIT (server); Brave free tier ~2000/mo | Y | production | Search-driven research (Macro, Sentiment, Forward-Looking) | High | Free Brave key required. |
| postgres | MCP | github.com/modelcontextprotocol/servers/tree/main/src/postgres | Read-only SQL + schema introspection | MIT, free | Y | production | Query the structured-memory layer (plan 12) | High | We ship the ingest path ourselves; this is read-only. |
| sqlite | MCP | github.com/modelcontextprotocol/servers/tree/main/src/sqlite | Local SQLite read/write | MIT, free | Y | production | Per-team scratch DBs before Postgres exists | High | Useful in the bootstrap phase. |
| github | MCP | github.com/modelcontextprotocol/servers/tree/main/src/github | GitHub repo / issues / PRs | MIT, free + GH token | Y | production | Repo ops on REHunter itself; data scrapes from public repos (e.g. urban-planning datasets) | High | Mostly self-ops. |
| slack | MCP | github.com/modelcontextprotocol/servers/tree/main/src/slack | Slack channels/messages | MIT, free + Slack app | Y | production | Founder notifications when a deal alert fires | Med | Defer until output channels matter. |
| google-drive | MCP | github.com/modelcontextprotocol/servers/tree/main/src/gdrive | List / read Drive files | MIT, free + OAuth | Y | production | Founder-supplied PDFs (deeds, broker decks) | Med | Likely useful for closed deals. |
| memory | MCP | github.com/modelcontextprotocol/servers/tree/main/src/memory | Knowledge-graph persistent memory | MIT, free | Y | beta | Possibly redundant with our vault + Postgres design (Philosophy 3) | Med | Audit before adopting; risk of competing with our memory model. |
| sequential-thinking | MCP | github.com/modelcontextprotocol/servers/tree/main/src/sequentialthinking | Forces stepwise reasoning trace | MIT, free | Y | beta | Calibration team (#08) for trace-able analytical chains | Med | Optional. |
| time | MCP | github.com/modelcontextprotocol/servers/tree/main/src/time | Time / timezone conversions | MIT, free | Y | production | Always-on; needed for dated artifact filenames | High | Trivial. |
| git | MCP | github.com/modelcontextprotocol/servers/tree/main/src/git | Read / search / blame | MIT, free | Y | production | Browse REHunter's own repo from inside agents | Med | Useful for self-introspection. |
| everything | MCP | github.com/modelcontextprotocol/servers/tree/main/src/everything | Reference test server | MIT, free | Y | production | None (test only) | High | Skip in v1. |
| puppeteer | MCP | github.com/modelcontextprotocol/servers/tree/main/src/puppeteer | Headless Chrome automation | MIT, free | Y (deprecated path; superseded by Playwright) | beta | Only if Playwright MCP can't do something | Med | Prefer Playwright. |
| playwright (Microsoft, Anthropic-listed plugin) | MCP | github.com/microsoft/playwright-mcp | Browser automation via accessibility snapshots | Apache-2.0, free | Y (listed at claude.com/plugins/playwright) | production | All listing-portal scraping (Spitogatos, Bazaraki, Idealista, Imovirtual, Fotocasa) | High | Workhorse for plan 13. |

**Anthropic Skills (via Claude Files / native).** Skills are packaged in the Claude harness; relevant ones:

| Name | Type | What it does | Confidence | Notes |
|---|---|---|---|---|
| `pdf` | skill | Read/extract/merge/OCR PDFs | High | First-line tool for notarial deeds, planning permits, broker decks. |
| `xlsx` | skill | Read/write spreadsheets | High | Investor briefs, comparable tables, deal pipeline. |
| `docx` | skill | Read/write Word docs | High | Investor briefs, mandate letters. |
| `pptx` | skill | Read/write PowerPoint | Med | Investor pitch decks. |
| `data-visualization` | skill | matplotlib/plotly charts | High | Macro charts in briefs. |
| `mcp-builder` | skill | Scaffold new MCPs (Python FastMCP / TS SDK) | High | Used when we hit "build an MCP" in plan 16. |
| `skill-creator` | skill | Author/edit Skills | High | Used to author REHunter's internal skills (plan 14). |
| `web-artifacts-builder` | skill | Build interactive HTML artifacts | Med | Internal dashboards before Streamlit. |
| `canvas-design` | skill | Static visual design (PNG/PDF) | Low | Pitch covers, investor brief covers. |
| `theme-factory` | skill | Themed artifacts (slides/docs) | Med | Brand-aligned briefs. |
| `brand-guidelines` | skill | Anthropic brand application | Low | Skip (not REHunter brand). |

---

## 2. Community MCP servers (third-party)

Sources surveyed: [github.com/modelcontextprotocol/servers#third-party-servers](https://github.com/modelcontextprotocol/servers), [pulsemcp.com](https://www.pulsemcp.com), [smithery.ai](https://smithery.ai), [glama.ai/mcp](https://glama.ai/mcp), [mcp.so](https://mcp.so). The space is fragmenting fast — confidence on URLs is Med unless verified.

### 2.1 Web scraping / fetch

| Name | Type | URL | What it does | License/cost | Anthropic-blessed? | Maturity | REHunter use-case | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|
| Firecrawl MCP | MCP | github.com/mendableai/firecrawl-mcp-server | Crawl + JS-rendered scrape + structured extract | MIT (client); SaaS — **500 lifetime credits free, no card** | N | production | Listing portals, broker sites, planning-authority pages | High | Free tier is *lifetime*, not monthly. JSON-extract + Enhanced Mode multiplies credits ~9×. |
| Apify MCP | MCP | apify.com/apify/actors-mcp-server | Run any of 5000+ Apify Actors (scrapers) | Freemium, $5 free monthly platform credits | N | production | Pre-built Spitogatos / Idealista / Imovirtual scrapers | High | Many real-estate scrapers already on Apify Store; may run once-monthly within credit. |
| Playwright-MCP | MCP | github.com/microsoft/playwright-mcp | DOM accessibility browsing | Apache-2.0, free | Y (plugin-listed) | production | Anything Firecrawl can't render or that needs login | High | Default browser. |
| ScrapingBee MCP | MCP | scrapingbee.com (community wrappers exist) | Headless render proxy | Freemium 1,000 free API credits | N | beta | Backup when sites block Playwright | Med | Free credits one-time. |
| BrightData MCP | MCP | github.com/brightdata/brightdata-mcp | Premium proxy + scrape | Paid; trial only | N | production | Out of scope v1 (paid) | High | Defer. |
| Crawl4AI | library | github.com/unclecode/crawl4ai | Open-source LLM-friendly crawler | Apache-2.0, free | N | production | Self-hosted free alternative to Firecrawl | High | Strong candidate for build-only-when-demanded. |

### 2.2 PDF parsing / document AI

| Name | Type | URL | What it does | License/cost | Anthropic-blessed? | Maturity | REHunter use-case | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|
| Anthropic native PDF skill | skill | (built-in) | Read/extract PDFs | Free | Y | production | First line for any PDF | High | Use before everything else. |
| Marker | library | github.com/VikParuchuri/marker | PDF→Markdown with tables/equations | GPL-3.0 (commercial paid) | N | production | High-fidelity contract / planning-PDF parsing | High | Licence: GPL — care if we ship. |
| Surya OCR | library | github.com/VikParuchuri/surya | OCR + layout, multilingual | GPL-3.0 | N | production | OCR Greek / Cypriot scanned deeds | High | Same licence note. |
| Unstructured.io OSS | library | github.com/Unstructured-IO/unstructured | Multi-format → JSON | Apache-2.0, free | N | production | Generic doc pipeline | High | Heavy install. |
| LlamaParse | API | llamaindex.ai/llamaparse | LLM-aided PDF parser | Freemium 1,000 pages/day free | N | production | Tabular planning permits | Med | Free tier real but rate-limited. |
| pdfplumber | library | github.com/jsvine/pdfplumber | Python table extraction | MIT, free | N | production | Cadastral PDF tables | High | Reliable for vector PDFs. |
| LayoutLMv3 | library | huggingface.co/microsoft/layoutlmv3-base | Doc layout transformer | MIT, free | N | production | Scanned-permit understanding | Med | Self-host. |

### 2.3 Geospatial / maps MCPs and tools

| Name | Type | URL | What it does | License/cost | Anthropic-blessed? | Maturity | REHunter use-case | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|
| OSM / Overpass MCP | MCP | github.com/jagan-shanmugam/open-streetmap-mcp (community) | Query Overpass | MIT, free | N | beta | "Schools within 500m", "metro stops near parcel" | Med | Several competing wrappers exist; pick one. |
| Nominatim | API | nominatim.org | Geocoding | ODbL data, free (1 req/s public; self-host for more) | N | production | Address → lat/lng | High | Use sparingly on public endpoint; self-host on Docker. |
| OSRM | API | project-osrm.org | Routing | BSD, free (self-host) | N | production | Drive-time isochrones (commute, beach, airport) | High | Self-host. |
| Valhalla | library | github.com/valhalla/valhalla | Routing alt | MIT, free | N | production | Same as OSRM; better isochrones | High | Heavier install. |
| GraphHopper | API | graphhopper.com/api | Routing | Freemium 500 req/day | N | production | Cheap fallback hosted routing | High | Free tier real. |
| OSMnx | library | github.com/gboeing/osmnx | Street network analysis | MIT, free | N | production | Walkability scores, neighbourhood graphs | High | Python. |
| Mapbox | API | mapbox.com | Tiles + geocoding + nav | Freemium 50k loads/mo | N | production | Map tiles in dashboards | High | Free tier real but watch loads. |
| MapTiler | API | maptiler.com | Tiles + geocoding | Freemium 100k tiles/mo | N | production | OSM-derived tiles | High | Alternative to Mapbox. |
| Esri ArcGIS Online | API | developers.arcgis.com | GIS platform | Freemium (limited) | N | production | Reference layers (zoning) | Low | Free tier exists but coverage in GR/CY/PT/ES uneven. |
| Sentinel Hub / Copernicus Data Space | API | dataspace.copernicus.eu | Sentinel-1/2 satellite imagery | Free with reg | N | production | Detect new construction near a parcel | High | Free for research; quotas. |
| Google Earth Engine | API | earthengine.google.com | Planetary-scale satellite analysis | Free for non-commercial | N | production | Long-baseline change detection | Med | Commercial-use ambiguous; check terms before HNW work. |
| Open-Meteo | API | open-meteo.com | Weather forecast/historical | CC-BY, fully free, no key | N | production | Climate angle of property briefs | High | No-key, no-cost — best-in-class. |
| ERA5 (Copernicus Climate) | dataset | cds.climate.copernicus.eu | Climate reanalysis 1940→ | Free with reg | N | production | Climate-risk baselines | Med | Heavy. |

### 2.4 Image OCR / floorplan parsing

| Name | Type | URL | What it does | License/cost | Anthropic-blessed? | Maturity | REHunter use-case | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|
| Tesseract | library | github.com/tesseract-ocr/tesseract | Multi-language OCR | Apache-2.0, free | N | production | Greek/Portuguese/Spanish OCR baseline | High | Mediocre on noisy scans. |
| Surya | library | github.com/VikParuchuri/surya | OCR + layout (better) | GPL-3.0 | N | production | Same niche, better quality | High | Licence caveat. |
| docTR | library | github.com/mindee/doctr | OCR | Apache-2.0, free | N | production | Alt-OCR | Med | |
| Claude vision (native) | model | claude.ai | Multimodal | Per-token cost | Y | production | Floorplan understanding, photo analysis | High | Already paid for via subscription. |
| CubiCasa-style models | library | (no canonical OSS) | Floorplan room detection | Various | N | experimental | Floorplan auto-tagging | Low | OSS quality is poor; use Claude vision instead. |

### 2.5 Translation

| Name | Type | URL | What it does | License/cost | Anthropic-blessed? | Maturity | REHunter use-case | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|
| Claude (native) | model | claude.ai | LLM translation, all 4 langs | Token cost | Y | production | First-line for snippets | High | Quality > DeepL for context-heavy text. |
| DeepL | API | deepl.com/pro-api | High-quality MT | Freemium 500k chars/mo | N | production | Bulk listing-text translation | High | Free tier real, requires card. |
| LibreTranslate | API | libretranslate.com | Self-hostable MT | AGPL, free | N | production | Self-host for cost-free bulk | High | Quality < DeepL/Claude. |
| NLLB-200 | model | huggingface.co/facebook/nllb-200-3.3B | Meta's multilingual MT | CC-BY-NC | N | production | Self-host multilingual | Med | Non-commercial licence — care. |

### 2.6 Currency / FX

| Name | Type | URL | What it does | License/cost | Anthropic-blessed? | Maturity | REHunter use-case | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|
| Frankfurter | API | frankfurter.dev | ECB FX, no key | Free, MIT | N | production | EUR↔USD/GBP/JPY/CHF for HNW briefs | High | First choice. |
| exchangerate.host | API | exchangerate.host | FX | Freemium (changed terms) | N | production | Alt FX | Med | Free tier shrunk in 2024; verify before relying. |
| ECB euro reference rates | data | ecb.europa.eu/stats/eurofxref | Daily ECB rates | Free | N | production | Authoritative source | High | XML feed. |
| Open Exchange Rates | API | openexchangerates.org | FX | Freemium 1,000/mo | N | production | Alt | Med | Card required. |

### 2.7 Calendars / news / RSS

| Name | Type | URL | What it does | License/cost | Anthropic-blessed? | Maturity | REHunter use-case | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|
| RSS / Atom (universal) | protocol | — | Feeds | Free | N | production | Local-news monitoring per FUA | High | Pair with `fetch` MCP. |
| Feedly | API | developer.feedly.com | Aggregator | Freemium (limited) | N | production | Pre-curated topic feeds | Med | Free is thin. |
| Google News RSS | endpoint | news.google.com/rss | Topic/region news | Free, ToS-restricted | N | production | Catalyst monitoring | High | No formal API; RSS only. |
| NewsAPI.org | API | newsapi.org | News headlines | Freemium dev-only 100/day | N | production | Sentiment input | Med | Dev key prohibits prod use commercially. |
| GDELT DOC 2.0 | API | blog.gdeltproject.org/gdelt-doc-2-0-api-debuts/ | Multilingual news search since 1979 | Free, no key | N | production | Sentiment & catalyst Team 7 backbone | High | Best free signal in the catalogue. |
| NewsCatcher | API | newscatcherapi.com | News API | Freemium 10k/mo | N | production | Alt sentiment | Med | Free tier requires re-application. |
| Bing News (Azure) | API | microsoft.com/bing | News search | Freemium F1 1k/mo | N | production | Alt | Med | Tied to Azure account. |

### 2.8 Browser automation (Chrome/Puppeteer)

Covered in §2.1 (Playwright-MCP, Puppeteer-MCP). Repeating for clarity:

- **Playwright-MCP** — workhorse.
- **Puppeteer-MCP** — older Anthropic reference; use only if Playwright fails.
- **Browserbase MCP** ([browserbase.com](https://www.browserbase.com)) — paid hosted browsers. Defer.

### 2.9 Spreadsheet generation

| Name | Type | URL | What it does | License/cost | Anthropic-blessed? | Maturity | REHunter use-case | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|
| `xlsx` skill | skill | (built-in) | Read/write .xlsx | Free | Y | production | Investor brief annex tables | High | Default. |
| openpyxl / xlsxwriter | library | openpyxl.readthedocs.io | Python xlsx | MIT/BSD | N | production | Programmatic gen inside skills | High | What `xlsx` skill wraps. |
| Pandas | library | pandas.pydata.org | DataFrames | BSD | N | production | All tabular work | High | Universal. |

---

## 3. Real-estate–specific APIs and feeds

**Honest summary first.** There is no free, comprehensive, pan-European real-estate listings API. Every major portal in our four target countries restricts API access to professional / partnership tiers, or has no API at all. v1 strategy is therefore: **scrape with Playwright/Firecrawl + use price-index APIs for macro context.** Plan 13 will detail the per-portal scraping plan.

### 3.1 In-scope countries (GR / CY / PT / ES)

| Name | Type | URL | What it does | License/cost | Anthropic-blessed? | Maturity | REHunter use-case | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|
| Spitogatos.gr | portal | spitogatos.gr | #1 GR listings + SPI® index | No public API; ToS restricts scraping | N | production | Greek listings + asking-price index | High | Index page is the most useful free signal. Apify scrapers exist. |
| xe.gr | portal | xe.gr | GR listings (broader) | No API | N | production | Greek alternative listings | Med | Sparser metadata than Spitogatos. |
| Bazaraki | portal | bazaraki.com | Cyprus #1 classifieds | No API | N | production | Cyprus listings | High | Scrape only. |
| Cyprus Property News | portal | news.cyprus-property-buyers.com | Editorial | Free RSS | N | production | Cyprus market commentary | Med | Useful for Team 7. |
| Imovirtual | portal | imovirtual.com | PT listings (OLX group) | No API | N | production | Portugal listings | High | Scrape; same engine as OLX. |
| Casa Sapo | portal | casa.sapo.pt | PT listings | No API | N | production | PT cross-check | Med | |
| Idealista.pt / .es | portal | idealista.com | PT + ES + IT | Partner API only — request at developers.idealista.com/access-request | N | production | PT/ES — gold standard if granted | High | Partnership tier; not free open API. Until granted, scrape via Apify or Playwright. |
| Fotocasa | portal | fotocasa.es | ES listings | No public API | N | production | ES alternative | High | Scrape. |
| Habitaclia | portal | habitaclia.com | ES listings (mostly Catalonia) | No API | N | production | ES regional | Med | |
| Pisos.com | portal | pisos.com | ES listings | No API | N | production | ES alternative | Med | |
| AirDNA | API | airdna.co | STR analytics | Paid | N | production | Out of scope v1 | High | Defer. |
| InsideAirbnb | dataset | insideairbnb.com/get-the-data | Public Airbnb scrapes per city | Free, CC-BY | N | production | STR yield modelling per neighbourhood (Athens, Lisbon, Barcelona, Madrid, Porto, Limassol covered) | High | Best free STR signal. Updated quarterly. |
| Booking.com pricing | portal | booking.com | Hotel/STR rates | No public API for scraping; partner only | N | production | STR price benchmarking | Med | Scrape with care. |
| PriceHubble / AVM vendors | API | pricehubble.com | AVM | Paid | N | production | Defer | High | Document only. |

### 3.2 Out-of-scope countries (US/CA/UK — listed because user asked)

| Name | URL | Coverage | Cost | Notes |
|---|---|---|---|---|
| Zillow | zillow.com | US | RapidAPI tiers | Freemium scrape APIs exist on RapidAPI. |
| Redfin | redfin.com | US | No API | Scrape only. |
| Realtor.com | realtor.com | US | RapidAPI | Scrape APIs. |
| HouseSigma | housesigma.com | CA | No API | Scrape. |
| Zoocasa | zoocasa.com | CA | No API | Scrape. |
| Rightmove / Zoopla | rightmove.co.uk / zoopla.co.uk | UK | Partner only | Scrape. |

All US/CA/UK sources are **out of scope v1** per master_plan §3 and §17. Listed for completeness only.

### 3.3 Macro real-estate price indices

| Name | Type | URL | What it does | License/cost | Anthropic-blessed? | Maturity | REHunter use-case | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|
| Eurostat HPI | API | ec.europa.eu/eurostat/web/housing-price-statistics | EU House Price Index | Free, REST/SDMX | N | production | Quarterly per-country anchor | High | Authoritative. |
| ECB Statistical Data Warehouse | API | data.ecb.europa.eu | Residential property prices | Free, SDMX | N | production | Eurozone-wide series | High | Same data as Eurostat, different cuts. |
| OECD Analytical House Price DB | dataset | oecd.org (Affordable Housing DB) | Real / nominal house prices, P/I, P/R ratios | Free | N | production | International benchmarking | High | Quarterly. |
| BIS Residential Property Prices | API | data.bis.org/topics/RPP | ~60 economies | Free, REST | N | production | Cross-check + long history | High | Solid academic source. |
| Numbeo | API | numbeo.com/api | Cost-of-living / price-to-rent | Freemium with rate limits | N | production | Buyer-brief context | Med | Crowdsourced — caveat. |
| ELSTAT (Greece) | API | statistics.gr | National stats incl. dwelling prices | Free | N | production | GR primary | High | Use for GR. |
| CYSTAT (Cyprus) | site | cystat.gov.cy | National stats | Free | N | production | CY primary | High | Limited API. |
| INE Portugal | API | ine.pt | National stats | Free, REST/JSON | N | production | PT primary | High | Strong API. |
| INE Spain | API | ine.es | National stats incl. IPV | Free, REST/JSON | N | production | ES primary | High | Strong API. |
| Banco de España property prices | data | bde.es | ES alternative | Free | N | production | ES cross-check | Med | Bulletin PDFs. |
| Trading Economics | API | tradingeconomics.com/api | Macro indicators | Freemium thin | N | production | Cross-source check | Low | Free tier is anaemic; defer. |
| FRED (US Fed) | API | fred.stlouisfed.org | Macro data, has FRED-BIS series for EU | Free, key required | N | production | Easiest single-API access to BIS-on-EU series | High | Underrated for EU work. |

---

## 4. Geospatial open APIs (universal, free; wire early)

These are the foundation REHunter should commit to *first* — they're free, stable, and apply across all four countries.

| Name | Type | URL | What it does | License/cost | Anthropic-blessed? | Maturity | REHunter use-case | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|
| OpenStreetMap (OSM) | data | openstreetmap.org | Global vector geo-data | ODbL, free | N | production | Foundation layer | High | Bulk via Geofabrik. |
| Overpass API | API | overpass-api.de | Query OSM | Free, fair-use | N | production | "Schools within 500m of parcel" | High | Public endpoint rate-limited; self-host for heavy. |
| Nominatim | API | nominatim.org | OSM geocoding | Free, fair-use | N | production | Address geocoding | High | Self-host on Docker. |
| OSMnx | library | github.com/gboeing/osmnx | Network analysis on OSM | MIT | N | production | Walkability, distances | High | Python. |
| OSRM | API | project-osrm.org | Routing | BSD, free | N | production | Drive-time | High | Self-host for production. |
| Valhalla | API | github.com/valhalla/valhalla | Routing alt | MIT | N | production | Better isochrones | High | Heavier. |
| GraphHopper | API | graphhopper.com | Hosted routing | Freemium 500/day | N | production | Cheap hosted fallback | High | |
| Copernicus Data Space | API | dataspace.copernicus.eu | Sentinel imagery | Free, reg required | N | production | Construction detection, vegetation, coastline change | High | Quotas. |
| Sentinel Hub | API | sentinel-hub.com | Easier Sentinel access | Freemium (trial) | N | production | Convenience layer | Med | Trial-only free. |
| Esri ArcGIS Online | API | developers.arcgis.com | GIS | Freemium | N | production | Backup; some PT/ES city layers | Low | Coverage uneven. |
| Open-Meteo | API | open-meteo.com | Weather (history + forecast) | CC-BY, no key | N | production | Climate angle, sun-hours, heat-risk | High | Best-in-class free. |
| ERA5 (Copernicus Climate) | dataset | cds.climate.copernicus.eu | Climate reanalysis | Free, reg | N | production | Long-run climate baselines | Med | Heavy. |
| OpenTopoData | API | opentopodata.org | Elevation | Free, fair-use | N | production | Coastal-flood / view-line analysis | High | Self-host available. |
| Mapbox / MapTiler | API | mapbox.com / maptiler.com | Tiles | Freemium real | N | production | Display layer in dashboards | High | |

---

## 5. Macro & financial data feeds (free)

| Name | Type | URL | What it does | License/cost | Anthropic-blessed? | Maturity | REHunter use-case | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|
| World Bank Open Data | API | data.worldbank.org | Indicators | Free, REST/JSON | N | production | Macro inputs (GDP, GFCF, household debt) | High | Stable. |
| IMF DataMapper / SDMX | API | data.imf.org | IMF indicators | Free | N | production | Sovereign / FX inputs | High | Two endpoints (DataMapper and SDMX); SDMX is full-fidelity. |
| OECD SDMX | API | sdmx.oecd.org | OECD stats | Free | N | production | Housing affordability, household income | High | Stable. |
| Eurostat REST | API | ec.europa.eu/eurostat/web/main/data/web-services | All EU stats | Free | N | production | Workhorse for GR/CY/PT/ES macro | High | Best documented EU API. |
| ECB SDMX | API | data.ecb.europa.eu | Eurozone monetary | Free | N | production | Rates, mortgage spreads, HICP | High | |
| ELSTAT / CYSTAT / INE-PT / INE-ES | API | (per country) | National stats | Free | N | production | Authoritative country-level | High | See §3.3. |
| FRED | API | fred.stlouisfed.org | US Fed + BIS series | Free, key | N | production | One-stop for cross-country comparable series | High | Underrated. |
| Trading Economics | API | tradingeconomics.com/api | Macro | Freemium | N | production | Backup | Low | Free tier anaemic. |
| Investing.com | site | investing.com | Macro headlines | Scrape only | N | production | Catalysts; never primary | Med | ToS-restricted. |
| Frankfurter | API | frankfurter.dev | FX (ECB-derived) | Free | N | production | EUR FX | High | First choice. |
| ECB euro reference | data | ecb.europa.eu | FX | Free | N | production | Authoritative FX | High | XML. |

---

## 6. Sentiment / news / catalysts (Team 7)

| Name | Type | URL | What it does | License/cost | Anthropic-blessed? | Maturity | REHunter use-case | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|
| GDELT DOC 2.0 | API | api.gdeltproject.org/api/v2/doc/doc | Global multilingual news search | Free, no key | N | production | Catalyst monitoring across all 4 langs | High | Best free signal in the catalogue. |
| GDELT Events | API | gdeltproject.org/data.html | Coded events | Free | N | production | Macro-event detection | High | |
| Common Crawl | dataset | commoncrawl.org | Public web crawl | Free | N | production | One-shot bulk historical scrape | Med | Huge — needs S3 + Spark to use well. |
| NewsAPI.org | API | newsapi.org | News headlines | Freemium dev-only | N | production | Quick-look | Med | Free key prohibits prod commercial. |
| NewsCatcher | API | newscatcherapi.com | News API | Freemium 10k/mo | N | production | Alt | Med | |
| Bing News Search | API | microsoft.com/bing | News | Freemium F1 1k/mo | N | production | Alt | Med | |
| Reddit API | API | reddit.com/dev/api | Reddit | Freemium with hard limits since 2023 | N | production | r/RealEstate, r/expats, r/Greece, r/Cyprus | Med | Heavily rate-limited; OAuth required. |
| Twitter/X API | API | developer.x.com | Tweets | Paid (Basic $200/mo+); free tier ~useless | N | production | Defer; price-prohibitive | High | Out of scope v1. |
| Bluesky / Mastodon | API | docs.bsky.app / docs.joinmastodon.org | Open social | Free | N | production | Replace X for sentiment | Med | Coverage thin in target geos but free. |
| Pytrends | library | github.com/GeneralMills/pytrends | Unofficial Google Trends | MIT, free, fragile | N | beta | Search-interest signal per FUA | Med | Often broken; fragile. |
| SerpAPI | API | serpapi.com | Search proxy | Paid; trial only | N | production | Backup | Low | Defer. |

---

## 7. Document / contract / due-diligence AI

| Name | Type | URL | What it does | License/cost | Anthropic-blessed? | Maturity | REHunter use-case | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|
| Anthropic PDF skill | skill | (native) | PDF read | Free | Y | production | Default | High | First line. |
| Claude Files API | API | docs.anthropic.com | Long doc handling in Files API | Token cost | Y | production | Notarial deed Q&A, planning permit walk-through | High | Use for long PDFs. |
| Marker | library | github.com/VikParuchuri/marker | PDF→MD with tables | GPL-3.0 | N | production | High-fidelity tabular extraction | High | GPL — caveat. |
| Surya OCR | library | github.com/VikParuchuri/surya | Multilingual OCR | GPL-3.0 | N | production | Greek deeds | High | Same caveat. |
| Tesseract | library | tesseract-ocr/tesseract | OCR baseline | Apache-2.0 | N | production | Permissive-licence fallback | High | |
| LayoutLMv3 | model | huggingface.co/microsoft/layoutlmv3-base | Doc layout | MIT | N | production | Form / permit understanding | Med | |
| LangExtract | library | github.com/google/langextract | LLM structured-extract framework | Apache-2.0 | N | beta | Extract grounded fields from deeds | Med | Newer; mature enough? |
| LlamaParse | API | llamaindex.ai/llamaparse | LLM PDF parser | Freemium 1k pages/day | N | production | Tabular permits | Med | |
| Unstructured.io OSS | library | unstructured-io/unstructured | Multi-format → JSON | Apache-2.0 | N | production | Generic | High | |
| Adobe PDF Services | API | adobe.io | Premium PDF ops | Free trial | N | production | Defer | High | Paid. |

---

## 8. Workflow & orchestration

Per master_plan §4 we **chose Claude Code per-terminal sessions** instead of a workflow engine. This list is for completeness and for when the OS-layer plan (#19) needs to choose.

| Name | Type | URL | What it does | License/cost | Anthropic-blessed? | Maturity | REHunter use-case | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|
| Inngest | platform | inngest.com | Durable workflows | Freemium | N | production | Doc 19 candidate | Med | Defer to OS layer. |
| Temporal | platform | temporal.io | Durable workflows | OSS + cloud | N | production | Doc 19 candidate | Med | |
| n8n | platform | n8n.io | Low-code automation | Fair-Code, self-host free | N | production | Doc 19 candidate; useful for non-Claude triggers | High | Strong candidate for ops glue. |
| Airflow | platform | airflow.apache.org | DAG scheduler | Apache-2.0 | N | production | Heavy for v1 | High | Skip. |
| Postgres + pgvector | DB | github.com/pgvector/pgvector | Vector + relational | PostgreSQL licence | N | production | Plan 12 memory layer | High | Already chosen. |
| LangGraph | library | langchain-ai/langgraph | Agent graphs | MIT | N | production | Not chosen — Claude Code session is our pattern | High | List only. |
| CrewAI | library | github.com/joaomdmoura/crewAI | Multi-agent | MIT | N | production | Not chosen | High | |
| AutoGen | library | microsoft/autogen | Multi-agent | CC-BY-4.0 / MIT | N | production | Not chosen | High | |
| OpenDevin / SWE-agent | library | various | Agentic frameworks | OSS | N | beta | Not relevant | High | |

---

## 9. Visualization / output

| Name | Type | URL | What it does | License/cost | Anthropic-blessed? | Maturity | REHunter use-case | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|
| matplotlib / seaborn | library | matplotlib.org | Static charts | PSF/BSD | N | production | Investor-brief charts | High | Default via `data-visualization` skill. |
| Plotly | library | plotly.com/python | Interactive charts | MIT | N | production | Internal dashboards | High | |
| Datawrapper | API | datawrapper.de | Editorial-quality charts | Freemium real | N | production | Brief-grade visuals | High | Free tier real. |
| Folium | library | python-visualization.github.io/folium | Leaflet maps | MIT | N | production | Quick maps in briefs | High | |
| Leaflet | library | leafletjs.com | JS maps | BSD-2-Clause | N | production | Web-page maps | High | |
| Kepler.gl | library | kepler.gl | WebGL geo-viz | MIT | N | production | Heatmap of comparable sales | Med | Heavy. |
| Mapbox Studio | tool | studio.mapbox.com | Tile design | Freemium | N | production | Branded tiles | Med | |
| Streamlit | framework | streamlit.io | Python dashboards | Apache-2.0 | N | production | Internal pipeline dashboard | High | First choice for internal UI. |
| Quarto | tool | quarto.org | Doc / report generation | MIT | N | production | Investor brief PDFs (multi-format) | High | Strong candidate. |
| Pandoc | tool | pandoc.org | MD → PDF/DOCX | GPL-2.0+ | N | production | MD → investor PDF | High | Bedrock. |
| Typst | tool | typst.app | Modern typesetting | Apache-2.0 | N | production | Alt to LaTeX/Pandoc for branded briefs | High | Worth piloting. |
| LaTeX (TeX Live) | tool | tug.org/texlive | Typesetting | Free | N | production | Maximum-control briefs | High | Heavy. |
| WeasyPrint | library | weasyprint.org | HTML → PDF | BSD-3 | N | production | Quick PDF from HTML | High | |

---

## 10. City plans, books, architecture, future builds

This is the section the user explicitly emphasized. The thesis: **what's getting built in a city in the next 5–10 years drives spot price more than current macro** — so REHunter needs a research stack focused on planning, infrastructure, monographs, and built-environment data.

### 10.1 Wikipedia / Wikidata / open knowledge

| Name | Type | URL | What it does | License/cost | Anthropic-blessed? | Maturity | REHunter use-case | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|
| Wikipedia REST API | API | en.wikipedia.org/api/rest_v1 | Article + summary fetch | CC-BY-SA, free | N | production | Neighbourhood profiles, history | High | |
| Wikipedia Action API | API | en.wikipedia.org/w/api.php | Search + parse | Free | N | production | Bulk lookup | High | |
| Wikidata SPARQL | API | query.wikidata.org | Structured KG | CC0, free | N | production | "All major urban-development projects in Athens with status, funding, completion date" | **High — flagship free signal** | Query example: `SELECT ?proj ?status ?cost WHERE { ?proj wdt:P31 wd:Q1370598; wdt:P131* wd:Q1524 }` (urban project ∈ Athens). |
| DBpedia | API | dbpedia.org/sparql | Wikipedia-as-KG | CC-BY-SA | N | production | Alt SPARQL endpoint | Med | Less-curated than Wikidata. |
| Wikipedia category trees | data | dumps.wikimedia.org | Bulk dumps | Free | N | production | Bulk indexing | High | Heavy. |

### 10.2 Maps / planning / land cover

| Name | Type | URL | What it does | License/cost | Anthropic-blessed? | Maturity | REHunter use-case | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|
| OpenStreetMap (full) | data | openstreetmap.org | Geo + tag data | ODbL | N | production | Foundation | High | Already in §4. |
| Overpass turbo | tool | overpass-turbo.eu | Visual Overpass IDE | Free | N | production | Prototyping queries | High | |
| OpenInfraMap | site | openinframap.org | OSM-derived infra layer (power, telecom, utilities) | ODbL via OSM | N | production | "Is this parcel near a planned substation?" | High | Visual; underlying data is OSM. |
| INSPIRE Geoportal | catalogue | inspire-geoportal.ec.europa.eu | EU-mandated standardised planning data | Free | N | production | Cadastral + zoning per member state | **High — gold-standard for EU regulated data** | Quality varies by member state. |
| Copernicus Urban Atlas | dataset | land.copernicus.eu/en/products/urban-atlas | Land cover / use for ~785 EU FUAs (2006/2012/2018/2021) | Free with reg | N | production | "What's built where" baseline; change between vintages | **High — flagship free signal** | Vector data; covers all GR/CY/PT/ES major cities. Building-height + street-tree layers in newer vintages. |
| Copernicus Land Monitoring (full) | dataset | land.copernicus.eu | Beyond Urban Atlas (Riparian, Coastal, etc.) | Free with reg | N | production | Coastal-zone data for property near sea | High | |
| EEA datasets | data | eea.europa.eu/data-and-maps | Environment | Free | N | production | Air-quality, noise mapping | High | |
| Geoportal — Greece | site | geodata.gov.gr | GR national geo-data | Free | N | production | GR cadastral / planning | Med | Coverage uneven. |
| Department of Lands & Surveys (Cyprus) | site | dls.moi.gov.cy | CY cadastre | Free / paid for extracts | N | production | Cyprus parcel info | Med | Limited free API. |
| Direção-Geral do Território (PT) | site | dgterritorio.gov.pt | PT planning + cadastre | Free | N | production | PT planning | Med | |
| Catastro (Spain) | API | sedecatastro.gob.es | ES cadastre, public API | Free | N | production | **ES parcel-by-parcel reference** — best free cadastre in scope | High | Underrated; widely used. |

### 10.3 Books / academic / archives

| Name | Type | URL | What it does | License/cost | Anthropic-blessed? | Maturity | REHunter use-case | Confidence | Notes |
|---|---|---|---|---|---|---|---|---|---|
| Internet Archive | API | archive.org/help/aboutapi.php | Books, scans, web | Free | N | production | Older city-plan PDFs, architectural monographs | High | Scrape + Wayback for vanished planning docs. |
| HathiTrust | API | hathitrust.org | Academic library | Free (some bibliographic; full text limited) | N | production | Academic city books | Med | Search free; full-text often paywalled. |
| Europeana | API | europeana.eu/api | EU cultural heritage | Free, key | N | production | Historical urban photography, archives | High | Useful for narrative briefs. |
| Google Books | API | developers.google.com/books | Book search | Free, key | N | production | Architecture monograph snippets | High | Snippet-only. |
| Crossref | API | api.crossref.org | DOI metadata | Free, no key | N | production | Academic citations | High | |
| Semantic Scholar | API | api.semanticscholar.org | Academic search + citations | Free, optional key | N | production | Urban-planning literature | High | |
| OpenAlex | API | api.openalex.org | Open scholarly graph | CC0, free | N | production | Best-in-class free scholarly search | High | Replaces MAG. |
| arXiv | API | export.arxiv.org/api | Preprints | Free | N | production | Urban-econ research | Med | |
| RePEc / IDEAS | API | ideas.repec.org | Econ working papers | Free | N | production | Property-econ working papers | Med | |
| DOAJ | API | doaj.org/api | Open-access journals | Free | N | production | Filtered OA search | Med | |

### 10.4 Tagging / annotation tools

| Name | Type | URL | What it does | License/cost | Confidence | Notes |
|---|---|---|---|---|---|---|
| iD editor | tool | github.com/openstreetmap/iD | OSM web editor | ISC, free | High | If we ever add tagging back to OSM. |
| JOSM | tool | josm.openstreetmap.de | OSM heavy editor | GPL-2.0 | High | Probably not relevant. |
| MapRoulette | tool | maproulette.org | OSM micro-tasking | MIT | Med | Not relevant v1. |

---

## 11. Gaps — what is *not* free and well-covered

Calling these out so plans 11/13 don't pretend they exist.

| Gap | What's missing | Workaround in v1 | Where to revisit |
|---|---|---|---|
| **Pan-EU listings API (free)** | No vendor offers free, comprehensive, JSON-clean access to listings across GR + CY + PT + ES. | Per-portal Playwright scraping; Apify Actor purchases ad hoc. | Plan 13 (Data Sources) decides scrape architecture. |
| **Free cadastral fabric** | Spain has Catastro (good); Greece's Hellenic Cadastre is partial-coverage and partly paywalled; Cyprus DLS is mostly paid; Portugal's is free but fragmented. | Use Catastro for ES; scrape per-parcel for the other three; rely on OSM where possible. | Plan 13 §cadastre. |
| **Historical sale-prices DB (transaction-level)** | No free pan-EU per-transaction database. Eurostat / ECB give *indices*, not transactions. | Use indices for macro; portal asking-prices for spot; ad-hoc broker confirmations for actual closings. | Plan 13. |
| **Planning-permit feed (machine-readable)** | Issued in PDFs by municipalities; no harmonised feed in any of our four countries. | Per-municipality scraping pipelines, OCR via Surya/Marker/Claude. | Plan 13 + plan 14 (skill: `permit-extract`). |
| **Building-permit forecast / pipeline** | INSPIRE has zoning, not active permits. | Local-press scraping + GDELT + Wikidata projects. | Plan 13. |
| **Owner-of-record across GR/CY/PT/ES** | Privacy-restricted in EU; no general-public API. | Specific lookup via local lawyers (off-platform). | Out of scope for the AI layer. |
| **Mortgage-lending micro-data** | Aggregates only via ECB/national banks. | Aggregate-only suffices for v1. | Macro Researcher (#03). |
| **Notarial-deed corpora** | None public. | Founder/lawyer supplies on a per-deal basis. | Property Forensics (#05). |

---

## 12. Anthropic-aligned MCP marketplaces / discovery

For finding additional MCPs without leaving the curated lane:

| Name | URL | What it is | Confidence | Notes |
|---|---|---|---|---|
| Official MCP Registry | registry.modelcontextprotocol.io | Canonical published-MCP index | High | Use as primary discovery. |
| Anthropic plugin catalogue | claude.com/plugins | Curated plugins for Claude Code | High | Smaller, vetted. |
| PulseMCP | pulsemcp.com | Community catalogue | High | Best-curated community list. |
| Smithery | smithery.ai | Hosted MCP installer | Med | Useful but introduces a third-party install path. |
| Glama | glama.ai/mcp | Catalogue + analytics | Med | |
| mcp.so | mcp.so | Aggregator | Low | Lower quality control. |

---

## 13. Build vs. Buy vs. Wire-up vs. Defer recommendation

Recommendations apply REHunter's working method (master_plan §4): only build when an agent provably hits a wall. **Wire-up = stock MCP/skill suffices. Build = REHunter writes a thin wrapper. Buy = paid product. Defer = not needed in v1.**

### 13.1 Wire-up first (Day-1 stack)

These are the MCPs/skills/APIs that a Claude Code agent should have access to before doing any meaningful research:

1. `filesystem` MCP — wire-up.
2. `fetch` MCP — wire-up.
3. `brave-search` MCP — wire-up (free Brave key).
4. `time` MCP — wire-up.
5. `git` + `github` MCP — wire-up.
6. Anthropic native skills: `pdf`, `xlsx`, `docx`, `data-visualization` — wire-up (built-in).
7. Frankfurter FX (no key) — wire-up via plain `fetch`.
8. Eurostat REST API — wire-up via plain `fetch`.
9. ECB SDMX — wire-up via plain `fetch`.
10. World Bank / IMF / OECD APIs — wire-up via plain `fetch`.
11. GDELT DOC 2.0 — wire-up via plain `fetch`.
12. Wikidata SPARQL — wire-up via plain `fetch`.
13. Wikipedia REST — wire-up via plain `fetch`.
14. OpenAlex / Crossref / Semantic Scholar — wire-up via plain `fetch`.
15. Open-Meteo — wire-up via plain `fetch`.
16. Catastro (ES) — wire-up via plain `fetch`.

### 13.2 Wire-up when first team that needs it spins up

| When team activates | Wire these |
|---|---|
| Property Analyzer (#01) | Playwright MCP, Firecrawl free tier, native PDF skill, Catastro, Open-Meteo |
| Market Scanner (#02) | Playwright, Apify free tier, Spitogatos/Bazaraki/Imovirtual/Fotocasa scrapers, Eurostat HPI |
| Macro Researcher (#03) | ECB, Eurostat, FRED, BIS, OECD, IMF, Frankfurter |
| Forward-Looking (#04) | Wikidata SPARQL, INSPIRE, Copernicus Urban Atlas, GDELT, Sentinel Hub |
| Property Forensics (#05) | Marker / Surya OCR (self-host), Claude PDF, LayoutLM, Catastro |
| Risk Analyst (#06) | Eurostat, ECB, BIS, Open-Meteo (climate risk), ERA5 |
| Sentiment & Catalysts (#07) | GDELT, Reddit API, RSS, Pytrends, Bluesky/Mastodon |
| Calibration (#08) | `sequential-thinking` MCP (optional), Postgres MCP (read), `xlsx` skill |

### 13.3 Build (REHunter ships a thin wrapper)

These are wrappers over things stock MCPs don't cover well:

| Wrapper | Why we build it | Trigger |
|---|---|---|
| `rehunter-listings` MCP (Spitogatos / Bazaraki / Imovirtual / Fotocasa) | Each portal needs login, locale, anti-bot — too thin to share | When Property Analyzer first hits rate-limit on Playwright. |
| `rehunter-cadastre` MCP (multi-country wrapper) | One API surface across Catastro + DGT + DLS + Hellenic Cadastre | When Property Forensics needs unified parcel lookup. |
| `rehunter-permits` skill | Permit PDF → structured JSON | When Forward-Looking is reading 10+ permits/week. |
| `rehunter-investor-brief` skill | Two-tier investor PDF generator (Quarto/Pandoc-based) | When first investor brief gets shipped. |
| `rehunter-channels` skill | Manifest + channel TASK-block formatter | First time a team writes a manifest. |

### 13.4 Buy — paid; not in v1

- Idealista official partner API — buy when revenue justifies (after first 2–3 PT/ES closes).
- AirDNA — buy if STR yield becomes a deal-frequent angle.
- PriceHubble / AVM — buy if we ever offer valuations as a service.
- BrightData / ScrapingBee paid — buy only if our scrapers get blocked at scale.
- Twitter/X paid tier — likely never.

### 13.5 Defer (year 1.5+)

- Workflow engines (Inngest, Temporal, n8n) — defer to plan 19 (OS layer).
- Multi-agent frameworks (LangGraph, CrewAI, AutoGen) — defer; we use Claude Code sessions.
- Common Crawl bulk pipeline — defer (heavy).
- Internet Archive automated harvesting — defer (manual lookup is fine v1).
- Esri ArcGIS — defer (limited free tier; INSPIRE + OSM cover it).

---

## 14. Top-10 "agents-first wins" — work that needs zero MCP build

These are the targets a stock Claude Code agent with `fetch` + `brave-search` + `pdf` skill can already extract value from on Day 1. They honor master_plan §4.1 (agents-first) and §4.2 (build only what's demanded), and they form the fastest path to the first investor brief.

| # | Win | Stack | What the agent can produce |
|---|---|---|---|
| 1 | **Wikidata SPARQL urban-project enumerator** | `fetch` → Wikidata `query.wikidata.org` | "All Q-tagged urban-development projects in Athens / Lisbon / Limassol / Madrid with status, funding, completion year." Becomes a Forward-Looking core query. |
| 2 | **Eurostat / ECB / BIS macro pull for GR/CY/PT/ES** | `fetch` → SDMX/REST endpoints | Quarterly HPI + mortgage rate + HICP + GDP for all four countries, formatted into investor-brief charts via `data-visualization` skill. |
| 3 | **GDELT catalyst stream** | `fetch` → GDELT DOC 2.0 | Last 30 days of multilingual news mentioning a specific FUA + sentiment tone. Drops straight into Sentiment team output. |
| 4 | **Copernicus Urban Atlas neighbourhood profile** | `fetch` → land.copernicus.eu API + `pdf` if needed | "Land-use composition and 2018→2021 change for this 1km square." First-light Forward-Looking output. |
| 5 | **InsideAirbnb + Eurostat STR vs. long-let yield** | `fetch` → InsideAirbnb CSV + Eurostat rents | Spot yield comparison for Athens / Lisbon / Barcelona / Limassol — uses zero scraping. |
| 6 | **Spanish parcel deep-dive via Catastro** | `fetch` → sedecatastro.gob.es | Polygon, area, surface use, year built, last update — all free, no scraping. Property Analyzer Day-1 win. |
| 7 | **OpenAlex / Crossref urban-econ literature scan** | `fetch` → OpenAlex API | "Last 3 years of academic work on Greek tourism real estate" → distilled into one-paragraph briefing point. |
| 8 | **Wikipedia neighbourhood narrative + history** | `fetch` → wikipedia REST + Wikidata | Two-paragraph "what is this neighbourhood" for any FUA in scope. Fills the narrative section of every brief. |
| 9 | **Frankfurter + ECB FX comparator** | `fetch` → frankfurter.dev + ecb.europa.eu | EUR/USD/GBP/CHF anchor + 5-yr stability for buyer-brief context. |
| 10 | **Open-Meteo climate-risk profile** | `fetch` → open-meteo.com | 30-yr historical heat / precipitation / wind for any parcel. Drops into Risk Analyst. |

**Implication.** The first three operational teams (Property Analyzer, Macro Researcher, Forward-Looking) can each produce non-trivial output **before any MCP wrapper or service is written**. This validates the agents-first thesis empirically; only when one of the wins above measurably hits a wall (rate-limit, login, format) does plan 11 or plan 13 mandate that we build.

---

## 15. Open questions

1. Do we accept GPL-3.0 dependencies (Marker, Surya) given REHunter is private internal tooling, not redistributed? If yes, they're free; if we ever productize (plan 20) we'd need to revisit.
2. Apify monthly free credits ($5) sufficient for v1 frequency? Need to model: at ~3 active candidates / week × 4 portals × 1 scrape/wk, what's the credit burn?
3. Idealista partner API request — should we file early (long lead time) or wait until we have a closing PT/ES deal as social proof?
4. Wikidata SPARQL — do we mirror the dump locally for repeat queries, or hit `query.wikidata.org` per-run? Affects plan 11.
5. Do we self-host Nominatim + OSRM + Overpass on Day 1, or rely on public endpoints + accept rate-limit pain until forced?
6. Native Anthropic `memory` MCP vs. our Postgres + vault Philosophy 3 — these compete; need an explicit decision before plan 12 freezes.
7. Sentinel-2 vs. commercial high-res imagery — is 10m sufficient for "is something being built on/near this parcel?" or do we need sub-metre at some point?
8. GDELT — fully sufficient for Team 7, or do we still want NewsAPI/NewsCatcher as orthogonal corroboration?

---

## 16. Document control

| Field | Value |
|---|---|
| Status | Draft v0.1 — Awaiting Slava sign-off |
| Author | Development team (REHunter) |
| Date | 2026-05-07 |
| Supersedes | — |
| Feeds into | Plan 11 (MCP layer), Plan 13 (Data sources), Plan 14 (Skills library), Plan 16 (Build sequence) |
| Constitution reference | master_plan.md v0.5 §3, §4, §11, §12 |
| Approval gate | Slava — sign-off required before any wire-up work begins under §13 |

### Sources used (verified)

- [github.com/modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers)
- [registry.modelcontextprotocol.io](https://registry.modelcontextprotocol.io/)
- [modelcontextprotocol.io/examples](https://modelcontextprotocol.io/examples)
- [claude.com/plugins/playwright](https://claude.com/plugins/playwright)
- [github.com/microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp)
- [pulsemcp.com/servers/firecrawl](https://www.pulsemcp.com/servers/firecrawl)
- [developers.idealista.com/access-request](https://developers.idealista.com/access-request)
- [land.copernicus.eu/en/products/urban-atlas](https://land.copernicus.eu/en/products/urban-atlas)
- [data.ecb.europa.eu/data/data-categories/prices-macroeconomic-and-sectoral-statistics/other-prices-and-costs/property-prices/residential-property-prices](https://data.ecb.europa.eu/data/data-categories/prices-macroeconomic-and-sectoral-statistics/other-prices-and-costs/property-prices/residential-property-prices)
- [ec.europa.eu/eurostat/web/housing-price-statistics](https://ec.europa.eu/eurostat/web/housing-price-statistics)
- [data.bis.org/topics/RPP](https://data.bis.org/topics/RPP)
- [blog.gdeltproject.org/gdelt-doc-2-0-api-debuts/](https://blog.gdeltproject.org/gdelt-doc-2-0-api-debuts/)
- [spitogatos.gr](https://www.spitogatos.gr/en)

URLs not in this list are best-effort canonical homes drawn from existing knowledge and should be verified at wire-up time.

---

*End of plan 14.*
