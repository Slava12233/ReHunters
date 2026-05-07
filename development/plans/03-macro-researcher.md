# 03 — Team 3: Macro Researcher

**Version:** 0.2
**Status:** Approved (2026-05-07)
**Owner:** Slava (founder)
**Last updated:** 2026-05-07

---

## 1. What this document is

This is the **plan for Team 3 — Macro Researcher**, the third Phase B team plan under `development/plans/`. It specifies the team's mission, sub-agent structure inside a single Claude Code session, the skills it relies on, the inputs it consumes, the outputs it produces and where they land, the data sources it draws on per country, the workflow that takes a single channel task from `Status: Pending` to `Status: Done`, the failure modes it must handle, and the dependencies on other plan documents that gate its build.

This document does **not** redefine the manifest schema (master_plan §7), the channel schema (master_plan §8), the Postgres schema (deferred to plan doc 12), the MCP servers or scrapers (deferred to docs 11 / 13), the skill internals (doc 14), or the build sequence (doc 16). Where those concerns surface, this document points to the appropriate downstream plan.

Team 3 is **macro-narrative**: its job is to produce authoritative, citation-grade country / region / city / neighborhood theses from official statistics, central bank publications, and harmonised EU-level datasets. It does not scan individual listings (Team 2's domain), does not analyze specific properties (Team 1's domain), and does not originate forward-looking forecasts or regulatory horizon analysis (Team 4's domain). This distinction is the most important sentence in this document.

This document also makes a **required recommendation** on Open Question #1 from plan doc 01 v0.2, which asks whether Team 1 (Property Analyzer) should ever write to `vault/30-neighborhoods/`. That recommendation is in §11 and §12.

For audit clarity: this document follows the 14-section Phase B team-plan template locked in by `development/plans/01-property-analyzer.md` v0.2 (approved 2026-05-07) and the decisions recorded in `development/FounderDesicions/Desicion-task-5.md` and `development/FounderDesicions/Desicion-task-9.md`. The sections in order are: (1) what this document is, (2) team mission, (3) in/out of scope, (4) inputs, (5) sub-agent structure, (6) skills, (7) outputs, (8) data sources, (9) workflow, (10) failure modes, (11) dependencies on other plan docs, (12) conflicts with master_plan, (13) open questions, (14) document control.

---

## 2. Team mission

The Macro Researcher team produces **authoritative, citation-grade macro theses** for every geography in REHunter's scope — country, region, city, and neighborhood — across Greece, Cyprus, Portugal, and Spain. It synthesises residential property price indices, rental-yield proxies, building permits and supply pipeline, transaction volumes, demographics, employment, tourism flows, and regulatory context into structured Postgres rows and paired Obsidian narrative notes. These outputs are the macro-context layer that Property Analyzer (Team 1), Forward-Looking Intelligence (Team 4), and the meta-orchestrator read when producing investor briefs or routing new tasks.

In more precise terms:

- It fetches, harmonises, and versions macro indicator series from the national statistics offices, central banks, and EU-level statistical agencies for each target country.
- It synthesises those series into a coherent, citation-supported investment thesis for a requested geography (e.g., "Cyprus — Limassol district" or "Portugal — Lisbon NUTS-2 region" or "Spain — Malaga province").
- It records structured indicator data to Postgres and paired narrative to the Obsidian vault — always as a unit, never separately (Philosophy 3 per master_plan §10).
- It versioned-records every macro indicator observation; it never overwrites a prior reading (decisions file OQ #4 closure analog applied to macro series).
- It deduplicates overlapping indicator series (e.g., ECB SDW and the national central bank both publishing an RPPI series for the same country) using the comp-dedup + `source_count` principle from decisions file OQ #5 closure.
- It co-writes `vault/30-neighborhoods/` notes with Team 4 (Forward-Looking Intelligence), under a coordination model specified in §7.2.
- It does **not** scan listing portals, produce per-property analysis, or generate forward-looking forecasts.

In one paragraph: the Macro Researcher is REHunter's "economist desk" — the authoritative macro-context engine that ensures every investor brief and property analysis is grounded in verifiable, citation-grade market data at the appropriate geographic level, across all four target countries.

---

## 3. In scope / out of scope

| Concern | In scope (this team) | Out of scope (where it lives instead) |
|---|---|---|
| Country / region / city macro theses (RPPI, HPI, building permits, transaction volumes) | Yes | — |
| Neighborhood-level macro signals where free official data exists (NUTS-3, large-municipality breakdowns) | Yes | — |
| Demographic drivers (population, migration, age structure, household formation) | Yes | — |
| Employment and income context (LFS unemployment rates, regional employment) | Yes | — |
| Tourism flows (arrivals, overnight stays, seasonality by region — for STR yield context) | Yes | — |
| Regulatory context (golden visa rules, STR registration rules, property tax frameworks, NHR/IFICI regimes) | Yes | — |
| Versioned indicator storage — preserving each release of a revised series | Yes | — |
| Cross-country comparison using harmonised EU / BIS / ECB series | Yes | — |
| Writing `vault/20-markets/` notes (Philosophy 3 — country / region / city entity notes) | Yes | — |
| Co-writing `vault/30-neighborhoods/` notes (shared with Team 4 — see §7.2) | Yes | — |
| Per-listing pricing analysis, comps, yield estimation at the individual property level | No | **Team 1 — Property Analyzer** |
| Portal scanning, candidate discovery, price-reduction detection | No | **Team 2 — Market Scanner** |
| Forward-looking urban-planning analysis (metro extensions, PGOU zoning, pending rezoning) | No | **Team 4 — Forward-Looking Intelligence** |
| Per-property ownership, title, liens, permit history | No | **Team 5 — Property Forensics** |
| Climate, insurance, currency, legal risk modelling | No | **Team 6 — Risk Analyst** |
| News, social sentiment, employer-move signals, demographic catalysts as live feeds | No | **Team 7 — Sentiment & Catalysts** |
| Calibration / backtesting predictions | No | **Team 8 — Calibration** |
| Buyer matching, buyer profiling | No | **Team 9 — Buyer Intelligence** (deferred, master_plan §17) |
| Cross-team orchestration, brief synthesis | No | **Meta-orchestrator** |
| Paid macro data providers (Confidencial Imobiliário full data, Idealista Data, KPMG reports) | No | Out of scope in v1 per master_plan §17 |

The Macro Researcher operates at **geography level**, not at listing level. If a task drifts toward per-property analysis or real-time portal scanning, it is the wrong team — the orchestrator must reject the task or route it back through the meta-team.

---

## 4. Inputs

### 4.1 Channel tasks

The team's primary input is a TASK block on its long-lived channel:

```
shared/channels/meta-to-macro-researcher.md
```

**Channel format and TASK-block schema:** see master_plan §8 (long-lived channels §8.2, task schema §8.5, status state machine §8.4). This document does **not** redefine them.

**Note on channel filename:** The canonical ASCII filename `meta-to-macro-researcher.md` is used throughout this document and must be used when materialising the file on disk. The `↔` glyph form used in master_plan v0.5's worked examples is superseded by the ASCII convention adopted in `development/FounderDesicions/Desicion-task-5.md` §3 sanity-check 2.

A typical Macro Researcher task block carries one of the following task types:

| Task type | Typical instruction |
|---|---|
| Country macro refresh | "Run a full macro refresh for Portugal. Update all key indicators (HPI, permits, LFS, demographics, tourism). Write / update the `vault/20-markets/PT-Portugal.md` and city-level notes for Lisbon and Porto. Apply buyer brief {brief_id} for context." |
| City / region thesis | "Produce a macro thesis for Limassol district, Cyprus. Cover RPPI, DLS district sales, CYSTAT tourism, CTO, employment. Write the `vault/20-markets/CY-Limassol.md` note and the paired Postgres row." |
| Neighborhood macro pull | "Pull macro context for the Estrela neighborhood in Lisbon for a Property Analyzer request. Write / update `vault/30-neighborhoods/PT-Lisbon-Estrela.md` (Team 3 sections only — Team 4 Forecast sections are separate). Summarise INE NUTS-3 / municipality-level data available." |
| Regulatory context update | "Greece golden visa rule change (Law 5100/2024) — update the GR regulatory context in `vault/20-markets/GR-Greece.md` and any affected city notes. Note the STR ban in designated Athens districts." |
| Cross-country comparison | "Produce a cross-country comparison of residential price appreciation (2020–2025) across GR, CY, PT, ES for a multi-country buyer brief. Use BIS / ECB / Eurostat harmonised series. Write to `vault/60-research-notes/`." |

### 4.2 Buyer brief context (read-only)

Where a task references a buyer brief, the team reads the brief to understand the investment profile (budget, country preferences, yield vs appreciation bias, golden-visa interest) and calibrates which macro dimensions to emphasise. Briefs live in:

- `shared/briefs/active/{brief_id}.md` — operational copy used at runtime
- `vault/70-buyer-briefs/{brief_id}.md` — narrative copy, human-authored

The Macro Researcher is **read-only** on both. If a referenced brief is missing, the task transitions to `Status: Blocked` (see §10).

### 4.3 Prior macro records (Postgres — read and write)

The team reads its own persistent macro indicator store (logical table `macro_indicators`, schema deferred to plan doc 12) to:
- Determine whether a given indicator series and geography already has a record
- Retrieve the most recent version for comparison and delta-reporting
- Avoid re-fetching unchanged series (fetch-once, version-on-change discipline)

On write, the team **always inserts a new versioned row** — never overwrites. This is the analog of the versioned-records principle from decisions file OQ #4 closure, applied to macro series (see §7.1).

### 4.4 Team 4 vault reads (read-only)

Where a neighborhood note already has content written by Team 4 (Forward-Looking Intelligence), the Macro Researcher reads that content before writing its own sections, to avoid contradiction and to build narrative links. The coordination model is specified in §7.2.

### 4.5 Optional vault reads (read-only)

Where they exist, the team reads:

- `vault/15-market-scans/{...}.md` — Market Scanner scan notes, for candidate-volume context (e.g. "how many new listings did the scanner find in Limassol last month?"). **Read-only.** `vault/15-market-scans/` is Team 2's territory (Desicion-task-9.md §3 sanity-check 1).
- `vault/80-deal-pipeline/{...}.md` — deal pipeline notes written by the meta-orchestrator, for buyer-brief context where relevant.

The Macro Researcher does **not** write to `vault/15-market-scans/`, `vault/10-properties/`, `vault/40-forecasts/`, `vault/50-regulations/`, `vault/70-buyer-briefs/`, or `vault/80-deal-pipeline/`.

---

## 5. Sub-agent structure

This team runs as **one Claude Code session** living under `teams/macro-researcher/`. Per master_plan §5.2 Principle 1, sub-agents are agent invocation patterns *within that single session* — they share the session's context window, not separate processes.

The detailed orchestrator/sub-agent **pattern** (routing, context-passing, result aggregation) is the subject of plan doc 09. This section names the roles and their responsibilities; it does not specify the pattern itself.

| Sub-agent | One-line role | Skills used (all `to-be-defined-in-doc-14`) |
|---|---|---|
| **Orchestrator** | Picks next `Status: Pending` task from the channel, flips it to `In progress`, determines the requested geography and indicator set, dispatches sub-agents in sequence, aggregates outputs, writes the manifest, and replies on the channel. | `read-channel`, `write-channel`, `write-manifest` |
| **Country-data-fetcher** | Given a country and a set of requested indicator categories, retrieves the current (and any recently revised) release from the relevant national statistics office, central bank, and EU-level source for that country. One logical invocation per country per run. Handles per-country URL patterns and data formats. | `fetch-macro-indicators`, `archive-artifacts` |
| **Index-aggregator** | Receives indicator data from the country-data-fetcher(s); resolves overlapping series (e.g. ECB SDW RPPI and national central bank RPPI for the same country) using the dedup + `source_count` principle; produces a unified, versioned indicator snapshot for the requested geography. Flags any structural breaks or methodology changes. | `aggregate-macro-series`, `dedup-indicators` |
| **Narrative-writer** | Synthesises the aggregated indicator snapshot into a coherent macro thesis paragraph set: price trend, supply pipeline, demand drivers (demographics, employment, tourism), regulatory context. Cites every claim with source URL and confidence level. Produces both the vault note sections and the manifest key findings. | `write-market-vault-note`, `write-neighborhood-vault-note-macro-sections` |
| **Manifest-writer** | Produces the §7 manifest, populating Postgres-writes / vault-writes / raw-files / sources / open-issues / suggested-next-actions / costs. | `write-manifest` |

**Why this split:** the work decomposes naturally into "fetch the data → harmonise and version → synthesise narrative → record what happened." Each sub-agent has a focused scope. The split is not load-bearing for v1 — if plan doc 09 lands on a leaner pattern, this team adopts it.

**Note on skills scope:** skills are session-scoped, not sub-agent-scoped. The "Skills used" column is a responsibility hint, not an exclusivity claim. Exact invocation pattern is a plan doc 09 concern and is intentionally not pinned here.

---

## 6. Skills

Skills are reusable analytical capabilities (master_plan §19) configured under `teams/macro-researcher/skills/` and/or in the shared skills library. **Internals are deferred to plan doc 14.** This list is the surface area required by the sub-agent structure above; plan doc 14 will decide which are team-local vs library-wide.

| Skill | One-line description | Status |
|---|---|---|
| `fetch-macro-indicators` | Given a country code and a set of indicator categories (RPPI, building permits, LFS, tourism, demographics, regulatory), retrieve the latest release from the appropriate national source (BoG, ELSTAT, CYSTAT, DLS, INE PT, INE ES, BdE, etc.) and EU-level source (ECB SDW, Eurostat, BIS). Returns raw data and source metadata. | to-be-defined-in-doc-14 |
| `archive-artifacts` | Write raw downloaded files (PDFs, Excel tables, CSV exports, JSON API responses) to `shared/artifacts/{YYYY-MM-DD}/` with provenance metadata. (Shared library skill, also used by Teams 1 and 2.) | to-be-defined-in-doc-14 |
| `aggregate-macro-series` | Given raw indicator data from multiple sources for the same geography, produce a unified, versioned indicator snapshot. Identifies the authoritative series (national primary) vs supplementary series (ECB/BIS/Eurostat harmonised). Flags structural breaks and methodology changes. | to-be-defined-in-doc-14 |
| `dedup-indicators` | Identifies overlapping indicator series across multiple originators (e.g. ECB SDW RPPI and national central-bank RPPI for the same country publishing effectively the same series). Returns one canonical row per indicator per geography, with `source_count` ≥ 1 indicating how many sources confirmed it. (Decisions file OQ #5 closure applied to macro indicators.) | to-be-defined-in-doc-14 |
| `write-market-vault-note` | Produce or update the Philosophy-3 entity note for `vault/20-markets/{country}-{city}.md` (or `{country}-{region}.md`), including frontmatter, narrative thesis, indicator table, regulatory context, and cross-links. | to-be-defined-in-doc-14 |
| `write-neighborhood-vault-note-macro-sections` | Produce or update the Macro Researcher sections of `vault/30-neighborhoods/{country}-{city}-{neighborhood}.md`, leaving Team 4 sections intact per the co-write coordination model (§7.2). | to-be-defined-in-doc-14 |
| `read-channel` / `write-channel` | Read pending tasks; append `In progress` / `Done` / `Failed` / `Blocked` updates. (Shared library skills.) | to-be-defined-in-doc-14 |
| `write-manifest` | Produce the §7 manifest. (Shared library skill.) | to-be-defined-in-doc-14 |

Every skill emits **provenance** (URLs / source identifiers / row IDs consulted) and a **confidence level** (`high` / `medium` / `low`) for any claim it returns. This is non-negotiable per master_plan §3.

**On the confidence scale:** the three-bucket scale `high | medium | low` is used everywhere — including for macro indicator claims where finer numerical granularity might seem tempting (e.g., "70% confidence this RPPI series is current"). This is a closed decision (Desicion-task-5.md OQ #2 closure). Any proposal to introduce a finer scale must be raised as an RFC against that decision, not introduced silently here. See also §13 MR-2.

---

## 7. Outputs (per master_plan §9.4)

The §9.4 decision tree governs where each piece of output lands. A typical successful run writes to all five destinations.

### 7.1 Postgres writes

| Table (logical name) | Operation | Per-run cardinality | What it records |
|---|---|---|---|
| `markets` | INSERT new / UPSERT if geography already exists as entity | 1 per distinct geography requested (country, region, or city) | The structured entity record for the market. (Structured fields TBD in doc 12; logically: geography identification, administrative level, key macro indicators, confidence, provenance.) Schema details deferred to plan doc 12. |
| `neighborhoods` | INSERT new / UPSERT if neighborhood already exists | 0–many per run (only if the task requested neighborhood-level analysis and free data was available at that granularity) | The structured entity record for the neighborhood. (Structured fields TBD in doc 12; logically: neighborhood identification, parent market reference, key indicators, confidence, provenance.) |
| `macro_indicators` | INSERT (versioned — never overwrite) | Many per run — one row per indicator per geography per source per release | The time-series store. Each row represents one **observation** of one indicator series (e.g., "BoG RPPI Athens, Q3 2025, 180.5, first release 2025-11-15"). When a revised release is published (e.g., Q3 2025 final revision), a new row is inserted — the prior first-release row is preserved. `source_count` ≥ 1 records how many sources confirmed this observation (dedup-indicators closure per Desicion-task-5.md OQ #5). |
| `signals` | INSERT | 0–several per run | Discrete events worth surfacing to the meta-team: e.g., "GR Athens RPPI exceeds 2007 pre-crisis peak for first time," "CY Limassol new builds surged 40% YoY," "PT Golden Visa real-estate route confirmed closed." Each signal carries confidence (`high` / `medium` / `low`) and provenance. |

**Versioning invariant (decisions file OQ #4 closure applied to macro series):** `macro_indicators` rows are **never overwritten**. When a national statistics office publishes a revised figure for a prior quarter, the Macro Researcher inserts a new row marked as a revised release alongside the existing first-release row — specific release-type field values deferred to plan doc 12 (see §13 MR-5). Both are preserved. This is essential for calibration (Team 8 needs to know what we claimed at first release, not just what the final figure turned out to be).

**Schema details** (column types, indexes, foreign keys, versioning mechanism) are deferred to plan doc 12.

**Confidence:** every `macro_indicators` row and every `markets` / `neighborhoods` row carries a confidence level using the `high | medium | low` scale (decisions file OQ #2 closure). A confidence of `medium` is warranted where the indicator source has known methodology limitations (e.g., BoG RPPI's bias toward financed transactions and consequent underrepresentation of cash-heavy HNW segments; or CYSTAT HPI's December 2025 methodology revision creating a structural break; or any source URL flagged as unverified).

### 7.2 Obsidian vault writes (Philosophy 3 — master_plan §10)

Team 3 writes to the following vault folders:

| Path | Operation | Notes |
|---|---|---|
| `vault/20-markets/{country}-{city}.md` | Created (first run for this geography) or updated (subsequent run) | Philosophy-3 entity note paired with the `markets` Postgres row. The Macro Researcher **always** writes this alongside the Postgres row in the same run; the two are never written separately. Geography can be city-level (e.g., `PT-Lisbon.md`) or region-level (e.g., `GR-SouthAegean.md`) depending on the granularity of available data. |
| `vault/30-neighborhoods/{country}-{city}-{neighborhood}.md` | Co-written with Team 4 (Forward-Looking Intelligence) — see coordination model below | Philosophy-3 entity note paired with the `neighborhoods` Postgres row. Writer policy: Team 3 and Team 4 are the two authorised writers (master_plan §10.2). Team 1 is read-only (see §12 for the doc 01 OQ #1 recommendation). |
| `vault/60-research-notes/{date}-macro-{slug}.md` | Created | For cross-country comparison essays and narrative analyses that are not paired with a single Postgres entity (e.g., a multi-country affordability comparison produced for a buyer brief). These live in `vault/60-research-notes/` per master_plan §10.2 (any team can write here). |
| `vault/99-runs/{YYYY-MM-DD}-macro-researcher-{run_id}.md` | Created | Short run log per master_plan §10.2. |

**Co-write coordination model for `vault/30-neighborhoods/`:**

Team 3 and Team 4 both have write access to `vault/30-neighborhoods/`. To avoid collision and information drift, the following section-ownership model applies:

- Each `vault/30-neighborhoods/{country}-{city}-{neighborhood}.md` note is structured with **named, labelled sections**:
  - `## Macro context (Team 3 — Macro Researcher)` — owned by Team 3. Contains: available free official data at neighborhood granularity (NUTS-3 / municipality-level HPI, building permits, population), regulatory context (STR rules, golden visa zones), tourism context.
  - `## Forward-looking signals (Team 4 — Forward-Looking Intelligence)` — owned by Team 4. Contains: urban planning, infrastructure pipeline, rezoning horizon, developer activity.
  - `## Combined thesis` — either team may write or update this summary section, but the author stamps it with `Last updated by: {team}` and the date. The convention is that whichever team writes last produces a synthesis reflecting both sections.
- When Team 3 writes a neighborhood note: it writes its own section, reads Team 4's section if present (never modifies it), and may update the combined thesis section with a note that "Team 4's forward-looking signals have not yet been produced for this geography" if Team 4 has not yet written here.
- When Team 4 writes a neighborhood note: symmetric approach — it writes its own section, reads Team 3's section if present, and may update the combined thesis.
- **Neither team deletes or overwrites the other's section.**
- This coordination model avoids a synchronous build dependency (Team 3 can write its section without waiting for Team 4, and vice versa) while keeping the note coherent for human readers.

The team does **not** write to `vault/10-properties/`, `vault/15-market-scans/`, `vault/40-forecasts/`, `vault/50-regulations/`, `vault/70-buyer-briefs/`, or `vault/80-deal-pipeline/`.

Note structure (frontmatter, summary, investment thesis, indicator tables, regulatory context, related links) follows master_plan §10.3. The frontmatter ties the note to its Postgres row. Wiki-links cross-reference related entities.

### 7.3 Raw artifacts

| Path | Contents |
|---|---|
| `shared/artifacts/{YYYY-MM-DD}/macro-{country}-{source}-{series}.pdf` | Downloaded PDF press releases (BoG RPPI, CBC RPPI, INE PT HPI, BdE Real Estate Synthesis, etc.) |
| `shared/artifacts/{YYYY-MM-DD}/macro-{country}-{source}-{series}.xlsx` | Downloaded Excel data tables (ELSTAT permits, CYSTAT HPI, INE ES IPV, Registradores IPVVR, etc.) |
| `shared/artifacts/{YYYY-MM-DD}/macro-{country}-{source}-{series}.csv` | Downloaded CSV or JSON-API exports (BIS bulk CSV, ECB Data Portal JSON, Eurostat SDMX exports, datos.gob.es JSON) |

Naming and metadata are subject to a shared convention to be ratified in plan doc 12 / 14. The current commitment: every raw artifact is traceable to its source URL and release date via its filename and a sidecar provenance record in the manifest.

### 7.4 Manifest

One manifest per channel task, written to:

```
shared/inbox/{manifest_id}.md
```

**Schema:** master_plan §7. **This document does not redefine it.** What the Macro Researcher always populates:

- `manifest_id`, `team: macro-researcher`, `run_started`, `run_completed`
- `trigger.type: channel-task`, `trigger.channel: meta-to-macro-researcher`, `trigger.task_id: TASK-NNN`
- `status`: `completed` | `partial` | `failed`
- `confidence`: `high` | `medium` | `low` — the run-level summary. Run-level confidence always uses the `high | medium | low` scale (decisions file OQ #2 closure); per-indicator confidences live on the `macro_indicators` rows and vault frontmatter, not repeated in the manifest header.
- "Run summary" + "Key findings" sections — narrative covering: geographies refreshed, key indicator movements, any significant signals surfaced, coverage gaps declared
- Postgres-writes table (§7.1)
- Vault-writes table (§7.2)
- Raw-files table (§7.3)
- Sources-consulted list — every URL fetched, every Postgres row read, every vault note read
- **Indicator delta table** — for each indicator series refreshed, the prior value, the current value, the delta, and whether this is a first-release or revised reading. This is the primary actionable output for the meta-orchestrator.
- Open-issues / flags — structural breaks noted, series with methodology changes, coverage gaps at requested granularity (see §10), sources that returned errors
- Suggested-next-actions — typically "Forward to Team 4 to add forward-looking signals for {geography}" or "Team 1 should re-run analysis for {listing} now that the CY Limassol macro thesis has been updated"
- Costs

### 7.5 Channel reply

Per master_plan §8.5, the team appends a `**Reply:**` paragraph and flips the TASK block to `Status: Done` (or `Failed` / `Blocked` per §10). The reply is **conversational and brief** (3–6 sentences); the manifest is the structured record. The reply links to the manifest.

Example reply (for guidance, not a template):

> Done. Macro refresh for Limassol district, Cyprus. DLS sales up 18% YoY (Q1 2026), RPPI at 152.9 (2015=100, +9.4% YoY) — confidence: high. Paphos district tourism 31.5% of CY total; CTO confirms 4.04M arrivals 2024 (+5.1%). One flag: sub-district granularity unavailable from free sources; neighbourhood thesis is district-level only. Team 4 forward-looking signals not yet present in the neighborhood note — suggested next action in manifest. See manifest for full indicator delta table.

---

## 8. Data sources

The full inventory — URLs, coverage, language, access type, cadence, latency, granularity, format, and confidence — is in:

```
development/research/data-sources-macro-researcher.md
```

(version 0.1, dated 2026-05-07). Cross-team source consistency context is in:

```
development/research/data-sources-property-analyzer.md
development/research/data-sources-market-scanner.md
```

This plan does **not** duplicate those documents; it summarises the top sources per country, the cross-country sources, and the structural gaps the team should expect to hit first.

### 8.1 Top free-public macro sources per country

The sources named below are listed as **current top free starting sources only**, not as committed integrations. The canonical inventory and access policy live in `development/research/data-sources-macro-researcher.md` and ultimately in plan doc 13 (Data Sources); this section is a snapshot for orientation.

Per the cited research §6.1:

- **Greece** — Bank of Greece RPPI (https://www.bankofgreece.gr/en/statistics/real-estate-market/) — only authoritative, nationally-published, transaction-derived residential property price index; quarterly; 4 sub-regions (Athens, Thessaloniki, other cities, rest); series from 2009; English available. ELSTAT Building Permits (monthly, NUTS-2 breakdown, leading supply indicator). INSETE Inbound Tourism Data Portal (annual; 13-region breakdown; Excel download; sole comprehensive source for regional tourism flows critical for coastal/island STR yield context).
- **Cyprus** — DLS Sales Statistics (https://portal.dls.moi.gov.cy/en/stats_category/enimerosi/statistika/poliseon/) — monthly; 5 districts; document counts + aggregate values; best free district-level transaction proxy of all four countries; low latency (~3–4 weeks). Central Bank of Cyprus RPPI (quarterly; national; series from 2006; English). CYSTAT Tourism Statistics (monthly; 5-district breakdown; essential for resort-area STR yield context).
- **Portugal** — INE House Price Index / IPHab (quarterly; NUTS-2 + NUTS-3 + 24 large municipalities; transaction-based; Eurostat-harmonised; series from 2009; best-granularity free price index of the four countries). INE Bank Appraisal Values (monthly; NUTS-2 + selected municipalities; higher-frequency companion to the quarterly IPHab). Banco de Portugal Financial Stability Report (semi-annual; housing-sector credit exposure, LTVs, household debt; authoritative narrative on systemic risk).
- **Spain** — Colegio de Registradores IPVVR (quarterly; province-level, 52 provinces; transaction-derived from registered sales deeds; most rigorous free transaction-based index for Spain; series from 2007; English summary). INE ES IPV (quarterly; all 17 autonomous communities; notarial-transaction basis; Eurostat-harmonised). Ministerio Transportes Valor tasado / datos.gob.es JSON API (quarterly; autonomous community + municipalities >25k, ~200+ localities; longest free time series in Spain from 1987; machine-readable via datos.gob.es JSON API; unique sub-CCAA granularity).

### 8.2 Top cross-country / EU-level sources

Per the cited research §6.2:

1. **BIS Residential Property Price Statistics** (https://www.bis.org/statistics/pp_residential.htm) — Quarterly nominal + real HPI for all four countries; longest available series (ES back to 1970s); gold standard for long-run cross-country comparison; bulk CSV download; BIS-harmonised from national central-bank sources.
2. **Eurostat House Price Index (teicp270 / prc_hpi_q)** (https://ec.europa.eu/eurostat/databrowser/view/teicp270/) — Quarterly; all four countries; NUTS-2 breakdown where countries report; SDMX API; Eurostat-harmonised; best for EU-benchmarked cross-country comparison.
3. **ECB Data Portal RESR series** (https://data.ecb.europa.eu/data/data-categories/prices-macroeconomic-and-sectoral-statistics/other-prices-and-costs/property-prices/residential-property-prices) — Quarterly; all four countries confirmed current through Q4 2025; JSON API; BIS/Eurostat harmonised; easiest programmatic access of the three.

**Anti-pattern:** OECD and IMF should be used as comparison and narrative tools only — they aggregate from national sources with additional processing lag and loss of detail. Do not cite OECD/IMF as the authoritative data source for any individual country when the national source (ELSTAT, CYSTAT, INE, BdE) is available and more current.

### 8.3 Structural macro gaps and infrastructure triggers

Per the cited research §6.3, the coverage walls the Macro Researcher is most likely to hit. Each is a **future-infrastructure trigger** under master_plan §4.2 (build-only-what's-demanded). None is built speculatively.

| Gap | Countries affected | Severity | Likely future trigger |
|---|---|---|---|
| Neighborhood-level price data | All four | High | No national statistics office publishes neighborhood/postcode-level free indices. Finest granularity: INE PT (NUTS-3 + 24 large municipalities), Ministerio ES (municipalities >25k), BoG GR (4 sub-regions), CYSTAT CY (5 districts). For neighborhood-level work, Team 3 must declare the gap and fall back to the finest available granularity. |
| Greek cadastre / data quality | GR | High | BoG RPPI biased toward financed transactions; cash purchases (common for HNW international buyers) underrepresented. GR macro theses should carry `confidence: medium` ceiling as a default, pending doc 17 calibration decision (see §13 MR-3). |
| Per-property transaction prices | All four | High | Not published publicly by any country. Team 3 uses aggregate indices only; per-property price discovery is Teams 1/2 territory. |
| Real-time / high-frequency macro signal | All four | High | All official sources are quarterly at best (RPPI, HPI, LFS). Monthly series exist for permits, tourism, bank appraisals (PT), but with 5–8 week latency. No free real-time macro signal available. |
| Free rental-yield series | All four | High | No national statistics office publishes residential rental-yield series for free. Team 3 can estimate yield proxies from bank appraisal data + listing portal rents (Teams 1/2 territory), but cannot produce authoritative free yield series independently. |
| Sub-municipality permit data (Spain) | ES | Med | INE ES and Ministerio publish permits at province level only; municipality-level supply pipeline for specific cities (Marbella, Palma) requires local ayuntamiento data — scattered across 8,000+ council portals. |
| Island-level monthly tourism (Greece) | GR | Med | ELSTAT tourism reaches NUTS-2 monthly but not specific islands (Mykonos, Santorini, Corfu). INSETE provides island-level data annually only. For island-specific STR yield analysis, Team 3 must combine regional data with listing-portal signals from Teams 1/2. |
| Sub-district granularity (Cyprus) | CY | Med | DLS and CYSTAT publish at 5-district level only. Town/resort analysis (Limassol Marina vs Limassol city centre) requires supplementing free data with listing-portal signals. |

### 8.4 Paid sources

Per master_plan §17, paid sources (Confidencial Imobiliário full historical data, Idealista Data commercial tier, KPMG Cyprus reports, Predial Online certidão) are **out of scope in v1**. The cited research documents them for completeness only. The Macro Researcher must not invoke any paid endpoint without explicit Slava approval.

### 8.5 Source-cycle hygiene

Per the cited research §8 (Research date and disclaimer), any URL in the source inventory older than 90 days needs a live re-check before being relied on for a deal-relevant macro thesis. The team surfaces stale-URL warnings via the manifest's open-issues field. Key structural notes from the research document:

- CYSTAT revised HPI methodology December 2025 — structural break; flag in any CY price-trend analysis.
- Spain's IPV rebasing to 2025=100 from Q1 2026 — series comparison across the base year requires splicing.
- Portugal's NHR regime ended March 2025 (replaced by IFICI) — any PT HNW buyer demand analysis referencing historical NHR data must be rebased.
- Spain's golden visa ended April 2025 — suppression effect on prime urban supply may not yet be visible in published indices.
- Greece's golden visa restrictions (€800k floor in prime areas) and STR ban in designated Athens districts (from January 2025) are material to Athens neighborhood theses.

---

## 9. Workflow

The standard channel-task lifecycle (`Pending` → `In progress` → `Done` | `Failed` | `Blocked`) is master_plan §8.4. The read-detection algorithm is master_plan §8.7. This section specifies what the Macro Researcher does *between pickup and reply*.

### 9.1 Single-task workflow

1. **Pick up.** Orchestrator scans `shared/channels/meta-to-macro-researcher.md` for `Status: Pending`, picks the oldest (master_plan §8.7).
2. **Acknowledge.** Flip the TASK block to `Status: In progress`. Stamp `author: macro-researcher` and the timestamp.
3. **Resolve inputs.**
   - Read the task instruction to determine: requested geography (country / region / city / neighborhood), indicator set requested, buyer brief reference if any.
   - Read the referenced buyer brief(s) from `shared/briefs/active/{brief_id}.md` if referenced. Extract investment profile context. If brief is missing → `Blocked`.
   - Read the prior macro records: query Postgres `macro_indicators` and `markets` / `neighborhoods` for the requested geography to determine what already exists and what needs refreshing.
   - Read any existing vault notes for the requested geography (read the existing `vault/20-markets/` or `vault/30-neighborhoods/` note if present) to understand prior narrative context.
   - If a neighborhood note is requested and Team 4 has already written its sections, read those before writing Team 3's sections.
4. **Fetch macro indicators.** Country-data-fetcher retrieves the latest release for each requested indicator and source applicable to the requested geography. Archives raw files (PDFs, Excel, CSV, JSON) to `shared/artifacts/{YYYY-MM-DD}/`. If a source blocks access or returns an error → log as open-issue; continue with remaining sources; do not abort.
5. **Aggregate and dedup.** Index-aggregator receives raw data from the country-data-fetcher(s). Resolves overlapping series (ECB SDW + national central bank both publishing RPPI for the same country) using the dedup + `source_count` principle. Produces a unified, versioned indicator snapshot. Flags structural breaks and methodology changes (e.g., CYSTAT 2025 revision, INE ES IPV rebase).
6. **Write Postgres (Philosophy 3 pairing step — part 1).** The orchestrator (or its delegated skills) writes:
   - `macro_indicators`: INSERT new versioned rows for each indicator observed (never overwrite prior rows).
   - `markets` or `neighborhoods`: INSERT new entity or UPSERT if geography already exists as an entity.
   - `signals`: INSERT any significant signals (threshold crossings, YoY anomalies, regulatory events).
7. **Write vault (Philosophy 3 pairing step — part 2).** Narrative-writer composes or updates:
   - `vault/20-markets/{country}-{city}.md` (or `{country}-{region}.md`): the Philosophy-3 entity note paired with the `markets` Postgres row. Written in the same step as the Postgres write — never separately.
   - `vault/30-neighborhoods/{country}-{city}-{neighborhood}.md` if a neighborhood was requested: write only the `## Macro context (Team 3 — Macro Researcher)` section and optionally update the `## Combined thesis` section. Do not modify the `## Forward-looking signals (Team 4 — Forward-Looking Intelligence)` section.
   - `vault/60-research-notes/...` if the task is a cross-country essay.
   - `vault/99-runs/...`: short run log.
8. **Write the manifest.** Manifest-writer produces `shared/inbox/{manifest_id}.md` per master_plan §7, populating every section listed in §7.4 above, including the indicator delta table.
9. **Reply on the channel.** Append a brief conversational `**Reply:**` paragraph to the TASK block, flip `Status:` to `Done`, link the manifest path. Stamp `Completed: ...` and `author: macro-researcher`.
10. **Stop.** End the run; the session may then pick up the next `Status: Pending` or end.

### 9.2 What the team explicitly does *not* do mid-task

- Open new TASKs to other teams. (That is the meta-orchestrator's job. The Macro Researcher *suggests* next actions — "notify Team 4 to add forward-looking signals for Limassol" — in its manifest; it does not write to other teams' channels.)
- Overwrite existing `macro_indicators` rows. (Insert-versioned only.)
- Write to Postgres tables owned by other teams.
- Write to `vault/10-properties/`, `vault/15-market-scans/`, `vault/40-forecasts/`, `vault/50-regulations/`, `vault/70-buyer-briefs/`, or `vault/80-deal-pipeline/`.
- Modify Team 4's sections in `vault/30-neighborhoods/` notes.
- Touch `shared/outbox/`. (Meta-orchestrator's job.)

---

## 10. Failure modes

Every failure must be surfaced via channel `Status` *and* a manifest entry. The team never silently degrades.

| Failure | Channel status | Manifest signal | Suggested resolution path |
|---|---|---|---|
| Source returns 403 / anti-bot block (e.g. BoG Open Data portal automated fetch) | `Done` (partial) | `status: partial`; open-issue: "needs credentialed-fetch / anti-bot bypass capability (shape TBD in doc 11 / 13) — {source} blocked"; run proceeds with remaining sources | Build-on-demand per decisions file OQ #3 closure: `Status: Blocked` if coverage critically thin; Slava decides. For BoG, human-browser access to the same data is confirmed viable — manual fallback acceptable for v1. |
| Source URL returns 404 or has changed (stale URL in inventory) | `Done` (partial) | open-issue: "stale URL: {source} — 404; last verified {date}" | Surface to research team for URL refresh; proceed with remaining sources. |
| Requested granularity not available in free sources (e.g., neighborhood-level HPI) | `Done` | open-issue: "Requested granularity not available in free sources; thesis produced at {available granularity} level (e.g., NUTS-3)" | Proceed; declare the granularity ceiling in the vault note and manifest. Suggest in manifest that listing-portal signals from Teams 1/2 can supplement. |
| Buyer brief missing or unreadable | `Blocked` | `status: failed`; open-issue: "brief reference {id} not found" | Meta-orchestrator must repair the brief reference before re-issuing. |
| Structural break or methodology revision in indicator series (e.g., CYSTAT 2025 HPI revision, INE ES IPV rebase) | `Done` | open-issue: "Structural break flagged: {series} revised {date}; prior comparisons require splicing"; confidence flagged in affected rows | Flag in vault note under the relevant indicator. Suggest in manifest whether historical comparison needs to be re-built from spliced series. |
| Two overlapping series cannot be reconciled (dedup-indicators finds irreconcilable divergence) | `Done` (partial) | open-issue: "Series reconciliation gap: {source A} vs {source B} diverge by {delta}; both retained with `source_count`=1 each; reconciliation deferred" | Both rows kept. Human or calibration team (doc 17) resolves methodology choice. |
| Indicator data too stale to support a confident thesis (e.g., annual data last updated >12 months ago) | `Done` | open-issue: "Staleness flag: {series} last release {date} — thesis produced with `confidence: low` for this dimension" | Confidence downgraded on affected claim; flag in manifest. |
| Team 4 sections present in `vault/30-neighborhoods/` but Team 3 data contradicts them | `Done` | open-issue: "Potential conflict between Team 3 macro data and Team 4 narrative in {path} — flag for meta-orchestrator to adjudicate" | Do not modify Team 4's section; surface the tension explicitly in the manifest and in the combined-thesis section of the vault note. |
| Skill / sub-agent malfunction (hallucination, malformed output) | `Failed` | `status: failed`; open-issue describing what broke | Slava / dev team investigates; plan doc 14 may need revision. |

The team prefers `partial Done` over `Failed` whenever it has produced *some* defensible output. `Failed` is reserved for cases where there is nothing the meta-orchestrator can act on. `Blocked` means "I need something I don't have."

---

## 11. Dependencies on other plan docs

Dependencies split into two classes: **build prerequisites** (docs that must exist before this team can be built) and **operational prerequisites** (docs that gate evaluating / calibrating the team's outputs in production, but not building it).

### 11.1 Build prerequisites

These plan documents must be at least drafted, and ideally approved, before the Macro Researcher can be built.

| Doc | What this team needs from it |
|---|---|
| **09 — Per-Team Orchestrator Pattern** | The concrete pattern for orchestrator + sub-agents inside one Claude Code session. §5 above names roles; doc 09 specifies the routing / context-passing / result-aggregation pattern. |
| **11 — MCP Layer** | Specs for any MCP servers the team needs once it provably hits a wall — macro-data fetcher, PDF table extractor, SDMX API client, JSON API client. None pre-built per master_plan §4.2 (build-only-what's-demanded). |
| **12 — Memory & Storage** | Concrete schemas for `markets`, `neighborhoods`, `macro_indicators`, `signals`; the vault folder `_README.md` for `vault/20-markets/` and `vault/30-neighborhoods/`; conventions for `shared/artifacts/{date}/` naming; vault co-write policy for `vault/30-neighborhoods/` encoded in the folder's `_README.md`. |
| **13 — Data Sources** | Per-country source-access specifics, scraping policy, data format handling, URL-hygiene cadence, paid-source boundary. The §8 inventory in `development/research/data-sources-macro-researcher.md` feeds doc 13. |
| **14 — Skills Library** | Internals (prompt + tool surface + I/O contract) for every skill named in §6. |
| **15 — Manifest + Channel Schemas (formal spec)** | The formal validation spec for what master_plan §7 / §8 describe informally. The team will validate its manifests and channel updates against it. |
| **16 — Build Sequence** | Decides when this team is built relative to the others. Until then, status remains "planned, not built." |

**Team 4 (Forward-Looking Intelligence) relationship:** Team 3 and Team 4 co-write `vault/30-neighborhoods/`. The section-ownership coordination model is specified in §7.2 above and does not require Team 4 to be built before Team 3 — each team writes only its own sections and reads but does not modify the other's. Team 4 is therefore **not a hard build prerequisite** for Team 3. However, plan doc 04 (Forward-Looking Intelligence) should be reviewed before Team 3 is built to confirm the section-ownership model is acceptable to Team 4's design. If plan doc 04 proposes a different coordination model that conflicts with §7.2, this must be resolved before either team is built.

**Team 1 (Property Analyzer) and Team 2 (Market Scanner) relationships:** Both consume Team 3's outputs (`vault/20-markets/`, `vault/30-neighborhoods/`, Postgres `markets` / `neighborhoods` rows) as read-only context. They are downstream consumers, not upstream providers. Team 3 produces standalone narrative value — its outputs are useful research artifacts even before Teams 1 or 2 exist. Accordingly, **Teams 1 and 2 are NOT hard build prerequisites for Team 3**. (This is the principle from Desicion-task-9.md §5: downstream-team is a build prerequisite for upstream-team when the upstream team's outputs require a specific destination to be useful. Team 3's outputs are useful independently — vault notes and Postgres rows can be read by human team members and the meta-orchestrator even without Teams 1 or 2 being operational.)

### 11.2 Operational prerequisites (consumption dependencies)

These plan documents do not gate building this team but gate evaluating and improving it once it is running.

| Doc | Relationship |
|---|---|
| **17 — Testing & Calibration Strategy** | Defines confidence-level calibration, backtest harness, and accuracy metrics for macro forecasts (e.g., "did the Macro Researcher's Q1 2026 price-growth thesis match the Q2 2026 actual index?"). The team's `macro_indicators` records and `signals` are inputs to Team 8 (Calibration). Doc 17 is a **consumption dependency** — not a build prerequisite. |
| **10 — Meta-Orchestrator** | The meta-orchestrator is the downstream consumer of every manifest the Macro Researcher writes and the coordinator that routes the team's neighborhood-update suggestions to Team 4. The full routing loop only closes when the meta-orchestrator is operational. |

The team does **not** depend on docs 18 / 19 / 20 (Future state). It can be built and run without them.

### 11.3 Recommendation on doc 01 OQ #1: Should Team 1 write to `vault/30-neighborhoods/`?

Doc 01 §13 OQ #1 asked whether Property Analyzer (Team 1) should ever write (append-only) to `vault/30-neighborhoods/`, or be strictly read-only. The question was deferred to doc 03 for a recommendation, as Team 3 is the primary owner of that folder alongside Team 4.

**Recommendation: Hold the line at read-only for Team 1. No append-only carve-out.**

**Reasoning:**

The two candidate paths were:

- **Hold the line at read-only:** Team 1 surfaces neighborhood-level signals via manifest open-issues / suggested-next-actions, the meta-team routes to Team 3 or Team 4 as a TASK. Cleaner separation; slower turnaround.
- **Allow append-only carve-out:** Team 1 may append to a `## Property Analyzer addenda` section. Faster turnaround; risks information drift.

The recommendation is to hold the line at read-only for three reasons:

1. **Drift risk is real, not theoretical.** `vault/30-neighborhoods/` is co-written by two teams (Team 3 and Team 4) under a section-ownership model that is already complex enough to warrant its own coordination protocol (§7.2). Adding a third writer (Team 1) with a different information type and write-trigger (per-listing analysis rather than macro-level research) increases the surface area for incoherence. A team writing an addendum to a neighborhood note based on a single listing analysis may contradict the macro thesis without realising it.
2. **The slower turnaround is acceptable.** The manifest open-issues → meta-team → Team 3 TASK routing path adds one additional human-launched team session between "Team 1 surfaces a neighborhood signal" and "the signal lands in the vault note." For v1 with manual activation and 8–15 deals per year, this latency is tolerable. The productivity cost of the addendum model (drift recovery, version confusion) exceeds the benefit.
3. **Team 3 already has a mechanism for receiving these inputs.** The manifest's `suggested-next-actions` field is designed precisely for this — "Forward to Macro Researcher: Estrela neighborhood seeing new premium micro-market; worth updating the neighborhood thesis." The meta-orchestrator reads this and issues a TASK. This is the correct path.

**Implication:** Team 1 remains strictly read-only on `vault/30-neighborhoods/`. This closes OQ #1 with path (a) — hold the line. Slava ratifies at this document's approval gate. If Slava approves, OQ #1 should be removed from plan doc 01 §13 (or marked Closed), and the `vault/30-neighborhoods/_README.md` written under plan doc 12 should specify exactly three authorised writers: Team 3 (Macro Researcher), Team 4 (Forward-Looking Intelligence), and no others.

---

## 12. Conflicts with master_plan

**No conflicts with master_plan v0.5.**

Team 3's vault writes (`vault/20-markets/`, `vault/30-neighborhoods/`, `vault/60-research-notes/`, `vault/99-runs/`) are all within the scope of master_plan §10.2's stated writers. The `vault/30-neighborhoods/` co-write with Team 4 is consistent with master_plan §10.2 (which lists "Macro Researcher + Forward-Looking" as writers of that folder). Writes to `vault/60-research-notes/` are also within scope per master_plan §10.2's "any team can write here for non-entity essays" policy — no conflict; this acknowledgment is for completeness of the non-conflict record. No new vault folder is proposed — existing folders cover Team 3's outputs exactly.

**On the doc 01 OQ #1 recommendation (§11.3 above):** The recommendation to hold Team 1 at read-only is fully consistent with master_plan §10.2's current writer policy. No master_plan change is required to implement it. The `vault/30-neighborhoods/_README.md` (written under plan doc 12) will codify the three-author model (Team 3, Team 4, no others) as the authoritative statement.

**On channel filenames:** The channel filename `meta-to-macro-researcher.md` used throughout this document reflects the ASCII convention from `development/FounderDesicions/Desicion-task-5.md` §3 sanity-check 2, which supersedes the `↔` glyph convention in master_plan v0.5. This is not a new conflict; the decisions file is the constitutional supplement and this document applies it.

---

## 13. Open questions

| # | Question | Proposed deferral / resolution point | Owner |
|---|---|---|---|
| MR-1 | **Neighborhood-level thesis with thin free data.** When Team 3 is asked for a neighborhood macro thesis and free official data stops at NUTS-3 or municipality level (which is often far coarser than the neighborhood in question), how should the vault note declare the gap? Should there be a standard "macro coverage ceiling" frontmatter field (e.g., `macro_granularity: NUTS-3`) so Team 1 can check before assuming a neighborhood note has street-level data? | Defer to plan doc 12 (Memory & Storage — vault schema) and plan doc 15 (Manifest + Channel Schemas). | Dev team |
| MR-2 | **RFC against closed OQ #2 (confidence scale).** The current `high | medium | low` scale is uniform per decisions file OQ #2 closure. For macro indicator series, there may be value in tracking a separate "data-freshness" dimension (e.g., a series that is `high` confidence in methodology but `medium` confidence in recency because it is 8 months stale). This is not a finer confidence scale — it is an orthogonal dimension. This document does not introduce it unilaterally; it flags it as a question for doc 17 (Testing & Calibration) to evaluate and either close or raise as a formal RFC against the OQ #2 decision. | Defer to plan doc 17. Do not resolve here. If doc 17 proposes a data-freshness dimension, it must frame it as an RFC against the OQ #2 decisions-file closure. | Calibration team / Slava |
| MR-3 | **Greece macro confidence ceiling.** The data-sources research (§6.3) notes that GR free macro coverage has structurally lower granularity and the BoG RPPI is biased toward financed transactions. Should all GR macro theses carry a default `confidence: medium` ceiling (similar to the GR cadastre ceiling discussed in doc 01 OQ #7), or should confidence be set claim-by-claim? If a per-claim approach is used, the risk is that the meta-team's manifest-level `confidence` field underrepresents the structural weakness. | Defer to plan doc 17 (Testing & Calibration). Ratify in this team's CLAUDE.md when built. The recommendation (not binding until doc 17 resolves) is to default GR macro theses to `confidence: medium` ceiling unless the specific claim is sourced from a Eurostat-harmonised series. | Slava + Calibration |
| MR-4 | **`vault/30-neighborhoods/` combined-thesis section — who writes it?** §7.2 specifies that either team may write the `## Combined thesis` section, with a `Last updated by: {team}` stamp. The risk is that if Team 4 updates its forward-looking section but does not update the combined thesis, the combined thesis may drift out of date. Should there be a rule that the team that makes the *most recent* substantive change is *required* (not merely permitted) to update the combined thesis? | Defer to plan doc 12 (Memory & Storage — `vault/30-neighborhoods/_README.md` spec) and plan doc 04 (Forward-Looking Intelligence — confirm the coordination model from Team 4's perspective). | Dev team + Plan doc 04 author |
| MR-5 | **Series versioning in `macro_indicators`.** The versioning commitment (insert-never-overwrite) is fixed. But what constitutes a "new release" that warrants a new row vs a minor correction that should be noted on the existing row? E.g., a national statistics office corrects a typo in a published table: new row, or addendum note on existing row? | Defer to plan doc 12 (Memory & Storage — `macro_indicators` schema). The schema author should define `release_type` values (first / revised / final / correction) and specify which warrant a new row. | Dev team |
| MR-6 | **Macro indicator refresh cadence.** When Team 3 is asked to "run a full macro refresh for Portugal," should it re-fetch every indicator series regardless of whether a new release is due, or use the known cadence (e.g., skip INE HPI if it's been < 60 days since the last pull and no new release is due)? A cadence-aware refresh avoids redundant fetches; a brute-force refresh ensures completeness. | Defer to the team's CLAUDE.md (runtime config) and plan doc 09 (orchestrator pattern). Resolve before the team is built. | Dev team |
| MR-7 | **`shared/artifacts/` retention for macro data files.** Macro PDFs and Excel files are fewer in number than scan-tier HTML, but some (multi-decade BIS bulk CSV, Eurostat SDMX exports) can be large. Retention policy for macro-tier artifacts may differ from listing-tier artifacts. | Defer to plan doc 12 (Memory & Storage). | Slava |

---

## 14. Document control

| Field | Value |
|---|---|
| Document ID | 03-macro-researcher |
| Version | 0.2 |
| Author | Claude (plan-author) for Slava |
| Review status | Approved |
| Approved by | Slava (via Claude navigator-mode delegation per `slava-prefers-navigator-mode` memory) |
| Approved date | 2026-05-07 |
| Reviewers | Slava, founding partners |
| Approval gate | Slava sign-off (cleared 2026-05-07 via `Desicion-task-13.md`) |
| Last updated | 2026-05-07 |
| Master_plan version reviewed against | 0.5 |
| Decisions files reviewed against | `development/FounderDesicions/Desicion-task-5.md` (v1.0 final, 2026-05-07), `development/FounderDesicions/Desicion-task-9.md` (v1.0 final, 2026-05-07), and `development/FounderDesicions/Desicion-task-13.md` (v1.0 final, 2026-05-07 — closes doc 01 OQ #1; ratifies §11.3 read-only recommendation) — constitutional supplements to master_plan v0.5 |
| References | `development/plans/master_plan.md` (constitution, v0.5); `development/plans/01-property-analyzer.md` (canonical Phase B template, v0.2, approved 2026-05-07); `development/plans/02-market-scanner.md` (Phase B exemplar, v0.2, approved 2026-05-07); `development/research/data-sources-macro-researcher.md` (v0.1, 2026-05-07); `development/research/data-sources-property-analyzer.md` (cross-team source consistency, v0.1, 2026-05-06); `development/research/data-sources-market-scanner.md` (cross-team source consistency, v0.1, 2026-05-07); `development/research/review-03-macro-researcher.md` (v0.1 review, 2026-05-07); `development/FounderDesicions/Desicion-task-5.md` (Slava decisions on doc 01); `development/FounderDesicions/Desicion-task-9.md` (Slava decisions on doc 02) |

---

## Changelog

### v0.2 — 2026-05-07

Applied the plan-reviewer's findings from `development/research/review-03-macro-researcher.md` (verdict: APPROVE WITH MINOR FIXES; 0 Critical, 0 Major, 3 Minor). All Minor findings addressed; none skipped.

| Finding | Severity | Resolution |
|---|---|---|
| **F-01** — §7.1 `markets` and `neighborhoods` table "What it records" cells enumerated specific logical field names, tipping into doc 12's schema territory (same category as F-05 from the doc-01 review) | Minor | Replaced the specific field enumeration in both table rows with a higher-level logical description using the "(Structured fields TBD in doc 12; logically: …)" pattern. `markets` row now reads: "geography identification, administrative level, key macro indicators, confidence, provenance." `neighborhoods` row now reads: "neighborhood identification, parent market reference, key indicators, confidence, provenance." Mirrors the fix applied to doc 01 v0.2 (F-05). |
| **F-02** — §7.1 versioning invariant paragraph hard-coded the column name `release_type` (and values `revised`, `final`, `first`) before doc 12 has ratified the schema; OQ MR-5 in §13 explicitly defers these values to doc 12 | Minor | Replaced "`release_type: revised` (or `final`) alongside the existing `release_type: first` row" with "a new row marked as a revised release alongside the existing first-release row — specific release-type field values deferred to plan doc 12 (see §13 MR-5)." Conceptual versioning behavior preserved; column-name commitment removed. |
| **F-03** — §12 listed the team's vault writes as `vault/20-markets/`, `vault/30-neighborhoods/`, `vault/99-runs/` but omitted `vault/60-research-notes/`, which the team also writes to (§7.2 third table row, §9.1 step 7); the omission left the non-conflict record incomplete | Minor | Added `vault/60-research-notes/` to the vault-writes enumeration in §12 and added one sentence acknowledging these writes are within scope per master_plan §10.2's "any team can write here for non-entity essays" policy. No conflict exists; the addition is for completeness of the non-conflict record. |

**Skipped:** none.

**Status:** unchanged — `Draft — awaiting Slava review`. Version bump 0.1 → 0.2 records that the plan-reviewer's findings have been applied; Slava remains the approval gate per master_plan §13.

**Next checkpoint:** Slava review of v0.2 (task-05).
