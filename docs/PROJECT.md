# OraAuditPay: An Educational Payment System on Oracle

An educational pet project: a mini payment system (ledger/accounting registry) built on Oracle Database and running in a local Docker container. The goal is to refresh skills in Oracle administration (instance management, backups, RMAN, recovery, replication) and PL/SQL, while simultaneously creating a project for a professional portfolio. The database is designed as a **financial structure**, featuring double-entry bookkeeping, an immutable ledger, a mandatory audit trail, reconciliation, and encryption.

> Status: Draft. Version 0.2 (full project description; a concise version is available in the root README)

---

## 1. Goals

**Database Administration (DBA)**
- Configuration of instances, PDBs, tablespaces, ARCHIVELOG, and FRA
- Backup and recovery using RMAN and Data Pump; backup encryption
- Disaster recovery (runbook execution) with RTO/RPO measurement
- Standby/replication; integration between OLTP and DWH systems
- Diagnostics and tuning: AWR/Statspack, `EXPLAIN PLAN`, `DBMS_STATS`, `adrci`
- Security: TDE, auditing, and access control

**Development (PL/SQL)**
- Packages, procedures, functions, triggers, and exception handling
- Cursors (explicit, `FOR` loops, `REF CURSOR`), `BULK COLLECT` / `FORALL`
- Locking, concurrent access, and idempotency
- `DBMS_SCHEDULER`, `UTL_FILE`, Advanced Queuing, and dynamic SQL
- Unit testing with utPLSQL

**Financial Domain**
- Double-entry bookkeeping, chart of accounts, multi-currency support, holds, and limits
- Data immutability, reversal entries (storno), hash chaining, and audit trails
- Reconciliation with external statements, anti-fraud rules, and reporting

## 2. Domain Area

Accounting ledger: clients, accounts, transfers, double-entry bookkeeping entries, commissions, interest, statements, end-of-day processing, reconciliation.

### Core Entities

| Table | Purpose |
|---|---|
| `customers` | Customers |
| `chart_of_accounts` | Chart of accounts (hierarchy: assets, liabilities, income, expenses) |
| `accounts` | Customer and system accounts, including currency and status |
| `account_limits` | Daily/monthly limits, credit limit (overdraft) |
| `transactions` | Transactions (interval-partitioned by date) |
| `ledger_entries` | Ledger entries (debit/credit), immutable |
| `holds` | Amount reservations (funds held prior to final debit) |
| `currencies`, `fx_rates` | Currencies and exchange rate history |
| `fee_rules`, `tariff_plans` | fees and tariff plans |
| `interest_rules` | interest accrual rules |
| `scheduled_payments` | recurring and deferred payments |
| `balance_snapshots` | daily balances |
| `day_close` | end-of-day processing log |
| `audit_trail` | audit trail (see section 4) |
| `outbox_events` | events for reliable delivery to consumers |
| `recon_statements`, `recon_results` | external statements and reconciliation results |
| `fraud_rules`, `fraud_alerts` | anti-fraud rules and alerts |

## 3. Financial Core

### 3.1 Accounting
- **Strict double-entry bookkeeping.** Every transaction generates accounting entries where the sum of debits equals the sum of credits. This invariant is enforced via a deferred constraint or a trigger, and verified by a dedicated test: the sum of all entries in the system must equal zero.
- **Chart of accounts.** A hierarchy of balance sheet accounts, comprising both the bank’s internal accounts (for commissions, transit, suspense, and currency conversion) and client accounts built upon them.
- **Multi-currency support.** Each account is associated with a specific currency; the system maintains a history of exchange rates, handles conversions through distinct accounting entries, and applies explicit rounding rules. All numerical values must use the `NUMBER(p,s)` data type—never `FLOAT`.
- **Immutability and reversal entries.** Accounting entries cannot be updated or deleted; errors are corrected via a reversing operation. `UPDATE` and `DELETE` operations are prohibited through the use of triggers and schema-level permissions.
- **Daily balances.** Balance snapshots, trial balances, and "balance as of a specific date."

### 3.2 Transaction Lifecycle
- **Statuses and State Machine:** Created → Authorized → Executed → Cancelled/Reversed. Valid transitions are enforced via PL/SQL.
- **Holds:** Blocking of funds in an account pending final settlement; distinction between actual and available balances.
- **Limits and Overdraft:** Daily and monthly limits, credit limits; validation performed during the transfer transaction.
- **Interest and Fees:** Overnight interest accrual on balances, tariff plans, and commission packages.
- **Deferred and Recurring Payments:** Handled via `DBMS_SCHEDULER`.
- **Idempotency:** Request processing based on a unique key.

### 3.3 Integrity
- **Hash chain of entries.** Each record stores the hash of the preceding one (`STANDARD_HASH`); a chain verification procedure is executed on a scheduled basis and following a recovery from a backup. For comparison, consider "blockchain tables" (verify availability in the chosen edition).
- **Historical data.** Use Flashback Data Archive for reference data and accounts; employ a bitemporal approach (tracking both the event date and the record entry date). Verify the availability of these features in Oracle Free via the official documentation.

### 3.4 Integration and Control
- **Reconciliation.** Importing external statements (via external tables or SQL*Loader), automated matching against ledger entries, and discrepancy reporting.
- **Outbox and Queues.** The "transfer executed" event is written to an `outbox_events` table within the same transaction and delivered to consumers via Oracle Advanced Queuing.
- **Anti-Fraud.** Checks for transaction velocity (e.g., N transfers per minute), unusual amounts, and blacklists; implemented using analytical functions and `MATCH_RECOGNIZE`.
- **"Hot" Accounts.** High-load scenarios involving thousands of transfers to a single account (e.g., a commission account), with analysis of lock contention. Potential solutions include balance sharding, deferred aggregation, or "lock-free reservations" (available in Oracle 23ai — verify availability in the Free edition).

## 4. Audit Trail (Mandatory)

An audit trail is mandatory for all key entities and cannot be disabled—neither by the application nor by standard schema users.

### 4.1 Scope
Key entities include: `customers`, `accounts`, `account_limits`, `transactions`, `ledger_entries`, `holds`, `fx_rates`, `fee_rules`, `tariff_plans`, `interest_rules`, and `fraud_rules`, as well as operations concerning the audit mechanism itself and user privileges.

### 4.2 What is recorded
- **Who:** database user, application user (passed via `DBMS_APPLICATION_INFO` / `SYS_CONTEXT`), role, IP address and host, session ID
- **When:** event timestamp (`SYSTIMESTAMP`) and SCN (System Change Number)
- **What:** entity, primary key, type of action (`INSERT` / `UPDATE` / `DELETE` / status / reversal), "before" and "after" values (in JSON format or by individual columns)
- **Why:** operation/request identifier (correlation ID) and the reason for the change (in the case of manual adjustments)
- **Result:** success or rejection (for failures and limit violations)

### 4.3 Implementation (for comparison)
1. **Audit triggers** in the `AUDIT_OWNER` schema that write to `audit_trail`; these use autonomous transactions in cases where even rejected attempts must be recorded.
2. **Unified Auditing and Fine-Grained Auditing** for monitoring access to sensitive data and administrative actions.
3. **Flashback Data Archive** as an additional source for the history of changes.

### 4.4 Protecting the Audit Trail Itself
- The `audit_trail` table resides in a separate schema; the application is granted only `INSERT` rights (via a stored package/procedure), with no `UPDATE` or `DELETE` permissions.
- A hash chain of audit records (similar to those used for financial ledger entries) is maintained, with periodic integrity checks.
- Data is partitioned by time, with defined retention policies and the ability to place a "legal hold" on specific records.
- Actions performed on the audit trail itself—as well as any changes to audit-related privileges—are also audited.
- The audit trail is included in backups and disaster recovery drills; following a data restoration, the integrity of the hash chain is verified to ensure no records are missing.

### 4.5 Usage
- Reports: "account change history," "who modified tariffs and limits," "all manual adjustments over a given period"
- Loading audit data into a DWH for analysis and investigations
- Testing: Any modification to a key table that is not recorded in the audit log is considered an error (verified using utPLSQL)

## 5. Data Security

- **TDE** (Transparent Data Encryption) for tablespaces; RMAN backup encryption (recovery is impossible without the wallet—a subject that requires its own dedicated study)
- **Data Redaction** for account and card numbers
- **Virtual Private Database:** clients see only their own rows
- **Roles and privileges** based on the principle of least privilege; separation of schemas (data owner, application, audit, reporting)
- **Data masking** when copying data to a test schema

## 6. Architecture

```
        ┌──────────────┐
        │ REST Service │  FastAPI (Python) or Spring Boot (Java)
        └──────┬───────┘  thin layer, calls PL/SQL API
               │
        ┌──────▼───────┐   DB link / MV / EXCHANGE PARTITION   ┌──────────────┐
        │  OLTP (PDB)  │ ────────────────────────────────────► │  DWH (PDB    │
        │ Oracle Free  │   committed data + audit              │  or separate │
        └──────┬───────┘                                       │  container)  │
               │ RMAN / archive logs                           └──────────────┘
        ┌──────▼───────┐
        │   Standby    │  manual standby via RMAN DUPLICATE
        └──────────────┘

   Backup-runner container: cron, RMAN scripts, Data Pump, recovery verification
   Queue (AQ): outbox_events → consumers
```

`docker-compose` setup:
- `oraauditpay-oltp`: Oracle Database Free, with volumes for datafiles and the Fast Recovery Area (FRA)
- `oraauditpay-dwh`: a separate instance for a data warehouse
- `oraauditpay-standby`: a standby instance (provisioned via `DUPLICATE`)
- `oraauditpay-api`: a REST service
- `oraauditpay-backup-runner`: a scheduler for backups and recovery drills
- (optional) `grafana` + `oracledb_exporter`

Naming convention: all containers, volumes, and networks carry the `oraauditpay-` prefix (e.g. container `oraauditpay-oltp`, volume `oraauditpay-oltp-data`, network `oraauditpay-net`). Container names are set explicitly via `container_name`.

Image: the official Oracle Database Free container image (`container-registry.oracle.com/database/free`, Full variant), pinned to a version tag (see [ADR-0002](adr/0002-oracle-image.md)). The product is named Oracle AI Database 26ai Free; image tags use `23.26.x`.

## 7. Principles

- Business logic resides in the database (PL/SQL packages); the service acts as a thin wrapper.
- Financial data is immutable: only additions and reversals (storno) are permitted.
- No changes to critical data occur without an audit trail.
- The entire schema is managed via migrations (Liquibase or Flyway), and the environment can be provisioned with a single command.
- All recovery-related procedures are documented through scripts and runbooks.
- Each stage concludes with a functional state and an entry in the README.

## 8. Roadmap

### Stage 0. Test Environment
- `docker-compose` with Oracle Free, volumes, and health checks
- Connectivity via SQL*Plus / SQLcl, listener, and `tnsnames.ora`
- **Result:** The database starts up successfully and persists across container recreations

### Stage 1. Schema and Instance
- A dedicated PDB and schemas (owner, application, audit, reporting), along with tablespaces for data and indexes
- Memory parameters, ARCHIVELOG mode, and FRA (Fast Recovery Area)
- Tables, constraints, and indexes; interval partitioning for `transactions` and `audit_trail`
- Chart of accounts, currencies, and reference data (lookups/dictionaries)
- **Result:** Migrations create the schema from scratch

### Stage 2. Financial Core and Audit
- Double-entry bookkeeping and the invariant that the sum of all ledger entries must equal zero
- Prohibition of `UPDATE` or `DELETE` operations on ledger entries; use of reversal entries (storno) instead
- Transaction state machine, holds, limits, and overdraft handling
- Audit triggers on key entities, a package for writing to `audit_trail`, and propagation of the application user context
- Hash-chaining of ledger entries and audit records, along with verification procedures
- **Result:** Every transaction produces accurate ledger entries and audit records; automated tests verify that all invariants are maintained

### Stage 3. PL/SQL API
- `pkg_accounts`, `pkg_transfers`, `pkg_fx`, `pkg_fees`, `pkg_interest`, `pkg_reports`, `pkg_audit`
- Transfers: `SELECT ... FOR UPDATE`, locking order, exception handling, idempotency
- End-of-day processing, fees, and interest: `BULK COLLECT` + `FORALL`, `DBMS_SCHEDULER`
- Currency conversion, balance snapshots
- Statements: `SYS_REFCURSOR` and data export via `UTL_FILE`
- utPLSQL tests
- **Result:** all functionality is accessible via package calls

### Stage 4. REST Service, Events, and Load
- Endpoints: create account, transfer, hold, balance, statement, change history (audit)
- Outbox pattern and Advanced Queuing
- Parallel load script, "hot account" scenario
- **Result:** a functional service, reproducible load, and measurements of concurrency/contention

### Stage 5. Backups and Encryption
- RMAN `CONFIGURE`: retention policy, control file autobackup
- Full backups weekly, daily incremental backups (block change tracking is available), archived logs
- Free edition: RMAN compression and encryption are available; parallel backup/recovery and unused block compression are not, so backups run on a single channel (see the [feature matrix](oracle-free-feature-matrix.md))
- `CROSSCHECK`, `DELETE OBSOLETE`, `VALIDATE`, `RESTORE VALIDATE`
- Data Pump for logical exports
- TDE and backup encryption
- **Result:** automated, encrypted backups with logging and validation

### Stage 6. Recovery Exercises

| Scenario | What is being practiced |
|---|---|
| Loss of a datafile | `RESTORE DATAFILE` / `RECOVER` |
| Loss of a control file | Recovery from an autobackup |
| Loss of redo logs | Incomplete recovery |
| `DELETE` without a `WHERE` clause | Flashback Table / Flashback Query / Flashback Database, and database-level PITR (Free has no tablespace PITR and no table recovery from backups; PDB-level PITR to be verified) |
| Loss of an entire volume | `RESTORE` to a clean container, `DUPLICATE` |
| Loss of a TDE wallet | Recovery from a wallet backup |
| Data tampering (bypassing the application) | Detection via hash chains and auditing |

For each scenario: a "breakage" script, a runbook, and measurement of RTO/RPO. Following every recovery, mandatory checks must be performed: transaction invariant verification, hash chain validation, and audit continuity.

### Stage 7. DWH
- Separate instance / PDB; loading only committed data and audit trails
- Comparison of loading methods: DB link + `INSERT ... SELECT`, materialized views (MVs) with `REFRESH FAST`, CDC based on SCN, and `EXCHANGE PARTITION`
- Star schema: facts and dimensions (date, account, transaction type, currency), bitmap indexes, and MVs with `QUERY REWRITE`
- Reports: client turnover, commission income, balance concentration, and audit history of changes
- Retention policy in OLTP: data compression and `DROP PARTITION` following data extraction; legal holds
- **Result:** Data marts and reports built on top of the DWH

### Stage 8. Reconciliation and Anti-Fraud
- Importing external statements (external tables / SQL*Loader), automated matching, and discrepancy reporting
- Anti-fraud rules (velocity, transaction amounts, blacklists), `MATCH_RECOGNIZE`
- **Result:** Identified discrepancies and triggered alerts are logged and audited

### Stage 9. Replication and Standby
- Manual standby: `DUPLICATE` and periodic application of archived redo logs
- Manual switchover/failover; description of the procedure
- Data Guard (not available in Free; used only if an Enterprise Edition environment becomes available)
- Free edition: the manual standby is the baseline; `DUPLICATE` and manual log apply are to be verified
- **Result:** A documented switchover to the standby system

### Stage 10. Security
- Data Redaction, VPD, role-based access control, Unified Auditing, and Fine-Grained Auditing
- Check the Unified Auditing state in the chosen image and enable it explicitly where required
- Data masking for the test schema
- **Result:** Access matrix and verification that the application cannot modify audit records

### Stage 11. Diagnostics, Tuning, and Monitoring
- AWR/Statspack, `EXPLAIN PLAN`, `DBMS_STATS`, analysis of slow queries
- `adrci`, alert log, trace files
- (Optional) Grafana + `oracledb_exporter`

### Stage 12. Documentation and Finalization
- CI in GitHub Actions (migrations + utPLSQL)
- Architecture diagram, "Disaster Recovery" section including results of disaster recovery drills
- `runbooks/` directory

## 9. Repository Structure (Preliminary)

```
ora_audit_pay/
├── docker-compose.yml
├── ROADMAP.md
├── db/
│   ├── migrations/        # Liquibase/Flyway
│   ├── plsql/             # Packages, triggers
│   ├── audit/             # Audit schema and packages
│   └── tests/             # utPLSQL
├── api/                   # REST service
├── dwh/                   # Data warehouse schema and loading processes
├── recon/                 # Reconciliation, external tables
├── backup/
│   ├── rman/              # RMAN scripts
│   ├── datapump/
│   └── cron/
├── chaos/                 # Chaos engineering (fault-injection) scripts
├── runbooks/              # Recovery procedures
├── load/                  # Load testing scripts
├── scripts/               # Environment helper scripts
└── docs/
```

## 10. Limitations and Risks

- Oracle Free limits: 2 CPUs, 2 GB RAM (SGA and PGA together), 12 GB of user data. There is no support and no patches (including security patches), so the stand stays local and is updated only by moving to a newer image tag.
- Features confirmed as available in Free: Multitenant (up to 16 PDBs), Partitioning, TDE, RMAN and Data Pump encryption, Data Redaction, VPD, fine-grained auditing, Diagnostics and Tuning packs (AWR), Flashback Table and Flashback Database, Transactional Event Queues, Lock-Free Reservation.
- Features confirmed as unavailable in Free: Data Guard and Active Data Guard, Flashback Transaction (Query), parallel backup and recovery, tablespace PITR, table recovery from RMAN backups, parallel query/DML and parallel Data Pump, Database Resource Manager. Alternatives are listed in the [feature matrix](oracle-free-feature-matrix.md).
- Not confirmed by the documentation and to be verified at runtime: blockchain tables, classic Advanced Queuing, PDB-level PITR, `RMAN DUPLICATE` for a standby.
- Running multiple Oracle instances simultaneously requires significant host resources; therefore, they should be started in stages.
- Oracle images may require the acceptance of a license agreement.
- This is an educational project; it is not a functional payment system and does not claim to comply with regulatory requirements (such as PCI DSS).

## 11. Open Questions

- [ ] Service language: Python (FastAPI) or Java (Spring Boot)
- [x] Image: the official Oracle Database Free image (Full, pinned), see [ADR-0002](adr/0002-oracle-image.md)
- [ ] Migrations: Liquibase or Flyway
- [ ] Access to an Enterprise Edition environment for Data Guard (not available in Free)
- [ ] Format for "before/after" values in audit logs: JSON or column-based
- [ ] Host resources (RAM, disk)

## 12. Readiness Criteria

- The environment can be provisioned using a single command in a reproducible manner.
- The double-entry invariant and the immutability of ledger entries are protected by tests.
- Any modification to key entities generates an audit trail; attempts to bypass this are verified via tests.
- Hash chains for ledger entries and audit logs pass validation, including after system recovery.
- All scenarios from Stage 6 have been completed, runbooks have been authored, and RTO/RPO metrics have been measured.
- The DWH (Data Warehouse) is populated from the OLTP system according to a defined schedule.
- Reconciliation processes successfully detect pre-introduced discrepancies.
- The standby instance is capable of handling the workload following a failover.
- All tests are executed successfully within the CI pipeline.
