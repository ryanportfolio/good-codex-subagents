<div align="center">

# Good Codex Subagents

**A small skill for serious multi-agent work.**

[![Agent Skill](https://img.shields.io/badge/Agent-Skill-111827)](https://agentskills.io)
[![Codex](https://img.shields.io/badge/Built_for-Codex-10A37F)](https://developers.openai.com/codex)
[![MIT License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

</div>

Subagents are easy to spawn. They are harder to coordinate, verify, and trust.

**Good Codex Subagents** gives Codex a compact operating discipline for multi-agent workflows: explicit permission, bounded scopes, deliberate topology, evidence-bearing returns, fresh verification, and honest synthesis.

It ships one instruction-only orchestration skill plus two optional, read-only custom-agent definitions: `explorer` and `reviewer`. There is no runtime or hidden automation.

## The idea

```mermaid
flowchart LR
    O["Explicit opt-in"] --> M["Workflow manifest"]
    M --> W["Bounded workers"]
    W --> V["Fresh verification"]
    V --> C["Authoritative checks"]
    C --> S["Honest synthesis"]
```

The coordinator stays accountable. Workers receive narrow contracts. Findings survive only when evidence does.

| Common failure | Skill discipline |
|---|---|
| Fan out because more agents sound better | Require explicit opt-in and inspect actual capacity |
| Let workers edit the same files | Assign disjoint ownership or serialize the work |
| Treat two matching opinions as confirmation | Verify claims against source evidence and reproduction |
| Assume worktrees, models, or background execution exist | Check exposed capabilities before designing around them |
| Accept polished worker summaries | Require a structured evidence envelope |
| Hide partial coverage behind “done” | Report limits, dissent, dropped work, and remaining risk |

## Install

Ask Codex to install the skill from this repository:

```text
Use $skill-installer to install the orchestrating-subagents skill from https://github.com/ryanportfolio/good-codex-subagents/tree/main/orchestrating-subagents
```

Or clone the repository and copy `orchestrating-subagents/` into your user skill directory:

```text
~/.agents/skills/orchestrating-subagents/
```

Codex detects skill changes automatically. Restart Codex if it does not appear.

### Optional custom agents

The skill works without custom agents. To install the included roles, copy
`.codex/agents/explorer.toml` and `.codex/agents/reviewer.toml` into either:

- `<project>/.codex/agents/` for one repository; or
- `~/.codex/agents/` for every local Codex project.

`explorer` gathers read-only evidence. `reviewer` performs fresh, adversarial
review. Both declare `sandbox_mode = "read-only"`; the coordinator still owns
all edits, Git operations, and final verification.

## Use

Invoke it directly when the orchestration itself matters:

```text
$orchestrating-subagents Run a three-agent review of this branch: security, correctness, and test gaps. Keep all work read-only, independently verify material findings, then synthesize the evidence.
```

Or ask for subagents in ordinary language. The skill description is written to match requests such as:

- “Fan out agents across these independent investigations.”
- “Use a multi-agent review and verify the findings.”
- “Coordinate discovery, implementation, and a fresh adversarial pass.”
- “Run this plan as a staged subagent workflow.”

The skill will not treat “this could benefit from parallelism” as permission. Explicit user intent, or another invoked skill that requires subagents, opens the gate.

## What workers return

Every worker gets a self-contained task and returns the same envelope:

```text
status: DONE | DONE_WITH_CONCERNS | NEEDS_CONTEXT | BLOCKED
summary:
findings: [{claim, evidence, location, confidence, impact}]
changes: [{path, purpose}]
verification: [{check, result}]
uncertainties: []
```

This makes omissions visible. It also gives the coordinator something concrete to reject, deduplicate, verify, and integrate.

## Topology, not theater

The skill chooses the smallest shape that matches the dependencies:

- **Parallel wave** for independent, read-only work.
- **Pipeline** when each item can advance as soon as its prior stage finishes.
- **Barrier** only when the next stage genuinely needs every earlier result.
- **Sequential chain** for shared files, shared state, or strict ordering.

Pipeline is the default. A list of phase names is not a reason to make every agent wait.

## What this skill does not do

- It does not grant permission to edit, commit, push, install, deploy, migrate, or publish.
- It does not promise independent review when only coordinator self-review is available.
- It does not make majority vote a truth mechanism.
- It does not make unbounded fan-out cheap. Subagents consume additional tokens and coordination time.
- It does not claim completeness from a sampled, budgeted, or “until dry” search.

## Repository

```text
good-codex-subagents/
├── .codex/
│   └── agents/
│       ├── explorer.toml
│       └── reviewer.toml
├── README.md
├── LICENSE
└── orchestrating-subagents/
    ├── SKILL.md
    └── agents/
        └── openai.yaml
```

The package follows the [Agent Skills specification](https://agentskills.io/specification). Codex skill behavior and locations are documented in [Build skills](https://learn.chatgpt.com/docs/build-skills.md), and current subagent behavior is documented in [Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents.md).

## License

MIT. See [LICENSE](LICENSE).
