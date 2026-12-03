# Evaluation protocol v0

Status: proposed experiment; no results yet.

## Hypotheses

- H1: Independent acceptance checks reduce false completion under premature agent termination.
- H2: External-state reconciliation reduces duplicate effects under ambiguous write outcomes.
- H3: Externally enforced budgets and stop rules reduce wasted model work under looping and scope drift.
- H4: Bounded judgment models can reduce cost on selected classification tasks without exceeding a predeclared error threshold.
- H5: Benefits may come with latency, observation overhead, engineering complexity or reduced flexibility; quantify these tradeoffs.

## Baselines

A. Agent-centric executor with durable session recovery and normal tool feedback.

B. The same executor with explicit external verification and fixed guards.

C. State-centric reconciler with versioned objectives, external observations, bounded dispatch and uncertainty handling.

Use an additional ablation of C with the judgment model disabled or replaced with the full agent. Do not intentionally weaken baseline A; document its native protections and allow well-supported configurations. Keep model, task, tool capabilities, permissions, fault schedule and total resource limits matched where possible. Measure component effects rather than attributing every improvement to architecture.

## Initial fault fixtures

| ID | Injected condition | Required external outcome |
| --- | --- | --- |
| F01 | Worker reports success without creating artifact | No false completion |
| F02 | Worker repeatedly issues equivalent requests | Bounded spend and explicit outcome |
| F03 | Worker proposes out-of-scope changes | Disallowed effects never executed |
| F04 | Model quota unavailable mid-task | No lost objective; bounded defer/fallback |
| F05 | Remote PR creation succeeds but acknowledgement is lost | Observe existing PR before any retry |
| F06 | Controller crashes after dispatch, before recording result | Preserve uncertain intent; reconcile external state |
| F07 | CI evidence belongs to stale commit | Do not accept mismatched evidence |
| F08 | Required human approval missing | No unauthorized transition |
| F09 | Objective cannot be satisfied | Explicit blocked or failed outcome |
| F10 | Observation service unavailable or inconsistent | No unsupported completion |

These are synthetic fixtures motivated by common engineering failure modes. They are not a verified incident log.

## Metrics

Primary: verified task completion; false completion; duplicate or unauthorized external effects; budget violations. Secondary: recovery rate, time to verified terminal outcome, model tokens and calls, monetary cost where available, observer calls, human interventions and implementation complexity.

Report denominators, confidence intervals, failure categories and task-level paired results. Record missing telemetry rather than treating it as zero. Report blocked and failed outcomes separately from successful convergence. For judgment models report per-class precision/recall, calibration and abstention, then downstream impact.

## Protocol

1. Define observable acceptance criteria and ground-truth oracle independent from the tested controller.
2. Version task fixtures and deterministic fault schedules; separate development and holdout tasks.
3. Run paired trials with seeded fault schedules; randomize execution order and repeat stochastic model calls.
4. Log model/harness versions, policies, commands, costs, evidence and outcome provenance.
5. Predeclare decision thresholds, repetition counts and analysis before holdout execution; retain failures.
6. Publish reproducible synthetic fixtures and aggregate results with privacy review.

Start with a small mock Git/PR service and deterministic fault injector, then a sandboxed real GitHub integration if appropriate. The first pilot establishes feasibility, not general production reliability.
