# Правила работы

Проект ведётся одним человеком, но по рабочему процессу команды: так история остаётся читаемой.

## Поток работы

1. **Issue.** На каждую логичную задачу создаётся описание issue (`docs/issues/NNN-slug.md`, шаблон в `.github`). Issue содержит цель, объём, критерии готовности.
2. **Ветка.** От `main`: `develop`. От `develop`: feature/NNN-slug`, `fix/NNN-slug`, `docs/NNN-slug`, `chore/NNN-slug`.
3. **Работа и коммиты.** Небольшие коммиты в формате Conventional Commits: `feat:`, `fix:`, `docs:`, `chore:`, `test:`, `refactor:`. Пример: `feat(db): add ledger_entries table`.
4. **Pull request.** После завершения задачи пишется описание PR (`docs/pull-requests/NNN-slug.md`, шаблон в `.github`): что сделано, как проверено, чек-лист, ссылка на issue (`Closes #NNN`).
5. **Слияние в `develop`** Через PR задачи вливаются в ветку разработки `develop`.
6. **Слияние в `main`** (squash), через релизную ветку release/vx.x.x запись в `CHANGELOG.md` в раздел `[Unreleased]`.
7. **Релиз** (по завершении этапа): раздел `[Unreleased]` переименовывается в версию, ставится git-тег из ветки `main`.

## Numbering

Issues and PRs share a unified, sequential numbering system, similar to GitHub. Once created, the number assigned within a file matches the corresponding number on GitHub.

## Rules for Code and Data

- Monetary values ​​must be stored exclusively using the `NUMBER(p,s)` data type.
- Migrations must not be modified retroactively; any corrections must be implemented via a new migration.
- Ledger entries and audit records are immutable (see `docs/PROJECT.md`, sections 3 and 4).
- Secrets must not be committed to the repository; use `.env` and `.env.example` files instead.
- Any recovery operation must be accompanied by a runbook located in `ora_audit_pay/runbooks`.
- Decisions with architectural implications must be documented as ADRs (Architecture Decision Records) in `ora_audit_pay/docs/adr`.

## Defining Task Readiness

- criteria from the issue have been met and verified
- documentation and the CHANGELOG have been updated
- the PR description has been written
