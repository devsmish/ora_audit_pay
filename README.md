# OraAuditPay

An educational pet project: a mini payment system (accounting ledger) built on an Oracle Database running in a local Docker environment.
The primary focus is on Oracle administration (instance management, RMAN, recovery, standby, DWH) and PL/SQL,
while the domain—involving double-entry bookkeeping, an immutable ledger, an audit trail, and reconciliation—gives the project a "financial" character.

> This is an educational project. It is not a real-world payment system and does not claim to comply with any regulatory requirements.

## Status

Stage 0 (environment setup): in progress. Current roadmap: [docs/PROJECT.md](../../docs/PROJECT.md#8-дорожная-карта).
Task list: [docs/issues/](../../ROADMAP.md). Change log: [CHANGELOG.md](../../CHANGELOG.md).

## What’s Inside (Plan)

- Oracle Database Free in Docker (OLTP), a separate instance for DWH, and a manual standby setup
- PL/SQL API: transfers, holds, limits, commissions, interest, and statements
- Mandatory audit trail and a hash chain of transactions
- RMAN backups, encryption, and recovery drills using runbooks
- Lightweight REST service, load-testing scripts, utPLSQL tests, and CI

## Repository Structure

| Directory | Purpose |
|---|---|
| `../ora_audit_pay/db` | Migrations, PL/SQL code, audit schema, tests |
| `../ora_audit_pay/api` | REST service (language TBD; see `docs/issues`) |
| `../ora_audit_pay/dwh` | Data warehouse schema and load processes |
| `../ora_audit_pay/recon` | Reconciliation against external statements |
| `../ora_audit_pay/backup` | RMAN, Data Pump, and backup scheduling |
| `../ora_audit_pay/chaos` | "Chaos" (fault-injection) scripts for drills |
| `../ora_audit_pay/runbooks` | Step-by-step recovery procedures |
| `../ora_audit_pay/load` | Load testing scripts |
| `../ora_audit_pay/scripts` | Auxiliary environment/setup scripts |
| `../ora_audit_pay/docs/` | Project documentation, ADRs, tasks, and PR descriptions |

## Quick Start

Will be available after the completion of Stage 0 (docker-compose and startup scripts).

## Working on the Project

Guidelines for branches, commits, tasks, and PRs: [CONTRIBUTING.md](../../CONTRIBUTING.md).

## License

[MIT](LICENSE)
