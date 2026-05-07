# 02 — Team 2: Market Scanner

**Version:** 0.2
**Status:** Approved (2026-05-07)
**Owner:** Slava (founder)
**Last updated:** 2026-05-07

---

## 1. What this document is

This is the **plan for Team 2 — Market Scanner**, the second Phase B team plan under `development/plans/`. It specifies the team's mission, sub-agent structure inside a single Claude Code session, the skills it relies on, the inputs it consumes, the outputs it produces and where they land, the data sources it draws on per country, the workflow that takes a single channel task from `Status: Pending` to `Status: Done`, the failure modes it must handle, and the dependencies on other plan documents that gate its build.

This document does **not** redefine the manifest schema (master_plan §7), the channel schema (master_plan §8), the Postgres schema (deferred to plan doc 12), the MCP servers or scrapers (deferred to docs 11 / 13), the skill internals (doc 14), or the build sequence (doc 16). Where those concerns surface, this document points to the appropriate downstream plan.

Team 2 is **breadth-not-depth**: it scans listing portals at scale to discover and track candidates, not to analyse any single property deeply. Single-listing depth analysis belongs to Team 1 (Property Analyzer). This distinction is the most important sentence in this document. Any drift toward per-property deep analysis means the wrong team is doing the work.

For audit clarity: this document follows the 14-section Phase B team-plan template locked in by `development/plans/01-property-analyzer.md` v0.2 (approved 2026-05-07) and the decisions recorded in `development/FounderDesicions/Desicion-task-5.md`. The sections in order are: (1) what this document is, (2) team mission, (3) in/out of scope, (4) inputs, (5) sub-agent structure, (6) skills, (7) outputs, (8) data sources, (9) workflow, (10) failure modes, (11) dependencies on other plan docs, (12) conflicts with master_plan, (13) open questions, (14) document control.

---

## 2. Team mission

The Market Scanner team keeps a **periodically refreshed (on each manual activation), deduplicated candidate pool** of potentially investment-grade listings across Greece, Cyprus, Portugal, and Spain. It does this by scanning the major listing portals in each country, detecting new listings, price-reduction events, and withdrawal / sold signals, filtering out noise against a configured watchlist, and routing promising candidates upstream to the meta-orchestrator for assignment to Team 1 (Property Analyzer).

In more precise terms:

- It scans portal list-pages (not deep-fetches individual listings) across all four countries in every manual activation.
- It maintains persistent state — a Postgres store of every listing ID seen, so subsequent scans can compute a diff: new vs price-reduced vs withdrawn vs unchanged.
- It applies lightweight first-pass filters (price band, property type, geographic zone) drawn from active buyer briefs to identify candidates worth routing.
- It deduplicates across portals — the same listing appearing on multiple sites is one logical listing, not several.
- It emits structured signals (new-candidate, price-reduction, withdrawal) to Postgres and routes promising candidates via its manifest and channel reply, so the meta-orchestrator can decide whether to task Team 1.
- It does **not** perform single-listing depth analysis — that is Team 1's domain, reached only after the meta-orchestrator issues a TASK to Team 1's channel.
- It does **not** generate macro thesis or forward-looking intelligence — those belong to Teams 3 and 4.

In one paragraph: the Market Scanner is the "door of the funnel" — the breadth-first, systematically activated scanning layer that ensures no promising listing in the four-country market goes unnoticed, while routing only pre-filtered candidates toward the expensive per-listing depth analysis.

---

## 3. In scope / out of scope

| Concern | In scope (this team) | Out of scope (where it lives instead) |
|---|---|---|
| Scanning portal list-pages across GR / CY / PT / ES | Yes | — |
| Detecting new listings, price changes, withdrawn / sold signals | Yes | — |
| First-pass filtering against active buyer-brief watchlists (price band, property type, city / region) | Yes | — |
| Cross-portal deduplication of listing candidates | Yes | — |
| Maintaining a persistent deduplicated candidate pool in Postgres | Yes | — |
| Emitting structured signals (new-candidate, price-reduction, withdrawal) | Yes | — |
| Routing promising candidates to the meta-orchestrator via manifest + channel reply | Yes | — |
| Monitoring judicial auction portals and bank REO sites at scan tier | Yes | — |
| Single-listing depth analysis (pricing vs comps, yield, mispricing flag, buyer brief scoring) | No | **Team 1 — Property Analyzer** |
| Country / region / city macro thesis | No | **Team 3 — Macro Researcher** |
| Plans, infrastructure, regulatory horizon | No | **Team 4 — Forward-Looking Intelligence** |
| Title / ownership / lien / permit forensics | No | **Team 5 — Property Forensics** |
| Climate, regulatory, insurance, currency risk modelling | No | **Team 6 — Risk Analyst** |
| News, social, employer-move, demographic sentiment | No | **Team 7 — Sentiment & Catalysts** |
| Buyer matching / buyer profiling | No | **Team 9 — Buyer Intelligence** (deferred, master_plan §17) |
| Calibration / backtesting predictions | No | **Team 8 — Calibration** |
| Cross-team orchestration, brief synthesis | No | **Meta-orchestrator** |
| Directly issuing TASKs to Team 1 | No | **Meta-orchestrator** (strict isolation per master_plan §4.3) |

The Market Scanner is *multi-property, breadth-not-depth*. If a scan task drifts toward comps analysis, yield estimates, or buyer-brief scoring at the per-listing level, that work must be stopped and re-routed to Team 1 via the meta-orchestrator.

---

## 4. Inputs

### 4.1 Channel tasks

The team's primary input is a TASK block on its long-lived channel:

```
shared/channels/meta-to-market-scanner.md
```

**Channel format and TASK-block schema:** see master_plan §8 (long-lived channels §8.2, task schema §8.5, status state machine §8.4). This document does **not** redefine them.

**Note on channel filename:** The canonical ASCII filename `meta-to-market-scanner.md` is used throughout this document and must be used when materialising the file on disk. The `↔` glyph form used in master_plan v0.5's worked examples is superseded by the ASCII convention adopted in `development/FounderDesicions/Desicion-task-5.md` §3 sanity-check 2.

A typical Market Scanner task block carries one of the following task types:

| Task type | Typical instruction |
|---|---|
| Full scan | "Run a full scan across all four countries. Apply watchlist from buyer brief {brief_id}. Flag all new, price-reduced, and withdrawn listings since last scan." |
| Country-scoped scan | "Run a GR + CY scan only. Same watchlist. Buyer is narrowing to Mediterranean islands." |
| Watchlist refresh | "Re-scan only the listings currently marked `candidate` in Postgres. Check for price changes or withdrawal. No new-listing discovery needed." |
| Portfolio price monitor | "Check current asking prices for all listings in `watchlist_items` where `status = monitoring`. Report changes." |

### 4.2 Buyer brief watchlist (read-only)

The scanner applies lightweight first-pass filters drawn from one or more active buyer briefs. Briefs live in:

- `shared/briefs/active/{brief_id}.md` — operational copy used at runtime
- `vault/70-buyer-briefs/{brief_id}.md` — narrative copy, human-authored

The Market Scanner reads the brief to extract the watchlist parameters: price band, property type(s), country / region preferences. It does **not** score fit-to-buyer in detail — that is Team 1's `compare-to-buyer-brief` skill. The scanner only applies coarse band-pass filters: "does this listing plausibly fall within the buyer's stated budget and geography?"

If the referenced brief is missing, the task transitions to `Status: Blocked` (see §10).

### 4.3 Prior scan state (Postgres — read and write)

The scanner reads its own persistent listing store (logical table `listings_seen`) to compute the diff: which listing IDs are new, which have changed price or description, which have disappeared (sold / withdrawn). This persistent state is the foundation of the team's change-detection capability. Without it, every activation sees the entire portal as "new." Schema is deferred to plan doc 12.

### 4.4 Optional upstream context (read-only)

If they exist, the team may snap-check:

- `vault/20-markets/{country}-{city}.md` — Macro Researcher's market notes, to contextualise whether a new cluster of listings in a particular city is significant
- Postgres macro index snapshots — for lightweight "is this city's market trending up or down?" context at scan tier only

These are consulted only as lightweight orientation, never for per-listing deep analysis, and never modified by this team.

---

## 5. Sub-agent structure

This team runs as **one Claude Code session** living under `teams/market-scanner/`. Per master_plan §5.2 Principle 1, sub-agents are agent invocation patterns *within that single session* — they share the session's context window, not separate processes.

The detailed orchestrator/sub-agent **pattern** (routing, context-passing, result aggregation) is the subject of plan doc 09. This section names the roles and their responsibilities; it does not specify the pattern itself.

| Sub-agent | One-line role | Skills used (all `to-be-defined-in-doc-14`) |
|---|---|---|
| **Orchestrator** | Picks next `Status: Pending` task from the channel, flips it to `In progress`, determines scan scope (countries, portals, watchlist), dispatches sub-agents in sequence, aggregates outputs, writes the manifest, and replies on the channel. | `read-channel`, `write-channel`, `write-manifest` |
| **Portal-scanner** | Given a country and portal configuration, paginates the list-page results for each configured portal in that country, extracts listing IDs / prices / key fields, and returns a raw listing set. One logical invocation per country per run (may internally loop over multiple portals). | `scan-portal-list-pages`, `archive-artifacts` |
| **Dedup-agent** | Receives the raw multi-portal listing set from the portal-scanner, deduplicates across portals (one logical listing = one candidate), preserves `source_count` as a signal on each candidate. | `dedup-listings` |
| **Change-detector** | Compares the deduplicated candidate set to the prior scan state in Postgres (`listings_seen`). Classifies each listing as: new / price-reduced / price-increased / unchanged / withdrawn. Outputs a delta set. | `detect-listing-changes` |
| **Candidate-router** | Applies the watchlist filters from the active buyer brief(s) to the delta set. Marks listings that pass the coarse filter as `candidate` with a priority tier (high / medium / low). Prepares the routing payload for the manifest. | `apply-watchlist-filters` |
| **Manifest-writer** | Produces the §7 manifest, populating Postgres-writes / vault-writes / raw-files / sources / open-issues / suggested-next-actions / costs. Always includes the candidate routing summary so the meta-orchestrator can act immediately. | `write-manifest` |

**Why this split:** the work decomposes naturally into "fetch the breadth → deduplicate → diff against history → filter → record." Each sub-agent has a focused scope, keeping the scanning logic debuggable in isolation. The split is not load-bearing for v1 — if plan doc 09 lands on a leaner pattern, this team adopts it.

**Note on skills scope:** skills are session-scoped, not sub-agent-scoped. The "Skills used" column is a responsibility hint, not an exclusivity claim. Exact invocation pattern is a plan doc 09 concern and is intentionally not pinned here.

---

## 6. Skills

Skills are reusable analytical capabilities (master_plan §19) configured under `teams/market-scanner/skills/` and/or in the shared skills library. **Internals are deferred to plan doc 14.** This list is the surface area required by the sub-agent structure above; plan doc 14 will decide which are team-local vs library-wide.

| Skill | One-line description | Status |
|---|---|---|
| `scan-portal-list-pages` | Given a portal URL configuration, paginate list-page results and extract listing IDs, prices, property types, and key metadata fields. Handles portal-specific pagination patterns. | to-be-defined-in-doc-14 |
| `archive-artifacts` | Write raw list-page HTML or JSON to `shared/artifacts/{YYYY-MM-DD}/` with provenance metadata. (Shared library skill, also used by Team 1.) | to-be-defined-in-doc-14 |
| `dedup-listings` | Given a multi-portal listing set, identify duplicates by fuzzy-matching on address / price / surface / agent-reference-number across portals. Return a deduplicated set with `source_count` ≥ 1 on each record. | to-be-defined-in-doc-14 |
| `detect-listing-changes` | Compare a current listing set against the Postgres `listings_seen` store. Classify each listing as new / price-reduced / price-increased / unchanged / withdrawn. Return only the delta. | to-be-defined-in-doc-14 |
| `apply-watchlist-filters` | Given a delta set and a buyer-brief watchlist (price band, property type, geography), apply coarse band-pass filters and assign a priority tier (`high` / `medium` / `low`) to listings that pass. | to-be-defined-in-doc-14 |
| `read-channel` / `write-channel` | Read pending tasks; append `In progress` / `Done` / `Failed` / `Blocked` updates. (Shared library skills.) | to-be-defined-in-doc-14 |
| `write-manifest` | Produce the §7 manifest. (Shared library skill.) | to-be-defined-in-doc-14 |

Every skill emits **provenance** (URLs / portal identifiers / row IDs consulted) and a **confidence level** (`high` / `medium` / `low`) for any claim it returns. This is non-negotiable per master_plan §3.

---

## 7. Outputs (per master_plan §9.4)

The §9.4 decision tree governs where each piece of output lands. A typical successful full-scan run writes to four of the five destinations; vault entity-pair notes apply only if Market Scanner owns entities that warrant them (see §7.2).

### 7.1 Postgres writes

| Table (logical name) | Operation | Per-run cardinality | What it records |
|---|---|---|---|
| `listings_seen` | UPSERT (insert new; update changed; mark withdrawn) | Many — one row per unique listing detected across all portals | The persistent listing store: listing ID, source portal, URL, price, property type, geo, first-seen date, last-seen date, last-known status (active / price-reduced / withdrawn), `source_count` (number of distinct portals listing this property), provenance. |
| `listing_changes` | INSERT | 0–many per run — one row per detected change event | Each price-reduction, price-increase, or withdrawal detected in this run, with before/after values and timestamps. These are the discrete event records. |
| `signals` | INSERT | 0–many per run — one row per signal emitted | Signals emitted by this run: new-candidate, sharp-price-reduction, multiple-withdrawal-cluster, etc. Each carries a confidence level (`high` / `medium` / `low`) and provenance. |
| `scan_runs` | INSERT | 1 per run | Run-level metadata: timestamp, countries scanned, portals scanned, total listings seen, new listings found, changes detected, candidates routed, run-level confidence. |

**Versioning constraint (from decisions file OQ #4 closure):** `listings_seen` rows are never overwritten destructively — when a listing is re-observed, its fields are updated in place (UPSERT) but prior change events are preserved in `listing_changes`. Full change history is retained for calibration value. Schema details (column types, indexes, foreign keys) are deferred to plan doc 12.

**Deduplication constraint (from decisions file OQ #5 closure):** The same property listed on multiple portals is stored as one row in `listings_seen`, not one row per portal. The `source_count` field (integer ≥ 1) records how many distinct portals listed it. Deduplication logic (fuzzy-match on address / price / surface / agent reference) is for plan doc 14 (`dedup-listings` skill) to specify; the commitment to dedup at this layer is fixed.

**Confidence:** every `signals` row and every `scan_runs` row carries a confidence level using the `high | medium | low` scale (decisions file OQ #2 closure). Per-listing confidence is stored on `listings_seen` rows (reflecting data quality, portal friction, and how many independent portals confirmed the listing). Run-level confidence is the summary over the whole scan.

### 7.2 Obsidian vault writes (Philosophy 3 — master_plan §10)

Team 2 does **not** write to `vault/10-properties/`. That folder is owned by Team 1 (Property Analyzer), which creates the entity-paired property note when it performs deep analysis. The Market Scanner operates at scan tier; it does not produce per-property narrative analysis.

The Market Scanner writes to:

| Path | Operation | Notes |
|---|---|---|
| `vault/15-market-scans/{YYYY-MM-DD}-{country}-scan-{run_id}.md` | Created per scan run per country | Narrative summary of what the scanner found in a given country on a given run: total listings seen, significant new candidates, price-reduction clusters, notable withdrawals, coverage gaps declared. Human-readable, Obsidian-browseable. This is the Philosophy-3 narrative surface for the `scan_runs` Postgres entity. Each note is paired with the `scan_runs` row via frontmatter `entity_id`. |
| `vault/99-runs/{YYYY-MM-DD}-market-scanner-{run_id}.md` | Created | Short run log per master_plan §10.2. |

**Writer policy note (§10.2 implication):** `vault/15-market-scans/` is a **new folder** not listed in master_plan v0.5 §10.2. It requires a `_README.md` specifying who can write to it, naming convention, and required frontmatter fields. That `_README.md` is written under plan doc 12 (Memory & Storage) when the vault is materialised. Until then, this document commits to the folder name and the writer: Market Scanner is the sole writer. This is flagged in §12 as a minor addition to master_plan §10.2's folder list.

The Market Scanner does **not** write to `vault/20-markets/`, `vault/30-neighborhoods/`, `vault/40-forecasts/`, `vault/50-regulations/`, `vault/70-buyer-briefs/`, or `vault/80-deal-pipeline/`.

### 7.3 Raw artifacts

| Path | Contents |
|---|---|
| `shared/artifacts/{YYYY-MM-DD}/scan-{country}-{portal}-page-{N}.html` | Raw HTML of each list page fetched during the scan, one file per portal page. |
| `shared/artifacts/{YYYY-MM-DD}/scan-{country}-{portal}-listings.json` | Extracted structured data from that portal's list pages (listing IDs, prices, types, URLs), before deduplication. |

Naming and metadata are subject to a shared convention to be ratified in plan doc 12 / 14. The current commitment: every raw artifact is traceable to its source URL via its filename and a sidecar provenance note in the manifest.

### 7.4 Manifest

One manifest per channel task, written to:

```
shared/inbox/{manifest_id}.md
```

**Schema:** master_plan §7. **This document does not redefine it.** What the Market Scanner always populates:

- `manifest_id`, `team: market-scanner`, `run_started`, `run_completed`
- `trigger.type: channel-task`, `trigger.channel: meta-to-market-scanner`, `trigger.task_id: TASK-NNN`
- `status`: `completed` | `partial` | `failed`
- `confidence`: `high` | `medium` | `low` — the run-level summary. Run-level confidence always uses the `high | medium | low` scale (decisions file OQ #2 closure); per-listing confidences live on `listings_seen` rows and are not repeated in the manifest header.
- "Run summary" + "Key findings" sections — narrative covering: countries scanned, total listings seen, new listings found, significant signals, coverage gaps declared
- Postgres-writes table (§7.1)
- Vault-writes table (§7.2)
- Raw-files table (§7.3)
- Sources-consulted list — every portal URL set, every buyer brief read
- **Candidate routing table** — list of listing IDs flagged as candidates with priority tier, source portal, asking price, and why the watchlist filter passed. This is the primary actionable output for the meta-orchestrator: it reads this table to decide which listings to task to Team 1.
- Open-issues / flags — coverage gaps, portals that blocked access, portals that were rate-limited, countries with thin coverage, anti-bot escalations needed
- Suggested-next-actions — typically "assign the following {N} candidates to Team 1 via their channel task" so the meta-orchestrator can act
- Costs

### 7.5 Channel reply

Per master_plan §8.5, the team appends a `**Reply:**` paragraph and flips the TASK block to `Status: Done` (or `Failed` / `Blocked` per §10). The reply is **conversational and brief** (3–6 sentences); the manifest is the structured record. The reply links to the manifest.

Example reply (for guidance, not a template):

> Done. Scanned 6 portals across GR + CY + PT + ES. Found 47 new listings, 12 price reductions, 3 withdrawn. 8 candidates pass the active buyer watchlist (PT preference, €600k–€1.2M, residential). Routing 8 candidates — 3 high priority, 5 medium. ES coverage gap declared: Idealista DataDome blocked; Pisos.com only. See manifest for full candidate table and suggested next TASKs.

---

## 8. Data sources

The full inventory — URLs, coverage, language, access type, anti-bot posture, list-page accessibility, recency signals, volume estimates, confidence — is in:

```
development/research/data-sources-market-scanner.md
```

(version 0.1, dated 2026-05-07). The cross-team source consistency context is in:

```
development/research/data-sources-property-analyzer.md
```

(version 0.1, dated 2026-05-06). This plan does **not** duplicate those documents; it summarises the top sources per country and the structural gaps the team should expect to hit first.

### 8.1 Top free-public scan sources per country

The portals named below are listed as **current top free starting sources only**, not as committed integrations. The canonical inventory and access policy live in `development/research/data-sources-market-scanner.md` and ultimately in plan doc 13 (Data Sources); this section is a snapshot for orientation.

Per the cited research §7.1:

- **Greece** — Spitogatos (primary; ~200k–300k for-sale listings; JS-heavy, medium anti-bot, URL-based pagination); XE.gr Property (independent corpus; ~150k–250k for-sale; classifieds infrastructure, medium anti-bot); iAuction.gr (best free off-market judicial auction source; paginated; low anti-bot).
- **Cyprus** — BuySell Cyprus (dominant; ~75k–100k for-sale listings; 71–82% market share; low–medium anti-bot; daily listing updates); Bazaraki (independent; FSBO + agent; low anti-bot; community scraper pattern confirms scrapability; ~20k–40k for-sale); DLS Transfers of Sales statistics (best free macro transaction signal across all four countries; monthly; supports snap-check).
- **Portugal** — Casa SAPO (lowest anti-bot posture of the major PT portals; ~200k+ for-sale listings; SAPO/Altice infrastructure; scan SAPO only — same DB as SUPERCASA); Imovirtual (OLX Group; independent from SAPO; ~120k–180k for-sale; OLX publication-date timestamps — strong recency signal); e-Leilões.pt (official judicial auction platform; legally mandated; real estate dominated €593.5M in 2024; free public browse; valuable off-market signal).
- **Spain** — Subastas BOE.es (best free off-market source for Spain; government portal; 1,200+ active property auctions; low anti-bot; paginated without login); Pisos.com (lowest anti-bot posture of the major ES listing portals; ~300k–500k listings; confirmed as target in multi-portal crawlers; national coverage); Fotocasa (second largest ES portal; Cloudflare protection — high friction for automated scan; ~600k–800k listings; viable with browser-automation tooling but an escalation trigger first).

### 8.2 Structural scanning gaps and infrastructure triggers

Per the cited research §7.2, the walls the Market Scanner is most likely to hit. Each is a **future-infrastructure trigger** under master_plan §4.2 (build-only-what's-demanded). None is built speculatively.

| Gap | Affects | Infrastructure trigger |
|---|---|---|
| Idealista DataDome protection | PT (primary), ES (primary) | Market Scanner hits DataDome wall on Idealista list-pages; Slava decides whether to accept reduced coverage, request Idealista API partner access, or build a residential-proxy MCP. Per decisions file OQ #3 closure, this is explicitly build-on-demand: `Status: Blocked` + manifest open-issue triggers the decision. |
| Fotocasa Cloudflare protection | ES | Fotocasa returns 403 / CAPTCHA during scan; escalate to browser-automation or proxy MCP. Same build-on-demand gate. |
| No native "new listings" RSS / feed on any major portal | All four countries | None of the primary portals expose an official new-listings feed. The scanner must implement full list-page re-scan + ID-set diff as its change-detection mechanism. This is a design constraint baked into the `detect-listing-changes` skill, not a triggerable infrastructure gap per se. |
| Sold / withdrawn signal latency | All four countries | Major portals remove sold / withdrawn listings with a delay (hours to days). 404 on a previously-seen URL is the viable inference mechanism; requires persistent URL store in Postgres (`listings_seen`). |
| Bazaraki / BuySell direct automated access | CY | Both portals returned 403 on direct automated fetch in research tests. Bazaraki community-scraper pattern (polite delays) worked without blocks, suggesting session management resolves this. Trigger: if polite-crawl approach still fails, escalate to Playwright / Puppeteer browser automation. |
| Volume scale (Idealista ES) | ES | ES Idealista corpus is ~1M+ listings; Pisos.com (300k–500k) covers ~20–30% of the market. The scanner must declare its ES coverage gap explicitly in every manifest when Idealista is unavailable. |
| Longitudinal sold-price inference | All four countries | Per-property transaction prices are non-public in all four countries. Detecting "sold at approximately asking price" requires matching a delisted listing with a registry transaction. Long-term trigger: a longitudinal scraping store is shared with Team 1's comps need. Plan docs 11 / 12 / 13. |

### 8.3 Paid sources

Per master_plan §17, paid sources (Idealista Search API commercial tier, Apify actors, BrightData residential proxies, Confidencial Imobiliário full data) are **out of scope in v1**. The cited research §6 lists them for completeness only. The Market Scanner must not invoke any paid endpoint without explicit Slava approval.

### 8.4 Source-cycle hygiene

Per the cited research disclaimer, any URL in the source inventory older than 90 days needs a live re-check before being relied on for production scanning. The Market Scanner surfaces stale-URL warnings via the manifest's open-issues field; refreshing the inventory itself is a research-team responsibility, not this team's.

---

## 9. Workflow

The standard channel-task lifecycle (`Pending` → `In progress` → `Done` | `Failed` | `Blocked`) is master_plan §8.4. The read-detection algorithm is master_plan §8.7. This section specifies what Market Scanner does *between pickup and reply*.

### 9.1 Single-task workflow

1. **Pick up.** Orchestrator scans `shared/channels/meta-to-market-scanner.md` for `Status: Pending`, picks the oldest (master_plan §8.7).
2. **Acknowledge.** Flip the TASK block to `Status: In progress`. Stamp `author: market-scanner` and the timestamp.
3. **Resolve inputs.**
   - Read the task instruction to determine scan scope: which countries, which portals, which buyer brief watchlist.
   - Read the referenced buyer brief(s) from `shared/briefs/active/{brief_id}.md`. Extract watchlist parameters (price band, property type, geography). If brief is missing → `Blocked`.
   - Read the prior scan state: query Postgres `listings_seen` to get the ID set from the last scan for each country + portal in scope. This is the baseline for diff computation.
4. **Scan portals (per country in scope).** For each country in scope, Portal-scanner paginates the configured portals' list pages. Archives raw HTML and extracted JSON to `shared/artifacts/{YYYY-MM-DD}/`. If a portal blocks access (403, CAPTCHA, DataDome) → log the portal as `blocked` in the open-issues field; continue with remaining portals for that country; do not abort the whole scan.
5. **Dedup.** Dedup-agent receives the raw multi-portal listing sets per country. Deduplicates across portals. Produces a deduplicated listing set with `source_count` ≥ 1 per record. (OQ #5 closure: dedup at this layer, `source_count` preserved.)
6. **Detect changes.** Change-detector compares the deduplicated set to the Postgres baseline from step 3. Classifies each listing: new / price-reduced / price-increased / unchanged / withdrawn. Returns the delta set only.
7. **Apply watchlist filters.** Candidate-router applies the buyer-brief watchlist parameters to the delta set (and to the full set for "monitoring" mode). Assigns priority tier (`high` / `medium` / `low`) to candidates that pass. Listings that fail all filters are recorded in Postgres (`listings_seen` update) but not routed.
8. **Write Postgres.** Orchestrator (or its delegated skills) writes:
   - `listings_seen`: UPSERT — new rows for new listings, updates for price-changed listings, status-update for withdrawn. (OQ #4 closure: never destructive overwrite; prior change events preserved in `listing_changes`.)
   - `listing_changes`: INSERT — one row per change event in the delta.
   - `signals`: INSERT — one row per candidate signal, price-reduction signal, or withdrawal cluster.
   - `scan_runs`: INSERT — one row for this run's metadata.
9. **Write vault.** Write `vault/15-market-scans/{YYYY-MM-DD}-{country}-scan-{run_id}.md` for each country scanned — narrative summary of what was found. Write `vault/99-runs/{YYYY-MM-DD}-market-scanner-{run_id}.md`. These notes are paired with their `scan_runs` Postgres rows via frontmatter (Philosophy 3 per master_plan §10).
10. **Write the manifest.** Manifest-writer produces `shared/inbox/{manifest_id}.md` per master_plan §7, populating every section listed in §7.4 above, including the candidate routing table. The manifest is the meta-orchestrator's primary input for deciding which listings to forward to Team 1.
11. **Reply on the channel.** Append a brief conversational `**Reply:**` paragraph to the TASK block, flip `Status:` to `Done`, link the manifest path. Stamp `Completed: ...` and `author: market-scanner`.
12. **Stop.** End the run; the session may then pick up the next `Status: Pending` or end.

### 9.2 What the team explicitly does *not* do mid-task

- Open new TASKs to Team 1 or any other team. (That is the meta-orchestrator's job. The Market Scanner *suggests* next actions — "task Team 1 with these 8 candidates" — in its manifest; it does not write to other teams' channels.)
- Fetch individual listing pages deeply (photos, floor plans, full listing HTML). Depth fetching of specific listings is Team 1's job.
- Write to Postgres tables owned by other teams.
- Write to `vault/10-properties/`. (Team 1's Philosophy-3 territory.)
- Touch `shared/outbox/`. (Meta-orchestrator's job.)

---

## 10. Failure modes

Every failure must be surfaced via channel `Status` *and* a manifest entry. The team never silently degrades.

| Failure | Channel status | Manifest signal | Suggested resolution path |
|---|---|---|---|
| Portal blocked by DataDome / Cloudflare (Idealista PT, Idealista ES, Fotocasa) | `Done` (partial) | `status: partial`; open-issue: "needs credentialed-fetch / anti-bot bypass capability (shape TBD in doc 11 / 13) — {portal} blocked"; coverage gap declared | Trigger build-on-demand per decisions file OQ #3 closure: manifest open-issue + `Status: Blocked` if coverage is critically thin; Slava decides whether to invest in anti-bot bypass for this portal. |
| Portal returned 403 or rate-limited at moderate volume (BuySell, Bazaraki) | `Done` (partial) | `status: partial`; open-issue: "rate-limited on {portal} — reduced coverage" | Retry with polite delays on next activation; if persistent, escalate to browser-automation MCP (shape TBD in doc 11 / 13) (build-on-demand). |
| Buyer brief missing or unreadable | `Blocked` | `status: failed`; open-issue: "brief reference {id} not found" | Meta-orchestrator must repair the brief reference before re-issuing the task. |
| Postgres baseline unavailable (first-ever scan or DB failure) | `Done` | open-issue: "no prior baseline — full scan treated as all-new; change-detection unavailable for this run" | Proceed; treat all listings as new; note that sold/withdrawn detection requires at least two scans. |
| Fewer than N portals accessible per country (below configured threshold) | `Done` (partial) | `status: partial`; open-issue: "country {X} coverage thin — only {portals} accessible" | Declare coverage gap in manifest; meta-orchestrator may decide whether to accept or re-run. |
| No candidates pass watchlist filters | `Done` | open-issue: "0 candidates for brief {id} in this scan" | Legitimate outcome; meta-orchestrator may widen the watchlist or accept. |
| Dedup service produces unexpected duplicates (fuzzy-match failure) | `Done` | open-issue: "dedup confidence low — {N} possible duplicates flagged for manual review" | Escalate to plan doc 14 (`dedup-listings` skill) for calibration; routing table carries the duplicates for human review. |
| Skill / sub-agent malfunction (hallucination, malformed output) | `Failed` | `status: failed`; open-issue describing what broke | Slava / dev team investigates; plan doc 14 may need revision. |
| Scan takes longer than human-tolerable time per master_plan §16 (system success criteria) | `Done` (partial) | open-issue: "scan timed out after {N} portals — remaining portals not scanned" | Reduce scan scope per activation or parallelize portal fetching (doc 09 / 16 decision). |

The team prefers `partial Done` over `Failed` whenever it has produced *some* defensible output. `Failed` is reserved for cases where there is nothing the meta-orchestrator can act on. `Blocked` means "I need something I don't have."

---

## 11. Dependencies on other plan docs

Dependencies split into two classes: **build prerequisites** (docs that must exist before this team can be built) and **operational prerequisites** (docs that gate evaluating / calibrating the team's outputs in production, but not building it). Order within each class does not imply priority — that is plan doc 16's job.

### 11.1 Build prerequisites

These plan documents must be at least drafted, and ideally approved, before the Market Scanner can be built.

| Doc | What this team needs from it |
|---|---|
| **09 — Per-Team Orchestrator Pattern** | The concrete pattern for orchestrator + sub-agents inside one Claude Code session. §5 above names roles; doc 09 specifies the routing / context-passing / result-aggregation pattern. |
| **11 — MCP Layer** | Specs for any MCP servers the team needs once it provably hits a wall — list-page scraper, browser-automation MCP, proxy MCP for DataDome bypass, dedup service. None pre-built per master_plan §4.2. |
| **12 — Memory & Storage** | Concrete schemas for `listings_seen`, `listing_changes`, `signals`, `scan_runs`; the vault folder `_README.md` for `vault/15-market-scans/`; conventions for `shared/artifacts/{date}/` naming. |
| **13 — Data Sources** | Per-country source-access specifics, scraping policy, portal configurations, refresh cadence, anti-bot escalation policy, paid-source boundary. The §8 inventory in `development/research/data-sources-market-scanner.md` feeds doc 13. |
| **14 — Skills Library** | Internals (prompt + tool surface + I/O contract) for every skill named in §6, including `dedup-listings` (which must implement the OQ #5-closure dedup commitment) and `detect-listing-changes`. |
| **15 — Manifest + Channel Schemas (formal spec)** | The formal validation spec for what master_plan §7 / §8 describe informally. The team will validate its manifests and channel updates against it. |
| **16 — Build Sequence** | Decides when this team is built relative to the others. Until then, status remains "planned, not built." |

**Team 1 relationship:** The Market Scanner routes candidates to Team 1 (Property Analyzer) via the meta-orchestrator — it does not call Team 1 directly (master_plan §4.3 strict isolation). Therefore Team 1 does not need to be built *before* Team 2. Both can be built independently; they communicate only through the meta-orchestrator. However, if Team 2 is activated in production before Team 1 exists, its candidate routing outputs will simply accumulate in manifests unactioned until Team 1 is available. Plan doc 16 will decide the actual build order.

### 11.2 Operational prerequisites (consumption dependencies)

These plan documents do not gate building this team but gate evaluating and improving it once it is running.

| Doc | Relationship |
|---|---|
| **17 — Testing & Calibration Strategy** | Defines confidence-level calibration, backtest harness, and recall / precision metrics for the scanner (e.g. "what fraction of listings that passed the watchlist filter were subsequently accepted by Team 1 as worth analyzing?"). The Market Scanner's signals and scan_runs records are inputs to Team 8 (Calibration). Doc 17 is a consumption dependency — not a build prerequisite. |
| **10 — Meta-Orchestrator** | The meta-orchestrator is the downstream consumer of every manifest the Market Scanner writes. Team 2 can be built and produce manifests before the meta-orchestrator's plan doc exists; the manifests will simply await consumption. However, the full candidate-routing loop (scan → manifest → meta routes candidates to Team 1) only closes when the meta-orchestrator is operational. |

The team does **not** depend on docs 18 / 19 / 20 (Future state). It can be built and run without them.

---

## 12. Conflicts with master_plan

**One minor addition to master_plan §10.2 (vault folder list):**

`vault/15-market-scans/` is proposed as a new vault folder for Market Scanner's Philosophy-3 scan-run narrative notes. This folder does not appear in master_plan v0.5 §10.2's vault layout. The addition is consistent with the Philosophy 3 principle (every Postgres entity has a paired vault note, written by the entity-owning team) — it is an extension of the pattern, not a contradiction of it. The exact folder name is a proposal; Slava may rename it (e.g. `vault/12-scan-runs/` or `vault/15-scans/`) at review. Once ratified, the folder and its `_README.md` are materialised under plan doc 12.

**One supersession already in effect (channel filenames):**

The channel filename used throughout this document — `meta-to-market-scanner.md` — reflects the ASCII convention adopted in `development/FounderDesicions/Desicion-task-5.md` §3 sanity-check 2, which supersedes the `↔` glyph convention in master_plan v0.5 §8.1, §8.2, §9.1, and §6.2. This is not a new conflict introduced by this document; the decisions file is the constitutional supplement and this document simply applies it.

No other conflicts with master_plan v0.5 exist in this draft.

---

## 13. Open questions

| # | Question | Proposed deferral / resolution point | Owner |
|---|---|---|---|
| MS-1 | **Scan cadence granularity.** The task brief determines scan scope (all countries, one country, watchlist-only). Should there be a standard scan profile (e.g. "daily full scan" vs "weekly deep scan") defined in the team's CLAUDE.md, or should each task carry its own scope? This affects how the orchestrator interprets a task with no explicit scope. | Defer to plan doc 09 (orchestrator pattern) and the team's CLAUDE.md when built. | Slava + dev team |
| MS-2 | **`vault/15-market-scans/` folder name and granularity.** The proposed folder name is a new addition to master_plan §10.2. Is one vault note per country per run the right granularity, or should there be one note per run across all countries? Does the folder need a different name? | Resolve when plan doc 12 (Memory & Storage) is drafted; the doc 12 author should ratify the folder name and note granularity against the vault's overall structure. Ratify in `vault/15-market-scans/_README.md`. Update §12 of this doc if the folder name changes. | Slava |
| MS-3 | **Dedup threshold.** The `dedup-listings` skill must choose a fuzzy-match threshold (e.g. same address + price within 5% + same surface = one listing). Too strict: misses real duplicates across portals. Too loose: merges genuinely different listings. The threshold is a calibratable hyperparameter. | Defer to plan doc 14 (Skills Library) when `dedup-listings` is specified. Plan doc 17 (Testing & Calibration) should define a recall / precision metric for the dedup layer. | Dev team |
| MS-4 | **Coverage-gap declaration policy.** When Idealista (dominant in PT and ES) is blocked, the scanner's manifest declares a coverage gap. Should there be a standard format and severity scale for these declarations (e.g. "critical coverage gap — primary portal inaccessible" vs "minor gap — secondary portal unavailable")? The meta-orchestrator needs to be able to parse these declarations to decide whether the scan is actionable. | Defer to plan doc 15 (Manifest + Channel Schemas formal spec); the manifest schema should include a structured coverage-gaps field. | Dev team |
| MS-5 | **Watchlist filter location.** Should the coarse watchlist filter parameters (price band, property type, geography) be extracted from the buyer brief at runtime (current design), or should there be a persistent "watchlist config" in Postgres that the meta-orchestrator maintains and the scanner reads? The runtime-extraction model is simpler; the persistent-config model allows the meta-orchestrator to update the watchlist without issuing a new task. | Defer to plan doc 12 (Memory & Storage) and plan doc 10 (Meta-Orchestrator). Resolve before the team is built. | Slava |
| MS-6 | **First-scan bootstrap.** On the very first activation, there is no prior baseline in `listings_seen`. The scanner will treat every listing as "new." Should the first scan have a special "bootstrap" mode that does not emit `new-candidate` signals at scale (to avoid overwhelming the meta-orchestrator)? Or should the meta-orchestrator be aware that the first manifest is a baseline run rather than a change-detection run? | Defer to plan doc 09 (orchestrator pattern) and plan doc 10 (meta-orchestrator). The task instruction can explicitly flag "this is the bootstrap scan." | Dev team |
| MS-7 | **`shared/artifacts/` retention for scan pages.** A full four-country scan across 6+ portals at 30–60 pages per portal generates substantial raw HTML. Retention policy for scan-tier artifacts (as distinct from the single-listing artifacts Team 1 saves) may differ. | Defer to plan doc 12 (Memory & Storage). | Slava |

---

## 14. Document control

| Field | Value |
|---|---|
| Document ID | 02-market-scanner |
| Version | 0.2 |
| Author | Claude (plan-author) for Slava |
| Review status | Approved |
| Approved by | Slava (via Claude navigator-mode delegation per `slava-prefers-navigator-mode` memory) |
| Approved date | 2026-05-07 |
| Reviewers | Slava, founding partners |
| Approval gate | Slava sign-off (cleared 2026-05-07 via `Desicion-task-9.md`) |
| Last updated | 2026-05-07 |
| Master_plan version reviewed against | 0.5 |
| Decisions files reviewed against | `development/FounderDesicions/Desicion-task-5.md` (v1.0 final, 2026-05-07) and `development/FounderDesicions/Desicion-task-9.md` (v1.0 final, 2026-05-07) — constitutional supplements to master_plan v0.5 |
| References | `development/plans/master_plan.md` (constitution, v0.5); `development/plans/01-property-analyzer.md` (canonical Phase B template, v0.2, approved 2026-05-07); `development/research/data-sources-market-scanner.md` (v0.1, 2026-05-07); `development/research/data-sources-property-analyzer.md` (cross-team source consistency, v0.1, 2026-05-06); `development/research/review-02-market-scanner.md` (v0.1 review, 2026-05-07); `development/FounderDesicions/Desicion-task-5.md` (Slava decisions on doc 01); `development/FounderDesicions/Desicion-task-9.md` (Slava decisions on doc 02 — closes MS-2, ratifies vault/15-market-scans/, establishes downstream-team build-order principle) |

---

## Changelog

### v0.2 — 2026-05-07

Applied the plan-reviewer's findings from `development/research/review-02-market-scanner.md` (verdict: APPROVE WITH MINOR FIXES; 0 Critical, 0 Major, 3 Minor). All Minor findings addressed; none skipped.

| Finding | Severity | Resolution |
|---|---|---|
| **F-01** — §2 "continuously refreshed" and "always-on scanning layer" imply autonomous operation, in tension with master_plan §3 / §4.4 (manual activation, no autonomous schedulers) | Minor | Replaced "continuously refreshed" with "periodically refreshed (on each manual activation)" in the §2 opening sentence. Replaced "always-on scanning layer" with "systematically activated scanning layer" in the §2 closing paragraph. Both replacements align the mission-statement prose with the manual-activation constraint already stated correctly in the §2 bullet list and §9.1 step 1. |
| **F-02** — §10 failure-mode rows named concrete infrastructure shapes ("proxy MCP", "Playwright / Puppeteer") in manifest open-issue strings, pre-committing to shapes that are doc 11 / 13 concerns | Minor | Softened the DataDome / Cloudflare row open-issue string from "needs credentialed-fetch or proxy MCP — {portal} blocked" to "needs credentialed-fetch / anti-bot bypass capability (shape TBD in doc 11 / 13) — {portal} blocked". Softened the 403 / rate-limit row resolution from "escalate to Playwright / Puppeteer browser automation" to "escalate to browser-automation MCP (shape TBD in doc 11 / 13)". Mirrors the fix applied to doc 01 v0.2 (F-08). |
| **F-03** — §10 scan-timeout row cited "per master_plan §16" ambiguously; readers familiar with plan-doc numbering could confuse master_plan §16 with plan doc 16 (Build Sequence) | Minor | Added "(system success criteria)" qualifier: "per master_plan §16 (system success criteria)". Reference now unambiguous. |

**Skipped:** none.

**Status:** unchanged — `Draft — awaiting Slava review`. Version bump 0.1 → 0.2 records that the plan-reviewer's findings have been applied; Slava remains the approval gate per master_plan §13.

**Next checkpoint:** Slava review of v0.2 (task-05).
