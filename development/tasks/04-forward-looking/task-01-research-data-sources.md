# Task 01 — Research free data sources for Forward-Looking Intelligence (GR/CY/PT/ES)

**Agent:** `data-source-researcher`
**Status:** Pending
**Depends on:** none
**Blocks:** task-02

---

## Context

Team 4 (Forward-Looking Intelligence) tracks **regulatory horizons** and **planned infrastructure** across GR/CY/PT/ES. Inputs are announcements: gazette entries, planning permits, transport authority roadmaps, EU directives, golden-visa policy changes. Outputs are *forward-dated, evidence-grounded forecasts* in `vault/40-forecasts/` and `vault/50-regulations/` notes.

This is a **different consumption pattern** than docs 01/02/03:
- Doc 01: deep single-listing pulls + comparables
- Doc 02: fast list-page scanning at scale
- Doc 03: authoritative macro indicators with citation-grade provenance, periodic releases
- **Doc 04: announcement-driven event tracking** — gazettes publish irregularly, regulatory consultations have public comment periods, infrastructure projects move through procurement → gazetted award → construction → opening

Hard scope: GR/CY/PT/ES only.
Hard constraint: free / public sources only as primary.

**Required reading:**
- `development/plans/master_plan.md` §3 + §17
- `development/FounderDesicions/Desicion-task-5.md` (binding)
- `development/FounderDesicions/Desicion-task-9.md` (binding)
- `development/FounderDesicions/Desicion-task-13.md` (binding)
- `development/research/data-sources-property-analyzer.md`, `data-sources-market-scanner.md`, `data-sources-macro-researcher.md` for overlap awareness — particularly doc 03's regulatory section
- `development/plans/03-macro-researcher.md` v0.2 §8 for source-cataloguing pattern

---

## What to deliver

`development/research/data-sources-forward-looking.md`

Per-source dimensions REQUIRED beyond the standard fields, calibrated for forward-looking work:

- **Announcement cadence** — irregular / weekly / quarterly / annual (often irregular for gazettes)
- **Notice latency** — how soon after a regulatory decision is the announcement public? (Same-day for most gazettes; longer for ministerial implementation decrees)
- **Lead time** — how far in advance are events typically announced before they take effect? (E.g. Spain golden visa termination announced months before it took effect)
- **Format** — gazette PDF / structured XML feed / RSS / press release HTML / webhook (rare)
- **Searchability** — full-text search? metadata only? historical archive available?
- **Multi-language** — most regulatory sources are in the local language only

Per country (minimum):

1. **National government gazettes** — Diário da República (PT), BOE (ES), ΦΕΚ / Government Gazette (GR), Επίσημη Εφημερίδα της Κυπριακής Δημοκρατίας (CY)
2. **Planning ministries / urban-development portals** — IGT (PT), Ministerio Vivienda (ES), YPEN (GR), Ministry of Interior Cyprus Town Planning
3. **Tax / fiscal-regime portals** — Autoridade Tributária (PT), Agencia Tributaria (ES), AADE (GR), Tax Department CY — for golden-visa rule changes, tax-regime announcements, NHR/IFICI eligibility
4. **Transport authorities** — Infraestruturas de Portugal, ADIF (ES rail), Greek Metro / Athens Public Transport, Cyprus Department of Public Works — for metro extensions, motorway openings, airport expansions, port developments
5. **Tourism authorities** — for cruise port plans, airport route announcements, mega-event hosting (Olympics, expos)
6. **Foreign-buyer / golden-visa portals** — SEF/AIMA (PT), Investment Promotion Agency CY, Enterprise Greece, Spain Investment Visa
7. **Short-term-rental regulation portals** — Registo Nacional de Alojamento Local (PT), Junta de Andalucía VFT, Greek STR Registry, CY tourism rental rules

Cross-country / EU:

8. **EUR-Lex** — EU Official Journal, full-text searchable, all directives / regulations affecting member states
9. **European Commission DG REGIO** — Cohesion Fund / Recovery & Resilience Facility allocations affecting infrastructure (Greece RRF, Portugal RRF, Spain RRF, Cyprus RRF)
10. **EIB project disclosure** — financed infrastructure projects across EU member states

For each source: URL, coverage, language, access mode, announcement cadence, notice latency, lead time, format, searchability, multi-language, confidence.

End with:
- Top 3 highest-confidence sources per country
- Top 3 cross-country sources
- Gaps (e.g. consolidated permit databases for Spain ayuntamientos; NLP-friendly machine-readable feeds for any GR gazette content)
- Overlap-vs-divergence with docs 01/02/03 inventories
- Research date

---

## Acceptance criteria

- [ ] File exists at `development/research/data-sources-forward-looking.md`.
- [ ] All four countries have their own section.
- [ ] Each country covers gazettes + planning + tax + transport + STR regulation.
- [ ] Cross-country / EU section present.
- [ ] Every source row has the required fields including announcement cadence, notice latency, lead time, format, searchability.
- [ ] Paid sources isolated under "Paid (deferred — out of scope v1)" if mentioned.
- [ ] Top-3 + cross-country + gaps + overlap-vs-prior-docs sections present.
- [ ] Research date stated.
- [ ] No source invented — uncertain entries flagged Confidence: Low.
- [ ] Decisions files' constraints respected.

---

## Anti-patterns

- Recommending paid regulatory-monitoring services as primary.
- Treating EU sources as substitutes for national gazettes — they don't carry national implementation details.
- Listing the same sources as doc 03's regulatory section without analyzing the *announcement* dimension (cadence, lead time, searchability).
- Claiming "comprehensive inventory."

---

## Files this task creates

- `development/research/data-sources-forward-looking.md`

## Files this task modifies

- None.
