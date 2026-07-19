---
name: agent-file-architecture
description: Establish or review a maintainable file architecture for AI-agent instructions in a repository. Use when creating or reorganizing AGENTS.md, modular .agent/agent-file-extensions, or project-specific agent guidance that should stay concise and selectively loaded.
---

# Agent File Architecture

Use this skill to make repository guidance useful without turning the root agent instruction file into an oversized manual. Keep stable entry-point rules in `AGENTS.md` and place detailed agent instructions in focused extensions.

## Why This Architecture Exists

Agent guidance may be re-read after context compression, session changes, or when work resumes. Keep `AGENTS.md` intentionally small so an agent can recover essential project rules quickly and preserve context for the current work.

Move detailed, subject-specific guidance to focused extensions and read those only when relevant. This is a context-budgeting strategy, not a guarantee that an agent will never read unrelated files.

Project-local instructions are the source of truth. Adapt this architecture to the repository; do not replace established conventions merely to match these examples.

## Keep Responsibilities Separate

- Keep the root `README.md` human-facing. It should explain the project, its purpose, onboarding, and normal developer workflow.
- Keep the root `AGENTS.md` agent-facing. It should state durable operating rules and route an AI coding agent to relevant detail.
- Keep detailed agent instructions outside the root file. The recommended default is `.agent/agent-file-extensions/`, but retain an established project name when one already exists.
- Keep extensions limited to instructions for an AI coding agent. Do not use them for generated output, transient logs, caches, credentials, or session-specific notes.

## Design a Lean Root `AGENTS.md`

Keep only information that an agent needs at the start of most work:

- the repository purpose and primary source roots;
- durable boundaries and high-level operating rules;
- links to project documentation worth reading before relevant work; and
- a compact routing list for detail guides.

Do not duplicate long architecture inventories, test mechanics, release procedures, UI flows, or tooling instructions in the root file. Keep one source of truth for each rule.

Use explicit routing entries. Each entry should say both what the file contains and when an agent should read it.

```markdown
## Agent File Extensions

- `.agent/agent-file-extensions/architecture.md`
  - Read for module boundaries, package ownership, and first inspection points.
- `.agent/agent-file-extensions/testing.md`
  - Read before writing, reviewing, or running tests.
- `.agent/agent-file-extensions/release.md`
  - Read for versioning, release notes, and delivery work.
```

## Create Focused Agent File Extensions

Create an extension when agent guidance is substantial, subject-specific, or rarely needed. Give it one coherent responsibility, such as architecture, testing, localization, releases, tooling, UI navigation, or incident analysis.

- Name extensions by subject, not by the agent session that created them.
- State the guide's trigger in its opening sentence.
- Preserve concrete project facts, commands, ownership boundaries, and known constraints in the relevant guide.
- Keep the extension instructional. Do not mix it with generated inventories, caches, logs, or one-off investigation results.
- Update the root routing list whenever an extension is added, renamed, or removed.

## Establish or Review the Architecture

1. Inspect existing repository, agent, and documentation conventions before adding files.
2. Identify which rules belong in the root agent instruction file and which belong in a focused extension.
3. Keep or create a lean root `AGENTS.md` that routes to detail without duplicating it.
4. Place substantial agent guidance in focused extensions.
5. Ensure every root routing entry points to an existing, accurately named extension.
6. Preserve the distinction between the human-facing README and agent-facing instructions.

## Review Checklist

- The root `AGENTS.md` is short enough to scan and routes clearly to deeper guidance.
- README and AGENTS serve distinct audiences without contradictory instructions.
- Every extension has a specific instructional purpose and an explicit trigger.
- Reusable agent guidance is not mixed with generated output or session-specific material.
- The root routing list is accurate after every extension change.
- Extensions follow existing project conventions rather than being imposed blindly.
