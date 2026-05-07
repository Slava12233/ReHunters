# 04 — Team 4: Forward-Looking Intelligence

**Version:** 0.2
**Status:** Draft — awaiting Slava review
**Owner:** Slava (founder)
**Last updated:** 2026-05-07

---

## 1. What this document is

This is the **plan for Team 4 — Forward-Looking Intelligence**, the fourth Phase B team plan under `development/plans/`. It specifies the team's mission, sub-agent structure inside a single Claude Code session, the skills it relies on, the inputs it consumes, the outputs it produces and where they land, the data sources it draws on per country, the workflow that takes a single channel task from `Status: Pending` to `Status: Done`, the failure modes it must handle, and the dependencies on other plan documents that gate its build.

This document does **not** redefine the manifest schema (master_plan §7), the channel schema (master_plan §8), the Postgres schema (deferred to plan doc 12), the MCP servers or scrapers (deferred to docs 11 / 13), the skill internals (doc 14), or the build sequence (doc 16). Where those concerns surface, this document points to the appropriate downstream plan.

Team 4 is **forward-looking, not backward-looking**: it tracks what is announced, planned, and regulated for the future, not what has already happened in price indices or listing portals. Backward-looking macro intelligence — RPPI, HPI, building permits as lagging indicators, transaction volumes — belongs to Team 3 (Macro Researcher). Realised market prices and listing analysis belong to Teams 1 and 2. This distinction is the most important sentence in this document. Any drift toward retrospective macro statistics, per-property analysis, or portal scanning means the wrong team is doing the work.

This document also closes **Open Question MR-4 from plan doc 03 v0.2** (§13 MR-4: when one team's section of a `vault/30-neighborhoods/` note is materially changed, is the other team *required* or only *permitted* to refresh its section?). The recommendation is in §11.3.

For audit clarity: this document follows the 14-section Phase B team-plan template locked in by `development/plans/01-property-analyzer.md` v0.2 (approved 2026-05-07) and the decisions recorded in `development/FounderDesicions/Desicion-task-5.md`, `development/FounderDesicions/Desicion-task-9.md`, and `development/FounderDesicions/Desicion-task-13.md`. The sections in order are: (1) what this document is, (2) team mission, (3) in/out of scope, (4) inputs, (5) sub-agent structure, (6) skills, (7) outputs, (8) data sources, (9) workflow, (10) failure modes, (11) dependencies on other plan docs, (12) conflicts with master_plan, (13) open questions, (14) document control.

---

## 2. Team mission

The Forward-Looking Intelligence team produces **probabilistic, citation-grade forecasts and regulatory horizon analyses** for every geography in REHunter's scope — country, region, city, and neighborhood — across Greece, Cyprus, Portugal, and Spain. It monitors government gazettes, planning authorities, transport infrastructure managers, tourism bodies, and EU-level announcement sources for events that have not yet occurred but are formally announced: planned metro lines, airport expansions, zoning reclassifications, golden-visa rule changes, STR regulatory swings, new tax regimes, and RRF-driven policy reform timelines. It then synthesises those announced events with backward-looking macro context (read from Team 3's outputs) into forward-dated probabilistic forecasts, expressed via the `high | medium | low` confidence scale.

In more precise terms:

- It monitors irregular-cadence announcement sources — government gazettes, infrastructure project sites, investment promotion portals, EU-level databases — rather than periodic statistical releases. The signal is the announcement event, not the time series.
- It produces **regulatory horizon notes**: for each regulatory event detected (a golden-visa threshold change, an STR ban zone, an objective-value update), it records the event, the effective date, the lead time, and the confidence that it will materialise as announced.
- It produces **infrastructure horizon notes**: for each planned infrastructure investment (metro extension, airport expansion, motorway, HSR corridor), it records the project, the gazetted or EIB-financed status, the timeline, and the anticipated property-market impact zone.
- It synthesises regulatory and infrastructure horizons with Team 3's backward-looking macro context into **probabilistic forecasts**: directional predictions about price trends, STR yield capacity, golden-visa demand flows, and neighborhood desirability shifts, expressed via the three-bucket confidence scale.
- It co-writes `vault/30-neighborhoods/` notes with Team 3 (Macro Researcher), under the coordination protocol locked in by `development/FounderDesicions/Desicion-task-13.md` §3 sanity-check 1 and documented in plan doc 03 §7.2.
- It does **not** scan listing portals, produce per-property pricing analysis, or produce backward-looking macro statistics.
- It does **not** make deterministic predictions. All forecasts are probabilistic, expressed via `high | medium | low` confidence. Any proposal to introduce numerical probability fields is an RFC against decisions file OQ #2 closure, not a default.

In one paragraph: the Forward-Looking Intelligence team is REHunter's "strategy desk" — the announcement-monitoring, forecast-synthesising engine that ensures every investor brief and neighborhood note is grounded in what the regulatory and infrastructure landscape is becoming, not only what it currently is, giving HNW buyers the lead time to act ahead of the market across all four target countries.

---

## 3. In scope / out of scope

| Concern | In scope (this team) | Out of scope (where it lives instead) |
|---|---|---|
| Monitoring government gazettes for regulatory change events (golden visa, STR, tax regimes, zoning) across GR/CY/PT/ES | Yes | — |
| Monitoring infrastructure project announcements (metro, airport, motorway, HSR, port) | Yes | — |
| Monitoring EU-level regulatory events (EUR-Lex, EIB project database, EC RRF milestone calendar) | Yes | — |
| Regulatory horizon notes: event, effective date, lead time, confidence level | Yes | — |
| Infrastructure horizon notes: project, status, timeline, impact zone | Yes | — |
| Forecast synthesis combining regulatory/infrastructure horizons with Team 3 macro context | Yes | — |
| Probabilistic forward-dated predictions using `high | medium | low` confidence scale | Yes | — |
| Writing `vault/40-forecasts/` and `vault/50-regulations/` notes (Team 4's primary entity folders) | Yes | — |
| Co-writing `vault/30-neighborhoods/` notes with Team 3 under locked-in coordination protocol | Yes | — |
| Writing `vault/60-research-notes/` for cross-country forward-looking essays | Yes | — |
| Backward-looking macro statistics (RPPI, HPI, building permits, transaction volumes) | No | **Team 3 — Macro Researcher** |
| Per-property pricing analysis, comparables, yield estimation at listing level | No | **Team 1 — Property Analyzer** |
| Portal scanning, candidate discovery, price-reduction detection | No | **Team 2 — Market Scanner** |
| Per-property ownership, title, liens, permit history | No | **Team 5 — Property Forensics** |
| Climate, insurance, currency, legal risk modelling | No | **Team 6 — Risk Analyst** |
| News, social sentiment, employer-move signals, demographic catalysts as live feeds | No | **Team 7 — Sentiment & Catalysts** |
| Calibration / backtesting predictions | No | **Team 8 — Calibration** |
| Buyer matching, buyer profiling | No | **Team 9 — Buyer Intelligence** (deferred, master_plan §17) |
| Cross-team orchestration, brief synthesis | No | **Meta-orchestrator** |
| Paid regulatory monitoring services (Lexology, Mondaq, Taxheaven full database, Garrigues alerts) | No | Out of scope in v1 per master_plan §17 |
| Numerical probability fields on forecast outputs | No | RFC process required; decisions file OQ #2 closure |
| Countries beyond GR/CY/PT/ES | No | master_plan §17 |

The Forward-Looking Intelligence team operates at **announcement-event and forecast-horizon level**, not at listing level or retrospective macro-statistics level. Its granularity ranges from national (a country-level golden-visa rule change) to neighborhood (a planned metro station's impact radius). Within that range, the team follows the signal — not a predetermined geographic resolution.

---

## 4. Inputs

### 4.1 Channel tasks

The team's primary input is a TASK block on its long-lived channel:

```
shared/channels/meta-to-forward-looking.md
```

**Channel format and TASK-block schema:** see master_plan §8 (long-lived channels §8.2, task schema §8.5, status state machine §8.4). This document does **not** redefine them.

**Note on channel filename:** The canonical ASCII filename `meta-to-forward-looking.md` is used throughout this document and must be used when materialising the file on disk. The `↔` glyph form used in master_plan v0.5's worked examples is superseded by the ASCII convention adopted in `development/FounderDesicions/Desicion-task-5.md` §3 sanity-check 2.

A typical Forward-Looking Intelligence task block carries one of the following task types:

| Task type | Typical instruction |
|---|---|
| Regulatory horizon scan | "Scan for golden-visa and STR regulatory changes across GR and CY in the last 60 days. Update `vault/50-regulations/GR-golden-visa.md` and `vault/50-regulations/CY-golden-visa.md`. Flag any announced changes not yet effective." |
| Infrastructure horizon note | "Athens Metro Line 4 — update the infrastructure horizon note in `vault/40-forecasts/GR-Athens-metro-line-4.md` with the latest Elliniko Metro press releases. Identify neighborhood impact zones and update relevant `vault/30-neighborhoods/GR-Athens-{neighborhood}.md` notes with Team 4's section." |
| Forecast synthesis | "Synthesise a 24-month forward-looking forecast for the Limassol, Cyprus market. Combine Team 3's macro context (read `vault/20-markets/CY-Limassol.md`) with the Hermes Airport expansion timeline and current golden-visa rules. Write to `vault/40-forecasts/CY-Limassol-2026-2028.md`." |
| Neighborhood forward-looking | "Add Team 4's forward-looking signals section to `vault/30-neighborhoods/PT-Lisbon-Estrela.md`. Cover the Lisbon Metro Red Line extension (São Sebastião–Alcântara) and any relevant Alojamento Local regulatory changes. Read Team 3's section before writing." |
| Cross-country regulatory sweep | "Run a cross-country regulatory sweep for golden-visa and HNW buyer tax regime changes across all four countries. Write a cross-country essay to `vault/60-research-notes/{date}-forward-looking-golden-visa-sweep.md`. Relevant to buyer brief {brief_id}." |
| EU-level regulatory event | "EUR-Lex: detect any new EPBD transposition milestones or STR data-sharing regulation (EU 2024/1028) implementation notices affecting GR, CY, PT, or ES in the last 90 days. Write signals to Postgres and flag any materially forward-looking items." |

### 4.2 Buyer brief context (read-only)

Where a task references a buyer brief, the team reads the brief to understand the investment profile (budget, country preferences, golden-visa interest, STR-yield vs capital-appreciation bias) and calibrates which forward-looking dimensions to emphasise. Briefs live in:

- `shared/briefs/active/{brief_id}.md` — operational copy used at runtime
- `vault/70-buyer-briefs/{brief_id}.md` — narrative copy, human-authored

The Forward-Looking Intelligence team is **read-only** on both. If a referenced brief is missing, the task transitions to `Status: Blocked` (see §10).

### 4.3 Team 3 vault reads (read-only)

The team reads Team 3's backward-looking macro context before synthesising forward-looking forecasts:

- `vault/20-markets/{country}-{city}.md` — Team 3's market-level narrative note. Read to understand current macro baseline before appending a forward-looking forecast.
- `vault/30-neighborhoods/{country}-{city}-{neighborhood}.md` — Read Team 3's section before writing Team 4's own section. Never modify Team 3's section (co-write coordination protocol per §7.2 below and plan doc 03 §7.2).

The Forward-Looking Intelligence team **reads but does not write** to `vault/20-markets/`. That folder is Team 3's territory.

### 4.4 Prior forecast and regulatory records (Postgres — read and write)

The team reads its own persistent stores (logical tables `forecasts` and `regulatory_events`, schemas deferred to plan doc 12) to:

- Determine whether a given forecast or regulatory event already has a record and whether it has been superseded by a new announcement
- Retrieve prior forecast versions for comparison and delta-reporting
- Avoid re-recording unchanged events

On write, **every new forecast version and regulatory event record is inserted as a new versioned row — never overwriting the prior record**. This is critical for calibration: Team 8 (Calibration) must be able to see what Team 4 forecast before an event materialised, not only the post-materialisation revised forecast. This is the same versioning principle from decisions file OQ #4 closure, applied to forecasts and regulatory events.

### 4.5 Optional reads from other vault folders (read-only)

Where they exist, the team reads:

- `vault/15-market-scans/{...}.md` — Market Scanner scan notes, for candidate-volume context that may inform STR-yield or demand-signal elements of a forecast. **Read-only.** `vault/15-market-scans/` is Team 2's territory (Desicion-task-9.md §3 sanity-check 1).
- `vault/80-deal-pipeline/{...}.md` — deal pipeline notes, for buyer-brief context where relevant. **Read-only.**

The Forward-Looking Intelligence team does **not** write to `vault/10-properties/`, `vault/15-market-scans/`, `vault/20-markets/`, `vault/70-buyer-briefs/`, or `vault/80-deal-pipeline/`.

---

## 5. Sub-agent structure

This team runs as **one Claude Code session** living under `teams/forward-looking/`. Per master_plan §5.2 Principle 1, sub-agents are agent invocation patterns *within that single session* — they share the session's context window, not separate processes.

The detailed orchestrator/sub-agent **pattern** (routing, context-passing, result aggregation) is the subject of plan doc 09. This section names the roles and their responsibilities; it does not specify the pattern itself.

| Sub-agent | One-line role | Skills used (all `to-be-defined-in-doc-14`) |
|---|---|---|
| **Orchestrator** | Picks next `Status: Pending` task from the channel, flips it to `In progress`, determines the task type (regulatory scan / infrastructure horizon / forecast synthesis / neighborhood forward-looking / cross-country sweep), dispatches sub-agents in sequence, aggregates outputs, writes the manifest, and replies on the channel. | `read-channel`, `write-channel`, `write-manifest` |
| **Regulatory-horizon-researcher** | Given a country and a set of regulatory domains (golden visa, STR, tax regimes, zoning, foreign-buyer), retrieves current and recently published regulatory announcements from the relevant gazettes, government portals, and EU-level sources. Extracts: event type, gazette citation, effective date, lead time, and announced change content. | `fetch-regulatory-announcements`, `archive-artifacts` |
| **Infrastructure-tracker** | Given a country and a geographic scope, retrieves current construction, procurement, and announcement status for planned infrastructure projects (metro lines, airports, motorways, ports, HSR) from infrastructure authority press releases, EIB project database, and EC RRF scoreboard. Extracts: project name, EIB/procurement status, announced timeline, impact zone. | `fetch-infrastructure-announcements`, `archive-artifacts` |
| **Forecast-synthesizer** | Combines regulatory horizon findings, infrastructure horizon findings, and Team 3's backward-looking macro context (read from `vault/20-markets/`) into a coherent, probabilistic forward-dated forecast for the requested geography and time horizon. Assigns `high | medium | low` confidence per forecast component. Identifies contradictions between Team 3's macro data and forward-looking signals. | `synthesise-forecast`, `read-market-vault-note` |
| **Narrative-writer** | Converts the forecast synthesizer's output into Obsidian vault notes: writes `vault/40-forecasts/` entity notes, `vault/50-regulations/` entity notes, Team 4's sections of `vault/30-neighborhoods/` notes (leaving Team 3's sections intact per §7.2), and any cross-country essays for `vault/60-research-notes/`. Cites every claim with source URL and confidence level. | `write-forecast-vault-note`, `write-regulation-vault-note`, `write-neighborhood-vault-note-fl-sections`, `write-research-note` |
| **Manifest-writer** | Produces the §7 manifest, populating Postgres-writes / vault-writes / raw-files / sources / open-issues / suggested-next-actions / costs. | `write-manifest` |

**Why this split:** the work decomposes naturally into "detect regulatory events → detect infrastructure events → synthesise into a forecast → write the narrative → record what happened." Each sub-agent has a focused scope. The split is not load-bearing for v1 — if plan doc 09 lands on a leaner pattern, this team adopts it.

**Note on skills scope:** skills are session-scoped, not sub-agent-scoped. The "Skills used" column is a responsibility hint, not an exclusivity claim. Exact invocation pattern is a plan doc 09 concern and is intentionally not pinned here.

---

## 6. Skills

Skills are reusable analytical capabilities (master_plan §19) configured under `teams/forward-looking/skills/` and/or in the shared skills library. **Internals are deferred to plan doc 14.** This list is the surface area required by the sub-agent structure above; plan doc 14 will decide which are team-local vs library-wide.

| Skill | One-line description | Status |
|---|---|---|
| `fetch-regulatory-announcements` | Given a country code and a set of regulatory domains (golden visa, STR zones, tax regimes, zoning decrees, foreign-buyer rules), retrieve the latest published announcements from the applicable gazette, government portal, and EU-level source. Returns: event type, gazette citation, effective date, lead time, change summary, source URL. | to-be-defined-in-doc-14 |
| `fetch-infrastructure-announcements` | Given a country code and a geographic scope, retrieve current status and timeline updates for planned infrastructure projects from infrastructure authority press releases, EIB project database, and EC RRF scoreboard. Returns: project name, status, timeline, impact zone, source URL. | to-be-defined-in-doc-14 |
| `archive-artifacts` | Write raw downloaded files (gazette PDFs, press release HTML, EIB project sheets, EC scoreboard data) to `shared/artifacts/{YYYY-MM-DD}/` with provenance metadata. (Shared library skill, also used by Teams 1, 2, and 3.) | to-be-defined-in-doc-14 |
| `synthesise-forecast` | Given regulatory horizon findings, infrastructure horizon findings, and backward-looking macro context from `vault/20-markets/`, produce a probabilistic forward-dated forecast for the requested geography and time horizon. Assigns `high | medium | low` confidence per forecast component. Returns structured forecast data and a narrative synthesis. | to-be-defined-in-doc-14 |
| `read-market-vault-note` | Read an existing `vault/20-markets/{country}-{city}.md` note and extract: current macro baseline, confidence level, last-updated date, any Team 3 flags relevant to a forward-looking synthesis. | to-be-defined-in-doc-14 |
| `write-forecast-vault-note` | Produce or update the Philosophy-3 entity note for `vault/40-forecasts/{country}-{topic}.md`, including frontmatter, forecast narrative, confidence levels, source citations, forward date range, and cross-links to relevant market, neighborhood, and regulation notes. | to-be-defined-in-doc-14 |
| `write-regulation-vault-note` | Produce or update the Philosophy-3 entity note for `vault/50-regulations/{country}-{topic}.md`, including frontmatter, event type, gazette citation, effective date, lead time, confidence, and cross-links. | to-be-defined-in-doc-14 |
| `write-neighborhood-vault-note-fl-sections` | Produce or update Team 4's named section of `vault/30-neighborhoods/{country}-{city}-{neighborhood}.md`, leaving Team 3's section intact per the co-write coordination model (§7.2). Writes: `## Forward-looking signals (Team 4 — Forward-Looking Intelligence)` section and optionally updates the `## Combined thesis` section with the `Last updated by: forward-looking` stamp. | to-be-defined-in-doc-14 |
| `write-research-note` | Produce a cross-country forward-looking essay for `vault/60-research-notes/{date}-forward-looking-{slug}.md`. (Shared library skill — any team can write here per master_plan §10.2.) | to-be-defined-in-doc-14 |
| `read-channel` / `write-channel` | Read pending tasks; append `In progress` / `Done` / `Failed` / `Blocked` updates. (Shared library skills.) | to-be-defined-in-doc-14 |
| `write-manifest` | Produce the §7 manifest. (Shared library skill.) | to-be-defined-in-doc-14 |

Every skill emits **provenance** (URLs / gazette citations / Postgres row IDs / vault note paths consulted) and a **confidence level** (`high` / `medium` / `low`) for any claim it returns. This is non-negotiable per master_plan §3.

**On the confidence scale:** the three-bucket scale `high | medium | low` is used everywhere — including for forecast outputs where numerical probability fields might seem tempting (e.g., "65% probability that the Athens Metro Line 4 opens by Q4 2027"). This is a closed decision (Desicion-task-5.md OQ #2 closure). Forecasts are inherently probabilistic; that probabilistic nature is expressed through the three-bucket confidence scale, through the forecast's stated time horizon, and through the narrative caveats in the vault note — not through numerical probability fields. Any proposal to add probability fields must be raised as an RFC against that decision, not introduced here. See also §13 FL-2.

---

## 7. Outputs (per master_plan §9.4)

The §9.4 decision tree governs where each piece of output lands. A typical successful run writes to all five destinations.

### 7.1 Postgres writes

| Table (logical name) | Operation | Per-run cardinality | What it records |
|---|---|---|---|
| `regulatory_events` | INSERT (versioned — never overwrite) | 0–many per run — one row per regulatory event detected | A discrete regulatory announcement event: rule change, gazette citation, effective date, country, regulatory domain (golden visa / STR / tax / zoning / foreign-buyer), confidence, provenance. When a new version of the same regulatory rule is published (e.g. a further golden-visa threshold change), a new row is inserted — the prior version row is preserved for calibration. Schema details deferred to plan doc 12. |
| `infrastructure_events` | INSERT (versioned — never overwrite) | 0–many per run — one row per infrastructure event detected | A discrete infrastructure announcement: project name, country, geography, milestone type (procurement award / loan signing / construction start / opening announcement), announced timeline, EIB/RRF source citation, confidence, provenance. New timeline announcements for the same project insert a new row; prior rows preserved. Schema details deferred to plan doc 12. |
| `forecasts` | INSERT (versioned — never overwrite) | 0–several per run — one row per forecast produced or revised | A forward-dated probabilistic forecast: geography, time horizon, forecast type (price trend / STR yield / demand shift / regulatory impact), direction (up / down / stable), confidence (`high` / `medium` / `low`), supporting signals referenced (by row ID from `regulatory_events` and `infrastructure_events`), Team 3 macro context referenced (by `markets` or `neighborhoods` row ID), provenance, run ID. When a forecast is revised (new announcements change the outlook), a new row is inserted — prior version preserved. This is the calibration record that Team 8 will backtest against. |
| `signals` | INSERT | 0–several per run | Discrete forward-looking signals worth surfacing to the meta-team: e.g., "CY Parliament debating €250k golden-visa threshold reduction — monitoring for gazette confirmation," "PT Lisbon Metro Red Line extension now fully financed (EIB €330M) — opening 2026," "GR Athens STR ban zone extended to Districts 4–5 — gazette imminent." Each signal carries confidence (`high` / `medium` / `low`) and provenance. |

**Versioning invariant (decisions file OQ #4 closure applied to forecasts and regulatory events):** `forecasts`, `regulatory_events`, and `infrastructure_events` rows are **never overwritten**. When an event materialises, a rule is revised, or a forecast is updated with new information, new rows are inserted — prior rows preserved. This is non-negotiable for calibration: Team 8 must be able to reconstruct what Team 4 believed at any point in time, not only the current state. Specific schema design (versioning mechanism — composite primary key, audit table, or equivalent) is deferred to plan doc 12.

**Schema details** (column types, indexes, foreign keys, versioning mechanism) are deferred to plan doc 12.

**Confidence:** every row in every table carries a confidence level using the `high | medium | low` scale (decisions file OQ #2 closure). `medium` confidence is warranted for: events announced via a secondary source (not yet gazetted), forecasts dependent on uncertain regulatory timelines, infrastructure projects with announced but not yet signed financing, or any CY sources given the thin gazette monitoring coverage (§8.5). `low` confidence is warranted for forecasts derived predominantly from parliamentary debate signals rather than gazetted decisions.

### 7.2 Obsidian vault writes (Philosophy 3 — master_plan §10)

Team 4 writes to the following vault folders:

| Path | Operation | Notes |
|---|---|---|
| `vault/40-forecasts/{country}-{topic}.md` | Created (new forecast) or updated (revised forecast adds a new dated section) | Philosophy-3 entity note paired with the `forecasts` Postgres row. Naming convention: `{country}-{topic}.md` where topic is a slug (e.g. `GR-Athens-metro-line-4-impact.md`, `CY-golden-visa-demand-2026.md`, `PT-Lisbon-STR-yield-2025-2027.md`, `ES-Barcelona-STR-ban-market-impact.md`). When a forecast is revised, a new dated section is appended to the note — prior sections preserved. Team 4 always writes this alongside the Postgres `forecasts` row in the same run. |
| `vault/50-regulations/{country}-{topic}.md` | Created (new regulatory event) or updated (revised rule appends a new dated section) | Philosophy-3 entity note paired with the `regulatory_events` Postgres row. Naming convention: `{country}-{topic}.md` where topic is a slug (e.g. `GR-golden-visa-rules.md`, `PT-alojamento-local-timeline.md`, `ES-STR-NRUA-national-registration.md`). When a new rule version is published, a new dated section is appended to the existing note — prior sections preserved. |
| `vault/30-neighborhoods/{country}-{city}-{neighborhood}.md` | Co-written with Team 3 (Macro Researcher) — see coordination model in §7.2 below | Philosophy-3 entity note paired with the `neighborhoods` Postgres row. Writer policy: Team 3 and Team 4 are the two authorised writers (master_plan §10.2; Desicion-task-13.md §3 sanity-check 1 ratification). Team 1 is strictly read-only. Other teams are read-only. |
| `vault/60-research-notes/{date}-forward-looking-{slug}.md` | Created | For cross-country forward-looking essays and multi-geography synthesis not paired with a single Postgres entity. Permissible per master_plan §10.2 ("any team can write here"). |
| `vault/99-runs/{YYYY-MM-DD}-forward-looking-{run_id}.md` | Created | Short run log per master_plan §10.2. |

**Co-write coordination model for `vault/30-neighborhoods/` — inherited from plan doc 03 §7.2:**

Team 4 inherits the coordination protocol locked in by plan doc 03 §7.2 and ratified in `development/FounderDesicions/Desicion-task-13.md` §3 sanity-check 1 and §5 constraint #10. This document does not redefine that protocol; it confirms adoption and specifies the content of Team 4's named section.

**Summary of the inherited protocol** (see plan doc 03 §7.2 for the authoritative specification):

- Each `vault/30-neighborhoods/{country}-{city}-{neighborhood}.md` note contains named, labelled sections with ownership:
  - `## Macro context (Team 3 — Macro Researcher)` — owned by Team 3. Team 4 reads but never modifies.
  - `## Forward-looking signals (Team 4 — Forward-Looking Intelligence)` — owned by Team 4. Team 3 reads but never modifies.
  - `## Combined thesis` — either team may write or update this section; the author stamps it with `Last updated by: {team}` and the date.
- Neither team deletes or overwrites the other's section.
- Each team writes its own section independently; no synchronous build dependency between the teams.

**Team 4's section content (`## Forward-looking signals (Team 4 — Forward-Looking Intelligence)`):**

Team 4's section of a neighborhood note contains:

- **Regulatory horizon:** Any announced or gazetted regulatory changes materially affecting this neighborhood — STR ban zones, golden-visa eligibility boundaries, zoning reclassifications, objective-value zone updates. Each entry: event summary, gazette citation or announcement source, effective date, confidence (`high | medium | low`).
- **Infrastructure pipeline:** Any planned infrastructure investments with an announced or EIB-financed timeline that will materially affect this neighborhood — metro station openings, road improvements, port expansions, urban regeneration programmes. Each entry: project name, current status (announced / procurement / financed / under construction), anticipated completion, impact on property demand or accessibility, confidence.
- **Forecast time horizon:** A summary forecast for this neighborhood over the next 12–36 months, combining the regulatory and infrastructure signals with Team 3's backward-looking macro context. Expressed as directional (up / down / stable) with confidence (`high | medium | low`) and a narrative rationale.
- **Last updated by:** `forward-looking` + date stamp.

The team does **not** write to `vault/10-properties/`, `vault/15-market-scans/`, `vault/20-markets/`, `vault/70-buyer-briefs/`, or `vault/80-deal-pipeline/`.

Note structure (frontmatter, summary, forecast sections, regulatory notes, related links) follows master_plan §10.3. Frontmatter ties the note to its Postgres row. Wiki-links cross-reference related entities (market notes, neighborhood notes, other forecast notes).

### 7.3 Raw artifacts

| Path | Contents |
|---|---|
| `shared/artifacts/{YYYY-MM-DD}/fl-{country}-{source}-{event-slug}.pdf` | Downloaded gazette PDFs (ΦΕΚ issues, Diário da República series, BOE documents, CY Official Gazette PDFs) |
| `shared/artifacts/{YYYY-MM-DD}/fl-{country}-{source}-{event-slug}.html` | Downloaded press release HTML pages (Elliniko Metro, Infraestruturas de Portugal, ADIF, Hermes Airports, EIB project pages) |
| `shared/artifacts/{YYYY-MM-DD}/fl-cross-{source}-{date}.json` | EUR-Lex CELLAR API responses, EC RRF scoreboard data downloads, EIB project database exports |

Naming and metadata conventions are subject to a shared standard to be ratified in plan doc 12 / 14. The current commitment: every raw artifact is traceable to its source URL and publication date via its filename and a sidecar provenance record in the manifest.

### 7.4 Manifest

One manifest per channel task, written to:

```
shared/inbox/{manifest_id}.md
```

**Schema:** master_plan §7. **This document does not redefine it.** What the Forward-Looking Intelligence team always populates:

- `manifest_id`, `team: forward-looking`, `run_started`, `run_completed`
- `trigger.type: channel-task`, `trigger.channel: meta-to-forward-looking`, `trigger.task_id: TASK-NNN`
- `status`: `completed` | `partial` | `failed`
- `confidence`: `high` | `medium` | `low` — the run-level summary confidence. Uses the `high | medium | low` scale (decisions file OQ #2 closure).
- "Run summary" + "Key findings" sections — narrative covering: geographies and regulatory domains scanned, key events detected, forecasts produced or revised, infrastructure horizon updates, any significant signals surfaced
- Postgres-writes table (§7.1 above)
- Vault-writes table (§7.2 above)
- Raw-files table (§7.3 above)
- Sources-consulted list — every URL fetched, gazette issue cited, Postgres row read, vault note read
- **Event delta table** — for each regulatory or infrastructure event recorded or revised: prior version summary (if any), current version summary, effective date, confidence. This is the primary actionable output for the meta-orchestrator routing new TASKs to Teams 1, 3, or 5–7 as warranted by the signals.
- Open-issues / flags — gazette sources that could not be fetched, events detected via secondary sources only (pending gazette confirmation), forecasts that contradict Team 3's macro context (flagged for meta-orchestrator adjudication), CY monitoring gaps (§8.5)
- Suggested-next-actions — e.g., "Forward to Team 3: CY golden-visa threshold reduction now under parliamentary debate — macroeconomic demand-flow model may need updating"; "Forward to Team 1: Lisbon Estrela metro station opening now 18 months out — re-run any active Estrela property analyses against updated forward-looking signals"; "Route to meta-team: GR STR ban zone extension appears imminent based on ministerial statements — flag to all active GR buyer briefs"
- Costs

### 7.5 Channel reply

Per master_plan §8.5, the team appends a `**Reply:**` paragraph and flips the TASK block to `Status: Done` (or `Failed` / `Blocked` per §10). The reply is **conversational and brief** (3–6 sentences); the manifest is the structured record. The reply links to the manifest.

Example reply (for guidance, not a template):

> Done. Regulatory and infrastructure scan for Lisbon, Portugal. Two material events detected: (1) Lisbon Metro Red Line extension (São Sebastião–Alcântara) now fully financed — EIB €330M signed; target opening 2026; confidence: high. (2) Alojamento Local Construir Portugal reversals confirmed effective January 2025 — new licences resuming nationally, city-level restrictions remain; RNAL registry updated. Updated `vault/40-forecasts/PT-Lisbon-metro-red-line-impact.md` and `vault/50-regulations/PT-alojamento-local-timeline.md`. Team 4 section written for `vault/30-neighborhoods/PT-Lisbon-Estrela.md` — Team 3 section not modified. See manifest for event delta table and suggested next actions.

---

## 8. Data sources

The full inventory — URLs, coverage, language, access type, friction, announcement cadence, notice latency, lead time, format, searchability, and confidence — is in:

```
development/research/data-sources-forward-looking.md
```

(v0.1, dated 2026-05-07). Cross-team source consistency context is in:

```
development/research/data-sources-macro-researcher.md
development/research/data-sources-property-analyzer.md
development/research/data-sources-market-scanner.md
```

This plan does **not** duplicate those documents; it summarises the top sources per country, the cross-country sources, and the structural gaps the team should expect to hit first.

**Important structural note on Doc 04 data sources:** Teams 1–3 pull on schedule from periodic statistical releases. Team 4 detects events in irregular-cadence announcement sources. This distinction drives the data engineering: gazettes publish daily but relevant real-estate content appears irregularly; infrastructure project milestones follow procurement cycles; EU-level events follow legislative calendars. Monitoring Team 4's sources requires event-detection logic rather than batch indicator pulls.

### 8.1 Top free-public forward-looking sources per country

The sources named below are **current top free starting sources only**, not committed integrations. The canonical inventory lives in `development/research/data-sources-forward-looking.md` and ultimately in plan doc 13 (Data Sources); this section is a snapshot for orientation.

**Greece (GR) — top 3:**

1. **ΦΕΚ — National Printing House (et.gr)** (https://search.et.gr/el/) — Only authoritative source for all enacted Greek legislation, planning decrees, and regulatory announcements. Series Β' (ministerial decisions — STR bans, ENFIA objective values, golden-visa ministerial circulars) and Series Δ' (urban planning / expropriation decrees — directly relevant for zoning and settlement boundary changes) are the two most forward-looking series. Full-text searchable from 1900; no RSS; Greek-only interface; PDF-centric. Primary monitoring gap: no structured feed requires periodic scraping or manual polling. Confidence: High.
2. **AADE — STR Registry (AMA portal)** (https://www.aade.gr/en/short-term-rental) — High confidence, EN available, current through Law 5170/2025 (effective October 2025). Zone-specific STR restrictions (Athens Districts 1–3 banned from new AMA registrations since January 2025). Key forward-looking signal: monitoring for new district ban extensions and licence limits. Confidence: High.
3. **Elliniko Metro S.A. press releases** (https://www.emetro.gr/?lang=en) — Only authoritative source for Athens Metro Line 4 construction progress and opening timeline (target 2027–2028; 13 km, 15 stations; tunnel completion expected 2026). EN available. Glyfada–Elliniko extension studies started October 2025. Material signal for Kolonaki, Evangelismos, Goudi, Galatsi neighborhood values. Confidence: High.

**Cyprus (CY) — top 3:**

1. **Hermes Airports press releases** (https://www.hermesairports.com/) — Highest-confidence CY infrastructure forward-looking source. €170M airport expansion programme (€95M Larnaca + €75M Paphos); financing signed March 2025; construction commencing Q1 2025; target capacity 17M passengers/year. EN, free, low friction. Clearly announced 24–36 month construction horizon. Confidence: High.
2. **Ministry of Interior — Residency by Investment** (https://www.moi.gov.cy/moi/crmd/crmd.nsf/index_en/index_en) — Authoritative, EN, current. CY golden-visa rules (€300k minimum property investment; real estate eligible; citizenship abolished 2020). Parliament debating reduction to €250k as of 2025 — this page will reflect any official change. Confidence: High.
3. **DTPH Hippodamus Portal** (https://hippodamus.tph.moi.gov.cy/) — All planning permit applications mandatory through Hippodamus from July 1, 2024. Provides pipeline indicator for construction activity by district. EN available. Note: full functionality requires registration. Confidence: High.

**Portugal (PT) — top 3:**

1. **Diário da República Eletrónico** (https://diariodarepublica.pt/dr/home) — Best-designed gazette of the four countries. Full-text search, modern portal, historical archive from 1820, confirmed RSS feed for Série II-L (procedimentos). Canonical source for all PT regulatory events (Alojamento Local / RNAL, IFICI, IMI, AIMA golden-visa rules). Confidence: High.
2. **Infraestruturas de Portugal** (https://www.infraestruturasdeportugal.pt/) — Authoritative for Portugal's rail infrastructure programme. Lisbon Metro Red Line extension (São Sebastião–Alcântara, €330M, expected 2026); Lisbon Metro Circular Line (Estrela–Santos, €331M, tunnel complete 2025); Porto–Oiã HSR concession (€875M EIB first tranche, target 2030). EN available for international announcements. Confidence: High.
3. **RNAL — Registo Nacional dos Alojamentos Locais** (https://rnal.turismodeportugal.pt/) — Public search of all registered Alojamento Local properties. Post-2025 Construir Portugal reforms: new licences resuming nationally; cities retain local restriction power; licences now perpetual and transferable. Tracks STR supply trajectory following regulatory swings. Confidence: High.

**Spain (ES) — top 3:**

1. **BOE + BOE RSS** (https://www.boe.es/ + https://www.boe.es/rss/) — Spain's BOE is among the best-managed official gazettes in Europe. RSS feed for "Vivienda y urbanismo" channel is the single most efficient forward-looking monitoring mechanism for state-level ES changes. BOE email alerts (Alertas BOE) free with registration; keyword-matching (vivienda, catastro, valor de referencia, arrendamiento, alquiler turístico). Confidence: High.
2. **ADIF press releases** (https://www.adif.es/en) — Authoritative for Spain's rail infrastructure programme: €4.5B investment in 2024; Mediterranean Corridor €2.9B (2024–2026); Y vasca HSR €430M EIB (July 2024); Burgos–Vitoria HSR €1.7B EIB (November 2025); Barcelona Sants €115M expansion (EIB signed 2025). EN available. Record sustained investment creates property market impact along HSR corridors. Confidence: High.
3. **Sede Electrónica del Catastro — Valor de Referencia** (https://www1.sedecatastro.gob.es/Accesos/SECAccvr.aspx) — Annual per-property tax base update (ITP/AJD floor); announced October–December for January 1 effective date. Directly affects acquisition cost modelling for investor buyers. Confidence: High.

### 8.2 Top cross-country / EU-level sources

1. **EUR-Lex EU Official Journal + CELLAR API** (https://eur-lex.europa.eu/ + https://publications.europa.eu/webapi/rdf/sparql) — Only source covering all four countries simultaneously at EU-legislative level. REST + SPARQL API; no authentication required; Atom/RSS notification feeds for near-real-time monitoring. Critical for: EPBD transposition timelines, STR data-sharing regulation (EU 2024/1028), mortgage credit directive changes, state-aid decisions on national housing programmes. Confidence: High.
2. **EIB Project Database** (https://www.eib.org/en/projects/all/index) — All four countries; EN; free; searchable by country and sector. EIB project announcements are the earliest-available formal signal for major infrastructure investments affecting property values. Active examples: Athens Metro Line 4 (€730M+), PT HSR Porto–Oiã (€875M), ADIF ES (multiple tranches), Hermes Airports CY (€170M). Confidence: High.
3. **EC Recovery and Resilience Scoreboard** (https://ec.europa.eu/economy_finance/recovery-and-resilience-scoreboard/) — All four countries with confirmed RRF programmes. RRF milestone deadlines create a forward-looking policy enforcement calendar — countries must meet reform milestones to receive disbursements, creating regulatory pressure that drives real policy changes at known milestones. Confidence: High.

### 8.3 Structural gaps and infrastructure triggers

| Gap | Countries affected | Severity | Forward-looking implication |
|---|---|---|---|
| **Machine-readable feed for primary gazettes** | GR, CY | High | GR (et.gr) has no RSS or structured feed. CY Official Gazette (Lotus Notes) has no digital feed at all. PT DRE has partial RSS (Série II-L only). ES BOE has comprehensive RSS by channel. Monitoring GR/CY in v1 requires manual periodic polling or scraping — significant friction. |
| **NLP-friendly access for GR gazette content** | GR | High | et.gr returns PDF documents in Greek only; no JSON API. Automated forward-looking monitoring requires OCR + NLP pipeline on downloaded PDFs — build-on-demand only per master_plan §4.2. |
| **Consolidated planning consultation aggregator** | All four | High | No country provides a single aggregated feed of active planning consultations. Municipal plan consultations appear on municipal websites (PT), 17 CCAA gazette websites (ES), YPEN (GR), and DTPH (CY). Per-source monitoring required. |
| **CY gazette English-language layer** | CY | Medium | CY Official Gazette is Greek-only; cylaw.org provides some EN translations but is third-party and not real-time. No CY-specific equivalent to KeepTalkingGreece.com exists. |
| **Lead-time unpredictability for GR golden-visa changes** | GR | Medium | August 31, 2024 golden-visa threshold changes were gazetted with effectively same-day effect. Future changes may have equally short lead times, limiting forward-looking utility without adding parliamentary monitoring as a secondary layer. |
| **Spain CCAA gazette fragmentation** | ES | Medium | STR regulation is split across national NRUA + 17 CCAA gazettes + municipal ordinances. Comprehensive ES STR forward-looking analysis requires monitoring BOE plus relevant CCAA gazettes (BOJA for Andalucía, DOGC for Catalonia, BOIB for Balearics at minimum). |
| **Infrastructure completion date tracking** | All four | Medium | Announced construction timelines frequently slip. No centralised database tracks actual vs announced completion dates. Forecast calibration on infrastructure impact timing will accumulate uncertainty until Team 8's backtesting can assess this. |

### 8.4 Paid sources

Per master_plan §17, paid sources (Lexology / Mondaq regulatory monitoring, Taxheaven.gr full database, Garrigues / Cuatrecasas alerts, Idealista Data regulatory analytics, Eurofast CY bulletins) are **out of scope in v1**. The cited research documents them for completeness only. The Forward-Looking Intelligence team must not invoke any paid endpoint without explicit Slava approval.

### 8.5 Thinnest country: Cyprus

Per `development/research/data-sources-forward-looking.md` §6.5, Cyprus has the thinnest forward-looking coverage of the four countries. The Lotus Notes-based Official Gazette is the most difficult to monitor of the four; there is no machine-readable feed; parliamentary monitoring (for the pending golden-visa threshold reduction debate) has no free structured source; the tourism authority's digital publishing is limited. Consequences for Team 4's operations:

- CY regulatory horizon notes should default to `confidence: medium` where the event was detected via secondary sources (cylaw.org, KeepTalkingGreece.com equivalent, media) rather than a directly downloaded gazette PDF.
- Manifest open-issues should explicitly flag when CY regulatory monitoring has not been supplemented by a direct gazette check.
- CY gap coverage should be a recurring `suggested-next-actions` item: "Manual CY gazette check recommended for {period}" when the team has not pulled a fresh gazette page for CY in the current run.

### 8.6 Source-cycle hygiene

Regulatory data-source landscapes change constantly. Per the cited research file's disclaimer, any URL in the source inventory older than 90 days needs a live re-check before being relied on for a deal-relevant forward-looking note. The team surfaces stale-URL warnings via the manifest's open-issues field. Key structural notes from the research document:

- Spain's golden-visa programme definitively ended April 3, 2025 — any ES HNW buyer demand analysis must treat this as historical reference and monitor for any reinstatement signals via BOE RSS.
- Portugal's NHR regime ended March 2025 (replaced by IFICI) — any PT HNW buyer demand analysis referencing NHR historical attractiveness requires reframing under IFICI.
- Greece's Law 5170/2025 introduced new STR standards effective October 2025 — AMA zone ban monitoring must track both existing bans and any extension gazette publications.
- Cyprus's Hippodamus portal became mandatory for all planning applications from July 1, 2024 — permit pipeline data is more complete from this date forward.
- Spain's national STR registration (NRUA) became mandatory January 2, 2025 — full platform compliance required by July 1, 2025.

---

## 9. Workflow

The standard channel-task lifecycle (`Pending` → `In progress` → `Done` | `Failed` | `Blocked`) is master_plan §8.4. The read-detection algorithm is master_plan §8.7. This section specifies what the Forward-Looking Intelligence team does *between pickup and reply*.

### 9.1 Single-task workflow

1. **Pick up.** Orchestrator scans `shared/channels/meta-to-forward-looking.md` for `Status: Pending`, picks the oldest (master_plan §8.7).
2. **Acknowledge.** Flip the TASK block to `Status: In progress`. Stamp `author: forward-looking` and the timestamp.
3. **Resolve inputs.**
   - Read the task instruction to determine: task type (regulatory scan / infrastructure horizon / forecast synthesis / neighborhood forward-looking / cross-country sweep), requested geography (country / region / city / neighborhood), domains requested (golden visa / STR / tax / infrastructure / etc.), buyer brief reference if any.
   - Read the referenced buyer brief(s) from `shared/briefs/active/{brief_id}.md` if referenced. Extract investment profile context (golden-visa interest, STR-yield priority, country preferences). If brief is missing → `Blocked`.
   - Query Postgres `regulatory_events`, `infrastructure_events`, and `forecasts` for the requested geography to determine what already exists and what needs updating.
   - Read any existing vault notes for the requested geography: `vault/40-forecasts/`, `vault/50-regulations/`, and `vault/30-neighborhoods/` notes if relevant. If a neighborhood note is requested and Team 3 has already written its section, read it before writing Team 4's section.
   - Read `vault/20-markets/` notes for the requested geography (Team 3's backward-looking macro context) if a forecast synthesis is requested.
4. **Fetch regulatory announcements.** Regulatory-horizon-researcher retrieves latest published announcements from applicable gazettes, government portals, and EU-level sources for the requested country and regulatory domains. Archives raw files (gazette PDFs, press release HTML, API responses) to `shared/artifacts/{YYYY-MM-DD}/`. If a source blocks access or returns an error → log as open-issue; continue with remaining sources; do not abort.
5. **Fetch infrastructure announcements.** Infrastructure-tracker retrieves current status and timeline updates for planned infrastructure projects from infrastructure authority press releases, EIB project database, and EC RRF scoreboard. Archives raw files as above. If a source is unreachable → log as open-issue; continue.
6. **Synthesise forecast (if requested or warranted).** Forecast-synthesizer combines regulatory and infrastructure horizon findings with Team 3's backward-looking macro context (read from `vault/20-markets/`) into a probabilistic forward-dated forecast. Assigns `high | medium | low` confidence per component. Identifies contradictions between Team 3's macro data and forward-looking signals — flags for manifest open-issues rather than resolving unilaterally.
7. **Write Postgres (Philosophy 3 pairing step — part 1).** The orchestrator (or its delegated skills) writes:
   - `regulatory_events`: INSERT new versioned rows for each event detected. INSERT a new row when an existing event's status changes (e.g. announced → gazetted, or revised). Never overwrite.
   - `infrastructure_events`: INSERT new versioned rows for each milestone or update detected. Never overwrite.
   - `forecasts`: INSERT new versioned forecast rows for each forecast produced or revised. Never overwrite.
   - `signals`: INSERT any significant signals surfaced.
8. **Write vault (Philosophy 3 pairing step — part 2).** Narrative-writer composes or updates:
   - `vault/40-forecasts/{country}-{topic}.md`: the Philosophy-3 entity note paired with the `forecasts` Postgres row. Revised forecasts append a new dated section; prior sections are not removed.
   - `vault/50-regulations/{country}-{topic}.md`: the Philosophy-3 entity note paired with the `regulatory_events` row. New rule versions append a new dated section; prior sections are not removed.
   - `vault/30-neighborhoods/{country}-{city}-{neighborhood}.md` if a neighborhood was requested: write only Team 4's `## Forward-looking signals (Team 4 — Forward-Looking Intelligence)` section and optionally update the `## Combined thesis` section. Do not modify Team 3's `## Macro context` section.
   - `vault/60-research-notes/...` if the task is a cross-country essay.
   - `vault/99-runs/...`: short run log.
9. **Write the manifest.** Manifest-writer produces `shared/inbox/{manifest_id}.md` per master_plan §7, populating every section listed in §7.4 above, including the event delta table.
10. **Reply on the channel.** Append a brief conversational `**Reply:**` paragraph to the TASK block, flip `Status:` to `Done`, link the manifest path. Stamp `Completed: ...` and `author: forward-looking`.
11. **Stop.** End the run; the session may then pick up the next `Status: Pending` or end.

### 9.2 What the team explicitly does *not* do mid-task

- Open new TASKs to other teams. (That is the meta-orchestrator's job. The team *suggests* next actions — "notify Team 3 to update Limassol macro thesis now that the CY golden-visa threshold reduction is gazetted" — in its manifest; it does not write to other teams' channels.)
- Overwrite existing `forecasts`, `regulatory_events`, or `infrastructure_events` rows. (Insert-versioned only.)
- Write to Postgres tables owned by other teams.
- Write to `vault/10-properties/`, `vault/15-market-scans/`, `vault/20-markets/`, `vault/70-buyer-briefs/`, or `vault/80-deal-pipeline/`.
- Modify Team 3's sections in `vault/30-neighborhoods/` notes.
- Produce deterministic forecasts or numerical probability estimates. (All forecasts use the `high | medium | low` confidence scale; numerical probabilities require an RFC.)
- Touch `shared/outbox/`. (Meta-orchestrator's job.)

---

## 10. Failure modes

Every failure must be surfaced via channel `Status` *and* a manifest entry. The team never silently degrades.

| Failure | Channel status | Manifest signal | Suggested resolution path |
|---|---|---|---|
| Gazette source returns 403 / anti-bot block (e.g. CY Official Gazette Lotus Notes interface) | `Done` (partial) | `status: partial`; open-issue: "needs credentialed-fetch / anti-bot bypass capability (shape TBD in doc 11 / 13) — {source} blocked"; run proceeds with remaining sources | Build-on-demand per decisions file OQ #3 closure: `Status: Blocked` if the blocked source is the only authoritative source for a requested event. Slava decides per-source. For CY, a human browser download of the relevant gazette section is a viable v1 fallback. |
| Source URL returns 404 or has changed (stale URL in inventory) | `Done` (partial) | open-issue: "stale URL: {source} — 404; last verified {date}" | Surface to research team for URL refresh; proceed with remaining sources. |
| Regulatory event detected via secondary source only (not yet gazetted) | `Done` | open-issue: "event detected via secondary source {source} — not yet gazetted; confidence downgraded to `low`"; confidence flagged on all derived rows and vault note sections | Proceed; declare secondary-source status in the vault note and manifest. Monitor for gazette confirmation in subsequent runs. |
| Team 3 macro data contradicts Team 4's forward-looking signals | `Done` | open-issue: "Potential conflict between Team 3 macro data and Team 4 forward-looking signals in {path} — flag for meta-orchestrator to adjudicate" | Do not modify Team 3's section; surface the tension explicitly in the manifest and in the combined-thesis section of the vault note (with `Last updated by: forward-looking`). Meta-team decides whether to issue a refresh TASK to Team 3. |
| Buyer brief missing or unreadable | `Blocked` | `status: failed`; open-issue: "brief reference {id} not found" | Meta-orchestrator must repair the brief reference before re-issuing. |
| Infrastructure project timeline has slipped since last record (announced date passed without opening) | `Done` | open-issue: "Infrastructure timeline slip detected: {project} expected {prior_date} — latest announcement indicates delay; prior forecast rows preserved; new row inserted with revised timeline"; confidence flag | Insert new `infrastructure_events` row with revised timeline; prior rows preserved. Update the vault forecast note with a new dated section appending the revision. Flag in manifest for meta-team. |
| Forecast contradicts a prior forecast that has not yet reached its horizon date | `Done` | open-issue: "Forecast revision before prior horizon date: {forecast_id} superseded by current findings; prior row preserved for calibration; new row inserted" | Insert new `forecasts` row; prior version preserved. The calibration team (Team 8) will backtest both. |
| CY gazette not fetchable; coverage gap for Cyprus | `Done` (partial) | open-issue: "CY gazette monitoring gap: Official Gazette interface unavailable for this run; CY regulatory events may be incomplete; `confidence: medium` applied to all CY outputs in this run" | Proceed with secondary sources (cylaw.org, Ministry of Interior EN page, CIPA); flag as partial. Suggest human gazette check in manifest. |
| Skill / sub-agent malfunction (hallucination, malformed output) | `Failed` | `status: failed`; open-issue describing what broke | Slava / dev team investigates; plan doc 14 may need revision. |

The team prefers `partial Done` over `Failed` whenever it has produced *some* defensible output. `Failed` is reserved for cases where there is nothing the meta-orchestrator can act on. `Blocked` means "I need something I don't have."

---

## 11. Dependencies on other plan docs

Dependencies split into two classes: **build prerequisites** (docs that must exist before this team can be built) and **operational prerequisites** (docs that gate evaluating / calibrating the team's outputs in production, but not building it).

### 11.1 Build prerequisites

These plan documents must be at least drafted, and ideally approved, before the Forward-Looking Intelligence team can be built.

| Doc | What this team needs from it |
|---|---|
| **09 — Per-Team Orchestrator Pattern** | The concrete pattern for orchestrator + sub-agents inside one Claude Code session. §5 above names roles; doc 09 specifies the routing / context-passing / result-aggregation pattern. |
| **11 — MCP Layer** | Specs for any MCP servers the team needs once it provably hits a wall — gazette PDF fetcher, EUR-Lex CELLAR API client, EIB project database client, BOE RSS reader. None pre-built per master_plan §4.2 (build-only-what's-demanded). |
| **12 — Memory & Storage** | Concrete schemas for `forecasts`, `regulatory_events`, `infrastructure_events`, `signals`; the vault folder `_README.md` for `vault/40-forecasts/`, `vault/50-regulations/`, and `vault/30-neighborhoods/` (including the two-team co-write policy encoded in the `_README.md`); conventions for `shared/artifacts/{date}/` naming; vault versioning policy for forecast and regulation notes (append-new-section model). |
| **13 — Data Sources** | Per-country source-access specifics, gazette polling policy, PDF handling, EIB API access, and URL-hygiene cadence. The §8 inventory in `development/research/data-sources-forward-looking.md` feeds doc 13. |
| **14 — Skills Library** | Internals (prompt + tool surface + I/O contract) for every skill named in §6. |
| **15 — Manifest + Channel Schemas (formal spec)** | The formal validation spec for what master_plan §7 / §8 describe informally. The team will validate its manifests and channel updates against it. |
| **16 — Build Sequence** | Decides when this team is built relative to the others. Until then, status remains "planned, not built." |

**Team 3 (Macro Researcher) relationship:** Team 4 reads Team 3's vault notes (`vault/20-markets/`, `vault/30-neighborhoods/` Team 3 sections) and co-writes `vault/30-neighborhoods/` under the locked-in coordination protocol. The coordination model in plan doc 03 §7.2 (named sections, `Last updated by:` stamps, no-delete, symmetric protocol) is fully adopted by this document. Plan doc 03 should be reviewed before Team 4 is built; the co-write coordination model has been confirmed acceptable from both teams' perspectives. Team 3 is **not a hard build prerequisite** for Team 4 — Team 4 can write its sections independently, reading Team 3's sections if present and proceeding without them if not. The teams are temporally decoupled via the section-ownership model.

**Team 1 (Property Analyzer) relationship:** Team 1 consumes Team 4's outputs (`vault/40-forecasts/`, `vault/50-regulations/`, and Team 4's sections of `vault/30-neighborhoods/`) as read-only context when analysing specific properties. Team 1 is a downstream consumer, not an upstream provider. Team 4 produces standalone research value — its forecast notes and regulatory horizon notes are useful research artifacts for the meta-orchestrator and human team members even before Team 1 exists. Accordingly, **Team 1 is NOT a hard build prerequisite for Team 4**. (This applies the asymmetric build-order principle from `Desicion-task-13.md` §5 constraint #11: Teams producing standalone-useful outputs do not require their downstream consumers to be built first. Team 4's outputs are useful independently — vault notes and Postgres rows can be read and acted on by the founding team and the meta-orchestrator without Team 1 being operational.)

**Teams 2, 5, 6, 7, 8 relationships:** All are either downstream consumers or peer teams. None is a hard build prerequisite for Team 4.

### 11.2 Operational prerequisites (consumption dependencies)

These plan documents do not gate building this team but gate evaluating and improving it once it is running.

| Doc | Relationship |
|---|---|
| **17 — Testing & Calibration Strategy** | Defines confidence-level calibration, backtest harness, and accuracy metrics for Team 4's forecasts (e.g., "did the Forward-Looking team's 2026Q1 forecast for Athens Metro Line 4 neighborhood impact match the 2028 actual price movement?"). Team 4's `forecasts` and `signals` records are the primary inputs to Team 8 (Calibration). Doc 17 is a **consumption dependency** — not a build prerequisite. |
| **10 — Meta-Orchestrator** | The meta-orchestrator is the downstream consumer of every manifest Team 4 writes, and the coordinator that routes the team's suggested next actions to Team 3, Team 1, and other teams. The full routing loop only closes when the meta-orchestrator is operational. |

The team does **not** depend on docs 18 / 19 / 20 (Future state). It can be built and run without them.

### 11.3 Recommendation on doc 03 MR-4: refresh protocol when one team's neighborhood section changes

Doc 03 §13 MR-4 asked: "On `vault/30-neighborhoods/` notes, when one team's section is materially changed, is the other team *required* to refresh its section, or is refreshing only *permitted*?"

**Recommendation: PERMITTED, not required. Rationale and implementation guidance below.**

**Reasoning:**

Requiring a refresh would create synchronous coupling between Teams 3 and 4: when Team 3 makes a material change to its macro section, Team 4 would need to be launched in a new session before the combined-thesis could be considered current. And vice versa. In a manually-activated architecture with no cron scheduling (master_plan §3, §4.4), this synchronous coupling is architecturally harmful — it turns two independently-activatable teams into a de facto sequential dependency for every neighborhood note update.

PERMITTED preserves the async model: each team writes its own section independently, and the combined-thesis section is updated by the team that most recently wrote (with a `Last updated by:` stamp). The meta-orchestrator's `suggested-next-actions` routing mechanism is the correct channel for communicating staleness — when Team 3 significantly updates a neighborhood's macro section, it flags this in the manifest's `suggested-next-actions` ("Forward-Looking team may wish to revisit the combined thesis for {neighborhood} given the macro update"). The meta-team then decides whether to issue a refresh TASK to Team 4 — or not, if the forward-looking signals have not materially changed.

**Implementation guidance (for plan doc 12 / `vault/30-neighborhoods/_README.md`):**

The PERMITTED principle comes with one staleness-logging obligation to preserve the async model's coherence:

> If a team is currently editing a `vault/30-neighborhoods/` note AND the other team's section was last updated more than N days ago (N to be defined in plan doc 12, suggested default: 60 days) AND the current run's findings materially affect the combined-thesis picture, the editing team MUST log a note in the manifest's `open-issues` field flagging the staleness gap. Suggested text: "Team 3 / Team 4 section in `vault/30-neighborhoods/{path}` has not been updated in {N+} days — combined thesis may be stale; recommend meta-team issue a refresh TASK to {other team}."

This obligation does not require synchronous coordination. It does not block the current run from completing. It surfaces the staleness signal to the meta-team, which is the correct routing layer. The meta-team decides whether to act on it. This closes MR-4.

The definition of "materially affect the combined-thesis picture" is deferred to plan doc 12 / `vault/30-neighborhoods/_README.md` — examples include: any change to the regulatory horizon, any infrastructure milestone update, or any confidence-level change on an existing forecast component.

**Slava ratifies at this document's approval gate.** If approved, plan doc 12 should codify the PERMITTED principle and the staleness-logging obligation (including the value of N) in the `vault/30-neighborhoods/_README.md`.

---

## 12. Conflicts with master_plan

**No conflicts with master_plan v0.5.**

Team 4's vault writes (`vault/40-forecasts/`, `vault/50-regulations/`, `vault/30-neighborhoods/`, `vault/60-research-notes/`, `vault/99-runs/`) are all within the scope of master_plan §10.2's stated writers:

- `vault/40-forecasts/`: master_plan §10.2 states "any team that produces forecasts writes" — Team 4 is the primary producer of forecasts and this is its designated primary entity folder.
- `vault/50-regulations/`: master_plan §10.2 states "Forward-Looking writes" — explicitly assigned.
- `vault/30-neighborhoods/`: master_plan §10.2 states "Macro Researcher + Forward-Looking write" — Team 4 is one of the two authorised writers; the two-team co-write protocol is consistent with the master_plan assignment and ratified by `Desicion-task-13.md`.
- `vault/60-research-notes/`: master_plan §10.2 states "any team can write here for non-entity essays" — within scope; no conflict.
- `vault/99-runs/`: master_plan §10.2 standard run-log folder for every team — within scope.

**No new vault folder is proposed.** The four master_plan §10.2 folders above cover all of Team 4's output surfaces.

**On the doc 01 OQ #1 closure (ratified at Desicion-task-13.md):** Team 1 (Property Analyzer) is strictly read-only on `vault/30-neighborhoods/`. Team 4 is one of exactly two authorised writers (Team 3 + Team 4). This document fully reflects that policy. When doc 12 writes the `vault/30-neighborhoods/_README.md`, it must codify: Team 3 and Team 4 as the two authorised writers; Team 1 and all other teams as read-only.

**On channel filenames:** The channel filename `meta-to-forward-looking.md` used throughout this document reflects the ASCII convention from `development/FounderDesicions/Desicion-task-5.md` §3 sanity-check 2, which supersedes the `↔` glyph convention in master_plan v0.5. This is not a new conflict; the decisions file is the constitutional supplement and this document applies it.

**On the forecast confidence scale:** The `high | medium | low` three-bucket scale applied to forecast outputs (not numerical probability fields) is consistent with the decisions file OQ #2 closure. No conflict.

**On the co-write protocol:** This document inherits and cites plan doc 03 §7.2 without redefining it. No conflict with master_plan or with plan doc 03.

---

## 13. Open questions

| # | Question | Proposed deferral / resolution point | Owner |
|---|---|---|---|
| FL-1 | **Gazette polling cadence for GR and CY.** Given that et.gr and the CY Official Gazette have no RSS or machine-readable feed, how often should Team 4 be manually activated to check for new gazette content? A weekly activation catches most regulatory changes at acceptable latency; a bi-weekly activation risks missing short-lead-time events like GR golden-visa threshold changes (which took effect same-day). | Defer to the team's CLAUDE.md (runtime config) and plan doc 09 (orchestrator pattern). Resolve before the team is built. Slava sets the acceptable monitoring frequency. | Slava |
| FL-2 | **Forecast time-horizon standardisation.** Should forecasts have a standard time horizon (e.g. 12 months, 24 months, 36 months) or can they be defined per task? Standardised horizons make calibration easier (Team 8 can backtest "12-month forecasts" as a cohort); per-task horizons are more flexible and realistic (an airport expansion announcement has a 24–36 month horizon; a golden-visa rule change may have a 3–6 month demand impact). | Defer to plan doc 17 (Testing & Calibration). The recommendation (not binding until doc 17 resolves) is to allow per-task horizons but require Team 4 to tag every forecast row with a `horizon_months` integer field, enabling cohort-based calibration. | Calibration team / Slava |
| FL-3 | **CY parliamentary monitoring.** Cyprus's Parliament is debating a golden-visa threshold reduction to €250k as of 2025. Parliamentary debates are not captured by any free structured source reviewed in `development/research/data-sources-forward-looking.md`. Should Team 4 attempt to monitor CY parliamentary records (http://www.parliament.cy) for unofficial forward-looking signals, or only record events once they appear in the Official Gazette? The former gives earlier signal; the latter avoids `low`-confidence noise. | Defer to the team's CLAUDE.md. Recommend: parliamentary monitoring as a secondary layer where the team flags "parliamentary-stage signal" with explicit `confidence: low` pending gazette confirmation. Slava decides whether to activate this layer at build time. | Slava |
| FL-4 | **`vault/30-neighborhoods/` combined-thesis refresh threshold (N days).** §11.3 establishes the PERMITTED protocol with a staleness-logging obligation triggered when the other team's section is more than N days old. N needs a concrete value. | Defer to plan doc 12 (Memory & Storage — `vault/30-neighborhoods/_README.md` spec). Recommended default: 60 days (approximately 2 full macro-refresh cycles for Team 3's quarterly indicator cadence, ensuring the staleness threshold is calibrated to actual refresh frequency rather than an arbitrary clock). | Dev team |
| FL-5 | **Infrastructure event deduplication.** An EIB loan signing for the same infrastructure project may be preceded by a procurement award press release, which may be preceded by a gazette tender announcement. These are three separate announcement events about the same physical project. Should each event get its own `infrastructure_events` row (capturing the announcement history for calibration), or should a single project row be updated (UPSERT)? | Defer to plan doc 12 (Memory & Storage — `infrastructure_events` schema). The recommendation is INSERT-versioned (one row per announcement event for the same project — this preserves the full announcement history for calibration). But if the schema design in doc 12 concludes that a project-centric model with a project-level primary key and an audit table is cleaner, that is acceptable. | Dev team |
| FL-6 | **`shared/artifacts/` retention for gazette PDFs.** Gazette PDFs range from small (a single decree page) to large (a full daily BOE issue). Full BOE daily issues can be hundreds of pages; only the relevant provisions are typically extracted. Should Team 4 archive the full gazette PDF or only the extracted relevant section? Archiving full PDFs preserves the complete primary source; archiving only the extract reduces storage but risks losing context. | Defer to plan doc 12 (Memory & Storage). | Slava |
| FL-7 | **Contradiction resolution when Team 4 forecasts contradict Team 3's macro baseline.** The failure mode table (§10) flags this as an open-issue routed to the meta-orchestrator for adjudication. But "adjudication" is not specified — does the meta-orchestrator prefer Team 3's backward-looking data (since it's from official statistical sources) or Team 4's forward-looking signals (since they may represent material regime changes not yet visible in lagged statistics)? | Defer to the meta-orchestrator's CLAUDE.md and plan doc 10. The recommendation is that Team 4's forward-looking signals should be clearly labelled as directionally superseding Team 3's backward-looking baseline in the combined thesis, with an explicit caveat that the macro data predates the regulatory/infrastructure event. Meta-orchestrator decides per-context. | Dev team + Plan doc 10 |

**Closed question (MR-4 from plan doc 03):** Doc 03 §13 MR-4 — "when one team's section is materially changed, is the other team required or only permitted to refresh?" — is **closed by the recommendation in §11.3 of this document**. Resolution: PERMITTED, with staleness-logging obligation when other-team section is N days stale. Slava ratifies at this document's gate.

---

## 14. Document control

| Field | Value |
|---|---|
| Document ID | 04-forward-looking |
| Version | 0.2 |
| Author | Claude (plan-author) for Slava |
| Review status | Draft — awaiting Slava review |
| Approved by | — |
| Approved date | — |
| Reviewers | Slava, founding partners |
| Approval gate | Slava sign-off (task-05-slava-review-gate.md) |
| Last updated | 2026-05-07 |
| Master_plan version reviewed against | 0.5 |
| Decisions files reviewed against | `development/FounderDesicions/Desicion-task-5.md` (v1.0 final, 2026-05-07 — channel ASCII filenames; confidence scale OQ #2 closure; versioned re-records OQ #4 closure; comp dedup + source_count OQ #5 closure; credentialed-fetch OQ #3 closure), `development/FounderDesicions/Desicion-task-9.md` (v1.0 final, 2026-05-07 — vault/15-market-scans/ read-only; new-vault-folder proposal pattern; downstream-team build-order principle), `development/FounderDesicions/Desicion-task-13.md` (v1.0 final, 2026-05-07 — doc 01 OQ #1 closed: Team 1 strictly read-only on vault/30-neighborhoods/; two-team co-write protocol locked; asymmetric build-order rule established) — constitutional supplements to master_plan v0.5 |
| References | `development/plans/master_plan.md` (constitution, v0.5); `development/plans/01-property-analyzer.md` (canonical Phase B template, v0.2, approved 2026-05-07); `development/plans/02-market-scanner.md` (Phase B exemplar, v0.2, approved 2026-05-07); `development/plans/03-macro-researcher.md` (Phase B exemplar and co-write protocol source, v0.2, approved 2026-05-07); `development/research/data-sources-forward-looking.md` (v0.1, 2026-05-07); `development/research/data-sources-macro-researcher.md` (cross-team source consistency, v0.1, 2026-05-07); `development/research/review-04-forward-looking.md` (v0.1 review, 2026-05-07); `development/FounderDesicions/Desicion-task-5.md`; `development/FounderDesicions/Desicion-task-9.md`; `development/FounderDesicions/Desicion-task-13.md` |

---

## Changelog

### v0.1 — 2026-05-07

Initial draft. Authored following approval of plan doc 03 v0.2 (2026-05-07) and the decisions recorded in `Desicion-task-13.md`. Inherits the 14-section Phase B team-plan template from plan doc 01 v0.2 and mirrors plan doc 03 v0.2 structure as the closest exemplar.

Key decisions applied in this draft:

- Channel filename: `meta-to-forward-looking.md` (ASCII, per Desicion-task-5.md §3 sanity-check 2). No glyph form used anywhere in this document.
- Confidence scale: `high | medium | low` everywhere, including forecast outputs. Numerical probability fields explicitly out of scope (decisions file OQ #2 closure). See §6 and §13 FL-2.
- Versioned re-records: `forecasts`, `regulatory_events`, `infrastructure_events` all INSERT-versioned, never overwritten. This is the OQ #4 closure principle applied to forward-looking records. See §7.1 and §4.4.
- `vault/15-market-scans/` read-only: confirmed; Team 2's territory (Desicion-task-9.md §3 sanity-check 1). See §4.5.
- Doc 01 OQ #1 closure reflected: Team 1 strictly read-only on `vault/30-neighborhoods/`; Team 4 is one of two authorised writers. See §7.2 and §12.
- Two-team co-write protocol: inherited from plan doc 03 §7.2 and Desicion-task-13.md §5 constraint #10. Team 4's section content specified. Combined-thesis stamp convention adopted. See §7.2.
- Asymmetric build-order: Team 1 NOT a hard build prerequisite for Team 4. Team 4 produces standalone-useful research artifacts. See §11.1.
- No new vault folder: Team 4 uses existing master_plan §10.2 folders (`vault/40-forecasts/`, `vault/50-regulations/`, `vault/30-neighborhoods/`, `vault/60-research-notes/`, `vault/99-runs/`). See §7.2 and §12.
- Doc 03 MR-4 closed: PERMITTED (not required) refresh of the other team's neighborhood note section, with staleness-logging obligation. See §11.3 and §13.

**Next checkpoint:** task-03-review-plan-doc.md (plan-reviewer review of v0.1).

---

### v0.2 — 2026-05-07

Applied the plan-reviewer's findings from `development/research/review-04-forward-looking.md` (verdict: APPROVE WITH MINOR FIXES; 0 Critical, 0 Major, 4 Minor). All Minor findings addressed; none skipped.

| Finding | Severity | Resolution |
|---|---|---|
| **F-01** — §8 data-sources file citation used "(version draft, dated 2026-05-07)" rather than a versioned designation, inconsistent with the citation pattern established in plan docs 01–03 | Minor | Changed "(version draft, dated 2026-05-07)" to "(v0.1, dated 2026-05-07)" in the §8 reference to `development/research/data-sources-forward-looking.md`. Also updated the References field in §14 to match (previously read "draft, 2026-05-07"; now reads "v0.1, 2026-05-07"). |
| **F-02** — §11.3 staleness-logging obligation's trigger condition (b) referenced "materially affect the combined-thesis picture" without defining what "material" means, leaving it agent-judgement-dependent with no guidance | Minor | Added one sentence immediately after the staleness-logging obligation block in §11.3: "The definition of 'materially affect the combined-thesis picture' is deferred to plan doc 12 / `vault/30-neighborhoods/_README.md` — examples include: any change to the regulatory horizon, any infrastructure milestone update, or any confidence-level change on an existing forecast component." |
| **F-03** — §13 FL-4 asserted "Recommended default: 60 days" without justifying why 60 days was selected | Minor | Added a rationale clause to FL-4's deferral cell: "Recommended default: 60 days (approximately 2 full macro-refresh cycles for Team 3's quarterly indicator cadence, ensuring the staleness threshold is calibrated to actual refresh frequency rather than an arbitrary clock)." |
| **F-04** — §14 "Approval gate" field identified "task-03-review-plan-doc.md" as the next checkpoint, which is the plan-reviewer review step, not the Slava review gate | Minor | Changed "Slava sign-off (next checkpoint: task-03-review-plan-doc.md)" to "Slava sign-off (task-05-slava-review-gate.md)" — consistent with the pattern in plan docs 01, 02, and 03. |

**Skipped:** none.

**Status:** unchanged — `Draft — awaiting Slava review`. Version bump 0.1 → 0.2 records that the plan-reviewer's findings have been applied; Slava remains the approval gate per master_plan §13.

**Next checkpoint:** Slava review of v0.2 (task-05).
