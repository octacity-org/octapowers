---
name: stacked-issue-prs
description: Implement several GitHub issues as a stack, one branch, commit and pull request per issue, each based on the previous one. Use when the user invokes stacked-issue-prs with issue numbers, or asks to implement multiple issues as individual stacked PRs.
---

# Stacked Issue PRs

Turn a list of issue numbers into one verified commit per issue on stacked
branches, then open one pull request per issue.

```text
main ← work/issue-<A>-<slug> ← work/issue-<B>-<slug> ← work/issue-<C>-<slug>
         PR → main             PR → issue-A branch      PR → issue-B branch
```

`main` below means the repository's default branch.

## Authority

Invoking this skill with issue numbers authorizes, for those issues only:
creating branches, committing, pushing those branches, and opening their pull
requests. It does not authorize merging, force-pushing, rewriting history,
closing issues, labeling, or posting comments. Ask before any of those.

## Prepare

1. Read repository instructions (`AGENTS.md`, `CLAUDE.md`, contribution docs)
   and recall project memory when available.
2. Read every issue in full with `inspecting-github-work`, including
   comments. Note each one's acceptance criteria, especially required tests and
   manual or packaged-app verification.
3. Stack in the order the user gave. If one issue needs another's code, put the
   dependency lower and say so. If the issues are fully independent, still
   stack them; the user asked for a stack.
4. Fetch `origin`, confirm `main` is current, and check the working tree.
   Preserve unrelated untracked or modified files; never stage them.
5. Keep a task list with one step per issue plus a final "push and open
   PRs" step.

## Implement Each Issue

For each issue, in order:

1. Create `work/issue-<N>-<short-slug>`. The first one starts from the fresh
   `origin/main`; each later one starts from the previous issue's branch.
2. Implement it with `fixing-github-work`: inspect the existing design first,
   follow the closest existing pattern, and keep the change to that issue.
   Do not carry work for a later issue into an earlier branch.
3. Regenerate generated files the project commits (bindings, typings,
   lockfiles) with the project's own build command. Never hand-edit them.
4. Verify against that issue's acceptance criteria:
   - targeted tests for the changed area while iterating;
   - each manual or packaged check the issue asks for, done for real; report
     any you could not perform rather than skipping it quietly;
   - when a check fails, debug the cause (`systematic-debugging`) before
     changing the design.
5. Commit only that issue's files. Use the repository's commit style and end
   the message with `Closes #<N>`, so the issue closes when the commit reaches
   the default branch.

Run each full test suite once per issue, before its commit. Do not re-run
builds or suites whose inputs have not changed.

If a later issue shows that an earlier branch needs a fix, ask before changing
it: amending a lower commit means rebasing the branches above it.

## Publish

After every issue is committed:

1. Push all stack branches with `-u`, without force, and confirm each remote
   head matches its local branch.
2. Open the pull requests bottom-up with `creating-github-work`:
   - The first PR targets `main` and uses `Closes #<N>`.
   - Each later PR targets the previous issue's branch. Start its body with
     "Stacked on #<PR below>. Review only the top commit; this retargets as
     the PRs below merge." Write `Issue: #<N> (closes when this reaches
     main)` instead of a closing keyword.
3. Each body states what changed and why, the API or behavior, the
   verification actually performed, and a separate **Not verified** section
   with any check left to the user and how to run it.
4. Bind or check the PRs with the host's PR tooling when available.

## After Merges

When a lower PR merges, GitHub retargets the next PR only if the merged
branch is deleted. A squash or rebase merge leaves the upper branches based
on commits that are no longer on `main`, so they need a rebase onto `main`
and a force push. Tell the user, and ask before force-pushing.

## Report

Lead with a table of issue → branch → PR → verification status. Then list
anything not verified, bugs found and fixed while verifying, machine state the
verification left behind (registered test apps, claimed URL schemes, files
outside the repository), and decisions the user must make.
