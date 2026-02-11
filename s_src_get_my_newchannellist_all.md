# Performance Analysis: `s_src_get_my_newchannellist_all`

## Executive Summary

| Metric | Assessment | Priority |
|--------|------------|----------|
| **Overall Complexity** | High | 🔴 Critical |
| **Performance Risk** | Very High | 🔴 Critical |
| **Maintainability** | Poor | 🔴 Critical |
| **Refactoring Urgency** | Immediate | 🔴 Critical |

## Current Status in Local Dev
Stored Procedure | Current Duration | CPU | Reads | Writes | Priority
-- | -- | -- | -- | -- | --
s_src_get_my_newchannellist_all | 60,310ms | 62 | 24097 | 0 | 🔴 CRITICAL

---

## 0. Tables/Views Used

| Table/View Name                        | Usage Context / Purpose                                               |
|----------------------------------------|-----------------------------------------------------------------------|
| mshare_school                          | Get `template_id` for the school (`@sch_id`)                          |
| profile_academic_year                  | Get `academic_year` for the school template                           |
| t_sys_schools                          | Get `content_subscribe_type_id` for the school                        |
| dmr_user_role                          | Check if user is student/parent (role_id in set)                      |
| mshare_ggroup_member                   | Get group membership for user (student/parent path)                   |
| mshare_ggroup                          | Get group/year for user (student/parent path)                         |
| profile_formclass                      | Get grade_id for user (student/parent path)                           |
| t_resource_channel_school              | Channel access: school-level subscription                             |
| dna_grade_stream                       | Channel access: grade-level mapping, and for new_grade_id calculation |
| profile_template_grade_stream_subject  | Channel access: template/grade/subject mapping                        |
| dmr_resource_subject                   | Channel access: subject mapping                                       |
| t_resource_channel_user                | Channel access: user/group-level subscription/denial                  |
| v_profile_current_year_ggroup          | Channel access: current group-year mapping for group-based access     |
| t_resource_channel                     | Main channel metadata (joined for all output)                         |
| dmr_resource                           | Main resource metadata (joined for all output)                        |
| profile_comm_series                    | Series metadata (joined for all output)                               |
| dmr_resource_ext                       | Resource extension metadata (create_datetime)                         |
| dmr_resource_curriculum                | (Commented, but referenced in UDF) curriculum mapping                 |

**Functions Used:**
- `dbo.f_elk_get_resource_grades` (scalar UDF, per row)
- `dbo.f_elk_get_resource_curriculums` (scalar UDF, per row)

---

## 1. Query Execution Analysis

### Critical Issues

| Issue | Impact | Evidence | Priority |
|-------|--------|----------|----------|
| **Multiple UNION queries** | Massive I/O overhead | 3 separate UNION blocks per execution path | 🔴 High |
| **Repeated subquery logic** | Code duplication, CPU waste | Same UNION logic in 4 places (Teacher/Student × US/Normal) | 🔴 High |
| **Scalar UDFs in SELECT** | Row-by-row execution penalty | `f_elk_get_resource_grades()`, `f_elk_get_resource_curriculums()` called per row | 🔴 Critical |
| **Complex inline subquery** | Re-evaluated per row | `(select top 1 case when grade_id...` in SELECT list | 🔴 High |
| **FOR XML AUTO output** | Slow serialization | 4 separate XML serialization operations | 🟡 Medium |
| **No temp table caching** | Repeated work | UNION results computed multiple times | 🔴 High |

### Query Complexity Metrics

| Metric | Value | Threshold | Status |
|--------|-------|-----------|--------|
| JOIN count (main queries) | 6-7 per query | <5 recommended | ⚠️ Marginal |
| Subquery depth | 3 levels | <2 recommended | 🔴 Excessive |
| UNION operations | 3 per path | <2 recommended | 🔴 Excessive |
| Branching paths | 4 (2×2 matrix) | <2 recommended | 🔴 Excessive |
| Scalar UDF calls | 2-3 per row | 0 recommended | 🔴 Critical |
| Lines of code | ~300 | <100 recommended | 🔴 Excessive |

---

## 2. Index Analysis

### Required Indexes (High Priority)

```sql

-- 1. For channel access resolution (used in all UNION branches)
CREATE NONCLUSTERED INDEX IX_t_resource_channel_school_subscribe_idno
ON dbo.t_resource_channel_school(subscribe_type_id, idno)
INCLUDE (lms_channel_id, orderno, home_title, sub_id, channel_type, vendor_id, vendor_name);

CREATE NONCLUSTERED INDEX IX_t_resource_channel_user_userid_access
ON dbo.t_resource_channel_user(user_id, access, user_type)
INCLUDE (idno);

-- 2. For grade/subject filtering
CREATE NONCLUSTERED INDEX IX_dna_grade_stream_idno_gradeid
ON dbo.dna_grade_stream(idno, grade_id);

CREATE NONCLUSTERED INDEX IX_profile_template_grade_stream_subject_templateid_gradeid
ON dbo.profile_template_grade_stream_subject(template_id, grade_id, subject_id);

-- 3. For user/group membership
CREATE NONCLUSTERED INDEX IX_mshare_ggroup_member_member_groupid
ON dbo.mshare_ggroup_member(member, group_id);

-- 4. For resource joins
CREATE NONCLUSTERED INDEX IX_dmr_resource_subject_idno_subjectid
ON dbo.dmr_resource_subject(idno, subject_id);

CREATE NONCLUSTERED INDEX IX_dmr_resource_ext_idno
ON dbo.dmr_resource_ext(idno)
INCLUDE (create_datetime);

-- 5. For series lookup
CREATE NONCLUSTERED INDEX IX_t_resource_channel_seriesid
ON dbo.t_resource_channel(series_id, idno);
```

### Index Optimization Opportunities

| Table | Current Issue | Recommendation | Expected Benefit |
|-------|---------------|----------------|------------------|
| `t_resource_channel_school` | Likely table scan | Covering index on subscribe_type_id | 70-80% I/O reduction |
| `t_resource_channel_user` | Key lookup per row | Include idno in index | 50-60% I/O reduction |
| `dna_grade_stream` | Missing composite index | Add (idno, grade_id) | 40-50% I/O reduction |
| `v_profile_current_year_ggroup` | View with possible base table scan | Indexed view or base table index | 30-40% I/O reduction |

---

## 3. Scalar UDF Performance Impact

### Critical Performance Killers

| UDF | Usage | Estimated Impact | Fix |
|-----|-------|------------------|-----|
| `f_elk_get_resource_grades()` | Called per row (100s-1000s times) | **50-200ms per call** = 5-20 seconds total | Replace with inline TVF or JOIN to materialized table |
| `f_elk_get_resource_curriculums()` | Called per row | **50-200ms per call** = 5-20 seconds total | Replace with inline TVF or JOIN to materialized table |
| Inline subquery `(select top 1 case...)` | Computed per row | **10-50ms per call** = 1-5 seconds total | Move to CTE or temp table with window function |

**Total UDF overhead estimate: 11-45 seconds** on a 1000-row result set.

### Recommended Inline Replacements

```sql

-- Replace f_elk_get_resource_grades with inline TVF or pre-computed table
CREATE TABLE #ResourceGrades (
    idno UNIQUEIDENTIFIER PRIMARY KEY,
    grade_ids NVARCHAR(500)
);

INSERT INTO #ResourceGrades
SELECT idno, STRING_AGG(CAST(grade_id AS NVARCHAR(10)), ',') AS grade_ids
FROM dna_grade_stream
GROUP BY idno;

-- Replace f_elk_get_resource_curriculums similarly
CREATE TABLE #ResourceCurriculums (
    idno UNIQUEIDENTIFIER PRIMARY KEY,
    curriculum_ids NVARCHAR(500)
);

INSERT INTO #ResourceCurriculums
SELECT idno, STRING_AGG(CAST(curriculum_id AS NVARCHAR(10)), ',') AS curriculum_ids
FROM dmr_resource_curriculum
GROUP BY idno;
```

---

## 4. Code Duplication & Maintainability

### Duplication Analysis

| Code Block | Occurrences | Lines | Risk |
|------------|-------------|-------|------|
| UNION for channel access resolution | 4 | ~30 each | 🔴 High maintenance burden |
| Main SELECT with joins | 4 | ~25 each | 🔴 Inconsistency risk |
| ORDER BY logic | 4 | ~2 each | 🔴 Business logic scattered |

### Refactoring Recommendation

**Create a table-valued function or temp table approach:**

```sql


-- Step 1: Resolve accessible channels ONCE
CREATE TABLE #AccessibleChannels (
    idno UNIQUEIDENTIFIER PRIMARY KEY
);

INSERT INTO #AccessibleChannels
SELECT DISTINCT idno 
FROM (
    -- Granted by subscription
    SELECT ch.idno 
    FROM t_resource_channel_school ch 
    INNER JOIN dna_grade_stream gs ON ch.idno = gs.idno
    INNER JOIN profile_template_grade_stream_subject tgs 
        ON tgs.template_id = @template_id AND gs.grade_id = tgs.grade_id
    INNER JOIN dmr_resource_subject sb ON ch.idno = sb.idno AND tgs.subject_id = sb.subject_id
    WHERE ch.subscribe_type_id = @content_subscribe_type_id
      AND (@is_student = 0 OR gs.grade_id = @grade_id)
    
    UNION
    
    -- Granted to user directly
    SELECT idno 
    FROM t_resource_channel_user 
    WHERE user_type = 'u' AND user_id = @user_id AND access = 1
    
    UNION
    
    -- Granted to user's groups
    SELECT a.idno 
    FROM t_resource_channel_user a 
    INNER JOIN mshare_ggroup_member b ON a.user_id = b.group_id AND b.member = @user_id
    INNER JOIN v_profile_current_year_ggroup v ON b.group_id = v.group_id
    WHERE a.user_type = 'g' AND a.access = 1
) granted
WHERE idno NOT IN (
    -- Denied to user directly
    SELECT idno 
    FROM t_resource_channel_user 
    WHERE user_type = 'u' AND user_id = @user_id AND access = -1
    
    UNION
    
    -- Denied to user's groups
    SELECT a.idno 
    FROM t_resource_channel_user a 
    INNER JOIN mshare_ggroup_member b ON a.user_id = b.group_id AND b.member = @user_id
    INNER JOIN v_profile_current_year_ggroup v ON b.group_id = v.group_id
    WHERE a.user_type = 'g' AND a.access = -1
);

-- Step 2: Single query with conditional logic
SELECT ... 
FROM t_resource_channel ch
INNER JOIN #AccessibleChannels ac ON ch.idno = ac.idno
INNER JOIN #ResourceGrades rg ON ch.idno = rg.idno
INNER JOIN #ResourceCurriculums rc ON ch.idno = rc.idno
WHERE ch.lms_channel_id > 0
  AND (@is_student = 0 OR ch.channel_type <> 7)
ORDER BY ...;
```

---

## 5. Parameter Sniffing & Statistics

### Risks

| Variable | Cardinality Sensitivity | Risk Level |
|----------|------------------------|------------|
| `@template_id` | High (US template=210 has different logic) | 🔴 Plan cache pollution |
| `@is_student` | High (Teacher vs Student paths diverge) | 🔴 Plan cache pollution |
| `@grade_id` | Medium (filters grade_stream) | 🟡 Moderate |
| `@content_subscribe_type_id` | High (filters subscription) | 🔴 Plan cache pollution |

### Recommendation

```sql
-- Add OPTION (RECOMPILE) or use plan guides
-- OR: Split into separate procedures for Teacher/Student
```

---

## 6. Execution Plan Issues (Predicted)

| Issue | Likelihood | Impact |
|-------|-----------|--------|
| **Table scans** on `t_resource_channel_school` | Very High | 🔴 Major I/O |
| **Hash match (aggregate)** for UDF simulation | High | 🔴 High CPU/memory |
| **Nested loops** with key lookups | High | 🔴 Major I/O |
| **Sort operators** for ORDER BY | Medium | 🟡 Moderate CPU/memory |
| **Compute scalar** for string manipulation | High | 🟡 Moderate CPU |
| **Filter** rejecting many rows post-join | High | 🔴 Wasted work |

---

## 7. Recommended Actions (Priority Order)

| Priority | Action | Estimated Effort | Expected Improvement |
|----------|--------|------------------|---------------------|
| 🔴 **1** | Replace scalar UDFs with temp tables | 2-4 hours | **70-80% reduction in runtime** |
| 🔴 **2** | Create missing indexes (see list above) | 1-2 hours | **50-60% reduction in I/O** |
| 🔴 **3** | Refactor UNION logic into temp table (once) | 4-6 hours | **40-50% reduction in complexity** |
| 🟡 **4** | Convert FOR XML to JSON output | 2-3 hours | **10-20% reduction in serialization time** |
| 🟡 **5** | Split into separate procedures for Teacher/Student | 3-4 hours | **Better plan stability** |
| 🟢 **6** | Add query hints (RECOMPILE or plan guide) | 30 mins | **Eliminate bad plan reuse** |

---

## 8. Estimated Current vs. Optimized Performance

| Scenario | Current (Estimated) | After Quick Wins (#1, #2) | After Full Refactor (#1-#5) |
|----------|---------------------|---------------------------|----------------------------|
| Teacher, 500 channels | **15-30 seconds** | **3-5 seconds** | **1-2 seconds** |
| Student, 200 channels | **8-15 seconds** | **2-3 seconds** | **<1 second** |
| Logical reads | **50,000-100,000** | **10,000-20,000** | **5,000-10,000** |
| CPU time | **10,000-20,000ms** | **2,000-4,000ms** | **500-1,000ms** |

---

## 9. Next Steps

1. ✅ **Capture baseline metrics** (run with `SET STATISTICS TIME ON; SET STATISTICS IO ON;`)
2. ✅ **Apply indexes** (test in dev first)
3. ✅ **Replace UDFs** (immediate 70% win)
4. ✅ **Run performance comparison** (before/after)
5. ✅ **Consider full refactor** if quick wins insufficient
