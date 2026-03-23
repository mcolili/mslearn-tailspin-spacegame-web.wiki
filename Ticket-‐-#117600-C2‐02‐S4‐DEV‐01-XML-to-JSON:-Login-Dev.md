I'll help you draft a comprehensive Enhancement Task Ticket based on PR #12. Let me first gather more information about the pull request to ensure the ticket accurately reflects the changes.Based on the pull request and repository context, here's a refined **Enhancement Task Ticket** following your template:

---

### Background*

**Why is this task needed?**

The existing stored procedures (SPs) for login operations in the RP-Database use XML format for input/output data interchange, which is verbose, slower to parse, and less efficient compared to modern alternatives like JSON. This impacts application performance, increases development overhead, and creates bottlenecks in authentication workflows.

**Is your feature request related to a problem?**

Yes. The performance and maintainability issues caused by using legacy XML-based stored procedures create significant overhead. The verbosity of XML leads to higher network latency and CPU usage for serialization/deserialization operations, particularly during high-volume authentication periods.

**Is your feature requested to fulfil a business goal or outcome?**

The goal is to modernize our data interchange format to:
- Improve system performance during authentication
- Reduce data transfer overhead
- Align with current industry standards
- Increase developer productivity

**What problem are we trying to solve?**

As the application scales, the volume of data exchanged between the database and application server grows. XML's verbosity becomes a significant bottleneck. Migrating to JSON is a strategic step toward building a more scalable and efficient system.

**Relevant context:**

Issue Reference: **#117596 - C2-01-S4-DEV-01 Stored procedure: Login Dev**

The PR modifies **22 files** with **1,867 additions**, targeting login-related stored procedures in the development branch.

---

### Proposal*

**Clear description of what you want to happen:**

Optimize all login-related stored procedures to achieve **sub-0.1 second (100ms) execution time** by:
1. Migrating XML-based input/output to JSON format
2. Refactoring query logic to eliminate performance bottlenecks
3. Implementing optimized indexing strategies
4. Streamlining authentication workflows

**Functionality requirements:**

| Requirement | Description |
|------------|-------------|
| **Input Format Migration** | Replace `sp_xml_preparedocument` with `OPENJSON` for parsing input parameters |
| **Output Format Migration** | Replace `FOR XML` with `FOR JSON` for serializing output data |
| **Backward Compatibility** | Maintain API contracts during transition period |
| **Performance Target** | All login SPs must execute in <100ms under normal load |
| **Error Handling** | Preserve existing error handling mechanisms |

**Sample visual/workflow:**

| Current (XML-based) | Proposed (JSON-based) |
|---------------------|----------------------|
| `<userinfo login_id="600118575"></userinfo>` | `{"login_id": "600118575"}` |
| `sp_xml_preparedocument` → Parse → `sp_xml_removedocument` | `OPENJSON` → Parse (single operation) |
| `FOR XML AUTO/EXPLICIT` | `FOR JSON AUTO/PATH` |

**Preconditions:**

- SQL Server 2016+ (required for native JSON support)
- Access to DEV environment for testing
- Backup of all current stored procedure definitions

**Links and references:**

| Type | Reference |
|------|-----------|
| PR | [#12 - Enh 117596](https://github.com/MCE-SG-Primary/RP-Database/pull/12) |
| Branch | `Enh_117596` → `dev` |
| Primary SPs | `s_login_lms`, `s_login_modules`, `s_cms_login_modules` |
| Supporting SPs | `s_prf_get_user_info_rk`, `s_logout_lms`, `s_role_login_modules` |

---

### Describe the alternatives you've considered

| Alternative | Pros | Cons | Decision |
|------------|------|------|----------|
| **Keep XML format** | No code changes required | Continued performance degradation | ❌ Rejected |
| **Hybrid approach (XML + JSON)** | Gradual migration, lower risk | Increased complexity, dual maintenance | ⚠️ Possible for transition |
| **Complete JSON migration** | Maximum performance gain, modern standard | Requires thorough testing | ✅ **Recommended** |
| **Use ORM layer** | Abstracts DB logic | Requires application-level changes | ❌ Out of scope |

---

### Expected outcome*

| Metric | Target |
|--------|--------|
| **Execution Time** | <100ms for all login stored procedures |
| **Data Transfer Size** | 30-50% reduction compared to XML |
| **Code Maintainability** | Simplified parameter parsing logic |
| **Developer Experience** | Easier debugging with native JSON tools |

---

### Benefits*

| Benefit Area | Description |
|-------------|-------------|
| **Performance** | 50-80% reduction in login query execution time |
| **Scalability** | Reduced CPU and I/O utilization during peak authentication periods |
| **Developer Productivity** | Simplified data handling with native JSON functions |
| **Network Efficiency** | Smaller payload sizes reduce latency |
| **Maintainability** | Easier to read, debug, and extend JSON-based code |
| **Industry Alignment** | Modern REST APIs and microservices primarily use JSON |

---

### Impact assessment

| Area | Potential Impact | Mitigation |
|------|------------------|------------|
| **Downtime** | ❌ None - Changes deployed via `ALTER PROCEDURE` | Deploy during maintenance window |
| **Performance** | ✅ Positive - 50-80% execution time reduction | Monitor with SQL Profiler |
| **Users** | All users authenticating via LMS, mobile apps, API endpoints | Coordinate with stakeholders |
| **Database Load** | ✅ Reduced CPU and I/O during authentication | Monitor resource utilization post-deployment |
| **Dependencies** | May require index additions (brief table locks) | Create indexes during low-traffic periods |
| **Application Layer** | API contracts must be validated | Ensure application can handle JSON responses |

---

### Execution plan*

| Phase | Steps | Owner | Duration |
|-------|-------|-------|----------|
| **1. Analysis** | 1. Baseline current execution times using SQL Server Profiler<br>2. Identify top 5 slowest login procedures<br>3. Analyze execution plans for bottlenecks | DB Developer | 2 days |
| **2. Development** | 1. Create JSON-based versions of target SPs<br>2. Replace XML parsing with `OPENJSON`<br>3. Replace `FOR XML` with `FOR JSON`<br>4. Optimize JOIN operations and WHERE clauses<br>5. Update database statistics | DB Developer | 5 days |
| **3. Testing (DEV)** | 1. Execute performance tests with 1000+ concurrent logins<br>2. Validate functional equivalence<br>3. Compare execution plans<br>4. Verify error handling | QA + DB Developer | 3 days |
| **4. UAT** | 1. Deploy to QA environment<br>2. User acceptance testing<br>3. Performance validation under realistic load | QA Team | 3 days |
| **5. Production** | 1. Deploy during maintenance window<br>2. Monitor authentication success rates<br>3. Track performance metrics | DevOps + DB Admin | 1 day |
| **6. Monitoring** | 1. 24-hour post-deployment monitoring<br>2. Collect performance metrics<br>3. Document lessons learned | DB Admin | 1 day |

---

### Rollback plan (if applicable)

| Step | Action | Scripts/Commands |
|------|--------|------------------|
| **1. Backup** | Create backup scripts of current SP definitions before modifications | `sp_helptext` for all affected SPs |
| **2. Version Control** | Commit previous versions to Git with clear messages | Tag: `pre-enhancement-117596` |
| **3. Reversion** | Execute rollback script containing original SP definitions | `rollback_117596.sql` |
| **4. Validation** | Test authentication flows after rollback | Standard login test cases |
| **5. Monitoring** | Monitor login success rates and error logs for 24 hours | SQL Server error logs + Application logs |

**Rollback triggers:**
- Login success rate drops below 99%
- Execution time exceeds baseline by >20%
- Critical authentication errors detected

---

### Acceptance criteria*

1. ✅ All targeted login stored procedures execute in **<100ms** under normal load conditions
2. ✅ Execution plan analysis shows **improved efficiency** (reduced logical reads, fewer table scans)
3. ✅ **No functional regression** - all authentication scenarios work as expected:
   - LMS login
   - Mobile app authentication
   - API endpoint authentication
   - Parent login
   - SSO integration (if applicable)
4. ✅ Login success rate remains at **99%+** with no increase in authentication errors
5. ✅ Performance testing demonstrates consistent results across **1000+ concurrent login attempts**
6. ✅ JSON output format validated and consumed successfully by application layer
7. ✅ Database statistics updated and optimized
8. ✅ Documentation updated with new SP signatures and examples

---

### Supporting information

| Type | Reference | Description |
|------|-----------|-------------|
| **Repository** | [MCE-SG-Primary/RP-Database](https://github.com/MCE-SG-Primary/RP-Database) | Main database repository |
| **Pull Request** | [PR #12](https://github.com/MCE-SG-Primary/RP-Database/pull/12) | Enh 117596 - Login Dev SPs |
| **Branch** | `Enh_117596` → `dev` | 22 files changed, 1,867 additions |
| **Assignee** | @WengChiewLim | DB Developer |
| **Reviewer** | @kwchinmce | HOD |
| **Author** | @mcolili | Ticket Author |

**Primary Stored Procedures:**

| SP Name | Current Purpose | File Path |
|---------|----------------|-----------|
| `s_login_lms` | Main LMS login authentication | `DatabaseProjectSchoolDNA60/dbo/StoredProcedures/s_login_lms.sql` |
| `s_login_modules` | User module access control | `DatabaseProjectSchoolDNA60/dbo/StoredProcedures/s_login_modules.sql` |
| `s_cms_login_modules` | CMS-specific module authentication | `DatabaseProjectSchoolDNA60/dbo/StoredProcedures/s_cms_login_modules.sql` |
| `s_prf_get_user_info_rk` | User profile retrieval | `DatabaseProjectSchoolDNA60/dbo/StoredProcedures/s_prf_get_user_info_rk.sql` |
| `s_logout_lms` | Logout operation | `DatabaseProjectSchoolDNA60/dbo/StoredProcedures/s_logout_lms.sql` |

**Key Tables:**

- `dna_sys_login` - Central authentication state table (prioritize for index optimization)
- `mshare_user` - User information
- `mshare_school` - School information
- `dmr_user_role` - User role assignments
- `dmr_role_module` - Role-module permissions

---

### Additional context

1. **Legacy Code:** The repository contains approximately **15+ login-related stored procedures** serving different authentication entry points. Some procedures date back to 2007-2012 and contain legacy code patterns requiring modernization.

2. **Database Statistics:** Coordinate with infrastructure team to ensure database statistics auto-update jobs are configured correctly.

3. **Query Hints:** Consider implementing query hints (e.g., `OPTION (RECOMPILE)`, `WITH (NOLOCK)`) where appropriate, while being mindful of consistency requirements.

4. **Testing Data:** Prepare test datasets representing:
   - Different user types (Students, Teachers, Admin, Parents)
   - Multiple schools and subscription types
   - Concurrent login scenarios
   - Edge cases (expired passwords, locked accounts, SSO)

5. **Documentation:** Update developer documentation with:
   - JSON schema for input/output parameters
   - Migration guide for consuming applications
   - Performance tuning recommendations

6. **Monitoring Metrics:**
   - Average/median/P95/P99 execution times
   - Login success/failure rates
   - Concurrent user sessions
   - Database CPU and memory utilization

---

**Workflow:** Ticket Author (@mcolili) → DB Developer (@WengChiewLim) → HOD (@kwchinmce) → Developer → QA → Prod → Closure