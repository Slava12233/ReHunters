# 13e — City Books, Architecture, and Narrative Urban Sources

**Version:** 0.1
**Status:** Draft
**Owner:** Slava (founder)
**Last updated:** 2026-05-07
**Parent:** Plan 13 (Data Sources) — narrative / qualitative sibling to 13a/13b/13c (structured-data sources)

---

## 1. What this document is

This is a **research brief on narrative, qualitative, and archival sources** that an HNW-grade real-estate analyst should be able to draw on for any market REHunter covers. It is the qualitative counterpart to plan documents 13a (listing portals), 13b (cadastres / land registries), and 13c (planning-data feeds): where those cover *structured numbers and parcel-level facts*, this document covers everything that lives in **books, archives, journals, professional libraries, government press releases, photo collections, and trade press** — the material that explains *why* a neighbourhood is the way it is, what was promised about it in the past, and what is being announced about it for the future.

The user-facing prompt was deliberately broad: *"city plans, city books, city architecture, future plans about places that will be built — this can be a big factor in real-estate decisions."* That is a correct intuition for HNW work. A €3M villa decision in Lisbon, Limassol, Marbella, or Athens is rarely changed by one more listing-portal scrape. It is changed by:

- A pipeline announcement that the metro is being extended into the neighbourhood three years out.
- A printed monograph documenting that the seafront strip was reclaimed land from the 1960s and has known geotechnical history.
- A municipal photo archive showing the same street in 1925 vs 1985 vs 2010 — useful for explaining trajectory to a buyer.
- A doctoral thesis (in Greek, Spanish, or Portuguese) on the gentrification dynamics of the exact district being considered.
- A developer's investor-relations release scheduling delivery of a 600-unit master-planned community 1.2 km away.

This document catalogues, per category and per country, where to find that material — biased toward **free** sources, **honest** about what is paywalled, and explicitly avoiding any reference to piracy. It does **not** redefine the data-source taxonomy in plan 13 (parent), the manifest or channel schemas (master_plan §7–§8), or the per-team data-source assignments (each Phase B team plan). Where those concerns surface, this document points back.

Final section (§10) maps each source category to **which REHunter team needs it most** (mostly Team 3 Macro, Team 4 Forward-Looking, Team 7 Sentiment), per master_plan §12.

---

## 2. Why narrative sources matter for HNW work

The HNW investor brief is not a spreadsheet. It is a memo with reasoning, citations, and confidence levels (master_plan §3.4). The differentiator versus a conventional finder is depth of context, not speed of listing scraping (which Team 2 does anyway). Narrative sources contribute four things a structured-only pipeline cannot:

1. **Trajectory.** A €1.5M apartment in Athens Kolonaki *today* vs the same apartment in 2010 vs 1995 is three different bets. Books, photo archives, and academic theses make that trajectory legible and quotable.
2. **Forward pipeline.** Government press releases, developer investor-relations pages, and trade-press coverage of pending master-planned developments routinely move neighbourhood-level prices 5–25% over 2–4 years. These signals exist in plain text on public websites — they are not in any structured GIS feed and they are not in any listing portal.
3. **Risk context.** Architectural / urbanism literature documents known structural-typology problems (e.g. Athenian *polikatoikia* concrete-cancer cohorts, Costa del Sol 1970s coastal-build illegality, Algarve high-water-table foundations), heritage-protection regimes, and zoning history that a 1.5%-finder needs to surface to a buyer.
4. **Buyer credibility.** When the buyer's lawyer or family-office analyst pushes back, citing the Repositório Científico de Acesso Aberto de Portugal (RCAAP) or COAM's catálogo is the difference between "trusted advisor" and "agent who Googled".

Narrative sources are therefore **mandatory inputs to the briefing layer**, not optional colour. They land in the Obsidian vault (master_plan §10, Philosophy 3) and are referenced by buyer briefs by stable note links — never copy-pasted as quotations beyond fair-use snippets.

---

## 3. Conventions used in this document

Every source table in this document uses the same column shape:

| Column | Meaning |
|---|---|
| Source | Human-readable name |
| URL | Stable URL of the entry point — usually a search interface or top-level catalogue |
| What it covers | One-line description; geographic / topical scope |
| Language | Primary language(s) of holdings |
| Free / paywalled | Honest assessment — `Free`, `Mostly free`, `Free + paywalled tier`, `Paywalled but previews free`, `Paywalled` |
| Format | What an automated agent gets back: `HTML`, `PDF`, `EPUB`, `IIIF image`, `API`, `OPAC` (online public-access catalogue, search-only), `Mixed` |
| Confidence | REHunter source-confidence rating per master_plan §3.4: `High` (authoritative + verifiable), `Medium` (authoritative but partial / dated), `Low` (useful but unverified or commercial), `Indicative` (signal only, not citable) |
| REHunter use case | Which team(s) this serves and what specific job it does |

Confidence is **about source authority**, not about whether the data is true. A developer press release is `Low` confidence on neighbourhood impact (commercial bias) but `High` confidence on the announcement itself (it's their own statement). Treat the column accordingly.

---

## 4. The "city book" genre — printed monographs and urban biographies

### 4.1 What this category is

A *city book* in the sense used here is a printed monograph — academic, semi-academic, or serious-journalistic — that takes one city as its subject and treats it across multiple dimensions: morphology, social history, architectural typology, planning history, contested neighbourhood narratives. These are the books an HNW analyst should have at least skimmed before quoting a buyer in any market we cover.

The honest assessment: of the four representative titles per city listed below, typically **one or two will be available free** (older titles in Internet Archive, public-domain cut-off ~1929 in the US / ~1955 in the EU under the *life-plus-70* rule, plus author-deposited or library-deposited copies), **one or two will be partially free via Google Books / HathiTrust** (snippet view, sometimes preview), and **one or two will be paywalled** (publisher e-book or used-print only). That is reality. We do not link to piracy.

For each title we provide **where-to-find** as a search-target rather than a deep link, because URLs to specific catalogue records rot and because the book's ISBN is the durable handle.

### 4.2 Representative titles per priority city

#### 4.2.1 Athens, Greece

| Title | Author | Year | Publisher | Why it matters | Where to find |
|---|---|---|---|---|---|
| *Athens: From Classical to Hellenistic Times* | John Travlos / various editions | 1971 (orig.) | Princeton UP | Foundational morphological history of the city's plan; baseline reference | Internet Archive (older edns); academic library OPACs |
| *Modern Athens: The City and the Polikatoikia* | Yannis Aesopos / Yorgos Simeoforidis (eds.) | 2001 | Metapolis | Defines the *polikatoikia* apartment typology that 70%+ of Athens housing stock embodies | Publisher / used market; some chapters via NTUA repository |
| *Athens — Social Atlas* | Maloutas, Spyrellis et al. | 2015 (online) | EKKE / Harokopio | Free online social atlas of Athens by neighbourhood — the closest thing to a structured neighbourhood biography | athenssocialatlas.gr (free, HTML) |
| *Athens: A Cultural and Literary History* | Michael Llewellyn Smith | 2004 | Signal Books | Accessible English-language overview of city's modern transformation | Google Books preview; library OPACs |

#### 4.2.2 Thessaloniki, Greece

| Title | Author | Year | Publisher | Why it matters | Where to find |
|---|---|---|---|---|---|
| *Salonica, City of Ghosts* | Mark Mazower | 2004 | HarperCollins | The standard English-language history; explains the layered Ottoman-Jewish-Greek city that buyers will encounter | Publisher; widely available used; library OPACs |
| *Thessaloniki: A City in Transition 1912–2012* | various, AUTh symposium | 2014 | AUTh / Crete UP | Academic centennial volume on the modern planning of the city | AUTh (Aristotle University) institutional repository (likely free PDFs of chapters) |
| *The Master Plan of Thessaloniki by Hébrard* | Alexandra Yerolympos | 1996 | University Studio Press | Defines the post-1917-fire Hébrard plan that still governs the central grid | Used market; academic library OPACs |
| *Urban Transformations in Post-War Thessaloniki* | various / AUTh planning faculty | 2010s | various | Catch-all for AUTh urban-planning department's monograph series | AUTh institutional repository (free PDFs) |

#### 4.2.3 Limassol, Cyprus

| Title | Author | Year | Publisher | Why it matters | Where to find |
|---|---|---|---|---|---|
| *Limassol: A Town in Transition* | various / Cyprus Research Centre | 2000s | Cyprus Research Centre | One of the few academic surveys of Limassol's late-20th-century transformation | Cyprus Research Centre publications; University of Cyprus library OPAC |
| *The History of Limassol* | Titos Kolotas (and successors) | 2006 | self-published / municipal | Local-historian work, useful for neighbourhood naming and pre-tower-era street fabric | Limassol Municipality Library; UCY OPAC |
| *Cyprus: A Modern History* | William Mallinson | 2005, rev. 2009 | I.B. Tauris | Background on the 1974 division and its real-estate consequences (TRNC properties, displaced-persons claims) | Publisher; library OPACs |
| *Cypriot Modernity in Architecture* | Petros Lapithis et al. | 2010s | various | Documents the post-1960 architectural identity that shaped Limassol's housing stock | UCY / Cyprus University of Technology repositories (free PDFs likely) |

Note: Limassol is under-served in monograph form relative to its current investment importance. Expect to lean heavier on academic theses (§5) and trade press (§6) than on books here.

#### 4.2.4 Paphos, Cyprus

| Title | Author | Year | Publisher | Why it matters | Where to find |
|---|---|---|---|---|---|
| *Paphos: History and Archaeology* | F. G. Maier / V. Karageorghis | 1984 | Leventis Foundation | Standard archaeological-historical reference; matters for any heritage-zone purchase | UCY OPAC; some volumes Internet Archive |
| *Nea Paphos: An Archaeological Guide* | various / Paphos Department of Antiquities | various | Department of Antiquities | Useful for buyers near the UNESCO World Heritage zone (which has hard build constraints) | Department of Antiquities publications page |
| *Paphos District Local Plan — Explanatory Memorandum* | Cyprus Town Planning Dept. | latest revision | Government of Cyprus | The legally binding plan; not a "book" but reads like one and is essential | Department of Town Planning website (free PDF) |
| *Cyprus Tourism and the Built Environment* | various academic | 2010s | various | Documents the Paphos-Coral Bay tourism-led overbuild patterns | CUT / UCY repositories |

#### 4.2.5 Lisbon, Portugal

| Title | Author | Year | Publisher | Why it matters | Where to find |
|---|---|---|---|---|---|
| *Lisboa, Cidade Triste e Alegre* | Victor Palla / Costa Martins | 1959 (rev. 2009) | various | The classic photo-essay of mid-century Lisbon; anchors any "before" comparison | Used market; some libraries |
| *Lisboa: O Plano da Baixa Hoje* | various / CML | 2000s | Câmara Municipal de Lisboa | Documents the Pombaline-grid plan of central Lisbon; matters for any Baixa / Chiado purchase | CML publications; sometimes free PDF |
| *Lisbon: War in the Shadows of the City of Light* | Neill Lochery | 2011 | PublicAffairs | English-language WW2-era social history; useful background for older-stock provenance questions | Publisher; widely available |
| *Atlas Histórico de Lisboa* | various / CML | various | Câmara Municipal de Lisboa | Cartographic history of the city block by block | CML; sometimes free via Lisboa Aberta open-data portal |

#### 4.2.6 Porto, Portugal

| Title | Author | Year | Publisher | Why it matters | Where to find |
|---|---|---|---|---|---|
| *Porto Património Mundial* | various / CMP | 2000s+ | Câmara Municipal do Porto | Documentation of the UNESCO core; mandatory reading before any Ribeira/Baixa purchase | CMP publications page |
| *Siza: The Function of Beauty* | Kenneth Frampton (on Álvaro Siza) | 2009 | Phaidon | Architectural-typology context for one of Porto's defining living architects | Publisher; library OPACs |
| *Porto: A Cidade na História* | various academic | 2010s | FAUP / U. Porto | Faculty-of-Architecture-Porto institutional histories | FAUP repository (free PDFs likely) |
| *Atlas Social do Porto* | various / U. Porto | 2010s | U. Porto | Neighbourhood-level social atlas analogue to Athens Social Atlas | U. Porto repositories |

#### 4.2.7 Algarve (region)

| Title | Author | Year | Publisher | Why it matters | Where to find |
|---|---|---|---|---|---|
| *Algarve: História, Cultura e Turismo* | various / U. Algarve | 2000s+ | U. Algarve | Standard regional-history reference series | U. Algarve repository (free PDFs) |
| *The Algarve: A Portrait* | David Wright / Pat Wright | 1985, rev. | various | English-language regional portrait useful for buyer-facing narrative | Used market |
| *Costa Vicentina e Sudoeste Alentejano* | various / ICNF | various | ICNF Portugal | Documents the protected-coast regime that constrains all Western Algarve coastal build | ICNF website (free PDFs) |
| *PROT-Algarve* | Government of Portugal | latest revision | CCDR-Algarve | Regional spatial-development plan; not a book but read like one | CCDR-Algarve website (free PDF) |

#### 4.2.8 Madrid, Spain

| Title | Author | Year | Publisher | Why it matters | Where to find |
|---|---|---|---|---|---|
| *Madrid: The History* | Jules Stewart | 2012 | I.B. Tauris | English-language general history | Publisher; library OPACs |
| *Madrid: Atlas histórico de la ciudad* | various / Lunwerg | 1995 onward | Lunwerg / Fundación Caja Madrid | Cartographic / pictorial history of the city | Used market; library OPACs |
| *La Construcción Histórica de Madrid* | various / COAM | 2000s+ | COAM | Architectural-typology reference from the Madrid Architects Chamber | COAM library (catalogue free; some PDFs) |
| *Madrid Río* | West 8 / Burgos & Garrido | 2011 | various | Documents the largest urban-renewal project of recent Madrid history | Publisher; some material on West 8's site |

#### 4.2.9 Barcelona, Spain

| Title | Author | Year | Publisher | Why it matters | Where to find |
|---|---|---|---|---|---|
| *Barcelona* | Robert Hughes | 1992 | Knopf | The English-language standard; deeply opinionated but essential | Widely available used; some library OPACs |
| *Cerdá: Urbs i Territori* | various / Generalitat | 1996 onward | Electa / Generalitat | The reference work on the Eixample plan that shapes 60% of central Barcelona | Library OPACs; partial free chapters |
| *Barcelona, the Great Enchantress* | Robert Hughes | 2004 | National Geographic | Shorter, more accessible companion to the 1992 work | Publisher; widely available |
| *Modelo Barcelona* | Jordi Borja et al. | 1990s onward | various | Critical literature on the much-cited Barcelona-model of urban regeneration | UPF / UB repositories (some free) |

#### 4.2.10 Marbella / Costa del Sol

| Title | Author | Year | Publisher | Why it matters | Where to find |
|---|---|---|---|---|---|
| *Marbella: An Authorized Biography* | various local historians | 2000s | local | Local-historian work documenting the post-Hohenlohe transformation | Marbella municipal libraries |
| *Costa del Sol: Sociology of a Tourist Region* | various academic | 1990s+ | Universidad de Málaga | UMA-published academic context on the tourist-led-build phenomenon | UMA repository (free PDFs) |
| *La Burbuja Inmobiliaria Española* | José Manuel Naredo et al. | 2008+ | various | Standard reference on the 1998–2008 build boom that produced the Costa stock | Spanish academic publishers; partial free |
| *Operación Malaya: Documentación Judicial* | Spanish judiciary | 2006+ | public domain | The Marbella-corruption case files; mandatory background for older-stock title-risk assessment | BOE / judicial archives (free) |

#### 4.2.11 Mallorca

| Title | Author | Year | Publisher | Why it matters | Where to find |
|---|---|---|---|---|---|
| *Història de Mallorca* | various / Editorial Moll | 1980s+ | Editorial Moll | The standard multivolume Mallorcan history | Library OPACs; used market |
| *Arquitectura Modernista a Mallorca* | various / COAIB | 2000s | COAIB | Modernist-period architectural typology — matters for Palma centro purchases | COAIB library |
| *Mallorca: Sociedad y Territorio* | various / UIB | 2000s+ | Universitat de les Illes Balears | UIB academic series on island-society dynamics | UIB repository (free PDFs) |
| *Llei d'Espais Naturals — Comentaris* | various / Govern Balear | various | Govern Balear | Environmental-protection regime that constrains every coastal Mallorca purchase | Govern Balear (free PDFs) |

#### 4.2.12 Ibiza

| Title | Author | Year | Publisher | Why it matters | Where to find |
|---|---|---|---|---|---|
| *Ibiza: La Memòria d'una Illa* | various / Consell d'Eivissa | 2000s | Consell d'Eivissa | Regional-government-published cultural history | Consell d'Eivissa publications |
| *Eivissa Patrimoni de la Humanitat* | various / Consell d'Eivissa | 2000s | Consell d'Eivissa | UNESCO-zone documentation; mandatory for Dalt Vila purchases | Consell d'Eivissa (free PDFs likely) |
| *Història d'Eivissa i Formentera* | various academic | 1990s+ | various | Standard regional history series | UIB repository |
| *Pla Territorial Insular d'Eivissa* | Consell d'Eivissa | latest revision | Consell d'Eivissa | The legally binding island plan; constrains every rural-finca purchase | Consell d'Eivissa (free PDF) |

### 4.3 Reading-radius beyond the priority cities

The 12 cities in §4.2 are REHunter's priority markets. A working analyst will frequently get questions about adjacent and secondary markets. The honest minimum-radius coverage:

| Adjacent / secondary market | One must-know reference | Reason |
|---|---|---|
| Crete (Heraklion / Chania) | *A History of Crete* — Theocharis Detorakis (1994, Crete UP) | Active HNW villa market on the north coast and Akrotiri peninsula |
| Halkidiki | AUTh planning-faculty monograph series | Sani/Ikos hospitality footprint dominates here; HNW villa market follows |
| Mykonos / Santorini | various Cycladic-architecture monographs (UCY / NTUA) | The trophy-island markets; thin academic coverage but architectural-typology guides matter for build-restriction questions |
| Larnaca (Cyprus) | Cyprus Research Centre publications | Secondary Cypriot market post-airport-expansion announcements |
| Cascais / Estoril (Portugal) | FAUL theses on "Linha de Cascais" | Lisbon-line HNW market |
| Comporta (Portugal) | Vanguard Properties + Amorim project briefings | The trophy enclave; thin published material, heavy on commercial PR |
| Sevilla / Granada (Spain) | COAS publications + UGR repository | Secondary Andalucía cities |
| Valencia (Spain) | UPV institutional repository | Rising HNW-segment market with major regen plans |
| Sotogrande (Cádiz) | local-historian + COA-Cádiz material | Trophy enclave south of Marbella |
| Menorca | UIB repository | Smaller / more-protected sibling to Mallorca |

These do not earn full §4.2 treatment in v1 but should be on the analyst's radar.

### 4.4 Honest take on the city-book layer

Of the ~48 representative titles above, a realistic split is:

- ~15 fully free PDFs (mostly the academic-faculty and government-published material).
- ~10 partial-preview free (Google Books, JSTOR partial, HathiTrust limited).
- ~23 paywalled to publisher or used-print — but the **bibliographic record** (author, title, year, ISBN, abstract) is virtually always free via library OPACs and is enough for an analyst to know whether to acquire a copy.

REHunter's stance: we acquire selectively, not exhaustively. The Property Forensics team (Team 5) and Macro Researcher team (Team 3) each maintain a small physical / e-book reference shelf for each priority country. The vault then holds **summary notes** of what's in those references, with stable links — never long quotations.

---

### 4.5 Provenance-chain discipline for city-book material

When an analyst extracts a claim from a city book and writes it into a vault note or buyer brief, the provenance chain must be reconstructible. Minimum metadata captured per claim:

| Field | Example | Required? |
|---|---|---|
| Title | *Salonica, City of Ghosts* | Required |
| Author | Mark Mazower | Required |
| Year of edition consulted | 2004 (HarperCollins first edition) | Required |
| Page reference | p. 247 | Required for direct quotation; recommended for paraphrase |
| ISBN of edition consulted | 978-0007120222 | Required |
| Where consulted | "personal copy, Slava library" / "U. Athens OPAC scan" / "Internet Archive borrow" | Required for legal-defensibility audit |
| Confidence | High (Mazower is canonical), Medium (local-historian self-published), etc. | Required |
| Date of consultation | 2026-05-07 | Required |

This metadata template is the city-book-specific extension of the general vault-note frontmatter (master_plan §10). It is captured once per source, not per claim, and the source note is then linked from each claim that uses it.

---

## 5. Architectural and urbanism digital archives — free

These are the universal, multi-country, free archives that sit upstream of every country-specific source in the rest of this document. Stock Claude `WebFetch` + `WebSearch` reach all of them; per-archive scrapers are not needed in v1 (master_plan §4.1 — agents-first).

| Source | URL | What it covers | Language | Free / paywalled | Format | Confidence | REHunter use case |
|---|---|---|---|---|---|---|---|
| Internet Archive | https://archive.org | Out-of-copyright books, periodicals, maps, web-archive (Wayback) | Multilingual | Free | PDF / EPUB / IIIF | High | Older-than-1955 monographs on any priority city; periodicals; Wayback for stale gov-page recovery |
| HathiTrust Digital Library | https://www.hathitrust.org | Scanned holdings of major US research libraries | Multilingual | Free for public-domain; partial-page for in-copyright | PDF / search-only | High | Authoritative scans of academic monographs; full-text search across millions of titles |
| Europeana | https://www.europeana.eu | Aggregated European cultural-heritage items: photos, plans, postcards, prints | Multilingual | Free | IIIF images / HTML / mixed | High | Historical neighbourhood photos and plans, especially for Iberian and Greek cities |
| Digital Public Library of America (DPLA) | https://dp.la | US-aggregated cultural heritage; some European-diaspora holdings | English-dominant | Free | IIIF / HTML | Medium | Diaspora-archive coverage of Greek-American and Portuguese-American material referencing home-country places |
| Wellcome Collection | https://wellcomecollection.org | Health / social-history images and documents | English-dominant | Free (most) | IIIF / HTML | Medium | Public-health-history context for some neighbourhoods; secondary use case |
| Getty Open Content | https://www.getty.edu/about/what-we-do/open-content-program | Free high-resolution Getty images | Multilingual | Free | High-res image | High | Architectural-photography reference for buyer-facing presentation; properly licensed |
| Old Maps Online | https://www.oldmapsonline.org | Aggregator of historical maps from world libraries, geo-located | Multilingual | Free (search) | IIIF (links to host) | High | Geo-aware historical-map lookup for any specific Athens / Lisbon / etc. address |
| David Rumsey Map Collection | https://www.davidrumsey.com | Curated historical-map collection, very strong on 18C–20C city plans | Multilingual | Free | IIIF / high-res | High | Pre-modern plan trajectory of any priority city |
| Wikipedia + Wikimedia Commons | https://en.wikipedia.org + commons.wikimedia.org | Encyclopaedia entries + free media; every named neighbourhood has an article | Multilingual | Free | HTML + media | Medium | First-pass neighbourhood briefing; richly cited so used as launchpad to primary sources |
| JSTOR Open Content | https://www.jstor.org/open | Open-access subset of JSTOR (papers + some books) | English-dominant | Free | PDF / HTML | High | Peer-reviewed urban-studies articles on Mediterranean cities |
| Project MUSE Open Access | https://muse.jhu.edu/search?action=search&t=open_access:true | Open-access humanities/social-science books and journals | English-dominant | Free | PDF / HTML | High | Open-access urban-history monographs |
| Directory of Open Access Journals (DOAJ) | https://doaj.org | Index of fully-OA peer-reviewed journals | Multilingual | Free | links to publishers | High | Iberian + Greek urban-studies journal discovery |
| SciELO | https://scielo.org | Latin-American + Iberian OA journal aggregator | Spanish / Portuguese / English | Free | PDF / HTML | High | The single best entry point for free Iberian academic urbanism |
| Internet Archive Scholar | https://scholar.archive.org | OA-paper index built on top of Internet Archive | Multilingual | Free | PDF / HTML | Medium | Fallback discovery for greylit and academic preprints |

**Honest assessment of this layer.** Internet Archive, Europeana, Old Maps Online, and SciELO are individually load-bearing. HathiTrust, JSTOR Open, Project MUSE OA, and DOAJ each give partial coverage that compounds. Wikipedia is the most-used and least-citable — agents should use it as a navigator to primary sources, never as a citation in a buyer brief.

### 5.1 Per-archive practical notes

| Archive | Practical note for the analyst |
|---|---|
| Internet Archive | Borrowable books require a free account; lending is 14-day. Wayback for stale gov-page recovery — every gov URL we save in a vault note should also have its Wayback snapshot URL recorded |
| HathiTrust | In-copyright works are search-only for non-affiliated users; full PDF download requires US-research-university affiliation. Treat as a search index unless we partner with such an institution |
| Europeana | Browse-friendly, but licensing varies per item — always check the per-item rights statement before reusing imagery in a buyer brief. CC-licensed and public-domain are safe; "Rights reserved" is not |
| Old Maps Online | Search interface only — clicks through to the hosting library's IIIF viewer. Means citation must point to the host library, not to Old Maps Online itself |
| David Rumsey | Strong on US and UK city plans, thinner on Greek/Iberian. Use as a complement to Old Maps Online, not a substitute |
| Wikipedia | Excellent reference list at the bottom of any well-edited article — that's the actual asset. Use the article to find the primary sources, then cite the primary sources |
| JSTOR Open | A small fraction of JSTOR's total holdings. Most JSTOR is paywalled; many universities offer alumni access — worth checking |
| Project MUSE OA | Strong on humanities; weaker on planning per se. Use for cultural-history context |
| DOAJ | Discovery only — clicks through to publisher. Useful as a meta-finder for OA journals |
| SciELO | The single best free aggregator for Iberian-academic urbanism. Strong-confidence search target for any Portuguese or Spanish urban-studies question |
| IA Scholar | Good fallback when Google Scholar returns paywalled-only results |

---

## 6. Per-country academic urban-planning faculty databases

These are the institutional repositories of architecture / urban-planning / civil-engineering faculties in each priority country. They are the largest source of free, peer-reviewed, country-specific urban material in existence. Most are based on DSpace or similar OAI-PMH-compliant platforms, which means stock `WebFetch` works and bulk export via OAI is possible if needed (deferred to plan 13c).

### 6.1 Greece

| Source | URL | What it covers | Language | Free / paywalled | Format | Confidence | REHunter use case |
|---|---|---|---|---|---|---|---|
| NTUA (National Technical University of Athens) DSpace | https://dspace.lib.ntua.gr | NTUA theses + faculty publications across architecture, planning, civil engineering | Greek (mostly), English (some) | Free | PDF | High | Definitive Athens-region urban-planning literature; doctoral theses on individual neighbourhoods |
| AUTh (Aristotle U. of Thessaloniki) repository | http://ikee.lib.auth.gr | AUTh theses + faculty publications | Greek (mostly), English (some) | Free | PDF | High | Northern-Greece + Thessaloniki coverage |
| University of Patras Nemertes | https://nemertes.library.upatras.gr | UPatras theses | Greek / English | Free | PDF | Medium | Western-Peloponnese coverage; Patras itself |
| University of Thessaly IR | http://ir.lib.uth.gr | UTh theses | Greek / English | Free | PDF | Medium | Volos / Larissa / central-Greece coverage |
| EKT (National Documentation Centre) | https://www.ekt.gr | National aggregator of Greek doctoral theses | Greek | Free | PDF / metadata | High | Cross-institution thesis search — the single best Greek-academic entry point |
| TEE (Technical Chamber of Greece) library | https://web.tee.gr | TEE library catalogue + selected publications | Greek | Mostly free | OPAC / some PDF | High | Professional architecture / engineering literature; building-code context |

### 6.2 Cyprus

| Source | URL | What it covers | Language | Free / paywalled | Format | Confidence | REHunter use case |
|---|---|---|---|---|---|---|---|
| University of Cyprus Lekythos repository | https://lekythos.library.ucy.ac.cy | UCY theses + faculty publications | Greek / English | Free | PDF | High | Primary academic source for all of Cyprus |
| Cyprus University of Technology Ktisis | https://ktisis.cut.ac.cy | CUT theses + faculty publications | Greek / English | Free | PDF | High | Strong on Limassol-region material (CUT is in Limassol) |
| University of Nicosia repository | https://www.unic.ac.cy/library | UNic publications | Greek / English | Mixed | OPAC + some PDF | Medium | Private-university coverage; complements UCY |
| ETEK (Cyprus Scientific and Technical Chamber) | https://www.etek.org.cy | ETEK publications and library | Greek / English | Mostly free | OPAC + PDF | High | Professional architecture / engineering body for Cyprus; building-code and practice context |
| Department of Town Planning publications | https://www.moi.gov.cy/tph | Government publications on island-wide plans | Greek / English | Free | PDF | High | The legally binding Local Plans — every priority area has one |

### 6.3 Portugal

| Source | URL | What it covers | Language | Free / paywalled | Format | Confidence | REHunter use case |
|---|---|---|---|---|---|---|---|
| RCAAP (Repositório Científico de Acesso Aberto de Portugal) | https://www.rcaap.pt | Aggregates ALL Portuguese university repositories — theses, articles, working papers | Portuguese / English | Free | PDF | High | The single best Portuguese-academic entry point. If it exists in a Portuguese university, it is in RCAAP. |
| FAUP (Faculdade de Arquitectura U. Porto) repository | https://repositorio-aberto.up.pt | FAUP theses + faculty work | Portuguese / English | Free | PDF | High | Porto + northern Portugal architectural-typology coverage |
| FAUL (Faculdade de Arquitectura U. Lisboa) repository | https://www.repository.utl.pt | FAUL theses + faculty work | Portuguese / English | Free | PDF | High | Lisbon-region architectural and planning literature |
| ISCTE-IUL repository | https://repositorio.iscte-iul.pt | ISCTE social-science + urban-studies output | Portuguese / English | Free | PDF | High | Sociological-urban-studies dimension; gentrification and tourism studies |
| U. Algarve repository (Sapientia) | https://sapientia.ualg.pt | UAlg theses + faculty work | Portuguese / English | Free | PDF | High | Algarve-specific coverage |
| Ordem dos Arquitectos | https://www.arquitectos.pt | Portuguese architects' professional body | Portuguese | Mixed | OPAC + some PDF | High | Professional-body library; competition records; practice context |

### 6.4 Spain

| Source | URL | What it covers | Language | Free / paywalled | Format | Confidence | REHunter use case |
|---|---|---|---|---|---|---|---|
| TDX (Tesis Doctorales en Xarxa) | https://www.tdx.cat | Catalan-led aggregator of Spanish doctoral theses across disciplines | Catalan / Spanish / English | Free | PDF | High | The single best Catalan / Barcelona-region thesis entry point |
| Dialnet | https://dialnet.unirioja.es | Spanish-academic article + thesis index, hosted by U. La Rioja | Spanish / English / Catalan | Mostly free (search always free; full-text mixed) | PDF / OPAC | High | National-coverage academic article search; the canonical Spanish-academic finding aid |
| RECOLECTA | https://recolecta.fecyt.es | Spanish national OA-repository aggregator | Spanish / English / regional | Free | PDF | High | Cross-institution OA-output discovery |
| TESEO (Ministerio de Universidades thesis registry) | https://www.educacion.gob.es/teseo | Registry of all Spanish doctoral theses | Spanish | Free (metadata always; full-text varies) | PDF / metadata | Medium | Authoritative thesis-existence check |
| ETSAM (UPM Madrid Architecture School) repository (Archivo Digital UPM) | https://oa.upm.es | ETSAM theses + UPM-wide architecture/planning output | Spanish / English | Free | PDF | High | Madrid-region architectural and planning literature |
| ETSAB (UPC Barcelona Architecture School) UPCommons | https://upcommons.upc.edu | ETSAB theses + UPC-wide architecture/planning output | Catalan / Spanish / English | Free | PDF | High | Barcelona-region architectural and planning literature |
| Universidad de Málaga repository (RIUMA) | https://riuma.uma.es | UMA theses + faculty work | Spanish / English | Free | PDF | High | Costa del Sol / Andalucía coverage |
| Universitat de les Illes Balears repository | https://dspace.uib.es | UIB theses + faculty work | Catalan / Spanish / English | Free | PDF | High | Mallorca / Ibiza / Menorca coverage |

---

## 7. Architectural professional bodies' libraries and archives

The chambers / colleges of architects in each priority country maintain libraries with professional-grade holdings — competition entries, practice manuals, building-code commentaries, monographs on built projects. Catalogues are nearly always free; full-text varies.

| Source | URL | What it covers | Language | Free / paywalled | Format | Confidence | REHunter use case |
|---|---|---|---|---|---|---|---|
| TEE (Technical Chamber of Greece) | https://web.tee.gr | All-engineer chamber, includes architects; library + publications | Greek | Mostly free (OPAC); some PDFs | OPAC / PDF | High | Greek building-code commentary; competition records |
| SADAS-PEA (Hellenic Association of Architects) | https://www.sadas-pea.gr | Architects'-only association | Greek | Mixed | HTML / PDF | Medium | Greek architectural-profession news; awards |
| ETEK (Cyprus Scientific and Technical Chamber) | https://www.etek.org.cy | Cypriot all-engineer chamber including architects | Greek / English | Mostly free | OPAC / PDF | High | Cypriot building-code context |
| Cyprus Architects Association | https://www.architecture.org.cy | Architects'-only body | Greek / English | Mixed | HTML | Medium | Cypriot competition records |
| Ordem dos Arquitectos | https://www.arquitectos.pt | Portuguese architects' chamber | Portuguese | Mostly free | OPAC + PDF | High | Portuguese practice / competition / regulation |
| OASRS (Ordem dos Arquitectos — Secção Regional Sul) | https://www.arquitectos.pt | South-Portugal regional section, covers Lisbon and Algarve | Portuguese | Mostly free | OPAC + PDF | High | Lisbon / Algarve regional architectural context |
| OASRN (Ordem dos Arquitectos — Secção Regional Norte) | https://www.oasrn.org | North-Portugal regional section, covers Porto | Portuguese | Mostly free | OPAC + PDF | High | Porto regional architectural context |
| COAM (Colegio Oficial de Arquitectos de Madrid) | https://www.coam.org | Madrid architects' college, with extensive catálogo | Spanish | Mostly free | OPAC + PDF | High | Madrid architectural records; the most digitised Spanish chamber |
| COAC (Col·legi d'Arquitectes de Catalunya) | https://www.arquitectes.cat | Catalan architects' college; Barcelona-centric | Catalan / Spanish | Mostly free | OPAC + PDF | High | Barcelona architectural records and publications |
| COAS (Colegio Oficial de Arquitectos de Sevilla) | https://www.coasevilla.org | Andalucía architects | Spanish | Mostly free | OPAC | High | Sevilla / western Andalucía architectural context |
| COAMÁLAGA | https://www.coamalaga.es | Málaga / Costa-del-Sol architects | Spanish | Mostly free | OPAC | High | Costa del Sol architectural records |
| COAIB (Col·legi d'Arquitectes de les Illes Balears) | https://www.coaib.es | Balearic Islands architects | Catalan / Spanish | Mostly free | OPAC | High | Mallorca / Ibiza architectural records |

---

## 8. Future-build / pipeline announcement sources

This is the section that most directly answers the user's *"future plans about places that will be built — this can be a big factor in real-estate decisions"*. These sources publish — usually on a weekly cadence — announcements of pending master-planned developments, infrastructure pipelines, regulatory changes, and major-developer milestones. They are the **highest-frequency input** in this document and the most important source for Team 4 (Forward-Looking Intelligence) per master_plan §12.

### 8.1 Government press / official-gazette feeds

| Source | URL | What it covers | Language | Free / paywalled | Format | Confidence | REHunter use case |
|---|---|---|---|---|---|---|---|
| Diavgeia (Greece — government transparency portal) | https://diavgeia.gov.gr | All Greek government decisions, by law | Greek | Free | HTML / PDF / API-ish | High | Permits, public-procurement of infrastructure, planning decisions — every Greek government act in machine-readable form |
| ET (Ephimeris tis Kyverniseos — Greek Government Gazette) | http://www.et.gr | Greek official gazette | Greek | Free | PDF | High | Statute-level changes (zoning regimes, tax law) |
| Cyprus Government Gazette | http://www.mof.gov.cy/gpo | Cypriot official gazette | Greek / English | Free | PDF | High | Cypriot statute / regulation changes |
| DR (Diário da República — Portugal) | https://dre.pt | Portuguese official gazette | Portuguese | Free | HTML / PDF / API | High | Portuguese statute / regulation changes; PDM (master plan) approvals |
| BOE (Boletín Oficial del Estado — Spain national) | https://www.boe.es | Spanish national gazette | Spanish | Free | HTML / PDF / API | High | Spanish national-level statute changes |
| BOJA (Andalucía official gazette) | https://www.juntadeandalucia.es/boja | Andalucía regional gazette | Spanish | Free | HTML / PDF | High | Marbella / Costa del Sol regional rule changes |
| BOCM (Madrid official gazette) | https://www.bocm.es | Madrid Community gazette | Spanish | Free | HTML / PDF | High | Madrid regional / city zoning changes |
| DOGC (Catalunya official gazette) | https://dogc.gencat.cat | Catalunya gazette | Catalan / Spanish | Free | HTML / PDF | High | Barcelona / Catalunya regional changes |
| BOIB (Illes Balears gazette) | https://www.caib.es/eboibfront | Balearics gazette | Catalan / Spanish | Free | HTML / PDF | High | Mallorca / Ibiza regional changes |

### 8.2 Real-estate trade press

| Source | URL | What it covers | Language | Free / paywalled | Format | Confidence | REHunter use case |
|---|---|---|---|---|---|---|---|
| eKathimerini Real Estate | https://www.ekathimerini.com | Greek-paper-of-record English edition; real-estate vertical | English | Free + soft paywall | HTML | Medium | English-language Greek-market reporting; major-deal coverage |
| Kathimerini (Greek edition) | https://www.kathimerini.gr | Greek paper of record | Greek | Free + soft paywall | HTML | Medium | Greek-language real-estate coverage; deeper than English edition |
| Idealista News | https://www.idealista.com/news | News arm of Spain's largest portal; Spain + Portugal | Spanish / Portuguese | Free | HTML | Medium | Daily real-estate news, large reach into Iberia |
| Brainsre.news | https://brainsre.news | Spanish institutional-real-estate trade press | Spanish / English | Free + paid tier | HTML | Medium | Institutional-deal coverage in Spain — closer to investor-grade |
| Diário Imobiliário | https://www.diarioimobiliario.pt | Portuguese real-estate trade press | Portuguese | Free + soft paywall | HTML | Medium | Portuguese institutional-deal news |
| Idealista/news Portugal | https://www.idealista.pt/news | Portuguese arm of Idealista News | Portuguese | Free | HTML | Medium | Portuguese-market daily news |
| Cyprus Mail real-estate section | https://cyprus-mail.com | English-language Cypriot daily | English | Free + soft paywall | HTML | Medium | English-language Cyprus market coverage |
| Cyprus Property News | https://www.news.cyprus-property-buyers.com | Cyprus-real-estate-focused outlet | English | Free | HTML | Low-Medium | Specifically on Cyprus property market; commercial bias to flag |
| Phileleftheros real estate | https://www.philenews.com | Cypriot Greek-language daily | Greek | Free + soft paywall | HTML | Medium | Greek-language Cyprus coverage |
| EjePrime | https://www.ejeprime.com | Spanish institutional-real-estate trade press | Spanish | Free + paid tier | HTML | Medium | Complement to Brainsre.news |
| Expansión Inmobiliario | https://www.expansion.com/inmobiliario.html | Business-paper real-estate vertical, Spain | Spanish | Soft paywall | HTML | Medium | National-scale Spanish institutional coverage |
| Idealista Data | https://www.idealista.com/datos | Idealista's free-data publication arm | Spanish / Portuguese | Free | HTML / PDF | High | Quarterly market reports — already covered in plan 13a but worth noting here too |

### 8.3 Major-developer investor-relations and news pages

| Source | URL | What it covers | Language | Free / paywalled | Format | Confidence | REHunter use case |
|---|---|---|---|---|---|---|---|
| Lamda Development | https://www.lamdadev.com/en/investor-relations | Operator of the Hellinikon master plan, Greece's largest urban project | English / Greek | Free | HTML / PDF | High (on own announcements) | Hellinikon and other Lamda projects directly; affects all S-Athens valuations |
| Sani/Ikos Group | https://saniikosgroup.com | Major Greek hospitality developer | English | Free | HTML / PDF | Medium | Hospitality pipeline informs surrounding-area valuations |
| Grivalia / Prodea | https://www.prodea.gr | Major Greek REIT | Greek / English | Free | HTML / PDF | High (own filings) | Greek institutional-real-estate pipeline |
| Pafilia | https://www.pafilia.com | Major Cypriot developer (Minthis, etc.) | English / Greek | Free | HTML | Medium | Cypriot pipeline announcements |
| Aristo Developers | https://www.aristodevelopers.com | Major Cypriot developer | English / Greek | Free | HTML | Medium | Cypriot pipeline announcements |
| Cybarco | https://www.cybarco.com | Cypriot developer (Limassol Marina, etc.) | English / Greek | Free | HTML | Medium | Limassol pipeline |
| Vanguard Properties | https://www.vanguardproperties.pt | Major Portuguese (Lisbon/Algarve) developer | Portuguese / English | Free | HTML | Medium | Portuguese HNW-segment pipeline |
| Sonae Sierra | https://www.sonaesierra.com | Major Iberian commercial-real-estate operator | Portuguese / English | Free | HTML / PDF | High (own filings) | Iberian commercial pipeline |
| Grupo Lar | https://www.grupolar.com | Major Spanish residential developer | Spanish / English | Free | HTML / PDF | High (own filings) | Spanish residential pipeline |
| Neinor Homes | https://www.neinorhomes.com/en/investors | Listed Spanish residential developer | Spanish / English | Free | HTML / PDF | High (own filings) | Spanish residential pipeline; listed-company disclosures = better-quality forward signal |
| Aedas Homes | https://www.aedashomes.com/en/investors | Listed Spanish residential developer | Spanish / English | Free | HTML / PDF | High (own filings) | Spanish residential pipeline; listed-company disclosures |
| Metrovacesa | https://www.metrovacesa.com | Listed Spanish developer | Spanish / English | Free | HTML / PDF | High (own filings) | Spanish residential pipeline |

### 8.4 International press

| Source | URL | What it covers | Language | Free / paywalled | Format | Confidence | REHunter use case |
|---|---|---|---|---|---|---|---|
| FT House & Home | https://www.ft.com/house-home | FT property vertical, often covers Med-HNW market | English | Paywalled (some free) | HTML | Medium | Buyer-side intelligence — what HNW investors are reading |
| NYT International Real Estate | https://www.nytimes.com/section/realestate | NYT international-property coverage | English | Paywalled (some free) | HTML | Medium | US-buyer-side intelligence |
| Mansion Global | https://www.mansionglobal.com | Dow-Jones HNW-real-estate vertical | English | Mostly free | HTML | Medium | HNW-segment narrative; pipeline + lifestyle |
| Bloomberg CityLab | https://www.bloomberg.com/citylab | Urbanism-focused vertical | English | Paywalled (some free) | HTML | Medium | Macro-urbanism context; not deal-pipeline |
| The Economist (Europe / Briefing) | https://www.economist.com | Macro coverage including real-estate themes | English | Paywalled | HTML | Medium | Macro context for buyer briefs |
| Reuters Real Estate | https://www.reuters.com/business/real-estate | Wire-service real-estate coverage | English | Free | HTML | High | Authoritative wire reporting; deal announcements |

### 8.5 Conference / industry-event output

| Source | URL | What it covers | Language | Free / paywalled | Format | Confidence | REHunter use case |
|---|---|---|---|---|---|---|---|
| MIPIM (Cannes — March) | https://www.mipim.com | Premier European real-estate conference; Iberia + Greece always represented | English | Free (news) + paid attendance | HTML / PDF | Medium | Annual deal-pipeline signal; major announcements timed to MIPIM |
| Expo Real (Munich — October) | https://www.exporeal.net | German-led but pan-European; pipeline announcements | English / German | Free (news) + paid attendance | HTML / PDF | Medium | Second annual deal-pipeline signal |
| ULI Europe events | https://europe.uli.org | Urban Land Institute Europe (think-tank events) | English | Mixed | HTML / PDF | Medium | Institutional-investor-grade context |
| RICS conferences | https://www.rics.org | Royal Institution of Chartered Surveyors events | English | Mixed | HTML / PDF | Medium | Profession-side perspective |
| Barcelona Meeting Point | https://www.bmpsa.com | Barcelona's annual real-estate fair | Spanish / English | Free (news) | HTML | Medium | Catalunya-specific pipeline signal |
| SIMA (Salón Inmobiliario de Madrid) | https://www.simaexpo.com | Madrid's annual real-estate fair | Spanish | Free (news) | HTML | Medium | Madrid-specific pipeline signal |
| Portugal Real Estate Summit | https://portugalrealestatesummit.com | Annual Portuguese-market summit | English / Portuguese | Free (news) | HTML | Medium | Portugal pipeline signal |

### 8.6 LinkedIn

LinkedIn deserves its own row because it is, empirically, one of the highest-velocity sources of pipeline information. Mid-tier and HNW-segment developers in all four priority countries routinely post project milestones (groundbreaking, topping-out, sales launch, completion) on LinkedIn before press pickup — sometimes by weeks. Key-person follows on relevant developer CEOs, brokerage heads, and architecture-firm principals produce a continuous low-effort feed.

| Source | URL | What it covers | Language | Free / paywalled | Format | Confidence | REHunter use case |
|---|---|---|---|---|---|---|---|
| LinkedIn (key-person follow) | https://www.linkedin.com | Direct posts from named developer / firm principals | Multilingual | Free with account | HTML | Low-Medium (commercial bias high; speed high) | Forward-pipeline early-warning system; Team 4 input |

LinkedIn is `Low-Medium` confidence because it is commercially biased by design — a developer posting their own milestone is making a marketing claim, not a verified one. But it is fast, and a confirmation chase against gazette + trade press promotes the signal to citable.

### 8.7 Specialised pipeline-aware secondary sources

Beyond the headline categories above, a working pipeline-monitor reads from a long tail of specialised sources. The most useful ones in priority countries:

| Source | URL | What it covers | Country | Free / paywalled | Confidence | REHunter use case |
|---|---|---|---|---|---|---|
| Hellinikon project page | https://www.thehellinikon.com | Direct project comms for Greece's largest urban scheme | GR | Free | High (own statements) | The single most market-moving project in Greece; mandatory monitoring |
| TAIPED (Hellenic Republic Asset Development Fund) | https://www.hradf.com | Greek state-asset privatisations including coastal-property tenders | GR | Free | High | Forward-pipeline of state-owned coastal land entering market |
| Cyprus Investment Promotion Agency (Invest Cyprus) | https://www.investcyprus.org.cy | Cyprus government's investment-promotion arm; project pipeline | CY | Free | Medium (promotional bias) | Cyprus pipeline announcements |
| Cyprus Land Development Corporation | https://www.cldc.org.cy | State-owned property developer | CY | Free | High | State-side Cyprus pipeline |
| AICEP Portugal Global | https://www.portugalglobal.pt | Portuguese investment-promotion agency | PT | Free | Medium (promotional bias) | Portugal investment pipeline |
| Confidencial Imobiliário | https://www.ci-iberica.com | Portuguese real-estate market data + reports | PT | Free + paid tier | High | Iberian institutional market reports |
| Idealista/Data Spain | https://www.idealista.com/datos | Idealista's free quarterly market reports | ES / PT | Free | High | Quarterly market-context reports |
| Tinsa | https://www.tinsa.es | Spanish appraiser; publishes free monthly index | ES | Free index + paid | High | Monthly Spanish-price trend |
| ASPRIMA | https://www.asprima.es | Madrid promoter-builder association | ES | Free | Medium | Madrid pipeline + sector advocacy |
| APCE | https://apce.es | Spanish national promoter-builder association | ES | Free | Medium | National-pipeline context |
| Asociación de Promotores de Andalucía | various | Andalucía promoter association | ES | Free | Medium | Andalucía / Costa del Sol pipeline |

### 8.8 Cadence note for pipeline monitoring

Pipeline sources differ wildly in update cadence. A working monitoring schedule for Team 4 (Forward-Looking Intelligence):

| Cadence | Sources |
|---|---|
| Daily | Reuters, Idealista News, eKathimerini, government-gazette RSS where available |
| Weekly | Brainsre.news, Diário Imobiliário, Cyprus Mail real-estate, EjePrime, developer-IR press-release pages |
| Monthly | Tinsa indices, Idealista Data quarterly summaries, Confidencial Imobiliário summaries, conference output between MIPIM/Expo Real |
| Quarterly | INE / ELSTAT / CYSTAT tourism statistical bulletins, WTTC reports, ULI Europe trends report |
| Event-driven | Major conference output (MIPIM March, Expo Real October, BMP, SIMA, Portugal Real Estate Summit) |
| On-demand | Long-tail sources triggered by a specific buyer-brief question (e.g. ASPRIMA pulled only when a Madrid-pipeline question arises) |

This cadence schedule is a v1 proposal owned by plan 04 (Forward-Looking Intelligence) and is **not** binding on this document.

---

## 9. YouTube / video archives

These are surprisingly information-dense for HNW visual context — drone neighbourhood tours, slow-walks, architect lectures. The convention here is to name **genres**, not specific channels (channels rise and fall, and we do not endorse).

| Country | Useful genres | Why it matters | Search-target examples (don't endorse specific channels) |
|---|---|---|---|
| Greece | Athens neighbourhood walks; Cyclades / Peloponnese drone tours; AUTh / NTUA architect-lecture uploads | Visual buyer context; lecture material occasionally has unrecorded planning insight | "Athens neighbourhood walk", "Mykonos drone tour", "AUTh architecture lecture" |
| Cyprus | Limassol skyline drone footage; Paphos walks; Cyprus property-show channels | Limassol skyline is changing fast; drone footage is the only way to see how blocked-by-tower a unit will be | "Limassol drone skyline 2024", "Paphos old town walk" |
| Portugal | Lisbon neighbourhood walks; Algarve drone real-estate tours; FAUP / FAUL lectures | Algarve coastal-distance assessment is hard from photos but trivial from drone footage | "Lisbon Alfama walk", "Algarve drone villa tour", "FAUP lecture" |
| Spain | Madrid / Barcelona neighbourhood walks; Marbella / Mallorca / Ibiza drone tours; Spanish-architect lectures | Same as Algarve — coastal distance and view-blocking are far more legible from video | "Madrid Salamanca walk", "Marbella drone aerial", "Mallorca finca tour" |

Video is `Indicative` confidence — never citable as a primary source — but extremely useful as **vault-attached visual context** on a property note.

---

## 10. City-government planning department websites — narrative side

This row covers the **narrative announcement side** of municipal planning communications: news pages, plan-publication pages, urban-renewal-project microsites. The structured planning-application register data is the responsibility of plan doc 13c and is **not duplicated here** — only the URL is provided so this document is self-contained.

| City | Planning-news / publications page | Cross-reference (structured data) |
|---|---|---|
| Athens | https://www.cityofathens.gr (Πολεοδομία section) | 13c — structured permits feed |
| Thessaloniki | https://thessaloniki.gr | 13c |
| Limassol | https://www.limassolmunicipal.com.cy | 13c |
| Paphos | https://pafos.org.cy | 13c |
| Lisbon | https://www.lisboa.pt (Urbanismo) | 13c — partial open data via Lisboa Aberta |
| Porto | https://www.cm-porto.pt (Urbanismo) | 13c |
| Algarve (regional) | https://www.ccdr-alg.pt | 13c — PROT-Algarve data |
| Madrid | https://www.madrid.es (Urbanismo) | 13c — Geoportal-urbanismo |
| Barcelona | https://ajuntament.barcelona.cat (Urbanisme) | 13c — Cartografia open data |
| Marbella | https://www.marbella.es (Urbanismo) | 13c |
| Palma de Mallorca | https://www.palma.cat (Urbanisme) | 13c |
| Ibiza (Eivissa) | https://www.eivissa.es (Urbanisme) | 13c |

The narrative-side use is for **announcements, public-consultation notices, and explanatory memoranda** — material that is text-heavy and doesn't fit a structured feed.

---

## 11. Old-city historical photographs and postcard archives

These are useful for showing buyers *"this neighbourhood used to be X, now is Y"* — a surprisingly powerful narrative tool when justifying a contrarian-area recommendation. Mostly free; mostly browseable rather than queryable; format is overwhelmingly IIIF / image.

| Source | URL | What it covers | Language | Free / paywalled | Format | Confidence | REHunter use case |
|---|---|---|---|---|---|---|---|
| Greek Photographic Society (Φωτογραφική Εταιρεία Ελλάδος) | https://www.photogr.gr | Historic Greek photography | Greek | Mixed | HTML / image | Medium | Athens / Greek-city historical visuals |
| Photographic Archive of the Benaki Museum | https://www.benaki.org | Major Athens-based historical photo archive | Greek / English | Free (browse) | IIIF / image | High | Athens before-and-after visuals |
| ELIA-MIET (Hellenic Literary and Historical Archive) | https://www.elia.org.gr | Greek historical archive incl. photos | Greek | Free (browse) | IIIF / image | High | Greek historical photo material |
| Cyprus PIO photo library | https://www.pio.gov.cy | Cypriot government press-office historical photo holdings | Greek / English | Free | image | Medium | Limited but free Cypriot historical visuals |
| Arquivo Fotográfico Municipal de Lisboa | https://arquivomunicipal.lisboa.pt | Lisbon municipal photo archive | Portuguese | Free | IIIF / image | High | Lisbon before-and-after visuals — extremely strong holdings |
| Centro Português de Fotografia | http://www.cpf.pt | National Portuguese photo archive | Portuguese | Free | IIIF / image | High | Porto + national-coverage historical photos |
| Arxiu Fotogràfic de Barcelona | https://ajuntament.barcelona.cat/arxiumunicipal/arxiufotografic | Barcelona municipal photo archive | Catalan | Free | IIIF / image | High | Barcelona historical visuals |
| Memoria de Madrid | https://www.memoriademadrid.es | Madrid municipal cultural-heritage portal | Spanish | Free | IIIF / image | High | Madrid historical visuals |
| Archivo Municipal de Málaga | https://www.malaga.eu | Málaga municipal archive | Spanish | Free (browse) | IIIF / image | Medium | Málaga / Costa del Sol historical photos |
| Fototeca de la Universidad de Sevilla | https://fototeca.us.es | Andalucía photo archive | Spanish | Free | IIIF / image | High | Andalucía / Sevilla / Costa del Sol historical visuals |
| Europeana (filtered to photographs) | https://www.europeana.eu | Aggregated European photo holdings | Multilingual | Free | IIIF / image | High | Cross-country aggregated entry point |

---

## 12. Tourism-industry intelligence sources

HNW residential demand follows tourism flows on a 2–5-year lag in Mediterranean markets. Tourism intelligence is therefore a **forward-leading indicator** for residential pricing, especially in resort-heavy markets (Mykonos, Paphos, Algarve, Marbella, Mallorca, Ibiza). Most authoritative tourism data is paywalled (STR, the canonical hospitality data provider, is enterprise-priced), but a substantial free layer exists.

| Source | URL | What it covers | Language | Free / paywalled | Format | Confidence | REHunter use case |
|---|---|---|---|---|---|---|---|
| STR Insights blog | https://str.com/data-insights-blog | STR's free industry-blog layer | English | Free (blog only; data products paywalled) | HTML | High | Hospitality-data narrative without paying for data |
| Skift | https://skift.com | Travel-industry trade press | English | Free + paid tier | HTML | Medium | Tourism-industry pipeline; HNW-travel signals |
| Hospitality Net | https://www.hospitalitynet.org | Hotel-industry news aggregator | English | Free | HTML | Medium | Daily hotel-industry news including new openings |
| WTTC reports | https://wttc.org | World Travel & Tourism Council annual reports | English | Free | PDF | High | Country-level tourism economic-impact reports |
| UN Tourism (UNWTO) | https://www.unwto.org | UN tourism barometer | English | Free | PDF / HTML | High | Authoritative tourism-flow data |
| Eurostat tourism statistics | https://ec.europa.eu/eurostat | EU tourism statistics by NUTS-3 region | EN / FR / DE | Free | API / HTML / CSV | High | NUTS-3 (sub-regional) tourism data — closest free analogue to STR |
| INE Spain tourism stats | https://www.ine.es | Spanish national-statistics tourism series | Spanish / English | Free | API / HTML | High | Authoritative Spanish tourism data |
| INE Portugal tourism stats | https://www.ine.pt | Portuguese national-statistics tourism series | Portuguese / English | Free | API / HTML | High | Authoritative Portuguese tourism data |
| ELSTAT (Greek statistics) tourism | https://www.statistics.gr | Greek national-statistics tourism series | Greek / English | Free | API / HTML | High | Authoritative Greek tourism data |
| CYSTAT (Cyprus statistics) tourism | https://www.cystat.gov.cy | Cypriot national-statistics tourism series | Greek / English | Free | HTML / PDF | High | Authoritative Cyprus tourism data |
| AirDNA market reports | https://www.airdna.co/market-data | Short-term-rental analytics | English | Free dashboard + paid data | HTML | Medium | STR-rental supply / pricing trend by city |
| Inside Airbnb | http://insideairbnb.com | Open-data scrapes of Airbnb listings | Multilingual | Free | CSV | Medium | Open-data alternative to AirDNA; quarterly snapshots |

---

## 13. How REHunter agents should USE these sources

This section maps the catalogue to REHunter's operational architecture per master_plan §12 and resolves four practical questions: *which team needs what*, *what stock Claude tools suffice*, *what would force a per-archive scraper*, and *how the material flows into the vault / Postgres / artifacts split (Philosophy 3, master_plan §10)*.

### 13.1 Category → team mapping

| Category | Team 3 — Macro Researcher | Team 4 — Forward-Looking Intel | Team 5 — Property Forensics | Team 6 — Risk Analyst | Team 7 — Sentiment & Catalysts | Team 1 — Property Analyzer |
|---|---|---|---|---|---|---|
| §4 City books | Primary | Secondary | Primary | Secondary | Secondary | Reference |
| §5 Universal archives (IA, Europeana, etc.) | Primary | Secondary | Primary | Secondary | Secondary | Reference |
| §6 Academic faculty repositories | Primary | Secondary | Primary | Secondary | Secondary | Reference |
| §7 Architectural professional bodies | Secondary | Secondary | Primary | Primary | — | Reference |
| §8.1 Government gazettes | Secondary | Primary | Secondary | Primary | Secondary | Reference |
| §8.2 Real-estate trade press | Secondary | Primary | — | Secondary | Primary | Reference |
| §8.3 Developer IR pages | Secondary | Primary | — | Secondary | Primary | Reference |
| §8.4 International press | Secondary | Secondary | — | Secondary | Primary | — |
| §8.5 Conference output | Secondary | Primary | — | — | Primary | — |
| §8.6 LinkedIn | — | Primary | — | — | Primary | — |
| §9 Video archives | — | Secondary | Secondary | — | Secondary | Reference |
| §10 City-government narrative pages | Secondary | Primary | Secondary | Primary | Secondary | Reference |
| §11 Historical photo archives | Secondary | — | Primary | — | Secondary | Reference |
| §12 Tourism intelligence | Primary | Secondary | — | Secondary | Primary | — |

`Primary` = the team must monitor / consume this category routinely. `Secondary` = the team consults on demand. `Reference` = consulted only when a Property Analyzer brief surfaces a specific question.

### 13.2 Stock-Claude vs scraper-needed

Per master_plan §4.1–§4.2 (agents-first; build only what's demanded), every category in this document is **expected to be consumable by stock Claude `WebFetch` + `WebSearch`** in v1. The cases where a per-archive scraper would be justified are:

| Pattern | Forces a scraper? | Evidence threshold |
|---|---|---|
| Bulk-export of a faculty repository (OAI-PMH) | Maybe | Only if a Phase B team plan reaches the point of declaring stock fetch insufficient for routine monitoring |
| Daily monitoring of a government gazette | Maybe | Same threshold; Diavgeia/BOE volume could justify it; but RSS / search-feed is usually sufficient |
| Aggregate cross-developer IR-page tracking | No | Stock fetch + a per-developer URL list maintained as a vault note is sufficient |
| LinkedIn key-person follow | No (and can't anyway — TOS) | Manual user-curated digest is the v1 answer; LinkedIn scraping is out of scope |
| Photo-archive bulk download | No | Per-property attachment via vault is sufficient |
| Tourism-statistics agency APIs | Maybe | Eurostat / INE / ELSTAT have proper APIs; if Team 3 declares routine need, a thin MCP wrapper (plan 11) is the answer, not a custom scraper |

**Default answer for v1:** none of the above. Per master_plan §4.2 we build infrastructure only when a configured agent provably hits a wall. This document's role is to ensure the agents *know what to fetch*, not to specify scrapers.

### 13.3 Must-skim-before-quoting-the-buyer (per country)

A short list per country of what the analyst on a brief should have at least skimmed before sending an HNW investor a recommendation in that market.

| Country | Must-skim |
|---|---|
| Greece | Athens Social Atlas (athenssocialatlas.gr); the relevant local-plan ΓΠΣ for the neighbourhood; one Mazower-tier history; recent Diavgeia entries for that municipality (last 30 days); current Lamda investor update if Athens-south |
| Cyprus | Department of Town Planning Local Plan for the area; Cyprus Mail / Cyprus Property News last 30 days; UCY / CUT thesis on the specific town if it exists; UNESCO documentation if Paphos centre |
| Portugal | The PDM (Plano Director Municipal) for the município; RCAAP search for any thesis on the freguesia; Diário da República last 30 days for that município; Vanguard / major-developer current pipeline if Lisbon-Cascais or Algarve-luxury |
| Spain | The PGOU (Plan General) for the municipio; relevant boletín oficial for the autonomous community last 30 days; Idealista Data quarterly market report; one COAM / COAC monograph on the neighbourhood typology if central Madrid or Barcelona |

This list is intentionally short. It is what stops an analyst from being blindsided. It is **not** a complete reading list.

### 13.4 Philosophy 3 routing (master_plan §10)

Each artifact retrieved from these sources lands in exactly one of three places, per the decision tree in master_plan §9.4:

| Material | Destination | Owning team | Notes |
|---|---|---|---|
| Raw PDFs (theses, monographs, gov-PDFs) | `shared/artifacts/` | Fetching team | Hash-named; referenced by stable URI from vault |
| Bibliographic metadata + summary + key claims | `vault/Sources/<source-note>.md` | Fetching team | Philosophy 3 — the fetching team owns the note |
| Quantitative extractions (e.g. Eurostat tourism series) | Postgres + `vault/Datasets/<note>.md` | Fetching team | Numeric series go in Postgres per plan 12; the paired vault note is the narrative wrapper |
| Photos / images | `shared/artifacts/` (originals) + linked into property notes | Fetching team | Don't put binary blobs in the vault directly |
| Trade-press / news article | `vault/Sources/<note>.md` with a snapshot timestamp + original URL | Fetching team | Wayback the URL if the source is volatile — never copy more than fair-use snippet |
| LinkedIn / video / commercial / low-confidence material | `vault/Signals/<note>.md` (separate folder from Sources) | Fetching team | Marked `confidence: low-medium`; quarantined from buyer-brief direct citation until corroborated |

The split between `vault/Sources/` (citable) and `vault/Signals/` (early-warning, not yet citable) is the operational mechanism that stops low-confidence material from leaking into buyer briefs. This taxonomy is a **proposal** in this document and is logged as an open question for the master_plan §10 follow-up (see §15 below).

### 13.5 Worked example — pipeline-announcement triage

To make §13.1–§13.4 concrete, here is a worked example of how a single pipeline announcement should flow through REHunter's stack.

**Hypothetical scenario.** Team 4 (Forward-Looking Intelligence), running a routine Friday cycle, picks up a LinkedIn post from the CEO of a Greek-listed developer announcing groundbreaking on a 220-unit residential project in southern Athens, 1.4 km from a property currently in Team 1's analysis queue.

**Step 1 — receive and quarantine.** The signal lands in `vault/Signals/2026-05-09-developerX-southAthens-groundbreaking.md` with `confidence: low-medium` and a snapshot URL of the LinkedIn post (Wayback if available). At this point it is **not** citable in any buyer brief.

**Step 2 — corroborate.** Team 4 runs three parallel checks:
1. Search Diavgeia for the relevant building permit (does the permit exist and match the date?).
2. Search ekathimerini.gr and kathimerini.gr for press pickup (independent reporting?).
3. Check the developer's investor-relations page (formal company statement?).

If at least one of (1) or (3) corroborates the LinkedIn claim, **and** the press pickup (2) reflects it, the signal is promoted to `vault/Sources/2026-05-09-developerX-southAthens-groundbreaking.md` with `confidence: medium-high`.

**Step 3 — propagate.** The promoted source is now linked from:
- The active Team 1 brief on the 1.4-km-away property (cross-reference in the Forward-Looking section of the brief).
- The Team 3 (Macro) southern-Athens neighbourhood note (running narrative log).
- A new manifest entry in `shared/inbox/` so the meta-orchestrator can trigger downstream tasking (e.g. ask Team 1 to re-evaluate the candidate property in light of the new pipeline).

**Step 4 — cite, with discipline.** When the buyer brief incorporates this, the citation is:
> "Developer X announced groundbreaking on a 220-unit project at [address] on 2026-05-09 [vault link to source note]. Building permit confirmed via Diavgeia [permit URL]. The project is 1.4 km from the candidate property and is plausible to compress neighbourhood pricing 2–6% over delivery (typical Greek-market range, see Team 3 macro note [link]). Confidence: medium-high."

Note the structure: claim, citation, magnitude estimate, range citation, confidence stamp. Per master_plan §3.4, no claim ships without that structure.

### 13.6 Copyright and quotation discipline

Three rules apply to everything fetched from this document's sources, taken straight from REHunter's output-quality discipline (master_plan §3.4) and from publishing law:

1. **Never quote more than fair-use length** in any artifact — vault note, buyer brief, or channel reply. A short attributed quotation is fine; a paragraph of someone's monograph is not.
2. **Always cite back to source URL + timestamp.** A vault note that summarises a thesis must link to the thesis's stable URL in the institutional repository.
3. **Reproduce paraphrased substance, not original wording.** Summaries must be substantially different from the source language. This protects against displacive-summary copyright issues.

These rules are non-negotiable and apply to agent-generated material as well as human-edited material.

---

### 13.7 Failure modes specific to narrative sources

Narrative-source ingestion has its own failure modes, distinct from the structured-feed failures covered in plans 13a–13c.

| Failure mode | What it looks like | Mitigation |
|---|---|---|
| Stale URL | A government press release URL 404s six months after we cited it | Mandatory Wayback snapshot at time of citation; URL stored in vault note as `original_url` + `wayback_url` pair |
| Translated mistranslation | Claude translates a Greek planning term incorrectly, leading to a wrong claim in the brief | Glossary file in vault for high-stakes terms (per country); QA pass by analyst before brief ships |
| Promotional bias laundering | Developer-IR claim cited as if it were independent | The `vault/Sources/` vs `vault/Signals/` split exists precisely to prevent this; signal-stage material is quarantined |
| Local-historian unreliability | Self-published local histories sometimes contain unverified claims (oral history without sourcing) | `confidence: low` mark; corroborate against academic-repository thesis material before citing |
| Photograph caption error | Historical photo archive has a wrong date or location label | Cross-check against at least one independent reference before using as evidence in a brief |
| Paywalled-summary regurgitation | Analyst pastes the FT paywall preview as if it were full content | Either pay for access (rare) or note `[full article paywalled — summary based on lede only]` |
| Conference-output recency | An announcement at MIPIM in March is treated as fresh in October | Date-stamp every pipeline source; treat anything older than 6 months as needing re-confirmation |
| LinkedIn deletion | A developer deletes the LinkedIn post that was our original signal | Wayback snapshot at first capture; if no snapshot, the signal cannot be promoted |
| Wrong-edition citation | Citation says "page 247" but the analyst actually consulted a different edition with different pagination | The §4.5 metadata template captures edition + ISBN explicitly to prevent this |

---

## 14. Dependencies on other plan documents

| Depends on | Why |
|---|---|
| master_plan.md | Constitution; defines team taxonomy (§12), Philosophy 3 (§10), confidence levels (§3.4) |
| Plan 13 (parent — Data Sources index) | This document is the narrative-side sibling of 13a/13b/13c |
| Plan 13a (listing portals) | Cross-references — listing-portal data is structured; this document is narrative-only |
| Plan 13b (cadastres / land registries) | Cross-references — registry data is structured |
| Plan 13c (planning data feeds) | Cross-references — planning-data API/feed side is over there; narrative announcement side is here |
| Plan 03 (Team 3 — Macro Researcher) | Heaviest consumer; this document tells Team 3 what to monitor |
| Plan 04 (Team 4 — Forward-Looking Intelligence) | Second-heaviest consumer; §8 is the core of Team 4's input |
| Plan 07 (Team 7 — Sentiment & Catalysts) | §8.2, §8.3, §8.4, §8.6 are direct sentiment inputs |
| Plan 12 (Memory & Storage) | §13.4 — the Philosophy-3 routing depends on the Sources-vs-Signals taxonomy being approved in plan 12 |
| Plan 14 (Skills Library) | Skills like "summarise-academic-paper", "extract-pipeline-announcement", "wayback-snapshot" come from here and consume material listed in this document |

---

## 15. Open questions

1. **Sources-vs-Signals folder split (§13.4) — confirm or revise.** The proposed `vault/Sources/` (citable) vs `vault/Signals/` (low-confidence) split is a reasonable extension of master_plan Philosophy 3 but is not explicitly authorised there. Needs Slava + plan-12 sign-off.
2. **LinkedIn ingest in v1 — manual digest or none.** §8.6 lists LinkedIn as primary for Teams 4 and 7 but flags scraping as TOS-blocked. Decide: do we accept that LinkedIn enters via human-curated channels only, or do we defer it entirely to v2?
3. **Reading-list maintenance ownership.** §13.3 lists "must-skim" per country. Who maintains and reviews these lists? Default proposal: the per-team plans (03 for Macro, 04 for Forward-Looking) own each their slice; this document remains a catalogue, not the operational reading list.
4. **Physical-book budget.** §4.3 notes ~23 of the 48 city-book titles are paywalled / used-print. Is there a budget for acquiring physical copies of must-read titles per country, or do we operate strictly within the free / library-OPAC tier in v1?
5. **STR / paid tourism data — re-evaluate later.** §12 leaves STR and AirDNA paid tiers out. If Team 3 declares the free Eurostat / INE layer insufficient, this is the first paid-data exception we'd authorise. Decision deferred until Phase E.
6. **Country-specific must-skim lists for cities not in §4.2.** §13.3 lists countries; §4.2 lists cities. The two should converge — what about Heraklion, Chania, Évora, Sevilla, Granada, Valencia, Bilbao? Triage: those are out-of-priority in v1 (master_plan §3.1 limits to GR/CY/PT/ES top tier). Add only if they enter the priority list.
7. **Translation budget.** Most Greek and Iberian academic material is in the local language. Stock Claude handles translation, but quality on dense planning Greek can be uneven. Open: do we add a per-language QA pass, or accept Claude's default? Defer to plan 14 (Skills Library).

---

## 16. Conflicts with master_plan

None identified at v0.1 draft. This document operates entirely within master_plan §3 constraints (geographic scope GR/CY/PT/ES; free-data-first; per-team data ownership; Philosophy 3 vault routing) and §4 working method (no scrapers proposed unless agents demonstrably hit a wall).

The sole taxonomy extension (Sources vs Signals subfolder split, §13.4) is logged as open question 1 above and explicitly flagged for master_plan / plan-12 review rather than silently overriding.

---

## 17. Appendix A — Per-country narrative-source quick reference

A single-screen-per-country digest. The intent: an analyst opening a new country brief should be able to glance at the relevant country block and know the five sources to hit first.

### A.1 Greece

| Use | First-stop source |
|---|---|
| Current pipeline | Diavgeia (national); ekathimerini.com Real Estate; Lamda IR if Athens-south |
| Statute / regulation | Ephimeris tis Kyverniseos (ET) |
| Academic deep-dive | NTUA DSpace (Athens / Attica); AUTh repository (north); EKT national thesis aggregator |
| Neighbourhood narrative | Athens Social Atlas (athenssocialatlas.gr); Local Plans (ΓΠΣ) per municipality |
| Historical visual | Benaki Museum photo archive; Old Maps Online (filter Greece) |
| Buyer-facing | Mazower (Salonica), Llewellyn Smith (Athens), Mansion Global Greece pieces |

### A.2 Cyprus

| Use | First-stop source |
|---|---|
| Current pipeline | Cyprus Mail real-estate; Cyprus Property News; Pafilia / Aristo / Cybarco IR |
| Statute / regulation | Cyprus Government Gazette; Department of Town Planning publications |
| Academic deep-dive | UCY Lekythos; CUT Ktisis (Limassol-strong) |
| Neighbourhood narrative | Local Plans per district (especially Paphos and Limassol) |
| Historical visual | Cyprus PIO photo library; Department of Antiquities for heritage zones |
| Buyer-facing | Mallinson (modern history); Lapithis et al. on architectural identity |

### A.3 Portugal

| Use | First-stop source |
|---|---|
| Current pipeline | Diário Imobiliário; Idealista/news Portugal; Vanguard / Sonae Sierra IR; Confidencial Imobiliário |
| Statute / regulation | DR (Diário da República); PDM per município |
| Academic deep-dive | RCAAP (national aggregator — start here); FAUP and FAUL repositories; Sapientia (Algarve) |
| Neighbourhood narrative | Atlas Histórico de Lisboa; Atlas Social do Porto; PROT-Algarve |
| Historical visual | Arquivo Fotográfico Municipal de Lisboa; Centro Português de Fotografia |
| Buyer-facing | Lochery on WW2 Lisbon; Frampton on Siza; Wright on Algarve |

### A.4 Spain

| Use | First-stop source |
|---|---|
| Current pipeline | Idealista News; Brainsre.news; EjePrime; Neinor / Aedas / Metrovacesa IR; Tinsa monthly |
| Statute / regulation | BOE (national); BOJA / BOCM / DOGC / BOIB (regional); PGOU per municipio |
| Academic deep-dive | Dialnet (national finder); TDX (Catalan); ETSAM and ETSAB repositories; UMA RIUMA; UIB |
| Neighbourhood narrative | COAM / COAC monographs; PGOU explanatory memoranda |
| Historical visual | Memoria de Madrid; Arxiu Fotogràfic de Barcelona; Fototeca U. Sevilla |
| Buyer-facing | Hughes on Barcelona; Stewart on Madrid; Naredo on the burbuja inmobiliaria |

---

## 18. Appendix B — Inflation budget for narrative sources in v1

A reasonable v1 acquisition budget, by country, assuming we operate within free / library-OPAC tier with limited paid acquisitions:

| Item | Country | Estimated cost | Justification |
|---|---|---|---|
| ~5 must-have city-book titles (used or new print) | Greece | €150–€300 | Mazower + Travlos (used) + 1 Athens-history + 1 polikatoikia reference + 1 modern-history |
| ~3 must-have titles | Cyprus | €100–€200 | Mallinson + Cyprus Research Centre publications + Lapithis architectural reference |
| ~5 must-have titles | Portugal | €150–€300 | Lisboa Atlas + Frampton on Siza + 1 Porto reference + 1 Algarve reference + 1 modern social history |
| ~5 must-have titles | Spain | €150–€350 | Hughes (Barcelona) + Stewart (Madrid) + COAM monograph + Naredo + 1 Andalucía / Balearic reference |
| Library memberships (where free / cheap) | All | €0–€100 | British Library reader pass is free; some EU national libraries have nominal fees |
| FT digital subscription | All | ~€450/year | If the pipeline-monitoring cadence justifies it; otherwise skip |
| Confidencial Imobiliário paid tier | PT | TBD | Only if Team 4 declares free tier insufficient |
| AirDNA paid tier | All | TBD | Only if Team 3 declares Inside Airbnb free data insufficient |
| **Total v1 baseline** | | **€550–€1,250** | One-off acquisitions; no recurring subscriptions in baseline |
| **Total v1 with FT** | | **€1,000–€1,700** | If we accept the FT subscription |

This is an estimate, not a budget commitment. Open question 4 in §15 is the decision point.

---

## 19. Appendix C — Glossary of narrative-source-specific terms

| Term | Meaning in this document |
|---|---|
| OPAC | Online Public Access Catalogue — a library's online search interface for its holdings. Returns metadata only, not full text |
| OAI-PMH | Open Archives Initiative Protocol for Metadata Harvesting; the standard protocol that DSpace-based academic repositories implement, allowing bulk metadata export |
| IIIF | International Image Interoperability Framework; the standard delivery format for high-resolution archival images |
| DSpace | Open-source institutional-repository software used by most Greek and Iberian universities |
| Local Plan / ΓΠΣ / PDM / PGOU | Local-level binding spatial plan: ΓΠΣ in Greece, Local Plan in Cyprus, PDM (Plano Director Municipal) in Portugal, PGOU (Plan General de Ordenación Urbana) in Spain |
| PROT | Plano Regional de Ordenamento do Território — Portuguese regional spatial plan |
| Pombaline | Post-1755-earthquake reconstruction style of central Lisbon (the Baixa) |
| Polikatoikia | Standard Athenian apartment-block typology, ~5–7 storeys, dominant since the 1950s |
| Eixample | Cerdà's grid plan of central Barcelona, mid-19C onward |
| Trophy property | Real-estate-industry term for top-of-market unique residential assets where price is set by scarcity rather than yield |
| Pipeline (in this document) | Forward-build commitment — projects announced but not yet delivered |
| Wayback snapshot | A point-in-time capture of a URL by the Internet Archive's Wayback Machine, used to make stale URLs durable as citations |
| Citable / Signal | The vault-folder split (`vault/Sources/` = citable, `vault/Signals/` = quarantined low-confidence material) proposed in §13.4 |

---

## 20. Document control

| Field | Value |
|---|---|
| Document | 13e — City Books, Architecture, and Narrative Urban Sources |
| Version | 0.1 |
| Status | Draft |
| Owner | Slava (founder) |
| Created | 2026-05-07 |
| Last updated | 2026-05-07 |
| Parent | Plan 13 — Data Sources |
| Siblings | 13a (listing portals), 13b (cadastres / land registries), 13c (planning-data feeds), 13d (TBD) |
| Constitution | master_plan.md v0.5 |
| Review gate | Slava + Phase-B team-plan owners (03 Macro, 04 Forward-Looking, 07 Sentiment) |
| Next milestone | Slava review → v0.2; then incorporate decisions on §15 open questions 1, 2, 4 |

