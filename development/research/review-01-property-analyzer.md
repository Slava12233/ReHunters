# Review: 01 — Team 1: Property Analyzer (v0.1, Draft)

**Reviewer:** plan-reviewer
**Reviewed:** 2026-05-06
**Verdict:** APPROVE WITH MINOR FIXES

## Summary

A disciplined, well-structured first Phase B team plan that respects the constitution and the working method. It correctly defers manifest/channel/skill/schema/scraper internals to their owning docs, applies Philosophy 3 to the property entity, and presents a sub-agent decomposition that names roles without over-specifying the doc-09 pattern. The §7.2 carve-out allowing append-only writes to `vault/30-neighborhoods/` is an unflagged refinement of master_plan §10.2 (the doc admits this in §12 but treats it as "not a conflict" — it is a conflict and should either move to "Conflicts" or be removed). A handful of minor terminological and reference-tidying items would polish it further. No critical issues; one major; the rest minor.

## Findings

### Critical (blocks approval)

_None._

### Major (should fix before approval)

- **[F-01] §7.2 / §12 — vault/30-neighborhoods/ writer policy contradicts master_plan §10.2 but is logged as "not a conflict."** Master_plan §10.2 names Macro Researcher + Forward-Looking as the writers of `vault/30-neighborhoods/`; §7.2 of this draft introduces an append-only write path for Property Analyzer "under a clearly-delimited section." That is a refinement of the constitution, not just an open question. Per the agent rules ("Any conflict must appear in the Conflicts with master_plan section"), this must either (a) be moved into §12 as an explicit conflict requiring Slava's ratification before the team is built, or (b) be removed from §7.2 (default to read-only on neighborhoods) and kept only as Open Question #1 in §13. **What to fix:** pick one — either re-state §7.2's neighborhood entry as "Read-only in v1; append-only behavior is an open question pending §13 Q1 resolution" *or* promote the carve-out into §12 with the explicit text "Conflicts with master_plan §10.2 writer policy; pending Slava ratification."

### Minor (nice to fix)

- **[F-02] §1 — section count mismatch with required structure.** The agent rules require 14 standard sections. This doc has 14 numbered sections, but the canonical list in the rules is "mission → in/out of scope → inputs → sub-agents → skills → outputs → data sources → workflow → failure modes → dependencies → conflicts → open questions → document control" (12 named items + the doc's own "what this is" intro and a separate "team mission" gives 14). The doc satisfies this, but does not include a section explicitly mapping its sections to the required 14 — making auditing harder for downstream team plans that reuse this as a template. **What to fix:** add a one-line note in §1 or §14 confirming the 14-section template is honored, so docs 02–08 can cargo-cult cleanly.

- **[F-03] §4.1 — channel path uses an arrow glyph (`↔`) inline but only some references quote-fence it.** Master_plan uses `meta↔property-analyzer.md` consistently. This draft is consistent too, but on a Windows-first project the literal `↔` character in a filename is risky (some tools / shells / git configurations mishandle non-ASCII filenames). **What to fix:** flag this as a deferred decision in §13 — "Channel filename glyph (`↔` vs ASCII alias such as `meta-to-property-analyzer.md`) — defer to doc 15 / 12." Not a blocker, but worth surfacing for the formal-spec doc.

- **[F-04] §5 — `read-channel` / `write-channel` / `write-manifest` listed under both Orchestrator and Manifest-writer rows.** Skill assignment overlaps between sub-agents (Orchestrator "Skills used: read-channel, write-channel, write-manifest"; Manifest-writer "Skills used: write-manifest"). Minor ambiguity about who actually invokes the skill in a single session. **What to fix:** in §5, add a one-sentence note that skills are session-scoped and the specific sub-agent that invokes each one is a doc-09 concern; this preserves the deferral cleanly.

- **[F-05] §7.1 — column "asking yield estimate" inside the `properties` row description.** The doc commits to *what* lands in Postgres at a logical level, which is fine, but listing specific column-like fields ("asking €/m², asking yield estimate, fit-to-buyer score, confidence levels, source URL, fetch timestamp") tiptoes into doc 12's territory. **What to fix:** soften the parenthetical to "(structured fields TBD in doc 12; logically: identification, location, structural attributes, pricing, derived metrics, provenance, confidence)." Avoids future drift if doc 12 names columns differently.

- **[F-06] §7.4 — manifest `confidence` field reuses master_plan §7's `high | medium | low` but Open Question #2 questions whether that scale is sufficient.** No conflict, but the doc could explicitly note that the run-level confidence in the manifest stays on the §7 scale even if per-claim confidences in Postgres / vault-frontmatter become finer-grained, to preempt drift. **What to fix:** in §7.4, add: "Run-level `confidence` always uses master_plan §7's `high | medium | low`; finer-grained per-claim confidences (see §13 Q2) are stored on the entity, not at run-level."

- **[F-07] §8.1 — country bullets list specific portal names.** Listing primary sources by name (Spitogatos, Bazaraki, Idealista PT/ES, Imovirtual, Casa SAPO, etc.) is mostly fine because they're cited as *current top free starting points*, not as committed integrations. But it does walk close to the doc-13 line. **What to fix:** add a one-line caveat at the top of §8.1: "Listed as current top starting sources only; the canonical inventory and access policy live in `development/research/data-sources-property-analyzer.md` and ultimately in plan doc 13."

- **[F-08] §10 — failure-mode table mentions "doc 11 / 13" and "doc 14" specific scrapers / proxy-MCP-server triggers.** Acceptable because they are framed as *triggers* under master_plan §4.2 (build-only-what's-demanded), not as specifications. But at least one row ("CAPTCHA / anti-bot blocking automated fetch — Infrastructure trigger — proxy MCP server / scraper service per doc 11 / 13") names a concrete infrastructure shape. **What to fix:** tone down to "Infrastructure trigger — credentialed-fetch / anti-bot bypass capability, shape TBD in doc 11 / 13."

- **[F-09] §11 — references doc 17 ("Testing & Calibration Strategy") under Phase E.** Master_plan §13 places doc 17 in Phase E (Operations). The reference is correct. But §11's framing "This team cannot be built until the following plan documents are at least drafted, and ideally approved" applied to doc 17 is overreach — calibration *strategy* doesn't gate building this team; it gates evaluating it. **What to fix:** split §11 into "Build prerequisites" (docs 09, 11, 12, 13, 14, 15, 16) and "Operational prerequisites" (doc 17) — or add a note that doc 17 is a *consumption* dependency (Calibration consumes Property Analyzer outputs), not a build prerequisite.

- **[F-10] §13 — Open Question #1 is essentially the same issue as F-01.** Either keep it here as the deferral mechanism (and remove the §7.2 carve-out, per F-01 option (a)) or move it into §12 as a flagged conflict (per F-01 option (b)). It cannot live as both an open question *and* a refinement-already-made-in-§7.2 simultaneously.

- **[F-11] §14 — "Approval gate: Slava sign-off" is correct, but the document control footer should also list the master_plan version it was reviewed against (currently v0.5).** Drift detection across plan revisions becomes much easier if every team plan footer pins the master_plan version it was authored against. **What to fix:** add a row "Master_plan version reviewed against | 0.5" to §14.

- **[F-12] Terminology — "investor brief" vs "buyer brief".** The doc uses "buyer brief" throughout, which matches master_plan §15 stage 1 and §19 glossary. However §2 says outputs are "the per-property core of a buyer-facing investor brief." Master_plan §19 distinguishes "Buyer brief" (HNW investor profile) from "Investor brief / property brief" (the 10–25 page deliverable). The §2 phrasing is correct — both terms exist — but a reader unfamiliar with the glossary may conflate them. **What to fix:** in §2, add a parenthetical "(see master_plan §19 glossary — 'investor brief' = the deliverable, distinct from 'buyer brief' = the HNW profile)."

### Positive notes

- §1 is a model "what this document does NOT do" paragraph. It explicitly defers manifest, channel, Postgres schema, MCP, skill internals, and build sequence to their owning docs. This is exactly the discipline the working method §4 demands.
- §3's in/out-of-scope table is exhaustive and routes every adjacent concern to the correct future team. Strong signal that scope creep is being actively resisted.
- §6's "Status: to-be-defined-in-doc-14" annotation on every skill is clean deferral. Skills are handled at exactly the right abstraction level — name + one-liner, no internals.
- §7.1 commits to *logical* tables and per-run *cardinalities* without specifying schemas; the explicit "deferred to plan doc 12" note is correct.
- §7.4's manifest section enumerates what *this team* always populates without redefining the §7 schema. This is the right pattern for docs 02–08 to copy.
- §8.2's "structural gaps and infrastructure triggers" table is the working method §4.2 (TDD for agentic systems) operationalized perfectly — gaps don't trigger speculative builds, they trigger `Status: Blocked` events that Slava decides on.
- §9.1 step 8 names the Philosophy 3 invariant explicitly ("the paired Postgres row(s)... in the same step. This pairing is the master_plan §10 invariant — never write one without the other"). Excellent.
- §10's "partial Done over Failed when defensible output exists" policy aligns with master_plan §3's "Failure modes — avoid all but rank in output."
- §11's split between build-prerequisite docs and the explicit non-dependency on docs 18/19/20 is well-reasoned (subject to F-09).
- §13's open-question table consistently names the deferral target doc and an owner — matches master_plan §18's pattern.
- The doc never strays into doc 09 (orchestration pattern), doc 11 (MCP server specs), doc 12 (Postgres DDL), doc 13 (per-portal scraping policy), doc 14 (skill prompts), or doc 15 (manifest validation grammar). All five lines are respected.

## Checklist results

- **A. Constitution (master_plan §3): PASS.**
  - Geographic scope GR/CY/PT/ES respected; no other countries treated as in-scope (§8.1 country list is exactly the four).
  - Per-terminal Claude Code session architecture respected (§5 explicitly cites master_plan §5.2 Principle 1).
  - Manifests upward + channels bidirectional (§4.1, §7.4, §7.5) — pointed-to, not redefined.
  - Storage decisions follow §9.4 decision tree cleanly: Postgres for structured, vault for narrative, `shared/artifacts/` for raw, `shared/inbox/` for manifests, channels for replies. Every output destination falls cleanly out of the tree. No surprise destinations.
  - Philosophy 3 honored *for the property entity* (§7.2 first row, §9.1 step 8). Soft drift on neighborhoods (see F-01).
  - Source provenance: §6 ("Every skill emits provenance") and §7.1 ("every row carries source provenance") — non-negotiable, honored.
  - Two-tier output: §7.4 (manifest = structured record) + §7.5 (channel reply = brief conversational summary) realizes the summary-first / drill-down design.

- **B. Working method (master_plan §4): PASS.**
  - Agents-first: §5 specifies sub-agent roles; no infra committed.
  - Build-only-what's-demanded: §8.2 framing of gaps as triggers, §10 failures escalating via `Status: Blocked` rather than building speculative scrapers, §6 leaving skill internals to doc 14 — all correct. Minor wording softening recommended (F-08).
  - Strict isolation: §3, §9.2 ("does not Open new TASKs to other teams"), §11 — no cross-team direct calls described.
  - Manual activation: implicit throughout (Orchestrator picks up Pending tasks; no scheduler).
  - Local-first: not contradicted; no cloud assumed.

- **C. Out-of-scope discipline (master_plan §17): PASS.**
  - No countries beyond GR/CY/PT/ES.
  - Team 9 explicitly deferred (§3 row "Buyer matching / buyer profiling — Team 9, deferred to year 1.5+").
  - No mobile / auth / billing / public APIs mentioned.
  - Paid sources explicitly out of scope per §8.3.
  - Cron / autonomous activation not introduced.
  - Selling-the-platform not assumed.

- **D. Required structure (14 sections): PASS.**
  - All 14 sections present (1 What-this-is, 2 Mission, 3 In/Out of scope, 4 Inputs, 5 Sub-agents, 6 Skills, 7 Outputs, 8 Data sources, 9 Workflow, 10 Failure modes, 11 Dependencies, 12 Conflicts with master_plan, 13 Open questions, 14 Document control).
  - "Conflicts with master_plan" section exists (§12), though see F-01 about its content.
  - Open questions are bulleted with proposed deferral and owner (§13).
  - Document control footer has all fields (ID, Version, Author, Status, Reviewers, Approval gate, Last updated, References). Missing master_plan-version pin (F-11).
  - Status correctly set to "Draft — awaiting Slava review."

- **E. Drift detection: PASS with one item.**
  - Silent contradiction with master_plan §10.2: §7.2's neighborhood-append carve-out is presented as a refinement, not a conflict (F-01).
  - Terminology: "buyer brief" / "investor brief" both used correctly per §19 glossary, but a reader-aid parenthetical would help (F-12).
  - Doc references are correct: 09, 11, 12, 13, 14, 15, 16, 17 all point to the right phases per master_plan §13.

- **F. Scope-of-this-doc discipline: PASS with minor softening.**
  - Doc does not specify Postgres column types, scraper internals, MCP server APIs, skill prompts, or manifest validation grammar.
  - One soft over-reach in §7.1 (logical column hints — F-05).
  - One soft over-reach in §10 (named "proxy MCP server / scraper service" — F-08).
  - Both are minor and easily fixed by language softening.

## Recommended next actions

1. Resolve F-01 (the only Major). Pick option (a): keep §7.2 read-only on `vault/30-neighborhoods/`, surface the append-only proposal as Open Question #1 only — this is the simpler, lower-risk path. Or option (b): explicitly flag the conflict in §12 and seek Slava's ratification before the team is built. Either is fine; both-at-once is not.
2. Apply minor language fixes F-02 through F-12 in a v0.2 revision. None of them require structural changes; most are one-line edits.
3. Once F-01 and F-11 are addressed, this draft becomes the **template** for plan docs 02–08. Recommend the plan-author preserves the exact section ordering, the deferral pattern in §1, the dependency split in §11, and the deferral targets in §13 as the canonical Phase B team-plan shape.
4. Worth revisiting after doc 09 lands — the §5 sub-agent split is sensible but explicitly non-load-bearing for v1. If doc 09's pattern is leaner, this section should be re-pruned to match.

---

**Document control**

| Field | Value |
|---|---|
| Review ID | review-01-property-analyzer |
| Reviewer | plan-reviewer |
| Reviewed against master_plan version | 0.5 |
| Reviewed document version | 01-property-analyzer v0.1 |
| Date | 2026-05-06 |
| Verdict | APPROVE WITH MINOR FIXES |
| Findings | Critical: 0 / Major: 1 / Minor: 11 |
