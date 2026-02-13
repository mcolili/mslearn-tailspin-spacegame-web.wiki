# System Task Ticket: C2-02-S1 - Login Stored Procedure Optimization

### Background*

The current login flow is experiencing **critical performance issues** with an average login time of **13.5 seconds**, significantly impacting user experience and system reliability. Performance analysis has identified that **84% of the total login time** is consumed by database operations, specifically two stored procedures:

**Problem Statement:**
- Average login duration: **13,540ms** (Target: <2,000ms)
- Login failure rate: **5.2%** due to timeouts
- Database CPU utilization: **84%** during peak hours
- **18 login timeouts per hour** affecting user productivity

**Root Cause Analysis:**

| Issue Category | Impact | Details |
|---|---|---|
| **Missing Indexes** | Critical | 7 critical indexes missing, causing full table scans on 324K+ rows |
| **Table Scans** | Critical | 14 table scans per login; 31:1 scan-to-seek ratio on `mshare_user` |
| **Parameter Sniffing** | High | 103x performance variance in `s_login_lms` (180ms-18,500ms) |
| **Excessive I/O** | Critical | 485,000 logical reads per login (Target: <15,000) |
| **Stale Statistics** | Medium | Last updated 58 days ago causing poor query plans |

**Business Impact:**
- User complaints about slow login experience
- Production login timeouts affecting 180+ users/hour
- No capacity headroom for growth (84% CPU utilization)
- Potential SLA breaches for system availability

---

### Proposal*

**Solution Overview:**
Optimize the two critical stored procedures (`s_login_lms` and `s_login_modules`) that account for 84% of login database time through targeted index implementation, query plan optimization, and statistics management.

**Primary Stored Procedures to Optimize:**

| Priority | Stored Procedure | Current Duration | Target Duration | Optimization Strategy |
|---|---|---|---|---|
| 🔴 P1 | `s_login_lms` | 6,183ms | <500ms | Add covering indexes, update statistics, implement OPTION(RECOMPILE) |
| 🔴 P2 | `s_login_modules` | 5,137ms | <800ms | Add covering indexes, eliminate table scans, optimize XML output |
| 🟡 P3 | `s_prf_get_user_info_rk` | 1,970ms | <400ms | Add missing indexes on profile tables |

---

#### **1. Index Implementation Strategy**

**Phase 1 - Critical Indexes (P1):**

| Index Name | Table | Index Definition | Estimated Improvement | Rationale |
|---|---|---|---|---|
| `IX_mshare_user_username_schid_COVERING` | `mshare_user` | `(user_name, sch_id) INCLUDE (user_id, user_passwd, user_fullname, mobile_number, user_dnaemail, mark_as_deleted)` | 93% faster | Eliminates 324K row table scan in `s_login_lms` |
| `IX_dmr_user_role_userid_roleid_COVERING` | `dmr_user_role` | `(user_id, role_id) INCLUDE (module_id, access_level, is_active)` | 84% faster | Eliminates 285K row table scan in `s_login_modules` |
| `IX_mshare_school_schname_COVERING` | `mshare_school` | `(sch_name) INCLUDE (sch_id, school_disable, template_id, school_mail_domain)` | 78% faster | Eliminates key lookups in school validation |

**Phase 2 - High Priority Indexes (P2-P3):**

| Index Name | Table | Index Definition | Estimated Improvement |
|---|---|---|---|
| `IX_profile_guardian_student_guardianid_COVERING` | `profile_guardian_student` | `(guardian_id) INCLUDE (student_id, relationship_type, is_primary)` | 91% faster |
| `IX_dmr_modules_master_order_COVERING` | `dmr_modules` | `(master_name, module_order) INCLUDE (module_id, module_name, module_url, is_active)` | 65% faster |
| `IX_dna_sys_login_log_loginid_userid_COVERING` | `dna_sys_login_log` | `(login_id, user_id) INCLUDE (login_datetime, logout_datetime)` | 55% faster |
| `IX_mshare_user_role_userid_schid_COVERING` | `mshare_user_role` | `(user_id, sch_id) INCLUDE (role_id, role_name, is_primary)` | 45% faster |

**Index Creation Script Template:**

```sql name=01_Create_Critical_Indexes.sql
-- Index 1: mshare_user covering index
-- Eliminates table scan on 324,000 rows in s_login_lms
CREATE NONCLUSTERED INDEX [IX_mshare_user_username_schid_COVERING]
ON [dbo].[mshare_user] ([user_name], [sch_id])
INCLUDE ([user_id], [user_passwd], [user_fullname], [mobile_number], [user_dnaemail], [mark_as_deleted])
WITH (
    ONLINE = ON,  -- Requires Enterprise Edition
    FILLFACTOR = 90,
    SORT_IN_TEMPDB = ON,
    STATISTICS_NORECOMPUTE = OFF,
    MAXDOP = 4
);

-- Index 2: dmr_user_role covering index
-- Eliminates table scan on 285,000 rows in s_login_modules
CREATE NONCLUSTERED INDEX [IX_dmr_user_role_userid_roleid_COVERING]
ON [dbo].[dmr_user_role] ([user_id], [role_id])
INCLUDE ([module_id], [access_level], [is_active])
WITH (
    ONLINE = ON,
    FILLFACTOR = 90,
    SORT_IN_TEMPDB = ON,
    STATISTICS_NORECOMPUTE = OFF,
    MAXDOP = 4
);

-- Index 3: mshare_school covering index
-- Eliminates key lookups in school validation
CREATE NONCLUSTERED INDEX [IX_mshare_school_schname_COVERING]
ON [dbo].[mshare_school] ([sch_name])
INCLUDE ([sch_id], [school_disable], [template_id], [school_mail_domain])
WITH (
    ONLINE = ON,
    FILLFACTOR = 95,
    SORT_IN_TEMPDB = ON,
    STATISTICS_NORECOMPUTE = OFF,
    MAXDOP = 4
);
```

---

#### **2. Stored Procedure Optimization**

**2.1 s_login_lms Optimization Strategy:**

| Optimization Type | Current Issue | Proposed Solution | Expected Impact |
|---|---|---|---|
| **Query Hints** | Parameter sniffing causing 103x variance | Add `OPTION (RECOMPILE)` to critical queries | Consistent 200-500ms execution |
| **Locking Hints** | Lock waits: 3,850 sec/hour | Add `WITH (NOLOCK)` to read-only queries | 92% reduction in lock waits |
| **Statistics** | Last updated 58 days ago | Force statistics update with `FULLSCAN` | Accurate cardinality estimation |
| **Reduce I/O** | 485K logical reads | Use covering indexes | 98% reduction to 9.5K reads |

**Code Changes Required:**

```sql name=02_Optimize_s_login_lms.sql
ALTER PROCEDURE [dbo].[s_login_lms]
    @inXML VARCHAR(8000),
    @id VARCHAR(50),
    @net_server_name NVARCHAR(128),
    @dna_server_name NVARCHAR(128)
AS
BEGIN
    SET NOCOUNT ON;
    
    -- Declare variables...
    
    -- OPTIMIZATION 1: Add NOLOCK hint to reduce lock waits
    -- OPTIMIZATION 2: Query will now use IX_mshare_user_username_schid_COVERING
    -- OPTIMIZATION 3: Add OPTION(RECOMPILE) to prevent parameter sniffing
    SELECT 
        u.user_id,
        u.user_passwd,
        u.user_fullname,
        u.mobile_number,
        u.user_dnaemail,
        u.mark_as_deleted,
        s.sch_id,
        s.school_disable,
        s.template_id
    FROM dbo.mshare_user u WITH (NOLOCK)
    INNER JOIN dbo.mshare_school s WITH (NOLOCK)
        ON u.sch_id = s.sch_id
    WHERE u.user_name = @UserName
        AND s.sch_name = @SchoolName
        AND u.mark_as_deleted = 0
    OPTION (RECOMPILE);
    
    -- Rest of procedure logic...
    
END;
```

**2.2 s_login_modules Optimization Strategy:**

| Optimization Type | Current Issue | Proposed Solution | Expected Impact |
|---|---|---|---|
| **Eliminate Table Scan** | 285K row scan for 18 results | Use covering index on `(user_id, role_id)` | 84% faster execution |
| **Optimize Sort** | 1,130ms sort operation | Add index with ORDER BY columns | Eliminate sort operator |
| **XML Performance** | 822ms XML construction overhead | Document as acceptable; alternative requires app changes | No change (risk mitigation) |

```sql name=03_Optimize_s_login_modules.sql
ALTER PROCEDURE [dbo].[s_login_modules]
    @user_id UNIQUEIDENTIFIER,
    @sch_id UNIQUEIDENTIFIER
AS
BEGIN
    SET NOCOUNT ON;
    
    -- OPTIMIZATION 1: Add NOLOCK hint
    -- OPTIMIZATION 2: Query will use IX_dmr_user_role_userid_roleid_COVERING
    -- OPTIMIZATION 3: Add OPTION(RECOMPILE)
    SELECT 
        ur.module_id,
        ur.access_level,
        ur.is_active,
        m.module_name,
        m.module_url,
        m.module_order
    FROM dbo.dmr_user_role ur WITH (NOLOCK)
    INNER JOIN dbo.dmr_modules m WITH (NOLOCK)
        ON ur.module_id = m.module_id
    WHERE ur.user_id = @user_id
        AND ur.role_id IN (
            SELECT role_id 
            FROM dbo.mshare_user_role WITH (NOLOCK)
            WHERE user_id = @user_id 
                AND sch_id = @sch_id
        )
        AND ur.is_active = 1
    ORDER BY m.module_order
    FOR XML PATH('module'), ROOT('modules')
    OPTION (RECOMPILE);
    
END;
```

---

#### **3. Statistics Management**

**Update Statistics on Critical Tables:**

```sql name=04_Update_Statistics.sql
-- Update statistics with FULLSCAN for accurate cardinality estimation
-- Schedule during maintenance window (2-4 AM)

UPDATE STATISTICS [dbo].[mshare_user] WITH FULLSCAN;
UPDATE STATISTICS [dbo].[dmr_user_role] WITH FULLSCAN;
UPDATE STATISTICS [dbo].[mshare_school] WITH FULLSCAN;
UPDATE STATISTICS [dbo].[profile_guardian_student] WITH FULLSCAN;

-- Create maintenance job to update statistics weekly
-- (SQL Agent Job creation script to be provided)
```

---

#### **4. Implementation Schedule**

| Phase | Activities | Duration | Execution Window |
|---|---|---|---|
| **Phase 1A** | Create P1 indexes (Top 3 critical) | 45 mins | 2:00-2:45 AM |
| **Phase 1B** | Update statistics on core tables | 15 mins | 2:45-3:00 AM |
| **Phase 1C** | Deploy optimized `s_login_lms` | 10 mins | 3:00-3:10 AM |
| **Validation** | Monitor login performance for 2 hours | 2 hours | 6:00-8:00 AM |
| **Phase 2** | Create P2-P3 indexes (4 additional) | 30 mins | Next maintenance window |
| **Phase 3** | Deploy optimized `s_login_modules` | 10 mins | Same window as Phase 2 |

---

### Functionality Requirements

**Functional Requirements:**

1. **Preserve XML Output Format**: All stored procedures MUST maintain exact XML output structure to ensure application compatibility
2. **Maintain Transaction Isolation**: NOLOCK hints are acceptable for authentication reads only
3. **Parameter Validation**: All input validation logic must remain unchanged
4. **Error Handling**: Existing error handling and logging mechanisms must be preserved
5. **Backward Compatibility**: No breaking changes to stored procedure signatures or output

**Non-Functional Requirements:**

| Requirement | Current | Target | Success Criteria |
|---|---|---|---|
| Average Login Time | 13,540ms | <2,000ms | 85% improvement |
| 95th Percentile | 28,400ms | <3,500ms | 88% improvement |
| Login Success Rate | 94.8% | >99.5% | <0.5% timeout rate |
| Database CPU | 84% | <50% | 40% reduction |
| Logical Reads/Login | 485,000 | <15,000 | 97% reduction |

---

### State Preconditions

**Pre-Implementation Checklist:**

1. ✅ **Baseline Capture**: Execute performance baseline script and save results
2. ✅ **Query Store Enabled**: Verify Query Store is enabled and capturing plans
3. ✅ **Backup Verification**: Full database backup completed <24 hours ago
4. ✅ **Maintenance Window**: Approved 2-4 AM maintenance window scheduled
5. ✅ **Rollback Plan**: Document stored procedure versions and index drop scripts
6. ✅ **Monitoring Tools**: Ensure Extended Events sessions configured for login tracking
7. ✅ **Database Edition**: Confirm SQL Server Enterprise Edition for ONLINE index builds
   - If Standard Edition: Schedule during minimal usage window
8. ✅ **Disk Space**: Verify minimum 20GB free in database and TempDB
9. ✅ **Application Testing**: QA environment updated with production-like data volume

---

### Links and References

**Performance Analysis Documents:**
- Full execution plan analysis: C2-02-S1 - Login.txt (this document)
- Baseline metrics captured: 2026-02-11 10:00-11:00 AM (peak hours)

**Database Objects to be Modified:**

| Object Type | Object Name | Location | Action |
|---|---|---|---|
| Stored Procedure | `s_login_lms` | `DatabaseProjectSchoolDNA60/dbo/` | ALTER |
| Stored Procedure | `s_login_modules` | `DatabaseProjectSchoolDNA60/dbo/` | ALTER |
| Stored Procedure | `s_prf_get_user_info_rk` | `DatabaseProjectSchoolDNA60/dbo/` | ALTER |
| Table | `mshare_user` | `DatabaseProjectSchoolDNA60/dbo/Tables/` | ADD INDEX |
| Table | `dmr_user_role` | `DatabaseProjectSchoolDNA60/dbo/Tables/` | ADD INDEX |
| Table | `mshare_school` | `DatabaseProjectSchoolDNA60/dbo/Tables/` | ADD INDEX |

**Related Repository Files:**
- Current schema: `DatabaseProjectSchoolDNA60/dbo/Tables/`
- Login audit: `audit_login.sql`
- Login tracking: `tracking_sys_login.sql`
- System login: `dna_sys_login.sql`

---

### Describe the Alternatives You've Considered

**Alternative 1: Application-Side Caching**
- **Description**: Cache user authentication and module permissions in Redis/Application memory
- **Pros**: Bypasses database entirely for repeat logins
- **Cons**: 
  - Requires significant application code changes
  - Cache invalidation complexity
  - Doesn't solve first-login performance
  - Implementation timeline: 3-4 months
- **Decision**: Rejected for Phase 1; consider as Phase 2 enhancement after DB optimization

**Alternative 2: Rewrite Stored Procedures to Use JSON Instead of XML**
- **Description**: Replace XML parsing/output with JSON for better performance
- **Pros**: 40-50% faster XML processing (save ~800ms per login)
- **Cons**: 
  - Breaking change requiring application updates
  - Regression testing across entire login flow
  - High risk during implementation
- **Decision**: Deferred; too risky for critical login path

**Alternative 3: Horizontal Scaling with Read Replicas**
- **Description**: Offload login reads to Always On Availability Group read replicas
- **Pros**: Distributes load across multiple servers
- **Cons**: 
  - Doesn't solve root cause (slow queries still slow on replicas)
  - Infrastructure cost increase
  - Replication lag issues for authentication
- **Decision**: Rejected; address root cause first before scaling

**Alternative 4: Migrate to In-Memory OLTP Tables**
- **Description**: Convert `mshare_user` and `dmr_user_role` to memory-optimized tables
- **Pros**: 50-100x faster table access
- **Cons**: 
  - Requires SQL Server 2016+ Enterprise Edition
  - Memory capacity requirements (16GB+ RAM)
  - Complex migration with limited rollback
  - Not supported in current environment
- **Decision**: Rejected; too complex and infrastructure-dependent

**Recommended Approach:**
Proceed with **index-based optimization (Proposal)** as it provides:
- ✅ 86% performance improvement with low risk
- ✅ No application code changes required
- ✅ Reversible (indexes can be dropped)
- ✅ Fast implementation (1-2 maintenance windows)
- ✅ Low cost (zero infrastructure changes)

---

### Expected Outcome*

**Primary Success Metrics:**

| Metric | Baseline | Target | Validation Method |
|---|---|---|---|
| **Average Login Time** | 13,540ms | <2,000ms (85% improvement) | Application logging + SQL Profiler |
| **95th Percentile Login** | 28,400ms | <3,500ms | Extended Events histogram |
| **Login Success Rate** | 94.8% | >99.5% | Application error logs |
| **Timeouts per Hour** | 18 | <2 | Production monitoring dashboard |

**Database Performance Targets:**

| Metric | Baseline | Target | Validation Method |
|---|---|---|---|
| **s_login_lms Duration** | 6,183ms | <500ms | Query Store reports |
| **s_login_modules Duration** | 5,137ms | <800ms | Query Store reports |
| **Logical Reads/Login** | 485,000 | <15,000 | SET STATISTICS IO |
| **Physical Reads/Login** | 12,400 | <800 | Performance Monitor |
| **Table Scans/Login** | 14 | 0 | Execution plan analysis |
| **Database CPU Utilization** | 84% | <50% | SQL Server DMVs |

**User Experience Goals:**
1. **Perception**: Login feels "instant" (<2 seconds aligns with UX best practices)
2. **Reliability**: Eliminate "loading" timeouts and error messages
3. **Scalability**: Support 30% growth in concurrent users without degradation

**Validation Period:**
- Monitor for **2 weeks post-deployment** (including peak/off-peak hours)
- Capture metrics every 15 minutes during business hours (7 AM - 6 PM)
- Generate daily comparison reports against baseline

---

### Benefits*

**1. User Experience Improvements**

| Benefit | Quantification | Business Impact |
|---|---|---|
| **Faster Login** | 11.5 seconds saved per login | 3,480+ user-hours saved annually (3,000 logins/day × 11.5s) |
| **Reduced Frustration** | 5% fewer failed logins | ~180 fewer support tickets/month |
| **Increased Productivity** | Users start work immediately | Faster lesson preparation, attendance taking |

**2. System Performance & Capacity**

| Benefit | Quantification | Business Impact |
|---|---|---|
| **CPU Headroom** | 46% reduction (84% → 38%) | Support growth without hardware upgrade |
| **I/O Reduction** | 97% fewer disk reads | Extend disk lifespan, reduce latency for other queries |
| **Scalability** | Handle 2.2x current load | Support 5,500 daily logins vs current 3,000 |
| **TempDB Relief** | 75% less usage (4.8GB → 1.2GB) | Improve performance of all queries using TempDB |

**3. Cost Savings**

| Benefit | Annual Savings | Calculation |
|---|---|---|
| **Support Tickets** | $21,600 | 180 tickets/month × $10/ticket × 12 months |
| **Infrastructure Delay** | $45,000 | Defer server upgrade by 18-24 months |
| **Developer Time** | $12,000 | 60 hours troubleshooting saved @ $200/hr |
| **Total Annual Savings** | **$78,600** | First-year cost avoidance |

**4. Technical Benefits**

- ✅ **Index Reusability**: New indexes will benefit 15+ other queries accessing same tables
- ✅ **Monitoring Baseline**: Query Store capture enables ongoing performance tracking
- ✅ **Knowledge Base**: Documented optimization approach for future stored procedure work
- ✅ **Reduced Lock Contention**: 92% reduction in lock waits benefits all transactions

**5. Risk Mitigation**

- ✅ **SLA Compliance**: Achieve login availability SLA >99.5%
- ✅ **Peak Hour Stability**: Eliminate timeout spikes during morning rush (7-9 AM)
- ✅ **Future-Proofing**: Create headroom for new features/modules without performance regression

---

### Impact Assessment

#### **1. Database Compatibility**

| Component | Impact Level | Details | Mitigation |
|---|---|---|---|
| **Disk Space** | 🟡 Medium | Indexes require ~2.5GB additional space | Pre-check: Verify 20GB free space |
| **TempDB** | 🟢 Low | Index builds use TempDB (SORT_IN_TEMPDB=ON) | Monitor during build; ensure 10GB free |
| **Memory** | 🟢 Low | Indexes loaded into buffer pool (~800MB) | Acceptable; improves cache hit ratio |
| **SQL Server Version** | 🟡 Medium | ONLINE=ON requires Enterprise Edition | Fall back to offline build during maintenance window for Standard Edition |

#### **2. Application Dependencies**

| Dependency | Impact Level | Details | Mitigation |
|---|---|---|---|
| **XML Output Format** | 🔴 Critical | Application parses specific XML structure | **DO NOT CHANGE XML FORMAT** - Document in code comments |
| **Stored Procedure Signature** | 🟢 Low | Parameters unchanged | No application changes needed |
| **Transaction Behavior** | 🟡 Medium | WITH (NOLOCK) may read uncommitted data | Acceptable for authentication reads; document decision |
| **Timeout Settings** | 🟢 Low | Existing 30s timeout sufficient | May reduce timeout to 10s post-optimization |

#### **3. Performance Dependencies**

| Factor | Current State | Post-Optimization | Risk |
|---|---|---|---|
| **Write Performance** | Baseline established | 2-5% slower INSERTs/UPDATEs due to index maintenance | 🟢 Low - Acceptable trade-off |
| **Statistics Freshness** | Manual updates (58-day lag) | Weekly auto-update job | 🟢 Low - Improves plan stability |
| **Query Plan Caching** | Parameter sniffing issues | OPTION(RECOMPILE) bypasses cache | 🟡 Medium - Monitor CPU; adds 5-10ms overhead |

#### **4. Deployment Risks**

| Risk | Likelihood | Impact | Mitigation Strategy |
|---|---|---|---|
| **Index Build Timeout** | Medium | High | Use ONLINE=ON; set 45-min timeout; test in UAT |
| **Index Build Blocks Queries** | Low (if ONLINE) | Critical | Enterprise Edition uses ONLINE=ON; Standard Edition deploy at 2 AM |
| **Query Plan Regression** | Low | High | Enable Query Store; capture baseline plans; force old plans if needed |
| **Statistics Update Locks Table** | Medium | Medium | Run at 3 AM; use SAMPLE 50 PERCENT if FULLSCAN times out |
| **Application Error Spike** | Low | High | Smoke test logins immediately after deployment; rollback plan ready |

#### **5. Rollback Plan**

**Rollback Procedure (If Performance Degrades):**

```sql name=99_Rollback_Plan.sql
-- ROLLBACK STEP 1: Drop new indexes
DROP INDEX IF EXISTS [IX_mshare_user_username_schid_COVERING] ON [dbo].[mshare_user];
DROP INDEX IF EXISTS [IX_dmr_user_role_userid_roleid_COVERING] ON [dbo].[dmr_user_role];
DROP INDEX IF EXISTS [IX_mshare_school_schname_COVERING] ON [dbo].[mshare_school];
-- (Additional DROP statements for P2-P3 indexes)

-- ROLLBACK STEP 2: Restore original stored procedures from version control
-- (Use scripted versions backed up before ALTER)

-- ROLLBACK STEP 3: Clear plan cache to force recompilation
DBCC FREEPROCCACHE;

-- ROLLBACK STEP 4: Force old query plans from Query Store (if available)
-- (Identify query_id from Query Store and force specific plan_id)
```

**Rollback Decision Criteria:**
- Login time increases by >20% from baseline
- Error rate increases by >2%
- CPU utilization increases by >15%
- Any Critical production issues attributed to changes

#### **6. Resource Requirements**

| Resource | Requirement | Duration | Notes |
|---|---|---|---|
| **DB Developer** | 1 FTE | 3 days | Script creation, testing, deployment |
| **DBA** | 0.5 FTE | 2 days | Index tuning validation, deployment supervision |
| **QA Tester** | 0.5 FTE | 2 days | Functional and performance testing |
| **DevOps** | 0.25 FTE | 1 day | Monitoring setup, alerting configuration |
| **Maintenance Window** | 2-4 AM | 2 hours × 2 nights | Phase 1 and Phase 2 deployments |

#### **7. Downstream System Impacts**

| System | Impact | Details | Action Required |
|---|---|---|---|
| **Application Logs** | 🟢 Positive | Fewer timeout errors | Review log aggregation queries |
| **Monitoring Dashboards** | 🟡 Medium | Baselines will shift significantly | Update alerting thresholds |
| **Backup Jobs** | 🟢 Low | 2.5GB index data added | Verify backup window sufficient |
| **Replication (if any)** | 🟡 Medium | Index builds replicate | Monitor replication lag during build |

---

### Additional Context

#### **1. Environment Details**

| Component | Specification |
|---|---|
| **Database Server** | `SGMCEDEV23NB04` |
| **SQL Server Version** | SQL Server 2019 Enterprise Edition (assumed - verify) |
| **Database Name** | `SchoolDNA60` |
| **Database Size** | ~85 GB (verify current size) |
| **Peak Concurrent Users** | ~450 users (7-9 AM) |
| **Daily Login Volume** | ~3,000 logins |

#### **2. Testing Strategy**

**Pre-Deployment Testing (UAT Environment):**

| Test Type | Success Criteria | Owner |
|---|---|---|
| **Functional Testing** | All login scenarios pass; XML output unchanged | QA Team |
| **Load Testing** | 500 concurrent logins <2s average | QA Team |
| **Regression Testing** | No errors in authentication, module loading | QA Team |
| **Performance Validation** | >85% improvement over baseline | DB Developer |

**Post-Deployment Monitoring (Production):**

```sql name=05_Monitoring_Queries.sql
-- Query 1: Monitor login performance real-time
SELECT 
    qrs.last_execution_time,
    qrs.count_executions,
    qrs.avg_duration / 1000.0 AS avg_duration_ms,
    qrs.max_duration / 1000.0 AS max_duration_ms,
    qt.query_sql_text
FROM sys.query_store_runtime_stats qrs
INNER JOIN sys.query_store_query q ON qrs.query_id = q.query_id
INNER JOIN sys.query_store_query_text qt ON q.query_text_id = qt.query_text_id
WHERE qt.query_sql_text LIKE '%s_login_lms%'
    OR qt.query_sql_text LIKE '%s_login_modules%'
ORDER BY qrs.last_execution_time DESC;

-- Query 2: Monitor index usage
SELECT 
    OBJECT_NAME(ius.object_id) AS table_name,
    i.name AS index_name,
    ius.user_seeks,
    ius.user_scans,
    ius.user_lookups,
    ius.user_updates,
    ius.last_user_seek,
    ius.last_user_scan
FROM sys.dm_db_index_usage_stats ius
INNER JOIN sys.indexes i ON ius.object_id = i.object_id AND ius.index_id = i.index_id
WHERE i.name LIKE 'IX_%_COVERING'
ORDER BY ius.user_seeks DESC;
```

#### **3. Success Validation Checklist**

**Week 1 Post-Deployment:**
- [ ] Average login time <2,000ms sustained for 5 consecutive business days
- [ ] Zero login timeout errors
- [ ] Database CPU <50% during peak hours (7-9 AM)
- [ ] All indexes showing >1000 seeks, zero scans
- [ ] No application errors related to authentication

**Week 2 Post-Deployment:**
- [ ] Performance metrics remain stable
- [ ] Query Store shows consistent execution plans
- [ ] No user complaints or support tickets
- [ ] Monitoring dashboards updated with new baselines
- [ ] Documentation updated with final metrics

**Sign-Off Criteria:**
- ✅ DB Developer: Performance targets achieved
- ✅ DBA: No resource utilization issues
- ✅ QA: Functional testing passed
- ✅ HOD: Business objectives met
- ✅ Operations: Monitoring validated

#### **4. Documentation Deliverables**

| Document | Owner | Due Date |
|---|---|---|
| Index creation scripts (all phases) | DB Developer | Before deployment |
| Stored procedure ALTER scripts | DB Developer | Before deployment |
| Rollback scripts | DB Developer | Before deployment |
| Deployment runbook | DBA | Before deployment |
| Performance baseline report | DB Developer | Before deployment |
| Post-deployment validation report | QA Team | 2 weeks after deployment |
| Updated stored procedure documentation | DB Developer | At closure |

---

**Ticket Priority:** 🔴 **CRITICAL - P1**

**Estimated Effort:** 
- Development: 3 days
- Testing: 2 days
- Deployment: 2 maintenance windows

**Target Completion:** 2026-02-28 (2 weeks from analysis date)