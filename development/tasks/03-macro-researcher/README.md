# Task board: Plan document 03 — Team 3 Macro Researcher

**Plan target:** `development/plans/03-macro-researcher.md` (does not yet exist)
**Constitution:** `development/plans/master_plan.md` v0.5
**Constitutional supplements (BINDING):**
- `development/FounderDesicions/Desicion-task-5.md` (Slava decisions at doc 01 gate, 2026-05-07)
- `development/FounderDesicions/Desicion-task-9.md` (Slava decisions at doc 02 gate, 2026-05-07)
**Phase:** B — Team plans (master_plan §13)
**Template docs:** `development/plans/01-property-analyzer.md` v0.2 + `development/plans/02-market-scanner.md` v0.2 — both Approved 2026-05-07; doc 02 is the latest exemplar of the canonical 14-section Phase B shape
**Status target on completion:** `Approved` (after task-05 Slava gate)

This is **planning work, not build work**. No code, no folder materialization (`teams/`, `shared/`, `vault/`, `infra/`). We produce one Markdown plan document specifying Team 3 (Macro Researcher) — the team that maintains country/region/city macro theses across GR/CY/PT/ES.

---

## Required reading before starting any task

1. `development/plans/master_plan.md` v0.5 — constitution
2. `development/FounderDesicions/Desicion-task-5.md` — supplements master_plan with 5 closed OQs (channel-filename rename, confidence scale lock-in, etc.). Treat as binding.
3. `development/FounderDesicions/Desicion-task-9.md` — supplements master_plan further: ratifies `vault/15-market-scans/`, establishes the new-vault-folder proposal pattern, codifies downstream-team build-order principle. Treat as binding.
4. `development/plans/01-property-analyzer.md` v0.2 — first canonical Phase B template
5. `development/plans/02-market-scanner.md` v0.2 — second canonical Phase B template; latest exemplar of how to apply the constraints from both decisions files
6. `development/research/review-01-property-analyzer.md` and `development/research/review-02-market-scanner.md` — for anticipating reviewer concerns

---

## Tasks

| # | Task | Agent | Status | Depends on | Output |
|---|---|---|---|---|---|
| 01 | Research free public data sources (GR/CY/PT/ES) for Macro Researcher | `data-source-researcher` | Done (2026-05-07) | — | `development/research/data-sources-macro-researcher.md` (67 sources; thinnest coverage: GR due to fragmented cadastre + 4-region RPPI) |
| 02 | Draft `03-macro-researcher.md` — full plan document | `plan-author` | Done (2026-05-07) | 01 | `development/plans/03-macro-researcher.md` (v0.1, ~5.8k words; 7 new OQs MR-1…MR-7; doc 01 OQ #1 recommendation: hold-the-line read-only; §12 clean; vault folders all from master_plan §10.2) |
| 03 | Review the draft against master_plan + both decisions files | `plan-reviewer` | Done (2026-05-07) | 02 | `development/research/review-03-macro-researcher.md` (verdict: APPROVE WITH MINOR FIXES; 0 Critical / 0 Major / 3 Minor; G1–G6 + H1–H4 + I1 all PASS) |
| 04 | Apply review fixes; finalize draft for Slava | `plan-author` | Done (2026-05-07) | 03 | `development/plans/03-macro-researcher.md` v0.2 (3 Minor findings F-01/F-02/F-03 all applied; G1–G6 + H1–H4 + I1 still PASS; status remains `Draft — awaiting Slava review`) |
| 05 | Slava review gate on v0.2 | `human:slava` | Done (APPROVED 2026-05-07) | 04 | Decision in `../../FounderDesicions/Desicion-task-13.md`; doc status → `Approved` (v stays 0.2); doc 01 OQ #1 ratified closed (read-only); two-team co-write protocol locked; asymmetric build-order rule established; doc 04 unblocked |

Tasks 01–04 are agent work, run sequentially. Task 05 is the founder-approval gate — but per the navigator-mode delegation Slava set at task-09 (and recorded in the `slava-prefers-navigator-mode` memory), Claude takes recommended paths on architecture sub-decisions and writes the `Desicion-task-13.md` directly. Slava's involvement is limited to verdict-level prompts and §3 constitutional changes.

---

## Constraints binding on doc 03 from prior decisions

Cumulative — extends every constraint from prior gates. The plan-author and plan-reviewer must enforce all of these:

**From `Desicion-task-5.md`:**
1. Channel filename ASCII: `shared/channels/meta-to-macro-researcher.md`. Never `meta↔macro-researcher.md`.
2. Confidence scale `high | medium | low` everywhere (run-level AND per-claim).
3. Re-records of known entities: versioned, never overwriting.
4. Comp dedup at find layer + `source_count` signal — applies if Team 3 deduplicates anything across portals (it likely doesn't dedup property listings, but may dedup macro indicators across overlapping series).
5. Credentialed-fetch / anti-bot: build-on-demand only.

**From `Desicion-task-9.md`:**
6. `vault/15-market-scans/` is Team 2's territory — read-only for Team 3.
7. **New-vault-folder proposal pattern:** if Team 3's primary entity does not map to an existing master_plan §10.2 folder, the proposal must be flagged in §12 + §13, follow numerical-slot ordering, name the entity it pairs with, and be ratified at the gate. **Likely not needed for doc 03** — Team 3's primary entities (markets, neighborhoods) already map to `vault/20-markets/` and `vault/30-neighborhoods/` per master_plan §10.2.
8. **Downstream-team build-order principle:** when Team A produces outputs whose primary destination is Team B, Team B is a hard build prerequisite for Team A. Doc 03's §11.1 must apply this principle: Team 3's outputs are consumed by Team 1 (Property Analyzer reads `vault/20-markets/` for macro context per doc 01 §4.3 and §11.2). Therefore Team 1 is a hard build prereq for Team 3 — same as for Team 2. **Note this puts doc 16 (Build Sequence) in a position where Team 1 must be built first; Teams 2, 3, 4, 5, 6, 7 each list Team 1 as a prereq.**

**From master_plan §10.2 (already canonical):**
9. Team 3 writes `vault/20-markets/{country}-{city}.md` and `vault/30-neighborhoods/{country}-{city}-{neighborhood}.md`. Forward-Looking (Team 4) is a co-writer of `vault/30-neighborhoods/` per §10.2.
10. Team 3 reads but does not write `vault/10-properties/`, `vault/15-market-scans/`, `vault/40-forecasts/`, `vault/50-regulations/`, `vault/70-buyer-briefs/`, `vault/80-deal-pipeline/`.

**Relevant from doc 01 OQ #1 (still open):**
11. Whether Property Analyzer (Team 1) ever gets append-only access to `vault/30-neighborhoods/` is the open question that doc 03 was specifically named as the resolution point for. **Doc 03 should make a recommendation** (allow append-only carve-out, or hold the line at read-only-for-Team-1). Slava ratifies at the gate.

---

## What Team 3 specifically does (from master_plan §12, for grounding)

- Maintains country/region/city/neighborhood macro theses across GR/CY/PT/ES.
- Synthesizes house-price indices, rental-yield indices, vacancy data, demographic/economic context into narrative-form market notes.
- Outputs are consumed by Team 1 (per-property analysis context), Team 4 (forward-looking forecasts), and meta-team (cross-team context).
- Does NOT do single-listing analysis (Team 1), portal scanning (Team 2), forward-looking forecasting (Team 4), or regulatory-horizon work (Team 4 / 5).

Sub-agents will plausibly include: orchestrator, country-data-fetcher, index-aggregator, narrative-writer, manifest-writer. Don't over-specify; doc 09 sets the orchestrator pattern.

---

## Differences from doc 01 / 02 to anticipate (so doc 03 doesn't accidentally copy doc-01-isms or doc-02-isms)

- Doc 01 is **single-listing depth**, doc 02 is **market-wide breadth scanning**. Doc 03 is **macro narrative synthesis** — different abstraction level (country / region / city, not property or scan).
- Doc 03's outputs are *narrative* — `vault/20-markets/` and `vault/30-neighborhoods/` notes are the primary deliverables. Postgres writes are smaller and more derivative (logically: `markets`, `neighborhoods`, `macro_indicators` rows; small cardinalities per run).
- Doc 03 does not deal with listings, scans, or comps. It deals with national/regional indices (Bank of Greece RPPI, INE PT/ES, CYSTAT/CBC), demographic data, employment data, tourism flows, golden-visa-style policy context.
- Doc 03's failure modes: stale macro data (release lag from national stats offices), inconsistent series across countries, language-localization friction (much GR/PT/ES macro data is published only in the local language).
- Doc 03's data-sources research will overlap heavily with doc 01's macro section but go much deeper into national stats office portals (ELSTAT, CYSTAT, INE PT, INE ES, Eurostat, ECB, Bank of Greece, CBC, Banco de Portugal, Banco de España).
- Doc 03 is **read-heavy on its own outputs**: every other team reads `vault/20-markets/`, so the narrative quality matters disproportionately.

---

## Success criteria for the whole batch

- `development/plans/03-macro-researcher.md` exists at v0.2.
- All 14 standard sections present.
- `plan-reviewer` verdict is APPROVE or APPROVE WITH MINOR FIXES.
- All decisions-file constraints (1–10 above) honored throughout.
- §11.1 lists Team 1 as a build prerequisite (per principle #8).
- Doc 03 makes a recommendation on doc 01 OQ #1 (vault/30-neighborhoods/ append-only carve-out).
- §12 either empty (with "None, and here's why" pattern from doc-02) or explicit about any new refinement.
- §13 open-questions list consistent with all closed OQs from prior gates — no re-litigation.
- Task 05 (Slava gate) clears with APPROVED before doc 04 begins.

---

## Anti-patterns specific to this batch

- **Re-opening closed OQs.** Five from doc 01 + one from doc 02 (MS-2) are closed. Don't reopen.
- **Inventing a new vault folder when the existing ones map cleanly.** `vault/20-markets/` and `vault/30-neighborhoods/` are Team 3's by master_plan §10.2 — use them.
- **Drifting into doc-01 / doc-02 idioms.** Macro narrative ≠ property analysis ≠ portal scanning.
- **Pre-specifying macro-data scrapers / MCPs.** Many national stats portals have tricky APIs or PDF-only releases — these are doc 11 / 13 concerns, not this doc's.
- **Promising granular per-claim numerical confidence.** Decisions file locks `high | medium | low`. If macro indicators want finer granularity, that's an RFC, not a default.
- **Skipping doc 01 OQ #1's recommendation.** Doc 03 was specifically named as the resolution point for the `vault/30-neighborhoods/` write-policy question. The plan-author must address it.
