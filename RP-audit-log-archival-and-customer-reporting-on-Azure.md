# RP audit log archival and customer reporting on Azure

**Date:** 22 December 2026  
**System:** SchoolDNA60, SQL Server 2017 Standard Edition on an Azure VM  
**Status:** Proposal for an export-only pilot. Production deletion is not approved by this report.

## Executive recommendation

Keep the latest **90 days** of audit events in SQL Server for existing reports. Export approved event-level fields nightly to **Azure Data Lake Storage Gen2 (ADLS)** as compressed **Parquet** files. Query older events on demand through **Azure Synapse serverless SQL**. Generate Excel, CSV or PDF reports from those records rather than using previous reports as the archive.

Start with `audit_log_AppAccountService`. At 91.00 GiB, it accounts for about 55% of the non-backup space in the supplied inventory. The pilot should demonstrate that an archived period can reproduce a customer report, survive an interrupted export and be reconciled with SQL Server **without deleting any production data**.

This approach limits long-term SQL storage growth without adding Azure calls to login or application requests. It does not reduce the rate of incoming SQL writes. Reconsider real-time streaming only if write throughput or near-real-time access becomes a separate requirement.

## 1. Current database footprint

The supplied inventory measures **reserved SQL space**, including indexes and unused reserved pages. The sizing query reports GiB (1,024 MiB), although its column is labelled `reserved_gb`. These figures are not compressed file sizes or estimates of space immediately recoverable.

| Table or group | Rows | Reserved GiB | Rollout |
|---|---:|---:|---|
| `audit_log_AppAccountService` | 208,360,711 | 91.00 | Pilot |
| `audit_login` | 11,926,390 | 44.45 | After credential sanitization |
| `audit_log_sso` | 10,426,023 | 17.69 | First expansion |
| `audit_log` | 5,322,767 | 8.42 | Second expansion |
| `audit_user_admin` | 3,822,375 | 4.71 | Second expansion |
| Other non-backup tables, including configuration | 67,464 | 0.11 | Classify individually |
| **Non-backup subtotal** | **239,925,730** | **166.38** | |
| `audit_log_bak_2024-12-04` and empty `audit_log_bak_2024-07-03` | 71,276,474 | 19.92 | Separate backup review |
| **Total** | **311,202,204** | **186.30** | |

The three largest active tables account for **153.14 GiB, or 92%** of non-backup reserved space. The age distribution is not yet known. Deleting verified rows frees space for SQL Server to reuse; it does not automatically shrink database files or reduce the Azure VM disk bill.

## 2. Storage and reporting choices

| Option | Suitable use | Main limitation |
|---|---|---|
| **ADLS Gen2 + Parquet + Synapse serverless SQL** | Long-term event history, filtering, grouping and occasional custom reports | Requires a query layer and deliberate partitioning |
| Separate SQL reporting database | Frequent interactive queries or heavy relational joins | Another database to operate, size and fund |
| Azure Table Storage | Predictable lookups by partition and row key | Less suitable for ad hoc SQL joins and aggregations |
| Excel, CSV or PDF | Scheduled or customer-facing deliverables | Summaries omit details; Excel worksheets are limited to 1,048,576 rows; PDFs are not a reliable query source |

For example, a monthly login summary cannot answer a later request for individual failed logins by school and time. Retaining approved event fields allows both reports to be generated without keeping credentials or entire request payloads.

## 3. Proposed architecture

```mermaid
flowchart TD
    App["RP application / AuditLog.cs"] --> SP["Existing audit stored procedures"]
    SP --> DB[("SQL Server 2017 on Azure VM")]
    DB -->|Private connection| ADF["Nightly Azure Data Factory pipeline"]
    ADF --> Stage["Restricted staging area"]
    Stage --> Check["Reconcile exported records with SQL"]
    Check -->|Failed| Alert["Alert and retry; keep SQL rows"]
    Check -->|Passed| Lake["Published Parquet in ADLS Gen2"]
    Lake --> SQL["Synapse serverless SQL"]
    SQL --> Reports["Authorized reporting service"]
    DB -->|Recent history| Reports
    Reports --> Output["Excel / CSV / PDF"]
    Lake -->|Confirm published batch| Ledger[("SQL archive control table")]
    Ledger --> Agent["SQL Agent: recheck eligibility and purge in batches"]
    Agent -->|Verified rows older than 90 days only| DB
```

Use Azure Data Factory (ADF) with a self-hosted integration runtime on a suitable host in the SQL VM's virtual network. Reuse an existing runtime if it has capacity. Connect privately to SQL Server using a least-privileged identity. Use managed identities for supported Azure storage and query access. Do not expose the SQL VM to the public internet.

The pilot needs no changes to the four audit procedures. The existing [C# writer](../TestBuilder_Dll/Common/AuditLog.cs) enriches the following calls with retention metadata:

| Procedure | Destination |
|---|---|
| `s_audit_log` | Routed by action prefix through `audit_log_action_config`; defaults to `audit_log` |
| `s_audit_log_login` | `audit_login` |
| `s_audit_log_admin` | `audit_user_admin` |
| `s_audit_log_sso` | `audit_log_sso`, also reachable by the generic procedure |

Use an explicit list of approved event tables and column mappings. Compare it with production routing and cleanup configuration before each rollout. Do not automatically archive or delete every table matching `audit_log*`. In particular, confirm the schemas and policies for `audit_log_RegisterTools` and `audit_log_MCEduhub`, which appear in the production inventory but not the supplied retention migration.

## 4. Data layout, privacy and retention

Partition published data by retention policy, source table and event date. Keep staging and generated reports outside the published query path.

```text
rp-audit-archive/
  3Years/audit_log_AppAccountService/2026/12/21/part-0001.parquet
  3Years/audit_login/2026/12/21/part-0001.parquet
  5Years/audit_log_sso/2026/12/21/part-0001.parquet
rp-audit-reports/
  <customer-id>/2026/12/LoginSummary.xlsx
```

Preserve `log_id`, the source event timestamp, school and user identifiers where authorized, event details, `origin_country` and `retention_policy`. Keep table-specific fields where needed. Confirm the SQL VM time zone: the procedures use `GETDATE()` and the source `DATETIME` has no time-zone offset. Document the reporting time zone and use half-open intervals `[start, end)` for every extract and report.

### Privacy requirements before export

- Use explicit approved column lists, not `SELECT *` on event tables. Review free-text fields and XML for credentials, tokens and personal data before they leave SQL Server.
- The [login writer](../TestBuilder_Dll/Common/AuditLog.cs#L125-L135) can copy the posted `PWD` field into `user_login_password` **and** pass the original XML as log data. Stop capturing credentials at source. Exclude the password column and omit or sanitize the payload before enabling login exports. Review existing copies separately.
- Restrict raw storage to pipeline and authorized reporting identities. Enforce customer and school scope in the reporting service, not just in a filename or a user-supplied filter. Log report access and downloads.
- Confirm approved storage regions, redundancy, legal holds and handling of personal data before backfill. Request origin alone does not establish a customer's residency obligations.

### Lifecycle

The [current application policy](../TestBuilder_Dll/Common/Utility/RetentionPolicyUtils.cs) assigns `5Years` to Indonesia (`ID`) and `3Years` to other country codes, including `ZZ`. Preserve the recorded policy. Missing metadata is not equivalent to an explicitly recorded `ZZ`.

| Age or condition | Proposed handling |
|---|---|
| Latest 90 days | SQL Server plus published daily Parquet in Hot storage after export |
| After 90 days through year one | Online Cool storage if retrieval patterns justify it |
| After year one until expiry | Online Cold storage if cost-effective; avoid offline Archive tier for on-demand SQL |
| Three or five calendar years from the event | Expire under the approved policy after checking legal holds |
| Missing or invalid timestamp or policy | Isolate for review, alert the owner and block automatic deletion |
| Generated reports | Expire after 30 days or sooner if required by the underlying policy |

Calculate expiry from **event time**, not blob creation or modification time. A historical export uploaded today must not receive a fresh three or five years. Use a scheduled expiry job that evaluates partition dates, policy and holds. Delete a whole file only when all its records are eligible. Use Azure lifecycle rules for tier changes where blob age is appropriate.

## 5. Nightly export and safe SQL cleanup

1. **Extract.** Start with the previous complete day, by approved table and policy. Use bounded date ranges and schema-specific projections. Backfill historical days in small, throttled batches outside peak hours.
2. **Stage.** Write a unique batch outside the published path. Record its scope, schema version, source keys and counts. Use `(source_table, log_id)` as the event identity. Random GUIDs are not chronological watermarks.
3. **Verify.** Read the Parquet back. Compare counts, distinct keys, missing or extra keys and the approved field values or their deterministic digests. Matching counts alone are insufficient.
4. **Publish.** Expose only a complete, verified batch. Ensure a retry cannot publish duplicate rows or overwrite a good batch with a partial export. Record the published location and verification result.
5. **Reconcile.** Revisit recent partitions and recheck older rows before cleanup to catch late arrivals, backfills or changes. Alert on failed, stalled or unexplained batches.
6. **Purge only after separate approval.** SQL Agent rechecks that each candidate is older than 90 days, unchanged, present in a verified published batch and not on hold. Delete by verified keys in short transactions, starting at up to 5,000 rows per batch. Monitor transaction log growth, locking and application latency. Stop on mismatch.

Keep the export identity separate from the purge identity. If storage or verification fails, keep the source rows, disable cleanup for the affected scope and retry. Never purge by date alone.

### Proposed control records

| Control record | Minimum information |
|---|---|
| `dbo.audit_archive_batch` | Batch ID, source table, event interval, policy, schema version, published path, source and archive counts, verification status, timestamps and failure reason |
| Batch manifest | Exact exported event identities and content digests, linked to the batch; keep large manifests outside the application database |
| Cleanup history | Batch ID, rows eligible, rows deleted, exceptions, completion time and operator or job identity |

Suggested states: `STAGED` → `VERIFIED` → `PUBLISHED` → `PURGED`. A failed batch is not eligible for cleanup. Keep enough history to reconcile retries and investigate gaps.

Before enabling cleanup, inspect live indexes, active SQL Agent jobs and delete triggers. The database project shows a date index for `audit_log_AppAccountService` and an action-first index for `audit_log_sso`. Evaluate date-first indexes for other large tables against actual plans. Schedule any required offline index builds in a maintenance window on SQL Server 2017 Standard.

## 6. Customer reporting

Route the latest 90 days to SQL Server and older periods to Synapse. For a request spanning both, use one agreed cutoff, query non-overlapping intervals and reconcile by event identity. Check archive coverage first; do not return an incomplete report as though it were complete. Include both policy partitions where applicable.

Example: a Synapse serverless SQL query for one school's December 2025 SSO activity. This assumes the `AuditDataLake` external data source points to the published archive, `@school_id` is supplied by the authorized reporting layer and the stored event dates use the reporting calendar.

```sql
SELECT
    a.sch_id,
    a.user_name,
    a.action_id,
    COUNT_BIG(*) AS sso_count
FROM OPENROWSET(
    BULK '*/audit_log_sso/2025/12/*/*.parquet',
    DATA_SOURCE = 'AuditDataLake',
    FORMAT = 'PARQUET'
) AS a
WHERE a.filepath(1) IN ('3Years', '5Years')
  AND a.sch_id = @school_id
  AND a.action_datetime >= '2025-12-01'
  AND a.action_datetime < '2026-01-01'
GROUP BY a.sch_id, a.user_name, a.action_id
ORDER BY sso_count DESC;
```

Before switching existing reports, compare `s_monthly_rpt_PrivilegeAccAcitvities_MOE`, `s_report_pilot_content` and the Sri Sempurna SSO report against known periods. Some reports join current users, schools and roles; the SSO report also extracts an identifier from `action_data`. Preserve the approved extracted fields and decide whether reports require event-time or current reference data. A SQL Server stored procedure cannot be assumed to run unchanged against lake files.

Generate weekly or monthly reports only where customers need them. Cache outputs separately by customer, report version, date range and parameters. Apply the same authorization checks to cached downloads as to newly generated reports.

## 7. Cost and implementation plan

As a **sizing scenario only**, if Parquet occupies 20–50% of the 166.38 GiB non-backup SQL footprint, the initial archive would be about **33–83 GiB**. This is not a measured compression ratio. The source includes indexes, and the amount eligible for archival is unknown.

Measure compressed bytes per day and per policy during the pilot. Forecast storage from those daily volumes and the remaining retention periods. Price storage, redundancy, retrieval, ADF execution, integration runtime hosting, private networking and Synapse data scanned in the selected Azure region. For illustration only, at US$5/TB scanned, a 10 GB scan costs about US$0.05 before other charges. Confirm current regional rates before budgeting.

Start with daily partitions. Consider merging small files only if measured query costs or latency justify it and expiry boundaries remain enforceable.

| Phase | Deliverable | Indicative effort |
|---|---|---:|
| Assessment | Growth, routing, retention, indexes and cleanup inventory | 1–2 days |
| Export-only pilot | AppAccountService Parquet export and equivalent SQL report | 2–3 days |
| Automation | Scheduling, reconciliation, retries and alerts | 3–5 days |
| Backfill | Approved tables migrated in limited batches | 2–4 days |
| SQL cleanup | Controlled rollout after approval and recovery exercise | 2–3 days |
| Reporting | Historical queries and customer exports | 3–5 days |
| **Total** | **Engineering effort, excluding approvals and transfer time** | **13–22 days** |

### Acceptance criteria before production deletion

- No unexplained differences in exported keys or approved values; reruns produce no duplicate events.
- A representative report matches SQL results, including a period crossing the 90-day boundary.
- Interrupted exports, late events, missing policies and legal holds cannot cause unverified deletion.
- A recovery exercise demonstrates that archived records can be retrieved and read independently.
- The data owner approves retention, sanitization, report access and expiry; the DBA approves measured workload impact and the cleanup window.

## Appendix: read-only sizing and configuration queries

Run on `SchoolDNA60` during a quiet period or on a suitable current replica. The first query can scan a large index. It uses SQL Server's calendar day and excludes today from the 30-complete-day growth sample.

```sql
DECLARE @today date = CONVERT(date, GETDATE());

SELECT
    MIN(action_datetime) AS earliest_record,
    MAX(action_datetime) AS latest_record,
    COUNT_BIG(*) AS total_records,
    COUNT_BIG(CASE
        WHEN action_datetime < DATEADD(day, -90, @today)
        THEN 1 END) AS older_than_90_days,
    COUNT_BIG(CASE
        WHEN action_datetime >= DATEADD(day, -90, @today)
         AND action_datetime < @today
        THEN 1 END) AS last_90_complete_days,
    COUNT_BIG(CASE
        WHEN action_datetime >= DATEADD(day, -30, @today)
         AND action_datetime < @today
        THEN 1 END) AS last_30_complete_days,
    COUNT_BIG(CASE
        WHEN action_datetime IS NULL
        THEN 1 END) AS missing_datetime
FROM dbo.audit_log_AppAccountService;
```

```sql
SELECT audit_table_name, action_id
FROM dbo.audit_log_action_config
ORDER BY audit_table_name, action_id;

SELECT audit_table_name
FROM dbo.audit_log_tables_for_cleanup
ORDER BY audit_table_name;

SELECT sqn, audit_table_name, [level]
FROM dbo.audit_log_tables
ORDER BY sqn;
```

Use aggregate results and configuration names for planning. No production credentials or individual audit payloads are needed.
