# Convergence-Driven Computing: Governing Intelligence for Verifiable Convergence in Autonomous Software Systems

Working title; position paper v0.1. Not submitted.

## Draft abstract

Long-running, side-effecting agentic workflows face a reliability problem: successful execution does not necessarily establish that an external objective has been achieved. Durable execution improves recovery of computational progress but does not by itself establish external acceptance. We propose Convergence-Driven Computing (CDC), an architectural approach that treats intelligence as an allocatable computational resource whose authority is explicitly governed. A durable reconciliation loop maintains versioned objectives, observations with provenance and freshness, acceptance criteria, resource budgets, and authorization constraints. Intelligent components may reason, act, evaluate evidence, or participate in control decisions under delegated authority; their capability does not itself confer permission to alter objectives, expand scope, or bypass acceptance. The proposed architecture distinguishes execution progress from verified convergence and recognizes limits imposed by incomplete observability and discoverability. Building on established reconciliation, durable execution, autonomic computing, and runtime assurance mechanisms, we propose matched fault-injection experiments for software-engineering workflows to assess false completion, ambiguous external effects, resource exhaustion, and interruption recovery. Our hypothesis is that state-centric, explicitly governed control can improve operational reliability without unacceptable degradation in verified task completion, latency, or cost. This is a proposed architecture and evaluation design; no empirical superiority or new computing paradigm is claimed.

## Outline (target: 5–8 pages before references)

1. Introduction — distinguish successful execution from achieved objectives; motivating examples and scope.
2. Background and related work — controllers, feedback control, durable workflows, agent orchestration and declarative policies. Distinguish inherited mechanisms from the proposed integration.
3. Architecture — desired state, observations, acceptance predicates, allocatable intelligence, explicit delegation and enforceable authority boundaries; distinguish logical control roles from deterministic or model-based implementations.
4. Safety and failure semantics — state/session independence, uncertain writes, provenance, explicit stopping conditions, budget accounting and authorization.
5. Worked example — software change with external PR creation, verification, quota exhaustion and recovery. Label hypothetical examples and documented observations separately.
6. Evaluation methodology — matched baselines, fault injection, cost, correctness and liveness; report limitations and negative results.
7. Discussion — subjective objectives, verification cost, external consistency, dependency graphs and conditions under which an agent-centric runtime is sufficient.
8. Conclusion — govern intelligence and control authority in service of evidence-based convergence under explicit resource and authorization constraints.

## Candidate contributions

- An architectural distinction based on ownership of task state, completion criteria and explicitly delegated control authority, independent of whether a system uses deterministic controllers, model-based controllers, events or workflow graphs.
- An operational model with explicit evidence, effect uncertainty, budgets and escalation.
- A reproducible evaluation protocol for comparing architectures in software-engineering tasks.

## Submission gate

Before arXiv: complete the literature review; resolve terminology and authorship; obtain owner approval for all evidence and citations; review the manuscript for originality and unsupported claims; compile a submission-ready manuscript. Include only completed results, with clear method and limitations, or identify evaluation as future work. A timestamped repository is not a substitute for peer review, publication, or proof of novelty.
