# Related work and novelty boundaries

Initial reading list, December 2026. Not a systematic literature review. Entries below are starting points; paper abstracts and project documentation are not substitutes for implementation audits or full-paper comparison.

| Work | Relevance |
| --- | --- |
| [Kubernetes controllers](https://kubernetes.io/docs/concepts/architecture/controller/) | Desired/current-state reconciliation is an established control-plane pattern. |
| [Temporal durable execution](https://docs.temporal.io/durable-execution) and [Activity definition](https://docs.temporal.io/activity-definition) | Durable history, replay, retries and activity idempotency are established mechanisms. Durable workflows can also implement reconciliation. |
| [Credo: Declarative Control of LLM Pipelines via Beliefs and Policies](https://arxiv.org/abs/2604.14401) | Directly adjacent work on declarative semantic state and policy-governed model execution; compare state ownership and verification. |
| [Towards a Declarative Agentic Layer for Intelligent Agents in MCP-Based Server Ecosystems](https://arxiv.org/abs/2601.17435) | Adjacent declarative agent architectures and reproducibility; inspect differences in authority and acceptance semantics. |
| [Declarative Skills for AI Agents in Knowledge-Grounded Tool-Use Workflows](https://arxiv.org/abs/2606.06923) | Candidate comparison of model-directed and programmatically structured execution. |
| [pi-durable-bot](https://github.com/Crokily/pi-durable-bot) | Candidate engineering survey for persistent agent execution and wake-up judgment; specific implementation claims require source inspection. |

Further search: autonomic computing and MAPE-K, feedback control, self-adaptive systems, declarative workflow orchestration, agent control planes, policy enforcement, verifiable agent execution, bounded rationality and runtime assurance.

## What is not claimed

- Inventing desired-state reconciliation, feedback control, idempotency, durable execution, or human-in-the-loop systems.
- That agent runtimes cannot support external verification or deterministic control.
- That every task admits an objective acceptance predicate or convergence measure.
- That the term Convergence-Driven Computing is unique or a formally established paradigm.

The proposed focus is their integration into a state-centric architecture for fallible, resource-constrained intelligence, plus a comparative test protocol. Whether that integration is novel relative to prior work remains open.

## Review procedure

For each candidate work, record publication/version date, scope, source URL, actual control loop, authority over state and acceptance, recovery semantics, model budget treatment, evaluation and limitations. Separate reported claims from independently verified findings. Include close competitors and counterexamples; revise or narrow the thesis if existing work already establishes it.
