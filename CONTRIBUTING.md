# Contributing

The project is maintained by one person but follows a team workflow, so that the history stays readable.

## Workflow

Branches: `main` (released state, tagged) and `develop` (integration). Everything else is short-lived.

### Tasks

1. **Issue.** Every logical task gets a GitHub Issue (templates in `.github/ISSUE_TEMPLATE`) with an objective, scope, and a definition of done.
2. **Working branch.** Created from `develop`: `feature/NNN-slug`, `fix/NNN-slug`, `docs/NNN-slug`, `chore/NNN-slug`, where `NNN` is the issue number.
3. **Commits.** Small commits in [Conventional Commits](https://www.conventionalcommits.org/) format: `feat:`, `fix:`, `docs:`, `chore:`, `test:`, `refactor:`. Example: `feat(db): add ledger_entries table`.
4. **Pull request into `develop`.** When the task is done, open a PR using the PR template: what was done, how it was verified, checklist, and `Closes #NNN`.

### Release

5. **Release branch.** When a release is assembled, `release/vX.Y.Z` is created from `develop`. Release documentation is completed there: `CHANGELOG.md` (`[Unreleased]` becomes the version with a date), `README.md` status, `docs/` and runbooks.
6. **Merge into `main`.** The release branch is merged directly into `main`.
7. **Tag and GitHub Release.** The `vX.Y.Z` tag is created on `main` and the GitHub Release is published.
8. **Back-merge.** `main` is merged into `develop` locally and `develop` is pushed.

### Hotfixes

- A `hotfix/vX.Y.Z-slug` branch is created from `main` and merged directly into `main`.
- The patch version is tagged and released from `main` as in steps 7-8, and `main` is merged back into `develop`.
- The `CHANGELOG.md` entry for a hotfix is written in the hotfix branch.

## Numbering

Issues and PRs share a single sequential numbering, as on GitHub. The issue number is used in branch names.

## Rules for code and data

- Monetary values must be stored exclusively using the `NUMBER(p,s)` data type.
- Migrations must not be modified retroactively; any correction is a new migration.
- Ledger entries and audit records are immutable (see `docs/PROJECT.md`, sections 3 and 4).
- Secrets must not be committed; use `.env` (ignored) and `.env.example`.
- Any recovery operation must be accompanied by a runbook in `runbooks/`.
- Decisions with architectural impact must be documented as ADRs in `docs/adr/`.

## Definition of done

- the criteria from the issue have been met and verified
- documentation affected by the task has been updated (`CHANGELOG.md` is filled in on the release branch)
- the PR description has been written
