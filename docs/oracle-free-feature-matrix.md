# Oracle Free: feature availability matrix

Reviewed: 2026-12-25 (task #2, [ADR-0002](adr/0002-oracle-image.md)).

**Product naming.** Oracle Database Free is now published as *Oracle AI Database 26ai Free*. Community container tags still use the `23.26.x` version numbers.

**Sources.**
- Oracle AI Database Licensing Information User Manual, Release 26 (G43241-15): tables in "Permitted Features, Options, and Management Packs by Oracle AI Database Offering" and "Oracle AI Database Options and Their Permitted Features", column **Free**. <https://docs.oracle.com/en/database/oracle/oracle-database/26/dblic/Licensing-Information.html>
- Oracle AI Database Free FAQ (resource limits, support). <https://www.oracle.com/database/free/faq/>

**How to read this.** `Y` in the manual means the feature is *permitted* in the Free offering. It is not proof that it is installed and enabled in a given container image. Items marked **verify** must be checked at runtime (for example with `SELECT parameter, value FROM v$option ORDER BY 1;` and by trying the feature) in the stage shown in the "Used in" column.

## 1. Limits and support

| Item | Free | Impact on the project |
|---|---|---|
| Compute | 2 CPUs for foreground processes | Parallel features are mostly unavailable anyway (see section 4) |
| Memory | 2 GB RAM (SGA and PGA combined) | The container needs at least 2 GB. Plan host RAM for OLTP, DWH, and standby together |
| User data | 12 GB, regardless of compression | Partition retention in OLTP is a real need, not only an exercise (stage 7) |
| Pluggable databases | Up to 16 per CDB, the real number may be lower because of resource limits | Enough for OLTP and DWH PDBs |
| Support and patches | None. No service requests, no patches, including security patches | Updates only by moving to a newer image tag; keep the stand local (SECURITY.md) |
| Scope of limits | Defined for a Free database installation | OLTP, DWH, and standby are separate containers, so each has its own budget (confirm in practice) |

## 2. Features the project plans to use

| Capability | Free | Used in stage | Impact / fallback |
|---|---|---|---|
| Multitenant (PDBs) | Y, up to 16 | 1, 7 | None |
| Partitioning (interval, `EXCHANGE PARTITION`) | Y | 1, 7 | None |
| TDE for columns | Y | 5, 10 | None |
| TDE for tablespaces | Y, but the online method to encrypt, rekey, or decrypt an existing tablespace is not supported | 5, 10 | Create tablespaces encrypted from the start, or use the offline method |
| RMAN backup encryption to disk | Y (Advanced Security is included in Free) | 5 | None |
| Data Pump export encryption | Y (Advanced Security) | 5 | None |
| Data Redaction | Y (Advanced Security) | 10 | None |
| Virtual Private Database | Y | 10 | None |
| Fine-grained auditing | Y | 2, 10 | None |
| Unified Auditing | Not listed in the table (core feature); the default state in the official image is to be verified | 2, 10 | Enable explicitly in migrations if it is not enabled |
| Database Vault, Label Security | Y (included options) | 10 (optional) | Optional hardening of the audit schema |
| Privilege Analysis, Transparent Sensitive Data Protection | Y | 10 | None |
| Flashback Table | Y | 6 | None |
| Flashback Database | Y | 6 | None |
| Flashback Transaction, Flashback Transaction Query | **N** | 6 | The "accidental DELETE" drill uses Flashback Table, Flashback Query (`AS OF`), Flashback Database, or point-in-time recovery |
| Flashback Time Travel (Flashback Data Archive), basic | Y (basic is in all offerings) | 2, 4 | Optimization for history tables is **N** (Advanced Compression feature "not available with Free") |
| Blockchain tables | Not listed in the manual | 2 | **Verify.** The planned hash chain uses `STANDARD_HASH` and does not depend on them |
| Diagnostics Pack (AWR, ASH) | Y | 11 | Check that `control_management_pack_access` includes `DIAGNOSTIC` before using AWR |
| Tuning Pack, SQL Tuning Sets | Y | 11 | None |
| SQL Plan Management | Y | 11 | Automatic and real-time SPM are **N** |
| Data Guard (Redo Apply, SQL Apply, Snapshot Standby) | **N** | 9 | Manual standby via RMAN `DUPLICATE` and applying archived logs is the baseline |
| Active Data Guard | **N** | 9 | Same as above |
| Transactional Event Queues (TxEventQ) | Y (with a restricted-use Partitioning license) | 4 | Classic AQ is a core feature and is not listed in the table: **verify** |
| Lock-Free Reservation | Y | 3, 4 | Candidate solution for the "hot account" scenario |
| Materialized view query rewrite | Y | 7 | None |
| Bitmap indexes, basic table compression, advanced compression | Y | 7 | None |
| LogMiner | Y | 7 | Optional CDC source for the DWH load |
| Online index rebuild, online table redefinition | Y | 1, 3 | None |

## 3. Backup and recovery (RMAN)

| Capability | Free | Impact / fallback |
|---|---|---|
| Block change tracking (fast incrementals) | Y | Use it in the incremental backup plan (stage 5) |
| Duplexed backup sets | Y | None |
| Block-level media recovery | Y | Can be a drill scenario (stage 6) |
| Trial recovery | Y | None |
| Cross-platform backup and recovery | Y | None |
| RMAN backup compression | Y (Advanced Compression is included in Free) | None |
| Parallel backup and recovery | **N** | Single-channel backups; recovery times are measured accordingly (RTO) |
| Unused block compression in backups | **N** | Backups may be larger than on EE |
| Tablespace point-in-time recovery | **N** | Use database-level recovery or Flashback; PDB-level PITR: **verify** (stage 6) |
| Recovering tables and partitions from RMAN backups | **N** | Use Flashback Table or logical restore through Data Pump |
| Online datafile move | **N** | Plan datafile placement in stage 1 |
| `RMAN DUPLICATE` for a manual standby | Not listed in the manual | **Verify** (stage 9) |

## 4. Parallelism and performance

| Capability | Free |
|---|---|
| Parallel query and DML, parallel statistics, parallel index build, in-memory parallel execution | **N** |
| Parallel Data Pump export and import | **N** |
| Database Resource Manager, Instance Caging | **N** |
| Automatic Indexing, real-time statistics | **N** |
| Database In-Memory | Y (limited in practice by the 2 GB memory limit) |

## 5. Items to verify at runtime

| Item | Verify in |
|---|---|
| Output of `V$OPTION` for Partitioning, Advanced Security, Multitenant, Oracle Data Guard, Unified Auditing | #4 (connection checks) |
| Default values of `control_management_pack_access`, `job_queue_processes`, `cpu_count`, ARCHIVELOG mode, Unified Auditing state | #4 |
| Health check script `/opt/oracle/checkDBStatus.sh` and the setup/startup script directories | #3 |
| Presence of `rman` and `adrci` in the container | #4 |
| Blockchain tables | stage 2 |
| Classic AQ in addition to TxEventQ | stage 4 |
| PDB-level point-in-time recovery | stage 6 |
| `RMAN DUPLICATE` and manual log apply for a standby | stage 9 |
| Offline TDE encryption of an existing tablespace | stage 5 |
