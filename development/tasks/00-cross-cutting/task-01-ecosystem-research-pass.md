# Task 00.01 — Ecosystem research pass: APIs / MCPs / skills / city-plan data sources

**Agent:** Multiple (`data-source-researcher` × 4 + `general-purpose` × 2)
**Status:** Done — deliverables persisted on 2026-05-07
**Depends on:** none
**Blocks:** plan doc 13 (Data Sources) authoring; plan doc 14 (Skills Library) authoring; task `03-macro-researcher/task-01` cross-reference; future tasks under `04-forward-looking-intelligence/` once that team's directory is created.

---

## Context

In response to Slava's instruction (2026-05-07) — *"do full research about what APIs, MCPs, and skills we can create or connect to or find all over the ecosystem of AI and real estate; cover plans, city plans, city books, city architecture, future plans about places that will be built"* — six parallel research agents were dispatched.

The user explicitly emphasized **future-build / pipeline / city-plan** sources because they are a primary value-driver for HNW real-estate decision-making. The user also asked for USA reference material; per master_plan §3 USA is out of v1 scope and was therefore handled as a reference appendix only (in 13d), with the four REHunter-priority countries (GR/CY/PT/ES) given the substantive treatment.

This task is **cross-cutting** — it sits above per-team task folders because the research feeds plan doc 13 (Data Sources) and plan doc 14 (Skills Library), both of which inform multiple teams (1, 2, 3, 4, 5, 6, 7).

---

## Deliverables (all under `development/plans/research/`)

| File | Lines | Coverage |
|---|---|---|
| `00-research-index.md` | ~300 | Master index + headline findings + Top-15 agents-first wins + build queue + cross-team data needs map + open questions for Slava |
| `13a-greece-urban-planning-sources.md` | 264 | Greece — 14 categories, ~68 sources |
| `13b-cyprus-portugal-urban-planning-sources.md` | 445 | Cyprus (10 categories, 47 sources) + Portugal (12 categories, 51 sources) |
| `13c-spain-urban-planning-sources.md` | 363 | Spain — national + 9 autonomous communities + 13 future-infrastructure projects + STR matrix |
| `13d-usa-reference-and-eu-crosscutting.md` | 305 | USA reference appendix + 12 pan-EU layers (INSPIRE, Copernicus Urban Atlas, Eurostat, Kohesio, TENtec, EIB, Wikidata, OSM) |
| `13e-city-books-architecture-narrative-sources.md` | 811 | Narrative / qualitative — city monographs (4 per priority city), Internet Archive, Europeana, RCAAP, Dialnet, COAM/COAC, developer IR pages, FT/Mansion Global, photo archives |
| `14-ai-ecosystem-mcps-skills-apis.md` | 575 | Anthropic + community MCPs, real-estate APIs, geospatial, macro feeds, sentiment, document AI, Day-1 wire-up, Top-10 agents-first wins |

**Total:** ~3,063 lines of structured research.

---

## Key findings to carry into plan docs 13, 14, 16

1. **Country open-data quality ranking:** Spain > Portugal > Greece > Cyprus. Drives plan doc 16 build sequence (start with Spain — agents hit fewest walls).
2. **Single-call planning lookup is real for ES + PT** via OGC WFS (Catastro WFS, SNIT SRUP WFS) — validates master_plan §4.1 agents-first immediately.
3. **STR regulation is the dominant yield killer** in three of four countries — daily polling of Diavgeia + BOE-family + Diário da República by a stock agent is achievable Day 1.
4. **EU pan-EU layer (INSPIRE, Copernicus Urban Atlas, Eurostat, Kohesio, EEA, Wikidata SPARQL) answers ~70% of macro/comparative questions** before any per-country source is needed. Day-1 wire-up.
5. **No free unified European real-estate listings API exists** — Idealista is partner-only, Spitogatos / Bazaraki / Imovirtual / Fotocasa have no public API. Scraping path is unavoidable; defer to plan doc 11 build queue.
6. **Future-build pipeline is well covered:** Kohesio (EU money), national RRFs, project-level government sources, tourism PIN registries, government gazettes, Wikidata SPARQL — Team 4 (Forward-Looking Intelligence) has more raw material than initially feared.

---

## Open questions for Slava

See `00-research-index.md` §8 — seven concrete decisions that gate plan doc 13 / 14 / 16 finalisation.

---

## Document control

| Field | Value |
|---|---|
| Task ID | 00.01 (cross-cutting; references plan docs 13, 14, 16) |
| Status | Done |
| Started | 2026-05-07 |
| Completed | 2026-05-07 |
| Method | 6 parallel sub-agents dispatched concurrently; outputs consolidated by parent agent |
| Caveat | 3 of 6 sub-agents (13a, 13b, 13c) returned content inline rather than writing files due to misread global instruction; parent agent persisted their content verbatim and moved 13b from wrong directory to canonical location. All deliverables now live under `development/plans/research/`. |
| Next action | Author plan doc 13 (Data Sources) and plan doc 14 (Skills Library) using these research files as primary inputs |
