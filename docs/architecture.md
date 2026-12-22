# Architecture

The current target architecture is described in [PROJECT.md, section 6](../ora_audit_pay/docs/PROJECT.md). This file will contain diagrams and the up-to-date status as the various stages are implemented.

## Current Status

Implemented: none (repository skeleton).

## Target Components

- `oracle-oltp`: primary database (Oracle Database Free)
- `oracle-dwh`: data warehouse
- `oracle-standby`: standby instance
- `api`: REST service
- `backup-runner`: backups and drills
