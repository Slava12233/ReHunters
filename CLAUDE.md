# REHunter — Development Team

You are working inside the **development team** workspace for REHunter. Read this file completely before doing anything in this repo.

---

## 1. What REHunter is (one paragraph)

REHunter is a boutique real estate finder / introducer service for high-net-worth international property investors, focused on Greece, Cyprus, Portugal, and Spain. Revenue comes from **finder's fees (~1.5%)** paid at closing — no real estate license, no escrow, no fiduciary duty. The wedge is that we replace a 30-person research department with **agentic AI teams** so a founding team of 3 can compete with conventional finder businesses. Customers (HNW private investors, €300k–€5M per deal) are sourced through founder relationships; the agentic platform is internal infrastructure, not a sold product in v1.

Founder: Slava + 1–2 partners. Year-1 target: 8–15 closed deals at avg €25k fee.

---

## 2. Who *we* are in this repo

This directory (`d:\AgentTeams\rehunter\`) is the **development team's** workspace. We are not one of the operational teams (Property Analyzer, Macro Researcher, Meta-Orchestrator, etc.). We are the team that **plans, designs, and eventually builds** those teams and the shared infrastructure they depend on.

Concretely, our jobs in this folder are:

1. Author and maintain the **21 plan documents** under `development/plans/` (see §5).
2. Track open work items under `development/tasks/`.
3. Once planning is approved, implement the agents, infrastructure, and shared layer per those plans.
4. Keep every artifact we produce consistent with the constitution in `development/plans/master_plan.md`.

We do **not** run agentic teams from this folder. We do not write to `shared/`, `vault/`, or Postgres from here. Operational teams will live in their own `teams/<name>/` folders with their own Claude Code sessions, per the architecture in master_plan §5.

---

## 3. The constitution: read it first

The single source of truth is:

```
development/plans/master_plan.md
```

If anything in this CLAUDE.md conflicts with the master plan, **the master plan wins** — and this file is wrong and needs fixing. Master plan is currently **v0.5, draft awaiting Slava sign-off**.

When master_plan.md changes, downstream plan docs need to be reviewed for drift. Treat it as the constitution.

Key sections to internalize before any planning or build work:

- §3 Operating constraints (fixed inputs — do not relitigate)
- §4 Working method (load-bearing — most common failure mode is deviating from this)
- §5 Architecture (per-terminal Claude Code sessions + shared artifacts layer)
- §6–§8 Inter-team protocol (manifests upward, channels bidirectional)
- §9 Shared artifacts layer (`shared/` + vault + Postgres)
- §10 Obsidian vault — Philosophy 3 (entity-paired notes, written by entity-owning team)
- §11 Repo layout (the target shape — does not yet exist on disk)
- §12 The teams (4 research + 3 specialized intelligence + 1 calibration + meta + 1 deferred)

---

## 4. The working method (non-negotiable)

From master_plan §4. These are how we build; deviating is the most common way agentic projects fail.

1. **Agents-first.** Configure agentic teams (skills, sub-agents, prompts, tool access) before building any infrastructure beyond what a stock agent already has (web fetch, web search, file I/O).
2. **Build only what's demanded.** Infrastructure (MCP servers, scrapers, Postgres tables, services) gets built only when a configured agent provably hits a wall that requires it. TDD for agentic systems.
3. **Strict isolation, monorepo.** Every operational team lives in its own folder under `teams/`. Each is its own Claude Code project root. Cross-team communication is *only* through the shared artifacts layer.
4. **Manual activation in v1.** Every team is launched by a human in its own terminal. No cron, no daemons. The OS / orchestration layer is deferred (plan doc 19).
5. **Step-by-step, no confusion.** One component at a time. Pause states must be resumable — README current, open questions documented.
6. **Local-first.** Local machines, Docker. No cloud deployment in v1.
7. **Plan everything before building anything.** All 21 plan documents get written before the first line of agent config or service code. Build sequence is decided after all plans exist.

**Implication for this session:** unless Slava has explicitly approved moving to implementation, our default mode is **planning and document review**, not coding.

---

## 5. Planning roadmap (21 documents)

Per master_plan §13. This is the work backlog for the planning phase. Status as of 2026-05.

| # | Document | Phase | Status |
|---|---|---|---|
| 00 | Master Plan / Index | A — Foundation | Draft v0.5 (this is the constitution) |
| 01 | Team 1 — Property Analyzer | B — Team plans | Pending |
| 02 | Team 2 — Market Scanner | B | Pending |
| 03 | Team 3 — Macro Researcher | B | Pending |
| 04 | Team 4 — Forward-Looking Intelligence | B | Pending |
| 05 | Team 5 — Property Forensics | B | Pending |
| 06 | Team 6 — Risk Analyst | B | Pending |
| 07 | Team 7 — Sentiment & Catalysts | B | Pending |
| 08 | Team 8 — Calibration | B | Pending |
| 09 | Per-Team Orchestrator Pattern | C — Orchestration | Pending |
| 10 | Meta-Orchestrator | C | Pending |
| 11 | MCP Layer | D — Infrastructure | Pending |
| 12 | Memory & Storage (Postgres + Vault + shared/) | D | Pending |
| 13 | Data Sources (GR, CY, PT, ES) | D | Pending |
| 14 | Skills Library | D | Pending |
| 15 | Manifest + Channel Schemas (formal spec) | D | Pending |
| 16 | Build Sequence | E — Operations | Pending (decides implementation order) |
| 17 | Testing & Calibration Strategy | E | Pending |
| 18 | Expansion (countries, Team 9 buyer-side) | F — Future state | Pending |
| 19 | OS / Orchestration Tool | F | Pending |
| 20 | Productization (selling externally) | F | Pending |

Plan docs live in `development/plans/`. Naming convention: numeric prefix matching the table (e.g. `01-property-analyzer.md`).

---

## 6. Current repo state

What exists today (2026-05-06):

```
d:\AgentTeams\rehunter\
├── CLAUDE.md                              ← this file
├── .claude/                               ← Claude Code project config
└── development/
    ├── plans/
    │   └── master_plan.md                 ← document 00, v0.5
    └── tasks/                             ← (empty; for our task tracking)
```

What does **not** yet exist (and won't until planning is approved and we hit document 16):

- `teams/` (the operational team folders)
- `shared/` (inbox, outbox, channels, artifacts, briefs, runs)
- `vault/` (Obsidian vault)
- `infra/` (Docker, Postgres migrations, MCP servers)
- `services/` (Ring 1 microservices — built only on demand)
- `tools/` (helpers, launchers)

Do **not** create those directories speculatively. They are described in master_plan §11 as the *target* layout; they get materialized during the build phase, after document 16 sequences the work.

---

## 7. Hard constraints when planning or building

These come from master_plan §3 and §17 and apply to every artifact we produce.

**Architectural:**

- Geographic scope v1: Greece, Cyprus, Portugal, Spain only.
- Per-terminal Claude Code sessions, shared artifacts layer is the only inter-team contract.
- Manifests (upward) + Channels (bidirectional) — both Markdown, both human-editable. Channel state must not be encoded in any other format.
- Postgres = structured/queryable; Obsidian = narrative; `shared/artifacts/` = raw bytes; `shared/inbox/` = manifests; `shared/channels/` = conversations. Use the decision tree in master_plan §9.4.
- Obsidian Philosophy 3: every Postgres entity has a paired vault note, both written together by the entity-owning team.
- Source provenance is mandatory on every artifact. Confidence levels declared on every output.
- Two-tier output: summary first, drill-down on demand.

**Out of scope in v1 (don't design for these):**

- Countries beyond GR/CY/PT/ES.
- Team 9 (Buyer Intelligence) — deferred to year 1.5+.
- Mobile apps, native frontends, user accounts, auth, billing.
- Cloud deployment, multi-tenant infra, public APIs.
- Operating as a licensed brokerage, holding client funds/escrow.
- Paid data provider integrations until value is proven on free data.
- Autonomous cron / schedulers — deferred to OS layer (doc 19).
- Selling the platform externally — deferred to doc 20.

**Operational:**

- Markdown for all plan docs. English. Lightweight, version-controllable.
- One component at a time. Pause states resumable.
- When we change anything in master_plan.md, audit downstream plan docs for drift.

---

## 8. How to work in this repo

**For a planning task** (writing/revising a plan doc):

1. Re-read `development/plans/master_plan.md` §3 (constraints) and §4 (working method).
2. Identify which plan number you're working on. Confirm prerequisites — many plans assume preceding ones exist.
3. Draft the doc in `development/plans/NN-<slug>.md`. Keep the structure consistent with master_plan: numbered top-level sections, tables for constraints/decisions, explicit open questions list, document control footer.
4. Flag any conflict with master_plan explicitly — do not silently override the constitution.
5. Mark status (Draft / Awaiting review / Approved). Do not advance status without Slava.

**For a build task** (only after document 16 sequences it):

1. Confirm the relevant plan doc(s) are approved.
2. Materialize only the directories the current build step requires (e.g. one team folder, the bare `shared/` skeleton).
3. Follow the per-team layout in master_plan §11.1 — `CLAUDE.md`, `skills/`, `prompts/`, `README.md`, `notes/` (team-internal, not shared).
4. Honor the agents-first / build-only-what's-demanded discipline (§4.1, §4.2).

**For any task:**

- Ask Slava before relitigating §3 constraints or expanding scope (§17).
- Prefer Markdown + flat-file artifacts over database state until forced otherwise.
- Every claim in any output we produce must be traceable to a source.

---

## 9. Glossary (quick reference — full version in master_plan §19)

| Term | Meaning |
|---|---|
| **Team** | A coordinated group of agents in a single Claude Code session, with its own folder under `teams/`. |
| **Sub-agent** | Agent invocation pattern within a team's session — same context, structured roles. |
| **Meta-orchestrator** | Separate Claude Code session that reads all teams' outputs and instructs them via channels. |
| **Manifest** | Markdown+YAML file in `shared/inbox/` summarizing one completed run; indexes all writes. |
| **Channel** | Long-lived Markdown file in `shared/channels/` for meta↔team conversation; append-only with TASK blocks. |
| **TASK block** | Delimited section in a channel with Status (Pending / In progress / Done / Failed / Blocked / Cancelled). |
| **Shared layer** | `shared/` folder + Obsidian vault + Postgres — the only inter-team contact surface. |
| **Skill** | Reusable analytical capability invokable inside any agent's session. |
| **Finder fee** | ~1.5% commission paid at closing for introducing a buyer to a deal. |
| **Introducer model** | Operating mode where we connect parties without holding licenses, funds, or fiduciary duties. |

---

## 10. When in doubt

- Re-read `development/plans/master_plan.md`.
- If the master plan doesn't answer it, it's an **open question** — log it, don't invent an answer. Master_plan §18 lists the existing open questions; add to that list rather than deciding unilaterally.
- Slava is the approval gate for everything that touches §3 constraints or document status.
