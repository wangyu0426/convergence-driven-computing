# Related work and novelty boundaries

*Last updated: 2026-12-03 (bounded literature pass for issue #2). Companion adversarial comparison and verdict: [novelty-analysis.md](novelty-analysis.md). Verified bibliography: [paper/references.bib](../paper/references.bib).*

## 1. Search method and coverage

### Search parameters
- **Search date:** 2026-12-03 (UTC).
- **Budget used:** 13 web search queries (within the 20-query cap) and **11 accessible primary sources examined in depth** (within the 12-source cap), plus **7 supporting references** verified for bibliographic metadata (4 paywalled classical papers and 3 adjacent preprints not deep-inspected). **Counting unit:** each paper, code repository, or system's paired official documentation set counts as one primary source (the 11 primary sources correspond to 13 entries in [paper/references.bib](../paper/references.bib) because Temporal and LangGraph each span two official documentation pages; 13 + 7 = 20 verified BibTeX entries total). *Review follow-up (2026-12-03):* Added `arXiv:2607.14166v3` (*Stop Means Stop* / SOUNDGATE) from its open-access arXiv LaTeX source, and moved all four paywalled metadata-only papers (`Kephart & Chess 2003`, `Burns et al. 2016`, `Sha 2001`, `Russell & Wefald 1991`) out of the in-depth count into Section 5 so Section 4 contains only sources whose full text, documentation, or code was directly inspected.
- **Verification channels:** arXiv Atom API (`export.arxiv.org/api/query`), full-text arXiv HTML (`/html/<id>`) and open-access LaTeX source (`/src/<id>`), Crossref REST API (`api.crossref.org/works/<doi>`), GitHub REST API and raw source files (`raw.githubusercontent.com`), and live HTTP retrieval of official documentation pages.
- **Target domains covered:** (1) terminology collision checks, (2) autonomic computing and MAPE-K, (3) declarative reconciliation and Kubernetes controllers, (4) durable execution workflows, (5) declarative LLM control, (6) agent runtimes and control planes, (7) runtime assurance and privilege/policy enforcement, and (8) resource-bounded intelligence and model cascading.

### Executed search queries (13 of 20)
1. `"convergence-driven computing" OR "convergence driven computing"`
2. `"convergence-driven" architecture reconciliation agent OR autonomous`
3. `Kephart Chess "The Vision of Autonomic Computing" 2003 IEEE Computer DOI`
4. `MAPE-K self-adaptive systems LLM agent controller arXiv`
5. `Burns Grant Oppenheimer Brewer Wilkes "Borg, Omega, and Kubernetes" 2016 DOI`
6. `"durable execution" LLM agent idempotency Temporal OR Restate OR DBOS`
7. `"agent control plane" policy budget authorization LLM arXiv`
8. `"runtime verification" OR "runtime assurance" OR "Simplex" LLM agent safety monitor arXiv`
9. `"Progent" OR "CaMeL" policy enforcement privilege control LLM agent arXiv`
10. `"FrugalGPT" OR "RouteLLM" model cascading budget AND Russell Wefald "bounded optimality"`
11. `"Using Simplicity to Control Complexity" Lui Sha 2001 IEEE Software DOI AND "runtime verification" LLM agent arXiv`
12. `"FrugalGPT" Chen Zaharia Zou arXiv AND Russell Wefald "Principles of Metareasoning" 1991 DOI`
13. `"LangGraph" durable execution persistence human-in-the-loop official docs AND Kubernetes "desired state" reconciliation AI agent arXiv`

### Scope and coverage limitations
- **Not a systematic review:** This is a single bounded adversarial pass designed to test whether CDC's thesis survives contact with the strongest foundational and directly adjacent work. Lack of discovery in this pass is not proof of novelty.
- **Paywalled full texts (marked separately below):** Four classical papers—Kephart & Chess (2003), Burns et al. (2016) *CACM*, Sha (2001), and Russell & Wefald (1991)—have Crossref-verified metadata and public abstracts/summaries, but their publisher PDFs are paywalled and were not downloaded or inspected line-by-line. Where exact section/page behavior could not be verified from accessible full text, the companion comparison matrix records `not established`.
- **Preprint and living-documentation volatility:** Several closest competitors (`arXiv:2604.11623v3`, `arXiv:2601.17435v1`, `arXiv:2606.06923v2`, `arXiv:2504.11703v3`) are arXiv preprints without peer-reviewed archival proceedings confirmed here (except Credo `arXiv:2604.14401v2`, which carries a PVLDB 2026 DOI `10.14778/3827998.3828054`), and Kubernetes, Temporal, LangGraph, and `pi-durable-bot` are living artifacts that change over time.
- **Excluded deep dives:** Adjacent works such as Restate, DBOS, Crossplane, Argo CD, AutoGen, CrewAI, CaMeL (`arXiv:2503.18813v2`), CONTINUITY (`arXiv:2609.05269v1`), and Esposito et al. (`arXiv:2506.22185v1`) were identified during search; the latter three are verified as supporting references in `paper/references.bib`, while full-text deep inspection was kept within the 12-source cap (11 accessible primary sources inspected in depth).

---

## 2. Audit of seed citations

All six seed entries from the initial reading list were checked on 2026-12-03. All seven URLs returned HTTP 200; several required metadata corrections or scope clarifications:

| Seed entry | Verification status (2026-12-03) | Corrections / clarifications |
| --- | --- | --- |
| [Kubernetes Controllers](https://kubernetes.io/docs/concepts/architecture/controller/) | Accessible (HTTP 200); full page inspected | Verified sections: *Controller pattern*, *Desired versus current state*, *Design*. Paired with Burns et al. (2016) for archival lineage. |
| [Temporal Durable Execution](https://docs.temporal.io/durable-execution) & [Activity Definition](https://docs.temporal.io/activity-definition) | Accessible (HTTP 200); both pages inspected | Verified sections: *How Durable Execution preserves progress*, *Transient failures*, *Permanent failures*, *Best practices for defining Activities*. Activities still require explicit idempotency for external side effects on retry. |
| [Credo](https://arxiv.org/abs/2604.14401) (`2604.14401v2`) | Accessible (HTTP 200); full HTML inspected | Authors: Duo Lu, Andrew Crotty, Uğur Çetintemel. Revised 2026-08-12; **published as a 4-page PVLDB 2026 demo paper**, *PVLDB* 19(12):4518–4521, `doi:10.14778/3827998.3828054`. Scoped to analytical/QA LLM pipelines (FinanceBench), not external side-effecting workflows. |
| [DALIA](https://arxiv.org/abs/2601.17435) (`2601.17435v1`) | Accessible (HTTP 200); full HTML inspected | Title: *Towards a Declarative Agentic Layer for Intelligent Agents in MCP-Based Server Ecosystems*. Authors: Maria Jesus Rodriguez-Sanchez, Manuel Noguera, Angel Ruiz-Zafra, Kawtar Benghazi (2026-01-24). Architectural proposal with an illustrative scenario; no empirical evaluation (Sec. 5). |
| [Declarative Skills](https://arxiv.org/abs/2606.06923) (`2606.06923v2`) | Accessible (HTTP 200); full HTML inspected | Authors: M. Danish Lim, I. Danial Bin Sharudin, Wen Han Chen, Cedric Lim, Laura Wynter (2026-06-05, revised 2026-11-20). **Terminology warning:** their "ImperativeAgent" is an externalized deterministic state machine with verification gates, whereas their "DeclarativeAgent" uses natural-language skill files. Crucial empirical counterexample: their deterministic state machine significantly *lowered* Pass^1 on 4 of 5 models (Sec. I). |
| [pi-durable-bot](https://github.com/Crokily/pi-durable-bot) | Accessible (HTTP 200); README and `src/agent/{judge,scopes}.ts` inspected | MIT-licensed TypeScript project (created 2026-10-28, last pushed 2026-12-02) built on `@earendil-works/pi-durable`. Confirmed wake-up classifier/judge (`src/agent/judge.ts`), but once woken the agent itself decides actions and completion (`src/agent/scopes.ts`, README *How it decides to act*). |

---

## 3. Terminology collision audit

1. **Acronym collision — "CDC":** In distributed systems, databases, and cloud engineering—the exact audience for reconciliation and durable execution—**CDC** overwhelmingly denotes **Change Data Capture** (log-based streaming of database mutations). Using "CDC" as a primary acronym risks immediate confusion in systems venues.
2. **Phrase collision — "Convergence-Driven Computing" / "Convergence-Driven Architecture":** While no single peer-reviewed computing paradigm owns the exact phrase "Convergence-Driven Computing," industry literature already uses "convergence-driven computing" for HPC+AI convergence, computing-network convergence (IEEE SA), and IT/OT convergence, and uses "convergence-driven architecture" / "reconciliation agent" in enterprise data/financial reconciliation and cloud-ops marketing.
3. **Term inversion — "Declarative" vs. "Imperative" in agent literature:** In Kubernetes and CDC, *declarative* means specifying desired state for an external reconciler. In Lim et al. (2026, Sec. I), *declarative* means natural-language prompt/skill files read by an LLM, while *imperative* means an externalized deterministic state machine. Any CDC paper must define "declarative" explicitly and avoid assuming shared terminology across systems and LLM-agent communities.

---

## 4. Primary sources examined in depth (11 accessible sources)

**Counting unit:** 1 paper, 1 code repository, or 1 system's paired official documentation set (Temporal: 2 pages; LangGraph: 2 pages) = 1 primary source. Only sources whose full text, official documentation, or repository source code was directly inspected are listed here; paywalled foundational papers (including Kephart & Chess 2003 and Burns et al. 2016) are tracked separately in Sections 5 and 6. Each entry separates **source claims** (what the authors/docs state) from **verified assessment** (what was directly confirmed in this pass).

### A. Declarative reconciliation and controllers
1. **Kubernetes Authors — *Controllers* Documentation** (`https://kubernetes.io/docs/concepts/architecture/controller/`).
   - *Access:* Official Kubernetes Controllers documentation inspected in full (2026-12-03). (Archival lineage `Burns et al. 2016` is paywalled and listed in Section 5.)
   - *Source claims & verified behavior:* Kubernetes controllers implement a continuous control loop tracking desired state (`spec`) versus current state (`status`) via an API server or direct control (*Controller pattern*, *Desired versus current state*). Controllers are level-triggered rather than purely edge-triggered, decoupling authoritative state from ephemeral workers.
   - *Gap relative to CDC:* Assumes deterministic, largely idempotent infrastructure reconcilers; does not address fallible LLM workers, token/monetary budgets, or semantic acceptance predicates.

2. **Mouzouni (2026), *Context Kubernetes: Declarative Orchestration of Enterprise Knowledge for Agentic AI Systems*** — `arXiv:2604.11623v3` (2026-04-13, rev. 2026-04-16).
   - *Access:* Full arXiv HTML inspected (Sec. 1, 1.1–1.2, 2.2–2.3, 3.4, 6, 7.1).
   - *Source claims:* Applies Kubernetes-style desired-state YAML manifests and a continuous reconciliation loop to enterprise knowledge delivery for AI agents; introduces a three-tier permission model where agent authority is a strict subset of human authority with out-of-band human approval isolation (Sec. 1.2, 3.4), token-budget ranking (Sec. 2.3), and TLC model-checked safety properties (Sec. 1.2, 7.1).
   - *Verified assessment:* Direct counterexample to any broad claim that applying Kubernetes reconciliation and out-of-band human authorization to AI agents is novel. However, its scope is **enterprise knowledge/context delivery** (read/freshness/permission routing), not general side-effecting task execution or ambiguous external-write recovery.

### B. Durable execution workflows
3. **Temporal Technologies — *What is Durable Execution?* & *Activity Definition*** — `https://docs.temporal.io/durable-execution`, `https://docs.temporal.io/activity-definition`.
   - *Access:* Both official documentation pages inspected in full (2026-12-03).
   - *Source claims & verified behavior:* Preserves workflow execution progress across crashes via deterministic event-history replay (*How Durable Execution preserves progress*), distinguishing transient vs. permanent failures. Crucially, Temporal's own documentation notes that Activities can be retried after timeouts or worker crashes and therefore must be made idempotent by the developer (*Best practices for defining Activities*).
   - *Verified assessment:* Durable workflows can host a reconciliation loop, and Temporal directly solves crash-resilient control-loop state. However, durable execution by itself guarantees *execution replay*, not *external-state convergence* or *semantic acceptance verification* unless the developer explicitly builds observation and acceptance logic inside the workflow.

### C. Declarative LLM control
4. **Lu, Crotty, & Çetintemel (2026), *Credo: Declarative Control of LLM Pipelines via Beliefs and Policies*** — *PVLDB* 19(12):4518–4521, `doi:10.14778/3827998.3828054`, `arXiv:2604.14401v2` (2026-04-15, rev. 2026-08-12).
   - *Access:* Full 4-page arXiv HTML inspected (Sec. 1–4).
   - *Source claims:* Introduces a database-backed semantic control plane separating logical pipelines from physical execution across three layers: Observation Layer (`Beliefs` as `(value, confidence)` pairs, Sec. 2.1), Decision Layer (declarative `Policies` mapping beliefs to operator/pipeline rewrites with priority, Sec. 2.2), and Execution Layer (`Actions`: `retrieve`, `generate`, `verify`, plus UDFs, Sec. 2.3). Integrates RouteLLM for complexity-based model selection and mentions a future cost-based optimizer for belief extraction (Sec. 2.1, 3).
   - *Verified assessment:* **Closest academic competitor to CDC's control-plane framing.** Credo already separates persistent declarative state/beliefs and policy-governed execution from individual LLM operators, including verification operators (`verify`) and model routing. Differences: Credo is a 4-page demo focused on analytical QA pipelines (FinanceBench); it does not address external side effects, ambiguous writes, fencing/idempotency, hard task-level spend budgets, or human authorization gates.

5. **Rodriguez-Sanchez et al. (2026), *Towards a Declarative Agentic Layer for Intelligent Agents in MCP-Based Server Ecosystems* (DALIA)** — `arXiv:2601.17435v1` (2026-01-24).
   - *Access:* Full arXiv HTML inspected (Sec. 1–5).
   - *Source claims:* Proposes an external orchestration layer (DALIA) that separates discovery (MCP capability semantic model + ATDP), deterministic task-graph planning over closed declared capabilities, and topological execution (Sec. 3.4–3.5). Agents serve as execution endpoints rather than free-form coordinators.
   - *Verified assessment:* Overlaps CDC's principle of externalizing orchestration authority from agents. However, DALIA is a purely conceptual proposal with a restaurant-booking walkthrough and no empirical evaluation (Sec. 4–5); it uses static open-loop task-graph planning rather than closed-loop external-state reconciliation, and does not specify ambiguous-write recovery, budgets, or human authorization.

6. **Lim et al. (2026), *Declarative Skills for AI Agents in Knowledge-Grounded Tool-Use Workflows*** — `arXiv:2606.06923v2` (2026-06-05, rev. 2026-11-20).
   - *Access:* Full arXiv HTML inspected (Sec. I, Appendix F).
   - *Source claims:* Formalizes three agent orchestration paradigms in a shared Dec-POMDP over $\tau$-Knowledge: an unscaffolded baseline, a `DeclarativeAgent` (natural-language skill files), and an `ImperativeAgent` (externalized finite-state machine with explicit verification gates and deterministic retry/escalation, Appendix F). Finds that averaged across 5 models, neither scaffold improves end-to-end Pass^1, and the externalized deterministic state machine significantly *lowers* success on 4 of 5 models (Sec. I).
   - *Verified assessment:* **Strongest empirical counterexample to CDC's core hypothesis.** Demonstrates that externalizing control into deterministic state machines with verification gates can degrade end-to-end task completion when rigid orchestration conflicts with model reasoning or task flexibility. Directly reinforces the need for CDC's evaluation protocol (H5) to measure overhead and negative results.

### D. Agent runtimes and control planes
7. **Crokily (2026), *pi-durable-bot (Pots)*** — `https://github.com/Crokily/pi-durable-bot` (MIT, created 2026-10-28, pushed 2026-12-02).
   - *Access:* Repository metadata, `README.md`, `src/agent/judge.ts`, and `src/agent/scopes.ts` inspected directly.
   - *Verified implementation:* Built on `@earendil-works/pi-durable` for crash-surviving agent sessions across chat channels. Implements a lightweight wake-up judgment model (`src/agent/judge.ts`: dedicated classifier such as `typesafe/jev-latest` or `llama.cpp/Kev-4B-Q4_K_M`, or main model at minimal reasoning) returning `{related, respond}` probabilities to gate whether non-mention events wake the full agent. Uses Linux `systemd` scopes (`src/agent/scopes.ts`) to isolate child commands so crashes leave running processes observable on restart. However, once woken, the agent owns task execution and completion decisions (*"Everything else is the bot's to decide"*, `src/agent/scopes.ts`; README *How it decides to act*).
   - *Verified assessment:* Real-world engineering precedent for CDC's "bounded judgment model" gating pattern, while illustrating the exact session-centric control boundary CDC contrasts itself against.

8. **LangChain — *LangGraph Persistence & Interrupts Documentation*** — `https://docs.langchain.com/oss/python/langgraph/persistence`, `https://docs.langchain.com/oss/python/langgraph/interrupts`.
   - *Access:* Both official documentation pages inspected (2026-12-03).
   - *Source claims & verified behavior:* Provides thread-scoped state checkpoints (`Checkpointer`) and cross-thread `Store` for durable resumption across crashes (*Persistence*), plus first-class `interrupt()` primitives that pause execution before sensitive actions and resume asynchronously upon human input (`approve`, `edit`, `reject`, *Interrupts*).
   - *Verified assessment:* Counterexample showing that mainstream agent runtimes already provide durable state persistence and human-in-the-loop authorization gates outside prompt text. What LangGraph does not enforce by default—though a user can build it on top—is an independent external-state observation oracle, ambiguous-write reconciliation protocol, or hard controller-enforced resource budgets.

### E. Effect gating and policy/privilege enforcement
9. **Khan (2026), *Stop Means Stop: Measuring and Repairing the Enforcement Gap in Agent-Framework Control Primitives* (SOUNDGATE)** — `arXiv:2607.14166v3` (2026-07-15, rev. 2026-08-08).
   - *Access:* Full open-access arXiv LaTeX source inspected in memory (Abstract, Sec. 2.3, Sec. 3, Sec. 5, Sec. 5.5, Sec. 6.4).
   - *Source claims:* Audits six widely used open-source agent frameworks and finds that none uphold barrier semantics for approval gates, cancellation, or timeouts—exposing sibling leaks during approval pauses (5 of 6 frameworks), replay double-execution, cancellation orphans, and timeout zombies (Abstract, Sec. 3). Proposes **SOUNDGATE**, an environment-external Rust admission gate enforcing `hold-until-decided`, `reject-cancels`, `dedup-on-replay`, and `fence-on-cancel` under a stated complete-mediation contract (discharged for network egress via loopback namespaces or cgroup eBPF hooks, Sec. 6.4), with mechanized verification across Verus, TLA+/TLC ($7.5\times 10^7$ states), TLAPS, and Loom (Abstract, Sec. 5.5).
   - *Verified assessment:* **Directly overlaps CDC's human-authorization gates, replay deduplication, and cancellation fencing** with a far stronger formal and empirical foundation than CDC v0.1. Explicitly scoped as a *pre-execution side-effect admission barrier* (Sec. 2.3, Sec. 6.4): it does not model desired-state acceptance predicates, post-admission external-state reconciliation, or task-level resource/spend budgets (zero occurrences of `desired`, `reconcil`, or `budget` in the paper).

10. **Shi et al. (2025/2026), *Progent: Securing AI Agents with Privilege Control*** — `arXiv:2504.11703v3` (2025-04-16, rev. 2026-05-14).
    - *Access:* Full arXiv HTML inspected (Sec. 1, 2.1–2.2, 3, 4).
    - *Source claims:* Enforces deterministic tool-call privilege policies (symbolic rules over tool names and arguments) external to the LLM, with customizable fallbacks. Uses an LLM to draft/update policies, but checks every update with a deterministic SMT solver: policy *narrowing* applies automatically, while any *expansion* requires explicit user approval (*monotonic confinement*, Sec. 1, 2.2, 4). Reduces attack success rate on AgentDojo (39.9% → 1.0%) and ASB (70.3% → 3.9%).
    - *Verified assessment:* **Directly subsumes CDC's invariants I3 (policy check before dispatch) and I6 (explicit authorization for scope expansion)** at the tool-call security layer. Does not address task-level desired-state convergence, acceptance evidence, ambiguous external writes, or monetary/token budgets.

### F. Resource-bounded intelligence and model cascading
11. **Chen, Zaharia, & Zou (2023), *FrugalGPT: How to Use Large Language Models While Reducing Cost and Improving Performance*** — `arXiv:2305.05176v1` (2023-05-09).
    - *Access:* Full arXiv HTML inspected (Sec. 1–5).
    - *Source claims:* Formalizes budget-aware LLM API usage (Sec. 2) via prompt adaptation, LLM approximation, and learned LLM cascades (Sec. 3) that invoke cheaper models first and escalate only when a scoring function indicates low confidence. Demonstrates large cost reductions at matched accuracy on QA/classification benchmarks (Sec. 4).
    - *Verified assessment:* Establishes budget-constrained model cascading and lightweight scoring/judgment gating. Scoped to single-turn stateless query answering rather than multi-step stateful side-effecting workflows.

---

## 5. Supporting references (7 works — metadata-only or not deep-inspected)

These works were verified via Crossref or arXiv API during the search pass and are included in [paper/references.bib](../paper/references.bib) for lineage and completeness, but were **not** inspected in full text (either due to publisher paywalls or the 12-source deep-inspection cap):
- **Kephart & Chess (2003), *The Vision of Autonomic Computing*** (*IEEE Computer* 36(1):41–50, `doi:10.1109/MC.2003.1160055`, paywalled full text): Foundational autonomic manager feedback loop (Monitor–Analyze–Plan–Execute over shared Knowledge, MAPE-K) and policy-governed self-management.
- **Burns et al. (2016), *Borg, Omega, and Kubernetes*** (*Communications of the ACM* 59(5):50–57, `doi:10.1145/2890784`, paywalled full text): Archival lineage for declarative cluster state and level-triggered reconciliation (paired with the accessible Kubernetes Controllers documentation in Section 4.1).
- **Sha (2001), *Using Simplicity to Control Complexity*** (*IEEE Software* 18(4):20–28, `doi:10.1109/MS.2001.936213`, paywalled full text): Foundational Simplex runtime-assurance architecture wrapping a complex, unverified controller inside a simple, high-assurance monitor and safety fallback.
- **Russell & Wefald (1991), *Principles of Metareasoning*** (*Artificial Intelligence* 49(1–3):361–395, `doi:10.1016/0004-3702(91)90015-C`, paywalled full text): Theoretical foundation for bounded optimality and valuing computation under resource constraints.
- **Debenedetti et al. (2025), *Defeating Prompt Injections by Design* (CaMeL)** (`arXiv:2503.18813v2`): Separates privileged control flow (P-LLM) from quarantined untrusted data processing (Q-LLM) with capability-based policy enforcement.
- **Esposito et al. (2025), *Autonomic Microservice Management via Agentic AI and MAPE-K Integration*** (`arXiv:2506.22185v1`): Applies agentic AI inside classical MAPE-K loops for microservice anomaly detection and remediation.
- **Zheng & Yang (2026), *CONTINUITY: Security-Context Contracts for Composable LLM Agent Controls*** (`arXiv:2609.05269v1`): Formalizes assume-guarantee security-context contracts when composing provenance, authorization, and execution controls across agent boundaries.

---

## 6. Inaccessible / paywalled candidates

| Source | Identifier | Status | Handling |
| --- | --- | --- | --- |
| Kephart & Chess (2003) | `doi:10.1109/MC.2003.1160055` | IEEE Xplore paywall | Metadata verified via Crossref; fine-grained matrix cells marked `not established` where not publicly verifiable. |
| Burns et al. (2016) | `doi:10.1145/2890784` | ACM DL paywall | Metadata verified via Crossref; paired with accessible official Kubernetes Controller docs. |
| Sha (2001) | `doi:10.1109/MS.2001.936213` | IEEE Xplore paywall | Metadata verified via Crossref; fine-grained matrix cells marked `not established`. |
| Russell & Wefald (1991) | `doi:10.1016/0004-3702(91)90015-C` | ScienceDirect paywall | Metadata verified via Crossref; cited only for foundational lineage. |

---

## 7. What is not claimed

- Inventing desired-state reconciliation, MAPE-K feedback control, Simplex runtime assurance, idempotency, durable execution, privilege control, model cascading, or human-in-the-loop systems.
- That existing agent runtimes (e.g., LangGraph, Temporal-backed agents) cannot be configured with external verification, deterministic guards, or human interrupts.
- That externalized deterministic control automatically improves end-to-end task success (directly contradicted on some tasks/models by Lim et al., 2026).
- That every task admits an objective acceptance predicate or convergence measure.
- That the name "Convergence-Driven Computing" or acronym "CDC" is collision-free or established.

For the full feature-by-feature comparison matrix, strongest counter-arguments against novelty, and recommended thesis decision, see [research/novelty-analysis.md](novelty-analysis.md).
