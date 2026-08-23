# Autonomy Playbook

> A practical protocol for assessing how autonomous an AI agent really is — and systematically improving it.

AI agents can write code, run tests, use tools, and complete tasks. But **task execution is not the same thing as autonomy**.

The harder question is:

> **Can this agent independently understand a project, keep working across sessions, discover important problems, act safely, evaluate its own outcomes, and improve the system that enables it to work?**

This project provides a reusable way to answer that question with evidence — and then turn the assessment into concrete advancement work.

## What this solves

Most agent evaluations focus on things like benchmark scores, tool use, or whether an agent can finish a predefined task.

That misses the organizational problem of autonomy.

A genuinely autonomous engineering agent needs a loop closer to:

```text
Observe
  ↓
Understand
  ↓
Diagnose
  ↓
Prioritize
  ↓
Act
  ↓
Evaluate
  ↓
Record
  ↓
Improve
  ↺
```

The **Autonomy Playbook** turns that idea into an operational assessment and advancement procedure.

## Five levels of autonomy

| Level | Question |
|---|---|
| **1. Agent-Friendly Foundation** | Can the agent safely enter the project and work productively? |
| **2. Outcome Ownership** | Can it own an outcome instead of merely executing instructions? |
| **3. Long-Running Continuity** | Can it continue useful work across sessions without depending on chat history? |
| **4. Problem Discovery** | Can it discover important problems without being handed the task? |
| **5. System Self-Improvement** | Can it identify capability gaps and improve the operating system that makes it autonomous? |

The current level is the **highest cumulative level with repeatable evidence**. Higher-level ingredients do not substitute for missing lower-level contracts.

## Two deliberately separate modes

### Assessment

A read-only diagnosis of the current state.

It discovers capabilities and evidence, evaluates all five levels, identifies the first unmet exit, and presents a decision surface to the owner.

**Assessment does not mutate the project.**

### Advancement

Starts only after explicit owner approval.

It selects the bottleneck, creates the smallest useful plan, distinguishes agent work from owner actions and approval gates, executes authorized changes, verifies them, and reassesses.

## The core idea: evidence, not claims

The Playbook is designed to distinguish states that are often incorrectly collapsed:

```text
NOT_FOUND != ABSENT
PRESENT != ACCESSIBLE
ACCESSIBLE != AUTHORIZED
AUTHORIZED != SUFFICIENT
SUFFICIENT_FOR_ONE_EXPERIMENT != UNIVERSALLY_SUFFICIENT
```

It also treats external integrations as three separate contracts:

1. **Capability** — what is needed and why.
2. **Setup Procedure** — how a fresh authorized environment reproduces it.
3. **Security Credential / Access** — the identity, secret, permission, endpoint, or certificate that activates it.

This is a foundation for **environment portability**: a fresh authorized agent environment should not depend on undocumented state hidden on a developer laptop.

## Problem-solving discipline is part of autonomy

Having the right files is not enough.

The Playbook also evaluates *how the system reasons and works*:

- separating signals/symptoms from the actual problem and desired outcome;
- decomposing before acting;
- forming and testing hypotheses with evidence;
- reaching a sufficiently evidenced causal explanation;
- fixing causes rather than merely working around symptoms;
- independently evaluating the original outcome;
- backtracking when a reasoning path is invalid rather than repeating it unchanged;
- treating recurring failures as evidence of capability or operating-method gaps.

"Root cause" here means the deepest **sufficiently evidenced and relevant** causal explanation for the current outcome — not infinite decomposition.

## Repository contents

- [`AUTONOMY_KERNEL.md`](./AUTONOMY_KERNEL.md) — the reusable contracts and design principles.
- [`AUTONOMY_PLAYBOOK.md`](./AUTONOMY_PLAYBOOK.md) — the operational procedure for assessment and advancement.

The canonical source documents currently correspond to **Kernel v0.1** and **Playbook v0.11**.

## Who this is for

This is aimed at people building:

- coding agents and autonomous engineering systems;
- agent harnesses and developer environments;
- long-running AI workers;
- AI-native software organizations;
- evaluation systems that need to measure autonomy beyond task completion.

It is intentionally **technology-agnostic**. It does not require a particular model, framework, cloud, database, source-control host, MCP stack, or deployment platform.

## A useful mental model

The goal is not:

> "Make the agent do more things without asking a human."

The goal is:

> **Increase the amount of valuable work the system can safely own, while increasing evidence that its decisions and outcomes are actually correct.**

That distinction matters. More autonomy without stronger evidence, authority boundaries, evaluation, recovery, and continuity is often just more unobserved risk.

## Status

This is an evolving design protocol, not a runtime framework or autonomous-agent implementation.

The project is deliberately designed to become more concrete through real project adapters and repeated evidence rather than by assuming one universal technology stack.

## Contributing

The most valuable contributions are real-world applications of the Playbook:

- applying it to an unfamiliar project;
- documenting where a criterion is ambiguous or unobservable;
- proposing better evidence standards;
- adding project adapters without leaking project-specific assumptions into the kernel;
- reporting failures where the procedure encourages a misleading assessment.

When proposing changes, prefer evidence and concrete failure cases over abstract preference.
