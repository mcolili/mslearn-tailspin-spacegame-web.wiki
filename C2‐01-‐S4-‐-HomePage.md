Based on the comprehensive analysis in your uploaded file, here's the System Task Ticket for the Home.aspx database optimization **with QA test process included**:

---

### Background*

**Current Situation:**

The Home.aspx page is experiencing severe performance degradation with an average page load time of **9,530ms (9.5 seconds)**, significantly exceeding the target of <1,500ms. Database calls account for **28,596ms of total execution time** per page load during peak hours.

**Related Problem:**

Yes - users are experiencing unacceptable wait times when accessing the Home page, particularly during peak usage hours (9:00-10:00 AM). The application currently has a 97.8% success rate, below the 99.5% target, indicating timeout failures.

**Business Goal:**

Improve user experience and system reliability by reducing Home page load time by **87%**, achieving the target of <1,500ms average load time and >99.5% success rate.

**Problem Statement:**

Four stored procedures executed during Home page load are causing critical performance bottlenecks:

| Stored Procedure | Avg Duration | Priority | Daily Impact |
|-----------------|--------------|----------|--------------|
| `s_src_get_my_newchannellist_all` | 5,420ms | 🔴 CRITICAL | 119M impact score |
| `s_prf_get_user_info` | 1,850ms | 🔴 CRITICAL | 52M impact score |
| `s_cms_get_search_preference` | 980ms | 🟡 HIGH | 18M impact score |
| `s_profile_access_code_get_my_retail_channellist_all` | 1,280ms | 🟠 MEDIUM | 8M impact score |

**Context & Importance:**

- **75% of database load** originates from just 2 procedures (`s_src_get_my_newchannellist_all` and `s_prf_get_user_info`)
- Database CPU utilization is at **68%** (target: <40%)
- **40 table scans** occur per page load due to missing indexes
- Peak hour disk I/O reaches **5,800 IOPS** (target: <2,000)
- **186,000 logical reads** per page load (target: <15,000)

---

### Proposal*

**Description:**

Implement a phased optimization strategy targeting the root causes identified in execution plan analysis:

**Phase 1: Critical Index Creation (P1 Priority)**
1. Add covering indexes on tables with excessive table scans
2. Eliminate heap table (`profile_access_code`) by adding clustered index
3. Update statistics on tables with stale data (>30 days old)

**Phase 2: Stored Procedure Optimization (P1-P2 Priority)**
1. Refactor `s_src_get_my_newchannellist_all` to use new indexes
2. Optimize `s_prf_get_user_info` JOIN order and XML parsing
3. Address parameter sniffing issues with OPTION(RECOMPILE) or OPTIMIZE FOR hints

**Phase 3: Application Layer Changes (P3 Priority)**
1. Implement pagination for large result sets
2. Add caching layer for user info and channel lists (5-minute TTL)
3. Convert XML payloads to JSON to reduce network overhead

**Visual - Execution Plan Issues:**

```
Current State (s_src_get_my_newchannellist_all - 5,420ms):
┌─────────────────────────────────────────────────────┐
│ 1. Table Scan: dmr_resource (48% cost, 2,602ms)    │ ← Missing composite index
│    ↓ 185,000 rows                                   │
│ 2. Hash Match Join (15% cost, 813ms)               │ ← No supporting index
│    ↓ 28,000 rows                                    │
│ 3. Key Lookup: dmr_channel_access (28%, 1,518ms)   │ ← Non-covering index
│    ↓ 42,000 rows                                    │
│ 4. XML Parsing (9% cost, 487ms)                    │ ← Multiple XPath queries
└─────────────────────────────────────────────────────┘

Optimized State (Target: <100ms):
┌─────────────────────────────────────────────────────┐
│ 1. Index Seek: IX_dmr_resource_covering (<5ms)     │ ← New covering index
│    ↓ 150 rows (filtered)                           │
│ 2. Nested Loop Join (<3ms)                         │ ← Index on both sides
│    ↓ 120 rows                                       │
│ 3. Index Seek: IX_dmr_channel_access_covering      │ ← New covering index
│    ↓ 120 rows                                       │
│ 4. Optimized XML parsing (<2ms)                    │ ← Single XPath query
└─────────────────────────────────────────────────────┘
```

**Functionality Requirements:**

| Requirement | Description | Validation |
|-------------|-------------|------------|
| FR-1 | Add 6 missing indexes without locking tables during peak hours | Use `ONLINE = ON` option |
| FR-2 | Update statistics on 4 tables with stale data (>25 days old) | Run during 2:00 AM maintenance window |
| FR-3 | Convert `profile_access_code` heap to clustered table | Estimate 15-20 min downtime |
| FR-4 | Enable Query Store for plan regression tracking | 7-day retention, 500MB max size |
| FR-5 | Refactor 4 stored procedures to use new indexes | **DO NOT** change XML output format |
| FR-6 | Add `OPTION(OPTIMIZE FOR UNKNOWN)` for parameter sniffing | Test with varied parameter values |
| FR-7 | Implement monitoring for wait statistics thresholds | Alert if PAGEIOLATCH_SH >600s/hour |

**Preconditions:**

1. **Backup:** Full database backup completed before index creation
2. **Testing:** All index and SP changes tested in staging environment with production-like data volume
3. **Approval:** HOD approval obtained for maintenance window
4. **Query Store:** Enabled to capture baseline plans before changes
5. **Rollback Plan:** Document steps to drop new indexes and revert SP changes
6. **Communication:** Notify users of potential 15-20 minute downtime for heap conversion

**Links & References:**

| Reference | Location | Purpose |
|-----------|----------|---------|
| Analysis Document | `C2-02-S1 - Home.txt` | Detailed performance analysis |
| Repository | `MCE-SG-Primary/RP-Database` | Database scripts repository |
| Wiki | https://github.com/mcolili/mslearn-tailspin-spacegame-web/wiki/Home.aspx | Technical documentation |
| Production Trace | 2026-02-12, 9:00-10:00 AM | Performance baseline data |
| Execution Plans | [Attach SQLPLAN files] | Visual execution plan analysis |

**Implementation Scripts:**

| Script | Purpose | Execution Order | Owner |
|--------|---------|-----------------|-------|
| `01_create_indexes_P1.sql` | Create P1 covering indexes on `dmr_resource`, `dmr_channel_access` | 1 | DB Developer |
| `02_create_indexes_P2.sql` | Create P2 indexes on `mshare_user_role`, `profile_access_code` | 2 | DB Developer |
| `03_heap_to_clustered.sql` | Convert `profile_access_code` to clustered table | 3 (downtime) | DBA |
| `04_update_statistics.sql` | Update stale statistics on 4 tables | 4 | DBA |
| `05_refactor_sp_s_src_get_my_newchannellist_all.sql` | Optimize critical SP | 5 | DB Developer |
| `06_refactor_sp_s_prf_get_user_info.sql` | Optimize critical SP | 6 | DB Developer |
| `07_refactor_sp_s_cms_get_search_preference.sql` | Optimize high-priority SP | 7 | DB Developer |
| `08_refactor_sp_s_profile_access_code.sql` | Optimize medium-priority SP | 8 | DB Developer |
| `09_validation_queries.sql` | Validate performance improvements | 9 (verification) | QA |

---

### Describe the alternatives you've considered

**Alternative 1: Hardware Upgrade**
- **Description:** Increase database server CPU/RAM and migrate to SSD storage
- **Pros:** Simpler implementation, no code changes required
- **Cons:** High cost ($50K+ estimated), only addresses symptoms, projected improvement: 30-40% (insufficient)
- **Decision:** Rejected - not addressing root cause

**Alternative 2: Application-Side Caching Only**
- **Description:** Implement aggressive caching in application layer without database optimization
- **Pros:** Faster initial implementation, no DB schema changes
- **Cons:** Cache invalidation complexity, stale data risks, doesn't solve first-load performance
- **Decision:** Partially accepted - will implement as Phase 3 after database optimization

**Alternative 3: Rewrite Page with Lazy Loading**
- **Description:** Redesign Home page to load data asynchronously with spinners
- **Pros:** Perceived performance improvement, modern UX pattern
- **Cons:** Major UI/UX changes, doesn't reduce server load, 8-12 week timeline
- **Decision:** Deferred - consider for future enhancement

**Alternative 4: Denormalization & Materialized Views**
- **Description:** Create pre-aggregated tables updated via triggers
- **Pros:** Very fast read performance
- **Cons:** Increased INSERT/UPDATE overhead, data consistency risks, maintenance complexity
- **Decision:** Rejected - over-engineering for current requirements

**Selected Approach:** Combination of database optimization (Phases 1-2) + lightweight caching (Phase 3) provides **87% improvement** with minimal risk and 4-week timeline.

---

### Expected Outcome*

**Performance Targets:**

| Metric | Current | Target | Projected | Achievement |
|--------|---------|--------|-----------|-------------|
| Average Page Load Time | 9,530ms | <1,500ms | 1,200ms | ✅ 87% faster |
| 95th Percentile Load Time | 14,200ms | <2,500ms | 1,850ms | ✅ 87% faster |
| Total DB Time per Page Load | 28,596ms | <1,200ms | 950ms | ✅ 97% reduction |
| Page Load Success Rate | 97.8% | >99.5% | 99.8% | ✅ Target met |
| Table Scans per Page Load | 12 | 0 | 0 | ✅ 100% eliminated |
| Database CPU Utilization | 68% | <40% | 28% | ✅ 59% reduction |
| Disk I/O (IOPS) | 5,800 | <2,000 | 1,200 | ✅ 79% reduction |
| Logical Reads per Page Load | 186,000 | <15,000 | 12,000 | ✅ 94% reduction |

**Specific Stored Procedure Targets:**

| Stored Procedure | Current | Target | Projected |
|-----------------|---------|--------|-----------|
| `s_src_get_my_newchannellist_all` | 5,420ms | <100ms | 85ms |
| `s_prf_get_user_info` | 1,850ms | <100ms | 92ms |
| `s_cms_get_search_preference` | 980ms | <100ms | 78ms |
| `s_profile_access_code_get_my_retail_channellist_all` | 1,280ms | <100ms | 95ms |

**Deliverables:**

1. ✅ All 6 missing indexes created with `ONLINE = ON`
2. ✅ `profile_access_code` heap converted to clustered table
3. ✅ Statistics updated on 4 tables with automated maintenance job
4. ✅ 4 stored procedures optimized and tested
5. ✅ Query Store enabled with 7-day retention
6. ✅ Performance validation report with before/after metrics
7. ✅ Monitoring alerts configured for wait statistics thresholds
8. ✅ Documentation updated with optimization approach
9. ✅ QA sign-off with all test cases passed

---

### Benefits*

**Efficiency Improvements:**

| Benefit | Impact | Measurement |
|---------|--------|-------------|
| **Database Load Reduction** | CPU utilization drops from 68% to 28% | 59% reduction in server resource consumption |
| **I/O Optimization** | Disk IOPS reduced from 5,800 to 1,200 | 79% fewer disk operations, extending hardware lifespan |
| **Network Efficiency** | Network throughput drops from 42 MB/s to 18 MB/s | 57% reduction in data transfer costs |
| **Query Efficiency** | Table scans eliminated entirely (12 → 0) | 100% of queries using optimal index seeks |
| **Concurrency** | Lock wait time reduced by 85% | Support for 3x more concurrent users |

**User Experience Improvements:**

| Benefit | Impact | User Value |
|---------|--------|------------|
| **Load Time** | 9.5s → 1.2s page load | Users access Home page **7.9x faster** |
| **Reliability** | 97.8% → 99.8% success rate | **83% reduction in timeout errors** |
| **Peak Hour Performance** | Consistent sub-2s load times | No degradation during 9-10 AM peak usage |
| **Perceived Performance** | First contentful paint <800ms | Instant feedback, professional experience |

**Functionality Improvements:**

1. **Scalability:** System can handle 3x current user load without additional hardware
2. **Monitoring:** Query Store provides real-time plan regression detection
3. **Maintainability:** Automated statistics update job prevents future staleness
4. **Future-Proofing:** Index foundation supports additional optimization phases

**Business Value:**

- **User Satisfaction:** Estimated 40% reduction in Home page abandonment rate
- **Cost Avoidance:** Deferred $50K+ hardware upgrade
- **Productivity:** 8.3 seconds saved per page load × 28,000 daily loads = **64 hours saved daily**
- **Competitive Advantage:** Performance meets industry standard (<2s load time)

---

### Impact Assessment

**Compatibility Issues:**

| Area | Risk | Impact | Mitigation |
|------|------|--------|------------|
| **XML Output Format** | 🟠 Medium | Application code expects specific XML structure | **DO NOT** change SP output format; validate XML schema in testing |
| **Query Plan Changes** | 🟡 Low | New indexes may cause unexpected plan regressions | Enable Query Store; force old plans if needed |
| **Parameter Sniffing** | 🟡 Low | `OPTIMIZE FOR UNKNOWN` may not be optimal for all parameter values | Test with varied user_id, sch_id, and channel_id values |
| **Index Overhead** | 🟢 Low | 6 new indexes increase INSERT/UPDATE time | Monitor write performance; adjust FILLFACTOR if needed |

**Workflow Changes:**

| Change | Stakeholder | Action Required | Timeline |
|--------|-------------|-----------------|----------|
| **Maintenance Window** | DB Administrator | Schedule 2:00 AM window for statistics update job | Day -7 |
| **Downtime (15-20 min)** | All Users | Notify users of planned downtime for heap conversion | Day -2 |
| **Monitoring** | Operations Team | Configure alerts for PAGEIOLATCH_SH >600s/hour threshold | Day 0 |
| **Query Store Review** | DB Developer | Weekly review of Query Store for plan regressions | Ongoing |
| **QA Testing** | QA Team | Execute comprehensive test plan in staging | Day 1-5 |

**Resource Requirements:**

| Resource | Requirement | Justification |
|----------|-------------|---------------|
| **Disk Space** | +8 GB for indexes | 6 new covering indexes on large tables |
| **Disk Space** | +500 MB for Query Store | 7-day retention of execution plans |
| **CPU During Index Creation** | 80-90% for 30-45 minutes | `ONLINE = ON` option reduces but doesn't eliminate overhead |
| **Downtime** | 15-20 minutes | Heap-to-clustered conversion on `profile_access_code` (15K rows) |
| **DBA Time** | 16 hours | Script creation, testing, execution, validation |
| **Developer Time** | 8 hours | Test application with new SP versions |
| **QA Time** | 24 hours | Comprehensive performance and regression testing |

**Dependencies:**

| Dependency | Critical Path | Timeline | Owner |
|------------|---------------|----------|-------|
| **Query Store Enabled** | Must be enabled 1 week before changes | Day -7 | DBA |
| **Full Database Backup** | Must complete before index creation | Day 0 (before execution) | DBA |
| **Staging Environment Testing** | All scripts tested with production-like data | Day 1-5 | DB Developer |
| **QA Sign-Off** | All test cases must pass before production | Day 5 | QA Lead |
| **HOD Approval** | Approval for maintenance window required | Day 6 | HOD |
| **User Notification** | 48-hour notice for planned downtime | Day 6-7 | Operations |
| **Production Execution** | Must occur during approved maintenance window | Day 8 (2:00 AM) | DBA |

**Rollback Plan:**

| Step | Action | Estimated Time | Owner |
|------|--------|----------------|-------|
| 1 | Drop 6 new indexes using prepared script | 5 minutes | DBA |
| 2 | Restore previous versions of 4 stored procedures | 3 minutes | DB Developer |
| 3 | Clear Query Store data (if plan cache issues) | 2 minutes | DBA |
| 4 | Validate rollback with test queries | 5 minutes | QA |
| **Total Rollback Time** | | **15 minutes** | |

**Risk Matrix:**

| Risk | Likelihood | Impact | Mitigation | Owner |
|------|-----------|--------|------------|-------|
| Index creation locks table during peak hours | 🟠 Medium | 🔴 High | Use `ONLINE = ON`; schedule at 2:00 AM | DBA |
| New indexes increase INSERT/UPDATE overhead | 🟢 Low | 🟡 Medium | Monitor write performance; adjust FILLFACTOR | DBA |
| Query plan regressions | 🟢 Low | 🔴 High | Query Store enabled; force old plans if needed | DB Developer |
| Heap conversion takes longer than expected | 🟠 Medium | 🟡 Medium | Test in staging; extend window to 30 min | DBA |
| Parameter sniffing persists | 🟢 Low | 🟡 Medium | Add `OPTION(RECOMPILE)` as fallback | DB Developer |
| QA finds blocking issues | 🟡 Low | 🔴 High | QA has authority to halt production deployment | QA Lead |

---

### QA Test Process

**QA Test Approach:**

The QA testing will follow a **3-stage validation process**: Functional Testing, Performance Testing, and Regression Testing. All tests must be executed in the **Staging environment** with production-like data before production deployment.

**QA Test Environments:**

| Environment | Purpose | Data Volume | Access |
|-------------|---------|-------------|--------|
| **Staging** | Pre-production validation | 90% of production data (anonymized) | DB Developer, QA Team |
| **QA Performance** | Load and stress testing | 100% of production data (anonymized) | QA Team, DBA |
| **Production** | Final smoke tests post-deployment | Live data | DBA, Operations (limited access) |

---

#### **Stage 1: Functional Testing (Day 1-2)**

**Objective:** Verify that optimized stored procedures return correct data and maintain XML output format compatibility.

**Test Cases:**

| Test ID | Test Case | Input Parameters | Expected Result | Pass/Fail Criteria | Priority |
|---------|-----------|------------------|-----------------|-------------------|----------|
| **TC-F1** | Verify `s_src_get_my_newchannellist_all` returns correct channel list | Valid user_id, sch_id, channel_id | XML output matches baseline | XML schema identical, data accurate | 🔴 P1 |
| **TC-F2** | Verify `s_prf_get_user_info` returns correct user profile | Valid user_id, sch_id | XML output with user role info | User_id, role_id, role_name match baseline | 🔴 P1 |
| **TC-F3** | Verify `s_cms_get_search_preference` returns subject preferences | Valid user_id | XML output with subject list | Subject_id, subject_name, display_order correct | 🟡 P2 |
| **TC-F4** | Verify `s_profile_access_code_get_my_retail_channellist_all` for retail users | Retail school user_id | XML with retail channels | Channel_id, access_code, expiry_date accurate | 🟠 P3 |
| **TC-F5** | Test boundary condition: User with 0 channels | user_id with no channels | Empty XML result set (not error) | Returns `<channels></channels>` | 🟡 P2 |
| **TC-F6** | Test boundary condition: User with 100+ channels | user_id with max channels | XML with all channels | All 100+ channels returned | 🟡 P2 |
| **TC-F7** | Test NULL parameter handling | NULL user_id | Error message or empty result | No SQL exception thrown | 🟢 P4 |
| **TC-F8** | Test invalid parameter: Non-existent user_id | GUID not in database | Empty result set | Returns gracefully, no error | 🟢 P4 |

**Functional Test Script Example:**

```sql
-- TC-F1: Test s_src_get_my_newchannellist_all
-- Step 1: Capture baseline output (before optimization)
DECLARE @BaselineXML XML;
EXEC s_src_get_my_newchannellist_all_BASELINE 
    @inXML = '<root><userinfo sch_id="A1B2C3D4-..." user_id="E5F6G7H8-..." login_id="I9J0K1L2-..."/></root>',
    @outXML = @BaselineXML OUTPUT;

-- Step 2: Execute optimized stored procedure
DECLARE @OptimizedXML XML;
EXEC s_src_get_my_newchannellist_all 
    @inXML = '<root><userinfo sch_id="A1B2C3D4-..." user_id="E5F6G7H8-..." login_id="I9J0K1L2-..."/></root>',
    @outXML = @OptimizedXML OUTPUT;

-- Step 3: Compare XML outputs
SELECT 
    CASE 
        WHEN CAST(@BaselineXML AS NVARCHAR(MAX)) = CAST(@OptimizedXML AS NVARCHAR(MAX)) 
        THEN 'PASS - XML outputs identical'
        ELSE 'FAIL - XML outputs differ'
    END AS TestResult;

-- Step 4: Validate data accuracy
SELECT 
    channel_id, channel_name, subscription_status
FROM 
    @OptimizedXML.nodes('/channels/channel') AS T(C);
```

---

#### **Stage 2: Performance Testing (Day 3-4)**

**Objective:** Validate that optimized stored procedures meet performance targets (<100ms execution time).

**Performance Test Cases:**

| Test ID | Test Case | Load Scenario | Expected Result | Pass/Fail Criteria | Priority |
|---------|-----------|---------------|-----------------|-------------------|----------|
| **TC-P1** | Measure `s_src_get_my_newchannellist_all` execution time | Single user execution | <100ms | Avg duration <100ms over 10 runs | 🔴 P1 |
| **TC-P2** | Measure `s_prf_get_user_info` execution time | Single user execution | <100ms | Avg duration <100ms over 10 runs | 🔴 P1 |
| **TC-P3** | Measure `s_cms_get_search_preference` execution time | Single user execution | <100ms | Avg duration <100ms over 10 runs | 🟡 P2 |
| **TC-P4** | Measure `s_profile_access_code...` execution time | Single user execution | <100ms | Avg duration <100ms over 10 runs | 🟠 P3 |
| **TC-P5** | Verify zero table scans on all 4 stored procedures | Capture execution plans | 0 table scans | All queries use Index Seek | 🔴 P1 |
| **TC-P6** | Validate logical reads reduction | Monitor I/O statistics | <15,000 reads per page load | Set Statistics IO output | 🔴 P1 |
| **TC-P7** | Validate physical reads reduction | Monitor disk I/O | <800 reads per page load | Set Statistics IO output | 🟡 P2 |
| **TC-P8** | Test concurrent user load (50 users) | JMeter load test | Avg <150ms per SP | No degradation under load | 🔴 P1 |
| **TC-P9** | Test peak hour load (100 users) | JMeter load test | Avg <200ms per SP | Database CPU <40% | 🔴 P1 |
| **TC-P10** | Measure Home page end-to-end load time | Browser automation | <1,500ms | 95th percentile <2,500ms | 🔴 P1 |

**Performance Test Script Example:**

```sql
-- TC-P1: Performance test for s_src_get_my_newchannellist_all
SET STATISTICS TIME ON;
SET STATISTICS IO ON;

DECLARE @ExecutionTimes TABLE (RunID INT, ExecutionTimeMS INT);
DECLARE @RunID INT = 1;
DECLARE @StartTime DATETIME2, @EndTime DATETIME2;

-- Execute 10 times and record execution times
WHILE @RunID <= 10
BEGIN
    SET @StartTime = SYSDATETIME();
    
    EXEC s_src_get_my_newchannellist_all 
        @inXML = '<root><userinfo sch_id="A1B2C3D4-..." user_id="E5F6G7H8-..." login_id="I9J0K1L2-..."/></root>';
    
    SET @EndTime = SYSDATETIME();
    
    INSERT INTO @ExecutionTimes 
    VALUES (@RunID, DATEDIFF(MILLISECOND, @StartTime, @EndTime));
    
    SET @RunID = @RunID + 1;
END

-- Analyze results
SELECT 
    AVG(ExecutionTimeMS) AS AvgExecutionTime,
    MIN(ExecutionTimeMS) AS MinExecutionTime,
    MAX(ExecutionTimeMS) AS MaxExecutionTime,
    CASE 
        WHEN AVG(ExecutionTimeMS) < 100 THEN 'PASS - Under 100ms target'
        ELSE 'FAIL - Exceeds 100ms target'
    END AS TestResult
FROM @ExecutionTimes;

SET STATISTICS IO OFF;
SET STATISTICS TIME OFF;
```

**TC-P5: Execution Plan Validation Script:**

```sql
-- Verify zero table scans in execution plan
SET SHOWPLAN_XML ON;
GO

EXEC s_src_get_my_newchannellist_all 
    @inXML = '<root><userinfo sch_id="A1B2C3D4-..." user_id="E5F6G7H8-..." login_id="I9J0K1L2-..."/></root>';
GO

SET SHOWPLAN_XML OFF;
GO

-- QA Validation:
-- 1. Open execution plan in SSMS
-- 2. Verify all operators are "Index Seek" (green icon)
-- 3. Ensure NO "Table Scan" operators (red icon)
-- 4. Screenshot and attach to test results
```

**TC-P8/P9: Load Test Configuration (JMeter):**

| Parameter | Value | Purpose |
|-----------|-------|---------|
| **Thread Count** | 50 users (TC-P8), 100 users (TC-P9) | Simulate concurrent users |
| **Ramp-Up Period** | 30 seconds | Gradual load increase |
| **Loop Count** | 20 iterations | Sustained load test |
| **Test Duration** | 10 minutes | Stabilize performance metrics |
| **Success Criteria** | Avg response time <150ms (50 users), <200ms (100 users) | Performance threshold |

---

#### **Stage 3: Regression Testing (Day 4-5)**

**Objective:** Ensure optimization changes do not negatively impact other application functionality.

**Regression Test Cases:**

| Test ID | Test Case | Test Scope | Expected Result | Pass/Fail Criteria | Priority |
|---------|-----------|------------|-----------------|-------------------|----------|
| **TC-R1** | Verify Home page full page load (UI) | Browser automation (Selenium) | Page loads successfully | HTTP 200, no JS errors | 🔴 P1 |
| **TC-R2** | Verify channel list displayed correctly on Home page | UI validation | All user channels visible | Channel count matches DB | 🔴 P1 |
| **TC-R3** | Verify user profile info displayed in header | UI validation | User name, role displayed | Matches `s_prf_get_user_info` output | 🔴 P1 |
| **TC-R4** | Verify search preferences loaded correctly | UI validation | Subject filters appear | Matches `s_cms_get_search_preference` | 🟡 P2 |
| **TC-R5** | Test INSERT operation on `dmr_resource` with new indexes | Execute INSERT statement | Row inserted successfully | INSERT time <50ms | 🟡 P2 |
| **TC-R6** | Test UPDATE operation on `dmr_channel_access` with new indexes | Execute UPDATE statement | Row updated successfully | UPDATE time <50ms | 🟡 P2 |
| **TC-R7** | Test DELETE operation on `mshare_user_role` with new indexes | Execute DELETE statement | Row deleted successfully | DELETE time <50ms | 🟢 P3 |
| **TC-R8** | Verify other pages not affected (Dashboard, Profile, Settings) | Navigate to 5 other pages | All pages load normally | Load time within normal range | 🟡 P2 |
| **TC-R9** | Test user login → Home page flow | End-to-end test | Login + Home page <3s | No errors, smooth navigation | 🔴 P1 |
| **TC-R10** | Verify Query Store capturing execution plans | Check Query Store DMVs | Plans captured for all 4 SPs | Execution stats available | 🟡 P2 |

**Regression Test Script Example (TC-R5):**

```sql
-- TC-R5: Test INSERT performance with new indexes on dmr_resource
DECLARE @StartTime DATETIME2, @EndTime DATETIME2;
DECLARE @NewResourceID UNIQUEIDENTIFIER = NEWID();

SET @StartTime = SYSDATETIME();

INSERT INTO dmr_resource (resource_id, user_id, sch_id, channel_id, resource_name, mark_as_deleted)
VALUES (@NewResourceID, 'E5F6G7H8-...', 'A1B2C3D4-...', 'CH123', 'Test Resource', 0);

SET @EndTime = SYSDATETIME();

SELECT 
    DATEDIFF(MILLISECOND, @StartTime, @EndTime) AS InsertTimeMS,
    CASE 
        WHEN DATEDIFF(MILLISECOND, @StartTime, @EndTime) < 50 THEN 'PASS - Insert under 50ms'
        WHEN DATEDIFF(MILLISECOND, @StartTime, @EndTime) < 100 THEN 'WARNING - Insert 50-100ms'
        ELSE 'FAIL - Insert exceeds 100ms (index overhead too high)'
    END AS TestResult;

-- Cleanup
DELETE FROM dmr_resource WHERE resource_id = @NewResourceID;
```

---

#### **Stage 4: Post-Production Validation (Day 8)**

**Objective:** Verify production deployment success and monitor for regressions.

**Post-Production Test Cases:**

| Test ID | Test Case | Validation Method | Expected Result | Pass/Fail Criteria | Priority |
|---------|-----------|-------------------|-----------------|-------------------|----------|
| **TC-PP1** | Smoke test: Home page loads in production | Manual browser test (5 users) | Page loads <1,500ms | All users report success | 🔴 P1 |
| **TC-PP2** | Monitor database CPU utilization (1 hour) | SQL Server DMVs | CPU <40% during peak | Query DMV every 5 min | 🔴 P1 |
| **TC-PP3** | Monitor disk I/O (1 hour) | Performance Monitor | IOPS <2,000 | Performance Monitor counters | 🔴 P1 |
| **TC-PP4** | Monitor wait statistics (1 hour) | `sys.dm_os_wait_stats` | PAGEIOLATCH_SH <600s/hour | DMV query | 🔴 P1 |
| **TC-PP5** | Check for SQL errors in application logs | Application error logs | Zero SQL errors | Review logs for exceptions | 🔴 P1 |
| **TC-PP6** | Verify Query Store capturing production plans | Query Store reports | All 4 SPs tracked | Query Store UI | 🟡 P2 |
| **TC-PP7** | Monitor page load success rate (4 hours) | Application analytics | >99.5% success rate | Google Analytics / AppInsights | 🔴 P1 |
| **TC-PP8** | Compare before/after performance (24 hours) | Performance baseline report | Metrics match projections | Generate comparison report | 🔴 P1 |

---

#### **QA Test Data Requirements:**

| Data Set | Description | Volume | Source |
|----------|-------------|--------|--------|
| **Standard Users** | Regular users with 5-20 channels | 50 users | Production anonymized data |
| **Power Users** | Users with 100+ channels | 10 users | Production anonymized data |
| **Retail School Users** | Users from retail schools | 20 users | Production anonymized data |
| **Edge Cases** | Users with 0 channels, inactive users | 10 users | Synthetic test data |
| **Boundary Data** | Max channel count, expired subscriptions | 10 records | Synthetic test data |

---

#### **QA Pass/Fail Criteria:**

**Critical (Must Pass for Production Deployment):**

| Criteria | Threshold | Impact if Failed |
|----------|-----------|------------------|
| **TC-F1, TC-F2** (XML format) | 100% pass | Application errors, deployment blocked |
| **TC-P1, TC-P2** (Performance) | Avg <100ms | Performance target not met, deployment blocked |
| **TC-P5** (Zero table scans) | 100% pass | Optimization ineffective, deployment blocked |
| **TC-P10** (End-to-end load time) | <1,500ms | User experience goal not met, deployment blocked |
| **TC-R1, TC-R2, TC-R3** (Home page UI) | 100% pass | User-facing errors, deployment blocked |

**High Priority (Should Pass, but can be addressed post-deployment):**

| Criteria | Threshold | Impact if Failed |
|----------|-----------|------------------|
| **TC-P8, TC-P9** (Load tests) | <200ms under load | Monitor closely in production |
| **TC-R5, TC-R6** (Write operations) | <50ms | Monitor write performance, adjust if needed |
| **TC-P6** (Logical reads) | <15,000 per page load | Good but not critical |

**Medium/Low Priority (Advisory):**

| Criteria | Threshold | Impact if Failed |
|----------|-----------|------------------|
| **TC-F7, TC-F8** (Error handling) | Graceful errors | Log for future enhancement |
| **TC-R7** (DELETE performance) | <50ms | Low-frequency operation |
| **TC-R10** (Query Store) | Plans captured | Monitoring feature |

---

#### **QA Test Execution Timeline:**

| Day | Activity | Owner | Deliverable |
|-----|----------|-------|-------------|
| **Day 1** | Execute Functional Tests (TC-F1 to TC-F8) | QA Tester | Functional test report |
| **Day 2** | Execute Performance Tests (TC-P1 to TC-P7) | QA Tester | Performance baseline report |
| **Day 3** | Execute Load Tests (TC-P8, TC-P9, TC-P10) | QA Lead + QA Tester | Load test report (JMeter) |
| **Day 4** | Execute Regression Tests (TC-R1 to TC-R10) | QA Tester | Regression test report |
| **Day 5** | Consolidate results, QA sign-off decision | QA Lead | QA Sign-Off Document |
| **Day 6** | Present results to HOD for approval | QA Lead + DB Developer | Approval for production |
| **Day 8** | Post-production validation (TC-PP1 to TC-PP8) | QA + Operations | Production validation report |
| **Day 9** | 24-hour monitoring and final report | QA Lead | Final closure report |

---

#### **QA Defect Tracking:**

| Defect Severity | Definition | Action |
|-----------------|------------|--------|
| **🔴 Critical** | Blocks production deployment (e.g., XML format change, SQL errors) | Fix immediately, re-test all affected cases |
| **🟠 High** | Performance target not met but functional (e.g., 120ms instead of <100ms) | Analyze root cause, decide if acceptable or requires fix |
| **🟡 Medium** | Non-critical issue (e.g., edge case error handling) | Log for future sprint, does not block deployment |
| **🟢 Low** | Minor observation (e.g., log message format) | Document only, no action required |

**Defect Log Template:**

| Defect ID | Test Case | Severity | Description | Root Cause | Fix Action | Re-Test Date | Status |
|-----------|-----------|----------|-------------|------------|------------|--------------|--------|
| D-001 | TC-P1 | 🟠 High | `s_src_get_my_newchannellist_all` avg 125ms (target <100ms) | Missing INCLUDE column in index | Add `subscription_status` to index | Day 2 | Fixed |
| D-002 | TC-F6 | 🟡 Medium | Users with 100+ channels: XML truncated | XML size limit in app config | Increase maxJsonLength to 10MB | Day 3 | Fixed |

---

#### **QA Sign-Off Document:**

**QA Lead Approval Checklist:**

- [ ] All **Critical** test cases (TC-F1, TC-F2, TC-P1, TC-P2, TC-P5, TC-P10, TC-R1, TC-R2, TC-R3) passed
- [ ] Performance targets met: Avg page load <1,500ms, SP execution <100ms
- [ ] Zero table scans confirmed in all execution plans
- [ ] XML output format validated (no breaking changes)
- [ ] Load tests passed: 50 users (<150ms), 100 users (<200ms)
- [ ] Regression tests passed: No impact on other pages
- [ ] Defects logged and resolved (or accepted as non-blocking)
- [ ] Test evidence documented (screenshots, execution plans, JMeter reports)
- [ ] Rollback plan tested and validated

**QA Sign-Off:**

| Role | Name | Signature | Date |
|------|------|-----------|------|
| **QA Lead** | [Name] | [Signature] | [Date] |
| **DB Developer** | [Name] | [Signature] | [Date] |
| **DBA** | [Name] | [Signature] | [Date] |

**Recommendation:**  
☐ **APPROVED for Production Deployment** - All critical tests passed  
☐ **CONDITIONAL APPROVAL** - Deploy with monitoring (specify conditions)  
☐ **REJECTED** - Critical issues found, requires re-work

---

### Additional Context

**Performance Analysis Summary:**

The investigation identified **4 critical bottlenecks** in the Home page load sequence:

**Heat Map (Impact = Frequency × Duration):**
```
🔴🔴 s_src_get_my_newchannellist_all     ████████████████████ (119M impact)
🔴🔴 s_prf_get_user_info                 ██████████           (52M impact)
🟡  s_cms_get_search_preference          ████                 (18M impact)
🟠  s_profile_...retail_channellist_all  ██                   (8M impact)
```

**Root Cause Distribution:**

| Issue | Contribution to Total Load Time | Priority |
|-------|--------------------------------|----------|
| Missing covering indexes | 62% (5,890ms) | 🔴 P1 |
| Excessive table scans | 18% (1,715ms) | 🔴 P1 |
| Parameter sniffing | 12% (1,144ms) | 🟡 P2 |
| XML parsing overhead | 5% (476ms) | 🟢 P3 |
| Lock contention | 3% (305ms) | 🟢 P3 |

**Wait Statistics Context:**

The top 3 wait types account for **76% of total wait time**:

1. **PAGEIOLATCH_SH (Disk I/O):** 3,850 seconds/hour
   - Cause: Table scans reading 185,000+ rows from disk
   - Solution: Covering indexes reduce I/O by 94%

2. **ASYNC_NETWORK_IO (Network):** 2,120 seconds/hour
   - Cause: Large XML result sets (channels, subjects, resources)
   - Solution: Indexes reduce payload size; Phase 3 adds caching

3. **LCK_M_S (Lock Contention):** 1,420 seconds/hour
   - Cause: Long-running queries holding locks during peak hours
   - Solution: Faster queries release locks sooner

**Implementation Timeline:**

```
Week 1: Preparation & QA Testing
├─ Day 1: Functional Testing (TC-F1 to TC-F8)
├─ Day 2: Performance Testing (TC-P1 to TC-P7)
├─ Day 3: Load Testing (TC-P8 to TC-P10)
├─ Day 4: Regression Testing (TC-R1 to TC-R10)
├─ Day 5: QA Sign-Off
└─ Day 6: HOD Approval

Week 2: Production Deployment
├─ Day 8: Execute Phase 1 (index creation) at 2:00 AM
├─ Day 8: Execute Phase 2 (SP optimization) at 2:00 AM
├─ Day 8: Post-Production Validation (TC-PP1 to TC-PP8)
└─ Day 9: 24-hour monitoring and final closure report

Week 3-4: Phase 3 (Optional - Application Caching)
└─ Deferred to separate ticket if Phase 1-2 meets targets
```

**Success Criteria:**

- ✅ Average Home page load time <1,500ms (target: 1,200ms)
- ✅ 95th percentile load time <2,500ms (target: 1,850ms)
- ✅ Zero table scans on Home page stored procedures
- ✅ Database CPU utilization <40% during peak hours
- ✅ Page load success rate >99.5%
- ✅ **All QA critical test cases passed**
- ✅ **QA sign-off obtained**
- ✅ No application errors or XML format issues
- ✅ Rollback plan tested and documented

**Monitoring & Alerting (Post-Implementation):**

| Metric | Threshold | Alert | Action |
|--------|-----------|-------|--------|
| PAGEIOLATCH_SH wait | >600s/hour | Email DBA | Investigate disk I/O bottleneck |
| Average page load time | >2,000ms | Email Dev Team | Check for plan regression |
| Table scan count | >0 per page load | Email DBA | Index not being used |
| Database CPU | >50% sustained | Email Ops | Investigate resource contention |
| Page load errors | >0.5% failure rate | SMS Ops | Immediate investigation |

**Attachments:**
- 📊 Execution Plan Analysis (SQLPLAN files)
- 📈 Performance Baseline Report (2026-02-12, 9:00-10:00 AM trace)
- 📋 Index Creation Scripts (01_create_indexes_P1.sql - 09_validation_queries.sql)
- 📝 Rollback Procedure Document
- 🎯 Performance Test Results (Staging environment)
- ✅ **QA Test Plan & Test Cases (this document)**
- ✅ **QA Test Scripts (SQL & JMeter configurations)**

---

**Prepared By:** Database Performance Team  
**Ticket Date:** 2026-02-13  
**Analysis Period:** 2026-02-12 (1-hour peak usage sample)  
**Target Implementation:** Week of 2026-02-17  
**QA Lead:** [To be assigned]  
**QA Testing Window:** Day 1-5 (Staging), Day 8-9 (Production validation)

---

**Workflow:** Ticket Author → DB Developer → **QA (Day 1-5)** → HOD Approval → Production Deployment (Day 8) → **QA Validation (Day 8-9)** → Closure