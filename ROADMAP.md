# Research roadmap

## M0 — Research seed

- [x] Define working thesis and terminology.
- [x] Document candidate architecture and invariants.
- [x] Seed position paper outline and experiment protocol.
- [x] Record initial related work and limitations.
- [ ] Complete literature and terminology review.
- [ ] Decide authorship, license and evidence policy.

## M1 — Position paper

- [ ] Write complete manuscript in LaTeX.
- [ ] Specify state, acceptance, authority and recovery semantics.
- [ ] Produce a worked example with traceable evidence or mark it illustrative.
- [ ] Review novelty and citations; distinguish hypothesis from evidence.
- [ ] Compile and review PDF; owner decides whether and when to submit to arXiv.

## M2 — Reproducible evaluation

- [ ] Build independent mock external-state oracle and fault injector.
- [ ] Implement matched baseline and reconciliation controller.
- [ ] Add budget and stop-rule enforcement.
- [ ] Freeze pilot protocol; run development trials.
- [ ] Freeze holdout protocol; run paired experiments and report failures.
- [ ] Add bounded-judgment model ablation and cost analysis.

## M3 — Reference integration

- [ ] Map candidate invariants to a real software-engineering orchestration system.
- [ ] Collect only consented, sanitized, reproducible incident fixtures.
- [ ] Test restarts, ambiguous effects, quota exhaustion and authorization.
- [ ] Publish reference artifacts and update the manuscript with measured evidence.

## Scope

This repository is the research and paper home, not a new agent framework or a replacement for an existing orchestrator. Prefer small falsifiable experiments over broad infrastructure work. Changes to the research thesis should be explicit and versioned.
