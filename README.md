# Convergence-Driven Computing

**Intelligence is an allocatable computational resource whose authority is explicitly governed.**

Convergence-Driven Computing is a proposed architecture for autonomous software systems in which an explicit desired state, independently observed actual state, and a policy-governed reconciliation loop drive work. Intelligent components may propose, execute, evaluate, or select control actions within explicitly delegated authority. Intelligence and control authority are distinct: model capability alone does not confer permission to change objectives, expand scope, exceed budgets, or establish completion without the required evidence.

This is an early research project and position-paper draft, not a claim of a new general-purpose operating system or an established computing paradigm.

## The problem

An agent-backed executor can persist sessions, retry tool calls, and respond to events. These capabilities improve execution durability, but do not by themselves establish that the external objective has been achieved. A completed session may leave a missing artifact, an unverified change, an exhausted budget, or an inconsistent external state.

We propose making reconciliation, rather than agent execution, the primary control abstraction.

## The architecture

```mermaid
flowchart TD
    D[Desired state] --> R[Reconciler]
    O[Observed state and evidence] --> R
    P[Policy, budget and authorization] --> R
    R --> C{Choose admissible action}
    C --> M[Deterministic mechanism]
    C --> J[Bounded judgment model]
    C --> A[Bounded agent execution]
    C --> H[Human decision]
    M --> V[Observe and verify]
    J --> V
    A --> V
    H --> V
    V --> O
```

The loop can converge, remain pending, block for authorization, or terminate with an explicit failure. Convergence is conditional on the objective being attainable and the evidence being sufficient.

## Principles

- **State over session:** durable task state is independent of any model session.
- **Evidence over assertion:** completion is established by specified acceptance predicates, not an agent's verbal report.
- **Reconciliation over blind replay:** after interruption, inspect external state and reconcile uncertain effects before retrying.
- **Policy over prompt:** enforce permissions, resource limits, scope and stopping rules independently of the model's self-assessment or instructions alone.
- **Governed intelligence on demand:** allocate deterministic mechanisms, bounded model judgment, agent execution, and human decisions according to uncertainty, cost and policy-designated risk. Models may participate in control decisions, but delegation does not grant unilateral authority to expand their own permissions.
- **Bounded failure:** a task may explicitly block or fail; the controller must not manufacture success or spend indefinitely.

Events and durable execution remain useful implementation mechanisms. These categories are not mutually exclusive; a system can be event-driven and convergence-driven simultaneously.

## Research questions

1. Can state-centric control reduce false completion and repeated external side effects under injected faults?
2. Can explicit budgets and independent stopping rules reduce wasted model work without sacrificing legitimate completion?
3. When can small judgment models replace more expensive agent invocations safely?
4. What overhead and observability requirements does reconciliation introduce?

## Repository map

- [Architecture and invariants](docs/architecture.md)
- [Position paper outline](paper/outline.md)
- [Evaluation protocol](research/evaluation.md)
- [Related work and novelty boundaries](research/related-work.md)
- [Research roadmap](ROADMAP.md)

## Status

Research seed, December 2026. The proposed architecture and hypotheses are not yet validated by controlled experiments. Prior software engineering experience motivates the questions, but does not establish comparative results. No arXiv submission has been made.

Only public, non-sensitive evidence and synthetic or appropriately sanitized fixtures belong in this repository. Licensing and paper authorship are to be decided explicitly before release of the relevant artifacts.
