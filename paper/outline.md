# Convergence-Driven Computing: Separating Intelligence from Control in Autonomous Software Systems

Working title; position paper v0.1. Not submitted.

## Draft abstract

Agent-based software systems often organize execution around a model session, while durable runtimes improve recovery of that execution. These mechanisms do not necessarily establish whether externally observable objectives have been achieved. We propose convergence-driven computing, an architectural framing in which a policy-governed reconciliation loop owns task state, selects bounded operations, and evaluates completion against explicit evidence. Deterministic mechanisms handle specified operations; judgment models and agent workers address uncertainty; humans retain designated authorization decisions. We describe candidate safety invariants, an external-state recovery protocol, and a software-engineering evaluation design comparing session-centric execution and state-centric control under matched faults and resource constraints. The contribution is a research hypothesis and architecture specification, not evidence of empirical superiority or a claim to have invented reconciliation.

## Outline (target: 5–8 pages before references)

1. Introduction — distinguish successful execution from achieved objectives; motivating examples and scope.
2. Background and related work — controllers, feedback control, durable workflows, agent orchestration and declarative policies. Distinguish inherited mechanisms from the proposed integration.
3. Architecture — desired state, observations, acceptance predicates, bounded intelligence, policy and authority separation.
4. Safety and failure semantics — state/session independence, uncertain writes, provenance, explicit stopping conditions, budget accounting and authorization.
5. Worked example — software change with external PR creation, verification, quota exhaustion and recovery. Label hypothetical examples and documented observations separately.
6. Evaluation methodology — matched baselines, fault injection, cost, correctness and liveness; report limitations and negative results.
7. Discussion — subjective objectives, verification cost, external consistency, dependency graphs and conditions under which an agent-centric runtime is sufficient.
8. Conclusion — the controller owns the objective; intelligence is invoked within its constraints.

## Candidate contributions

- A precise architectural distinction based on ownership of task state, completion and control authority, not on whether a system uses agents, events or workflow graphs.
- An operational model with explicit evidence, effect uncertainty, budgets and escalation.
- A reproducible evaluation protocol for comparing architectures in software-engineering tasks.

## Submission gate

Before arXiv: complete the literature review; resolve terminology and authorship; obtain owner approval for all evidence and citations; review the manuscript for originality and unsupported claims; compile a submission-ready manuscript. Include only completed results, with clear method and limitations, or identify evaluation as future work. A timestamped repository is not a substitute for peer review, publication, or proof of novelty.
