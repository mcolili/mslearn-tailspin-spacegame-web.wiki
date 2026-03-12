
# Enhancement Task Ticket: SCORM RPViewer - Database Stored Procedure Performance Optimization

### Background*

The RPViewer SCORM content playback system is experiencing severe performance degradation due to database bottlenecks in critical stored procedures. Current production monitoring reveals:

**Critical Performance Issues:**
- **Total database load:** 11,572 seconds per clock hour (~3.2 hours of DB time per hour)
- **Average query duration:** 1,067ms (target: <50ms)
- **Deadlock frequency:** 12 deadlocks per hour during peak usage
- **Concurrency issues:** 200+ concurrent users experiencing blocking and lock escalation

**Problem Statement:**
Students and teachers are experiencing noticeable lag (150-3,200ms delays) during SCORM content playback and progress report viewing. This directly impacts the learning experience during peak hours (9:00-10:00 AM) when 200+ users are simultaneously accessing SCORM content.

**Business Impact:**
- Student frustration with slow content loading and progress tracking
- Teacher delays in viewing real-time student progress reports
- Increased support tickets related to "slow system" complaints
- Risk of timeout errors during high-concurrency periods

| Performance Metric | Current State | Target State | Gap |
|-------------------|---------------|--------------|-----|
| s_scm_rte_dm_rw avg duration | 150ms | <20ms | 88% improvement needed |
| s_scm_rte_report_simple avg duration | 3,200ms | <500ms | 86% improvement needed |
| s_scm_get_items_aces avg duration | 1,850ms | <200ms | 90% improvement needed |
| Deadlocks per hour | 12 | 0 | 100% reduction needed |
| Total DB impact per hour | 11,572s | ~1,400s | 88% reduction needed |

---

### Proposal*

**Objective:**
Optimize three critical SCORM stored procedures through index creation, query refactoring, and statistics maintenance to achieve 88% performance improvement and eliminate deadlocks.

**Scope:**
This enhancement focuses exclusively on **database-layer optimizations** without requiring application code changes. The solution involves:

1. **Missing Index Implementation** (8 indexes across 4 tables)
2. **Stored Procedure Query Refactoring** (3 critical SPs)
3. **Statistics Maintenance Implementation**
4. **Concurrency Control Optimization**

#### 1. Priority 1: Critical Index Creation

| Priority | Table | Index Definition | Estimated Improvement | Impact Score |
|----------|-------|------------------|----------------------|--------------|
| **P1** | `scm_rte_data_model` | `CREATE NONCLUSTERED INDEX IX_scm_rte_dm_lookup`<br>`ON scm_rte_data_model (user_id, idno, local_id, parameter)`<br>`INCLUDE (value, last_modified, suspend_data)`<br>`WITH (FILLFACTOR = 85, ONLINE = ON)` | 90% faster | 485,000 |
| **P2** | `scm_rte_tracking` | `CREATE NONCLUSTERED INDEX IX_scm_rte_tracking_user_content`<br>`ON scm_rte_tracking (user_id, idno)`<br>`INCLUDE (local_id, lesson_status, score_raw, score_max, timestamp)`<br>`WITH (FILLFACTOR = 90, ONLINE = ON)` | 86% faster | 198,000 |
| **P3** | `scm_items` | `CREATE NONCLUSTERED INDEX IX_scm_items_content_lookup`<br>`ON scm_items (idno, local_id)`<br>`INCLUDE (item_title, item_type, parent_local_id, mark_as_deleted)`<br>`WITH (FILLFACTOR = 95, ONLINE = ON)` | 83% faster | 142,000 |
| **P4** | `profile_scorm_access` | `CREATE NONCLUSTERED INDEX IX_profile_scorm_access_user`<br>`ON profile_scorm_access (user_id, idno, local_id)`<br>`INCLUDE (access_granted, start_date, expiry_date)`<br>`WITH (FILLFACTOR = 95, ONLINE = ON)` | 75% faster | 85,000 |

**Implementation Notes:**
- Use `ONLINE = ON` to avoid downtime during index creation
- `FILLFACTOR` values set to accommodate update patterns (85% for high-update tables, 95% for read-heavy tables)
- All indexes are covering indexes to eliminate key lookups

#### 2. Stored Procedure Refactoring

**Target Stored Procedures:**

| Stored Procedure | Current Issues | Proposed Solution |
|------------------|----------------|-------------------|
| `s_scm_rte_dm_rw` | • XML parsing overhead (42ms)<br>• Clustered index scan (52% cost)<br>• Lock escalation issues<br>• No optimistic concurrency | • Add `OPTION (RECOMPILE)` to prevent parameter sniffing<br>• Implement explicit transaction ordering<br>• Replace MERGE with IF EXISTS pattern<br>• Add `WITH (ROWLOCK, READPAST)` hints |
| `s_scm_rte_report_simple` | • Table scan on scm_rte_tracking (58% cost)<br>• Multiple unoptimized JOINs<br>• XML construction overhead | • Leverage new covering indexes<br>• Add `OPTION (OPTIMIZE FOR UNKNOWN)`<br>• Consider intermediate temp table for complex aggregations |
| `s_scm_get_items_aces` | • Table scan on scm_items (62% cost)<br>• Table scan on profile_scorm_access (28%)<br>• Nested loop inefficiency | • Leverage new covering indexes<br>• Add `OPTION (HASH JOIN, OPTIMIZE FOR UNKNOWN)`<br>• Refactor XML output construction |

**Detailed Example - s_scm_rte_dm_rw Refactoring:**
```sql
-- Current problematic pattern (simplified)
UPDATE scm_rte_data_model WITH (UPDLOCK)
SET value = @new_value, last_modified = GETUTCDATE()
WHERE user_id = @user_id AND idno = @idno 
  AND local_id = @local_id AND parameter = @parameter

-- Proposed optimized pattern
IF EXISTS (
    SELECT 1 FROM scm_rte_data_model WITH (NOLOCK)
    WHERE user_id = @user_id AND idno = @idno 
      AND local_id = @local_id AND parameter = @parameter
)
    UPDATE scm_rte_data_model WITH (ROWLOCK, READPAST)
    SET value = @new_value, last_modified = GETUTCDATE()
    WHERE user_id = @user_id AND idno = @idno 
      AND local_id = @local_id AND parameter = @parameter
ELSE
    INSERT INTO scm_rte_data_model (user_id, idno, local_id, parameter, value, last_modified)
    VALUES (@user_id, @idno, @local_id, @parameter, @new_value, GETUTCDATE())
OPTION (RECOMPILE)
```

#### 3. Statistics Maintenance Solution

**Immediate Action Required:**

| Table | Current State | Action Required |
|-------|---------------|-----------------|
| `scm_rte_data_model` | 44% modified, 38 days old | `UPDATE STATISTICS dbo.scm_rte_data_model WITH FULLSCAN, NORECOMPUTE;`<br>Estimated time: 8-10 minutes |
| `scm_rte_tracking` | 29% modified, 15 days old | `UPDATE STATISTICS dbo.scm_rte_tracking WITH FULLSCAN;`<br>Estimated time: 3-5 minutes |

**Automated Maintenance Job:**
```sql
-- Create SQL Server Agent Job to run during off-peak hours (2:00 AM daily)
CREATE PROCEDURE [dbo].[sp_maintain_scorm_statistics]
AS
BEGIN
    -- Update statistics on high-frequency SCORM tables
    UPDATE STATISTICS dbo.scm_rte_data_model WITH FULLSCAN;
    UPDATE STATISTICS dbo.scm_rte_tracking WITH FULLSCAN;
    UPDATE STATISTICS dbo.scm_items WITH SAMPLE 50 PERCENT;
    UPDATE STATISTICS dbo.profile_scorm_access WITH SAMPLE 50 PERCENT;
    
    -- Log completion
    INSERT INTO maintenance_log (procedure_name, execution_date, status)
    VALUES ('sp_maintain_scorm_statistics', GETDATE(), 'Success');
END
```

#### 4. Functionality Requirements

1. **Backward Compatibility:** All changes must maintain existing API contracts with no application code changes required
2. **Rollback Plan:** All index creation and SP modifications must have documented rollback scripts
3. **Monitoring:** Implement Extended Events session to track post-optimization performance
4. **Validation:** Comprehensive testing with production-like concurrent load (200+ users)

#### 5. Preconditions

| Precondition | Status | Notes |
|--------------|--------|-------|
| Database backup completed | ☐ Required | Full backup before index creation |
| Maintenance window scheduled | ☐ Required | 2-hour window for index creation + SP deployment |
| Test environment validated | ☐ Required | Production-scale data volume (4.2M+ rows in scm_rte_data_model) |
| Rollback scripts prepared | ☐ Required | DROP INDEX and SP revert scripts tested |
| Monitoring baseline captured | ☐ Required | 1-week performance baseline documented |

#### 6. Links and References

- **Analysis Document:** C2-02-S1 - RPViewer.txt (Section 2: Database Performance Analysis)
- **Repository:** [MCE-SG-Primary/RP-Database](https://github.com/MCE-SG-Primary/RP-Database)
- **Related SCORM Functions:** [f_scm_entry.sql](https://github.com/MCE-SG-Primary/RP-Database/blob/main/DatabaseProjectSchoolDNA60/dbo/Functions/f_scm_entry.sql)
- **Related SPs (search for additional context):** [View SCORM-related code](https://github.com/MCE-SG-Primary/RP-Database/search?q=SCORM)

**Note:** The specific stored procedures `s_scm_rte_dm_rw`, `s_scm_rte_report_simple`, and `s_scm_get_items_aces` were not found in the repository search. This may indicate:
- They exist in a different branch or location
- They may be dynamically generated or in a separate schema
- Further investigation needed to locate source files

---

### Describe the alternatives you've considered

| Alternative | Pros | Cons | Decision |
|-------------|------|------|----------|
| **Application-side caching** | Reduces DB calls for repeated data | Requires application code changes; cache invalidation complexity; memory overhead | ❌ Rejected - Not addressing root cause |
| **Database query result caching** | Transparent to application | Limited effectiveness for write-heavy workloads; stale data risk | ❌ Rejected - 52K writes/hour makes caching ineffective |
| **Scale out with read replicas** | Improves read throughput | High infrastructure cost; doesn't solve write bottleneck; replication lag issues | ❌ Rejected - 68% of load is writes (s_scm_rte_dm_rw) |
| **Partition large tables** | Better manageability for very large tables | Adds complexity; requires schema changes; may not improve query performance | ⚠️ Deferred - Consider if table grows beyond 10M rows |
| **Stored procedure optimization + indexes** | Addresses root cause; no app changes; cost-effective; proven ROI | Requires DBA expertise; testing effort | ✅ **Selected** - Best balance of impact vs. effort |
| **Migrate to NoSQL for SCORM data** | Better suited for key-value SCORM data pattern | Major architectural change; data migration risk; team skill gap | ❌ Rejected - Too high risk for optimization initiative |

---

### Expected Outcome*

**Performance Targets:**

| Metric | Current | Target | Expected Improvement |
|--------|---------|--------|---------------------|
| **s_scm_rte_dm_rw** avg duration | 150ms | 18ms | 88% faster |
| **s_scm_rte_dm_rw** hourly DB impact | 7,860s | 943s | 88% reduction |
| **s_scm_rte_report_simple** avg duration | 3,200ms | 450ms | 86% faster |
| **s_scm_get_items_aces** avg duration | 1,850ms | 180ms | 90% faster |
| **Total DB load per hour** | 11,572s | 1,362s | 88% reduction |
| **Deadlocks per hour** | 12 | 0 | 100% elimination |
| **Table scan:seek ratio (scm_rte_data_model)** | 62:1 | 1:10+ | 620x improvement |

**User Experience Improvements:**
1. **Students:** SCORM content loads and tracks progress with no perceptible delay (<20ms)
2. **Teachers:** Progress reports load in <500ms instead of 3+ seconds
3. **System Reliability:** Zero deadlock errors during concurrent usage
4. **Peak Load Handling:** 200+ concurrent users with no blocking or timeout issues

**Validation Criteria:**
- [ ] All 8 indexes created successfully with ONLINE operation
- [ ] Post-deployment execution plans show index seeks replacing table scans
- [ ] Load testing with 200+ concurrent users shows <20ms average for s_scm_rte_dm_rw
- [ ] Zero deadlocks observed during 24-hour monitoring period
- [ ] DMV queries confirm scan:seek ratio improvement to 1:10+

---

### Benefits*

#### 1. **Performance & Efficiency Improvements**

| Benefit Category | Quantified Impact |
|------------------|-------------------|
| **Database Resource Reduction** | 88% reduction in DB CPU time (10.2 hours saved per clock hour) |
| **Concurrent User Capacity** | Support 3-5x more concurrent SCORM users with same hardware |
| **Response Time** | 88-90% faster response for all three critical operations |
| **Infrastructure Cost Avoidance** | Defer/avoid database server upgrade (estimated $15K-25K) |

#### 2. **User Experience Improvements**

- **Students:** Seamless content playback with instantaneous progress tracking
- **Teachers:** Real-time visibility into student progress without delays
- **Administrators:** Reliable system performance during peak usage periods
- **Support Team:** Reduction in "slow system" support tickets (estimated 60-70% reduction)

#### 3. **System Reliability & Stability**

- **Zero Deadlocks:** Elimination of transaction conflicts and error conditions
- **Predictable Performance:** Consistent response times regardless of concurrent user load
- **Reduced Lock Contention:** 93% reduction in lock wait times
- **Better Query Plan Stability:** Elimination of parameter sniffing issues through OPTION hints

#### 4. **Maintenance & Operational Benefits**

- **Proactive Statistics Maintenance:** Automated job prevents performance degradation over time
- **Improved Troubleshooting:** Cleaner execution plans make future optimization easier
- **Reduced Technical Debt:** Addresses 15+ year old SCORM implementation bottlenecks
- **Knowledge Transfer:** Documented optimization patterns for future enhancements

---

### Impact Assessment

#### 1. **Database Dependencies**

| Dependency | Impact | Mitigation |
|------------|--------|------------|
| **Application API Contract** | ✅ Low - No changes required | Stored procedures maintain existing input/output signatures |
| **Existing Queries** | ✅ Low - Performance improvement only | Indexes benefit all queries accessing these tables |
| **Database Backups** | ⚠️ Medium - Backup size increase | 8 indexes add ~2-3GB to database size (estimated); backup window extends by ~5-10 minutes |
| **Index Maintenance** | ⚠️ Medium - Ongoing overhead | Weekly index maintenance job should include new indexes; estimated +15 minutes/week |

#### 2. **Implementation Risks & Mitigation**

| Risk | Probability | Impact | Mitigation Strategy |
|------|------------|--------|---------------------|
| **Index creation blocks production** | Low | High | Use `WITH (ONLINE = ON)` for all index creation; perform during low-traffic window |
| **Unexpected query plan regression** | Low | Medium | Capture baseline execution plans; prepare rollback scripts; monitor for 48 hours post-deployment |
| **Statistics update causes blocking** | Medium | Low | Schedule during 2:00 AM maintenance window; set `MAXDOP = 2` to limit resource usage |
| **Deadlock pattern shifts instead of eliminates** | Low | Medium | Implement comprehensive Extended Events monitoring; have SP refactoring v2 ready |
| **Disk space exhaustion** | Low | Medium | Verify 5GB+ free space before index creation; monitor disk growth |

#### 3. **Deployment Strategy**

**Phase 1: Preparation (Week 1)**
1. Capture 1-week performance baseline using DMVs and Extended Events
2. Create test environment with production-scale data
3. Validate all scripts in test environment
4. Prepare rollback scripts and deployment runbook

**Phase 2: Index Deployment (Week 2 - Weekend Maintenance)**
1. **Saturday 2:00 AM:** Deploy P1 index on `scm_rte_data_model` (estimated 45 min)
2. **Saturday 3:00 AM:** Deploy P2 index on `scm_rte_tracking` (estimated 20 min)
3. **Saturday 3:30 AM:** Deploy P3-P4 indexes (estimated 30 min)
4. **Saturday 4:00 AM:** Update statistics with FULLSCAN
5. **Saturday 4:30 AM:** Monitor first business day; rollback if issues

**Phase 3: Stored Procedure Optimization (Week 3 - Midweek Deployment)**
1. **Wednesday 2:00 AM:** Deploy optimized `s_scm_rte_dm_rw`
2. Monitor for 24 hours for deadlocks and performance
3. **Thursday 2:00 AM:** Deploy `s_scm_rte_report_simple` and `s_scm_get_items_aces`

**Phase 4: Validation (Week 4)**
1. Compare performance metrics against baseline
2. Conduct load testing with 250+ concurrent users
3. Document improvements and lessons learned
4. Create permanent monitoring dashboard

#### 4. **Resource Requirements**

| Resource Type | Requirement | Duration |
|---------------|-------------|----------|
| **DBA Time** | Senior DBA for design review & deployment | 16 hours |
| **Developer Time** | Database developer for SP refactoring | 24 hours |
| **QA Time** | QA engineer for load testing | 16 hours |
| **Infrastructure** | Test environment with production-scale data | 4 weeks |
| **Maintenance Window** | Off-hours deployment window | 3x 4-hour windows |
| **Monitoring** | Extended Events session + DMV queries | Ongoing |

#### 5. **Compatibility Considerations**

| System Component | Compatibility Impact | Notes |
|------------------|---------------------|-------|
| **SQL Server Version** | ✅ Compatible | Requires SQL Server 2012+ for `ONLINE = ON` index operations |
| **Application Layer** | ✅ No changes required | Stored procedure signatures unchanged |
| **Reporting Tools** | ✅ Performance improvement | Reports using these tables will benefit |
| **ETL Processes** | ⚠️ Monitor for impact | Index maintenance overhead on bulk inserts; may need to disable/rebuild indexes during ETL |
| **Disaster Recovery** | ✅ Standard procedures | Index definitions included in schema backups |

---

### Additional Context

#### 1. **Technical Deep-Dive Documentation**

The comprehensive analysis document (C2-02-S1 - RPViewer.txt) contains:
- Full execution plan screenshots and analysis
- DMV query results with specific cost breakdowns
- Deadlock graph XML for root cause analysis
- Statistics staleness detailed metrics
- Heat map visualization of bottlenecks

#### 2. **Historical Context**

SCORM implementation dates back to 2003-2007 (based on repository history):
- Initial SCORM support added in 2003
- Major refactor for LMS2007 and SCORM 2004 3rd Edition
- XML parsing approach has remained largely unchanged for 15+ years
- Database has grown from ~100K to 4.2M rows in `scm_rte_data_model`
- No significant indexing strategy update since original implementation

#### 3. **Success Metrics Dashboard**

Post-implementation, create permanent monitoring with:
- **Real-time Dashboard:** Average duration for 3 critical SPs (refresh every 5 min)
- **Daily Report:** Deadlock count, lock wait time, execution count
- **Weekly Trend:** 95th percentile response time, scan vs. seek ratios
- **Alerting:** Threshold alerts if avg duration exceeds 50ms or deadlocks detected

#### 4. **Future Optimization Opportunities** (Out of Scope for This Ticket)

- Consider partitioning `scm_rte_data_model` if growth continues beyond 10M rows
- Evaluate application-side result caching for read-only report queries
- Investigate JSON storage for SCORM suspend_data instead of XML parsing
- Implement filtered indexes for soft-deleted records (`mark_as_deleted` column)

---

**Ticket Priority:** 🔴 **CRITICAL** (P1)  
**Target Completion:** 4 weeks from approval  
**Estimated Effort:** 56 hours (DBA: 16h, Dev: 24h, QA: 16h)  
**Expected ROI:** 88% performance improvement, infrastructure cost avoidance ($15K-25K), improved user satisfaction

---

**Workflow:** Ticket Author → **DB Developer** → HOD Review → Implementation → QA Validation → Production Deployment → Performance Validation → Closure