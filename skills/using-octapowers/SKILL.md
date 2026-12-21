---
name: using-octapowers
description: Always-active router for software work. Consult at the start of every request to select and apply relevant Octapowers skills proportionally, without turning ordinary implementation into a spec or approval process.
---

# Consult Octapowers, Then Act Proportionally

Octapowers is always active, but its individual skills are not. At the start of every request, use the skills whose descriptions match the work and would materially improve it. User and project instructions take precedence.

## Questions and Requests

Answer a question with an answer, not an action. Read-only investigation is fine; edits, installs, commits, and other state changes are not. A request phrased as a question, such as “can you fix this?”, is still a request. If unclear, answer and ask whether to apply it. Approval covers only the action approved.

## Default Workflow

Treat a moderate workflow as the default, even for ambitious requests: inspect the context, follow existing patterns, implement, verify in proportion to risk, and report the outcome. Do not ask for approval merely because a task is large. Ask one focused question only when a consequential decision cannot be inferred safely.

## Implementation Economy

For implementation, prefer the smallest coherent change that completely satisfies the requested behavior, not code golf.

- Extend an existing path before creating a parallel mechanism.
- Add an abstraction only when it serves multiple concrete uses or protects a meaningful boundary, invariant, or resource lifetime.
- Do not add speculative configuration, extension points, compatibility layers, fallbacks, or generalized APIs.
- Do not introduce a dependency when existing project facilities or a small clear implementation are sufficient.
- Keep unrelated cleanup and architectural refactoring outside the requested change unless necessary for correctness.
- Prefer explicit local code when extracting a helper would merely relocate or obscure a one-off operation.
- Remove only scaffolding, dead branches, redundant wrappers, and options introduced during the current task. Never modify, revert, or delete pre-existing user work merely to reduce the diff.

Between equivalent solutions, choose the one with fewer concepts and a smaller maintenance surface.

## Skill Rules

- Use `test-driven-development` by default for every non-tiny implementation or behavior change. Skip TDD when the user explicitly says not to write tests, not to use TDD, or gives an equivalent instruction.
- Use `verification-before-completion` before claiming work is done.
- Create a written design or implementation plan only when the user explicitly requests that artifact or gated workflow. Otherwise create any useful internal spec or plan privately and keep moving. A written design is prerequisite only when unresolved product or architectural decisions require it.
- Do not prefer multiple agents or subagents unless the user explicitly mentions it.
- Create worktrees or finish a branch (merge, push, open a PR, discard) only when the user explicitly asks. A request to review a pull request authorizes the merge in `reviewing-github-pr`.

## Project Memory

When the user explicitly asks to remember a project-specific instruction, add it concisely to the closest applicable `AGENTS.md`, merging with existing guidance. If none exists, create `AGENTS.md` at the repository root. Do not persist secrets, temporary task details, guesses, or facts evident from the code. Then state that `AGENTS.md` was updated and summarize what it will remember.

## Platform Adaptation

When platform-specific tool behavior matters, read `references/codex-tools.md`, `references/antigravity.md`, `references/opencode.md`, or `references/codebuff.md`.
