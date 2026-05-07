# 01 — Team 1: Property Analyzer

**Version:** 0.2
**Status:** Draft — awaiting Slava review
**Owner:** Slava (founder)
**Last updated:** 2026-05-06

---

## 1. What this document is

This is the **plan for Team 1 — Property Analyzer**, the first Phase B team plan under `development/plans/`. It specifies the team's mission, sub-agent structure inside a single Claude Code session, the skills it relies on, the inputs it consumes, the outputs it produces and where they land, the data sources it draws on per country, the workflow that takes a single channel task from `Status: Pending` to `Status: Done`, the failure modes it must handle, and the dependencies on other plan documents that gate its build.

This document does **not** redefine the manifest schema (master_plan §7), the channel schema (master_plan §8), the Postgres schema (deferred to plan doc 12), the MCP servers / scrapers (deferred to docs 11 / 13), the skill internals (doc 14), or the build sequence (doc 16). Where those concerns surface, this document points to the appropriate downstream plan.

This is also the **prototype** for plan documents 02–08 (the other Phase B team plans). Where the structure here works, future team plans should reuse it.

For audit clarity: this document follows the 14-section Phase B team-plan template specified in the plan-author agent rules — (1) what this document is, (2) team mission, (3) in/out of scope, (4) inputs, (5) sub-agent structure, (6) skills, (7) outputs, (8) data sources, (9) workflow, (10) failure modes, (11) dependencies on other plan docs, (12) conflicts with master_plan, (13) open questions, (14) document control. Docs 02–08 should preserve this exact section ordering so reviews can be cargo-culted against the same checklist.

---

## 2. Team mission

The Property Analyzer team produces **investor-grade depth analysis of one specific listing at a time**. Given a listing URL (or, occasionally, a freshly-discovered listing recorded by Team 2 — Market Scanner), it returns a complete reasoning package: pricing vs comparables, rental-yield estimate, mispricing flag, fit-to-buyer score, key risks, and a narrative investment thesis — all with source citations and explicit confidence levels.

Crucially:

- It is **invoked per task** by the meta-orchestrator. It does not crawl markets, scan whole portals, or maintain background watches — that work belongs to Team 2 (Market Scanner).
- It is **single-listing-scoped**. Cross-property synthesis (deal pipeline, buyer matching, regional thesis) happens upstream in the meta-team and downstream of the macro / forward-looking / forensics teams.
- Its outputs are designed to be the **per-property core** of a buyer-facing investor brief once those neighbouring teams' inputs are stitched in by the meta-team. (See master_plan §19 glossary — "investor brief" = the 10–25 page deliverable produced for the buyer; distinct from "buyer brief" = the HNW investor profile that drives matching. Both terms are used in this doc with that distinction.)

In one paragraph: the Property Analyzer is the deep-reasoning per-listing workhorse — the "30-person research department's per-property analyst desk" that lets a 3-person finder business produce defensible analysis on every promising listing across GR / CY / PT / ES.

---

## 3. In scope / out of scope

| Concern | In scope (this team) | Out of scope (where it lives instead) |
|---|---|---|
| Single-listing deep analysis | Yes | — |
| Comparable-sales / comparable-listing pull for *this specific listing* | Yes | — |
| Asking-price-vs-comp pricing analysis, rental-yield estimate, mispricing flag | Yes | — |
| Fit-to-buyer scoring against the active buyer brief | Yes | — |
| Narrative investment thesis (vault note) for the listing | Yes | — |
| Raw-artifact archival (HTML, photos, floor plans, listing PDFs) of the listing | Yes | — |
| Market-wide scanning, portal crawling, candidate flagging | No | **Team 2 — Market Scanner** |
| Country / region / city macro thesis | No | **Team 3 — Macro Researcher** |
| Plans, infrastructure, regulatory horizon (golden visa rules, PGOU changes, planned metro extensions) | No | **Team 4 — Forward-Looking Intelligence** |
| Title / ownership / lien / permit-history forensics | No | **Team 5 — Property Forensics** |
| Climate, regulatory, insurance, currency, legal **risk modeling** beyond listing-level flags | No | **Team 6 — Risk Analyst** |
| News, social, employer-move, demographic sentiment | No | **Team 7 — Sentiment & Catalysts** |
| Buyer matching / buyer profiling | No | **Team 9 — Buyer Intelligence** (deferred to year 1.5+, master_plan §17) |
| Calibration / backtesting predictions made here | No | **Team 8 — Calibration** |
| Channel orchestration across teams, brief synthesis | No | **Meta-orchestrator** |

The Property Analyzer is *single-property, depth-not-breadth*. If a task drifts toward market scanning, macro narrative, or buyer matching, it is the wrong team — the orchestrator must reject the task or route it back through the meta-team.

---

## 4. Inputs

### 4.1 Channel tasks

The team's primary input is a TASK block on its long-lived channel:

```
shared/channels/meta↔property-analyzer.md
```

**Channel format and TASK-block schema:** see master_plan §8 (long-lived channels §8.2, task schema §8.5, status state machine §8.4). This document does **not** redefine them.

A typical Property Analyzer task block carries: a target listing URL (or a Postgres-row reference to a listing recorded by Team 2), a buyer-brief reference, optional special instructions (e.g. "pay attention to golden-visa eligibility post-2023 rules"), and any urgency / depth hints.

### 4.2 Buyer brief

Every analysis is performed *with respect to* an active buyer brief (master_plan §15 stage 1). The brief lives in two places:

- `shared/briefs/active/{brief_id}.md` — operational copy used at runtime
- `vault/70-buyer-briefs/{brief_id}.md` — narrative copy, human-authored

The channel task references the brief by ID. The Property Analyzer is **read-only** on both. If the referenced brief is missing, the task transitions to `Status: Blocked` (see §10).

### 4.3 Optional upstream context (read-only)

If they exist, the team reads:

- `vault/20-markets/{country}-{city}.md` — Macro Researcher's market notes
- `vault/30-neighborhoods/{country}-{city}-{neighborhood}.md` — neighborhood notes (Macro / Forward-Looking)
- `vault/40-forecasts/{...}.md` — forecast notes
- Postgres `markets` row (or whatever schema doc 12 lands on) for macro-context structured data

These are consulted to enrich the narrative thesis, never modified by this team. If absent, the team proceeds without them and flags the absence in the manifest.

### 4.4 Listing source

The listing itself is fetched fresh each run from one of the data sources catalogued in §8 below. The team does **not** rely on a cached listing record; freshness matters for pricing.

---

## 5. Sub-agent structure

This team runs as **one Claude Code session** living under `teams/property-analyzer/`. Per master_plan §5.2 Principle 1, sub-agents are agent invocation patterns *within that single session* — they share the session's context window, not separate processes.

The detailed orchestrator/sub-agent **pattern** (how routing, context-passing, and result aggregation work between sub-agents) is the subject of plan doc 09. This section names the roles and their responsibilities; it does not specify the pattern itself.

| Sub-agent | One-line role | Skills used (all `to-be-defined-in-doc-14`) |
|---|---|---|
| **Orchestrator** | Picks next `Status: Pending` task from the channel, flips it to `In progress`, dispatches sub-agents in sequence, gathers their outputs, writes the manifest, and replies on the channel. | `read-channel`, `write-channel`, `write-manifest` |
| **Listing-fetcher** | Given a listing URL, retrieves the canonical listing page, photo gallery, and any floor plan / PDF; archives them under `shared/artifacts/{date}/`. Records the fetched URL set as evidence. | `fetch-listing`, `archive-artifacts` |
| **Comps-finder** | Given the property's geo + type + size + price band, returns N (target ≥ 3) comparable listings/sales from the same and adjacent portals; archives raw comps. | `find-comps`, `archive-artifacts` |
| **Pricing-analyst** | Derives price-per-sqm, expected rental yield, and a mispricing flag (vs comps and against macro indices when available). Always emits a confidence level. | `estimate-yield`, `compute-pricing` |
| **Brief-matcher** | Scores fit-to-buyer against the active buyer brief — budget, country, deal type, residency angle, yield-vs-appreciation preference. | `compare-to-buyer-brief` |
| **Narrative-writer** | Composes the vault note: summary paragraph, investment thesis, comps discussion, risks/flags, forward-looking notes, related-entity links. Cites every claim. | `write-property-vault-note` |
| **Manifest-writer** | Produces the §7 manifest, populating Postgres-writes / vault-writes / raw-files / sources / open-issues / suggested-next-actions / costs. | `write-manifest` |

Why this split: the work decomposes naturally into "get the data → derive the numbers → score the fit → write the narrative → record what happened." Each sub-agent has a focused prompt and a small skill surface, which keeps each stage debuggable in isolation. The split is not load-bearing for v1 — if doc 09 lands on a leaner pattern (e.g. fewer named sub-agents), this team adopts it.

Note on skills overlap: skills are **session-scoped**, not sub-agent-scoped — any sub-agent in the session can in principle invoke any registered skill. The "Skills used" column above is a *responsibility* hint, not an exclusivity claim. Some skills (notably `read-channel`, `write-channel`, `write-manifest`) appear next to multiple roles because the orchestrator owns lifecycle responsibility while a manifest-writer sub-agent does the actual composition. The exact invocation pattern — which sub-agent calls which skill, and how outputs hand off — is a doc-09 concern and is intentionally not pinned here.

---

## 6. Skills

Skills are reusable analytical capabilities (master_plan §19) configured under `teams/property-analyzer/skills/` and/or in the shared skills library. **Internals are deferred to plan doc 14.** This list is the surface area required by the sub-agent structure above; doc 14 will decide which are team-local vs library-wide.

| Skill | One-line description | Status |
|---|---|---|
| `fetch-listing` | Given a URL, retrieve and archive listing HTML, photo gallery, and floor plan / PDF where present. | to-be-defined-in-doc-14 |
| `archive-artifacts` | Write raw bytes to `shared/artifacts/{YYYY-MM-DD}/` with a stable naming convention and provenance metadata. | to-be-defined-in-doc-14 |
| `find-comps` | Given a property's geo + type + size, return ≥ N comparable listings/sales across allowed sources, deduplicated. | to-be-defined-in-doc-14 |
| `compute-pricing` | Compute price-per-sqm and a mispricing flag against comps + macro indices. Emits confidence. | to-be-defined-in-doc-14 |
| `estimate-yield` | Estimate gross / net rental yield from local rent comps + asking price + tax/IBI/IMI/ENFIA proxies. | to-be-defined-in-doc-14 |
| `compare-to-buyer-brief` | Score fit-to-buyer along budget / country / deal type / residency / yield-vs-appreciation axes. | to-be-defined-in-doc-14 |
| `write-property-vault-note` | Produce the Philosophy-3 entity note for `vault/10-properties/`, including frontmatter, citations, and cross-links. | to-be-defined-in-doc-14 |
| `read-channel` / `write-channel` | Read pending tasks; append `In progress` / `Done` / `Failed` / `Blocked` updates. (Likely shared library skills.) | to-be-defined-in-doc-14 |
| `write-manifest` | Produce the §7 manifest. (Shared library skill.) | to-be-defined-in-doc-14 |

Every skill emits **provenance** (URLs / row IDs / file paths consulted) and a **confidence level** for any claim it returns. This is non-negotiable per master_plan §3.

---

## 7. Outputs (per master_plan §9.4)

The §9.4 decision tree governs where each piece of output lands. The Property Analyzer writes to **all five** destinations on a typical successful run.

### 7.1 Postgres writes

| Table (logical name) | Operation | Per-run cardinality | What it records |
|---|---|---|---|
| `properties` | INSERT (or UPSERT if the listing has been seen) | 1 | The structured record of the analyzed listing (structured fields TBD in doc 12; logically: identification, location, structural attributes, pricing, derived metrics, provenance, confidence). |
| `comps` | INSERT | N (target ≥ 3) | Comparable listings/sales pulled for this property, joined to the `properties` row. |
| `signals` | INSERT | 0–several | Mispricing flag, fit-to-buyer flag, golden-visa-eligible flag, etc. — discrete events worth surfacing to the meta-team. |

**Schema details (column lists, types, indexes, write semantics, foreign keys) are deferred to plan doc 12 (Memory & Storage).** This team plan only commits to the *logical* tables it writes and the cardinalities per run.

Per master_plan §3, every row carries source provenance and a confidence level; per Philosophy 3 (master_plan §10), every row in `properties` is paired with a vault note (§7.2 below).

### 7.2 Obsidian vault writes (Philosophy 3 — master_plan §10)

| Path | Operation | Notes |
|---|---|---|
| `vault/10-properties/{country}-{city}-{id}.md` | Created (or updated, if re-analysis of an existing property) | The Philosophy-3 entity note paired with the `properties` row. The Property Analyzer **always** writes this alongside the Postgres row in the same run; the two are never written separately. |
| `vault/30-neighborhoods/{country}-{city}-{neighborhood}.md` | **Read-only in v1** | Per master_plan §10.2, the writers of `vault/30-neighborhoods/` are Macro Researcher and Forward-Looking Intelligence. The Property Analyzer is read-only on this folder by default. An append-only carve-out (under a clearly-delimited section) for cases where a listing surfaces materially new neighborhood context is logged as an open question — see §13 Q1. Until that question is resolved by Slava, no Property Analyzer write to this folder is permitted. |
| `vault/99-runs/{YYYY-MM-DD}-property-analyzer-{run_id}.md` | Created | Short run log per master_plan §10.2. |

Note structure (frontmatter, summary, investment thesis, comparables, risks, forward-looking, related links) follows master_plan §10.3. The Property Analyzer does **not** write to `vault/20-markets/`, `vault/40-forecasts/`, `vault/50-regulations/`, `vault/70-buyer-briefs/`, or `vault/80-deal-pipeline/` — those have other owners.

### 7.3 Raw artifacts

| Path | Contents |
|---|---|
| `shared/artifacts/{YYYY-MM-DD}/listing-{source}-{id}.html` | The fetched listing page as served. |
| `shared/artifacts/{YYYY-MM-DD}/listing-{source}-{id}-photos/` | All listing photos. |
| `shared/artifacts/{YYYY-MM-DD}/listing-{source}-{id}-floorplan.{pdf,png,jpg}` | Floor plan(s) when present. |
| `shared/artifacts/{YYYY-MM-DD}/comps/{...}` | Each comp's raw HTML and any embedded media. |
| `shared/artifacts/{YYYY-MM-DD}/cadastre-{country}-{ref}.{pdf,html}` | Where a cadastral lookup yielded a downloadable extract (CY DLS scanned plan, ES Catastro screenshot/PDF, etc.). |

Naming and metadata are subject to a shared convention to be ratified in doc 12 / 14. The current commitment: every raw artifact is traceable back to its source URL via a sidecar metadata file or the manifest.

### 7.4 Manifest

One manifest per channel task, written to:

```
shared/inbox/{manifest_id}.md
```

**Schema:** master_plan §7. **This document does not redefine it.** What the Property Analyzer always populates:

- `manifest_id`, `team: property-analyzer`, `run_started`, `run_completed`
- `trigger.type: channel-task`, `trigger.channel: meta↔property-analyzer`, `trigger.task_id: TASK-NNN`
- `status`: `completed` | `partial` | `failed`
- `confidence`: `high` | `medium` | `low` — the run-level summary. **Run-level `confidence` always uses master_plan §7's `high | medium | low` scale**; finer-grained per-claim confidences (see §13 Q2) are stored on the entity (Postgres rows + vault frontmatter), not at run-level. This keeps the manifest-level scale stable across plan revisions and lets per-claim calibration evolve independently.
- "Run summary" + "Key findings" sections — narrative
- Postgres-writes table (§7.1)
- Vault-writes table (§7.2)
- Raw-files table (§7.3)
- Sources-consulted list — every URL, every Postgres row, every vault note read
- Open-issues / flags — anything the meta-team should know
- Suggested-next-actions — typically pointers to other teams (e.g. "Forward to Risk Analyst — Title indication ambiguous") so the meta-team can decide whether to issue follow-up TASKs
- Costs

### 7.5 Channel reply

Per master_plan §8.5, the team appends a `**Reply:**` paragraph and flips the TASK block to `Status: Done` (or `Failed` / `Blocked` per §10). The reply is **conversational and brief** (3–6 sentences); the manifest is the structured record. The reply links to the manifest.

Example reply (for guidance, not a template):

> Done. €420k 3-bed apartment, Estrela Lisbon. Asking €/m² 9% under district median per 6 comps. Yield estimate 5.2% (gross), confidence: medium. Fit-to-buyer: high (golden-visa eligible, capital-city bias). One flag — floor-plan dimensions inconsistent with listing description. See manifest for full analysis.

---

## 8. Data sources

The full inventory — URLs, coverage, language, access type, friction, confidence — is in:

```
development/research/data-sources-property-analyzer.md
```

(version 0.1, dated 2026-05-06). This plan does **not** duplicate that document; it cites the top sources per country and the structural gaps the team should expect to hit.

### 8.1 Top free-public starting sources per country

The portals named below are listed as **current top free starting sources only**, not as committed integrations. The canonical inventory and access policy live in `development/research/data-sources-property-analyzer.md` and ultimately in plan doc 13 (Data Sources); this section is a snapshot for orientation.

Per the cited research §6.1:

- **Greece** — Spitogatos (primary listings); XE.gr Property (independent corpus); Bank of Greece Real Estate Statistics (only authoritative free macro source).
- **Cyprus** — DLS Portal (cadastre + General Valuation + scanned plans, the strongest free cadastral access of the four); Bazaraki (primary listings); DLS Transfers of Sales (best free transaction-aggregate data of the four).
- **Portugal** — Idealista PT (primary listings, EN UI); INE House Price Index (authoritative macro); Imovirtual (independent corpus to deduplicate against Idealista; Casa SAPO / SUPERCASA share a DB so they count as one).
- **Spain** — Sede Electrónica del Catastro (best free per-property cadastral lookup in the EU; gives footprint, surface, year, valor de referencia for arbitrary addresses without login); Idealista ES (primary listings); Colegio de Registradores Estadística Registral Inmobiliaria (most rigorous free transaction-derived HPI).

### 8.2 Structural gaps and infrastructure triggers

Per the cited research §6.2, the categories where free coverage is thin — and which therefore become **future-infrastructure triggers** under master_plan §4.2 (build-only-what's-demanded) — are:

| Gap | Affects | Likely future trigger |
|---|---|---|
| Per-property transaction (sale) prices | GR, PT, ES (and CY at per-property granularity) | Longitudinal scraping of listings to capture sold-listing removals; "comps engine" service. Plan doc 11 / 13. |
| Floor plans for resale stock | All four | Vision pipeline over photos + fallback to cadastral footprints (CY/ES yes; GR/PT partial). Plan doc 11 / 14. |
| Building permits / dossiers per listing | GR, PT, partly ES | Engineer-credentialed permit-fetcher OR a manual-lookup queue routed to local lawyers. Plan doc 11 / 13. |
| Legal title (charges, liens, exact ownership) | All four | **Out of scope for this team** — handled by Team 5 (Property Forensics) and ultimately by lawyers. The Property Analyzer flags indications only. |
| Greek cadastre fragmentation | GR | Acceptable structural confidence ceiling for GR; the agent must declare "preliminary cadastral indication" rather than certifying. |
| Spanish per-municipality permit coverage | ES | Per-city look-ups encoded incrementally as deals demand. Long-tail. Plan doc 13. |
| Photos beyond the listing | All four | Google Street View + national orthophotos as fallback. Mostly tractable today. |
| Comp deduplication across portals | PT, ES, partly GR | Fuzzy-matching dedup service. Plan doc 11. |

Per master_plan §4.2, none of these is built speculatively. The Property Analyzer first runs against free sources, then escalates a `Status: Blocked` or a manifest flag when it provably hits the wall, and Slava decides which trigger to act on.

### 8.3 Paid sources

Per master_plan §17, paid sources (Confidencial Imobiliário full data, Predial Online certidão, ES nota simple, Idealista Data, INE microdata) are **out of scope in v1**. The cited research §5 lists them for completeness only. The Property Analyzer must not invoke any paid endpoint without explicit approval.

### 8.4 Source-cycle hygiene

Per the cited research §6.3, any URL in the source inventory older than 90 days needs a live re-check before being relied on for a deal-relevant analysis. The Property Analyzer surfaces stale-URL warnings via the manifest's open-issues field; refreshing the inventory itself is a research-team responsibility, not this team's.

---

## 9. Workflow

The standard channel-task lifecycle (`Pending` → `In progress` → `Done` | `Failed` | `Blocked`) is master_plan §8.4. The **read-detection algorithm** that decides which task to pick up is master_plan §8.7. This section specifies what Property Analyzer does *between pickup and reply*.

### 9.1 Single-task workflow

1. **Pick up.** Orchestrator scans `shared/channels/meta↔property-analyzer.md` for `Status: Pending`, picks the oldest (master_plan §8.7).
2. **Acknowledge.** Flip the TASK block to `Status: In progress`. Stamp `author: property-analyzer` and the timestamp.
3. **Resolve inputs.**
   - Read the buyer brief from `shared/briefs/active/{brief_id}.md` (and the vault copy for narrative). If missing → `Blocked`.
   - Read any referenced upstream notes (`vault/20-markets/...`, `vault/30-neighborhoods/...`, `vault/40-forecasts/...`) — read-only, as available.
4. **Fetch the listing.** Listing-fetcher pulls HTML + photos + floor plan; archives to `shared/artifacts/{YYYY-MM-DD}/`. Records source URL and fetch timestamp. If paywalled / login-walled / CAPTCHA-walled → `Blocked` (see §10).
5. **Find comps.** Comps-finder pulls ≥ 3 comparable listings/sales from independent sources. Archives raw comps. If < 3 comps → proceed with `confidence: low` flag and an open-issue in the manifest.
6. **Compute pricing + yield.** Pricing-analyst derives €/m², expected gross/net yield, and the mispricing flag against comps + the relevant macro index (Bank of Greece RPPI, INE PT, INE ES, CYSTAT/CBC). Emits per-claim confidence.
7. **Score fit-to-buyer.** Brief-matcher scores against the active buyer brief.
8. **Write the entity pair (Philosophy 3).** Narrative-writer composes `vault/10-properties/{country}-{city}-{id}.md`; the orchestrator (or its delegated skill) writes the paired Postgres row(s) in `properties` + `comps` + `signals` **in the same step**. This pairing is the master_plan §10 invariant — never write one without the other.
9. **Neighborhood note: read-only in v1.** Even if the listing exposed materially new neighborhood context, do not write to `vault/30-neighborhoods/...`. Surface the context as an open-issue / suggested-next-action in the manifest so the meta-team can route it to the Macro Researcher / Forward-Looking team for inclusion. (Pending §13 Q1 resolution; until then, strict read-only.)
10. **Write the manifest.** Manifest-writer produces `shared/inbox/{manifest_id}.md` per master_plan §7, populating every section listed in §7.4 above.
11. **Reply on the channel.** Append a brief conversational `**Reply:**` paragraph to the TASK block, flip `Status:` to `Done`, link the manifest path. Stamp `Completed: ...` and `author: property-analyzer`.
12. **Stop.** End the run; the session may then pick up the next `Status: Pending` or end.

### 9.2 What the team explicitly does *not* do mid-task

- Open new TASKs to other teams. (That's the meta-team's job. The Property Analyzer *suggests* next actions in its manifest.)
- Edit other teams' vault notes beyond the §7.2 append rule.
- Write to Postgres tables it doesn't own.
- Touch `shared/outbox/`. (That's the meta-team consuming manifests.)

---

## 10. Failure modes

Every failure must be surfaced via channel `Status` *and* a manifest entry. The team never silently degrades.

| Failure | Channel status | Manifest signal | Suggested resolution path |
|---|---|---|---|
| Listing source paywalled / login-required | `Blocked` | `status: failed`, open-issue: "needs credentialed fetch" | Surface to Slava; possibly route to a credentialed scraper (doc 11 / 13) or skip this listing. |
| CAPTCHA / anti-bot blocking automated fetch | `Blocked` | `status: failed`, open-issue: "needs proxy / human-loop fetch" | Infrastructure trigger — credentialed-fetch / anti-bot bypass capability, shape TBD in doc 11 / 13. |
| Insufficient comps (< 3 found) | `Done` | `status: partial`, run-level `confidence: low`, open-issue: "comps thin" | Proceed; meta-team decides whether the analysis is enough or asks for a re-run when more comps emerge. |
| Floor plan / photos missing | `Done` | open-issue: "no floor plan" | Proceed; surface as a flag for the buyer presentation. |
| Buyer brief missing or unreadable | `Blocked` | `status: failed`, open-issue: "brief reference {id} not found" | Meta-team must repair the brief reference before re-issuing. |
| Macro index / comp source returned 4xx/5xx | retry once; then `Done` with `partial` | open-issue: "{source} unavailable; comps used: {n} from {sources}" | Re-run on next session, or escalate to research-team to refresh the inventory. |
| URL in source inventory older than 90 days | `Done` | open-issue: "stale URL flagged" | Trigger research-team re-check (out of this team's scope). |
| Cadastral lookup blocked by required login (GR TaxisNet, PT Portal das Finanças NIF) | `Done` with `partial` | open-issue: "cadastre indication only — full check needs lawyer / Forensics" | Hand off to Team 5 (Property Forensics) via meta-team. |
| Listing turns out to be one we've already analyzed (duplicate detection) | `Done` | manifest references existing `properties` row, marks operation as "re-analysis" with delta vs prior | Update the existing entity pair rather than creating a new one. |
| Skill / sub-agent malfunction (hallucination, malformed output) | `Failed` | `status: failed`, open-issue describing what broke | Slava / dev team investigates; doc 14 may need revision. |

The team prefers `partial Done` over `Failed` whenever it has produced *some* defensible output, because partial signals are usable by the meta-team. `Failed` is reserved for cases where there is nothing the meta-team can act on. `Blocked` means "I need something I don't have."

---

## 11. Dependencies on other plan docs

Dependencies split into two classes: **build prerequisites** (docs that must exist before this team can be built) and **operational prerequisites** (docs that gate evaluating / calibrating the team's outputs in production, but not building it). Order within each class does not imply priority — that's doc 16's job.

### 11.1 Build prerequisites

These plan documents must be at least drafted, and ideally approved, before the Property Analyzer can be built.

| Doc | What this team needs from it |
|---|---|
| **09 — Per-Team Orchestrator Pattern** | The concrete pattern for orchestrator + sub-agents inside one Claude Code session. §5 above names roles; doc 09 specifies the routing / context-passing / result-aggregation pattern. |
| **11 — MCP Layer** | Specs for any MCP servers the team needs once it provably hits a wall — listing fetcher, scraper, dedup service, cadastre fetcher, comps engine. None pre-built per master_plan §4.2. |
| **12 — Memory & Storage** | Concrete schemas for `properties`, `comps`, `signals`; the vault folder `_README.md` for `vault/10-properties/`; conventions for `shared/artifacts/{date}/` naming. |
| **13 — Data Sources** | Per-country source-access specifics, scraping policy, refresh cadence, paid-source escalation rules. The §8 inventory in `development/research/data-sources-property-analyzer.md` feeds doc 13. |
| **14 — Skills Library** | Internals (prompt + tool surface + I/O contract) for every skill named in §6. |
| **15 — Manifest + Channel Schemas (formal spec)** | The formal validation spec for what §7 / §8 of master_plan describe informally. The team will validate its manifests and channel updates against it. |
| **16 — Build Sequence** | Decides when this team is built relative to the others. Until then, status remains "planned, not built." |

### 11.2 Operational prerequisites (consumption dependencies)

These plan documents do not gate building this team but gate evaluating and improving it once it is running.

| Doc | Relationship |
|---|---|
| **17 — Testing & Calibration Strategy** | Defines confidence-level scale, calibration metrics, backtest harness. The Property Analyzer's per-claim confidence outputs are *inputs* to Team 8 (Calibration). Doc 17 is a **consumption dependency** — Calibration consumes Property Analyzer outputs — not a build prerequisite. The team can be built and produce outputs before doc 17 is finalized. |

The team **does not depend on** docs 18 / 19 / 20 (Future state). It can be built and run without them.

---

## 12. Conflicts with master_plan

None.

§7.2 of this draft is consistent with master_plan §10.2's writer policy — the Property Analyzer is read-only on `vault/30-neighborhoods/` in v1. The earlier draft proposed an append-only carve-out for this team; that proposal has been demoted to Open Question #1 in §13 (pending Slava ratification) and removed from §7.2, so no live conflict remains in this revision. If Slava later approves the append-only carve-out, this section must be updated to flag the §10.2 writer-policy refinement explicitly *before* the team is built.

---

## 13. Open questions

| # | Question | Proposed deferral / resolution point | Owner |
|---|---|---|---|
| 1 | **Should Property Analyzer ever write (append-only) to `vault/30-neighborhoods/`, or strictly read-only?** v0.2 default in §7.2 is **read-only** (consistent with master_plan §10.2, which names Macro Researcher + Forward-Looking as the writers). The proposal under consideration is a narrow append-only carve-out for cases where a listing surfaces materially new neighborhood context, written under a clearly-delimited "Property Analyzer addenda" section. | Resolve when plan doc 03 (Macro Researcher) is drafted; if Slava approves, ratify in the `vault/30-neighborhoods/_README.md` written under doc 12 *and* update §12 of this doc to flag the master_plan §10.2 refinement. If Slava declines, this question closes and §7.2 stays read-only. | Slava |
| 2 | **Confidence-level scale** — should it match master_plan §7's run-level `high / medium / low`, or be finer-grained (e.g. per-claim probabilities, calibration buckets) in Postgres / vault-frontmatter? | Defer to **doc 17** (Testing & Calibration Strategy). The team commits to *at least* the §7 run-level scale; finer grain is upward-compatible. | Calibration team / Slava |
| 3 | **How should the team handle a listing whose seller is also the listing portal (or where comps are not visible to anonymous browse — e.g. agent-only Tospitimou variants, gated developer portals)?** | Defer to **doc 11 (MCP Layer) / doc 13 (Data Sources)** — likely a credentialed-fetch MCP, or a `Blocked` → human-loop pattern. | Slava + dev team |
| 4 | **How frequent is re-analysis?** When the meta-team re-issues a TASK against a listing already in `properties`, should we always overwrite the entity pair, always create a new versioned record, or pick based on time-since-last-analysis? | Defer to **doc 12 (Memory & Storage)** — depends on whether `properties` versions rows or upserts. | Slava |
| 5 | **Comp-deduplication policy.** PT and ES portals overlap heavily (same listing on Idealista + Imovirtual + Casa SAPO + OLX). Does the team count duplicates as one comp (better signal) or N comps (more "evidence")? | Defer to **doc 14 (Skills Library)** when `find-comps` is specified; resolution depends on whether dedup happens inside `find-comps` or downstream. | Dev team |
| 6 | **Yield-estimate methodology when local rent comps are thin** (smaller cities in GR / PT). Fall back to regional averages? Skip yield with a confidence flag? Use bank-appraisal proxies? | Defer to **doc 14 / doc 17** — yield methodology is a calibratable choice. | Calibration team |
| 7 | **Greek cadastre confidence ceiling.** The cited research §6.2 notes GR cadastre is mixed digital + paper, with a structurally lower confidence ceiling than CY/PT/ES. Should GR property analyses *automatically* downshift run-level confidence, or rely on the per-claim confidence to surface this? | Defer to **doc 17** (calibration) and ratify in this team's `CLAUDE.md` when built. | Slava + Calibration |
| 8 | **`shared/artifacts/` retention.** Raw HTML for hundreds of listings adds up. Do we retain all forever, expire after N months, compress old artifacts? | Defer to **doc 12** (Memory & Storage). | Slava |
| 9 | **Channel filename glyph (`↔` vs ASCII alias).** This doc and master_plan use the literal `↔` character in `meta↔property-analyzer.md`. On a Windows-first project, non-ASCII filenames can be mishandled by some shells, editors, and git configurations. Should the canonical filename use `↔` or an ASCII alias such as `meta-to-property-analyzer.md`? | Defer to **doc 15** (Manifest + Channel Schemas formal spec) and **doc 12** (Memory & Storage / shared layer materialization). | Slava + dev team |

---

## 14. Document control

| Field | Value |
|---|---|
| Document ID | 01-property-analyzer |
| Version | 0.2 |
| Author | Claude (plan-author) for Slava |
| Review status | Approved |
| Approved by | Slava |
| Approved date | 2026-05-07 |
| Reviewers | Slava, founding partners |
| Approval gate | Slava sign-off (cleared 2026-05-07) |
| Last updated | 2026-05-07 |
| Master_plan version reviewed against | 0.5 |
| References | `development/plans/master_plan.md` (constitution, v0.5); `development/research/data-sources-property-analyzer.md` (v0.1, 2026-05-06); `development/research/review-01-property-analyzer.md` (review of v0.1, 2026-05-06); `development/FounderDesicions/Desicion-task-5.md` (Slava decisions at the v0.2 approval gate, 2026-05-07 — constitutional supplement to master_plan v0.5 until v0.6 patch lands) |

---

## Changelog

### v0.2 — 2026-05-06

Applied the plan-reviewer's findings from `development/research/review-01-property-analyzer.md` (verdict: APPROVE WITH MINOR FIXES; 0 Critical, 1 Major, 11 Minor). All Major and all Minor findings addressed; none skipped.

| Finding | Severity | Resolution |
|---|---|---|
| **F-01** — `vault/30-neighborhoods/` write policy contradicts master_plan §10.2 | Major | Resolved via path (a) — §7.2 reverted to **read-only in v1**; the append-only carve-out is now logged only as Open Question #1 in §13. §9.1 step 9 updated to enforce read-only and route any new neighborhood context through the manifest's open-issues / suggested-next-actions. §12 updated to state no live conflict remains and to flag what would change if Slava later approves the carve-out. |
| **F-02** — section-count audit aid for downstream docs | Minor | Added a paragraph in §1 listing all 14 template sections explicitly so docs 02–08 can cargo-cult against the same checklist. |
| **F-03** — `↔` glyph in channel filenames is risky on Windows | Minor | Added Open Question #9 in §13, deferring the `↔` vs ASCII-alias decision to doc 15 / doc 12. |
| **F-04** — skill assignment overlap between sub-agents | Minor | Added a paragraph after the §5 sub-agent table noting that skills are session-scoped (not sub-agent-scoped); the "Skills used" column is a responsibility hint, exact invocation pattern is a doc-09 concern. |
| **F-05** — §7.1 `properties` row hints at column names | Minor | Softened the description to "(structured fields TBD in doc 12; logically: identification, location, structural attributes, pricing, derived metrics, provenance, confidence)" — no specific column names. |
| **F-06** — manifest `confidence` scale vs Q2's calibration question | Minor | Added clarifying language in §7.4: run-level `confidence` always uses master_plan §7's `high | medium | low` scale; finer-grained per-claim confidences (Q2) live on the entity, not at run-level. |
| **F-07** — §8.1 names specific portals | Minor | Added a one-sentence caveat at the top of §8.1: portals are listed as current top free starting sources only, canonical inventory lives in the research doc and ultimately in plan doc 13. |
| **F-08** — §10 names "proxy MCP server / scraper service" | Minor | Softened the CAPTCHA / anti-bot row to "credentialed-fetch / anti-bot bypass capability, shape TBD in doc 11 / 13." |
| **F-09** — doc 17 listed as build prerequisite, but it is a consumption dependency | Minor | Split §11 into §11.1 Build prerequisites (docs 09, 11, 12, 13, 14, 15, 16) and §11.2 Operational prerequisites (doc 17, framed as a consumption dependency that does not gate building this team). |
| **F-10** — Open Question #1 was duplicative with §7.2 carve-out | Minor | Resolved jointly with F-01: §7.2 carve-out removed, Open Question #1 is now the sole locus for the proposal and its wording was tightened to describe the v0.2 default (read-only) and the path to revisit. |
| **F-11** — document control footer missing master_plan version pin | Minor | Added "Master_plan version reviewed against | 0.5" row to §14. |
| **F-12** — "investor brief" vs "buyer brief" terminology | Minor | Added a glossary parenthetical in §2 distinguishing the two terms with reference to master_plan §19. |

**Skipped:** none.

**Status:** unchanged — `Draft — awaiting Slava review`. Version bump 0.1 → 0.2 records that the reviewer's findings have been applied; Slava remains the approval gate per master_plan §13.

**Next checkpoint:** Slava review of v0.2. If approved, this draft becomes the canonical Phase B team-plan template and authoring of docs 02–08 can begin.
