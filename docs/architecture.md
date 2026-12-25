# Architecture

The current target architecture is described in [PROJECT.md, section 6](PROJECT.md). This file will contain diagrams and the up-to-date status as the various stages are implemented.

## Current Status

Implemented: none (repository skeleton).

## Target Components

- `oraauditpay-oltp`: primary database (Oracle Database Free)
- `oraauditpay-dwh`: data warehouse
- `oraauditpay-standby`: standby instance
- `oraauditpay-api`: REST service
- `oraauditpay-backup-runner`: backups and drills
