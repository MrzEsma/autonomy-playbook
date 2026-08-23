# Autonomy Kernel v0.1

Status: design extraction, not an implementation specification
Evidence base: B-Chat `origin/master` at `6294ef41216aa4b8e15fb273ae3c9d22af354d0f`, inspected 2026-08-15

## 1. Executive Summary

Autonomy Kernel v0.1 is the smallest set of reusable contracts needed to help an
agent move a software project from safe, human-initiated work toward measured,
event-driven improvement. It is a protocol, not a new agent framework. It does
not prescribe a language, source-control host, observability vendor, deployment
platform, model, or agent runtime.

The extraction from B-Chat is asymmetric:

- B-Chat strongly supports the right half of the loop: scoped work, isolated
  execution, tests, review, release gates, production observation, recovery,
  handoff, current-truth knowledge, and cross-session continuity.
- It partially supports diagnosis and evaluation through focused Skills and
  operator tools.
- It has many real-world sensors, but no repository-owned protocol that
  routinely freezes their observations, turns them into deduplicated Problem
  Briefs, compares candidates, or evaluates discovery without hindsight.

The smallest useful kernel therefore standardizes nine durable artifacts and
their transitions: `Project Assessment`, `Observation`, `Problem Brief`,
`Priority Decision`, `Investigation Record`, `Action Contract`, `Evaluation
Record`, four distinct continuity stores, and `Capability Gap / Improvement
Experiment`. A project adapter supplies the concrete sensors, objectives,
commands, evaluators, permissions, and production interfaces.

B-Chat is currently at **Level 3: Long-running continuity**. It has evidence for
Levels 1–3, plus isolated ingredients of Levels 4 and 5, but not the closed
loops required to award those levels. Its current single bottleneck is the lack
of a blind, time-indexed, reproducible observation record from which problem
discovery can be evaluated. The smallest next experiment is a 30-day,
read-only Problem Discovery Shadow; it must not create backlog items, tasks,
production writes, messages, or deployments.

Normative design principles:

1. Do not build a giant autonomous framework prematurely.
2. Prefer protocols and contracts over implementation.
3. Prefer evidence over claims.
4. Backlog is a derived artifact, not the source of truth.
5. Problem discovery is different from task execution.
6. Observation is different from diagnosis.
7. Evaluation must be independent where practical.
8. Failure should produce learning, not just retry.
9. Capability gaps should trigger system improvement.
10. Human involvement should decrease only when evidence supports it.
11. Project-specific details belong behind adapter boundaries.
12. Every autonomy improvement should itself be evaluated.
13. The system should optimize for real-world outcomes, not agent activity.

## 2. What B-Chat Already Has

The following inventory distinguishes implemented capability from aspiration.

| Area | Repository evidence | What exists | Limit |
| --- | --- | --- | --- |
| Agent instructions | `AGENTS.md`; `.agents/START_HERE.md`; `.agents/PLAYBOOK.md`; `.agents/skills/bchat-task-workflow/SKILL.md` | A fail-closed operating procedure covering intake, context, isolation, claims, tests, review, release, knowledge, and authority. | It begins after a user or operator supplies work; it is not a problem-discovery loop. |
| Repository context | `DOMAIN_GUIDE.md`; `CODEBASE_GUIDE.md` | Separate living sources for current non-technical and technical truth, with evidence and revalidation rules. | This is B-Chat’s current truth, not a generic project-assessment schema. |
| Project/task state | `.agents/TASK_TEMPLATE.md`; `.agents/tasks/*.md`; `scripts/validate_task_card.py:validate_task_card` | Durable task identity, base, workspace, status, goal, success signals, scope, assumptions, risks, authority, checks, knowledge delta, and handoff. | The template is an action contract, not a Problem Brief. It has no standard observation, diagnosis, hypothesis, priority, or evaluation-result fields. A scan of the 104 cards at the evidence SHA found zero `priority:` fields and zero `## Diagnosis` or `## Hypothesis` sections. |
| Workspace isolation | `.agents/start-task.sh`; `.agents/new-task.sh` | Fresh `origin/master` base, one branch and worktree per task, task metadata creation, and hook setup. | Git and the exact branch naming scheme are implementation choices, not kernel requirements. |
| Ownership | `.agents/claim-files.sh`; `.agents/status.sh`; `tests/test_agent_claims.py` | Cross-worktree file claims with collision detection and an authoritative task/worktree check. | File-level claims do not express semantic ownership or capacity. |
| Planning and execution | Task-card `Goal`, `Success Signal`, `Scope`, `Out of Scope`, `Assumptions`, and `Risk and Authority`; `.agents/PLAYBOOK.md` | The agent can infer a bounded contract and carry a human-supplied problem through implementation. | Diagnosis and hypothesis are usually embedded in prose rather than typed, separately reviewable artifacts. |
| Verification | `Makefile`; `scripts/check.sh`; `scripts/run_tests_local.sh`; focused and integration tests under `tests/` | Risk-based focused tests, deterministic repository gates, isolated local execution, migration/schema checks, compatibility proofs, and build gates. | Test selection and commands are B-Chat adapters. Passing checks does not establish a real-world outcome. |
| Review and handoff | `scripts/ship_changes.sh`; `scripts/stage_task_changes.py`; `.githooks/pre-commit`; `.githooks/pre-push` | Scoped staging, fresh-base enforcement, exact-commit validation, review-branch push, MR creation, and recorded handoff. | Review is optimized for code/task delivery, not independent evaluation of every business outcome. |
| Release | `PRODUCTION_RUNBOOK.md`; `scripts/watch_production_rollout.py`; `scripts/watch_production_rollout.sh`; `tests/test_production_rollout.py` | Explicit production authority, pre-release baseline, immutable image binding, replacement identity, readiness, logs, safe behavior check, Sentry comparison, and rollback. | Titan, Kubernetes, Sentry, workload names, and rollout timings are project-specific. |
| Recovery | `.agents/RECOVERY.md`; `.agents/generate-recovery-report.sh`; `.agents/create-recovery-tasks.sh` | Dirty-tree/stash snapshots, overlap reports, bounded extraction tasks, and no blind merging. | This recovers repository work; it is not a generic failure-diagnosis record for the autonomy loop. |
| Continuity | `.agents/agent_memory.py:Initiative`, `MemoryEvent`, `ContextEntry`, `validated_index`, `record_task`; remote branch `ST-20260808_agent_memory` | Exact-SHA memory selection, one living dossier per topic, immutable lifecycle events, deterministic index, secret-shape checks, and fail-closed freshness validation. | The ledger stores redacted continuation context. It deliberately does not replace current truth, raw evidence, or task state. |
| Runtime journals | `database/migrations/20260725010000_message_reliability_journal.sql`; `src/message_processing/domain/outcomes.py`; `src/message_processing/adapters/postgres_intake.py`; `src/message_processing/adapters/postgres_delivery_journal.py` | Durable intake, processing, delivery, handoff, retry, and recovery states with stable reasons. | These are B-Chat runtime signals; there is no generic observation envelope or candidate generator over them. |
| Error and health sensors | `src/app.py:before_send`; `src/repository/monitoring/health_scheduler.py:HealthScheduler`; `src/repository/monitoring/health_checker.py:HealthChecker._handle_failure`; `src/repository/monitoring/health_check_enums.py` | Sentry capture, periodic dependency/behavior checks, coded alerts, and Bale notification with cooldown. | The current path is sensor to alert to human. It does not persist a deduplicated Problem Brief or a discovery-evaluation corpus. |
| Product/operational signals | `src/repository/llm_usage_logger.py:arun_with_usage`; `tool_calls`, `output_logs`, `bchat_vendor_nps_responses`, assisted-purchase and value-report paths described in `CODEBASE_GUIDE.md` | Model status/cost/delivery, Tool traces, processed output, NPS, subscription, delivery, and business aggregates exist. | Coverage and retention differ by source; there is no common timestamped observation manifest or cross-source baseline. |
| Problem investigation | `.agents/skills/bchat-vendor-pain-triage/SKILL.md` and `references/query-playbook.md` | Entity-first and topic-first read-only triage, evidence triangles, competing explanations, confidence, causal chains, cohort rules, and fix-ready handoff. | It needs a human-supplied entity, complaint, or topic. It does not wake itself, own a candidate registry, or prioritize across unrelated problems. |
| Agent evaluation | `.agents/skills/evaluate-bchat-agent-changes/SKILL.md`; `tools/model_eval/README.md`; `tools/model_eval/core.py:build_report` | Baseline/candidate pinning, deterministic checks, blind Human Arena, independent AI judge, failure ownership, provenance, partial-coverage labeling, cost and production gates. | It is operator-triggered and change-specific. Its current paid runtime is explicitly blocked pending contract v13 compatibility. |
| Learning experiment | `tools/learning_shadow/README.md`; `tools/learning_shadow/core.py:enforce_candidate_rules`; `tools/learning_shadow/reviewer.py:build_human_review_report` | Read-only cohort extraction, private sealed evidence, synthetic Golden evaluation, human TP/FP/FN review, and explicit non-serving boundaries. | It learns stable product/vendor facts, not arbitrary software problems, and it is manual rather than event-driven. |
| Knowledge integration | Task-card `Knowledge Base Update`; `scripts/validate_task_card.py:_knowledge_audit`; `DOMAIN_GUIDE.md`; `CODEBASE_GUIDE.md` | Every task records non-technical and technical current-truth disposition; integration reconciles deferred deltas. | There is no equivalent mandatory record for failed problem discovery, priority decisions, or capability gaps. |
| Governance and safety | `AGENTS.md`; task-card `Risk and Authority`; `.githooks/pre-push`; `PRODUCTION_RUNBOOK.md`; privacy rules in both repository Skills | Protected surfaces, human authority gates, secret handling, read-only production analysis, exact-scope shipping, and production completion evidence. | Policy is distributed among B-Chat files and needs a generic Authority Map at the kernel boundary. |

Against the conceptual loop, B-Chat’s support is:

| Loop stage | B-Chat status | Evidence-based conclusion |
| --- | --- | --- |
| Real world / sensors | Strong but heterogeneous | Many sensors and business records exist. |
| Observations | Partial | Signals are retained in source-specific stores, alerts, task contexts, or private evaluation artifacts; no common pre-selection observation record exists. |
| Problem candidates | Weak/manual | The vendor-pain Skill can frame a supplied topic, but no durable, general candidate registry exists. |
| Prioritization | Weak/manual | There is no shared cross-candidate priority contract or policy; task cards do not carry priority. |
| Diagnosis / hypothesis | Moderate | Strong investigation guidance exists, but diagnosis and hypothesis are not first-class task artifacts. |
| Action | Strong | The task/worktree/claim/ship path is mature and enforced. |
| Evaluation | Strong for selected surfaces | Tests, model evaluation, Learning Shadow, and production gates provide good patterns, but no universal action-to-outcome record exists. |
| Learning | Moderate to strong | Current truth, task deltas, memory dossiers, and some failure taxonomies exist. |
| System improvement | Partial and human-initiated | B-Chat has repeatedly improved its own workflow, tests, Skills, and evaluators, but no general failure-to-capability-gap promotion loop exists. |

## 3. Generic vs Project-Specific Extraction

Classification applies to a mechanism’s concept and implementation separately.
For example, “exclusive edit ownership” is generic; “a newline file under
`.agents/claims/` checked across Git worktrees” is a B-Chat project adapter.

| Mechanism | Class | Extraction decision |
| --- | --- | --- |
| Evidence-backed Project Assessment | **A. GENERIC** | Standardize the output and maturity/bottleneck decision, not the discovery commands. |
| Goal, success signal, scope, non-goals, assumptions | **A. GENERIC** | Retain as the minimum Action Contract. |
| Risk classification and explicit authority | **A. GENERIC** | Retain as a generic gate whose concrete rules come from an adapter. |
| One work item, one isolated workspace | **A. GENERIC** | Retain the isolation guarantee. Do not require Git worktrees. |
| File or resource claims | **A. GENERIC** | Retain exclusive ownership/lease semantics. Resource identity is adapter-defined. |
| Exact-base and exact-candidate provenance | **A. GENERIC** | Retain immutable input/output identity. Do not require Git SHA syntax. |
| Focused verification before a broader gate | **A. GENERIC** | Retain proportional verification and exact-candidate evidence. |
| Independent review where risk warrants it | **A. GENERIC** | Retain independence and bounded review; do not require a particular reviewer type. |
| Separate current state, knowledge, history, and decisions | **A. GENERIC** | Make this a kernel continuity invariant. |
| Current-truth knowledge rather than an append-only guide | **A. GENERIC** | Retain provenance, staleness, and revalidation rules. |
| Recovery snapshot before resolving ambiguous work | **A. GENERIC** | Retain preserve-before-repair and one-owner-per-recovery-slice guarantees. |
| Observation, candidate, hypothesis, and root cause separation | **A. GENERIC** | Add explicitly; B-Chat’s triage Skill demonstrates the need. |
| Evaluation records with baseline, candidate, coverage, and failure ownership | **A. GENERIC** | Extract from Model Eval, Learning Shadow, tests, and the production gate. |
| Failure-to-capability-gap-to-improvement transition | **A. GENERIC** | Add as a minimal protocol; B-Chat has examples but no common artifact. |
| Git branches, worktrees, hooks, and GitLab MRs | **B. PROJECT-ADAPTER** | Adapter implementation of isolation, provenance, review, and delivery. |
| Task-card Markdown and `.agents/tasks/` | **B. PROJECT-ADAPTER** | Schema concepts are generic; filenames, frontmatter, and validation are B-Chat choices. |
| `make test-local`, `make check`, migration, schema, compatibility, and build commands | **B. PROJECT-ADAPTER** | Adapter supplies verification capabilities and when each is required. |
| Sentry as an error sensor | **B. PROJECT-ADAPTER** | Kernel receives normalized observations; another project may use logs, traces, tickets, or none. |
| Health scheduler and coded Bale alerts | **B. PROJECT-ADAPTER** | Periodic health/alert concepts are generic; checks, codes, channel, and cadence are B-Chat implementations. |
| PostgreSQL/Redis journals as signals | **B. PROJECT-ADAPTER** | Durable state-transition evidence is useful, but schema/query details stay in B-Chat. |
| Titan/Kubernetes release observation | **B. PROJECT-ADAPTER** | Deployment identity, readiness, logs, and rollback are generic needs; platform and workload details are adapter-owned. |
| Model Eval and Learning Shadow | **B. PROJECT-ADAPTER** | Their evaluation patterns are reusable; datasets, runtime contracts, providers, and product policies are project-specific. |
| Vendor-pain triage | **B. PROJECT-ADAPTER** | Evidence-triangle and falsifiability rules are generic; identity queries and failure labels depend on B-Chat. |
| Canonical domain/technical guides | **B. PROJECT-ADAPTER** | The knowledge roles are generic; two Markdown files and their B-Chat contents are an adapter choice. |
| Basalam vendor/shopper definitions and subscription invariants | **C. B-CHAT-SPECIFIC** | Never move into the generic kernel. |
| `BCHAT_USER_ID`, support Tools, prompts, flows, and shipping modes | **C. B-CHAT-SPECIFIC** | Keep in B-Chat domain and technical truth. |
| Titan stack `3347`, namespace/workload, internal service DNS, and readiness path | **C. B-CHAT-SPECIFIC** | Keep in B-Chat operational configuration. |
| Vendor conversion, assisted-purchase, NPS, and subscription metrics | **C. B-CHAT-SPECIFIC** | Adapter may expose them as impact signals; their meaning and policy remain B-Chat-owned. |
| Message journal schemas, retry budgets, and delivery semantics | **C. B-CHAT-SPECIFIC** | They are excellent signals and evaluators for B-Chat, not universal contracts. |

The extraction rule is: standardize the meaning, lifecycle, evidence, and
guarantee; leave storage, commands, schemas, services, metrics, identities, and
business policy to the project adapter.

## 4. Autonomy Kernel v0.1

### Definition

The kernel is a set of versioned schemas and transition rules. It may be
implemented with Markdown, JSON, database rows, issue trackers, files, or
another durable medium. Conformance depends on the guarantees below, not the
storage technology.

Normative terms use their usual meanings: **MUST** is required for conformance,
**SHOULD** is the default unless a reason is recorded, and **MAY** is optional.

### Component 1 — Project Assessment

- **Purpose:** establish what the project is, what the agent can safely do, the
  current autonomy maturity, and the single current bottleneck.
- **Inputs:** repository or project workspace; available environment; project
  instructions; current state; tool inventory; test/evaluation interfaces;
  observability and production-access descriptions; governance policy.
- **Outputs:** one versioned `Project Assessment` and an `Adapter Manifest`.
- **Persistent artifacts/state:** assessed revision/time; architecture map;
  commands/capabilities; state and ownership mechanisms; sensor/evaluator map;
  authority map; maturity evidence; gaps; bottleneck; proposed experiment.
- **Owner:** a project steward is accountable; an assessor may be human or
  machine. The adapter owns factual project capabilities.
- **Required guarantees:** every claim cites evidence or is marked unknown;
  assessment is bound to an immutable project revision and time; conceptual
  documentation alone does not count as capability; the bottleneck is singular
  and justified.
- **Classification:** kernel schema is **GENERIC**; repository inspection and
  capability detection are **PROJECT-ADAPTER**.
- **Out of scope:** implementing missing capabilities, rewriting the project,
  choosing a broad roadmap, or claiming live production facts from source code.

### Component 2 — Observation and Evidence Ledger

- **Purpose:** preserve what was observable before problem framing or action.
- **Inputs:** project-adapter sensor outputs and human reports.
- **Outputs:** immutable `Observation` records and resolvable evidence
  references.
- **Persistent artifacts/state:** source identity/version; observation time and
  coverage window; query/filter or collection method; value/count/state;
  denominator or `unknown`; project/environment revision; sensitivity class;
  content hash; expiry/retention policy.
- **Owner:** each sensor adapter owns collection correctness; an evidence
  custodian owns retention and access. The later investigator MUST NOT rewrite
  the original observation.
- **Required guarantees:** observation states what was seen, not why; evidence
  existed by the recorded cutoff; provenance is reproducible where practical;
  missing data is explicit; routine artifacts minimize sensitive/raw content.
- **Classification:** observation schema and immutability are **GENERIC**;
  sensors, queries, normalization, redaction, and storage are
  **PROJECT-ADAPTER**.
- **Out of scope:** diagnosis, priority, task creation, alert delivery, raw data
  lakes, or mandatory centralized telemetry.

### Component 3 — Problem Registry and Priority Decision

- **Purpose:** turn one or more observations into a reviewable statement that an
  undesirable outcome may exist, deduplicate it, and decide its relative
  attention without pretending uncertainty is zero.
- **Inputs:** observations, project objectives/policies, existing open and
  historical Problem Briefs, capacity/dependency facts.
- **Outputs:** `Problem Brief`, duplicate/novelty relation, and separately
  versioned `Priority Decision`.
- **Persistent artifacts/state:** candidate identity; problem statement;
  evidence links; affected scope; impact; confidence; novelty; priority and
  rationale; suggested investigation; timestamps; status; supersession or
  duplicate links.
- **Owner:** a problem steward owns triage; the prioritization policy owner is
  accountable for ranking rules. They may be automated only within an approved
  policy.
- **Required guarantees:** a brief never presents a hypothesis as observation;
  duplicates remain linked as evidence rather than erased; missing inputs are
  explicit; priority is reproducible from its inputs and policy version; the
  backlog is derived from accepted briefs and capacity, never treated as truth.
- **Classification:** schemas, lifecycle, and interface are **GENERIC**;
  objectives, severity rules, SLOs, business impact, and capacity policy are
  **PROJECT-ADAPTER**.
- **Out of scope:** a universal scoring formula, automatic issue creation,
  commitment to solve, or diagnosis.

### Component 4 — Investigation Record

- **Purpose:** separate the problem from possible explanations and build a
  falsifiable path from evidence to diagnosis.
- **Inputs:** accepted Problem Brief, cited observations, current project
  knowledge, bounded read-only diagnostics, alternative explanations.
- **Outputs:** `Investigation Record` containing findings, hypotheses, tests,
  disconfirming evidence, diagnosis confidence, and recommended action or
  `insufficient evidence`.
- **Persistent artifacts/state:** question; evidence examined; facts versus
  inferences; hypotheses and predictions; results; alternatives; causal chain;
  diagnosed mechanism; root-cause status; unresolved uncertainty.
- **Owner:** an investigator owns it; the Problem Brief owner accepts or rejects
  the resulting diagnosis. A separate specialist MAY provide domain review.
- **Required guarantees:** evidence can falsify the leading hypothesis;
  incident-time state is not inferred from current state without a recorded
  reason; root cause is claimed only when supported; investigation may end
  inconclusive.
- **Classification:** **GENERIC**, with diagnostic tools and domain semantics
  supplied by the **PROJECT-ADAPTER**.
- **Out of scope:** mutation, implementation, silent scope expansion, or making
  success contingent on finding a preferred cause.

### Component 5 — Action Contract and Execution Boundary

- **Purpose:** convert an accepted diagnosis or bounded experiment into a safe,
  owned, testable change.
- **Inputs:** Problem Brief, Investigation Record, selected hypothesis,
  authority policy, project state, ownership map, expected-outcome proposal.
- **Outputs:** `Action Contract`, exclusive execution lease/claim, immutable
  candidate identity, execution receipts, and handoff.
- **Persistent artifacts/state:** goal; expected real-world outcome; scope and
  non-goals; base; assumptions; risks; resources/owners; plan; approval state;
  checks; changed artifacts; candidate revision; rollback/containment; status.
- **Owner:** one executor owns the action; resource owners govern overlapping
  surfaces; a human or policy authority owns protected approval.
- **Required guarantees:** one accountable owner per action; isolated work;
  conflict detection before mutation; exact input/candidate provenance; least
  authority; reversible default; no execution when a required gate is absent;
  no change to the evaluator or threshold merely to pass the action.
- **Classification:** execution contract and guarantees are **GENERIC**;
  workspace, source control, commands, resources, and permissions are
  **PROJECT-ADAPTER**.
- **Out of scope:** prescribing Git, code-only actions, automatic production
  deployment, or authorizing destructive/security-sensitive actions.

### Component 6 — Evaluation Record

- **Purpose:** decide whether an action produced the expected outcome without
  losing regressions, uncertainty, cost, or failure ownership.
- **Inputs:** frozen expected outcome, baseline, immutable candidate/action,
  evaluator contract, measurements, guardrails, observation window.
- **Outputs:** `Evaluation Record` with `success`, `failure`, `inconclusive`, or
  `invalid`, plus evidence and follow-up routing.
- **Persistent artifacts/state:** evaluator identity/version; independence
  relationship; baseline/candidate; population/sample; expected and actual
  outcomes; guardrails; method; time window; skipped/missing evidence; costs;
  result; causal limitations; rollback/next decision.
- **Owner:** an evaluator owns the record. The action executor MAY run
  deterministic checks, but the contract and evidence SHOULD be independently
  fixed or reviewed whenever practical and MUST be independent for high-risk or
  subjective decisions.
- **Required guarantees:** expectations are frozen before result inspection;
  project revision and environment are pinned; evaluator failures are not
  scored as action failures; partial evidence is labeled; real-world outcomes
  are not replaced with activity counts; every autonomy improvement uses this
  same component.
- **Classification:** evaluation protocol is **GENERIC**; tests, metrics,
  production checks, samples, judges, and thresholds are
  **PROJECT-ADAPTER**.
- **Out of scope:** universal metrics, causal claims without a defensible design,
  production authorization, or retrying until a pass appears.

### Component 7 — Continuity Stores

- **Purpose:** make work resumable across context windows, sessions, agents,
  failures, and handoffs without using chat history as authority.
- **Inputs:** every accepted transition and its durable artifacts.
- **Outputs:** resolvable current `STATE`, current `KNOWLEDGE`, append-only
  `HISTORY`, and supersedable `DECISIONS`.
- **Persistent artifacts/state:**
  - `STATE`: current revision, active problem/action, status, owner, leases,
    checkpoint, open risks, and next step.
  - `KNOWLEDGE`: validated current domain and technical truth, provenance,
    confidence, and revalidation trigger.
  - `HISTORY`: immutable observations, execution receipts, evaluations,
    failures, releases, and handoffs.
  - `DECISIONS`: selected option, alternatives, rationale, authority, date,
    assumptions, and supersession link.
- **Owner:** state owners maintain active work; knowledge stewards maintain
  current truth; the system records history; decision authorities own decisions.
- **Required guarantees:** the four roles are not collapsed into “memory”;
  exact references connect them; stale state cannot authorize action; knowledge
  can be revised without erasing history; sensitive evidence remains outside
  general retrieval context.
- **Classification:** **GENERIC** roles and guarantees; storage and retention are
  **PROJECT-ADAPTER**.
- **Out of scope:** raw chat transcript retention, one ever-growing notebook,
  using history as current truth, or duplicating the project’s source of truth.

### Component 8 — Failure and Capability Gap Record

- **Purpose:** explain why a transition failed and recognize when the system
  cannot reliably solve a class of problem with current capabilities.
- **Inputs:** failed/invalid/inconclusive transition, Evaluation Record,
  execution/environment evidence, recurrence history.
- **Outputs:** classified `Failure Record`; optionally a `Capability Gap` linked
  to affected problem classes and a safe workaround.
- **Persistent artifacts/state:** failed stage; symptom; evidence; failure
  origin; capability-gap type; recurrence; blast radius; containment;
  workaround; missing capability; confidence; escalation/authority need.
- **Owner:** the stage owner records the failure; a capability steward accepts
  a gap. Governance denials remain policy decisions, not defects, unless the
  policy itself is later challenged.
- **Required guarantees:** no blind retry; stage failure and capability type are
  recorded on separate axes; “unknown” is valid; repeated failures can be
  grouped; permission absence is never bypassed as a workaround.
- **Classification:** taxonomy and artifact are **GENERIC**; detection evidence
  and authority are **PROJECT-ADAPTER**.
- **Out of scope:** automatic permission expansion, self-modification, blaming
  all failures on the model, or requiring every isolated error to become a gap.

### Component 9 — Improvement Experiment

- **Purpose:** test the smallest change that could remove the current autonomy
  bottleneck or close an accepted Capability Gap.
- **Inputs:** Project Assessment bottleneck or Capability Gap, improvement
  hypothesis, baseline, authority map, evaluator contract.
- **Outputs:** `Improvement Experiment`, candidate capability, Evaluation
  Record, and a decision to promote, revise, reject, or keep in shadow.
- **Persistent artifacts/state:** targeted bottleneck/gap; proposed capability;
  non-goals; smallest intervention; baseline; expected outcome; guardrails;
  cost; duration; evaluator; promotion/rollback conditions; result; updated
  assessment.
- **Owner:** a capability steward owns the experiment; evaluator ownership is
  separate where practical; a policy/human authority owns promotion when the
  capability changes permissions, production behavior, or governance.
- **Required guarantees:** one bottleneck at a time; shadow/read-only first when
  possible; no promotion without evaluation; regressions and operational cost
  count; failed improvement updates knowledge rather than triggering endless
  retry.
- **Classification:** **GENERIC**, with implementation and validation supplied
  by the **PROJECT-ADAPTER**.
- **Out of scope:** a self-growing framework, autonomous policy relaxation,
  accumulating unused capabilities, or optimizing agent throughput as the end
  goal.

## 5. Core Protocols

### A. Project Bootstrap / Assessment

**Input:** a repository or project workspace plus the environment and authority
currently available.
**Output:** one Project Assessment bound to a revision and timestamp.

The assessor MUST discover or mark unknown:

1. Project purpose, users, real-world outcomes, architecture, runtime, and
   external dependencies.
2. Current repository/workspace state, active work, owners, dirty/recovery
   state, and immutable base.
3. Agent instructions and precedence.
4. Build, test, static, integration, migration, security, review, and release
   capabilities.
5. Sensors, logs, traces, journals, health signals, user feedback, business
   signals, their historical retention, and their access boundary.
6. Evaluation methods, baselines, datasets, outcome metrics, guardrails, and
   evaluator independence.
7. Production feedback and rollback mechanisms.
8. Problem-discovery, deduplication, prioritization, diagnosis, and task-intake
   mechanisms.
9. Continuity stores for state, knowledge, history, and decisions.
10. Governance, permissions, protected surfaces, cost/data sensitivity, and
    human gates.
11. Current maturity level, evidence for each attained level, the first failed
    exit criterion, and one bottleneck.

The assessor MUST NOT modify the project during assessment unless the user has
separately authorized preparation work. Missing production access is reported
as unknown; source configuration is not proof of live state.

### B. Problem Discovery

The protocol keeps four meanings separate:

| Term | Meaning | May assert cause? |
| --- | --- | --- |
| **Signal** | Raw datum or event emitted by a sensor. | No. |
| **Observation** | Time-bounded, normalized statement of what was seen, with provenance. | No. |
| **Problem Candidate** | Evidence-backed claim that an undesirable outcome may exist and deserves triage. | No; it may list competing explanations. |
| **Hypothesis** | Testable explanation predicting further evidence or behavior. | Tentatively. |
| **Diagnosis** | Supported causal account after investigation, with confidence and alternatives. | Yes, within evidence. |
| **Root Cause** | Most upstream controllable cause sufficiently established for the decision at hand. | Yes; it is not required before every bounded experiment. |

A minimum `Problem Brief` contains:

- stable ID and lifecycle status;
- problem statement written as an undesirable outcome, not a proposed fix;
- linked observations and evidence references;
- affected area, cohort, environment, or system;
- impact and why it matters;
- confidence and missing/competing evidence;
- novelty/duplicate status, including `duplicate_of` or parent/leaf relation;
- priority classification/rank plus reference to a separate rationale;
- suggested bounded, preferably read-only investigation;
- creation timestamp, evidence cutoff, and last update;
- baseline/denominator when known, otherwise explicit `unknown`;
- desired outcome or metric when identifiable.

Discovery MUST preserve the complete candidate population needed to measure
noise and duplicates. Selecting only observations later mentioned in successful
tasks creates hindsight leakage and cannot establish discovery quality.

### C. Problem Prioritization

The kernel defines inputs and an output contract, not a formula. The
`Priority Decision` MUST consider or explicitly mark unavailable:

- impact severity and affected outcome;
- urgency or time sensitivity;
- confidence/evidence quality;
- recurrence, trend, and rate with denominator where available;
- breadth across users, systems, environments, or cohorts;
- safety, security, legal, data, financial, and reliability risk;
- affected strategic/business objective;
- investigation and remediation cost/effort when estimable;
- reversibility and blast radius;
- dependencies, opportunity cost, and available capacity.

The project adapter supplies policy: severity classes, hard overrides, risk
appetite, objectives, SLOs, and who may decide. Raw volume MUST NOT be treated as
impact without denominators or policy: a one-off truth/safety failure may outrank
a high-volume harmless retry. A decision records policy version, inputs,
missing inputs, rationale, decider, and timestamp.

The backlog is a view such as “accepted Problem Briefs ordered by current
Priority Decisions subject to capacity.” Deleting, moving, or rewriting the
backlog MUST NOT erase observations, briefs, or decisions.

### D. Problem to Action

The canonical transition is:

`Problem Brief -> Investigation -> Hypotheses -> Diagnosis -> Selected response -> Action Contract -> Execution`

Rules:

1. A candidate is triaged and deduplicated before scarce execution capacity is
   committed.
2. Investigation records facts, inferences, alternatives, and falsifying tests.
3. Multiple hypotheses MAY remain. A reversible diagnostic experiment may
   proceed without a final root cause when its expected learning is explicit.
4. A selected response may be `act`, `observe longer`, `contain`, `dismiss`,
   `merge as duplicate`, `request authority`, or `accept risk`.
5. Before mutation, create an Action Contract and Evaluation Contract; reserve
   the workspace/resources; resolve required authority.
6. Execution produces an immutable candidate and receipts. It does not itself
   prove success.

Human approval is required when the project Authority Map says so. At minimum,
the default is human approval for destructive or difficult-to-recover changes,
credential exposure, security-sensitive access expansion, external spending,
production deployment/data mutation, and irreversible product/business policy.
Projects MAY pre-authorize narrower reversible actions after evidence supports
it. Human review should shrink by demonstrated risk class, not by aspiration.

### E. Evaluation

Before action, freeze:

- expected outcome and time horizon;
- baseline and comparison/counterfactual where feasible;
- target population and sample/coverage;
- success threshold;
- guardrail outcomes that must not regress;
- evaluator version, method, and evidence sources;
- cost/latency budget;
- result states: `success`, `failure`, `inconclusive`, `invalid`.

After action, record measurement, actual outcome, coverage, missing/skipped
evidence, result, and evidence references. An evaluator or environment failure
is `invalid`/`inconclusive`, not an artificial action loss or win.

Conceptual independence means the success definition cannot be rewritten by the
executor after results are visible. Independence MAY be provided by immutable
deterministic tests, a separate process, a blinded reviewer, a different agent,
or a human. High-risk, subjective, or business-outcome decisions SHOULD use a
reviewer/evaluator distinct from the builder. Low-risk deterministic work may
use the same agent if the contract was frozen and evidence is auditable.

### F. Failure Diagnosis

Failure is classified on two orthogonal axes.

**Axis 1 — failed stage:**

- `sensor`: source unavailable, biased, stale, or incomplete;
- `observation`: capture, provenance, normalization, or retention failure;
- `framing`: observation was turned into the wrong or unusable problem;
- `priority`: candidate ordering used wrong/missing policy or evidence;
- `diagnosis`: context, hypothesis, or causal inference was wrong;
- `plan`: action did not test or solve the diagnosed mechanism;
- `execution`: implementation or operation did not complete as intended;
- `environment`: dependency, infrastructure, version, or access failed;
- `evaluation`: evaluator contract, data, sampling, or measurement failed;
- `governance`: required authority was denied, missing, expired, or ambiguous.

**Axis 2 — capability gap, if any:**

- `tool`, `skill/process`, `context`, `knowledge`, `evaluator`, `sensor`,
  `permission`, `policy`, or `memory/state`.

This is more useful than one flat taxonomy. For example, an evaluation may fail
because the evaluator is incompatible (`stage=evaluation`, `gap=evaluator`), or
execution may fail because a required API is unavailable (`stage=execution`,
`gap=tool`). A governance denial is not automatically a bad policy.

Every failed transition MUST choose among: retry with new evidence, revise the
prior artifact, contain/rollback, create a Capability Gap, request authority, or
stop. Identical blind retries are not learning.

### G. Capability Gap

Create a `Capability Gap` when evidence supports:

> The system cannot reliably solve or evaluate this class of problem with its
> current tools, Skills/processes, context, knowledge, evaluators, sensors,
> permissions, policies, or continuity state.

The transition is:

`Failure evidence -> Capability Gap -> Improvement hypothesis -> Shadow/bounded experiment -> Independent evaluation -> Promote/revise/reject -> Updated Project Assessment`

A gap record includes affected problem class, examples and frequency, current
workaround, risk, missing capability, confidence, authority implications, and a
testable promotion criterion. Promotion MUST NOT expand permissions or weaken
policy automatically. A new capability is accepted only when it improves the
target outcome under the frozen evaluator without unacceptable guardrail or
operational regression.

### H. Continuity

Minimum continuation bundle:

- exact project and environment revision;
- active Problem Brief and latest Priority Decision;
- Investigation Record, hypotheses, and unresolved questions;
- Action Contract, current checkpoint, owner, claims/leases, and status;
- checks/evaluations already run and their exact results;
- open risks, blockers, required authority, rollback/containment state;
- next concrete step;
- links to current knowledge, relevant history, and decisions;
- sensitivity/redaction classification.

Storage roles remain separate:

| Role | Question answered | Update model |
| --- | --- | --- |
| `STATE` | What is true about active work now? | Mutable, single current owner, stale-safe. |
| `KNOWLEDGE` | What reusable domain/technical truth is currently accepted? | Living current truth with provenance and revalidation. |
| `HISTORY` | What happened? | Append-only events/evidence; never silently rewritten. |
| `DECISIONS` | Why was an option chosen, by whom, under what authority? | Append-only decision with explicit supersession. |

An agent resumes from these artifacts, not from remembered conversation. Raw
sensitive evidence may be referenced from protected storage but MUST NOT be
copied into broadly retrievable memory.

## 6. Universal Autonomy Loop

Canonical lifecycle:

`ASSESS -> OBSERVE -> FRAME -> DEDUPLICATE -> PRIORITIZE -> DIAGNOSE -> AUTHORIZE/PLAN -> ACT -> EVALUATE -> RECORD -> IMPROVE -> OBSERVE`

`REAL WORLD` sits outside the kernel. Project-adapter sensors cross that
boundary. `RECORD` updates state, knowledge, history, and decisions according to
their separate roles. `IMPROVE` is entered only for an accepted bottleneck or
Capability Gap; otherwise the loop returns directly to observation.

| Transition | Input artifact | Output artifact | Decision point | Human involvement | Typical failure |
| --- | --- | --- | --- | --- | --- |
| Assess | Repository + environment | Project Assessment + Adapter Manifest | Is evidence sufficient to assess? What is the single bottleneck? | Human resolves only material authority/objective ambiguity. | Stale revision, undocumented tool, live-state claim inferred from code. |
| Observe | Sensor output | Observation + evidence reference | Is the signal admissible, timely, and safely retained? | Normally none for approved read-only sensors; sensitive raw access may require approval. | Missing source, biased sample, lost cutoff, sensitive over-collection. |
| Frame | One or more Observations | Problem Brief candidate | Is there a credible undesirable outcome? | Human may submit a report; automated framing remains reviewable. | Symptom collapsed into a cause or solution. |
| Deduplicate | Candidate + registry | New, linked leaf/parent, duplicate, or dismissed brief | Same outcome, distinct mechanism, or noise? | Human arbitrates ambiguous high-impact merges. | Alert-per-problem noise or destructive over-merging. |
| Prioritize | Briefs + policy/context | Priority Decision | Which candidate deserves attention now? | Policy owner sets rules; human handles missing/high-stakes business judgment. | Raw-count bias, hidden missing data, stale priority. |
| Diagnose | Accepted brief + evidence | Investigation Record | Is evidence sufficient for diagnosis or a bounded hypothesis test? | Domain/security review where required. | Confirmation bias, current-state substitution, premature root cause. |
| Authorize/plan | Diagnosis/hypothesis + Authority Map | Action Contract + evaluator contract + lease | Is action allowed, scoped, reversible, and worth doing? | Mandatory at protected gates; otherwise pre-authorized policy may decide. | Missing permission, conflict, unbounded plan, no rollback. |
| Act | Authorized Action Contract | Candidate + execution receipts | Did execution complete within scope? | Human only where operation itself requires it. | Implementation error, environment failure, scope drift, side effect. |
| Evaluate | Candidate + frozen contract + measurements | Evaluation Record | Success, failure, inconclusive, or invalid? | Independent review proportional to risk/subjectivity. | Evaluator failure scored as action failure, weak coverage, moved threshold. |
| Record | All transition artifacts | Updated state/knowledge/history/decisions | What is current truth, what is historical, and what decision is superseded? | Knowledge/decision owner reviews material truth changes. | “Memory” bucket mixes stale state with truth or raw evidence. |
| Improve | Failure/Gap or assessment bottleneck | Improvement Experiment + capability decision | Is this the highest-leverage bottleneck and did the experiment work? | Human approves policy/permission/production changes. | Framework expansion, unmeasured self-change, optimizing agent activity. |

Failure routes backward to the earliest invalid artifact. A bad observation
returns to `OBSERVE`; a bad hypothesis returns to `DIAGNOSE`; an execution defect
returns to `PLAN/ACT`; an invalid evaluator returns to `EVALUATE`; a genuine
Capability Gap enters `IMPROVE`. This prevents “retry the last step” from being
the universal recovery strategy.

## 7. Project Adapter Boundary

The kernel owns semantics and guarantees. The project adapter owns contact with
the actual repository, runtime, organization, and real world.

| Generic kernel owns | Every project adapter must provide or explicitly mark unavailable |
| --- | --- |
| Artifact schemas and lifecycle states | Repository/project identity, revision resolver, and architecture/context discovery |
| Observation provenance contract | Sensors, queries/APIs, normalization, time windows, retention, and redaction |
| Problem Brief and duplicate/parent/leaf semantics | Domain-specific identity keys and known-noise rules |
| Prioritization input interface and decision record | Business objectives, severity/urgency policy, SLOs, risk appetite, and capacity |
| Investigation/hypothesis/diagnosis separation | Domain knowledge, diagnostic tools, safe read paths, and specialist review |
| Action Contract, exact-candidate, ownership, and rollback guarantees | Workspace isolation, source control, resource claims, build/test commands, and mutation APIs |
| Evaluation protocol and independence rules | Deterministic tests, datasets, metrics, judges/reviewers, production checks, and thresholds |
| Failure and Capability Gap taxonomies | Project-specific error mapping, containment, and escalation routes |
| State/knowledge/history/decision roles | Storage locations, retention, indexing, access control, and staleness checks |
| Authority hook and deny-by-default transition | Permissions, protected surfaces, approval identities, cost/data classes, and production policy |
| Maturity model and improvement-cycle contract | Evidence that the adapter actually supports each capability |

Conceptual adapter ports are intentionally technology-neutral:

```text
describe_project() -> Adapter Manifest
resolve_revision(reference) -> Immutable Revision
observe(source, window, policy) -> Observation[]
resolve_evidence(reference, authority) -> Evidence
reserve(resources, action) -> Lease or Conflict
execute(action, authority) -> Candidate + Execution Receipts
evaluate(contract, candidate) -> Measurements
release_or_rollback(candidate, authority) -> Operation Receipt
```

An adapter may implement only a subset. Missing capability is explicit and may
become a Capability Gap; the kernel MUST NOT fabricate a fallback. Conformance
tests should validate schema, provenance, idempotency/lease behavior,
deny-by-default authority, evaluator reproducibility, and redaction. They should
not require Python, GitHub, GitLab, Git, Sentry, Kubernetes, Basalam, an LLM, or
any particular agent framework.

## 8. Autonomy Maturity Model

Levels are cumulative. A design document, unused script, or one successful demo
does not satisfy a level; current, repeatable evidence does. A project is rated
at the highest level for which it meets that level and all lower levels.

| Level | Entry criteria | Observable evidence | Exit criteria | Common failure mode | Next bottleneck |
| --- | --- | --- | --- | --- | --- |
| **1 — Agent-friendly environment** | Project purpose and instructions can be found; safe read access exists. | Current context; reproducible setup/checks; isolated workspace; ownership/conflict rules; authority boundaries; recoverable handoff. | A human can provide a problem/outcome and the agent can create a scoped, testable Action Contract rather than requiring line-by-line instructions. | Good documentation with stale or non-executable commands; unsafe shared workspace. | Convert requests into outcome-based work with evidence and evaluation. |
| **2 — Problem/outcome-driven operation** | Level 1; agents can accept an undesirable outcome or desired result. | Goal/success contract; observation and diagnosis kept distinct in practice; bounded investigation; expected outcome and guardrails; action evaluated beyond “files changed.” | Work can continue reliably across sessions/agents/failures with durable separation of current state, knowledge, history, and decisions. | Task-first behavior: jumping from alert/request to code, or treating passing tests as the whole outcome. | Long-running continuity and exact resumability. |
| **3 — Long-running continuity** | Level 2; active work outlives one context/session. | Durable current state and ownership; immutable provenance/checkpoints; living knowledge; append-only history; decisions/rationale; validated handoff and stale-state rejection. | Approved events can create reproducible Observations and governed Problem Briefs, deduplicate them, and feed prioritization without a human supplying the initial topic. | “Memory” becomes a stale notebook, or coordination survives only in one chat/worktree. | Event-to-problem discovery with measurable precision/recall and noise. |
| **4 — Event-driven autonomy** | Level 3; approved sensor adapters and problem policy exist. | Scheduled/event observations; pre-cutoff evidence; candidate registry; deduplication; priority decisions; bounded automated investigation; explicit human gates; discovery evaluation. | Recurrent failure can be classified as a Capability Gap and a bounded system improvement can be proposed, validated, promoted, and rolled back. | Alert automation masquerades as autonomy; noisy tickets, count-first priority, or auto-action without evaluation. | Governed capability growth. |
| **5 — Capability growth / self-improvement** | Level 4; failure and improvement evaluators are trusted. | Cross-task gap detection; one-bottleneck experiments; held-out or independent evaluation; guarded capability promotion; updated assessment; rollback; measured reduction in human work or improved real-world outcomes. | No terminal exit in v0.1; maintain evidence and governance as capabilities evolve. | Unbounded self-modification, permission creep, evaluator gaming, or growth in agent activity without outcome gain. | Continual governance, evaluator quality, and objective alignment. |

## 9. First 60 Minutes Protocol

The protocol is read-only by default. Its output is a Project Assessment and one
proposed experiment, not an implementation.

| Time | Action | Required output |
| --- | --- | --- |
| **00–05 min** | Establish identity and safety. Locate instruction files and their precedence; inspect revision/branch/workspace status, active work, locks/claims, ignored/untracked data, and available authority. Do not “clean” anything. | Evidence revision/time, instruction map, dirty/recovery status, protected surfaces, first safety constraints. |
| **05–12 min** | Inventory the repository shape with fast file/symbol search. Identify languages, manifests, entry points, services, data stores, generated assets, deployment/configuration files, and major boundaries. | One-page architecture and dependency map with unknowns. |
| **12–20 min** | Read project purpose and current truth. Identify users, business/product outcomes, invariants, domain vocabulary, architecture, runtime behavior, and external owners. Cross-check docs against representative code/tests. | Outcome map, domain/technical sources of truth, detected disagreements. |
| **20–30 min** | Map execution capabilities. Find bootstrap, build, lint/static, unit, integration, migration/schema, security, compatibility, review, release, rollback, and cleanup commands. Inspect whether they are reproducible, isolated, and exact-candidate bound. | Capability matrix: command/interface, cost, side effects, required environment, confidence. |
| **30–38 min** | Map project state and continuity. Find task/work-item schema, plans, ownership/leases, active status, checkpoints, knowledge, history, decisions, handoff, and stale-state validation. | State/knowledge/history/decision map and continuity gaps. |
| **38–46 min** | Map evaluation and recovery. Identify success contracts, datasets, baselines, guardrails, evaluator independence, failure ownership, rollback, dirty-state recovery, and production completion criteria. | Evaluator/recovery matrix with invalid/inconclusive behavior. |
| **46–53 min** | Map the real-world boundary. Identify errors, logs, traces, journals, health, user feedback, business metrics, production APIs, retention, privacy, baselines, and whether signals are historical/replayable. Do not access protected raw data merely to fill the map. | Sensor/observation map: source, owner, cadence, history, sensitivity, access, blind spots. |
| **53–56 min** | Trace one actual historical path from signal/request through problem framing, diagnosis, action, evaluation, release, and learning. Mark every human bridge and every missing artifact. | One evidence-backed lifecycle trace; no hypothetical capability credited. |
| **56–58 min** | Rate maturity cumulatively. For each level record entry/exit evidence and the first unmet criterion. | Maturity rating with evidence and caveats. |
| **58–60 min** | Select exactly one bottleneck and propose the smallest reversible experiment. Freeze expected learning, evidence, guardrails, authority, evaluator, stop condition, and explicit non-goals. | Bottleneck statement plus Improvement Experiment brief. |

First-hour rules:

- Prefer repository-provided instructions and commands, but verify they still
  exist and are executable.
- Do not infer production health from configuration or tests.
- Do not install a framework, create a backlog, or add sensors during the
  assessment.
- Mark unavailable evidence as unknown; do not compensate by guessing.
- If the project is dirty or ownership is ambiguous, preserve and report before
  any recovery action.
- If no safe evaluation exists, that is often the first bottleneck.

## 10. Autonomy Improvement Cycle

Repeat:

`ASSESS -> FIND BOTTLENECK -> DESIGN SMALLEST EXPERIMENT -> AUTHORIZE -> IMPLEMENT -> EVALUATE -> UPDATE ASSESSMENT -> REPEAT`

Protocol:

1. **Assess current evidence.** Reuse the previous assessment, revalidate its
   triggers, and update only changed facts.
2. **Find one constraint.** Select the earliest broken transition that prevents
   the next maturity exit or the highest-leverage accepted Capability Gap.
   Distinguish missing evidence from missing implementation.
3. **State an improvement hypothesis.** “If capability X is added for bounded
   scope Y, outcome Z should improve under measurement M without guardrail G
   regressing.”
4. **Design the smallest experiment.** Prefer read-only, shadow, offline,
   reversible, narrow-cohort, and time-bounded forms. Define what will not be
   built.
5. **Freeze evaluation and authority.** Record baseline, coverage, success and
   stop conditions, evaluator independence, cost, data class, and promotion
   gate before implementation.
6. **Implement only the experiment.** Use the project’s normal Action Contract,
   ownership, verification, review, and release protocols.
7. **Evaluate the capability itself.** Measure discovery quality, triage
   compression, task success, recovery, human intervention, cost, and
   real-world guardrails as applicable. “Agent ran” is not success.
8. **Promote, revise, reject, or retain in shadow.** Never silently broaden the
   experiment.
9. **Record learning.** Update state, current knowledge, history, decisions,
   Capability Gap status, and maturity assessment in their correct stores.
10. **Repeat only after re-assessment.** The former bottleneck may reveal a
    different constraint; do not execute a prewritten autonomy-feature roadmap.

Stop or escalate when the experiment requires new destructive authority,
security-sensitive access, credentials, external spending, production/data
mutation, or an irreversible product decision. Failure should narrow the next
hypothesis; it should not trigger a larger framework.

## 11. B-Chat Instantiation

### 1. What is already generic and reusable?

- The task/action contract shape: goal, success signal, scope, non-goals,
  assumptions, risks, authority, checks, and handoff.
- One-owner/one-workspace isolation, conflict detection, and preserve-before-
  recovery rules.
- Exact-base/candidate provenance and fail-closed outbound gates.
- Current-truth knowledge with deferred deltas, evidence, revalidation, and
  sensitivity handling.
- The separation between living topic dossiers and immutable lifecycle events.
- Evidence-first investigation, competing explanations, bounded cohorts,
  confidence, and causal anti-overclaim rules from vendor-pain triage.
- Baseline/candidate pinning, partial-coverage honesty, evaluator-failure
  separation, blinding, and independent judging patterns from Model Eval.
- Shadow-first, private evidence, Golden regression, human TP/FP/FN review, and
  non-serving promotion boundaries from Learning Shadow.
- Risk-based release evaluation: immutable deployment identity, readiness,
  logs, safe behavior, Sentry comparison, and rollback.

These are reusable as protocol concepts, not by copying B-Chat scripts into an
unrelated repository.

### 2. What must become a project adapter?

- Git/GitLab branch, worktree, claim-file, hook, push, and MR mechanics.
- B-Chat’s test matrix and all `make`/script commands.
- Sentry, health scheduler, Bale, PostgreSQL, Redis, Titan, Kubernetes, Basalam,
  Statistics, and Backend access.
- Runtime journals, model/tool/output tables, NPS, subscription, delivery, and
  value metrics.
- Domain evaluators for shopper answers, vendor support, model selection,
  message reliability, payment/subscription, and production rollout.
- Protected-surface and production-authorization rules, redaction policy,
  business objectives, severity policy, and operational owners.

### 3. What is missing relative to the kernel?

- A versioned Project Assessment artifact.
- A common immutable Observation envelope and reproducible pre-cutoff evidence
  manifest.
- A durable Problem Brief registry with parent/leaf deduplication.
- A cross-candidate Priority Decision and project policy.
- First-class Investigation, Hypothesis, and Diagnosis fields separate from the
  task/action card.
- A universal Evaluation Record linking expected and actual outcomes for each
  action, not only surface-specific test/runbook evidence.
- A common Failure Record and accepted Capability Gap registry.
- A recurring, governed improvement cycle that updates maturity evidence.

### 4. What is B-Chat’s current autonomy maturity?

**Level 3 — Long-running continuity.**

- Level 1 is evidenced by instructions, current-truth guides, reproducible
  checks, worktree isolation, claims, recovery, and authority rules.
- Level 2 is evidenced by task `Goal`/`Success Signal` contracts, problem-led
  autonomous engineering, vendor-pain diagnosis, deterministic tests, model
  evaluation, and production outcome gates.
- Level 3 is evidenced by durable task state, exact revisions, claims,
  handoffs, living guides, and the exact-SHA remote agent-memory ledger.
- Level 4 is not achieved: sensors alert humans or feed operator tools, but no
  approved event path creates a reproducible Observation, Problem Brief,
  deduplication decision, and priority input without a human supplying the
  topic.
- Level 5 is not achieved: workflow and evaluation capabilities have improved,
  but there is no general, measured Failure -> Capability Gap -> Improvement ->
  Promotion loop. Isolated Level 5-like experiments do not override the
  cumulative model.

### 5. What is the current single bottleneck?

The immediate bottleneck is **absence of a blind, time-indexed, reproducible
observation/evaluation record**. This is more precise than “no autonomous
problem discovery.” Until pre-human observations and the complete emitted
candidate population are retained, B-Chat cannot measure discovery recall,
precision, duplicates, or noise without task-card hindsight leakage.

### 6. What is the smallest next experiment?

A 30-day, read-only Problem Discovery Shadow that freezes narrow aggregate and
pseudonymous daily signal snapshots, generates timestamped Problem Briefs
without access to future task framing, and evaluates those briefs only after
independent human work occurs. It creates no backlog/task/production write.

### 7. What should eventually be extracted?

Only after the shadow validates the abstractions, a standalone repository or
package may contain:

- versioned schemas/templates for Assessment, Observation, Problem Brief,
  Priority Decision, Investigation, Action, Evaluation, Failure/Gap, and
  Improvement Experiment;
- lifecycle and authority conformance rules;
- a technology-neutral adapter manifest;
- validators and small synthetic conformance fixtures;
- the First 60 Minutes and Improvement Cycle protocols;
- reference redaction/provenance guidance.

It should not initially contain a scheduler, database, UI, message bus,
deployment controller, agent runtime, or B-Chat connector.

### 8. What should never be generalized?

- Basalam actor terminology, IDs, URLs, authentication flows, and support
  behavior.
- B-Chat subscription, purchase, shipping, product, referral, NPS, and vendor
  value rules.
- B-Chat message-delivery semantics, retry budgets, table schemas, prompts,
  Tools, and flows.
- Titan stack/workload identity, internal network routes, kubeconfig path,
  Sentry project/query, and exact production timings.
- The assumption that another project uses Git, GitLab, Markdown task cards,
  Python, Docker, PostgreSQL, Redis, Kubernetes, or LLM-based behavior.

## 12. Current Bottleneck

**Bottleneck:** B-Chat does not preserve a general, pre-selection record of what
the discovery process could see before humans formulate tasks.

Evidence:

- Sentry, health checks, durable intake/outbound state, Tool/output/model logs,
  NPS, and business aggregates provide rich potential sensors
  (`src/app.py`, `src/repository/monitoring/`, the reliability migration,
  `src/repository/llm_usage_logger.py`, and `CODEBASE_GUIDE.md`).
- `HealthChecker._handle_failure` sends a coded notification, while
  `HealthScheduler` triggers project-specific checks. Neither creates a generic
  Observation or Problem Brief.
- Vendor-pain triage can discover candidates for a supplied topic and produce a
  strong causal chain, but its declared entry modes both begin with a human-
  supplied entity, complaint, or topic.
- Model Eval and Learning Shadow preserve strong experiment evidence, but they
  are operator-triggered and surface-specific.
- The current tracked tree contains no `Problem Brief`, `Problem Candidate`, or
  candidate-queue mechanism, and the task-card schema contains no shared
  priority/diagnosis/hypothesis contract.
- Task cards are excellent post-selection history. Using the observations they
  retained to simulate pre-selection discovery leaks the answer.

Why this is the first constraint:

1. Without pre-cutoff evidence, missed discovery cannot be distinguished from
   missing historical signal.
2. Without retaining all emitted candidates and background/no-candidate cases,
   precision, duplicate rate, and noise cannot be measured.
3. Without those measurements, building an event-to-task pipeline or reducing
   human review would be unjustified.
4. Prioritization is also weak, but it is downstream: there must first be a
   credible, replayable candidate population to rank.

The bottleneck is not lack of builders, tests, release automation, memory, or
more specialized agents. B-Chat already has substantial capability there.

## 13. Smallest Next Experiment

Run one **30-day prospective Problem Discovery Shadow**. This is an evaluation
instrument, not the autonomy system.

### Scope

Once per day, take a bounded read-only snapshot from a deliberately narrow
adapter set:

- Sentry issue-level metadata and counts;
- durable intake/outbound outcome counts by stable reason;
- scheduled health outcomes;
- aggregate LLM execution/delivery/cost and Tool-failure counts;
- NPS or business aggregates only where an approved aggregate already exists.

Each snapshot records source and query/schema version, UTC cutoff and coverage
window, environment/revision, row/count totals, denominators when available,
content hash, sensitivity class, and retention. It excludes raw conversations,
Tool contents, credentials, URLs, and direct actor identity from routine
artifacts.

### Blind generation

Give one general-purpose investigator only:

- snapshots available at that cutoff;
- current domain and technical knowledge valid at that cutoff;
- the Problem Brief schema and project priority-input definitions.

Hide future task cards, titles, commits, fixes, post-cutoff state, and human
labels. Persist every emitted candidate, including weak, duplicate, and noisy
ones, in an append-only non-production shadow store. The shadow may not create
tasks, backlog items, alerts/pages, messages, code changes, prompt/data writes,
or deployments.

### Later evaluation

After humans independently identify or resolve work:

1. Classify the complete human work population, not only incidents convenient
   to match.
2. Match material problems against already-frozen briefs as `found`,
   `partially found`, `not found`, or `not testable`.
3. Label the complete candidate population as actionable, weak, duplicate,
   noise, or insufficient evidence.
4. Review a deterministic sample of background/no-candidate source windows.
5. Report recall on testable problems, actionable precision, duplicate/noise
   rates, framing quality, triage compression, source coverage, and failure
   stage/capability-gap taxonomy.

### Success gate

The experiment succeeds first as an **honest measurement instrument** when:

- every brief proves it predates the corresponding human framing;
- source reads are read-only, bounded, auditable, and privacy-safe;
- the full candidate and background population is retained;
- another evaluator can reproduce manifests and aggregate results;
- `not testable`, missing denominators, and evaluator failures remain visible;
- no production/backlog mutation occurs.

Do not preselect a universal recall or precision threshold in the kernel. B-Chat
must choose those thresholds with its risk and business owners after observing
the real candidate distribution. If fewer than five testable material problems
occur, extend the observation window rather than claim stable quality.

### Decision after the experiment

- **Promote:** only if evidence supports useful discovery quality and acceptable
  noise under a reviewed policy; the next experiment would still be a governed
  review queue, not auto-execution.
- **Revise:** if failures localize to a sensor, baseline, identity, framing, or
  deduplication gap.
- **Reject or retain in shadow:** if actionable precision/recall or operational
  value is insufficient.

## 14. What NOT to Build Yet

- A universal autonomy daemon, orchestrator, event bus, database, or UI.
- An agent swarm with permanent “observer,” “planner,” “builder,” and “judge”
  services merely to mirror the lifecycle labels.
- Automatic task/backlog creation from Sentry, logs, health, NPS, or business
  events.
- A fixed priority score or weights copied across projects.
- Automatic production fixes, deployments, prompt/data writes, permission
  changes, or policy changes.
- Self-editing agent instructions or Skills without a separately evaluated
  Improvement Experiment and authority gate.
- A raw transcript/log lake for discovery.
- A generic business-impact or causal-revenue model.
- A replacement for B-Chat’s task workflow, tests, evaluator, memory ledger, or
  production runbook.
- A standalone package with connectors before the v0.1 contracts survive the
  B-Chat shadow experiment.
- More sensors simply because they are available; start with the narrowest
  sources needed to test the bottleneck.
- Level 4 or 5 claims based on scheduled alerts, isolated pilots, or design
  documents alone.

## 15. Open Questions

1. Which B-Chat owner sets severity overrides and the eventual acceptable
   discovery precision/recall/noise tradeoff?
2. What minimum denominators and historical baselines are feasible for each
   proposed signal without new production load?
3. Where should shadow manifests and candidates live so they are append-only,
   auditable, privacy-safe, and not confused with the backlog or canonical
   knowledge?
4. What retention/deletion policy applies to observation manifests and
   protected evidence references?
5. Which human-created artifacts count as ground truth, and how will their
   discovery timestamps be established independently?
6. How should parent problems and distinct leaf mechanisms be identified
   without hiding materially different fixes?
7. Which low-frequency B-Chat truth, entitlement, delivery, privacy, or safety
   failures receive hard priority overrides?
8. When may an automated investigator access protected raw evidence after an
   aggregate candidate is created, and how is that access audited?
9. What degree of evaluator independence is required by risk class, and who may
   change evaluator contracts or thresholds?
10. How are external service/configuration snapshots pinned without copying
    secrets or sensitive logs into durable agent context?
11. When does a repeated failure become a Capability Gap rather than a normal
    defect or transient environment failure?
12. What evidence would justify moving from a shadow candidate store to a
    human review queue, and later from review to bounded automated action?
13. Should priority decisions expire automatically when evidence, capacity,
    business objectives, or production state changes?
14. Which v0.1 schemas remain useful after the first B-Chat experiment, and
    which are accidental reflections of B-Chat’s workflow?

## 16. Evidence / Repository References

Evidence was read from a fresh detached worktree of `origin/master` at
`6294ef41216aa4b8e15fb273ae3c9d22af354d0f`. The opening checkout was detached
at an older revision and contained an existing untracked
`PROBLEM_DISCOVERY_BACKTEST.md`; it was read as relevant supplemental analysis
but left untouched and is not treated as tracked implementation proof.

| Evidence area | Paths and relevant symbols | Claim supported |
| --- | --- | --- |
| Agent operating contract | `AGENTS.md`; `.agents/START_HERE.md`; `.agents/PLAYBOOK.md`; `.agents/skills/bchat-task-workflow/SKILL.md` | Human-supplied work can proceed autonomously through scoped review, while production and protected operations retain authority gates. |
| Task/action schema | `.agents/TASK_TEMPLATE.md`; `.agents/tasks/*.md`; `scripts/validate_task_card.py:validate_task_card`, `_knowledge_audit`, `_validate_guide_diff` | Durable goal/success/scope/risk/check/handoff contracts and knowledge dispositions exist; Problem Brief, priority, diagnosis, and hypothesis are not standard fields. |
| Isolation and claims | `.agents/start-task.sh`; `.agents/new-task.sh`; `.agents/claim-files.sh`; `.agents/status.sh`; `tests/test_agent_claims.py`; `tests/test_bootstrap_contract.py` | Fresh-base workspaces, exclusive file claims, collision detection, and visible task state exist. |
| Verification and shipping | `Makefile`; `scripts/check.sh`; `scripts/run_tests_local.sh`; `scripts/ship_changes.sh`; `scripts/stage_task_changes.py`; `.githooks/pre-commit`; `.githooks/pre-push`; `tests/test_task_scope_shipping.py` | Focused and exact-candidate checks, scoped commits, fresh-base enforcement, review delivery, and protected master push gates exist. |
| Recovery | `.agents/RECOVERY.md`; `.agents/generate-recovery-report.sh`; `.agents/create-recovery-tasks.sh` | Ambiguous dirty/stash state is preserved and split before recovery rather than blindly merged. |
| Current knowledge | `DOMAIN_GUIDE.md`; `CODEBASE_GUIDE.md`; task-card `Knowledge Base Update` | Non-technical and technical current truth are separate from task history; updates carry evidence, revalidation, and sensitivity rules. |
| Long-running continuity | `.agents/agent_memory.py:Initiative`, `MemoryEvent`, `ContextEntry`, `validated_index`, `verify_memory_snapshot`, `record_task`, `scan_secrets`; `tests/test_agent_memory.py`; `.agents/tasks/TASK-20260808-034259-2904.md` | One living topic dossier, immutable lifecycle events, exact memory revision, deterministic indexing, redaction, and stale-state rejection support Level 3 continuity. |
| Runtime architecture/state | `CODEBASE_GUIDE.md` sections 2–13; `src/message_processing/domain/`; `src/message_processing/application/`; `src/message_processing/adapters/` | B-Chat exposes structured message outcomes, ownership, retries, delivery, and recovery that can become adapter observations. |
| Durable journals | `database/migrations/20260725010000_message_reliability_journal.sql`; `src/message_processing/adapters/postgres_intake.py`; `src/message_processing/adapters/postgres_delivery_journal.py`; `src/message_processing/domain/outcomes.py` | Intake/delivery state and failure reasons are durable, structured sensor material. |
| Error/health observation | `src/app.py:before_send`; `src/repository/monitoring/health_scheduler.py:HealthScheduler`; `src/repository/monitoring/health_checker.py:HealthChecker`, `_handle_failure`; `src/repository/monitoring/health_check_enums.py` | Sentry and scheduled coded health signals exist and notify operators, but do not create generic Problem Briefs. |
| Model/Tool/output signals | `src/repository/llm_usage_logger.py:arun_with_usage`; `CODEBASE_GUIDE.md` sections 11 and 13 | Model usage/status/cost, delivery status, Tool calls, and outputs provide project-specific evidence surfaces. |
| Problem investigation | `.agents/skills/bchat-vendor-pain-triage/SKILL.md`; `.agents/skills/bchat-vendor-pain-triage/references/query-playbook.md`; `.agents/tasks/TASK-20260726-183115-2096476.md` | Bounded read-only diagnosis, observation/inference separation, evidence triangles, confidence, competing evidence, cohort rules, and fix-ready handoff exist after a human supplies an entry point. |
| Change evaluation | `.agents/skills/evaluate-bchat-agent-changes/SKILL.md`; `.agents/tasks/TASK-20260811-195201-14200.md`; `tools/model_eval/README.md`; `tools/model_eval/schemas.py`; `tools/model_eval/core.py:verify_run_identity`, `create_blind_packet`, `build_report`; `tools/model_eval/judges.py` | Frozen baseline/candidate, provenance, blinding, independent judging, coverage, failure ownership, cost gates, and non-deployment boundaries exist. |
| Learning evaluation | `tools/learning_shadow/README.md`; `tools/learning_shadow/core.py:enforce_candidate_rules`, `build_report`; `tools/learning_shadow/evaluator.py:score_golden_suite`; `tools/learning_shadow/reviewer.py:validate_review_packet_integrity`, `build_human_review_report`; `.agents/tasks/TASK-20260801-104800-99262.md` | A strong shadow/evaluate/human-review/promotion-boundary pattern exists for stable knowledge extraction, but it is manual and domain-specific. |
| Production evaluation | `PRODUCTION_RUNBOOK.md`; `scripts/watch_production_rollout.py`; `scripts/watch_production_rollout.sh`; `tests/test_production_runbook.py`; `tests/test_production_rollout.py` | Explicit authority, immutable deployment identity, readiness, log review, safe changed-path behavior, Sentry comparison, rollback, and incomplete-evidence handling exist. |
| Product/domain outcomes | `DOMAIN_GUIDE.md`; `src/repository/vendor_value_report.py`; `src/repository/assisted_purchase_notifications.py`; NPS behavior documented in `CODEBASE_GUIDE.md` | B-Chat has project-specific customer/business signals, but their interpretation cannot be generalized into the kernel. |
| Discovery backtest limitation | Existing untracked `PROBLEM_DISCOVERY_BACKTEST.md`, especially its Executive Summary, Available Signal Sources, Capability Gaps, Assessment Reconciliation, and Recommended Next Experiment | Supplemental analysis found rich signals and strong post-selection framing, but no independent pre-intervention corpus; therefore historical recall/precision was not honestly computable. |

Important limitations of this extraction:

- No live production, database, Sentry, Titan, or Kubernetes state was queried
  for this design. The document assesses repository-supported capability, not
  current service health.
- Absence claims are scoped to the inspected tracked tree and targeted searches;
  an external organizational backlog, incident system, alert history, or policy
  may exist outside the repository.
- No kernel code, schema file, adapter, scheduler, task, production change, or
  framework was created. This document is the complete deliverable.
