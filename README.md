# Agentic ML Engineer (F31)

A multi-agent reference implementation for reproducible machine-learning engineering from problem framing and data readiness through model strategy, evaluation, reproducibility review, and deployment handoff.

F31 is designed as an engineering reference for teams that want to study or build an inspectable ML workflow in which specialist agents have distinct responsibilities, deterministic tools handle operations that should not depend on free-form generation, evidence is retained across stages, and release remains behind an explicit human gate.

It is decision-support and workflow software. It does not autonomously deploy models, approve production releases, certify safety or fairness, determine regulatory compliance, or replace accountable ML engineers, data scientists, security teams, domain experts, privacy professionals, model-risk reviewers, or system owners.

## What the system does

A reliable ML system is more than a trained model. Before deployment, a team must know whether the problem is framed correctly, the data are fit for purpose, the split is valid, leakage has been considered, the selected model matches the operating constraints, metrics are meaningful, failure modes are understood, the experiment can be reproduced, and the receiving production team has enough evidence to operate the model safely.

F31 decomposes that lifecycle into five specialist agents:

```text
ML case + dataset evidence
          |
          v
 Data Assessment Agent
          |
          v
Modeling Strategy Agent
          |
          v
    Evaluation Agent
          |
          v
Reproducibility Auditor
          |
          v
Deployment Handoff Agent
          |
          v
 fail-closed human gate
          |
          v
reviewed deployment handoff
```

The workflow is evidence-oriented. Each stage adds a different engineering judgment rather than asking one general-purpose agent to produce a complete ML recommendation in a single step.

## Repository architecture

The repository exposes the major capability layers directly:

```text
src/
├── agents/          executable ML specialist agents
├── tools/           deterministic inspection and build helpers
├── skills/          reusable ML engineering procedures
├── memory/          experiment memory abstraction
├── schemas/         canonical evidence contracts
├── prompts/         engineering principles
├── config/          reference configuration
├── safety/          release and handoff policy
├── observability/   trace summaries
├── state.py         shared run state
├── gates.py         fail-closed human handoff gate
├── orchestrator.py  multi-agent coordinator
├── system.py        public API
└── run.py           offline CLI example
```

The repository also includes top-level `AGENTS/`, `SKILLS/`, and `TOOLS/` reference modules, architecture documentation, examples, benchmarks, evaluation code, CI, security guidance, contribution guidance, and citation metadata.

## Agents and responsibilities

| Agent | Responsibility | Core engineering question |
|---|---|---|
| Data Assessment Agent | Assess dataset readiness, quality, split strategy, leakage risk, and evidence gaps | Is the available data suitable for the intended ML problem? |
| Modeling Strategy Agent | Select and justify a modeling approach under stated constraints | What model family and development strategy fit the task and operating environment? |
| Evaluation Agent | Review metrics, errors, validation evidence, and limitations | Does the evidence demonstrate useful performance on the right problem? |
| Reproducibility Auditor | Check whether the experiment and artifacts can be reproduced | Can another engineer recreate the result from recorded data, code, configuration, and artifacts? |
| Deployment Handoff Agent | Assemble deployment-readiness evidence and unresolved requirements | What must the receiving production team know before release? |

The orchestrator coordinates these agents but does not erase their boundaries. A deployment recommendation should remain traceable to data assessment, modeling assumptions, evaluation results, and reproducibility evidence.

## Skills layer

Reusable ML procedures are separated from agent identity under `SKILLS/`:

```text
SKILLS/
├── problem_framing.py
├── leakage_analysis.py
├── model_selection.py
├── error_analysis.py
└── deployment_readiness.py
```

### Problem framing

Defines the prediction or decision problem before model selection. A sound framing should identify the target, unit of prediction, intended user or downstream system, decision horizon, available features at inference time, unacceptable failure modes, and success criteria.

### Leakage analysis

Examines whether training or evaluation information would be unavailable at the real prediction point. Leakage can make an apparently strong model unusable, so it should be treated as a release-blocking concern when unresolved.

### Model selection

Supports explicit comparison of candidate modeling strategies. Selection should consider not only headline accuracy but also data volume, latency, interpretability, calibration, maintainability, cost, robustness, and deployment constraints.

### Error analysis

Encourages examination of where the model fails rather than relying on an aggregate score alone. Useful analysis can include class or subgroup performance, high-cost errors, edge cases, calibration, temporal degradation, and uncertainty.

### Deployment readiness

Translates experimental evidence into a handoff checklist. It does not authorize production deployment; it identifies what has been established and what remains unresolved.

## Tools layer

F31 includes deterministic utilities under `TOOLS/`:

```text
TOOLS/
├── dataset_profiler.py
├── split_validator.py
├── metric_calculator.py
├── artifact_hasher.py
└── model_card_builder.py
```

These tools demonstrate an important design principle: operations that can be calculated or validated deterministically should not be delegated entirely to language-model judgment.

### Dataset profiler

Provides structured inspection of dataset characteristics. Production versions can extend this with schema validation, missingness analysis, drift statistics, label distributions, duplicate detection, outlier summaries, and privacy-sensitive field detection.

### Split validator

Checks properties of train, validation, and test partitions. Extend it for temporal splits, entity-level separation, group-aware splits, leakage constraints, and domain-specific partition rules.

### Metric calculator

Keeps metric computation deterministic and separate from narrative interpretation. Production implementations should version metric definitions and make averaging, thresholds, confidence intervals, and denominators explicit.

### Artifact hasher

Supports reproducibility by fingerprinting artifacts. Hashes are useful for identifying the exact dataset, configuration, model, or report used in a run.

### Model card builder

Provides a structured place to assemble intended use, evidence, limitations, risk notes, and handoff information. A model card is documentation, not a safety certification.

## End-to-end workflow

A typical F31 run follows this sequence:

1. Load an ML case and its available dataset or dataset evidence.
2. Frame the prediction problem and intended operational use.
3. Profile the data and identify missing, weak, or suspicious evidence.
4. Validate the proposed data split and examine leakage risk.
5. Select a modeling strategy appropriate to the task and constraints.
6. Evaluate the supplied model evidence using deterministic metrics where possible.
7. Perform error and limitation analysis.
8. Audit reproducibility across data, configuration, code, and artifacts.
9. Build deployment-handoff documentation and a model-card-style record.
10. Apply the fail-closed handoff gate.
11. Require an accountable human to decide whether the evidence is sufficient for the next lifecycle stage.

A successful analytical run does not automatically mean the model is production-ready.

## Quick start

Run the included offline example:

```bash
python -m src.run --example
```

Run the tests with:

```bash
pytest -q
```

The example case is available at:

```text
examples/ml_case.json
```

Project configuration and dependencies are defined in `pyproject.toml`.

The offline path is useful for architecture study, demonstrations, deterministic testing, and development without requiring an external model service.

## Input model

An ML case should make the engineering problem explicit. Depending on the application, useful inputs include:

- problem statement
- prediction target
- intended use
- prohibited or out-of-scope uses
- unit of prediction
- feature availability
- dataset description
- label definition
- sample counts
- split strategy
- temporal boundaries
- evaluation metrics
- baseline performance
- candidate model evidence
- latency and compute constraints
- privacy or security constraints
- known failure modes
- source and artifact identifiers

Production deployments should enforce canonical schemas rather than relying on loosely structured narrative input.

## Data readiness

Data assessment should answer more than whether a file exists. Relevant questions include:

- Is the target defined consistently?
- Are labels trustworthy?
- Is the sample representative of intended use?
- Are important populations or operating conditions missing?
- Are features actually available at inference time?
- Are train and test entities appropriately separated?
- Does time ordering matter?
- Are duplicates or near-duplicates present across splits?
- Are missing values meaningful or systematic?
- Could data collection encode future information?
- Are privacy, consent, licensing, or retention constraints understood?

Unresolved data problems should propagate forward as explicit evidence gaps rather than disappearing from later recommendations.

## Leakage and split integrity

Leakage is a first-class concern in F31. Examples include future information in historical features, repeated entities across partitions, preprocessing fitted on the full dataset, target-derived variables, and test-set reuse during model selection.

A strong production extension should encode split invariants deterministically and fail the release gate when critical leakage checks cannot be satisfied.

## Modeling strategy

The Modeling Strategy Agent should explain why a model family fits the problem rather than selecting the most complex available technique.

Selection criteria can include:

- baseline performance
- sample size
- feature type
- interpretability
- calibration
- latency
- throughput
- memory and compute budget
- training cost
- retraining frequency
- robustness
- maintainability
- licensing
- serving environment

A simpler model with stable evidence may be preferable to a more accurate model whose operational behavior is poorly understood.

## Evaluation discipline

Evaluation should connect metrics to the real decision or product behavior. Aggregate accuracy alone is rarely sufficient.

Depending on the task, review:

- baseline comparison
- precision and recall tradeoffs
- ROC or PR behavior
- calibration
- threshold selection
- class imbalance
- subgroup performance
- confidence intervals
- cost-weighted errors
- temporal performance
- robustness to distribution shift
- uncertainty
- out-of-distribution behavior
- operational latency and resource use

The Evaluation Agent should distinguish measured evidence from interpretation and should not invent unreported metrics.

## Reproducibility

A result should be reproducible from recorded artifacts. At minimum, a mature implementation should track:

- dataset version or fingerprint
- split definition
- preprocessing configuration
- feature definitions
- code revision
- dependency versions
- random seeds where relevant
- training configuration
- model artifact hash
- evaluation configuration
- metric definitions
- environment information

`TOOLS/artifact_hasher.py` demonstrates the artifact-fingerprinting layer, while the Reproducibility Auditor is responsible for surfacing missing evidence.

## Shared state and memory

`src/state.py` and the memory abstraction support structured information flow between agents. Downstream agents can consume prior evidence without requiring every role to recompute or reinterpret the entire case.

Production memory should be scoped by project, experiment, dataset, model version, and deployment candidate. It should preserve superseded evidence so reviewers can understand how a recommendation changed over time.

## Canonical schemas

The `src/schemas/` layer defines contracts between stages. This is important for multi-agent engineering because free-form text alone makes automated validation and regression testing difficult.

When extending F31, prefer typed or validated artifacts for dataset assessments, model strategies, metric results, reproducibility evidence, risk findings, and handoff decisions.

## Safety policy and fail-closed gate

The repository includes `src/safety/` and `src/gates.py` so release behavior is an explicit architectural concern.

A fail-closed gate means missing critical evidence should block handoff rather than be interpreted as implicit approval.

Examples of release-blocking conditions can include:

- unresolved target or problem definition
- invalid or unexplained data split
- suspected leakage
- missing evaluation evidence
- unacceptable critical-error behavior
- absent reproducibility information
- unreviewed privacy or security requirements
- missing domain validation
- unsupported deployment assumptions

The gate is decision-support infrastructure. Final authority remains with the responsible humans and the organization's actual release process.

## Deployment handoff

The Deployment Handoff Agent should package evidence for the production team rather than directly deploy the model.

A useful handoff can include:

- model identity and version
- intended and prohibited uses
- required inputs and outputs
- preprocessing contract
- evaluation summary
- known limitations
- threshold or calibration information
- resource requirements
- dependency versions
- security and privacy considerations
- monitoring requirements
- rollback expectations
- retraining assumptions
- unresolved risks
- reviewer status

Production deployment should occur through authenticated CI/CD, MLOps, change-management, and infrastructure controls outside autonomous agent authority.

## Human authority and escalation

F31 must not autonomously:

- deploy a model to production
- promote a model between environments
- change production thresholds
- alter live feature pipelines
- approve privacy or security risk
- certify fairness, safety, or regulatory compliance
- approve use in a high-impact decision system
- suppress known evaluation failures
- replace domain validation
- declare a model production-ready when required evidence is missing

Escalate to qualified reviewers when the model affects safety, health, employment, finance, credit, insurance, education, legal rights, critical infrastructure, sensitive personal data, or other consequential domains.

## Observability

The observability layer should make the multi-agent workflow inspectable. Useful trace fields include:

- run and experiment identifiers
- agent execution order
- input and schema versions
- tool calls
- artifact hashes
- model and configuration versions
- evidence gaps
- gate results
- failures and retries
- reviewer actions
- final handoff decision

Observability should help answer not only what the final recommendation was, but which stage produced the evidence behind it.

## Benchmarks and evaluation

F31 includes benchmark and evaluator components under:

```text
benchmarks/
evals/evaluator.py
```

Evaluation should cover the behavior of the system, not just the fluency of its text. Useful dimensions include:

- problem-framing completeness
- data-quality issue detection
- leakage detection
- split-validation accuracy
- metric fidelity
- error-analysis quality
- unsupported-claim rate
- reproducibility-gap detection
- deployment-readiness accuracy
- fail-closed gate behavior

Strong benchmark cases should include intentionally flawed ML projects: leakage, mislabeled targets, temporal split errors, misleading aggregate metrics, missing artifact versions, subgroup failures, and incomplete deployment assumptions.

## Failure behavior

The system should represent uncertainty and missing evidence explicitly. Useful states include:

```text
PROBLEM DEFINITION INCOMPLETE
DATA NOT READY
SPLIT INVALID
LEAKAGE REVIEW REQUIRED
EVALUATION INSUFFICIENT
REPRODUCIBILITY GAP
DEPLOYMENT REQUIREMENT MISSING
HUMAN REVIEW REQUIRED
```

The system should never manufacture a metric, dataset property, validation result, model artifact, or approval to complete the workflow.

## CI and engineering quality

The repository includes GitHub Actions under `.github/workflows/tests.yml` and project configuration in `pyproject.toml`.

When extending F31, CI should cover:

- import and syntax integrity
- deterministic tool tests
- schema validation
- agent contract tests
- orchestration tests
- gate and safety-policy tests
- benchmark regression cases
- evaluator checks

For production systems, add dependency scanning, secrets scanning, artifact integrity checks, environment-specific integration tests, and deployment-policy enforcement as appropriate.

## Extending F31

Common extensions include:

- automated data validation
- feature-store integration
- experiment-tracker integration
- model registry integration
- bias and subgroup evaluation
- drift analysis
- adversarial or robustness testing
- explainability analysis
- cost and latency benchmarking
- privacy review workflows
- security review workflows
- domain-specific validation agents
- monitoring-plan generation
- retraining-policy management
- model-risk governance

New agents should have narrow responsibilities, explicit contracts, minimum required tool permissions, and a clear escalation path. Deterministic calculations should remain deterministic wherever practical.

## Example use cases

F31 can serve as a reference architecture for:

- tabular ML development
- classification and regression review
- forecasting workflows
- model-selection studies
- ML experiment audits
- deployment-readiness reviews
- MLOps handoff preparation
- model-risk review
- teaching reproducible ML engineering
- studying multi-agent decomposition for ML systems

Domain-specific applications should add the corresponding validation and governance requirements rather than treating the generic reference workflow as sufficient.

## Repository map

```text
.github/workflows/tests.yml
AGENTS/
SKILLS/
TOOLS/
benchmarks/
docs/
evals/
examples/ml_case.json
src/
├── agents/
├── config/
├── memory/
├── observability/
├── prompts/
├── safety/
├── schemas/
├── skills/
├── tools/
├── gates.py
├── orchestrator.py
├── run.py
├── state.py
└── system.py
CHANGELOG.md
CITATION.cff
CODE_OF_CONDUCT.md
CONTRIBUTING.md
LICENSE
README.md
SECURITY.md
pyproject.toml
```

See `docs/ARCHITECTURE.md` and `docs/AGENTS_TOOLS_SKILLS.md` for additional implementation-level documentation.

## Design principles

1. Frame the ML problem before choosing the model.
2. Treat data readiness and leakage as first-class engineering concerns.
3. Use specialist agents with inspectable responsibilities.
4. Use deterministic tools for deterministic calculations and validation.
5. Preserve evidence and artifact provenance across the lifecycle.
6. Evaluate errors and limitations, not only aggregate performance.
7. Make reproducibility a release requirement.
8. Separate experimental success from production authorization.
9. Fail closed when critical deployment evidence is missing.
10. Keep consequential deployment authority with accountable humans.

## Maturity

**Reference implementation.** Production readiness requires representative data, domain validation, privacy and security review, operational testing, monitoring, integration with controlled ML infrastructure, and accountable human approval.

## Citation and reuse

The repository includes `CITATION.cff` to support academic and technical citation. It is MIT licensed and may be studied, adapted, and extended subject to the license terms.

## AI Engineering Handbook Series

Companion books by Mahsa Keikha:

- https://a.co/d/0cbZnSMi
- https://a.co/d/07HnRY7H

## Responsible use

Use F31 as an ML engineering workflow and multi-agent architecture reference. Validate data, metrics, model behavior, operational assumptions, and domain-specific risks independently. Production deployment and consequential use remain the responsibility of authorized humans operating under the organization's engineering, security, privacy, risk, and release processes.