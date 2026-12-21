# Octapowers Release Notes

## v1.3.0

- `reviewing-github-pr` now ends every review in one of two ways: approve and merge, or request changes. A request to review a pull request authorizes either outcome. It merges only the reviewed commit, never bypasses branch protection, and runs the repository's tests itself when there are no CI checks. Questions about a pull request stay read-only.
- Merged `requesting-code-review` and `receiving-code-review` into `handling-code-review`, and `dispatching-parallel-agents` into `subagent-driven-development`. The old names no longer exist.
- Added `stacked-issue-prs` for implementing several issues as one stacked pull request each.
- Halved the always-active router. It now also says to answer questions without acting on them, and not to prefer multiple agents or subagents unless the user explicitly mentions it.
- Fixed the `reviewing-github-pr` description, which YAML truncated at an unquoted ` #`.
- Replaced the inherited contributor guidelines and pull-request template with short project-specific ones, and removed inherited logos, contact links, funding settings, and release history.
- Removed unreferenced skill files, obsolete tests, and unused pre-commit hooks.

After updating, rerun the sync script for Antigravity, OpenCode, or Codebuff to replace the merged skills.

These changes were checked with offline policy, installer, and packaging tests; their effects on agent behavior have not been evaluated in live sessions.

## v1.2.1

- Renamed both marketplace identifiers to `octacity-org` and updated README installation and update commands.
- Updated repository, homepage, author, and website URLs to the `octacity-org` GitHub organization.
- Updated the installation doctor's fallback publisher and marketplace validation to use the new identifier.

Existing installations should register the marketplace under its new name and reinstall using the updated README instructions.

## v1.2.0

- Added `simplify` for clearer implementations and behavior-preserving refactoring, with router guidance and a README catalog entry.
- Refined TDD to select one meaningful test at a time, reuse existing coverage, avoid duplicate tests, and stop when required behavior and relevant risks are covered. Pure refactors use a verified green baseline.
- Updated testing guidance to preserve the contract exercised by mock fixtures and clarify that test-first ordering alone does not prevent poor tests.
- Replaced blanket validation at every layer with checks justified by distinct invariants, trust boundaries, or independently reachable paths.
- Made plan execution investigate routine failures and aligned design prerequisites with unresolved product or architectural decisions.
- Removed stale model-selection instructions from delegation templates and made verification proportional to each assignment, with integrated checks owned by the main agent.
- Added uncommitted and staged change support to the code-review template and aligned worktree use with explicit user authorization.
- Updated performance guidance to use correctness coverage and before-and-after measurements for behavior-preserving optimizations.

These are instruction and policy changes; their effects on agent behavior have not been evaluated across live sessions.

## v1.1.0

- Renamed the always-active router skill to `using-octapowers`. Existing managed skill copies and router instructions are updated when the installation sync scripts run again.
- Added global skill installation and bootstrap guidance for Antigravity, OpenCode, and Codebuff / Freebuff. The installers preserve unrelated user instructions and skills.
- Added GitHub skills for inspecting issues and pull requests, reviewing pull requests file by file, creating issues and pull requests, and implementing scoped fixes.
- Added `show-me` for requested visual explanations and made brainstorming's interactive companion opt-in through that skill.
- Added a read-only installation doctor that compares local agent copies with the current checkout.
- Made Codex packaging self-contained and deterministic. The Codex manifest explicitly disables Claude Code hook auto-discovery.
- Updated the plans skill to add a project-root Git ignore rule when it saves a temporary plan to `docs/octapowers/plans/`.

These notes describe the release contents; they do not imply that every agent integration has been tested in a live session.
