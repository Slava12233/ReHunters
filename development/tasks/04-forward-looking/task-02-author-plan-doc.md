# Task 02 — Draft plan document `04-forward-looking.md`

**Agent:** `plan-author`
**Status:** Pending
**Depends on:** task-01
**Blocks:** task-03

---

## Context

Author the **fourth Phase B plan document**. Team 4 (Forward-Looking Intelligence) tracks regulatory horizons and planned infrastructure across GR/CY/PT/ES, producing forward-dated forecasts consumed by Team 1 and the meta-team.

**Fourth use of the canonical Phase B template.** Mirror doc 03 v0.2 most closely.

**Required reading:**

1. `development/plans/master_plan.md` v0.5 — constitution
2. `development/FounderDesicions/Desicion-task-5.md` — binding
3. `development/FounderDesicions/Desicion-task-9.md` — binding
4. `development/FounderDesicions/Desicion-task-13.md` — **especially binding** — closes doc 01 OQ #1 (Team 1 strictly read-only on `vault/30-neighborhoods/`); locks two-team co-write protocol; establishes asymmetric build-order rule
5. `development/plans/01-property-analyzer.md` v0.2
6. `development/plans/02-market-scanner.md` v0.2
7. `development/plans/03-macro-researcher.md` v0.2 — latest exemplar; **doc 03 §7.2 is mandatory reading** — it specifies the co-write coordination protocol that doc 04 inherits
8. `development/research/data-sources-forward-looking.md` (cite in §8)
9. `development/research/data-sources-macro-researcher.md` (for cross-team consistency)

**Hard rules:**

**Geographic / scope:**
- GR/CY/PT/ES only.
- Free / public sources only as primary.

**Decisions-file constraints (BINDING):**
- Channel filename: `shared/channels/meta-to-forward-looking.md` — ASCII.
- Confidence scale: `high | medium | low` everywhere — including for forecast outputs. Forecasts are probabilistic; that's expressed via the same three-bucket scale, NOT via numerical probability fields. If you're tempted to add probabilities, that's an RFC.
- Re-records of forecasts / regulatory entries: versioned, never overwriting. **Critical for forecasts** — when an event materializes or a forecast is revised, prior version preserved for calibration.
- Comp dedup + `source_count`: applies if the team dedups regulatory sources.
- Credentialed-fetch / anti-bot: build-on-demand only.
- `vault/15-market-scans/` read-only (Team 2's territory).
- **Doc 01 OQ #1 closure (Desicion-task-13):** Team 1 strictly read-only on `vault/30-neighborhoods/`. Team 4 is one of two authorized writers (Team 3 + Team 4). Reflect this in §7.2 and §11.
- **Two-team co-write protocol (doc 03 §7.2):** doc 04 inherits the named-section-per-team / `Last updated by:` stamp / no-delete / symmetric protocol. Doc 04 may refine its own section structure (e.g. specifying what the Team 4 section contains: regulatory horizons, infrastructure announcements, forecast time-horizon) but must respect Team 3's section.
- **Asymmetric build-order:** Team 4 produces standalone-useful outputs (forecasts and regulatory notes are useful research artifacts before Team 1 exists). Therefore Team 1 is NOT a hard build prereq for Team 4. Apply this in §11.1 same way doc 03 did.

**Vault writes (master_plan §10.2):**
- Team 4 writes `vault/40-forecasts/{country}-{topic}.md` and `vault/50-regulations/{country}-{topic}.md`.
- Team 4 co-writes `vault/30-neighborhoods/{country}-{city}-{neighborhood}.md` with Team 3 (per the locked-in protocol).
- Team 4 may write `vault/60-research-notes/` for cross-country forward-looking essays (per master_plan §10.2 "any team can write here").
- Team 4 writes `vault/99-runs/{date}-forward-looking-{run_id}.md`.
- Team 4 reads but does NOT write `vault/10-properties/`, `vault/15-market-scans/`, `vault/20-markets/` (Team 3's territory), `vault/70-buyer-briefs/`, `vault/80-deal-pipeline/`.
- **No new vault folder needed.**

**Doc 03 MR-4 — TRY TO CLOSE:**
Doc 03 §13 MR-4 asked: "On `vault/30-neighborhoods/` notes, when one team's section is materially changed, is the other team *required* to refresh its section, or is refreshing only *permitted*?" This is doc 04's natural opportunity to resolve. The plan-author should make a recommendation. Slava ratifies at the gate.

**Structural:**
- 14 sections, mirror doc 03 v0.2 exactly.
- §1 final paragraph enumerates 14 sections.
- §11 split 11.1 build / 11.2 operational. (Optional 11.3 if a sub-recommendation needs its own subsection — e.g. doc-03's OQ #1 recommendation. Unlikely for doc 04; MR-4 resolution might fit there or in §13.)
- §14 references all three decisions files.
- Status: `Draft — awaiting Slava review`.

**Anti-patterns:**
- Don't pre-specify Postgres schemas, MCP servers, scrapers, skill internals.
- Don't drift into doc-03 backward-looking macro-narrative language. Doc 04 is forward-looking.
- Don't propose deterministic forecasts. Forecasts are probabilistic; expressed via `high|medium|low` confidence.
- Don't silently re-open closed OQs.
- Don't propose a new vault folder.
- Don't list Team 1 as a hard build prereq.
- Don't ignore doc 03 §7.2 — the co-write protocol is locked in.

**Content shape (master_plan §12 Team 4):**
- Planned infrastructure horizons (metros, airports, ports, motorways)
- Regulatory horizons (golden visa, tax regimes, STR, foreign-buyer)
- Forecast synthesis combining macro indicators (read from Team 3) with announced drivers
- Outputs feed Teams 1, meta-team
- Likely sub-agents: orchestrator, regulatory-horizon-researcher, infrastructure-tracker, forecast-synthesizer, narrative-writer, manifest-writer

When done, report back with: file written, section count + word count, OQs added (with deferral targets), conflicts flagged in §12, recommendation made on doc 03 MR-4 (if any), what was deferred, decisions-file constraints honored confirmation, channel path ASCII confirmation, no-new-vault-folder confirmation, §11.1 does NOT list Team 1 as hard build prereq confirmation, doc 03 §7.2 protocol respected confirmation.