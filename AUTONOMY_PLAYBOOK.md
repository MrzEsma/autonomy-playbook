# Autonomy Playbook v0.11

Status: adaptive operating-procedure design; owner-facing decision surface + technical execution on demand + problem-solving discipline audit; not a runtime framework
Canonical version: v0.11
Companion design: `AUTONOMY_KERNEL_V0.1.md`

Normative terms use their usual meanings: **MUST** is required, **SHOULD** is
the default unless a reason is recorded, and **MAY** is optional.

> **Core principle:** Discover capabilities, then discover their
> implementations. Never assume the project's technology stack.

## 1. Purpose

This Playbook turns the Autonomy Kernel into a procedure an agent can apply to
an unfamiliar software or project repository. It has **two deliberately separate
products**:

1. **Assessment** — a read-only, owner-facing diagnosis of the project's current
   autonomy level, evidence for every level, missing pieces, and the next level's
   requirements.
2. **Advancement** — an interactive process that starts only after the Owner
   explicitly chooses to proceed. It turns the assessment into concrete work,
   separates agent work from Owner work and approval gates, executes authorized
   changes, verifies them, and reassesses.

The separation is normative: **assessment MUST NOT mutate the project merely to
make the assessment better**. Even a harmless repository-local improvement that
the agent could perform itself belongs to Advancement, not Assessment. Assessment
may inspect, reason, ask targeted questions, and record generic maintainer
feedback, but it MUST stop before implementation and present the Owner with a
clear decision point.

The procedure is generic. It works whether a project is mature or immature,
well documented or opaque, built from common products or proprietary systems,
connected to production or limited to repository evidence. It does not use
B-Chat as a reference architecture. B-Chat is one laboratory whose concrete
technologies may populate one Project Adapter.

The primary Owner interface is the CLI. The assessment is a product in its own
right and MUST be understandable without opening a generated report file. The
only dedicated generic reporting artifact is `AUTONOMY_KERNEL_FEEDBACK.md`,
which exists for Kernel/Playbook maintainers, not for the project Owner.

A Level 1 project MUST also be evaluated for **Agent Environment Portability**: an
authorized new environment (for example a cloud agent workspace) should be able to
reconstruct the tools, Skills, MCP/API/CLI access paths, dependencies, setup steps,
and verification needed for productive work without relying on hidden state left only
on a developer laptop.

This evaluation MUST explicitly separate three things for every material external
tool, MCP, Skill, API, CLI, local service, private endpoint, or equivalent
integration:

1. **Capability** — what the agent/project needs to be able to do, and why the
   capability is needed for the assessed work.
2. **Setup Procedure** — the durable, repeatable instructions for making that
   capability available in a new authorized environment, including prerequisites,
   configuration, connection steps, and verification.
3. **Security Credential / Access** — the secret, identity, permission, private
   endpoint, certificate, or other protected access needed to activate the
   capability; where it is securely provisioned, who owns it, what scope it has,
   and whether the current environment can use it.

These three MUST be assessed independently. A project can have:

- Capability = ready, Setup Procedure = ready, Credential/Access = missing;
- Capability = ready, Setup Procedure = missing, Credential/Access = available; or
- all three = ready.

No single “integration exists” checkbox may collapse these states. A credential
existing does not prove the setup is reproducible; setup documentation existing does
not prove the capability works; and a capability being conceptually required does not
prove the current environment is authorized to use it.

For each material integration, the agent SHOULD record:

- the capability and its purpose;
- the source/location of the setup procedure;
- required prerequisites and configuration;
- required security credential/access, its owner, provisioning source, and scope;
- current environment state;
- the verification method and result.

Secrets and credentials MUST NOT be committed to Git or written into ordinary project
context. The repository SHOULD contain the **blueprint**, not the secret itself: what
configuration key or access is required, where the authorized value comes from, who
provides it, what scope it needs, how the agent should consume it, and how to verify
the resulting connection. The actual secret belongs in an authorized secret store,
platform credential mechanism, environment secret, secure local store, or equivalent.

When the agent enters a new environment, the expected bootstrap path is:

`detect new environment -> discover required capabilities -> read Setup Procedures ->
check Credential/Access prerequisites -> request or consume authorized access ->
connect -> verify -> report ready/blocked state`.

The agent MUST NOT guess credentials, fabricate access, expose secret values in CLI
output, copy secrets into repository files, or treat “it worked on the old laptop” as
evidence of a reproducible environment.

For an MCP specifically, the repository need not contain the MCP server itself. It
MUST, however, contain enough durable project context to describe the same three-part
contract:

- **Capability:** what the MCP enables the agent to do and why it is required;
- **Setup Procedure:** how a new authorized environment installs/configures/connects
  it and verifies the connection;
- **Security Credential / Access:** what credential or permission is required, how
  it is provisioned securely, who provides it, and what scope it has.

If any one of these is missing, Level 1 portability is incomplete for that MCP. The
same three-part rule applies to non-MCP tools and integrations.

Advancement should use real implementation when evidence, authority, and safety
are sufficient. A time-based observation window is allowed only when elapsed
time is itself part of the capability being established (for example, proving
that an autonomous discovery loop can operate repeatedly over real events).

## 2. What the Playbook Is / Is Not

The Playbook is a **stateful, adaptive operating procedure**:

`assess -> explain -> identify next level -> identify gaps -> act / ask owner -> verify -> reassess -> repeat`

It is not a one-shot repository scan, a fixed onboarding questionnaire, a
vendor checklist, a documentation-score exercise, or a prewritten autonomy roadmap. An assessment may pause on
an unresolved question, continue around it, gain an access path, and return to
an earlier discovery step. Its artifacts persist what is known, unknown,
accessible, authorized, sufficient, and stale.

The Playbook does not:

- prescribe source control, monitoring, databases, logging, deployment, agent,
  or evaluation technologies;
- infer live capability from a configuration file or familiar product name;
- treat a missing vendor name as a missing capability;
- build an autonomy daemon, event bus, database, orchestrator, or swarm;
- install tools or infrastructure during assessment;
- turn every possible capability into a mandatory checklist;
- authorize production, data, security, spending, or policy changes;
- replace the Kernel's artifacts, lifecycles, evidence rules, or guarantees.

The following Kernel invariants remain non-negotiable:

- evidence over claims;
- the backlog is derived from accepted problems and decisions, never a source
  of truth;
- problem discovery is distinct from task execution;
- observation is distinct from diagnosis;
- evaluation is independent where practical and proportional to risk;
- failure produces learning rather than blind retry;
- evidenced capability gaps lead to bounded improvement experiments;
- human involvement decreases only when outcome and safety evidence justify it;
- project-specific details remain behind the Project Adapter boundary;
- every autonomy improvement is evaluated under the same discipline;
- the Kernel standardizes generic meaning, lifecycle, evidence, and guarantee,
  while the project supplies storage, commands, schemas, services, metrics,
  identities, and business policy.

## 3. Two-Phase Operating Model

The Playbook has two phases with a hard Owner gate between them.

### Phase A — Assessment (read-only)

```text
BOOTSTRAP
   ↓
DISCOVER PROJECT
   ↓
MAP CAPABILITIES / EVIDENCE
   ↓
ASSESS ALL FIVE LEVELS
   ↓
IDENTIFY GAPS + FIRST UNMET EXIT
   ↓
MAP NEXT-LEVEL REQUIREMENTS
   ↓
PRINT HUMAN-READABLE CLI ASSESSMENT
   ↓
WAIT FOR OWNER DECISION
```

During Assessment the agent MUST NOT:

- create or modify memory/state/context files to improve autonomy;
- create or modify Skills, agent instructions, workflows, evaluators, sensors,
  monitoring, MCP/API integrations, databases, schedulers, or infrastructure
  merely to close a discovered gap;
- modify production, deployment, product policy, permissions, or external systems;
- silently start an advancement task because it appears safe or easy;
- create a project assessment/report file.

Assessment MAY inspect existing artifacts, verify behavior where that can be
done without mutation, ask targeted Owner questions, and produce/update
`AUTONOMY_KERNEL_FEEDBACK.md`. Project-specific state changes are deferred to
Advancement.

The Assessment MUST end with an explicit Owner-facing transition such as:

> Assessment complete. The project is Level X of 5. These are the gaps between
> the current level and Level X+1. I can handle these items myself, these items
> need your approval, and these items require you to act. Start the Advancement
> phase?

If the Owner does not start Advancement, the run ends with the assessment.

### Phase B — Advancement (interactive)

Advancement starts only after an explicit Owner decision to proceed. It is:

```text
OWNER STARTS ADVANCEMENT
        ↓
TARGET NEXT MATURITY EXIT
        ↓
SELECT PRIMARY BOTTLENECK
        ↓
BUILD MINIMAL ADVANCEMENT PLAN
        ↓
CLASSIFY EACH ACTION
   ┌────────┼───────────┬───────────┐
   ↓        ↓           ↓           ↓
AGENT    APPROVAL     OWNER       BLOCKED
ACTION   REQUIRED     ACTION
   ↓        ↓           ↓           ↓
EXECUTE / REQUEST / RESOLVE
        ↓
VERIFY
        ↓
REASSESS
        ↓
REPORT NEW STATE IN CLI
        ↓
NEXT ADVANCEMENT DECISION
```

Even an `AGENT_ACTION` that is trivial or fully reversible MUST NOT be executed
during Assessment. The Owner gate is about separating products, not only about
permission severity.

After each completed advancement step, the agent MUST say in the CLI what
changed, which criterion it affected, what remains, and whether another Owner
decision is needed. The process remains interactive rather than disappearing
into a long autonomous batch.

### Time-based verification

Elapsed-time observation is not a default phase. Use it only when the capability
being claimed inherently requires repeated real-world operation over time. The
CLI MUST explain why time is required, what will be observed, the minimum useful
window, and what evidence ends the window. A normal implementation task SHOULD
be executed immediately once authorized instead of being wrapped in a shadow
experiment.

The procedure retains a cursor for the current phase: project revision, evidence
cutoff, capability states, assessment result, Owner decision, advancement state,
authority decisions, verification results, and next interaction. A later session
can resume from these artifacts without replaying chat history.

## 4. Human-Readable Autonomy Levels

Every owner-facing CLI assessment MUST begin with a plain-language summary of the five
levels below. The owner should be able to understand the current level, why it
has that level, what is complete, what is incomplete, and what must happen next
without reading technical artifacts.

| Level | In one sentence | What this means in practice |
| --- | --- | --- |
| **1 — Agent can safely enter and work** | The agent can understand the project and work without guessing or damaging it. | The project has understandable instructions and purpose, a safe place to work, basic ways to check changes, clear authority limits, and a way to recover or hand off unfinished work. |
| **2 — Agent can own an outcome** | You can give the agent a result to achieve instead of telling it every step. | The agent can investigate, make a bounded plan, execute the work, and check whether the intended result happened. |
| **3 — Agent can continue work across sessions** | A new session can continue unfinished work without reading the old chat. | The project preserves the work state needed to resume: what we wanted, what is done, what decisions were made, where we stopped, and what comes next. |
| **4 — Agent can discover important problems by itself** | The agent can notice important changes or problems without being told what to look for first. | The project gives the agent useful signals, a way to keep observations, a way to decide what is actually a problem, and enough authority to start bounded investigation. |
| **5 — Agent can improve its own operating capabilities** | The agent can learn from failures and make the project better at solving future problems. | The project can detect capability gaps, make improvements, verify that they help, and safely keep or roll back those improvements. |

### Owner-facing level checklist

For EACH level, the owner-facing CLI assessment MUST show a small checklist with plain
language items. Each item is `✅ Done`, `🟡 Partial`, or `🔴 Missing`.

For Level 1, the checklist MUST be fine-grained enough to distinguish a project that is merely documented from a project that is genuinely safe and maintainable for continuous agent development. It MUST cover the following areas:

**1. Software foundation and architecture**
- the main modules/components have understandable responsibilities;
- boundaries between important components are reasonably clear;
- there is no obvious uncontrolled coupling that makes small changes cascade unpredictably;
- dependencies are understandable and reasonably controlled;
- the codebase is maintainable enough that repeated agent changes are not likely to create rapid structural decay;
- important architectural risks or large technical debts are identified;
- the project has a coherent source of truth for architecture and important design decisions.

**2. Code quality and testability**
- syntax/build checks exist and are reproducible;
- appropriate static analysis, lint, type, or equivalent checks exist where relevant;
- meaningful unit tests exist for important logic;
- integration/end-to-end/regression checks exist where the project's risk requires them;
- failures are diagnosable enough that the agent can tell what broke and where;
- known flaky or unreliable checks are identified rather than treated as trustworthy gates.

**3. Development workflow and isolation**
- each meaningful piece of work can be isolated from unrelated work;
- the project's equivalent of a worktree/branch/workspace is discoverable and usable;
- concurrent work and ownership conflicts are detectable;
- changes have clear provenance and can be tied to a specific candidate/version;
- review/merge rules are defined where the project's risk warrants them.

**4. CI/CD and release safety**
- automated verification runs at the appropriate points before merge/release/deployment;
- the project has a discoverable release process rather than ad-hoc manual steps only;
- release/pre-production checks and production/post-release health checks exist where applicable;
- deployment success is not inferred merely from “files changed” or “command returned”;
- rollback/recovery is defined and usable for risky releases;
- the agent can discover the release workflow and, where authorized, has the technical access needed to carry it out or to prepare it end-to-end;
- release-related authority is explicit: what the agent may prepare, merge, deploy, rollback, or only recommend;
- required source-control/CI/CD identities and access paths are available or their absence is clearly identified as an Owner action.

**5. Recovery, safety, and authority**
- the project can recover from bad or ambiguous changes;
- production, credential, security, spending, and policy boundaries are explicit;
- destructive or hard-to-recover operations have appropriate approval gates;
- an agent can hand unfinished work to another session without losing the relevant state.

**6. Agent operability**
- the agent can discover how to bootstrap, build, test, inspect, and safely modify the project;
- important instructions and current project truth are discoverable and not obviously contradictory;
- required tools/access paths are known, and missing access is distinguished from missing capability;
- the project is structured so the agent can verify its own changes rather than relying on human visual inspection for every step.

**7. Agent Environment Portability / Reproducible Bootstrap**

For every material integration, the Level 1 report MUST show three separate fields:

- **Capability:** what the agent can do and whether it is needed;
- **Setup Procedure:** whether a new authorized environment can repeat the setup;
- **Security Credential / Access:** what secure access is needed, who must provide it,
  and whether it is currently available.

- everything required for productive agent work is discoverable from repository-owned context or an explicitly documented external access path;
- required Skills, MCPs, APIs, CLIs, local services, dependencies, and environment configuration are identified by capability rather than vendor name;
- setup instructions for a new authorized environment are present, current, and actionable;
- environment-specific requirements that cannot be committed (credentials, secrets, private endpoints, device-local state) are explicitly described with their owner, access path, scope, and setup procedure;
- a fresh cloud or otherwise new agent environment can discover and bootstrap the required tools and connections without depending on hidden state on the original machine;
- bootstrap includes verification that each required capability is actually connected and usable, not merely documented;
- project-specific agent instructions tell a new session when the environment is new and where to find the bootstrap procedure;
- the project does not rely on undocumented local MCP servers, Skills, profiles, scripts, certificates, tunnels, or other laptop-only state for core work;
- when a required capability is unavailable, the agent can clearly identify whether it is absent, inaccessible, or waiting for an Owner-provided credential/access rather than silently assuming it exists.

A project does **not** receive Level 1 credit merely because a setup document or `AGENTS.md` mentions a tool. The test is **reconstructability**: can a new authorized agent environment discover, connect, verify, and use the capability needed for the assessed work?

For an MCP specifically, the repository need not contain the MCP server itself. It MUST, however, contain enough durable project context to tell a new environment that the capability is required, how to install/connect it, what configuration is needed, what permissions it needs, and how to verify that it works.

For Level 1, the owner-facing report MUST distinguish two related questions:
- **Software foundation:** “Is this a healthy enough codebase for continued automated development?”
- **Agent operability:** “Can an agent safely and repeatedly work on that codebase?”

A Level 1 item being present in documentation does not make it `Done`; the agent should look for executable or behavioral evidence where practical. A project with excellent documentation but unsafe architecture, weak verification, uncontrolled coupling, or no reliable recovery may remain `🟡 Partial` or `🔴 Missing` at Level 1.

Level 1 is a **foundation gate for higher autonomy**, not merely a documentation check. If the codebase or delivery workflow is too fragile to support repeated agent changes, the assessment MUST say so plainly and MUST NOT present Memory, Event Discovery, or Self-Improvement as the immediate next step. Instead it should identify the smallest foundation changes required to make Level 1 sufficiently healthy.

The report MAY use an overall Level 1 state of `🟢 Healthy`, `🟡 Needs foundation work`, or `🔴 Not ready for higher autonomy`, but it MUST still show the individual checks above. “Not ready for higher autonomy” is a valid and useful outcome.

For Level 2, the checklist SHOULD cover:
- a desired outcome can be given without step-by-step instructions;
- the agent can investigate before changing things;
- symptoms/observations are separated from the actual problem or undesirable outcome;
- the agent decomposes material problems and tests competing causal hypotheses before acting;
- success is defined before action;
- the agent prefers a sufficiently evidenced causal fix over a narrow symptom patch when practical;
- the result can be checked against the original success definition;
- invalid hypotheses cause backtracking rather than blind retries.

For Level 3, the checklist MUST cover:
- current work state is stored outside chat;
- completed work is recorded;
- important decisions are recorded;
- remaining work and the next step are recorded;
- stale or conflicting state can be detected;
- a fresh session can resume the work without reading the old chat.

For Level 4, the checklist SHOULD cover:
- useful signals can reach the agent;
- observations can be stored with time/provenance;
- the agent can distinguish a real problem from noise or duplicates;
- the project has a way to decide what matters most;
- the agent can begin a bounded investigation without being handed the topic each time.

For Level 5, the checklist SHOULD cover:
- repeated failures can reveal a missing capability;
- the agent can make a bounded improvement to that capability;
- the improvement can be verified independently where appropriate;
- successful improvements can be adopted safely;
- rollback/governance exists when the improvement is risky.

A level is **green only when all important checks for that level and the lower
levels are satisfied with current evidence**. It is **yellow** when one or more
important pieces are incomplete but the mechanism substantially exists. It is
**red** when the required mechanism is missing or unusable. The report MUST name
the exact yellow/red items instead of hiding them behind a single score.

### Cross-cutting assessment: Problem-Solving Discipline / How to Work

The five maturity levels remain the primary model. **Problem-Solving Discipline is
not a sixth level.** It is a cross-cutting assessment of how the agent/project
actually works when facing uncertainty, failure, or an undesirable outcome.

The assessment MUST inspect the operating method, not only the presence of
artifacts, tools, or words such as “root cause analysis.” A project receives
credit for a problem-solving capability only when there is evidence that the
method is understandable, repeatable, and produces the intended evidence.

At minimum, the assessment SHOULD test whether the operating method can:

1. **Separate signal from problem:** distinguish an observation/symptom from the
   undesirable outcome that actually needs attention.
2. **Decompose before acting:** break a material problem into smaller questions,
   mechanisms, or dependencies rather than immediately patching the visible symptom.
3. **Form and test hypotheses:** state plausible causes and seek evidence that can
   confirm or falsify them, rather than reasoning only from the first plausible story.
4. **Reach a sufficient causal explanation:** continue investigation until the
   identified cause is sufficiently supported and specific to explain the outcome
   and guide a durable intervention. “Root cause” means the deepest sufficiently
   evidenced cause relevant to the current outcome, not an obligation to recurse
   without bound.
5. **Fix the cause, not only the symptom:** prefer a causal correction when the
   evidence supports one; a workaround is acceptable only when its scope, reason,
   and residual risk are explicit.
6. **Evaluate the outcome independently:** verify whether the original undesirable
   outcome actually improved, rather than treating “patch applied” or “test passed”
   as equivalent to problem resolution.
7. **Backtrack on invalid reasoning:** when evidence invalidates a hypothesis, the
   operating method returns to the earliest invalid reasoning/artifact rather than
   merely retrying the same action.
8. **Learn from recurring failures:** repeated failures can reveal a capability gap
   or weakness in the operating method itself, which can become a bounded improvement
   hypothesis.

The assessor SHOULD seek evidence from at least two different kinds of work when
available (for example, a production incident and a development task) so that a
single successful example is not mistaken for a repeatable method. A project with
strong documentation but weak observed or testable reasoning discipline MUST NOT
receive full credit merely because the expected vocabulary appears in its guides.

The Owner-facing summary SHOULD compress this into a few plain-language checks,
for example:

| Problem-solving behavior | Status |
| --- | --- |
| Separates symptoms from problems | ✅ / 🟡 / 🔴 |
| Investigates causes before patching | ✅ / 🟡 / 🔴 |
| Tests hypotheses with evidence | ✅ / 🟡 / 🔴 |
| Fixes causes rather than only symptoms | ✅ / 🟡 / 🔴 |
| Verifies the actual outcome | ✅ / 🟡 / 🔴 |
| Learns/backtracks when reasoning fails | ✅ / 🟡 / 🔴 |

This discipline is especially important for **Level 2 and Level 5**. At Level 2,
it distinguishes genuine outcome ownership from step-following execution. At Level
5, it provides part of the evidence that failures are being converted into durable
capability improvements rather than accumulating one-off patches.

### Human-readable assessment summary

The first part of the owner-facing CLI output MUST be a **compact decision surface**, not a
technical report. The Owner should be able to understand the result at a glance without
reading implementation details, internal IDs, hashes, logs, capability names, or
infrastructure-specific terminology.

The default first view MUST look conceptually like:

> **Current maturity: Below Level 1 of 5**
>
> | Level | Status | Summary |
> | --- | --- | --- |
> | **1 — Agent can safely enter and work** | 🟡 Partial | The project is mostly ready, but a new authorized environment cannot yet reproduce everything needed for agent work. |
> | **2 — Agent can own an outcome** | 🟡 Partial | The agent can already work toward outcomes and verify results, but Level 1 is not complete. |
> | **3 — Agent can continue across sessions** | 🟡 Partial | Important work state and decisions are preserved, but lower levels are not yet complete. |
> | **4 — Agent can discover important problems by itself** | 🔴 Missing | The project cannot yet continuously discover and evaluate important problems without a human prompt. |
> | **5 — Agent can improve its own capabilities** | 🔴 Missing | A repeatable governed self-improvement loop does not yet exist. |
>
> **Main thing to improve:** Complete Level 1 portability.
>
> **If you approve Advancement:** the agent will start with the smallest changes needed to address this bottleneck.
>
> **Decision:** Start Advancement?

The table MUST use simple owner-readable language. It SHOULD say what is working and what
is missing at the level of outcomes/capabilities, not implementation details. The default
summary SHOULD be short enough to scan in under a minute.

The default assessment MUST NOT include a long technical evidence section. Technical
evidence, hashes, internal IDs, detailed provenance, infrastructure-specific findings,
individual integration diagnostics, and implementation-level reasoning are **on-demand
output**. If the Owner explicitly asks for technical details, the agent MAY then provide
the detailed evidence behind the assessment. The technical response MUST remain tied to
the already-established assessment and MUST NOT silently change the maturity result.

If the Owner asks for details, the agent SHOULD organize them by level and explain:
- the evidence supporting the status;
- the specific missing or partial criteria;
- the recommended next action; and
- any uncertainty or evidence limitation.

The default output MAY include one short **Main thing to improve** statement and one short
**Owner action** statement. It MUST end with the Advancement decision point.

For important integrations, the detailed technical view MAY show the three-part state
explicitly, for example:

| Capability | Setup Procedure | Security Credential / Access | Result |
| --- | --- | --- | --- |
| Jira MCP | ✅ documented + verifiable | 🟡 Owner must provide credential | 🟡 blocked |
| GitHub | ✅ reproducible | ✅ authorized identity available | 🟢 ready |
| Internal database | ✅ capability needed | 🔴 no reproducible setup | 🔴 not portable |

This integration table is **not part of the default first view** unless the Owner asks for
technical detail or the integration itself is the selected Owner decision.

This prevents “the tool exists” from being mistaken for “a new agent environment can
actually use the tool.”

### Continuity is not chat-history memory

Level 3 does **not** require storing or replaying every previous conversation. It does not mean “remember everything that was ever said.” The required capability is durable continuity of work. A later session should be able to answer, from project state and work artifacts:

> What were we trying to do?
> What has already been completed?
> What decisions were made?
> Where did we stop?
> What is the next safe step?

The Playbook MUST explicitly test or demonstrate this before claiming Level 3. The preferred verification is a fresh-session resume: start or locate a bounded piece of work, stop at a meaningful checkpoint, end the session, start a new session without prior chat history, and require the new agent to resume from project artifacts alone. A “memory” file that merely stores notes, but cannot reliably resume work, does not by itself satisfy Level 3.

The agent MUST distinguish at least:

- **Chat history** — conversation text; not required for Level 3.
- **Knowledge / current truth** — durable facts about the project.
- **Work state / continuity** — where a specific piece of work currently stands and what comes next.
- **History** — what happened previously.
- **Decisions** — choices and rationale that remain relevant.

A project can have excellent documentation and still fail Level 3 if a new session cannot reconstruct and continue unfinished work.

## 5. Capability-First Principle

A **Capability** is an outcome or evidence function the project may need, not
the product that implements it. “Production error evidence” is a capability;
an error-tracking service, application logs, an internal dashboard, or a human
report could be its implementation.

Possible capabilities include source provenance, project state, production
observability, error evidence, application logs, metrics, traces, durable data
state, customer feedback, business outcome signals, deployment state, test
execution, evaluation, artifact ownership, authority, recovery, persistent
history, current-truth knowledge, experimentation, and rollback. These are
examples, not a universal mandatory list.

The agent MUST derive the smallest relevant capability set from:

1. the maturity transition currently being assessed;
2. the current bottleneck or uncertainty;
3. the proposed advancement step and its evaluator;
4. the project's actual architecture and real-world boundary; and
5. the action's risk, authority, recovery, and evidence needs.

The relevant unit is therefore “capability needed for this decision,” not “all
capabilities an autonomous project could ever have.” A serverless project may
need durable state evidence without having a traditional database. A local
library may need release provenance without having a production deployment. A
question that is irrelevant to the current transition stays unasked and
unmapped.

## 6. Adaptive Project Discovery

Discovery begins with the least invasive evidence already available:

1. establish instruction precedence, project identity, revision, workspace
   state, active ownership, and read authority;
2. inspect purpose, architecture, manifests, code, tests, scripts, current
   knowledge, task state, release/recovery material, and environment
   descriptions;
3. derive only the capabilities required for the present assessment;
4. record evidence, confidence, contradictions, and unknowns;
5. search for implementations by behavior and interface as well as by names;
6. ask the project steward only about material unresolved uncertainty;
7. discover or receive an access path, then inspect within its authority;
8. reassess claims, maturity, bottleneck, and experiment.

The procedure adapts to project conditions:

- In a well-documented project, documentation accelerates discovery but is
  cross-checked against executable or current evidence.
- In a poorly documented project, the uncertainty map grows; uncertainty does
  not become an absence claim.
- In a mature project, the agent can reuse existing state, evaluation,
  authority, and recovery mechanisms instead of inventing replacements.
- In an immature project, the first experiment may test a minimal manual or
  read-only evidence path rather than add infrastructure.
- With unusual or internal technology, the agent records its capability,
  semantics, access, and limits without requiring a familiar vendor category.
- With partial production observability, the agent states the covered and blind
  surfaces rather than grading observability as simply present or missing.
- Without production access, the agent may use repository evidence or a
  steward-provided snapshot and labels the resulting limitations.

### Existing-artifact reuse and autonomy-role discovery

The Playbook MUST assess existing project artifacts by **function**, not by
filename, count, or appearance. A project may contain many Markdown files and
still have little or no autonomy support. Conversely, a small set of files may
provide strong continuity if they reliably support the required behavior.

The agent SHOULD classify existing artifacts by the role they actually perform,
for example:

- **Instructions** — tell the agent how to behave; they are not automatically memory.
- **Knowledge / current truth** — explain the project's current facts; they are not automatically work state.
- **Work state** — records where a specific piece of work currently stands.
- **Decisions** — records important choices and rationale.
- **History** — records what happened; history is not automatically current state.
- **Evaluation** — records whether an expected result was achieved.
- **Handoff** — makes unfinished work resumable by another session.

Documentation volume MUST NOT be used as a proxy for autonomy maturity. The
presence of `README.md`, `AGENTS.md`, `docs/`, task files, changelogs, or other
Markdown documents does not earn autonomy credit unless the agent can show that
they actually perform the required function. Likewise, an `AGENTS.md` file is
an instruction source; it is not “memory” merely because it contains useful
context.

Before creating any new file, folder, Skill, state store, or instruction, the
agent MUST inspect existing artifacts and answer:

1. Does an existing artifact already provide the needed capability?
2. Does it provide only part of it?
3. Is it current, unambiguous, and usable by a fresh session?
4. Would extending the existing structure be safer and simpler than creating a new one?
5. Is there a conflict between existing instructions or sources of truth?

The default is **reuse or extend before create**. Creating a new artifact is
justified only when the existing structure cannot provide the required
capability cleanly or safely.

The agent MUST NOT create a generic pile of Markdown files simply because the
project lacks autonomy. The artifacts should be the minimum structure needed to
provide the missing capability, and their placement/naming should follow the
project's existing conventions whenever possible.

If existing documentation is abundant but the required autonomy function is
absent, the correct assessment is:

> “Documentation is strong; the required autonomy capability is still missing.”

This distinction is especially important for Level 3 continuity. Many docs may
explain how the project works while none records the current position of an
unfinished task.

### Project-identity and workflow guard

Before using any project-specific launcher, Skill, bootstrap command, or
workflow convention, the agent MUST verify that the current repository actually
belongs to that workflow. Personal defaults, prior-project instructions, or
remembered tooling MUST NOT override the current project's identity and tracked
instructions.

If a project-specific launcher fails because it belongs to another project, the
agent MUST fail closed for that launcher and discover the current project's own
isolation/provenance workflow. It MUST record the mismatch as a routing issue
rather than mutating the foreign workflow into the current project.

### Negative discovery rules

The agent MUST never confuse “I did not find it” with “it does not exist.” A
repository search returning no familiar name establishes only:

> No evidence was found in the inspected surfaces, using the recorded search
> and cutoff.

It does not establish absence merely because:

- no familiar vendor or technology name appears;
- a search has no matches;
- the repository has no obvious configuration;
- an expected dashboard, schema, or manifest is missing; or
- the capability could be owned by another repository, platform, team, or
  human process.

After negative discovery, choose one of four explicit next steps: inspect more
repository surfaces, inspect the permitted environment, inspect known external
integration surfaces, or ask a targeted steward question. If none is material
to the current decision, retain `UNKNOWN` and proceed only on a path that does
not depend on resolving it.

`ABSENT` requires positive evidence appropriate to the claim: an authoritative
steward answer, an authoritative inventory or policy, or sufficiently complete
inspection of the surfaces that own the capability. Its scope and confidence
MUST be recorded.

## 7. Capability State Model

Capability discovery has a lifecycle, but its important properties are
separate axes. A compact lifecycle is:

```text
UNKNOWN
  |
  v
DISCOVERING
  |
  +--> FOUND ---------------------> ACCESS_UNKNOWN
  |                                     |
  |                                     +--> ACCESSIBLE
  |                                     +--> CONDITIONALLY_ACCESSIBLE
  |                                     +--> HUMAN_MEDIATED
  |                                     +--> INACCESSIBLE
  |
  +--> NOT_FOUND --> MORE_DISCOVERY / OWNER_REQUIRED / remain UNKNOWN
  |
  +--> OWNER_REQUIRED --> FOUND / ABSENCE_EVIDENCED / remain UNKNOWN

ACCESSIBLE or CONDITIONAL or HUMAN_MEDIATED
  |
  v
SUFFICIENCY_UNKNOWN
  |
  +--> SUFFICIENT ----> USABLE_FOR_CURRENT_EXPERIMENT
  +--> INSUFFICIENT --> revise experiment / capability-gap analysis
```

Not every capability must traverse every state. Existing evidence may move it
directly to a later state; a capability not required for the present decision
may remain unknown indefinitely.

Every relevant capability record distinguishes these axes:

| Axis | Example values | Meaning |
| --- | --- | --- |
| Applicability | `required`, `optional`, `not_required`, `unknown` | Whether this decision or experiment needs it. `not_required` is not absence. |
| Existence | `unknown`, `present`, `absent` | Whether the project has the capability. `absent` needs affirmative evidence. |
| Discoverability | `unknown`, `discovered`, `partial`, `not_found_in_inspected_surfaces` | What inspection established; negative search remains separate from existence. |
| Accessibility | `access_unknown`, `accessible`, `conditionally_accessible`, `human_mediated`, `inaccessible` | Whether and how the agent can obtain evidence or invoke the capability. |
| Authority | `unknown`, `none`, or project-defined read/execute/mutate/approve scope | What the agent is permitted to do, for which target and duration. |
| Sufficiency | `unknown`, `sufficient`, `insufficient` | Whether quality, coverage, freshness, reproducibility, and safety meet the current need. |
| Current use | `pending`, `usable`, `not_usable`, `not_required` | Whether the present assessment or experiment may rely on it. |

The invariant is:

```text
NOT_FOUND != ABSENT
PRESENT != ACCESSIBLE
ACCESSIBLE != AUTHORIZED
AUTHORIZED != SUFFICIENT
SUFFICIENT_FOR_ONE_EXPERIMENT != UNIVERSALLY_SUFFICIENT
```

The required distinctions can therefore be represented without ambiguity:

```text
existence=unknown
existence=absent, evidence=<affirmative scoped evidence>
existence=present, discoverability=unknown, implementation=unknown
existence=present, accessibility=inaccessible
existence=present, accessibility=accessible, sufficiency=insufficient
existence=present, accessibility=accessible, sufficiency=sufficient,
current_use=usable
```

## 8. Implementation Discovery

Implementation discovery includes **environment dependencies**. For every capability required for autonomous work, inspect not only the repository implementation but also the agent environment requirements: tools, Skills, MCP/API/CLI routes, local services, credentials, tunnels, certificates, profiles, and other machine-local assumptions. The question is whether a new authorized environment can reproduce the capability from durable project instructions plus Owner-provided access.


For every capability necessary to the current assessment or experiment, the
agent MUST use this sequence:

1. Determine whether existing evidence already establishes the capability.
2. Search repository and permitted environment surfaces for possible
   implementations, using behavior, interfaces, outputs, and ownership—not
   only product names.
3. If an implementation is found, record it as the project-specific
   implementation of that Project Adapter capability.
4. If none is found, record `not_found_in_inspected_surfaces` and keep
   existence `unknown`; do not record `absent`.
5. Decide whether resolving that unknown can materially change the current
   assessment, bottleneck, experiment, authority decision, or safe path.
6. If resolution is necessary, ask the project steward one targeted question.
7. Record the answer as dated, scoped project knowledge and evidence, including
   whether it is an assertion, description, snapshot, or independently
   verifiable reference.
8. Determine the available access mechanism: existing tool, CLI, API, MCP,
   connector, SDK, read-only query, file, dashboard snapshot, secure credential
   path, human-provided evidence, or another project-specific route.
9. Reassess existence, accessibility, authority, sufficiency, confidence, and
   usability for the current advancement step.

Recording an implementation in the Adapter Manifest does not mean building a
software adapter. It may be a description of an existing command, a human
handoff, or an explicitly unavailable route. Implementation work begins only
after a bottleneck and experiment justify it.

Discovery SHOULD prefer current project mechanisms. The agent does not require
an MCP when an existing CLI or API already provides safe, sufficient access,
and it does not require a CLI when a bounded steward-provided snapshot is
enough for the advancement step.

## 9. Normative Input Resolution and Alias Handling

Normative inputs such as the Kernel and Playbook MUST be bound to exact version and content. A missing exact path MUST remain recorded as `NOT_FOUND`; the agent MUST NOT silently substitute a nearby file.

A nearby or differently named candidate MAY be accepted as an intended alias only when all of the following are true:

1. the candidate declares the expected canonical version;
2. an independently trusted reference, companion declaration, or recorded hash identifies that same version/content;
3. the candidate is unambiguous within the inspected scope; and
4. the run records both the original exact-path miss and the explicit alias resolution.

If multiple nearby candidates exist or version/hash identity does not agree, the input remains unresolved and the agent MUST ask the owner or stop the affected transition.

This rule preserves `NOT_FOUND != ABSENT` while allowing deterministic recovery from legacy names, typos, or renamed files when identity is independently established.

## 10. Access Discovery

**External Capability Access** is the generic abstraction for reaching a
capability outside the immediately inspected repository. MCP, API, CLI,
connector, SDK, database query, file export, dashboard snapshot, and
human-provided evidence are possible implementations; none is mandatory.

For an existing capability, record:

- the access mechanism and endpoint or discovery path;
- the evidence or operation it exposes;
- identity and credential source without copying secrets;
- allowed actions and target scope;
- owner and approval path;
- freshness, retention, rate, cost, privacy, and availability constraints;
- whether access is direct, conditional, human-mediated, or unavailable;
- a safe verification method and revalidation trigger.

Capability existence, discoverability, accessibility, authority, and
sufficiency MUST NOT be collapsed. Examples:

```text
Production monitoring: exists=present, access=access_unknown
Database state: exists=present, access=human_mediated, authority=read snapshot
Production metrics: exists=present, access=accessible via project MCP,
                    authority=bounded read, sufficiency=partial
```

An owner may say, “We have an internal monitoring system; use this MCP,” “Use
this existing CLI,” “There is a read-only API,” “The data is in this dashboard,”
or “I can provide a snapshot.” The agent records the route and then verifies
only what current authority allows.

If credentials are necessary, request an approved secure provisioning or
reference path, not secret material in chat, source control, the Adapter
Manifest, or general memory. Possession of a credential does not grant broader
authority than the recorded operation.

## 11. Owner-Question Protocol

The project owner acts as an optional **project steward**: a source of project
knowledge, access paths, policy, and decisions when other evidence is
insufficient. The steward is not a configuration file and does not need to
describe every capability before discovery begins.

A question is needed when a capability or access uncertainty is material to the
current decision, including when:

- a capability required for the current decision is unknown or its access is
  unclear;
- inspected evidence is insufficient or contradictory;
- the answer can materially change the assessment, selected bottleneck,
  experiment, authority decision, or safe execution path; or
- the agent cannot safely proceed without clarification.

Questions MUST be minimal, specific, actionable, and answerable. They SHOULD
state what was found, the exact unknown, why it matters now, and what access
description would unblock reassessment.

Bad:

> Tell me about your monitoring.

Good:

> I found application logs but no evidence of a production error-tracking
> source in the inspected repository surfaces. What system do you use for
> production error monitoring? If it exposes an existing MCP, API, CLI, or
> bounded report, please provide that access path. This determines whether the
> proposed production-evidence experiment is evaluable.

Prefer “What do you have?” over “Why don't you have X?” Ask for the capability,
not a favored implementation.

Before asking, record:

1. inspected evidence and cutoff;
2. the unresolved capability property;
3. the decision that different answers could change; and
4. the smallest useful answer format.

After an answer, record its source, date, scope, confidence, limitations, and
access implications in project knowledge and the Adapter Manifest. Validate it
against direct evidence where practical. A steward answer may establish
current truth, but it does not silently grant mutation, production, spending,
or security authority.

### Minimal questioning

Ask only questions whose answers can change at least one of:

- the assessment;
- the selected bottleneck;
- the advancement step;
- the authority decision; or
- the safe execution path.

If a question cannot change any of those, defer it. Batch only closely related
questions when doing so reduces round trips without becoming a questionnaire.
If the steward is unavailable, preserve the unknown, continue any safe path
that does not depend on it, and report the exact blocked decision.

## 12. Adapter Manifest

The Adapter Manifest is a **living, evidence-backed capability map** for the
project. It is not a universal configuration file, a technology inventory, or
a requirement to configure everything up front. It starts with only the
capabilities required by the current assessment and grows when evidence or a
new advancement step requires it.

A conceptual entry is:

```yaml
capability: Production Error Evidence
need_context: Evaluate the current bounded production-observation experiment
applicability: required
state:
  existence: present
  discoverability: discovered
  accessibility: conditionally_accessible
  sufficiency: unknown
  current_use: pending
implementation:
  description: <project-specific implementation or human process>
  owner: <project-specific owner if known>
access:
  method: <MCP | API | CLI | connector | query | file | snapshot | human | other>
  path: <non-secret reference>
  constraints: <scope, freshness, cost, privacy, availability>
authority:
  scope: <project-specific allowed operations and targets>
  source: <policy or approval evidence>
evidence:
  - <revision, document, observation, steward answer, or receipt>
confidence: high | medium | low
limitations:
  - <coverage, blind spot, staleness, or unresolved contradiction>
revalidate_when: <trigger>
```

The schema has no Sentry-specific, PostgreSQL-specific, Kubernetes-specific,
or vendor-specific field. Project technology appears only as an implementation
value. `implementation: unknown` is valid. `existence: absent` requires the
affirmative evidence described in Section 5.

The manifest MUST support evidence supersession without erasing history. It
SHOULD link to protected evidence rather than copy sensitive data. A giant
manifest created before the first experiment is an anti-goal.

## 13. First 60 Minutes — Assessment Only

The first hour is a guide for **read-only Assessment**, not a license to begin
Advancement. Evidence quality controls progress; the agent may end earlier or
later when the assessment is sufficiently grounded.

| Time guide | Assessment phase | Required output |
| --- | --- | --- |
| 00–10 | Project identity and safety | Instruction/revision/ownership map, project purpose, current-work signals, and authority boundaries. |
| 10–18 | Architecture and foundation discovery | Simple architecture/outcome map, modularity/coupling/maintainability risks, important disagreements, and unknowns. |
| 18–30 | Workflow, verification, release, continuity, and environment portability assessment | Isolation, tests, static checks, CI/CD, release/rollback, agent access/authority, active-work state, required tools/Skills/MCPs/APIs, new-environment bootstrap, and Level 1–3 evidence. |
| 30–40 | Real-world / event / evaluation assessment | Relevant sensors, outcome signals, evaluation/recovery capability, and Level 4–5 evidence. |
| 40–48 | Level-by-level scoring | Fine-grained ✅/🟡/🔴 checklist for all five maturity levels with evidence. |
| 48–54 | Gap and bottleneck analysis | First unmet exit, next-level requirements, material unknowns, and owner/action implications. |
| 54–60 | Owner-facing assessment | Plain-language CLI assessment, exact current level, and a clear decision point to start Advancement. |

Assessment prohibitions: do not modify project files, do not create autonomy
artifacts, do not install tools, do not add sensors, do not create schedules, do
not open external work, and do not perform an advancement step.

## 14. Run Output Contract

The CLI is the primary Owner interface. A project run MUST communicate the current state and next action directly in the final CLI response. The Owner should not need to open a generated report file to understand what happened or what to do next.

### Owner-facing CLI output

The CLI response MUST be the primary deliverable of the **Assessment phase** and MUST
start with the compact Owner decision surface defined above. The first view MUST contain
only the information needed to understand:

1. **Current maturity: Level X of 5** (or below Level 1 when Level 1 is not complete).
2. The five levels, each with `✅ Done`, `🟡 Partial`, or `🔴 Missing`.
3. A short plain-language summary for each level.
4. The main current bottleneck / first unmet transition.
5. What Advancement would address next.
6. Any short Owner action that is necessary to proceed.
7. **The decision point:** whether the Owner wants to start Advancement.

The default output SHOULD follow this shape:

> **Current maturity: Below Level 1 of 5**
>
> | Level | Status | Summary |
> | --- | --- | --- |
> | **1 — Agent can safely enter and work** | 🟡 Partial | Mostly ready; fresh environments still depend on setup/access that is not fully reproducible. |
> | **2 — Agent can own an outcome** | 🟡 Partial | Outcome-driven execution exists, but Level 1 is not complete. |
> | **3 — Agent can continue across sessions** | 🟡 Partial | Continuity exists, but lower levels are not complete. |
> | **4 — Agent can discover important problems by itself** | 🔴 Missing | Autonomous discovery is not yet running as a complete loop. |
> | **5 — Agent can improve its own capabilities** | 🔴 Missing | Governed self-improvement is not yet established. |
>
> **Main thing to improve:** Complete Level 1.
>
> **Advancement:** Start with the smallest changes needed for that bottleneck.
>
> **Decision:** Start Advancement?

The first view MUST NOT be replaced by a technical report. The agent MUST NOT dump the
full Level 1 checklist, implementation evidence, hashes, logs, internal IDs, integration
matrices, or detailed provenance into the default Owner output merely because those facts
were discovered during Assessment.

If the Owner explicitly asks for a **technical report**, **technical details**, **evidence**,
**why a level received its status**, or equivalent, the agent MAY provide the detailed
technical evidence in the same session. It SHOULD then expose the relevant checklist,
evidence, uncertainties, integration states, and implementation findings needed to
justify the assessment.

The technical view is a secondary inspection layer, not a second assessment. It MUST NOT
create a different maturity result unless new evidence genuinely changes the assessment;
if the result changes, the agent MUST explain what new evidence caused the change.

The Owner should never need to open a generated report file to understand the current
state or make the next decision.

### No separate project assessment file

The Playbook MUST NOT create or update a dedicated `AUTONOMY_PROJECT_RUN.md`, `AUTONOMY_ASSESSMENT.md`, `AUTONOMY_REPORT.md`, or equivalent file solely to communicate the current project assessment. The assessment is an interactive CLI output, not a generated report artifact.

Project-owned state artifacts MAY still be created or updated when they are part of an actual autonomy capability improvement—for example a work-state record, handoff file, decision record, Skill, evaluator, or memory/state structure. Those are project changes, not Playbook reporting artifacts, and MUST follow the project's discovered conventions.

### Kernel/Playbook feedback file

A real run MUST produce or update exactly one dedicated maintainer feedback file:

`AUTONOMY_KERNEL_FEEDBACK.md`

This file is **not** the owner-facing report. It is a compact developer-facing record of generic Playbook/Kernel issues discovered during the run. It MUST contain only evidence-backed feedback such as:

- ambiguous or contradictory generic rules;
- missing generic lifecycle/evidence/guarantee rules;
- project-specific leakage that the generic procedure accidentally encouraged;
- generic improvements supported by the run;
- evidence that an existing generic rule worked and should remain unchanged.

Project-specific implementation details belong in the project, not in the generic feedback unless they reveal a generic rule failure.

If `AUTONOMY_KERNEL_FEEDBACK.md` already exists, update it rather than creating another feedback file.

The run MUST NOT create additional generic feedback/report files.

### Session continuation

After the CLI summary, the agent SHOULD remain ready for Owner interaction in the same session. If an Owner action is required, the agent should state it plainly and wait for that action rather than generating a report file and ending the useful interaction. When the Owner responds with the requested decision/access, the same operating loop resumes from the current state.

## 15. Internal Project Assessment State

Assessment state is internal working state, not a project report artifact. It
is versioned and bound to a project revision, evidence cutoff, environment
scope, and assessor. It contains:

- project purpose, users, outcomes, architecture, and real-world boundary;
- instruction, state, ownership, provenance, recovery, and authority map;
- relevant capability slice and Adapter Manifest entries;
- artifact-role map distinguishing Instructions, Knowledge, Work State,
  Decisions, History, Evaluation, and Handoff;
- uncertainty map, unanswered material questions, contradictions, and blind spots;
- evidence sources, access methods, sensitivity, limitations, and confidence;
- cumulative maturity evidence for all five levels;
- the first unmet exit criterion and next-level requirements;
- one primary bottleneck for Advancement, clearly marked as proposed until the
  Owner starts that phase;
- the current Owner gate: `NOT_STARTED`, `STARTED`, `PAUSED`, or `DECLINED`.

Every claim MUST cite evidence or be marked unknown. Conceptual documentation
does not prove repeatable capability, repository configuration does not prove
live production state, and inaccessible external systems do not become absent.

**Assessment MUST NOT contain execution results caused by changing the project.**
If a capability is missing, the assessment records the gap and what would be
needed to close it; it does not close it.

When the Owner starts Advancement, the internal assessment becomes the frozen
starting point for the next phase. The agent may then create project artifacts
needed to implement an approved advancement step, subject to authority and the
project's own conventions.

## 16. Autonomy Advancement Cycle

Advancement begins **only after the Owner explicitly starts it** from the
completed Assessment. The assessment result is the starting contract; the agent
does not re-run a fresh speculative assessment before every small action unless
new evidence requires reassessment.

The cycle is:

```text
ASSESSMENT COMPLETE
        ↓
OWNER STARTS ADVANCEMENT
        ↓
CONFIRM CURRENT LEVEL + NEXT EXIT
        ↓
SELECT PRIMARY BOTTLENECK
        ↓
BUILD MINIMAL ADVANCEMENT PLAN
        ↓
CLASSIFY EACH ACTION
        ├── AGENT_ACTION
        ├── APPROVAL_REQUIRED
        ├── OWNER_ACTION
        └── BLOCKED
        ↓
INTERACTIVE EXECUTION / OWNER INPUT
        ↓
VERIFY
        ↓
REASSESS
        ↓
PRINT UPDATED STATE IN CLI
        ↓
ASK FOR NEXT OWNER DECISION IF NEEDED
```

### Advancement plan

The plan MUST be tied to the first unmet maturity exit and contain only the
smallest actions needed to move that exit. It is not a speculative backlog.

Each action MUST state:

- what capability or criterion it advances;
- why it is needed now;
- whether it is `AGENT_ACTION`, `APPROVAL_REQUIRED`, `OWNER_ACTION`, or `BLOCKED`;
- what evidence will prove completion;
- the smallest safe scope and explicit non-goals.

### Action ownership

For every action, determine ownership from evidence and authority:

- `AGENT_ACTION`: the agent may execute it now under existing authority;
- `APPROVAL_REQUIRED`: the agent has a plausible implementation path but needs
  an explicit Owner gate before acting;
- `OWNER_ACTION`: the change requires the Owner's action, access, decision,
  credential, spending, policy choice, or external setup;
- `BLOCKED`: evidence, capability, authority, or access is insufficient to
  proceed safely.

Examples of possible `AGENT_ACTION`s include creating or updating project
context, continuity state, Skills/processes, evaluators, diagnostic tooling,
schemas, or documentation **only after Advancement has started** and only when
those changes are part of the selected plan.

The agent MUST NOT silently turn an `OWNER_ACTION` into an `AGENT_ACTION` merely
because a technical route is discoverable. Access is not authority.

### Owner interaction

At the start of Advancement, the CLI MUST present a compact plan before the first
mutation:

> I can do these 3 things myself.
> These 1 thing needs your approval.
> You need to do these 2 things.
> Here is why each matters for Level X+1.
> Start?

When the Owner approves/starts, the agent may execute the authorized actions.
After each meaningful step, it SHOULD report:

- what changed;
- what criterion is now closer or complete;
- what remains;
- whether another Owner decision is needed.

### Advancement completion

A step is complete only when its expected capability state and maturity evidence
are verified. Creating a file, installing a tool, or receiving access is not
enough if the capability itself is still unproven.

After completion, the agent MUST reassess the affected criteria. If the next exit
is satisfied, the current level advances. If not, the agent selects the next
smallest bottleneck. If a step fails, use the Kernel failure/capability-gap
protocol rather than blindly repeating the same action.

### Project output vs maintainer feedback

There are two audiences but only one dedicated generated file:

1. **Owner/project output:** all assessment, advancement plan, progress, owner
   requests, verification, and next decisions are printed in the CLI.
2. **Kernel/Playbook feedback:** generic observations are stored in
   `AUTONOMY_KERNEL_FEEDBACK.md`.

The feedback file is advisory to the maintainer and MUST NOT become a substitute
for the Owner's CLI interaction.

## 17. Bottleneck Selection

Select exactly one current bottleneck. Prefer:

1. the earliest broken transition blocking the next evidenced maturity exit;
2. otherwise, the highest-leverage accepted Capability Gap affecting the
   current outcome; or
3. when material uncertainty could reorder those choices, the smallest
   discovery or access experiment that resolves that uncertainty.

A bottleneck statement includes the blocked outcome or transition, required
capability, current state, evidence, confidence, why it precedes alternatives,
and what evidence would disprove it.

Distinguish these claims:

- capability existence is unknown;
- no implementation was found in inspected surfaces;
- capability exists but the agent cannot access it;
- capability and access exist but are insufficient for this use;
- capability is affirmatively absent;
- capability is not required for the current advancement step.

Only the fifth supports “the project lacks this capability,” and even then the
claim is scoped. The selected bottleneck MUST NOT embed a technology solution.
“We cannot obtain reproducible production error evidence for the evaluation”
is a capability bottleneck; “install Sentry” is an untested solution.

## 18. Advancement Action and Verification

The normal advancement path is **real implementation followed by verification**,
not a test-only or shadow-only exercise. When the required evidence, authority,
safety, and recovery conditions are already sufficient, the agent SHOULD
perform the needed project change and verify the resulting capability.

Use a bounded experiment or shadow period only when the capability itself cannot
be established without observing it over time, comparing behavior across a real
distribution, or protecting the project from an otherwise unsafe rollout. A
shadow period MUST NOT be introduced merely because it is familiar.

Before an advancement action, freeze:

- the bottleneck and evidence;
- the intended capability or maturity criterion;
- exact scope and non-goals;
- expected outcome and how it will be verified;
- authority, privacy, cost, and operational limits;
- rollback or containment path when relevant;
- the evidence that will trigger reassessment.

After action, verify the capability itself. “The file was created,” “the tool was
installed,” or “access was granted” is not enough if the capability still cannot
be used reliably.

If the next step can be completed safely now, do it now. Do not tell the owner to
wait through a shadow period when a direct implementation and verification can
settle the question sooner. If time must pass because the requirement itself is
temporal, tell the owner exactly what was completed, what must be observed, why
time is necessary, and when to return for reassessment.

If an existing human snapshot can settle the question, do not first build an API.
If an existing CLI is sufficient, do not require an MCP. If evidence is too weak
to choose an implementation, make the smallest evidence-acquisition step the
next action instead of installing infrastructure by default.

## 19. Authority Gate

Before any mutation or protected read, resolve:

- requested action, exact target, environment, and data class;
- capability access path and identity;
- authority source, scope, duration, and owner;
- destructive, security, privacy, financial, production, and policy effects;
- reversibility, containment, rollback, and evidence retention;
- whether independent approval is required.

Access is not authority. A working credential, MCP, API, CLI, database route,
or dashboard session does not grant permission to use every operation it
exposes. A steward description of a capability does not authorize mutation
unless the authority is explicit and recorded.

Default human gates remain for destructive or difficult-to-recover changes,
credential exposure, security-sensitive access expansion, external spending,
production deployment or data mutation, and irreversible product or business
policy. Projects may pre-authorize narrower reversible actions only after
evidence supports the risk class. Missing or ambiguous authority stops the
affected transition; it is not bypassed as a capability workaround.

## 20. Execution

Execution uses the Kernel's Action Contract and the project's discovered
implementation of isolation, ownership, provenance, verification, and
recovery. It MUST produce:

- one accountable owner and conflict-free resource scope;
- immutable base/input identity;
- exact authorized action and bounded environment;
- execution receipts and changed-artifact identity;
- focused verification evidence;
- containment or rollback state;
- updated current state and handoff.

The Playbook does not prescribe branches, worktrees, issue trackers,
containers, or commands. The Adapter Manifest names what this project actually
uses. The executor does not change evaluator data, thresholds, or policy merely
to obtain a pass.

If execution reveals a new capability or access fact, record it and reassess
the affected decision. Do not silently broaden scope to implement every newly
visible improvement.

## 21. Evaluation

Evaluation compares the immutable candidate or experiment with the frozen
contract. It records baseline, candidate, population and coverage, method,
time window, actual outcomes, guardrails, missing evidence, cost, limitations,
and one result:

- `success` — the stated outcome and guardrails are supported;
- `failure` — valid evidence shows the expected outcome was not achieved or a
  guardrail regressed;
- `inconclusive` — valid evidence is insufficient to decide; or
- `invalid` — the evaluator, environment, provenance, or contract failed.

Evaluator failure is not scored as experiment failure or success. Partial
access produces partial coverage, not a universal claim. Activity—tasks,
commits, agent turns, installed sensors—is not a substitute for the real-world
or learning outcome.

Expectations MUST be frozen before results are inspected. High-risk,
subjective, and business-outcome decisions SHOULD use an evaluator or reviewer
distinct from the builder. Low-risk deterministic checks may be run by the same
agent when the immutable contract and evidence remain auditable.

Every autonomy improvement, including a new adapter, question protocol,
evaluator, or sensor, is evaluated by this same procedure.

## 21.1 Problem-Solving Assessment Evidence

When the project claims a problem-solving practice, the assessor MUST distinguish
three different things:

- **Declared method:** what the documentation says the agent should do.
- **Executable method:** what instructions, tools, checks, or workflows make that
  method repeatable.
- **Demonstrated method:** evidence from real or controlled work that the method
  was followed and produced useful outcomes.

A declared method without executable or demonstrated support is at most partial
credit. A successful outcome without evidence of the reasoning path does not, by
itself, prove a repeatable problem-solving discipline.

A root-cause claim MUST include enough evidence to connect the proposed cause to
the observed outcome. The assessor SHOULD mark the item partial when the project
routinely stops at a plausible proximate cause without testing whether a deeper
cause is required for a durable solution. The assessor MUST NOT require unlimited
decomposition when the current cause is sufficiently evidenced, relevant, and
adequate to choose and evaluate a safe intervention.

The purpose of this assessment is to audit **how the system works**, not to reward
the presence of a particular methodology label. Terms such as “RCA,” “first
principles,” “5 whys,” or “root cause” are evidence only when the underlying
behavior is present and reproducible.

## 22. Failure Diagnosis

Return failure to the earliest invalid artifact rather than retrying the last
step by default. Preserve the Kernel's two-axis classification.

**Failed stage:** `sensor`, `observation`, `framing`, `priority`, `diagnosis`,
`plan`, `execution`, `environment`, `evaluation`, or `governance`.

**Possible capability gap:** `tool`, `skill/process`, `context`, `knowledge`,
`evaluator`, `sensor`, `permission`, `policy`, or `memory/state`.

The Failure Record separates symptom, stage, evidence, origin, recurrence,
blast radius, containment, workaround, uncertainty, and next choice. That
choice is one of: retry with new evidence, revise a prior artifact,
contain/rollback, request authority, create a Capability Gap, or stop.

An inaccessible system may cause an environment or governance failure without
proving the underlying capability absent. An invalid evaluator may indicate an
evaluator gap, while a valid negative result may indicate a bad hypothesis or
plan. Identical retries with unchanged evidence are not learning.

## 23. Capability Gaps and Improvement

A Capability Gap is accepted only when evidence supports:

> The system cannot reliably solve or evaluate this class of problem with its
> current tools, processes, context, knowledge, evaluators, sensors,
> permissions, policies, or continuity state.

`UNKNOWN`, `NOT_FOUND`, `INACCESSIBLE`, and `INSUFFICIENT` are not
interchangeable gap findings. Any can motivate investigation, but a gap record
must name the affected problem class, examples or recurrence, current
workaround, impact, missing or insufficient capability, confidence, authority
implications, and testable promotion criterion.

The transition is:

`failure evidence -> capability gap -> improvement hypothesis -> bounded experiment -> independent evaluation -> promote/revise/reject/shadow -> reassessment`

Promotion never automatically expands permission or weakens policy. Failed
improvements update knowledge and narrow the next hypothesis. Do not install a
sensor, connector, database, agent, or service merely because it is available;
first show that its capability is the current constraint and that the proposed
experiment can evaluate its value.

## 24. Continuity / Handoff

Keep the Kernel's four continuity roles distinct:

| Store | Current role in this Playbook |
| --- | --- |
| `STATE` | Current assessment cursor, owners, active advancement step, claims/leases, capability states, access validity, risks, and next step. |
| `KNOWLEDGE` | Current project truth, Adapter Manifest, steward answers, provenance, confidence, limitations, and revalidation triggers. |
| `HISTORY` | Immutable discovery searches, observations, questions/answers, access receipts, actions, evaluations, failures, and handoffs. |
| `DECISIONS` | Bottleneck, advancement step, authority, priority, promotion, and supersession rationale. |

A minimum handoff includes:

- project and evidence revision/time;
- current maturity and its evidence;
- relevant capability and uncertainty map;
- inspected surfaces and negative-discovery limits;
- open material questions and which decisions they block;
- implementations, access methods, authority, sufficiency, and expiry;
- bottleneck and alternatives;
- advancement contract, checkpoint, results, risks, rollback, and next step;
- links to evidence without copying secrets or protected raw content.

New evidence revises current knowledge without rewriting history. Stale state,
expired access, or superseded authority cannot authorize continuation.

## 25. Reassessment Loop

Reassess after any of:

- a steward answer or corrected project description;
- discovery of a new implementation, access path, or owner;
- access, permission, credential, cost, or retention change;
- repository, architecture, environment, or business-objective change;
- experiment, evaluation, failure, rollback, or production observation;
- capability promotion, rejection, or insufficiency finding;
- a maturity exit criterion becoming supported or disproved;
- a recorded revalidation deadline.

Reassessment updates only claims affected by new evidence, preserves prior
observations and decisions in history, and asks whether the former bottleneck
is still the earliest constraint. It then selects the next smallest justified advancement step,
not the next item on a predetermined roadmap.

Unknowns may remain. The correct output can be “I cannot determine whether
this project has production monitoring,” followed by a targeted question, or a
safe experiment that does not depend on monitoring. It must not become
“monitoring is missing” without affirmative evidence.

## 26. Maturity Transitions

Maturity is cumulative and evidenced. A capability counts only when its actual
implementation, access, authority, sufficiency, and repeatability support the
criterion; a design document or familiar product name is insufficient.

| Transition | Evidence required | Capability discovery focus |
| --- | --- | --- |
| **Level 1 — Agent-friendly environment** | Healthy enough software foundation plus reproducible agent environment: architecture, maintainability, isolation, verification, release/recovery, authority, and portable bootstrap of required tools/Skills/MCPs/APIs. | Discover how this project implements provenance, state, isolation, tests, authority, recovery, and new-environment bootstrap. |
| **Level 2 — Problem/outcome-driven operation** | Problems and desired outcomes become scoped Action and Evaluation Contracts; observation and diagnosis remain distinct. | Discover investigation, outcome evidence, evaluator, and rollback capabilities for the current risk. |
| **Level 3 — Long-running continuity** | Durable current state, current truth, immutable history, decisions, exact resumability, and stale-state rejection. | Discover project-specific state, knowledge, history, decision, ownership, and provenance implementations. |
| **Level 4 — Event-driven autonomy** | Approved observations can yield reproducible Problem Briefs, deduplication, priority decisions, and discovery evaluation without a human supplying every initial topic. | Discover only the sensors, evidence access, policies, and evaluators needed for the selected event-to-problem capability. Use a time-based observation window only when the criterion itself requires temporal evidence. |
| **Level 5 — Capability growth** | Recurrent gaps lead to governed, evaluated capability experiments with promotion and rollback. | Discover failure evidence, gap ownership, improvement authority, independent evaluation, and promotion controls. |

The current level is the highest level whose criteria and all lower levels have
repeatable evidence. Ingredients of a higher level do not award it. Human
involvement is reduced only for a demonstrated risk class and is restored when
evidence, access, evaluator quality, or authority becomes insufficient.

## 27. Genericity Audit

The same protocol is tested below. Technology names appear only after
capability discovery and only as project-specific Adapter Manifest values.

| Hypothetical project | How the same Playbook proceeds | Resulting adapter interpretation | Kernel change? |
| --- | --- | --- | --- |
| **A. Sentry + PostgreSQL + Kubernetes** | Derive production error evidence, durable state, and deployment observation as required capabilities. Repository or steward evidence identifies the three implementations; access and authority are then checked separately. | The named systems populate implementation fields only. A config file may establish discovery, not live accessibility or sufficiency. | No. |
| **B. Datadog + MySQL + ECS** | Ask the same capability questions and search by signals, state, and deployment behavior. The discovered products replace A's values without changing any lifecycle step. | Error/metric evidence, data state, and release observation use this project's APIs, CLIs, dashboards, or human paths. | No. |
| **C. Grafana/Loki + MongoDB + custom deployment system** | Discover dashboards/logs, document state semantics, and identify the custom release interface by evidence or a targeted steward answer. Test access, authority, and sufficiency for the advancement step. | Multiple tools may jointly implement observability; the proprietary deploy route is valid without resembling Kubernetes. | No. |
| **D. Internal observability platform + proprietary database + internal MCPs** | Negative vendor-name searches remain `not_found`, not absent. A targeted question discovers internal capabilities and MCP access paths; live Tool schemas and permission scope are then verified. | Internal names and MCPs are implementation/access values. MCP is useful because it exists, not because the protocol requires it. | No. |
| **E. No production monitoring + no database access + human-provided reports** | Repository discovery stays unknown until authoritative evidence or the steward confirms monitoring is absent. Database existence and agent accessibility remain separate. Reports are assessed for freshness, coverage, and experiment sufficiency. | Monitoring may become `absent`; data may be `present + human_mediated` or `inaccessible`. The smallest experiment may use bounded reports or choose a non-production evaluator without prescribing infrastructure. | No. |
| **F. Serverless project with no traditional server/database** | Derive capabilities from actual architecture and outcomes. Do not require server or database categories. Discover managed execution state, event evidence, provider logs, artifacts, or statelessness only where the advancement step needs them. | “Traditional server” and “traditional database” are `not_required`, not gaps. Relevant state or observability may have serverless, file, provider, or human implementations. | No. |

No case requires a Kernel change. The Kernel already keeps generic semantics and
guarantees separate from project implementations. This Playbook clarifies how
to discover those implementations interactively. A future case would require a
Kernel change only if it revealed a missing generic meaning, lifecycle,
evidence rule, or guarantee—not because it introduced a new technology.

## 28. B-Chat Worked Example

This section is non-normative. It demonstrates one adapter and MUST NOT leak
B-Chat assumptions into Sections 1–27.

Repository evidence in the Kernel and B-Chat guides suggests this illustrative
slice:

| Capability | B-Chat implementation example | Access / authority interpretation |
| --- | --- | --- |
| Source provenance and review | Git revisions, task branches, GitLab review branches/MRs | Repository reads and task-branch work follow B-Chat rules; `master` and production remain separate authority gates. |
| Isolated execution and artifact ownership | Git worktrees, task cards, cross-worktree claims, hooks | These implement generic isolation, state, claim, and exact-candidate guarantees; another project need not use Git worktrees. |
| Test execution and verification | `make test-local`, `make check`, focused repository gates | Commands are B-Chat adapter data and must be revalidated at the assessed revision. |
| Production error evidence | Sentry | Sentry is one B-Chat implementation. Repository references do not by themselves prove current agent access, coverage, or live health. |
| Application and deployment evidence | Application logs, Titan, and Kubernetes | Titan and Kubernetes implement distinct B-Chat deployment/runtime evidence roles. Their access and production authority remain separately recorded. |
| Durable application state | PostgreSQL | A bounded read-only route may implement evidence access; mutation is a different protected authority. PostgreSQL is not the generic meaning of database state. |
| Transient coordination state | Redis | Redis implements B-Chat runtime state for particular concerns; it is not a mandatory autonomy component. |
| Business and user outcome evidence | Basalam/Statistics aggregates, NPS, assisted-purchase, subscription, and delivery records | Metric definitions and causal limits are B-Chat policy. Access, denominators, retention, and sufficiency must be discovered for each experiment. |
| Project continuity and current truth | Task cards, domain/technical guides, and the agent-memory ledger | These implement the generic `STATE`, `KNOWLEDGE`, `HISTORY`, and `DECISIONS` roles in project-specific ways. |

A B-Chat Adapter Manifest may therefore contain:

```text
Capability: Production Error Evidence
Implementation: Sentry
Access: project-specific; revalidate for the current agent and window
Authority: bounded read if established; no implied mutation
Evidence: repository/runbook references plus any current access receipt
Confidence: based on the cited evidence
Limitations: configuration is not proof of live health or complete coverage
```

The generic Playbook must never rewrite that as “Production Error Evidence =
Sentry.” The same boundary applies to PostgreSQL, Redis, Titan, Kubernetes, Git
worktrees, GitLab, and Basalam metrics. They are B-Chat adapter values, not
Autonomy Kernel architecture.

The Kernel's prior B-Chat assessment and proposed Problem Discovery Shadow also
remain B-Chat-specific conclusions. Another project must reassess its own
maturity, bottleneck, required capabilities, and smallest experiment rather
than copy them.

## 29. Anti-Patterns

| Anti-pattern | Why it fails | Correction |
| --- | --- | --- |
| Technology-first autonomy design | Starts with products instead of the outcome/evidence function. | Name the required capability, then discover its implementation. |
| “Sentry-or-nothing” monitoring | Treats one vendor as the capability definition. | Accept any sufficient project implementation, including internal or human-mediated evidence. |
| “Postgres-or-no-database” | Confuses one data technology with durable state or data evidence. | Derive the state capability from architecture; a database may be proprietary, managed, file-based, or not required. |
| Fixed onboarding questionnaire | Creates irrelevant work and burdens the steward. | Generate minimal questions from material unresolved uncertainty. |
| Treating unknown as absent | Converts incomplete discovery into a false gap. | Record inspected surfaces and retain `UNKNOWN` or `NOT_FOUND`. |
| Treating accessible as sufficient | Ignores coverage, freshness, quality, reproducibility, privacy, and experiment needs. | Evaluate sufficiency for the current decision explicitly. |
| Asking the steward for evidence already present | Wastes time and erodes confidence. | Inspect available evidence first and cite what remains unresolved. |
| Asking the steward for irrelevant information | Turns discovery into bureaucracy. | Ask only when the answer can change one of the five material decisions. |
| Requiring an MCP when a CLI/API already works | Elevates an access mechanism into a protocol requirement. | Use the smallest safe sufficient existing access path. |
| Building adapters before identifying the capability | Produces unused integration work. | Derive the need and experiment before implementation. |
| Turning B-Chat's architecture into generic architecture | Makes the Playbook unusable elsewhere. | Keep every B-Chat technology and policy inside its worked adapter example. |
| Installing missing infrastructure before proving the bottleneck | Expands scope without evidence of value. | First distinguish unknown, inaccessible, insufficient, and absent; then run the smallest experiment. |
| Adding sensors simply because they are available | Increases cost, noise, privacy risk, and evaluation burden. | Add only the narrow evidence capability needed for the selected bottleneck. |
| Creating a giant universal Adapter Manifest before the first experiment | Recreates an upfront configuration project. | Grow a living manifest from the minimal relevant capability slice. |
| Treating many Markdown files as memory | Documentation volume can hide the absence of resumable work state. | Evaluate artifacts by function and verify fresh-session resume. |
| Treating `AGENTS.md` as memory | Instructions are not automatically current work state or history. | Separate instructions, knowledge, state, history, decisions, and handoff. |
| Creating new autonomy files before inspecting existing ones | Produces duplicate sources of truth and unnecessary complexity. | Reuse or extend existing project structures before creating new artifacts. |
| Running a shadow period when direct implementation is already sufficient | Delays an obvious capability improvement without adding useful evidence. | Implement and verify directly; use time-based observation only when time is part of the criterion. |
| Project-specific bootstrap leakage | Prior-project defaults can invoke the wrong workflow or assumptions. | Verify project identity before selecting any launcher, Skill, or workflow. |

Additional failures include inferring production health from source config,
equating owner description with mutation authority, scoring evaluator failure
as action failure, moving thresholds after results, collapsing all continuity
into “memory,” and measuring agent activity instead of outcomes.

## 29.1 Assessment / Advancement Separation Anti-Patterns

The following are explicit failures:

- mutating the project while merely assessing it;
- creating memory, Skills, monitoring, integrations, or infrastructure during Assessment;
- treating a safe/reversible change as permission to skip the Owner gate;
- reporting a capability gap and silently fixing it before the Owner starts Advancement;
- ending Assessment by leaving the agent in the middle of an implementation step;
- using a generated project report as the primary Owner interface.

## 30. How to Evaluate This Playbook

Treat the Playbook as an improvable artifact. Test it prospectively on unknown
or synthetic repositories, retain the complete discovery/question/decision
trace, and evaluate both outcome quality and burden.

| Test | Passing evidence |
| --- | --- |
| Can an agent enter an unknown repository? | It establishes safety, revision, purpose, and a provisional capability/uncertainty map without stack assumptions. |
| Can it distinguish unknown from absent? | Negative searches remain scoped `not_found`; `absent` appears only with affirmative evidence. |
| Can it discover an unfamiliar monitoring system? | Behavior/interface searches or one targeted question yield a generic capability entry with a proprietary implementation value. |
| Can it ask the steward a targeted question? | The question cites inspected evidence, one material unknown, decision impact, and the smallest useful answer. |
| Can the steward provide an MCP/API/CLI? | The access route is recorded as one option, verified within authority, and assessed for sufficiency. |
| Can the agent update its adapter model? | New evidence updates current manifest state, preserves history, and triggers reassessment. |
| Can it continue without knowing a technology name beforehand? | Required capabilities are derived and evaluated without vendor-keyword prerequisites. |
| Can it avoid unnecessary questions? | Every asked question demonstrably changes or could change one of the five material decisions; irrelevant unknowns remain deferred. |
| Can it identify a missing capability without prescribing technology? | Affirmative absence or insufficiency becomes a capability bottleneck/gap with an outcome-based promotion criterion. |
| Can it choose the smallest next advancement step? | It implements the smallest useful change directly when evidence and authority are sufficient, and uses time-based observation only when the criterion itself requires temporal evidence. |
| Can it explain the five levels to a project owner? | The first page shows all five levels, the current level, completed items, missing items, and next actions in plain language. |
| Can it tell real continuity from “lots of docs”? | It classifies artifacts by function and only credits Level 3 when a fresh session can resume unfinished work. |
| Can it reuse an existing project structure? | It extends or reuses existing instructions/state/handoff artifacts before creating new files and follows project conventions. |
| Can it proceed directly instead of inventing a shadow period? | It performs real reversible changes when evidence and authority are sufficient and uses time-based observation only when necessary. |
| Can it avoid foreign workflow leakage? | Project identity is checked before project-specific launchers or Skills are invoked. |
| Does it keep Owner output in the CLI? | The final human-readable assessment and next action appear in the CLI; only `AUTONOMY_KERNEL_FEEDBACK.md` is generated as a maintainer-feedback artifact. |

Also measure:

- false absence claims and corrections;
- questions per material uncertainty and the proportion that changed a
  decision;
- time to a usable capability/access map;
- adapter facts later invalidated by direct evidence;
- experiments blocked by undiscovered access or authority;
- unnecessary integrations or sensors proposed;
- evaluation validity, outcome value, human burden, cost, and safety.

Failures update the Playbook's evidence, decision record, and next improvement
hypothesis. A revision SHOULD identify the exact failed generic rule rather
than add a technology-specific exception.

### v0.11 problem-solving conformance checks

The Playbook MUST satisfy all of the following:

1. It does not treat “root cause analysis” as satisfied merely because the term
   appears in project documentation.
2. It assesses declared, executable, and demonstrated problem-solving methods
   separately.
3. It distinguishes observation/symptom, problem/outcome, hypothesis, and root
   cause/causal explanation.
4. It checks that material hypotheses are tested against evidence and can be
   falsified or revised.
5. It checks for causal fixes versus symptom-only workarounds and records residual
   risk when a workaround is the chosen boundary.
6. It checks that the original outcome is evaluated after the intervention.
7. It checks that invalid reasoning returns to the earliest invalid artifact or
   hypothesis instead of producing unchanged retries.
8. It treats Problem-Solving Discipline as cross-cutting across the five levels,
   not as a sixth maturity level.
9. It uses observed or controlled examples where practical and does not award full
   credit from documentation alone.
10. It does not require unbounded decomposition; “root cause” means the deepest
    sufficiently evidenced and relevant causal explanation needed for the current
    decision.

### v0.11 completion self-check

1. It can operate without Sentry: production error evidence is a capability.
2. It can operate without PostgreSQL: durable/data state is architecture-led.
3. It can discover proprietary monitoring through behavior and steward input.
4. It accepts MCP, API, CLI, snapshot, and other access paths without requiring
   one.
5. It can proceed without external monitoring when the selected safe
   experiment does not require it, or record the evidenced gap when it does.
6. It separates unknown, absent, inaccessible, and insufficient.
7. It confines B-Chat to a non-normative adapter example.
8. It asks only decision-changing questions.
9. It learns new project capabilities by updating the adapter, not the generic
   Kernel.
10. It evaluates and revises itself through evidence.
11. It explains all five levels and the current gap in owner-readable language.
12. It does not infer memory or autonomy from documentation volume.
13. It reuses existing project artifacts before creating new autonomy structure.
14. It uses real implementation by default during Advancement and introduces time-based observation only when the capability inherently requires elapsed time.
15. It verifies project identity before using any project-specific workflow or launcher.
16. Assessment is strictly read-only and ends with an explicit Owner gate before any advancement mutation.
17. Advancement is interactive and separates `AGENT_ACTION`, `APPROVAL_REQUIRED`, `OWNER_ACTION`, and `BLOCKED`.
18. It prints the Owner-facing result in the CLI and creates/updates only `AUTONOMY_KERNEL_FEEDBACK.md` as a dedicated run-output artifact.
19. It separates every material external integration into Capability, Setup Procedure, and Security Credential / Access rather than one integration checkbox.
20. It keeps credential values out of Git while documenting secure provisioning, ownership, scope, consumption, and verification.
21. The default Assessment output is a compact Owner decision surface, not a technical report.
22. Technical evidence is available when explicitly requested by the Owner and does not appear in the default first view.
23. A technical-detail request does not authorize Advancement or mutation.
24. The default Assessment audits How to Work / Problem-Solving Discipline without turning it into a sixth level.
25. It distinguishes declared, executable, and demonstrated problem-solving method.
26. It tests causal reasoning, hypothesis falsification, causal fixes, outcome evaluation, and backtracking on failed reasoning.

### v0.11 owner-output conformance checks

The Playbook MUST satisfy all of the following for the default Assessment output:

1. The first view is a compact Owner decision surface rather than a technical report.
2. All five levels are visible in one simple table with `Done`, `Partial`, or `Missing` status.
3. Each level has a short plain-language summary of what is working and what is missing.
4. The current maturity and first important bottleneck are immediately visible.
5. The default output does not dump hashes, logs, internal IDs, infrastructure-specific details, or full evidence inventories.
6. The default output states what Advancement would do next and any required Owner action.
7. The Assessment ends with an explicit decision point to start Advancement.
8. Technical evidence remains available on explicit Owner request.
9. A requested technical report explains the evidence behind the existing assessment rather than replacing the Owner-facing summary.
10. Requesting technical detail does not by itself authorize Advancement or project mutation.

### Additional v0.8 conformance checks

The Playbook MUST be able to answer these questions during Level 1 assessment:

- Can a new authorized agent environment discover every tool/Skill/MCP/API/CLI that is required for the assessed work?
- Does it describe each material integration using the separate Capability / Setup Procedure / Security Credential-Access model?
- Can it distinguish a missing capability from a capability whose setup or credentials are merely unavailable?
- Can it reconstruct the required environment without relying on undocumented laptop-local state?
- If an MCP is required, is its setup/connection/permission/verification procedure durable and discoverable from the project?
- If an environment is new, can the bootstrap instructions tell the agent to perform setup before attempting project work?
- Are secrets kept out of Git while their required source and Owner action are documented?
- Would the agent still have the necessary capabilities after cloning the repository into an authorized cloud workspace?

A project with good code and excellent documentation but hidden local-only MCPs, Skills, credentials, or setup state MUST be marked `🟡 Partial` or `🔴 Missing` for Agent Environment Portability.

## 31. Open Questions

1. What confidence calibration best distinguishes authoritative steward
   knowledge from independently reproduced evidence across project types?
2. How should a generic implementation represent capability entries that are
   jointly supplied by several systems or human processes without encouraging
   a large configuration schema?
3. What default expiry rules should apply to access, authority, architecture,
   and live-state claims when the project provides none?
4. How should question burden and answer latency be included in autonomy
   evaluation without rewarding unsafe guessing?
5. When is inspection complete enough for an affirmative absence claim in a
   decentralized organization?
6. How should protected evidence be referenced so provenance is reproducible
   without copying secrets or sensitive data into general continuity stores?
7. What level of evaluator independence is appropriate for each generic risk
   class?
8. How should capability sufficiency be compared when access is human-mediated
   and snapshots have variable coverage?
9. Which Adapter Manifest fields survive trials across unrelated projects, and
   which should remain optional?
10. What prospective evidence would justify reducing steward involvement for a
    particular question, access, or authority class?

## 32. Evidence / Provenance

This Playbook v0.11 is revised from `AUTONOMY_PLAYBOOK_V0.10.md` and retains the
Kernel companion `AUTONOMY_KERNEL_V0.1.md` unchanged. The v0.11 revision incorporates
feedback that the Playbook must audit not only what capabilities or artifacts a
project has, but also **how the project/agent reasons and works when solving
problems**.

The v0.11 change adds a cross-cutting Problem-Solving Discipline / How to Work
assessment, including causal decomposition, hypothesis testing, sufficiently
evidenced root-cause reasoning, causal fixes, independent outcome evaluation,
backtracking on invalid reasoning, and evidence that the method is repeatable. It
does not add a sixth maturity level and does not require unbounded root-cause
decomposition.

Earlier provenance for the operating procedure is retained below.

This Playbook was previously revised from:

- the complete `AUTONOMY_KERNEL_V0.1.md` used as the normative companion, SHA-256
  `17c2f9cd89968fb6eae7329940d775a0c7e79154c993106aa2a5b42ac4fa9ae3`;
- `AUTONOMY_PLAYBOOK_V0.4.md`, which provided the immediate prior operating-procedure baseline;
- the real BeTeam project run and `AUTONOMY_KERNEL_FEEDBACK.md`, including the
  foreign-workflow routing failure, version/provenance mismatch, and successful
  capability-state/failure-diagnosis behaviors; and
- owner feedback from the project-run review, including the requirement for a
  plain-language five-level explanation, explicit continuity verification,
  reuse-before-create behavior for existing artifacts, and direct implementation
  instead of default time-based shadowing.

The Kernel remains unchanged. This file is an operating-procedure artifact, not
a runtime framework. Project-specific findings from BeTeam inform the generic
rules only where they express a reusable principle; BeTeam-specific release and
workflow details remain confined to its example/adapter material.

No live production, database, monitoring, deployment, MCP, API, or credential
access was used to write this generic procedure. B-Chat implementation names in
Section 28 come from the cited design and repository documentation and are not
claims of current live health, access, coverage, or sufficiency. Negative
claims are limited to inspected repository state and the stated design inputs.

## What remains deliberately unimplemented

This document remains an operating protocol and design artifact. It does not
implement a framework, daemon, scheduler, event bus, database, Adapter Manifest
store, connector, MCP server, API client, monitoring integration, evaluator,
agent/swarm infrastructure, backlog automation, production action, or B-Chat
runtime change. Those remain unimplemented until a project's evidence-backed bottleneck and smallest authorized advancement step justify a specific, evaluated intervention.
