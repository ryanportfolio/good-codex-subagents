---
name: orchestrating-subagents
description: Use when the user explicitly asks to run a workflow, orchestrate subagents, fan out agents, use a multi-agent review, or coordinate agents across staged discovery, implementation, verification, or synthesis.
---

# Orchestrating Subagents

Use deterministic topology around probabilistic workers. The coordinator owns permissions, task boundaries, evidence, integration, and the final answer. Agent agreement is not evidence.

## Hard gate

- Run only after explicit user opt-in or when an invoked skill explicitly requires subagents. A task that merely benefits from agents is not opt-in.
- Inspect currently exposed agent tools and concurrency before promising a workflow. Count the coordinator against the slot cap.
- Never infer a missing capability from the desired topology. If a prerequisite cannot be checked before dispatch, make the plan conditional or choose a topology that does not need it.
- If required capabilities are absent, state the exact limitation. Never label coordinator self-review as independent review.
- Preserve the user's side-effect boundary. Orchestration never authorizes edits, Git actions, installs, deployment, migration, publishing, or external mutations.

## Build the manifest

Before dispatch, record:

1. Goal and success signal.
2. Phases, work items, dependencies, and stop conditions.
3. Agent count and wave size.
4. File/state ownership and mutation policy.
5. Required return contract and evidence standard.
6. Verification and synthesis gates.

Scout inline first only when needed to discover the work list.

| Shape | Use |
|---|---|
| Independent items, no shared writes/state | Parallel wave |
| Per-item stages such as find -> verify | Pipeline; start the next stage as each item finishes |
| Next stage needs every prior result for global dedup/comparison | Barrier |
| Shared files, state, or ordering | Sequential chain, or verified isolated workspaces when authorized |

Default to pipeline. Conceptual phases alone do not justify a barrier.

## Dispatch contract

Give each worker a self-contained prompt containing:

- stable task name and phase;
- exact scope, inputs, goal, and forbidden actions;
- owned files or explicit read-only status;
- evidence requirements;
- expected return shape.

Require this return envelope:

```text
status: DONE | DONE_WITH_CONCERNS | NEEDS_CONTEXT | BLOCKED
summary:
findings: [{claim, evidence, location, confidence, impact}]
changes: [{path, purpose}]
verification: [{check, result}]
uncertainties: []
```

Use fresh context for independent work and adversarial review. Continue an existing agent only when its accumulated task context is useful. A retry must change context, scope, evidence, or approach; never repeat an unchanged failed prompt.

For parallel mutation in one workspace, assign strictly disjoint files and forbid worker Git actions. Shared-file work must be sequential unless an isolation path is currently exposed, verified, and within the user's authorization. Generic Git availability is not proof of agent isolation. The coordinator alone integrates.

## Verify before acceptance

1. Validate every return against the contract; missing evidence means incomplete work.
2. Deduplicate candidate findings by root cause, not wording.
3. Send material claims to a fresh verifier instructed to refute them using source evidence and reproduction where possible.
4. Run authoritative checks over the integrated result. Worker summaries and majority votes cannot replace tests, source inspection, or direct evidence.
5. Preserve dissent and classify claims as confirmed, probable, rejected, or unverified.

If independent verification is required but no slot/tool exists, wait for capacity or report the verification gap. Do not silently substitute self-review.

## Finish honestly

Report coverage, confirmed results, disagreements, dropped or deferred items, mutations performed, verification evidence, and remaining risk. Any round, budget, sampling, or top-N limit must be explicit. “Loop until dry” shows convergence, not completeness.

## Red flags

- No explicit opt-in.
- Assumed agent slots, worktrees, models, or background execution.
- Overlapping parallel writes.
- Repeated generic prompts producing correlated blind spots.
- Vote count treated as truth.
- Self-review described as independent.
- Agent prose accepted without direct evidence.
- Silent truncation or dropped work.
- Commit, deploy, or other mutation added because an agent proposed it.
