# AGENTS.md

Guide for agents working in this repository. The overview for people is in [README.md](README.md).

## What this repository is

The agent skills of the dapr-cn organization. Each skill is a top-level folder with a `SKILL.md`. The default branch is `main`. Workflow form `local-hub-source`: commit on `main` and push to `origin`; the hub relays it. Commit or push only when the user asks.

## Layout

| Path | Content |
| --- | --- |
| `dapr-docs-translation/` | Translation engine (`scripts/tr.mjs`, `references/`, `templates/`) |
| `dapr-docs-translate-incremental/` | Daily incremental translation run |
| `dapr-docs-translation-verify/` | Read-only gate before a PR or publish |
| `dapr-docs-version-bootstrap/` | First-time bootstrap of a new `vX.Y` (`scripts/lib/guard.mjs`) |
| `dapr-docs-upstream-pr/` | Upstream pull request in two confirmed stages |
| `tests/` | `node --test` suites; `_fixtures/mono.mjs` is a helper, not a test |
| `release.example.yaml` | Template for a version's `translations/release.yaml`; no skill reads it from here, and `tests/config.test.mjs` checks that it passes the structure check |
| `.gitea/workflows/sync-main.yml` | Keeps GitHub's `main` following `main` on the hub: a push on `main` and a schedule every 30 minutes, fast-forward only (never `--force` or `--mirror`). Needs the `GH_SYNC_TOKEN` secret |
| `README.md` | Skills table, checked by `tests/readme.test.mjs` |
| `.hagicode/` | `project.yaml` (workflow and Skill Kits) and `kit.yaml`, the fixed scan Skill Kit name `dapr-cn:agent-skills`; keep the name stable, because repositories load the Kit by it |

Skill folders hold only what a skill needs at run time. Tests stay in `tests/`.

## Commands

```bash
npm test     # node --test "tests/**/*.test.mjs"
```

`package.json` has no dependencies, so there is nothing to install. The fixtures run in temporary directories and do not touch a real repository.

## Conventions and traps

- Each skill's `SKILL.md` has a `name` equal to its folder name and a `description`. The trigger phrases in the description are part of how the skill is found; keep them when editing.
- `tests/shared-lib-sync.test.mjs` requires each shared module in the skills' `scripts/lib/` to be byte-identical across skills. The engine `dapr-docs-translation` is excluded and keeps its own older modules. Change every copy in the same commit, or the test fails.
- `tests/skills-structure.test.mjs` checks the `SKILL.md` frontmatter of every `dapr-docs-*` skill, and the import rule for the scripts of the four skills other than the engine: only `node:` built-ins and relative imports are allowed.
- `tests/readme.test.mjs` requires exactly one table row per new skill, linking to that skill's `SKILL.md`. Keep the row when renaming a skill.
- No repository-specific facts in a skill. Those belong in the target repository's `profile.yaml`.
- The skills never force-push, never run `adopt` during a bootstrap, and never merge a diverged branch (see the skill descriptions and their guard tests). Do not weaken a confirmation check.
- `release.yaml` in a zh repository is written only by `dapr-docs-version-bootstrap`, and only when the file is missing or names another version. An existing file for the same version is never overwritten. After that it is hand-maintained; the other skills read it and never write it.
- Commit messages follow the history: `type(scope): summary`, for example `fix(upstream-pr): ...`.
