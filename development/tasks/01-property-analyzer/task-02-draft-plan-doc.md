# Task 02 — Draft plan document `01-property-analyzer.md`

**Agent:** `plan-author`
**Status:** Pending
**Depends on:** task-01
**Blocks:** task-03

---

## Context

Author the **first Phase B plan document** under `development/plans/`. This document specifies the Property Analyzer team — its mission, sub-agent structure, skills, inputs, outputs, data sources, workflow, failure modes, dependencies, conflicts, and open questions.

This is the prototype for plan documents 02–08 (the other team plans). Future team plans will reuse this structure, so getting it right matters.

**Read first:**
- `development/plans/master_plan.md` (the constitution — full read)
- `development/research/data-sources-property-analyzer.md` (output of task-01; cite it in §8)

**Hard rules (recap from your agent definition):**
- Geographic scope: GR/CY/PT/ES only.
- Storage decisions follow master_plan §9.4 decision tree.
- Obsidian Philosophy 3 (master_plan §10): entity-paired notes; Property Analyzer writes BOTH the Postgres `properties` row AND the `vault/10-properties/{country}-{city}-{id}.md` note.
- Manifest format per master_plan §7; channel format per §8 — point to those sections, do NOT redefine them.
- Don't pre-specify Postgres schemas, MCP servers, scrapers, skills internals — those belong to docs 11/12/13/14.
- Status field: `Draft — awaiting Slava review`. Do not advance unilaterally.

---

## What to deliver

Single file: `development/plans/01-property-analyzer.md`.

Use the 14-section team-plan skeleton from your agent definition. Specifics for Property Analyzer:

### Section 2 — Team mission
One paragraph: deep, defensible analysis of a single listing the meta-team has flagged. Output is investor-grade per-property reasoning: pricing vs comps, yield estimate, risks, fit-to-buyer, narrative thesis. The team is **invoked per task** — it does not crawl markets (that's Team 2 — Market Scanner).

### Section 3 — In scope / out of scope
**In scope:** single-listing deep analysis; comparable-sales pull for that listing; pricing, yield, fit-to-buyer; narrative thesis; raw-artifact archival of the listing.
**Out of scope (deferred to other teams):** market-wide scanning (Team 2); macro/regional thesis (Team 3); regulatory/permit horizon (Team 4); ownership/title forensics (Team 5); risk modeling beyond listing-level (Team 6); sentiment/catalysts (Team 7); buyer matching (Team 9, deferred year 1.5+).

### Section 4 — Inputs
- Channel tasks at `shared/channels/meta↔property-analyzer.md` (format: master_plan §8).
- The buyer brief referenced by the channel task (lives in `shared/briefs/active/` and `vault/70-buyer-briefs/`, master_plan §15 stage 1).
- Optional upstream: existing market notes from Macro Researcher (`vault/20-markets/`), neighborhood notes (`vault/30-neighborhoods/`), forecasts (`vault/40-forecasts/`) — read-only.

### Section 5 — Sub-agent structure
Inside one Claude Code session (master_plan §5.2 Principle 1, sub-agents share session context). Propose roughly:
- **Orchestrator** — picks pending channel task, dispatches sub-agents, writes manifest at end.
- **Listing-fetcher** — pulls the canonical listing page + photos + floor plan.
- **Comps-finder** — pulls comparable listings/sales.
- **Pricing-analyst** — derives price-per-sqm, yield estimate, mispricing flag.
- **Narrative-writer** — composes the vault note (investment thesis, risks, fit).
- **Manifest-writer** — produces the §7 manifest.

Name each, one-line role, list skills used. Mark all skills `to-be-defined-in-doc-14`.

### Section 6 — Skills
Bulleted list with one-line descriptions. Examples (you may refine):
- `fetch-listing` — given a URL, retrieve and archive HTML + photos + floor plans.
- `find-comps` — given a property's geo + type + size, return N comparable listings.
- `estimate-yield` — rental yield estimate from local rent data + price.
- `compare-to-buyer-brief` — score fit-to-buyer.
- `write-property-vault-note` — produce the Philosophy-3 entity note.
- `write-manifest` — produce the §7 manifest.

### Section 7 — Outputs (per master_plan §9.4)
- **Postgres writes:** `properties` (one row per analyzed listing); `comps` (N rows); `signals` (mispricing/fit flags). Note: schema details deferred to doc 12.
- **Vault writes:** `vault/10-properties/{country}-{city}-{id}.md` (Philosophy 3 entity note). Update `vault/30-neighborhoods/{...}.md` only if new context warrants — written by Macro Researcher / Forward-Looking primarily; Property Analyzer **appends** under a clearly delimited section. Flag this as an open question if you're unsure.
- **Raw artifacts:** `shared/artifacts/{YYYY-MM-DD}/` — listing HTML, photos, floor plans, related PDFs.
- **Manifest:** one per channel task, written to `shared/inbox/{manifest_id}.md` per master_plan §7.
- **Channel reply:** flip TASK status to Done/Failed/Blocked; short conversational reply; link to manifest. Per master_plan §8.

### Section 8 — Data sources
Cite `development/research/data-sources-property-analyzer.md`. Per country, list the top sources the team will use. Note any country with thin coverage as a future infrastructure trigger (master_plan §4.2).

### Section 9 — Workflow
Step-by-step from `Status: Pending` pickup through `Status: Done` reply. Reference master_plan §8.7 for the read-detection algorithm; you are specifying *Property Analyzer's specific work between pickup and reply*.

### Section 10 — Failure modes
- Listing source paywalled / login-required → `Status: Blocked`.
- Captcha / anti-bot → `Status: Blocked`, request infra (proxy / scraper service via doc 11/13).
- Insufficient comps (< 3) → `confidence: low` in manifest, proceed with caveat.
- Floor-plan / photo unavailable → manifest flag, proceed.
- Buyer brief missing → `Status: Blocked`.

### Section 11 — Dependencies on other plan docs
- Doc 12 (Memory & Storage) — for actual Postgres schema for `properties` / `comps` / `signals`.
- Doc 13 (Data Sources) — for any country where free sources prove insufficient.
- Doc 14 (Skills Library) — for skill internals.
- Doc 15 (Manifest + Channel Schemas) — for formal protocol spec.
- Doc 11 (MCP Layer) — for scraper / fetcher MCP servers built on demand.
- Doc 09 (Per-Team Orchestrator Pattern) — for the orchestrator/sub-agent pattern this team instantiates.

### Section 12 — Conflicts with master_plan
Empty if none. If you find any (e.g. ambiguity in §10's "any team that produces forecasts writes" vs Property Analyzer's role), flag explicitly.

### Section 13 — Open questions
At minimum, surface:
- Should Property Analyzer write to `vault/30-neighborhoods/` (append-only) or only read from it?
- Confidence-level scale (High/Med/Low) — should it match master_plan §7's manifest confidence, or have a finer per-claim grain? (Defer to doc 17 — Testing & Calibration.)
- How should Property Analyzer handle a listing whose seller is also the listing portal (no comparables visible to anonymous browse)? (Defer to doc 11 / 13.)
Add others as you see them.

### Section 14 — Document control
| Field | Value |
|---|---|
| Document ID | 01-property-analyzer |
| Version | 0.1 |
| Author | Claude (plan-author) for Slava |
| Review status | Draft — awaiting Slava review |
| Reviewers | Slava, founding partners |
| Approval gate | Slava sign-off |

---

## Acceptance criteria

- [ ] File `development/plans/01-property-analyzer.md` exists.
- [ ] All 14 sections present.
- [ ] No country other than GR/CY/PT/ES treated as in-scope.
- [ ] No Postgres schema details (those are doc 12).
- [ ] No MCP server / scraper internals (those are docs 11/13).
- [ ] No skill internals (those are doc 14).
- [ ] Manifest and channel sections **point to** master_plan §7 / §8 rather than redefining them.
- [ ] Philosophy 3 honored: Property Analyzer writes the `vault/10-properties/` note alongside the Postgres row.
- [ ] Source-provenance and confidence are mandatory in described outputs (master_plan §3).
- [ ] "Conflicts with master_plan" section exists (even if empty).
- [ ] "Open questions" section has at least 3 items.
- [ ] Document control footer complete; status is `Draft — awaiting Slava review`.
- [ ] Cites `development/research/data-sources-property-analyzer.md` in §8.

---

## Files this task creates

- `development/plans/01-property-analyzer.md`

## Files this task modifies

- None.
