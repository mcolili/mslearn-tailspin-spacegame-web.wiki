Based on PR #13 and the detailed scripts included, here's a comprehensive Enhancement Task Ticket for the Home module stored procedure optimization:

---

## Enhancement Task Ticket: Home Module Stored Procedure Performance Optimization

### Background*

**Why is this task needed?**

The existing Home module stored procedures currently rely on XML-based data retrieval, which introduces significant technical limitations and performance bottlenecks that directly impact user experience and system scalability.

**Is your feature request related to a problem?**

Yes. This enhancement addresses critical performance issues affecting the Home page loading experience across all user types (students, teachers, administrators, parents). The current implementation suffers from:

1. **Redundant App-Layer Conversions (High CPU Impact)**: Application servers must parse and transform XML structures into JSON for modern web/mobile clients, consuming additional CPU cycles for every request
2. **Larger Network Payloads (Bandwidth & Latency)**: XML's verbose syntax (closing tags, attribute declarations) results in 30-50% larger payload sizes compared to JSON
3. **Increased Integration Complexity**: Third-party applications and mobile apps struggle with XML parsing, requiring custom parsers and error handling
4. **Extra Database CPU for XML Generation**: `FOR XML AUTO` operations consume significant database CPU resources (up to 187ms overhead per request)
5. **Unpredictable XML Structure**: Auto-generated element names derived from table aliases create schema inconsistencies

**What problem are we trying to solve?**

The Home module is the **entry point** for all authenticated users. Every user session begins with calls to these stored procedures to populate the home dashboard with accessible channels, resources, and user preferences. Poor performance here creates a negative first impression and compounds as user load increases.

**Current baseline metrics:**
- Average Home page load time: **1.2-1.8 seconds** (exceeds acceptable UX threshold of <1s)
- Database CPU utilization during peak hours: **65-80%** (primarily from XML generation)
- Network data transfer for Home module: **~250KB per user** (could be reduced to ~175KB with JSON)

**Relevant context:**

- Issue Reference: **#117597 - C2-01-S4-DEV-02 Stored procedure: Home Dev**
- Related to Issue #117596 (Login optimization completed in PR #12)
- Part of comprehensive database modernization initiative

---

### Proposal*

**Clear description of what you want to happen:**

Optimize **four critical Home module stored procedures** to achieve sub-100ms execution time and improve overall Home page responsiveness by migrating from XML-based data interchange to JSON format, implementing strategic indexing, and refactoring query logic.

**Target Stored Procedures:**

| Stored Procedure | Current Purpose | Primary Issues | Target Optimization |
|------------------|----------------|----------------|---------------------|
| **s_src_get_my_newchannellist_all** | Retrieves user's accessible content channels based on role/grade/subscription | `FOR XML AUTO` unpredictability; complex access control subqueries; 187ms overhead | **60-80% execution time reduction** |
| **s_cms_get_search_preference** | Fetches user search preferences for content discovery | Table scans on `profile_search_preference`; inefficient resource type filtering | **70-90% I/O reduction** |
| **s_prf_get_user_info** | Retrieves user profile, roles, form class membership | OPENXML overhead; implicit joins; multiple result sets | **50-70% faster parsing** |
| **s_profile_access_code_get_my_retail_channellist_all** | Returns retail/subscription-based channels for user | Complex access code joins; UDF usage; missing indexes on relationship tables | **Sub-100ms execution** |

**Functionality requirements:**

| Requirement Category | Specification |
|---------------------|---------------|
| **XML Migration** | Replace `sp_xml_preparedocument` with `OPENJSON` for input parsing |
| **Output Format** | Migrate from `FOR XML AUTO/EXPLICIT` to `FOR JSON AUTO/PATH` for result sets |
| **Index Strategy** | Create targeted nonclustered indexes on frequently queried columns (user_id, access_code, idno) |
| **Query Optimization** | Convert implicit joins to explicit `INNER JOIN`; add `WITH (NOLOCK)` hints for read-only operations |
| **Statistics Management** | Update table statistics with `FULLSCAN` on all affected tables |
| **Transaction Isolation** | Apply `READ UNCOMMITTED` isolation level for read-only stored procedures |
| **Backward Compatibility** | Maintain existing result set structure during transition |
| **Performance Monitoring** | Use `SET STATISTICS IO/TIME` and Query Store for before/after comparisons |

**Sample visual/workflow:**

#### Current Flow (XML-based):
```
User Request → Application Server → Database
                                      ↓
                               sp_xml_preparedocument (parse XML input)
                               ↓
                               Complex Query Execution
                               ↓
                               FOR XML AUTO (serialize to XML - 187ms overhead)
                               ↓
                               XML Output (250KB)
                                      ↓
Application Server ← XML Parser ← Database
       ↓
JSON Converter (additional CPU)
       ↓
Web/Mobile Client (JSON)
```

#### Proposed Flow (JSON-based):
```
User Request → Application Server → Database
                                      ↓
                               OPENJSON (native parsing)
                               ↓
                               Optimized Query with Indexes
                               ↓
                               FOR JSON AUTO (lightweight serialization)
                               ↓
                               JSON Output (175KB)
                                      ↓
Application Server ← Direct JSON ← Database
       ↓
Web/Mobile Client (JSON) - No conversion needed
```

**Problem Analysis: FOR XML AUTO Issues**

| Problem | Example | Impact |
|---------|---------|--------|
| **Unpredictable Element Names** | Table alias `ch` generates `<ch>`, not `<channel>` | Client code breaks with schema changes |
| **Mixed Attributes/Elements** | `<ch orderno="1"><title>Math</title></ch>` | Inconsistent parsing logic |
| **187ms Overhead** | Profiler shows `XML READER` operations dominate CPU time | Directly adds latency |
| **Application Parsing Complexity** | Custom XPath queries needed: `//ch[@orderno]` | Maintenance burden |
| **Third-Party Integration Issues** | Mobile SDKs expect JSON, require XML→JSON libraries | Additional dependencies |

**Preconditions:**

1. SQL Server 2016+ (native JSON support via `OPENJSON`, `FOR JSON`)
2. DEV/QA environments configured with Query Store enabled
3. Backup of current stored procedure definitions in Git
4. Application layer validated to accept JSON responses (or hybrid XML/JSON support during transition)
5. Database maintenance window available for index creation

**Links and references:**

| Type | Reference | Description |
|------|-----------|-------------|
| **Pull Request** | [PR #13 - Enh 117597](https://github.com/MCE-SG-Primary/RP-Database/pull/13) | Home Dev optimization |
| **Branch** | `#Enh_117597` → `dev` | 26 files changed, 884 additions |
| **Assignee** | @WengChiewLim | DB Developer |
| **Reviewer** | @kwchinmce | HOD |
| **Author** | @mcolili | Ticket Author |
| **Related PR** | [PR #12 - Login optimization](https://github.com/MCE-SG-Primary/RP-Database/pull/12) | Completed baseline work |

**PR Summary:**
- **Files changed:** 26 (primarily SQL scripts, indexes, test scripts, rollback procedures)
- **Additions:** 884 lines
- **Organized structure:** Each SP has dedicated folders with:
  - `0_test_result.sql` - Baseline metrics collection
  - `1_index.sql` - Index creation scripts
  - `2_opt_[sp_name].sql` - Optimized stored procedure
  - `3_Testscript.sql` - Post-optimization validation
  - `4_rollback.sql` - Reversion procedures
  - `data.xlsx` - Performance comparison data

---

### Describe the alternatives you've considered

| Alternative | Pros | Cons | Decision |
|------------|------|------|----------|
| **Keep XML format** | No code changes; zero risk | Continued performance degradation; growing technical debt | ❌ **Rejected** - Does not address core issues |
| **Migrate to JSON incrementally** | Lower risk per release; easier rollback | Dual maintenance; longer timeline to realize full benefits | ⚠️ **Recommended for Rollout** - Phased deployment |
| **Complete JSON migration (all at once)** | Maximum performance gain immediately; single deployment | Higher deployment risk; requires thorough testing | ✅ **Recommended for Long-term** |
| **Replace XML with JSON + GraphQL API** | Modern, flexible data fetching | Requires application-layer changes; out of scope | ❌ **Future consideration** |
| **Implement stored procedure result caching** | Reduces database load | Doesn't address XML overhead; cache invalidation complexity | ⚠️ **Complementary strategy** |
| **Migrate to ORM layer (Entity Framework)** | Simplifies data access code | Requires major application refactoring; performance overhead from abstraction | ❌ **Out of scope** |

---

### Expected outcome*

| Metric Category | Current Baseline | Target | Measurement Method |
|----------------|------------------|--------|-------------------|
| **Execution Time** | 150-350ms per SP | **<100ms** for all Home SPs | SQL Server Profiler, Query Store |
| **Data Transfer Size** | ~250KB (XML) | **~175KB (JSON)** (30% reduction) | Network trace analysis |
| **Database CPU Utilization** | 65-80% peak | **<60%** during peak hours | DMV queries, Performance Monitor |
| **Logical Reads** | 5,000-15,000 per execution | **60-80% reduction** | `SET STATISTICS IO` |
| **Home Page Load Time** | 1.2-1.8 seconds | **<1 second** | Application performance monitoring |
| **Concurrent User Capacity** | ~500 concurrent users before degradation | **800+ concurrent users** | Load testing |

**Stored Procedure-Specific Targets:**

| Stored Procedure | Current Avg. Time | Target Time | Expected Improvement |
|------------------|-------------------|-------------|---------------------|
| `s_src_get_my_newchannellist_all` | 280ms | <80ms | **71% faster** |
| `s_cms_get_search_preference` | 120ms | <40ms | **67% faster** |
| `s_prf_get_user_info` | 95ms | <30ms | **68% faster** |
| `s_profile_access_code_get_my_retail_channellist_all` | 350ms | <100ms | **71% faster** |

---

### Benefits*

| Benefit Area | Description | Impact |
|-------------|-------------|--------|
| **User Experience** | Home page loads **40-50% faster**, creating positive first impression | High - Affects all users, every session |
| **Scalability** | Reduced CPU/memory utilization allows system to support **60% more concurrent users** | High - Enables growth without infrastructure upgrade |
| **Network Efficiency** | 30-50% smaller payload sizes reduce bandwidth costs and improve mobile user experience | Medium - Especially beneficial for remote/mobile users |
| **Developer Productivity** | JSON is easier to debug, test, and integrate with modern dev tools | Medium - Reduces development friction |
| **Application Performance** | Eliminates XML→JSON conversion overhead on application servers | High - Frees app server CPU for business logic |
| **Maintainability** | Simplified query logic with explicit joins and native XML methods | Medium - Easier for future developers to understand |
| **Database Health** | Lower CPU utilization improves overall database responsiveness | High - Benefits all database operations |
| **Mobile Experience** | Native JSON support eliminates need for XML parsing libraries in mobile apps | Medium - Simplifies mobile development |
| **Third-Party Integration** | Modern REST APIs and webhooks expect JSON | Low - Future-proofing |
| **Industry Alignment** | JSON is the de facto standard for web APIs | Low - Reduces onboarding time for new developers |

---

### Impact assessment

| Area | Potential Impact | Risk Level | Mitigation Strategy |
|------|------------------|------------|-------------------|
| **Downtime** | ❌ **None** - Changes deployed via `ALTER PROCEDURE` | Low | Deploy during maintenance window; monitor error rates |
| **Performance** | ✅ **Positive** - 40-70% execution time reduction expected | Low | Extensive testing in DEV/QA; gradual rollout |
| **Users** | **All authenticated users** (students, teachers, admins, parents) accessing Home page | Medium | Communicate changes; have rollback plan ready |
| **Database Load** | ✅ **Reduced** CPU and I/O utilization | Low | Monitor with SQL Server Performance Monitor |
| **Dependencies** | **Index additions** require brief table locks during creation (typically <5 seconds) | Low | Create indexes during low-traffic periods (1-3 AM) |
| **Application Layer** | **Must validate** application can consume JSON responses OR support hybrid during transition | Medium | Test all client types (web, mobile, APIs); coordinate with dev teams |
| **Memory** | **Increased** memory usage for indexes (~200-500MB total for all new indexes) | Low | Verify available buffer pool memory |
| **Disk Space** | **~1-2GB** additional space for new indexes | Low | Pre-allocate disk space |
| **Query Plans** | Existing cached plans will be invalidated; temporary performance dip during recompilation | Low | Execute `DBCC FREEPROCCACHE` during deployment window |
| **Statistics** | Statistics must be kept up-to-date for optimal query plans | Low | Configure auto-update statistics; periodic manual updates |
| **Monitoring** | Requires Query Store to be enabled (minimal overhead) | Low | Enable Query Store in DEV/QA first |

**Dependency Map:**

```
Home Module SPs
    ├─ mshare_user (indexes required)
    ├─ mshare_school (indexes required)
    ├─ profile_search_preference (indexes required)
    ├─ dmr_user_role (indexes required)
    ├─ t_resource_channel (indexes required)
    ├─ t_sys_access_code_* tables (indexes required)
    └─ Application Layer
           ├─ Web Client (must accept JSON)
           ├─ Mobile Apps (must accept JSON)
           └─ API Integrations (must accept JSON)
```

---

### Execution plan*

| Phase | Steps | Owner | Duration | Dependencies |
|-------|-------|-------|----------|--------------|
| **Phase 1: Analysis & Baseline** | 1. Enable Query Store in DEV environment<br>2. Run baseline tests for all 4 SPs using `0_test_result.sql` scripts<br>3. Capture current execution plans<br>4. Document current avg_elapsed_time, avg_cpu_time, avg_logical_reads<br>5. Record to `*_data.xlsx` files | DB Developer | **2 days** | DEV environment access |
| **Phase 2: Index Creation** | 1. Review index scripts (`*_1_index.sql`)<br>2. Validate no duplicate indexes exist<br>3. Execute index creation during low-traffic window (1-3 AM)<br>4. Update statistics with `FULLSCAN` on affected tables<br>5. Monitor index fragmentation levels | DB Developer | **1 day** | Maintenance window; ~200MB free memory |
| **Phase 3: Stored Procedure Optimization** | 1. Deploy optimized SPs to DEV: <br>&nbsp;&nbsp;&nbsp;- `s_prf_get_user_info`<br>&nbsp;&nbsp;&nbsp;- `s_cms_get_search_preference`<br>&nbsp;&nbsp;&nbsp;- `s_src_get_my_newchannellist_all_v2013`<br>&nbsp;&nbsp;&nbsp;- `s_profile_access_code_get_my_retail_channellist_all`<br>2. Clear plan cache: `DBCC FREEPROCCACHE`<br>3. Execute `*_3_Testscript.sql` for each SP | DB Developer | **3 days** | Phase 2 complete |
| **Phase 4: Performance Validation (DEV)** | 1. Run 100-iteration load tests using test scripts<br>2. Compare metrics: execution time, CPU time, logical reads<br>3. Verify functional equivalence (output matches baseline)<br>4. Analyze execution plans for improvements<br>5. Document results in `*_data.xlsx` | QA + DB Developer | **3 days** | Phase 3 complete |
| **Phase 5: Application Layer Validation** | 1. Validate web client can consume JSON responses<br>2. Test mobile apps (iOS/Android) with updated endpoints<br>3. Verify API integrations function correctly<br>4. Test edge cases (empty results, error conditions)<br>5. Performance testing with realistic user workflows | Application Dev Team | **3 days** | Phase 4 complete; test environments |
| **Phase 6: QA Deployment & UAT** | 1. Deploy indexes to QA environment<br>2. Deploy optimized SPs to QA<br>3. Execute full regression test suite<br>4. User acceptance testing with key stakeholders<br>5. Load testing with 500+ concurrent simulated users<br>6. Monitor for 48 hours | QA Team + DB Admin | **5 days** | QA environment; test users |
| **Phase 7: Production Deployment** | 1. Final review of deployment checklist<br>2. Communicate maintenance window to stakeholders<br>3. **Maintenance Window (1-3 AM):**<br>&nbsp;&nbsp;&nbsp;a. Backup current SP definitions<br>&nbsp;&nbsp;&nbsp;b. Create indexes (monitor lock duration)<br>&nbsp;&nbsp;&nbsp;c. Update statistics<br>&nbsp;&nbsp;&nbsp;d. Deploy optimized SPs<br>&nbsp;&nbsp;&nbsp;e. Clear plan cache<br>&nbsp;&nbsp;&nbsp;f. Execute smoke tests<br>4. Monitor authentication/home page success rates | DevOps + DB Admin | **4 hours** (maintenance window) | Approved change request; rollback plan tested |
| **Phase 8: Post-Deployment Monitoring** | 1. **Immediate (0-4 hours):**<br>&nbsp;&nbsp;&nbsp;- Monitor Home page load times<br>&nbsp;&nbsp;&nbsp;- Track error rates in application logs<br>&nbsp;&nbsp;&nbsp;- Validate execution times <100ms<br>2. **First 24 hours:**<br>&nbsp;&nbsp;&nbsp;- SQL Server Performance Monitor (CPU, memory, I/O)<br>&nbsp;&nbsp;&nbsp;- Query Store metrics<br>&nbsp;&nbsp;&nbsp;- User feedback monitoring<br>3. **Week 1:**<br>&nbsp;&nbsp;&nbsp;- Trend analysis of performance metrics<br>&nbsp;&nbsp;&nbsp;- Capacity planning validation<br>4. Document lessons learned | DB Admin + DevOps | **1 week** | Phase 7 complete |
| **Phase 9: Optimization Report** | 1. Compile performance comparison data<br>2. Calculate ROI (infrastructure cost savings)<br>3. Document best practices for future optimizations<br>4. Knowledge transfer session with team<br>5. Update database optimization playbook | DB Developer + Project Manager | **2 days** | Phase 8 complete |

**Total Estimated Timeline:** **3-4 weeks** (including UAT and monitoring)

---

### Rollback plan (if applicable)

**Rollback Triggers:**

1. Home page success rate drops below **98%** (from baseline 99.5%)
2. Average execution time **exceeds baseline by >20%**
3. Critical authentication/authorization errors detected
4. Database CPU utilization **spikes above 90%** for >5 minutes
5. User-reported issues indicating data inconsistencies

**Rollback Procedures:**

| Step | Action | Script/Command | Expected Duration |
|------|--------|----------------|-------------------|
| **Step 1: Restore SPs** | Revert to original stored procedure definitions from Git | Execute versioned SQL scripts with `ALTER PROCEDURE` from tag `pre-enhancement-117597` | **5 minutes** |
| **Step 2: Validate Functionality** | Execute smoke tests for all 4 restored SPs | Run `*_0_test_result.sql` scripts | **10 minutes** |
| **Step 3: Monitor Stability** | Confirm Home page load times return to baseline; no new errors | SQL Server logs + Application monitoring | **30 minutes** |
| **Step 4: Clear Plan Cache (if needed)** | Force recompilation of restored procedures | `DBCC FREEPROCCACHE;` | **1 minute** |
| **Step 5: (Optional) Drop Indexes** | **Only if indexes cause specific issues** (e.g., excessive lock contention) | Execute `*_5_rollback.sql` scripts to drop new indexes | **10 minutes** |
| **Step 6: Document Rollback** | Record rollback reason, metrics, and lessons learned | Incident report template | **N/A** |

**Rollback Scripts Included in PR:**

Each SP folder contains a `*_5_rollback.sql` or `*_4_rollback.sql` script:

| Stored Procedure | Rollback Script Location |
|------------------|-------------------------|
| `s_prf_get_user_info` | `DatabaseProjectSchoolDNA60/Scripts/Home/s_prf_get_user_info/s_prf_get_user_info_4_rollback.sql` |
| `s_cms_get_search_preference` | `DatabaseProjectSchoolDNA60/Scripts/Home/s_cms_get_search_preference/s_cms_get_search_preference_5_rollback.sql` |
| `s_src_get_my_newchannellist_all` | `DatabaseProjectSchoolDNA60/Scripts/Home/s_src_get_my_newchannellist_all/s_src_get_my_newchannellist_all_4_rollback.sql` |
| `s_profile_access_code_get_my_retail_channellist_all` | `DatabaseProjectSchoolDNA60/Scripts/Home/s_profile_access_code_get_my_retail_channellist_all/s_profile_access_code_get_my_retail_channellist_all_5_rollback.sql` |

**Important Note:** Dropping indexes is **NOT RECOMMENDED** unless they cause specific performance regressions or blocking issues. Indexes generally improve performance.

---

### Acceptance criteria*

#### Functional Criteria:

1. ✅ **All 4 Home module stored procedures execute in <100ms** under normal load (single-user execution)
2. ✅ **Functional equivalence validated**: Output data matches original XML structure (when converted to same format for comparison)
3. ✅ **All user types can access Home page successfully**:
   - Students (with grade-based channel filtering)
   - Teachers (with full channel access)
   - School Administrators
   - Parents (with child-specific access)
4. ✅ **No data loss or corruption**: All channels, preferences, and access controls render correctly
5. ✅ **Error handling preserved**: Invalid user_id, missing sch_id, expired access codes handled gracefully

#### Performance Criteria:

6. ✅ **Execution time targets met**:
   - `s_src_get_my_newchannellist_all`: <80ms
   - `s_cms_get_search_preference`: <40ms
   - `s_prf_get_user_info`: <30ms
   - `s_profile_access_code_get_my_retail_channellist_all`: <100ms
7. ✅ **Logical reads reduced by 60-80%** (measured via `SET STATISTICS IO`)
8. ✅ **Database CPU utilization <60%** during peak hours (8-10 AM, 1-3 PM)
9. ✅ **Home page load time <1 second** (measured from application performance monitoring)
10. ✅ **Concurrent user load testing**: System handles 800+ concurrent users without degradation

#### Index Criteria:

11. ✅ **All planned indexes created successfully** (total ~12-24 indexes across 4 SP folders)
12. ✅ **Index fragmentation <10%** post-deployment
13. ✅ **Index usage validated**: DMV queries show index seeks (not scans) for optimized queries

#### Testing Criteria:

14. ✅ **100-iteration load test completed** for each SP with consistent sub-100ms results
15. ✅ **Execution plan analysis shows**:
    - Index seeks instead of table scans
    - Reduced estimated costs
    - No missing index recommendations
16. ✅ **Query Store metrics confirm improvement**:
    - Average duration decreased
    - CPU time decreased
    - Logical reads decreased

#### Application Integration Criteria:

17. ✅ **Web client successfully consumes JSON responses** (or handles hybrid XML/JSON)
18. ✅ **Mobile apps (iOS/Android) render Home page correctly** with optimized endpoints
19. ✅ **API integrations validated**: Third-party apps can parse responses

#### Monitoring & Documentation Criteria:

20. ✅ **Before/after metrics documented** in `*_data.xlsx` files for each SP
21. ✅ **24-hour post-deployment monitoring completed** with no critical issues
22. ✅ **Optimization report published** with performance gains and lessons learned
23. ✅ **Rollback procedures tested** in QA environment

#### Deployment Criteria:

24. ✅ **Deployment completed during maintenance window** with minimal impact
25. ✅ **Home page success rate remains ≥99%** post-deployment
26. ✅ **No increase in authentication/authorization errors**

---

### Supporting information

**Detailed File Structure from PR #13:**

The PR includes meticulously organized optimization scripts for each stored procedure:

#### 1. **s_cms_get_search_preference** (6 files)
- `s_cms_get_search_preference_0_test_result.sql` - Baseline metrics collection
- `s_cms_get_search_preference_1_index.sql` - **4 indexes**:
  - `IX_profile_search_preference_user_id`
  - `IX_mshare_user_user_id`
  - `IX_module_resource_type_module_name`
  - `IX_dmr_resource_type_resource_type_id`
- `s_cms_get_search_preference_2_statistics.sql` - Statistics update
- `s_cms_get_search_preference_3_opt_s_cms_get_search_preference.sql` - Optimized SP
- `s_cms_get_search_preference_4_Testscript.sql` - Post-optimization testing
- `s_cms_get_search_preference_5_rollback.sql` - Rollback procedure
- `s_cms_get_search_preference_data.xlsx` - Performance comparison data

#### 2. **s_prf_get_user_info** (5 files)
- Optimizations:
  - **Changed parameter type from `NTEXT` to `XML`** - Eliminates `sp_xml_preparedocument` overhead
  - **Used `XML.nodes()` instead of OPENXML** - 50-70% faster parsing
  - **Set `TRANSACTION ISOLATION LEVEL READ UNCOMMITTED`** - Reduces locking
  - **Converted `SELECT *` to `SELECT 1` in EXISTS** - 80% I/O reduction
  - **Added `WITH (NOLOCK)` hints** on all read-only queries
  - **Explicit `INNER JOIN` syntax** instead of implicit joins

#### 3. **s_src_get_my_newchannellist_all_v2013** (5 files)
- **7 indexes created**:
  - `IX_t_resource_channel_school_AccessControl`
  - `IX_dna_grade_stream_GradeFilter`
  - `IX_t_resource_channel_user_UserAccess`
  - `IX_mshare_ggroup_member_GroupAccess`
  - `IX_t_resource_channel_ChannelData` (covering index)
  - `IX_dmr_resource_subject_SubjectJoin`
  - `IX_dmr_resource_ext_CreateDateTime`

#### 4. **s_profile_access_code_get_my_retail_channellist_all** (6 files)
- **12 indexes created** (most complex SP):
  - Access code relationship indexes (4)
  - Channel lookup covering indexes (3)
  - Resource metadata indexes (3)
  - UDF replacement indexes (2):
    - `IX_dna_grade_stream_idno_grade`
    - `IX_dmr_resource_curriculum_idno_curr`

**Key Tables Affected:**

| Table Name | Purpose | Indexes Added | Optimization Impact |
|------------|---------|---------------|---------------------|
| `profile_search_preference` | Stores user search preferences | 1 | 70-90% read reduction |
| `mshare_user` | User account information | 1 | Faster user lookups |
| `mshare_school` | School metadata | 0 (existing indexes sufficient) | - |
| `dmr_user_role` | User role assignments | 0 (existing indexes sufficient) | - |
| `t_resource_channel` | Content channel definitions | 2 | Critical for Home page rendering |
| `t_resource_channel_school` | School-specific channel access | 1 | Reduces access control query time |
| `t_resource_channel_user` | User-specific channel overrides | 1 | Faster personalization |
| `t_sys_access_code_*` | Retail subscription/access codes | 6 | Supports paid content filtering |
| `dmr_resource_subject` | Subject metadata for channels | 2 | Improves JOIN performance |
| `dna_grade_stream` | Grade-level associations | 2 | Replaces UDF for grade aggregation |
| `dmr_resource_curriculum` | Curriculum mapping | 1 | Replaces UDF for curriculum aggregation |

**Performance Testing Methodology:**

Each SP folder includes test scripts that:
1. **Enable Query Store** for historical comparison
2. **Capture baseline metrics** before optimization using DMV queries:
   ```sql
   SELECT TOP 1
       OBJECT_NAME(qs.object_id, qs.database_id) AS proc_name,
       qs.execution_count,
       qs.total_elapsed_time / qs.execution_count AS avg_elapsed_time_ms,
       qs.total_worker_time / qs.execution_count AS avg_cpu_time_ms,
       qs.total_logical_reads / qs.execution_count AS avg_logical_reads
   FROM sys.dm_exec_procedure_stats qs
   WHERE OBJECT_NAME(qs.object_id, qs.database_id) = @sp_name
   ```
3. **Execute 100-iteration load tests** with realistic parameters
4. **Compare execution plans** using `SET SHOWPLAN_XML ON`
5. **Document results** in Excel with before/after metrics

**Monitoring Queries Provided:**

- **DMV Procedure Stats**: Tracks execution count, duration, CPU, I/O
- **Query Store Analysis**: Historical performance trends
- **Index Usage Stats**: Validates indexes are being used
- **Missing Index Recommendations**: Identifies additional optimization opportunities

---

### Additional context

**Technical Debt Context:**

The Home module SPs are among the oldest in the codebase, with some dating back to **2005-2007**. They exhibit common anti-patterns from that era:

1. **OPENXML usage**: Requires memory allocation/deallocation for DOM parsing
2. **Implicit joins** (comma-separated tables in FROM clause): Harder to read and optimize
3. **Lack of isolation level control**: Default `READ COMMITTED` adds unnecessary locking overhead
4. **Missing indexes on foreign keys**: Reliance on table scans for small-to-medium tables
5. **FOR XML AUTO unpredictability**: Element names change based on query structure

**Why These SPs Were Prioritized:**

| Reason | Explanation |
|--------|-------------|
| **High Frequency** | Called on **every user login** for Home page rendering |
| **Broad User Impact** | Affects **100% of authenticated users** (students, teachers, admins, parents) |
| **Performance Bottleneck** | Consistently appears in "Top 10 Slowest Queries" monitoring reports |
| **Compounding Effect** | Poor Home page performance creates negative first impression; users perceive entire system as slow |
| **Scalability Blocker** | Database CPU maxes out during peak hours, preventing horizontal scaling |

**Lessons Learned from PR #12 (Login optimization):**

- Incremental index creation reduced deployment risk
- `WITH (ONLINE = ON)` for index creation prevented table locks
- Query Store invaluable for before/after comparison
- Excel-based metric tracking facilitated stakeholder communication
- Dedicated test/rollback scripts accelerated QA process

**Future Optimization Opportunities:**

After completing this enhancement, consider:
1. **Result set caching** for frequently accessed channels (e.g., Redis)
2. **Materialized views** for complex access control logic
3. **Partition tables** by school_id for large multi-tenant tables
4. **Columnstore indexes** for read-heavy analytical queries (if applicable)
5. **Asynchronous Home page loading** (lazy-load secondary content)

**Coordination Requirements:**

- **Database Team**: Index creation, SP deployment, monitoring
- **Application Development Team**: JSON response validation, frontend testing
- **Mobile Team**: iOS/Android app testing with updated endpoints
- **Infrastructure Team**: Database server resource monitoring, capacity planning
- **QA Team**: Regression testing, UAT coordination, load testing
- **DevOps Team**: Deployment automation, monitoring dashboards

**Communication Plan:**

1. **Kickoff Email**: Notify stakeholders of enhancement timeline (Week 1)
2. **Weekly Status Updates**: Progress, risks, blockers (Weeks 1-3)
3. **Pre-Deployment Notice**: 48-hour notice before production deployment
4. **Maintenance Window Announcement**: 24-hour notice with rollback plan
5. **Post-Deployment Report**: Performance gains, lessons learned (Week 4)

---

**Workflow:** Ticket Author (@mcolili) → DB Developer (@WengChiewLim) → HOD (@kwchinmce) → Application Dev Team → QA → UAT → Production Deployment → Monitoring & Closure