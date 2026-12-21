---
name: handling-code-review
description: Self-review meaningful or risky changes, brief an independent reviewer when the user explicitly requests one, and evaluate or address code review feedback. Verify suggestions against the codebase, implement sound feedback, and push back with evidence when a suggestion is wrong. Not for reviewing a GitHub pull request.
---

# Handle Code Review

Use review proportionally, and treat its findings as technical input to evaluate, not instructions to accept blindly.

## Review Your Own Work

Perform a focused self-review by default for meaningful or risky work. Review the smallest complete change set that proves the requested outcome: the working diff when changes are uncommitted, or a base and head commit when a committed range is relevant. Do not create commits merely to enable review.

Inspect the actual diff and check:

1. behavior matches the request;
2. edge cases, error paths, security, and compatibility are handled;
3. tests exercise meaningful behavior without overfitting implementation;
4. unrelated changes, accidental complexity, and stale code are absent;
5. documentation or project instructions are updated when required.

Run verification proportional to the risks found. Report actionable findings by severity, or state that none were found while naming the verification performed.

## Independent Review

Dispatch an independent reviewer or subagent only when the user explicitly requests one. Give the reviewer a bounded, read-only brief containing the goal, requirements, relevant diff or files, constraints, and expected output. Do not rely on inherited session history and do not require per-task commits.

Inspect the returned findings rather than trusting the reviewer's conclusion.

## Evaluate Feedback

For each review item:

1. Understand the requested change and its intended outcome.
2. Inspect the relevant code, tests, configuration, and compatibility constraints.
3. Determine whether the suggestion is correct for this codebase.
4. Check for conflicts with user decisions or project instructions.

Clarify only the items whose ambiguity blocks correct implementation. Continue with independent, clearly understood items when doing so cannot create conflicting work.

## Respond and Implement

- Implement correct feedback directly or acknowledge it with a concise technical summary.
- Push back on incorrect, unnecessary, or incompatible feedback with concrete evidence.
- State uncertainty when evidence is unavailable instead of guessing.
- Ask the user before overriding their prior architectural or scope decisions.

Keep the response natural. Do not require performative agreement, and do not prohibit ordinary courtesy.

Address correctness, security, and breaking issues first, then straightforward scoped fixes, then larger design suggestions. Group related fixes when that makes verification clearer; do not require one commit per review item.

After changes, run focused verification and relevant regression checks. Report which feedback was implemented, rejected, deferred, or still needs clarification, with reasons for anything not implemented.
