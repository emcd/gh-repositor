# Project Guidance

Project-owned knowledge the generated `AGENTS.md` entrypoint must not own.
Structured tracking stays in `nb`.

## Purpose

`gh-repositor` is a Python CLI for GitHub repository management and local
maintenance workflows: forge operations against GitHub, local clone inventory
and status, plus planned template-maintenance orchestration (Copier update
runs), repository policy checks, and batch operations from manifests.

## Tech Stack

- Python 3.12+ (CPython only), Hatch environments, Pytest, Pyright, Ruff.
- CLI via `emcd-appcore`; HTTP via `httpx`; Sphinx documentation.
- Copier dual-templated: `python-project-common` (project layout) and
  `agents-common` (agent configuration).

## Notes

- Do not commit without explicit user approval.
- `emcd/*` is a personal user namespace, not an org; GitHub identity ownership
  stays with the human maintainer (`emcd`).
- `master` requires signed commits and one approving PR review; the bot cannot
  approve its own PR.
- Product direction (rename to `repositor`, multi-forge CLI) is tracked in
  `nb` todo `todos/general/1` and needs an OpenSpec proposal before
  implementation. Codeberg is deprioritized.
- Team org, role ownership, signoff policy, and merge workflow:
  `coordination/general/1`.
