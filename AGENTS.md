# REPOSITORY

What this repository is, in one or two sentences, and how it relates to
[Oxleaf CMS](https://github.com/oxleaf/cms). Write code, comments and docs in English.

- **Scope:** bug fixes and performance work are welcome. A new feature needs an issue labelled
  `kind/feature` and `status/accepted` first; other feature pull requests are closed. Add no
  feature, option or dependency that the task does not need.
- **Skills:** `.agents/skills/<name>/` holds the skills, pinned in `skills-lock.json`, and
  `.claude/skills/<name>` links each one for Claude Code. `npx skills install --no-telemetry`
  restores them, `npx skills update --no-telemetry` updates them. Follow `git-conventions` for
  branches, commits and pull requests.

## Checks

Before you finish a change, run these and fix what they report (CI runs the same):

```sh
# The commands of .github/workflows/ci.yml.
```
