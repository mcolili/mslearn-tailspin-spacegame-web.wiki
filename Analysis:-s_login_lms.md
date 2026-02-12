# Investigation Report: s_login_lms


## Executive Summary

| Category | Status | Risk Level |
|----------|--------|------------|
| **Performance Impact** | Moderate - Authentication bottleneck | 🟡 Moderate |
| **Code Quality** | Poor - Complex logic, no error handling | 🔴 High |
| **Security** | Critical - Password handling issues | 🔴 Critical |
| **Recommendation** | Immediate refactoring required | 🔴 Critical |

**Current Performance:** 500ms-2s (estimated)  
**Security Issues:** Multiple critical vulnerabilities  
**Business Impact:** High - Every user login affected

---
## Current Status in Local Dev
Stored Procedure | Current Duration | CPU | Reads | Writes | Priority
-- | -- | -- | -- | -- | --
s_profile_access_code_get_my_retail_channellist_all | 6,183ms | 0 | 200 | 1 | 🟠 HIGH


---

## Database Objects Used

### Tables (6 objects)

| Table | Access Pattern | Operations | Critical Issues |
|-------|---------------|------------|-----------------|
| `mshare_user` | Index seek (likely) | SELECT, UPDATE | Missing composite indexes |
| `mshare_school` | Index seek | SELECT | OK |
| `t_sys_schools` | Index seek | SELECT | OK |
| `dna_sys_login` | Multiple operations | SELECT, UPDATE, INSERT | **Table scan risk** on complex WHERE |
| `dmr_user_role` | Index seek | SELECT (EXISTS) | OK |
| `dmr_role` | Index seek | SELECT (JOIN) | OK |

### System Procedures Called
- `sp_xml_preparedocument` (XML parsing)
- `sp_xml_removedocument` (XML cleanup)
- `s_logout_lms` (force logout on collision)
- `s_profile_suspend_inactive_accounts_alert_set_list` (conditional)

---

## Execution Plan Analysis

### Critical Performance Issues

| Issue | Severity | Impact | Location |
|-------|----------|--------|----------|
| **No indexes verified** | 🔴 Critical | Unknown table scans | Multiple SELECT/UPDATE statements |
| **Complex WHERE clauses** | 🟡 High | Potential index misses | Main user lookup query |
| **Multiple UPDATE statements** | 🟡 High | Lock contention risk | `mshare_user.passwd_retry`, `dna_sys_login` |
| **EXISTS + JOIN subquery** | 🟡 Moderate | Repeated execution | Role/template check |
| **XML parsing overhead** | 🟡 Moderate | CPU overhead | OPENXML calls |

### Estimated Access Patterns

| Query | Estimated Method | Rows | Risk |
|-------|------------------|------|------|
| Main user lookup (19 conditions) | Index seek with filter | 0-1 | 🟡 High filter cost |
| `dna_sys_login` collision check | **Potential table scan** | 0-1000s | 🔴 High |
| Role check (EXISTS + 5 JOINs) | Index seeks | 0-10 | 🟡 Moderate |
| Password policy lookup | Index seek | 1 | ✅ OK |

---

## Query Complexity Metrics

| Metric | Value | Threshold | Assessment |
|--------|-------|-----------|------------|
| **Lines of Code** | ~350 | <150 | 🔴 Excessive |
| **Branching Paths** | 15+ | <5 | 🔴 Excessive |
| **JOIN Count (max)** | 5 (role check) | <5 | 🟡 Acceptable |
| **Subquery Depth** | 1 | <2 | ✅ Good |
| **UPDATE Statements** | 3 | <2 | 🟡 Moderate |
| **Error Codes** | 9 | N/A | 🟡 Complex |
| **XML Parsing** | 11 OPENXML calls | <3 | 🔴 Excessive |

**Complexity Rating:** Very High - Difficult to maintain and optimize

---

## Critical Security & Performance Issues

### 🔴 Security Vulnerabilities

| Issue | Severity | Impact |
|-------|----------|--------|
| **Plaintext password comparison** | 🔴 Critical | `@pwd != @user_passwd` (no hashing) |
| **Password returned in response** | 🔴 Critical | `@user_passwd as [login!1!user_passwd]` |
| **No rate limiting** | 🟡 High | Only database-level retry counter |
| **Case-insensitive passwords** | 🟡 High | Commented out collation check |

### 🟡 Performance Issues

| Issue | Impact | Location |
|-------|--------|----------|
| Complex 19-condition WHERE clause | High filter cost | Main user lookup |
| Multiple UPDATE race conditions | Lock contention | `passwd_retry` updates |
| No transaction wrapper | Data consistency | Multiple state changes |
| Repeated logic for parent users | Code duplication | Password handling |

---

## Missing Indexes Analysis

### Critical Missing Indexes (Requires Verification)

| Priority | Table | Columns | Reason | Impact |
|----------|-------|---------|--------|--------|
| 🔴 **1** | `dna_sys_login` | `(user_id, sys_created, id)` | Collision detection | **Table scan risk** |
| 🔴 **2** | `mshare_user` | `(user_name, sch_id, mark_as_deleted, user_disable)` | Complex WHERE filter | High filter cost |
| 🟡 **3** | `mshare_user` | `(user_id)` INCLUDE `(passwd_retry, user_locked)` | UPDATE performance | Key lookup |
| 🟡 **4** | `t_sys_schools` | `(sch_id)` INCLUDE `(parent, sch_security_level)` | Parameter lookup | Key lookup |

### Index Verification Script

```sql
-- Verify critical indexes exist
SELECT 
    OBJECT_NAME(i.object_id) AS TableName,
    i.name AS IndexName,
    STRING_AGG(COL_NAME(ic.object_id, ic.column_id), ', ') AS KeyColumns
FROM sys.indexes i
INNER JOIN sys.index_columns ic ON i.object_id = ic.object_id AND i.index_id = ic.index_id
WHERE OBJECT_NAME(i.object_id) IN ('dna_sys_login', 'mshare_user', 't_sys_schools')
GROUP BY OBJECT_NAME(i.object_id), i.name;
```

---

## Parameter Sniffing

| Parameter | Risk | Notes |
|-----------|------|-------|
| `@user_id` | ✅ Low | Single user lookup |
| `@sch_id` | ✅ Low | Single school lookup |
| `@security_level` | ✅ Low | Small set of values |
| `@template_id` | 🟡 Moderate | Affects password policy logic |

**Assessment:** Parameter sniffing not a primary concern. Query plan should be stable.

---

## Compilation vs. Execution Time

### Performance Breakdown (Estimated)

| Phase | Est. Time | % | Status |
|-------|-----------|---|--------|
| **Compilation** | 50-100ms | 10% | 🟡 High (complex proc) |
| **XML Parsing** | 100-200ms | 20% | 🟡 High overhead |
| **User Lookup** | 50-150ms | 15% | 🟡 Depends on indexes |
| **Role/Policy Check** | 50-100ms | 10% | 🟡 Moderate |
| **Collision Detection** | 100-500ms | 25% | 🔴 **Potential table scan** |
| **Updates/Insert** | 50-100ms | 10% | ✅ Fast (if indexed) |
| **XML Serialization** | 50-100ms | 10% | 🟡 Minor overhead |
| **Total** | **500ms-2s** | **100%** | 🔴 **Unacceptable** |

---

## Code Quality Issues

| Issue | Severity | Impact |
|-------|----------|--------|
| **No TRY/CATCH** | 🔴 Critical | Unhandled errors |
| **No transaction wrapper** | 🟡 High | Data consistency risk |
| **Complex branching** | 🟡 High | Hard to maintain |
| **Magic numbers** | 🟡 Moderate | Hard-coded error codes |
| **Legacy XML I/O** | 🟡 Moderate | Should use JSON |
| **Code duplication** | 🟡 Moderate | Parent user logic repeated |
| **Commented-out code** | 🟡 Moderate | 50+ lines of dead code |

---

## Critical Findings Summary

### 🔴 Immediate Actions Required

1. **Security Fix:** Implement password hashing (bcrypt/PBKDF2)
2. **Security Fix:** Remove password from response XML
3. **Performance:** Verify/create index on `dna_sys_login(user_id, sys_created, id)`
4. **Performance:** Verify/create composite index on `mshare_user` complex WHERE
5. **Robustness:** Add TRY/CATCH error handling
6. **Consistency:** Wrap multi-step operations in transaction

### 🟡 Secondary Issues

- Legacy XML I/O (modernize to JSON)
- Complex branching logic (refactor into smaller functions)
- Race condition on `passwd_retry` updates (consider atomic operations)
- Duplicate procedure call pattern (consolidate)

---

## Performance Verdict

> 🔴 **Critical - Multiple performance and security issues**

**Security:** 🔴 Critical vulnerabilities (plaintext passwords, password in response)  
**Performance:** 🟡 Moderate bottleneck (collision detection table scan risk)  
**Maintainability:** 🔴 Poor (350 lines, complex branching)

---

## Recommended Indexes

```sql
-- 1. Critical: dna_sys_login collision detection
CREATE NONCLUSTERED INDEX IX_dna_sys_login_userid_syscreated_id
ON dbo.dna_sys_login(user_id, sys_created, id)
INCLUDE (create_date, modify_date);

-- 2. Critical: mshare_user complex lookup
CREATE NONCLUSTERED INDEX IX_mshare_user_username_schid_flags
ON dbo.mshare_user(user_name, sch_id, mark_as_deleted, user_disable)
INCLUDE (user_id, user_passwd, user_passwd1, first_login, must_change_passwd, 
         date_passwd_changed, user_locked, passwd_retry, user_type, user_expirydate, user_disable);

-- 3. High: mshare_user retry counter updates
CREATE NONCLUSTERED INDEX IX_mshare_user_userid
ON dbo.mshare_user(user_id)
INCLUDE (passwd_retry, user_locked);

-- 4. Medium: t_sys_schools lookup
CREATE NONCLUSTERED INDEX IX_t_sys_schools_schid
ON dbo.t_sys_schools(sch_id)
INCLUDE (parent, sch_security_level);
```

---

## Management Decision

- [ ] **Approve immediate security fixes** - Critical vulnerabilities
- [ ] **Approve index creation** - Performance improvement
- [ ] **Approve full refactoring** - 10-20 hours effort
- [ ] **Schedule security audit** - Password handling review
- [ ] **Request more analysis** - Specify concerns

**Recommended Action:** 🔴 **Approve immediate security fixes + index creation** - Security vulnerabilities are critical and affect every user login.

---

## Next Steps

### Phase 1: Critical Fixes (4-6 hours)

1. Implement password hashing (2-3 hours)
2. Remove password from response (30 mins)
3. Create missing indexes (1 hour)
4. Add error handling (1 hour)
5. Add transaction wrapper (30 mins)

### Phase 2: Refactoring (10-15 hours)

1. Modernize to JSON I/O (3-4 hours)
2. Extract password policy logic (2-3 hours)
3. Simplify branching logic (3-4 hours)
4. Add unit tests (2-3 hours)
5. Performance testing (1-2 hours)

---

## Document Information

| Attribute | Value |
|-----------|-------|
| **Prepared By** | Senior Database Engineer |
| **Analysis Date** | 2026-02-12 |
| **Procedure Version** | Multiple revisions (2007-2024) |
| **Status** | 🔴 Critical - Security & Performance Issues |
| **Dependencies** | Called by `s_login_lms_v2016` wrapper |

---

**Key Takeaway:** This procedure has **critical security vulnerabilities** (plaintext passwords, password in response) and **performance risks** (potential table scans). Immediate action required.