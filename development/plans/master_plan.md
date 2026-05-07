# REHunter — Master Plan & Index

**Version:** 0.5 (channel contract for downward flow added; bidirectional protocol now complete)
**Status:** Foundation document — every other plan references this one
**Owner:** Slava (founder) + 1–2 partners
**Last updated:** 2026-05

---

## 1. What this document is

This is the **index and overview** for the entire REHunter system. It exists to:

1. Define the business and the system in one place at a level that fits in your head
2. List every separate planning document and what it covers
3. Lock in the working method, the architecture, and the inter-team contracts
4. Serve as the reference every other document points back to

If anything in this document changes, downstream documents need to be reviewed for consistency. Treat this as the constitution.

---

## 2. The business

### 2.1 What we are

**REHunter** is a boutique real estate "finder" / introducer service for high-net-worth international property investors.

We scout investment opportunities globally — currently focused on Greece, Cyprus, Portugal, and Spain — for wealthy investors of any nationality. We get paid finder's fees on closed deals.

### 2.2 The wedge

Conventional finder businesses scale by hiring more humans. REHunter scales by deploying agentic AI teams that do the work of a 30-person research department with a founding team of 3.

The agentic intelligence engine is the unfair advantage:

- We scan thousands of listings across four countries in five languages
- We analyze each promising property at depth that human teams reserve for top candidates
- We track macro trends, regulatory changes, and forward-looking signals that human teams sample episodically
- We produce investor-ready briefs with full reasoning, citations, and confidence levels

A single human finder competing against us is researching one country in one language at human speed. We are researching all four countries in all relevant languages.

### 2.3 The customer

**Initial target customers:** globally wealthy private investors of any nationality looking to invest in Mediterranean real estate.

Typical profile:

- Net worth $2M–$50M
- Already owns property in their home country, looking to diversify abroad
- Motivations vary: golden visa / residency, vacation home with rental yield, capital appreciation, currency diversification, lifestyle migration
- Time-poor, sophisticated, expects high-quality analysis, suspicious of conventional brokers
- Budget per investment: typically €300k–€5M

Customers are sourced through the founding team's existing networks and personal relationships. Customer acquisition is not an agentic problem in v1 — it's relationship-driven business development done by humans.

### 2.4 The revenue model

**Finder / introducer fee structure** rather than licensed brokerage. This is a deliberate choice:

- Finder fees are typically 1–2% of transaction value (vs 2–3% for licensed brokerage)
- Finder model has far lower regulatory burden — no real estate license required in most jurisdictions, no escrow handling, no fiduciary duty
- We introduce the deal and the buyer; the actual transaction closes through licensed local agents, lawyers, and notaries
- We collect our fee from the buyer-side at closing, paid through escrow

Per-deal economics:

| Deal size | Finder fee (1.5%) | Notes |
|---|---|---|
| €500,000 | €7,500 | Entry-level apartment |
| €1,500,000 | €22,500 | Mid-tier villa or commercial |
| €3,000,000 | €45,000 | High-end villa or boutique commercial |
| €7,000,000 | €105,000 | Luxury / trophy property |

Founding-team revenue target year 1: 8–15 closed deals at average €25k fee = €200k–€375k gross.

### 2.5 What we are NOT

- We are not a SaaS product (the platform is internal infrastructure, not a sold product in v1)
- We are not a listings portal
- We are not a licensed real estate brokerage
- We are not a marketplace
- We are not a fund or REIT — we don't invest our own capital
- We are not (yet) selling our agentic platform to other brokerages — that is a future option

### 2.6 The longer-term option

After 12–24 months of operating our own finder business and accumulating proven deal flow, calibration data, and proprietary intelligence, the agentic platform itself becomes a sellable asset. Possible future paths:

- License the platform to other finder businesses or boutique brokerages
- Sell as a SaaS product to family offices and small RE funds
- Acquire / partner with conventional brokerages and bring our intelligence as the differentiator
- Spin out the platform as a separate company

These paths are explicitly deferred. We do not optimize for them in v1.

---

## 3. Operating constraints

These are fixed inputs that shape every downstream decision. Set by Slava. Should not be relitigated without explicit decision.

| Constraint | Value | Implication |
|---|---|---|
| **Geographic scope (v1)** | Greece, Cyprus, Portugal, Spain | Mediterranean focus; multilingual data sources |
| **Customer profile** | High-net-worth private investors, any nationality | Quality bar high; per-deal value high; volume modest |
| **Founding team** | Slava + 1–2 trusted partners | Small team, shared user, fast iteration |
| **Revenue model** | Finder / introducer fees (~1.5% per closed deal) | Pay only on close; commission funded from buyer side |
| **Licensing strategy** | Finder / introducer (no RE license held) | Avoid jurisdictions that require licensing for any introduction |
| **Activation model** | **Manual** — every team is launched by a human in its own terminal | No autonomous cron in v1; the OS layer comes later |
| **Architecture** | **Per-terminal Claude Code sessions + shared artifacts layer** | Teams communicate only through the shared layer |
| **Repo structure** | **Monorepo with per-folder Claude Code sessions** | One `git clone`, isolation via working directory |
| **Inter-team protocol** | **Manifests (upward) + Channels (downward + lateral)** | See sections 6 and 7 |
| **Refresh cadence** | Daily (when activated) | When the OS layer exists, this becomes automated |
| **Spatial resolution** | Hierarchical: country → region → city → neighborhood → street | Wiki and DB schemas must support multi-level geo |
| **Forecasting style** | Both narrative + quantitative | Postgres for numbers, Obsidian for narrative |
| **Output transparency** | Summary first, drill-down on demand | Two-tier output design throughout |
| **Failure modes** | Avoid all — but rank in output | Every output declares confidence and caveats |
| **Consumption modes** | Daily digest, on-demand reports, real-time alerts, interactive | Multiple frontends; backend supports all |
| **Calibration** | Build as Team 8 (peer team) | First-class observability from day 1 |
| **Granularity** | Start small, restructure as we learn | Permission to refactor team structure later |
| **Users (year 1)** | The founding team itself | Real users from day 1; quality bar is real |
| **Buyer-matching** | Deferred (built as later team) | Year 1 = find deals; year 1.5 = match buyers |
| **Source provenance** | Mandatory on every artifact | Every claim links back to its source URL or row |
| **Obsidian writer policy** | Philosophy 3 — entity-paired notes, written by entity-owning team | See section 9 |
| **Development environment** | Local-first (Docker on dev machines) | No cloud deployment in v1 |
| **Plan documents** | Markdown, English | Lightweight, version-controllable |

---

## 4. The working method (load-bearing — read carefully)

This is how we build. Deviating from this is the most common way large agentic projects fail.

### 4.1 Agents-first

We build the **agentic teams first**. Each team is configured (skills, sub-agent definitions, prompts, tool access) before we build any infrastructure beyond what an agent already has access to (web fetch, web search, file read/write).

We do not pre-build microservices, MCP servers, scrapers, or databases. Those exist only because an agent demonstrably needs them.

### 4.2 Build only what's demanded

The trigger to build any infrastructure piece is:

1. An agent or team is configured and given a real task
2. It hits a wall — wrong data format, missing source, slow lookup, hallucination from no memory, repeats work, etc.
3. The wall is diagnosed: *this agent needs X, which doesn't exist*
4. We stop the agent
5. **Slava** (or a teammate) builds X — a Python service, a Postgres table, an MCP server, a skill refinement
6. Resume the agent with X available
7. Repeat

This is test-driven development applied to agentic systems. Build only what proves itself necessary.

### 4.3 Strict isolation, monorepo structure

Every team lives in its own folder under `teams/`. Each folder is its own Claude Code project root — when you launch a session, you `cd` into that folder and start Claude Code there. The agent sees only what's reachable from that folder.

Cross-team communication happens *only* through the shared artifacts layer (sections 7 and 8). No team reads or writes another team's folder directly.

### 4.4 Manual activation

Every team is launched **manually by a human** — Slava or a partner opens a terminal, navigates to the team's folder, starts a Claude Code session, and gives it work. No autonomous schedulers, no daemons, no background processes in v1.

When the OS / orchestration tool (document 19) is built later, it will automate the launching — but the underlying architecture stays the same. The OS is just a coordinator on top.

### 4.5 Step-by-step, no confusion

We work on one component at a time. Each plan document is reviewed before the next is written. Each implementation is reviewed before moving to the next.

When work pauses on a component to work on another, the paused component must be in a state that can be resumed without loss of context. README must be current. Open questions must be documented.

### 4.6 Local-first

All development happens on local machines. Services run in Docker. No cloud deployment in v1.

### 4.7 Plan everything before building anything

We will write **all 21 planning documents** before writing the first line of agent configuration or service code. Once all plans exist, we choose the build sequence with full information.

---

## 5. The architecture

### 5.1 Mental model

REHunter is **not** a single integrated runtime. It is a set of **independently activated Claude Code sessions** that communicate through a shared artifacts layer.

```
Local development machine — manual activation, multiple terminals
═══════════════════════════════════════════════════════════════════════

  Terminal 1                Terminal 2               Terminal N
  ┌───────────────┐         ┌───────────────┐        ┌───────────────┐
  │ Claude Code   │         │ Claude Code   │        │ Claude Code   │
  │  session      │         │  session      │        │  session      │
  │               │         │               │        │               │
  │ Working dir:  │         │ Working dir:  │        │ Working dir:  │
  │ teams/        │   ...   │ teams/        │   ...  │ teams/        │
  │ property-     │         │ macro-        │        │ meta-         │
  │ analyzer/     │         │ researcher/   │        │ orchestrator/ │
  │               │         │               │        │               │
  │ Reads its     │         │ Reads its     │        │ Reads handoff │
  │ channel for   │         │ channel for   │        │ files + all   │
  │ pending tasks │         │ pending tasks │        │ shared stores │
  │               │         │               │        │ + writes to   │
  │ Writes to     │         │ Writes to     │        │ team channels │
  │ Postgres,     │         │ Postgres,     │        │               │
  │ vault, files; │         │ vault, files; │        │               │
  │ then a        │         │ then a        │        │               │
  │ manifest +    │         │ manifest +    │        │               │
  │ channel reply │         │ channel reply │        │               │
  └───────┬───────┘         └───────┬───────┘        └───────┬───────┘
          │                         │                        │
          │   reads / writes        │  reads / writes        │  reads
          ▼                         ▼                        ▼
  ╔══════════════════════════════════════════════════════════════════╗
  ║            SHARED ARTIFACTS LAYER (the contract)                 ║
  ║                                                                  ║
  ║   shared/ folder    + Obsidian vault    + Postgres database      ║
  ║                                                                  ║
  ║   Sections 6, 7, 8 define exactly what goes where.               ║
  ╚══════════════════════════════════════════════════════════════════╝
```

### 5.2 Three principles

**Principle 1 — Each team is one Claude Code session.** When we say "Team 1 is running," we mean a human has opened a terminal, run `cd teams/property-analyzer/`, started Claude Code, and is interacting with that session. Sub-agents within a team are agent instances *within the same Claude Code session* — they share that session's context window. They are not separate processes.

**Principle 2 — Teams never call each other.** Team A does not invoke Team B. Team A writes its outputs to the shared layer. Then a human (or, later, the OS) starts Team B, which reads from the shared layer. Teams are temporally and physically decoupled.

**Principle 3 — The shared artifacts layer is the only contract.** Every interaction between teams, between a team and the meta-orchestrator, and between any team and the user, flows through one of: the `shared/` folder, the Obsidian vault, the Postgres database. Nothing else.

### 5.3 The "rings" model still applies — re-mapped

The earlier conceptual model (Ring 3 = agents, Ring 2 = MCP, Ring 1 = services) is still useful, but it now describes what each team is *internally composed of*, not the system as a whole.

Inside each Claude Code session, the agent uses MCP tools to talk to Ring 1 services (Postgres, scrapers, document parsers). The MCP layer and Ring 1 services are shared infrastructure — same Postgres, same MCPs, used by all sessions.

```
Inside any single Claude Code session (= one team):

  ┌──────────────────────────────────────────────┐
  │           Claude Code agent + sub-agents     │
  │                                              │
  │   Configured by CLAUDE.md and skills/*.md    │
  └────────────────────┬─────────────────────────┘
                       │ MCP tools
                       ▼
  ┌──────────────────────────────────────────────┐
  │   MCP servers (shared across all sessions)   │
  │   postgres-mcp, vault-mcp, scraper-mcp, ...  │
  └────────────────────┬─────────────────────────┘
                       │
                       ▼
  ┌──────────────────────────────────────────────┐
  │   Ring 1 services (shared infrastructure)    │
  │   Postgres, scrapers, doc parsers, vault FS  │
  │   All running in Docker on local machine.    │
  └──────────────────────────────────────────────┘
```

---

## 6. The inter-team protocol — bidirectional

Every team plan references this section. The protocol has **two flows**, both flowing through the shared artifacts layer.

### 6.1 The two flows

| Flow | Direction | Artifact | Purpose |
|---|---|---|---|
| **Manifest flow** | Team → Meta (upward) | One file per run, in `shared/inbox/` | "Here is what I just did and where I wrote it." |
| **Channel flow** | Meta ↔ Team (bidirectional) | One file per channel, in `shared/channels/` | "Here is what to do next" + "Here's a brief reply when done" |

The two flows are **complementary**, not redundant. Channels carry instructions and short replies. Manifests carry the structured record of completed work. Channel replies *link to* manifests.

### 6.2 The complete cycle (worked example)

A typical task cycle, bottom to top:

1. **Human discusses with meta-team in its terminal.** Decides Property Analyzer should look at a specific listing.
2. **Meta-team appends a new task block to `shared/channels/meta↔property-analyzer.md`** with `Status: Pending`, task ID, and instructions.
3. **Human launches Property Analyzer in its own terminal.**
4. **Property Analyzer reads the channel file**, greps for `Status: Pending`, finds new task(s), processes them in order.
5. **Property Analyzer does its work** — writes structured data to Postgres, narrative notes to vault, raw artifacts to `shared/artifacts/`.
6. **Property Analyzer writes a manifest** to `shared/inbox/{manifest_id}.md` documenting everything it produced.
7. **Property Analyzer updates the channel** — flips the task block from `Status: Pending` to `Status: Done`, adds a short summary, links to the manifest.
8. **Property Analyzer session ends** (human closes the terminal or moves on).
9. **Human returns to the meta-team terminal**, asks meta to read recent activity.
10. **Meta-team reads `shared/inbox/`** for new manifests, reads `shared/channels/` for completed tasks, pulls structured data from Postgres + narrative from vault as needed.
11. **Meta-team synthesizes** — produces investor brief, dashboard update, deal pipeline change, etc.
12. **Meta-team moves consumed manifests** from `shared/inbox/` to `shared/outbox/{YYYY-MM}/`.

Section 7 details the manifest contract. Section 8 details the channel contract.

---

## 7. The manifest contract (upward flow)

When a team finishes a piece of work, it writes a single Markdown + YAML file to `shared/inbox/` summarizing what it did. This file is the **handoff manifest**.

The manifest is an *index* — it does not contain the full outputs. It points to where the outputs live (Postgres rows, vault notes, raw files) so the meta-team can find them.

### 7.1 Manifest structure

```markdown
---
manifest_id: 2026-05-06-property-analyzer-001
team: property-analyzer
run_started: 2026-05-06T09:32:14Z
run_completed: 2026-05-06T09:48:51Z
trigger:
  type: channel-task
  channel: meta↔property-analyzer
  task_id: TASK-005
status: completed   # completed | partial | failed
confidence: high    # high | medium | low
---

# Run summary

One-paragraph plain-language summary of what the team did and what it found.
This is what the meta-team reads first to decide whether to dig deeper.

## Key findings

- Bullet 1 — most important finding
- Bullet 2
- Bullet 3

## Postgres writes

| Table | Operation | Row ID | Notes |
|---|---|---|---|
| properties | INSERT | PT-LIS-20240506-001 | New listing analyzed |
| comps | INSERT (×6) | see comps.batch_id=B-2026-05-06-001 | Six comparable sales found |
| signals | INSERT | SIG-2026-05-06-042 | Mispricing flag, -12% vs comps |

## Obsidian vault writes

| Path | Operation | Notes |
|---|---|---|
| `vault/10-properties/PT-LIS-20240506-001.md` | created | Property analysis note |
| `vault/30-neighborhoods/PT-Lisbon-Estrela.md` | updated | Added context paragraph |

## Raw files

| Path | Purpose |
|---|---|
| `shared/artifacts/2026-05-06/idealista-12345678.html` | Original scraped listing |
| `shared/artifacts/2026-05-06/idealista-12345678-photos/` | All listing photos |
| `shared/artifacts/2026-05-06/floor-plan.pdf` | Floor plan PDF |

## Sources consulted

- https://www.idealista.pt/imovel/12345678 (primary listing)
- 5 comparable listings on idealista.pt and casa.sapo.pt
- Postgres `markets` row PT-LIS for macro context
- Vault note `vault/20-markets/PT-Lisbon.md` for narrative context

## Open issues / flags

- Could not access seller's listing on Casa Sapo (paywall) — recommend manual check
- Floor plan dimensions inconsistent with listing description — flagged for human review

## Suggested next actions

- Forward to Risk Analyst team for legal/title check (unusual cadastral code)
- Forward to Forward-Looking team — Estrela area has pending metro extension worth investigating

## Costs

| Resource | Amount |
|---|---|
| LLM tokens (input) | 142,300 |
| LLM tokens (output) | 38,400 |
| Cost (USD) | ~$2.85 |
| Wall time | 16m 37s |
```

### 7.2 Manifest lifecycle

```
1. Team finishes work, writes manifest to:
     shared/inbox/{manifest_id}.md

2. Meta-team (when launched) lists shared/inbox/, reads each manifest.

3. Meta-team uses the manifest to decide what to do next.
     → It may read linked Postgres rows, vault notes, raw files.
     → It may instruct another team via that team's channel.
     → It may produce a synthesis output for the human user.

4. Once the meta-team has consumed a manifest, it moves the manifest:
     shared/outbox/{YYYY-MM}/{manifest_id}.md

   Outbox is a permanent record. Inbox is empty when the meta-team
   has caught up with all teams' work.
```

### 7.3 Why manifests work

- Teams don't need to know each other's internal data formats — they just write the manifest schema
- Adding a new team requires it to produce manifests in the same shape
- Humans can read manifests directly when debugging
- Audit trail in `shared/outbox/` is permanent and chronological
- Manifests are the unit of cost tracking and calibration

---

## 8. The channel contract (downward + bidirectional flow)

This is the conversational layer between the meta-team and each sub-team — and optionally between the human user and the meta-team.

### 8.1 Channel types

There are **two granularities of channel**, both used:

**Long-lived per-team channels** — one file per (meta-team, sub-team) pair. Lives forever. All routine task instructions and short replies go here. Like a Slack DM.

```
shared/channels/
├── meta↔property-analyzer.md
├── meta↔market-scanner.md
├── meta↔macro-researcher.md
├── meta↔forward-looking.md
├── meta↔property-forensics.md
├── meta↔risk-analyst.md
├── meta↔sentiment-catalysts.md
├── meta↔calibration.md
└── (optional) human↔meta.md
```

**Per-task threads** — short-lived files for a specific complex task that warrants its own focused thread. Lives only as long as the task is open. Like a Slack thread.

```
shared/channels/threads/
└── 2026-05-06-deepdive-PT-LIS-100005.md
```

A per-task thread is created when a single task involves significant back-and-forth or multiple sub-tasks across sessions. Most tasks live in the long-lived channel. Threads are the exception, used at the meta-team's discretion.

### 8.2 Long-lived channel format

A long-lived channel is an append-only Markdown file. Both meta and sub-team write to the *end*. Each task is a delimited block with explicit status markers.

Example file `shared/channels/meta↔property-analyzer.md`:

```markdown
# Channel: meta ↔ property-analyzer

This is the long-lived task channel between the meta-orchestrator and the
Property Analyzer team. Both sides append to the end. Tasks are explicit
blocks with Status markers. Sub-team scans for `Status: Pending`.

---

### TASK 001 — Analyze idealista.pt/imovel/100001
**Status:** Done
**Created:** 2026-05-01 09:14   author: meta
**Completed:** 2026-05-01 11:32  author: property-analyzer
**Manifest:** [M-2026-05-01-001](../inbox/M-2026-05-01-001.md)

**Original instruction:**
Routine analysis. Buyer is HNW, prefers yield-first deals in capital cities.
Flag anything unusual.

**Reply:**
Done. 3-bed apartment, Lisbon Centro. €420k. Yield estimate 5.2%.
Mid-tier match. No flags. See manifest for full analysis.

---

### TASK 002 — Analyze idealista.pt/imovel/100002
**Status:** Done
**Created:** 2026-05-02 14:08   author: meta
**Completed:** 2026-05-02 16:45  author: property-analyzer
**Manifest:** [M-2026-05-02-001](../inbox/M-2026-05-02-001.md)

**Original instruction:**
Same buyer brief as TASK 001. This is a more expensive listing — buyer's
budget tops out at €600k so check carefully.

**Reply:**
Done. €580k 4-bed villa, Cascais. Yield only 3.1% (low for buyer's profile).
Macro context: Cascais has high appreciation history but also high property
tax. Recommend NOT advancing to buyer; better matches likely.

---

### TASK 005 — Analyze idealista.pt/imovel/100005
**Status:** Pending
**Created:** 2026-05-05 09:30   author: meta

**Instruction:**
New buyer brief: golden visa Portugal, €500k+, prefers Lisbon metro region.
This listing matches budget. Standard analysis. Pay extra attention to
golden visa eligibility (post-2023 rule changes apply).

---

### TASK 006 — Analyze idealista.pt/imovel/100006
**Status:** Pending
**Created:** 2026-05-05 09:30   author: meta

**Instruction:**
Same buyer as TASK 005. Comparable property. Same analysis depth.

---

### TASK 007 — Follow-up on TASK 003 (cascais villa)
**Status:** Pending
**Created:** 2026-05-05 09:31   author: meta

**Instruction:**
Buyer asked: how does this compare to the cascais villa from TASK 003 in
terms of rental potential? Add a side-by-side rental analysis to the
existing TASK 003 manifest. No new property analysis needed; just the comparison.

---
```

### 8.3 Per-task thread format

When a task is complex enough to warrant its own thread, the meta-team creates a file under `shared/channels/threads/` and references it from the long-lived channel.

```
shared/channels/threads/2026-05-06-deepdive-PT-LIS-100005.md
```

Same task-block format internally. The advantage is focus — the entire conversation about that one property lives in its own file, easy to read end-to-end. When the task is fully resolved, the thread is moved to `shared/channels/threads/closed/{YYYY-MM}/`.

In the long-lived channel, the meta-team would record:

```markdown
### TASK 005 — Analyze idealista.pt/imovel/100005 (deep-dive thread)
**Status:** In progress
**Thread:** [2026-05-06-deepdive-PT-LIS-100005](threads/2026-05-06-deepdive-PT-LIS-100005.md)
**Created:** 2026-05-05 09:30   author: meta
```

The thread is the source of truth for that task's conversation; the long-lived channel just points to it.

### 8.4 Status state machine

Each task block has one of these statuses, transitioning in this order:

| Status | Meaning | Set by |
|---|---|---|
| `Pending` | Task created, waiting to be picked up by sub-team | Meta-team on creation |
| `In progress` | Sub-team has started work on this task | Sub-team when it begins |
| `Done` | Sub-team completed; manifest exists | Sub-team on completion |
| `Failed` | Sub-team attempted but couldn't complete; reasons in reply | Sub-team |
| `Blocked` | Sub-team needs information / capability that doesn't exist; needs human or another team | Sub-team |
| `Cancelled` | Meta-team withdraws the task before sub-team finishes | Meta-team |

Sub-team scans for `Status: Pending` (and optionally `Status: In progress` from a previous interrupted session).

### 8.5 Task block schema

Every task block has the same shape:

```markdown
### TASK NNN — short description
**Status:** Pending | In progress | Done | Failed | Blocked | Cancelled
**Created:** YYYY-MM-DD HH:MM   author: meta
**Completed:** YYYY-MM-DD HH:MM   author: <team-name>     (set when Done/Failed/Blocked)
**Manifest:** [link to manifest in shared/inbox/]          (set when Done)
**Thread:** [link to per-task thread]                      (only if a thread exists)

**Instruction:**
[meta-team writes original task here]

**Reply:**
[sub-team writes short conversational reply here when Done]
[for Failed: explain what went wrong]
[for Blocked: explain what's missing and what's needed to unblock]
```

### 8.6 Meta-team's read-detection algorithm

When a meta-team session starts, it can be asked "what's new?" Its algorithm:

1. List `shared/inbox/` — read every manifest there. Each is a completed work output.
2. For each long-lived channel in `shared/channels/`, read it. Look for tasks where:
   - Status is `Done` and the meta-team hasn't yet acknowledged the reply
   - Status is `Failed` or `Blocked` and the meta-team hasn't yet responded
3. List `shared/channels/threads/` for any thread with new sub-team activity
4. Synthesize all of the above for the human user

After the meta-team has processed a manifest, it moves the manifest from `shared/inbox/` to `shared/outbox/{YYYY-MM}/`. The presence of files in `shared/inbox/` means "there's stuff the meta-team hasn't consumed yet."

### 8.7 Sub-team's read-detection algorithm

When a sub-team session starts, it can be asked "what should I work on?" Its algorithm:

1. Open its long-lived channel `shared/channels/meta↔{team-name}.md`
2. Grep for `Status: Pending`
3. Process them in order of creation timestamp
4. For each task: set status to `In progress`, do the work, write manifest, set status to `Done` (or `Failed` / `Blocked`), append the reply
5. Check `shared/channels/threads/` for any threads addressed to this team that have pending tasks; process those too

### 8.8 Optional human↔meta channel

The human user *can* (but doesn't have to) maintain a long-lived channel `shared/channels/human↔meta.md` for clean instruction history with the meta-team.

When used:
- Human types instructions into the file (or via a small UI tool that appends)
- When the human launches the meta-team, the meta reads the channel for new instructions
- Meta replies in the channel and in the terminal

When not used:
- Human just talks to the meta-team in its terminal (Claude Code session)
- No persistent record of human↔meta conversation outside the terminal session
- This is the simpler path; the channel is a power-user feature

---

## 9. The shared artifacts layer

This is the only contact surface between teams. Three components.

### 9.1 The `shared/` folder

```
shared/
├── inbox/                      ← teams write handoff manifests here
│   └── {manifest_id}.md
│
├── outbox/                     ← meta-team moves consumed manifests here
│   └── {YYYY-MM}/
│       └── {manifest_id}.md
│
├── channels/                   ← inter-team conversational channels (section 8)
│   ├── meta↔property-analyzer.md
│   ├── meta↔market-scanner.md
│   ├── meta↔macro-researcher.md
│   ├── meta↔forward-looking.md
│   ├── meta↔property-forensics.md
│   ├── meta↔risk-analyst.md
│   ├── meta↔sentiment-catalysts.md
│   ├── meta↔calibration.md
│   ├── human↔meta.md           ← optional
│   └── threads/
│       ├── {task-thread-id}.md
│       └── closed/
│           └── {YYYY-MM}/
│               └── {task-thread-id}.md
│
├── briefs/                     ← human-authored buyer briefs
│   ├── active/
│   └── closed/
│
├── artifacts/                  ← raw files (HTML, PDFs, images, charts)
│   └── {YYYY-MM-DD}/
│
├── runs/                       ← run logs (one per session, optional)
│   └── {YYYY-MM-DD}/
│
└── README.md                   ← documents the contract
```

### 9.2 The Obsidian vault

Lives at `vault/` at the project root. Single shared vault for all teams. Browseable in Obsidian app for human exploration. Folder structure governed by **Philosophy 3** (section 10).

### 9.3 The Postgres database

Runs in Docker (defined in `infra/docker-compose.yml`). Schema versioned in `infra/migrations/`. All teams have read access; specific tables have specific writers as defined per team plan.

### 9.4 What goes where — decision tree

When an agent has produced something and needs to decide where to write it:

- **Is it structured data with fields?** (price, sqm, yield, coordinates, dates)
  → Postgres
- **Is it narrative reasoning, an essay, a synthesis?**
  → Obsidian (specifically the vault folder owned by the entity it's about)
- **Is it a raw artifact?** (scraped HTML, PDF, image, generated chart)
  → `shared/artifacts/{date}/`
- **Is it the summary index of a run?**
  → `shared/inbox/{manifest_id}.md` (the handoff manifest)
- **Is it a short reply or instruction in an ongoing conversation?**
  → `shared/channels/{channel-name}.md` (the channel file)

If a piece of information should be searchable, queryable, sortable → Postgres. If it's something a human should read in narrative form → Obsidian. If it's a raw byte stream → `shared/artifacts/`. If it's "what just happened" → manifest in `shared/inbox/`. If it's "what to do / what was done" → channel in `shared/channels/`.

---

## 10. The Obsidian vault — Philosophy 3

### 10.1 The principle

Postgres holds structured facts. Obsidian holds the narrative reasoning about those facts. **Every entity in Postgres has an associated Obsidian note. Both are written together, by whichever team produced the entity.**

This means:

- A property analyzed by Property Analyzer gets a Postgres row AND a vault note in `vault/10-properties/`. Both written by Property Analyzer.
- A market analyzed by Macro Researcher gets a Postgres row AND a vault note in `vault/20-markets/`. Both written by Macro Researcher.
- Same for neighborhoods, forecasts, regulations.

### 10.2 Vault folder structure

```
vault/
├── 00-meta/                    ← system-level notes (any team can write)
├── 10-properties/              ← Property Analyzer + Market Scanner write
│   └── {country}-{city}-{id}.md
├── 20-markets/                 ← Macro Researcher writes
│   └── {country}-{city}.md
├── 30-neighborhoods/           ← Macro Researcher + Forward-Looking write
│   └── {country}-{city}-{neighborhood}.md
├── 40-forecasts/               ← any team that produces forecasts writes
├── 50-regulations/             ← Forward-Looking writes
├── 60-research-notes/          ← any team can write here for non-entity essays
├── 70-buyer-briefs/            ← human-authored, may be referenced by teams
├── 80-deal-pipeline/           ← Meta-orchestrator + human write
└── 99-runs/                    ← every team logs short run summaries here
```

Each folder has a `_README.md` documenting:

- Who can write to it
- File naming convention
- Required frontmatter fields
- Cross-link conventions

Read access is universal. Write access is documented per folder.

### 10.3 Note structure

Every entity note has the same shape:

```markdown
---
entity_id: PT-LIS-20240506-001
entity_type: property
postgres_table: properties
postgres_row_id: PT-LIS-20240506-001
created_by: property-analyzer
created_at: 2026-05-06T09:48:51Z
last_updated_by: property-analyzer
last_updated_at: 2026-05-06T09:48:51Z
sources:
  - https://www.idealista.pt/imovel/12345678
confidence: high
tags: [property, portugal, lisbon, estrela, mid-tier]
---

# Property: 3-bedroom apartment, Estrela, Lisbon

## Summary
[one paragraph for the human reader]

## Investment thesis
[narrative reasoning, paragraphs]

## Comparables
[narrative discussion of comps; structured comps live in Postgres]

## Risks and flags
[narrative]

## Forward-looking notes
[narrative — links to neighborhood note, market note, forecast notes]

## Related
- [[PT-Lisbon]] ← market note
- [[PT-Lisbon-Estrela]] ← neighborhood note
- [[forecast-PT-Lisbon-2026Q3]] ← forecast note
```

The frontmatter ties the note back to its Postgres row. Wiki-links cross-reference related entities.

---

## 11. The repo / project layout

### 11.1 Layout

```
rehunter/                       ← single git repo (monorepo)
│
├── README.md                   ← project overview
├── plans/                      ← these planning docs (00 — 20)
│
├── teams/                      ← one folder per team; each is its own Claude Code project
│   ├── property-analyzer/
│   │   ├── CLAUDE.md           ← team's mission, sub-agents, workflow
│   │   ├── skills/             ← skill files for this team
│   │   ├── prompts/            ← reusable prompt fragments
│   │   ├── README.md
│   │   └── notes/              ← team-internal scratch (NOT shared)
│   │
│   ├── market-scanner/
│   ├── macro-researcher/
│   ├── forward-looking/
│   ├── property-forensics/
│   ├── risk-analyst/
│   ├── sentiment-catalysts/
│   ├── calibration/
│   └── meta-orchestrator/
│
├── shared/                     ← inter-team contact surface (section 9)
│   ├── README.md               ← documents the contract
│   ├── inbox/
│   ├── outbox/
│   ├── channels/
│   ├── briefs/
│   ├── artifacts/
│   └── runs/
│
├── vault/                      ← Obsidian vault (section 10)
│   ├── _README.md
│   ├── 00-meta/
│   ├── 10-properties/
│   ├── 20-markets/
│   ├── 30-neighborhoods/
│   ├── 40-forecasts/
│   ├── 50-regulations/
│   ├── 60-research-notes/
│   ├── 70-buyer-briefs/
│   ├── 80-deal-pipeline/
│   └── 99-runs/
│
├── infra/                      ← Docker, Postgres, MCP servers
│   ├── docker-compose.yml
│   ├── postgres/
│   │   ├── migrations/
│   │   └── seeds/
│   └── mcp/                    ← custom MCP servers built on demand
│
├── services/                   ← Ring 1 microservices built on demand
│   └── (empty initially — populated as needed)
│
└── tools/                      ← shell scripts, helpers
    ├── start-team.sh           ← convenience launcher (manual still)
    └── ...
```

### 11.2 How a team session runs

1. Open a new terminal
2. `cd ~/rehunter/teams/property-analyzer`
3. `claude-code` (Claude Code reads `CLAUDE.md` from that folder as project root)
4. Ask the agent to check its channel for pending tasks
5. Agent reads `../../shared/channels/meta↔property-analyzer.md`, finds Pending tasks, processes them
6. Agent writes data to Postgres, narrative to vault, raw files to `../../shared/artifacts/`
7. Agent writes manifest to `../../shared/inbox/`
8. Agent updates the channel — flips status, writes short reply, links manifest
9. You close the terminal or move on

### 11.3 Key benefit of this layout

Each team's folder is fully isolated as far as Claude Code is concerned. The agent's "working directory" is the team folder. Shared resources are accessed via documented relative paths in `CLAUDE.md`. No team can accidentally read or write another team's internals.

But: it's all one `git clone`. Cross-team refactors are easy. Schema changes propagate cleanly. You browse the entire system in one editor window.

---

## 12. The teams

The system has **four research teams**, **three specialized intelligence teams**, **one calibration team**, plus the **meta-orchestrator**.

### Research teams

| # | Team | Folder | Purpose |
|---|---|---|---|
| 1 | **Property Analyzer** | `teams/property-analyzer/` | Deep analysis of a specific listing |
| 2 | **Market Scanner** | `teams/market-scanner/` | Scan listings; flag deal candidates |
| 3 | **Macro Researcher** | `teams/macro-researcher/` | Country / region / city-level intelligence |
| 4 | **Forward-Looking Intelligence** | `teams/forward-looking/` | Plans, infrastructure, regulatory horizon |

### Specialized intelligence teams

| # | Team | Folder | Purpose |
|---|---|---|---|
| 5 | **Property Forensics** | `teams/property-forensics/` | History, ownership, permits, liens, title |
| 6 | **Risk Analyst** | `teams/risk-analyst/` | Climate, regulatory, insurance, currency, legal |
| 7 | **Sentiment & Catalysts** | `teams/sentiment-catalysts/` | News, social, employer moves, demographics |

### Operations team

| # | Team | Folder | Purpose |
|---|---|---|---|
| 8 | **Calibration** | `teams/calibration/` | Tracks predictions, backtests, scores teams |

### Future team (post-v1)

| # | Team | Folder | Purpose |
|---|---|---|---|
| 9 | **Buyer Intelligence** | `teams/buyer-intelligence/` | Profiles HNW investors, matches deals to buyers |

### Meta-orchestrator

| Layer | Folder | Purpose |
|---|---|---|
| **Meta-orchestrator** | `teams/meta-orchestrator/` | Reads `shared/inbox/` manifests + `shared/channels/`. Writes to channels (instructs sub-teams). Reads all stores. Synthesizes for human user. Produces dashboards, reports, deal pipeline updates. |

---

## 13. The plan documents (this index)

### Phase A — Foundation

| # | Document | Status |
|---|---|---|
| 00 | Master Plan / Index (this file) | **Draft for review (v0.5)** |

### Phase B — Team plans

| # | Document | Status |
|---|---|---|
| 01 | Team 1 — Property Analyzer | Pending |
| 02 | Team 2 — Market Scanner | Pending |
| 03 | Team 3 — Macro Researcher | Pending |
| 04 | Team 4 — Forward-Looking Intelligence | Pending |
| 05 | Team 5 — Property Forensics | Pending |
| 06 | Team 6 — Risk Analyst | Pending |
| 07 | Team 7 — Sentiment & Catalysts | Pending |
| 08 | Team 8 — Calibration | Pending |

### Phase C — Orchestration plans

| # | Document | Status |
|---|---|---|
| 09 | Per-Team Orchestrator Pattern | Pending |
| 10 | Meta-Orchestrator | Pending |

### Phase D — Infrastructure plans (built on demand)

| # | Document | Status |
|---|---|---|
| 11 | MCP Layer | Pending |
| 12 | Memory & Storage (Postgres + Vault + Shared folder) | Pending |
| 13 | Data Sources (Greece, Cyprus, Portugal, Spain) | Pending |
| 14 | Skills Library | Pending |
| 15 | Manifest + Channel Schemas (formal spec) | Pending |

### Phase E — Operations plans

| # | Document | Status |
|---|---|---|
| 16 | Build Sequence | Pending |
| 17 | Testing & Calibration Strategy | Pending |

### Phase F — Future state

| # | Document | Status |
|---|---|---|
| 18 | Expansion (countries, Team 9 buyer-side) | Pending |
| 19 | OS / Orchestration Tool (Paperclip-like coordinator) | Pending |
| 20 | Productization (selling the platform externally) | Pending |

**Total: 21 plan documents** including this one.

---

## 14. Build sequence (deferred — see document 16)

Per the working method (section 4.7), we plan everything before building anything. The build sequence will be decided after all 20 other plan documents are written.

Until document 16 exists, we treat build sequence as **explicitly undecided**.

---

## 15. The "happy path" — what a closed deal looks like end-to-end

**Stage 1 — Investor onboarding (human, not agentic in v1)**

A founder has a conversation with a HNW investor. Establishes: budget, target countries, deal type, risk tolerance, timeline. Writes a buyer brief into `vault/70-buyer-briefs/` and `shared/briefs/active/`.

**Stage 2 — Strategy with the meta-team (human → meta-team)**

Founder launches the meta-team in a terminal. Discusses the buyer brief. Meta-team helps decide which sub-teams to involve and what tasks to assign. Meta-team writes new TASK blocks (Status: Pending) to the relevant team channels.

**Stage 3 — Sub-teams execute (human launches each, manually)**

Founder launches sub-teams one by one. Each session reads its channel for Pending tasks, processes them, writes manifests + vault notes + Postgres rows + raw artifacts, updates channel with replies.

**Stage 4 — Synthesis (back to meta-team)**

Founder returns to meta-team. Asks "what's new?" Meta-team reads inbox manifests, channel updates, recent vault notes. Synthesizes for the human:

- A consolidated investor brief (written to `vault/80-deal-pipeline/`)
- Dashboard / report output for the human
- Suggested next actions (often more channel TASKs to sub-teams)

After consumption, manifests move from `shared/inbox/` to `shared/outbox/`.

**Stage 5 — Iteration**

Meta-team and founder iterate. New TASKs go out to sub-teams. New manifests come back. Meta-team synthesizes. Continues until the deal is ready for the buyer.

**Stage 6 — Investor presentation (human)**

Founder presents the brief to the buyer. Q&A may trigger further team runs.

**Stage 7 — Local execution (human + local partners)**

Buyer commits. Local lawyer engaged. Property visit. Negotiation, due diligence, contract.

**Stage 8 — Close (local agents/lawyers, finder fee paid through escrow)**

Transaction closes. Our finder fee is paid as part of closing costs.

**Stage 9 — Calibration (Calibration team, periodically activated)**

Calibration team runs against `shared/outbox/` and Postgres. Were predictions accurate? Writes scoring to Postgres + vault.

The agentic system covers stages 2–5 and 9. Stages 1, 6, 7, 8 are human work.

---

## 16. Success criteria

**System works when:**

- Coverage spans all relevant dimensions across all four target countries
- Calibration: predictions accurate within stated confidence intervals over 6-month backtest
- Defensibility: outputs include reasoning chains, source citations, uncertainty bounds
- Speed: each team's run completes in human-tolerable time; on-demand property analysis under 10 min
- Transparency: every claim traceable to source; every forecast has confidence bounds
- The channel + manifest protocols stay consistent across all teams without drift

**Business works when:**

- 1+ deal closed in first 6 months
- 8–15 deals closed in first 12 months
- Agentic system materially shortens time from buyer brief to investor presentation
- Investor referrals start coming in unsolicited

---

## 17. What is explicitly out of scope (v1)

- Countries other than Greece, Cyprus, Portugal, Spain
- Buyer-matching team (Team 9) — deferred to year 1.5+
- Mobile apps or native frontends
- User accounts, authentication, billing, payments
- Real-time streaming data
- Multi-tenant infrastructure
- Cloud deployment
- Public-facing API
- Marketing site, landing pages, lead generation funnels
- Operating as a licensed real estate brokerage
- Holding client funds or escrow
- Direct integrations with paid data providers — defer until value is proven on free data
- Selling the platform to external brokerages
- Fully automated cron / autonomous activation — deferred to OS layer (document 19)
- Channel state encoded in any format other than Markdown — keep it human-editable

---

## 18. Open questions

| Question | Defer until | Owner |
|---|---|---|
| Build sequence (which team first, in what order) | After all 20 plans written | Slava + partners |
| Whether to add Teams 5–7 in v1 or wait until Teams 1–4 are stable | Document 16 | Slava |
| Whether Team 9 (Buyer Intelligence) gets built in year 1 or year 2 | After 6 months of deal flow | Slava |
| Which country expands first beyond initial four | After first close | Slava |
| Business legal structure | Before first close | Slava + lawyer |
| Per-country finder agreement templates | Before first close | Slava + lawyer |
| Whether to fine-tune local LLMs on accumulated proprietary data | Year 2 | Slava |
| Whether the OS layer is built in-house or adopted from existing tooling | Document 19 | Slava |
| Whether dashboards are web-based or only Obsidian-rendered | Document 10 | Slava |
| Channel file size management — when to archive long-lived channels | After 3 months of operation | Slava |

---

## 19. Glossary

| Term | Definition |
|---|---|
| **Agent** | A configured Claude Code instance with a specific role, prompt, and tool access |
| **Team** | A coordinated group of agents living in a single Claude Code session, with their own folder under `teams/` |
| **Sub-agent** | An agent invocation pattern within a team's session — same context, structured roles |
| **Orchestrator** | The agent within a team's session that coordinates sub-agents |
| **Meta-orchestrator (meta-team)** | A separate Claude Code session (its own team folder) that reads all teams' outputs, writes to all teams' channels, synthesizes for the user |
| **Skill** | A reusable analytical capability invokable inside any agent's session |
| **MCP** | Model Context Protocol — the contract by which agents call shared infrastructure |
| **MCP server** | A program (in `infra/mcp/`) that exposes Ring 1 capabilities as MCP tools |
| **Vault** | The Obsidian vault at `vault/` — collective narrative memory |
| **Entity** | A structured record stored in Postgres (property, market, owner, etc.) |
| **Signal** | A detected event or condition meaningful to investors |
| **Forecast** | A quantitative prediction with confidence intervals about a future state |
| **Buyer brief** | A documented profile of a HNW investor's investment criteria |
| **Investor brief / property brief** | The 10–25 page deliverable produced for a specific property and buyer |
| **Finder fee** | Compensation paid at closing for introducing a buyer to a deal (~1.5%) |
| **Introducer model** | Operating mode where we connect parties without holding licenses, funds, or fiduciary duties |
| **Manifest / handoff manifest** | A markdown file in `shared/inbox/` summarizing one completed run; structured, indexes all writes |
| **Channel** | A long-lived markdown file in `shared/channels/` for ongoing meta↔team conversation; append-only with task markers |
| **Per-task thread** | A short-lived markdown file in `shared/channels/threads/` for a specific complex task |
| **TASK block** | A delimited section within a channel file with a Status marker (Pending / In progress / Done / Failed / Blocked / Cancelled) |
| **Shared layer** | Collectively, `shared/` folder + Obsidian vault + Postgres — the only inter-team contact surface |
| **Manual activation** | A human launches each team's session by hand; no autonomous schedulers in v1 |
| **OS layer** | The future orchestration tool (document 19) that automates launching and monitoring sessions |

---

## 20. Document control

| Field | Value |
|---|---|
| Document ID | 00-master-plan |
| Version | 0.5 |
| Author | Claude (collaborator) for Slava |
| Review status | Draft, awaiting Slava's approval |
| Reviewers | Slava, founding partners |
| Approval gate | Slava sign-off before any other plan document is produced |

