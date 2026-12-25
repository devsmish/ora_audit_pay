# Roadmap

Tasks are tracked as GitHub Issues. The issue number is also used in the working branch name (e.g. `feature/002-adr-oracle-image`).
The full project description and stage details: [docs/PROJECT.md](docs/PROJECT.md#8-roadmap).

## Stage 0: Environment

| No. | Task | Status |
|---|---|---|
| 001 | Repository skeleton and documentation | Done |
| 002 | ADR: Oracle image and version | Done |
| 003 | docker-compose: `oraauditpay-oltp` service with volumes and healthcheck | Open |
| 004 | Connectivity: SQLcl/SQL*Plus, listener, `tnsnames.ora` | Open |
| 005 | Data persistence check when the container is recreated | Open |
| 006 | Makefile and environment management scripts | Open |

## Next stages (to be detailed before each stage starts)

| Stage | Epic |
|---|---|
| 1 | Schema and instance: PDB, schemas, tablespaces, ARCHIVELOG, FRA, partitioning (+ ADR: Liquibase vs Flyway) |
| 2 | Financial core and audit |
| 3 | PL/SQL API |
| 4 | REST service, events, load (+ ADR: service language) |
| 5 | Backups and encryption |
| 6 | Recovery drills |
| 7 | DWH |
| 8 | Reconciliation and anti-fraud |
| 9 | Replication and standby |
| 10 | Security |
| 11 | Diagnostics, tuning, monitoring |
| 12 | Documentation and CI |
