# OraAuditPay

An educational pet project: a mini payment system (accounting ledger) built on an Oracle Database running in a local Docker environment.
The primary focus is on Oracle administration (instance management, RMAN, recovery, standby, DWH) and PL/SQL,
while the domain—involving double-entry bookkeeping, an immutable ledger, an audit trail, and reconciliation—gives the project a "financial" character.

> This is an educational project. It is not a real-world payment system and does not claim to comply with any regulatory requirements.

## Status

Stage 0 (environment setup): in progress. Current roadmap: [docs/PROJECT.md](docs/PROJECT.md#8-roadmap).
Task list: [ROADMAP.md](ROADMAP.md) and GitHub Issues. Change log: [CHANGELOG.md](CHANGELOG.md).

## What’s Inside (Plan)

- Oracle Database Free in Docker (OLTP), a separate instance for DWH, and a manual standby setup
- PL/SQL API: transfers, holds, limits, commissions, interest, and statements
- Mandatory audit trail and a hash chain of transactions
- RMAN backups, encryption, and recovery drills using runbooks
- Lightweight REST service, load-testing scripts, utPLSQL tests, and CI

## Repository Structure

| Directory | Purpose |
|---|---|
| `db` | Migrations, PL/SQL code, audit schema, tests |
| `api` | REST service (language TBD; see ADR-0003) |
| `dwh` | Data warehouse schema and load processes |
| `recon` | Reconciliation against external statements |
| `backup` | RMAN, Data Pump, and backup scheduling |
| `chaos` | "Chaos" (fault-injection) scripts for drills |
| `runbooks` | Step-by-step recovery procedures |
| `load` | Load testing scripts |
| `scripts` | Auxiliary environment/setup scripts |
| `docs/` | Project documentation and ADRs |

## Quick Start

Will be available after the completion of Stage 0 (docker-compose and startup scripts).

## Working on the Project

Guidelines for branches, commits, tasks, and PRs: [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
