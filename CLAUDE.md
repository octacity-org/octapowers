# Octapowers: Repository Instructions

Octapowers is Octacity's set of agent skills for Codex, Claude Code, Antigravity, OpenCode, Codebuff/Freebuff, and Zed. `AGENTS.md` is a symlink to this file.

## Layout

- `skills/<name>/SKILL.md`: one skill per folder. `using-octapowers` is the router loaded into every session, so keep it short.
- `hooks/`: the Claude Code session-start hook that injects the router.
- `scripts/`: installers for other agents, the Codex packager, the version bump, and the installation doctor.
- `tests/policy/`: checks that the skills contain their required rules.

## Changing Skills

- Use `octapowers:writing-skills`, and make the smallest change that gives the intended behavior.
- Keep skills general-purpose. Project-specific or personal rules belong in the user's own configuration.
- Do not add runtime dependencies.
- Before adding a skill, check whether an existing one should be extended instead.
- Avoid ` #` and `: ` inside an unquoted frontmatter `description`; YAML truncates or rejects it.
- When renaming, merging, or removing a skill, update every reference in `skills/`, `README.md`, and `tests/`.
- Update the matching policy test first and confirm it fails before changing the skill.

## Checks

```bash
for t in tests/policy/*.sh tests/hooks/*.sh tests/zed/*.sh tests/antigravity/*.sh tests/codex/*.sh; do bash "$t" || echo "FAILED: $t"; done
```

Policy tests only prove that wording is present. Say so when a behavior change was not tried in a live session. Tests in `tests/claude-code/` and `tests/explicit-skill-requests/` start real Claude sessions and cost tokens; run them only when asked.

## Pull Requests and Releases

- Pull requests target `main`. Keep one problem per pull request and fill in the template.
- Release only when asked: run `scripts/bump-version.sh <version>`, then add a section to `RELEASE-NOTES.md`.
