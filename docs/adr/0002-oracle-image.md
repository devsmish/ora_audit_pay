# ADR-0002: Oracle Database image and version

- Status: Accepted
- Date: 2026-12-25
- Related tasks: #2

## Context

The stand runs Oracle Database Free in Docker (OLTP now, DWH and standby later). The image must provide what the roadmap needs: RMAN, `adrci`, Data Pump, partitioning, TDE, AWR, PL/SQL packages, and a healthcheck usable from `docker compose`. It must also be repeatable: the same tag gives the same database on every machine. The project is about administering and tuning Oracle, so the database should start with its default parameters, and every change should be made explicitly in the repository.

Facts established in this review (details and sources: [feature matrix](../oracle-free-feature-matrix.md)):

- The product is now named *Oracle AI Database 26ai Free*. Image tags still use `23.26.x` version numbers.
- Free is limited to 2 CPUs, 2 GB RAM, and 12 GB of user data. It is unsupported and receives no patches.
- Data Guard and Active Data Guard are not available in Free. The standby in stage 9 is therefore manual.
- Partitioning, TDE (tablespaces and columns), RMAN and Data Pump encryption, Data Redaction, VPD, fine-grained auditing, Diagnostics and Tuning packs, Flashback Table and Flashback Database are permitted.
- Several RMAN capabilities are not available: parallel backup and recovery, tablespace point-in-time recovery, and table recovery from backups.

Two image families exist:

- **Official Oracle image** `container-registry.oracle.com/database/free` in two variants: Full and Lite. Oracle recommends Full for development and recommends replacing `latest` with a versioned tag from the registry tag list. Tags follow the pattern `23.26.N.0`, with suffixes such as `-lite`, `-amd64`, and `-arm64`. According to the container documentation, the Free image needs no registry credentials to pull, and Full and Lite must not be switched on an existing data volume.
- **Community image** `gvenzl/oracle-free`, flavors `slim`, regular, and `full`, each optionally with `-faststart`. It is unofficial. Tags carry an explicit support status, and old tags are retired quickly. According to the maintainer's image details, `slim` removes `rman`, the regular flavor removes `adrci`, and every flavor applies container-oriented settings (for example `JOB_QUEUE_PROCESSES=1`, Unified Auditing disabled in the `full` flavor).

## Options

1. **Official Full image, pinned to a versioned tag.**
   Pros: published by Oracle; the standard installation with default parameters, so nothing is changed behind the repository's back; provides a setup/startup script mechanism, the `ORACLE_PWD` variable, and a health check script; the version tags are listed in the registry.
   Cons: the documentation targets Podman (the image itself is an OCI image and runs under Docker); a larger image (the documentation asks for 13 GB of free space); no convenience variables for creating a user or an extra PDB, so these steps live in scripts and migrations.
2. **`gvenzl/oracle-free:<version>-full`.**
   Pros: convenient variables (`APP_USER`, `ORACLE_DATABASE`), smaller, explicit tag support policy.
   Cons: unofficial; applies its own parameter changes; tags are retired quickly.
3. **`gvenzl` regular or `slim`.** Rejected: they lack `adrci` (regular) and `rman` (`slim`), which the backup, recovery, and diagnostics stages require.
4. **Any `-faststart` flavor.** Rejected: it trades image size for fast startup and is meant for throw-away test containers without persistence. This project needs persistent volumes and recovery drills.
5. **Official Lite image.** Rejected: it is meant for CI and demos and has a reduced feature set (the limitations list was not reviewed in detail, since Oracle recommends Full for development).

## Decision

Use option 1: **the official Oracle Database Free image, Full variant, pinned to a versioned tag.**

- Image: `container-registry.oracle.com/database/free:<tag>`, configured through the `ORACLE_IMAGE` variable in `.env`.
- Initial pin: `23.26.3.0`. The tag name follows the pattern of the published tags, but the Full tag list was not read directly in this review. Confirm the tag in the current registry tag list when #3 is implemented, and record the image digest in the documentation.
- The community Full image remains a documented alternative only. It is not a drop-in replacement: the environment variables, the health check, and the script directories differ, so a switch means changing the compose file and creating a new data volume.

## Consequences

- #3 follows the official contract: `ORACLE_PWD` sets the `SYS`, `SYSTEM`, and PDB admin passwords; the data volume is mounted at `/opt/oracle/oradata`; scripts go to `/opt/oracle/scripts/setup` (run after the first database setup) and `/opt/oracle/scripts/startup` (run on every start); the health check is `/opt/oracle/checkDBStatus.sh`. The script locations and the health check script are confirmed when #3 is implemented.
- The default PDB is `FREEPDB1`. The project PDB (`ORAAUDITPAY_PDB`, variable `ORACLE_PDB_NAME` in `../../.env.example`) and the users are created by scripts and migrations in stage 1.
- Parameters keep their Oracle defaults. The values that matter for this project (`control_management_pack_access` for AWR, `job_queue_processes` for `DBMS_SCHEDULER`, ARCHIVELOG mode, Unified Auditing state) are checked in #4 and changed explicitly in migrations where needed.
- Free receives no patches, so security fixes arrive only with newer image tags. Version bumps are deliberate: take a backup or an export first. The stand stays local.
- The `rman` and `adrci` checks, `V$OPTION` output, and the open items from the matrix (section 5) are verified in #3 and #4 and in the stages listed there.
- `../PROJECT.md` is updated: Free-specific constraints are recorded in stages 5, 6, 9, and 10, in section 10 (limitations), and in section 11 (open questions).
- Risk: the pinned tag name is not confirmed yet. Mitigation: confirm it in #3 before the first pull, and pin the digest.

## References

- Oracle AI Database Licensing Information User Manual, Release 26 (G43241-15): <https://docs.oracle.com/en/database/oracle/oracle-database/26/dblic/Licensing-Information.html>
- Oracle AI Database Free FAQ: <https://www.oracle.com/database/free/faq/>
- Official container image documentation and tag list: <https://container-registry.oracle.com/ords/ocr/ba/database/free>
- Oracle container build files (environment variables, setup and startup scripts): <https://github.com/oracle/docker-images/tree/main/OracleDatabase/SingleInstance>
- Community image documentation and image details (alternative): <https://github.com/gvenzl/oci-oracle-free>
