# Architecture v0.1

Status: proposed specification; not a verified implementation.

## Model

For a task, let D denote a versioned desired-state specification, O the latest observed state (including evidence provenance and freshness), P the policy and authorization configuration, and B the remaining resource budget. A durable controller selects an admissible action based on (D, O, P, B, history). Intelligence is an allocatable computational resource whose authority is explicitly governed. A model may propose actions, assess evidence, or select transitions under delegated authority; it cannot unilaterally grant itself permissions, revise the objective, exceed its budget, or bypass the required completion criteria. The controller is a logical role, not a requirement that all control decisions be deterministic or model-free.

The acceptance predicate A(D, O) is three-valued: satisfied, unsatisfied, or unknown. Unknown is not success. Subjective objectives may require a bounded evaluator or human attestation; verification is not automatically objective just because it is encoded in software.

## Control loop

```text
reconcile(task):
    acquire task lease and fencing token
    observe external state and persist evidence
    if acceptance predicate is satisfied with valid evidence:
        record verified completion for this objective revision
        return
    if an unresolved effect cannot be safely observed or retried:
        block for reconciliation or authorized intervention
        return
    if deadline, budget, or retry policy forbids further action:
        record explicit blocked or failed outcome
        return
    choose next operation or request bounded model judgment
    validate operation against scope, permissions and budget
    persist action intent and reserve resources before dispatch
    dispatch with idempotency key where supported
    record outcome or uncertain effect
    schedule re-observation
```

A lease alone cannot protect an external service that ignores fencing. External effects need conditional writes, idempotency, independent observation, compensation, or a deliberate human gate. No universal exactly-once guarantee is claimed.

## Separation of roles

| Role | Responsibility | Authority |
| --- | --- | --- |
| Observer | Collect external facts and provenance | Read |
| Controller | Choose policy-permitted transitions; may use governed model decisions | Authorized state transition |
| Mechanism | Execute a specified deterministic operation | Scoped write |
| Judgment model | Classify uncertainty, evaluate evidence, or select a bounded next step | Advisory or explicitly delegated decision |
| Agent worker | Perform bounded open-ended work | Delegated capability |
| Human | Approve designated risks, revise intent, resolve ambiguity | Explicit authorization |

Roles describe authority boundaries, not fixed implementation types. A model may implement part of the controller or delegate to subagents where policy permits. Delegated decisions must remain subject to independently enforced scope, budget, authorization and acceptance requirements; a model's self-assertion cannot waive them. The current reference design retains a durable controller and programmatic enforcement of explicit constraints. Record decisions, inputs, policy and evidence for audit and replay where feasible; model outputs and external systems are not assumed deterministic.

## Candidate invariants

- I1: A session exit is not sufficient evidence of completion.
- I2: A completion record identifies the desired-state revision and supporting evidence.
- I3: No dispatch occurs without a policy decision, action identity and applicable resource reservation.
- I4: An ambiguous external write is not blindly retried.
- I5: Restarting or replacing a worker does not erase task state, spent budget or unresolved effects.
- I6: Scope expansion and policy-designated risks require explicit authorization.
- I7: Lack of progress triggers bounded escalation, blocking or termination.

Each invariant needs a testable interpretation in the reference implementation. Evidence can be stale or incorrect; enforce freshness, provenance and revision checks.

## Convergence and limitations

Convergence means that the specified acceptance predicate is satisfied under the current observation and objective revision. It does not imply monotonically improving progress, global optimization, a permanently stable external world, or guaranteed liveness. Objectives may be infeasible or underspecified; observations may be incomplete; actions may interfere. Finite budgets and explicit blocked/failed states bound exposure rather than guarantee success.

For continuously maintained objectives, a later external drift can reopen reconciliation. For finite tasks, record verified completion and define an explicit policy for reopening.

## Example: software change

Desired state: a change satisfying scoped requirements, required checks and a review policy exists as a pull request. Human approval is a separate gate if required.

Observed state: commit SHA, remote branch, PR identity, CI results and review evidence. A worker's natural-language success message is advisory. If PR creation times out, query the remote state before retrying. If the model exits without a PR, the controller sees an unsatisfied objective and may allocate a new bounded attempt. If a model quota is exhausted, the task can defer or use an authorized replacement. None of these events alone establish completion.

This is an illustrative design scenario, not a reported empirical result.
