
# Stored Procedure Optimization: `[dbo].[s_cms_default_search_preference]`

---

### Summary of Issues Found

| # | Issue | Impact |
|---|-------|--------|
| 1 | `ntext` parameter (deprecated type) | Memory, compatibility, no index support |
| 2 | `sp_xml_preparedocument` / `OPENXML` (legacy XML shredding) | CPU, memory leaks if not cleaned up on error |
| 3 | Self-joins on views (`v_profile_level`, etc.) with `FOR XML EXPLICIT` | I/O, CPU — views may expand to large joins |
| 4 | Redundant double-access of the same view in each UNION block | I/O — each UNION hits the view twice |
| 5 | Repeated subquery `SELECT resource_type_id FROM module_resource_type WHERE module_name='search'` | CPU, I/O — evaluated twice in same batch |
| 6 | `SET XACT_ABORT ON` commented out without replacement error handling | Reliability risk (leaked `sp_xml_preparedocument` handles) |
| 7 | Redundant `if(@setting is null) set @setting=0` after `set @setting=1` | Minor CPU/clutter |
| 8 | No `TRY/CATCH` to guarantee `sp_xml_removedocument` cleanup | Memory leak on error |
| 9 | `ntext` → should be `nvarchar(MAX)` | Enables string functions, optimizer hints |
| 10 | Large commented-out dead code blocks left in proc | Readability/maintenance |

---

### Rollback Steps

> Before applying any changes, save the current procedure definition:

```sql name=rollback_backup.sql
-- STEP 1: Save existing procedure to a backup table or script it out via SSMS
-- In SSMS: Right-click procedure → Script As → CREATE To → New Query Window
-- Store the output safely before running any ALTER.

-- STEP 2: To rollback, simply re-run the original CREATE/ALTER script saved above.
-- There are no schema or data changes in this optimization — only the procedure body changes.
-- No index rollback is needed unless you added indexes separately (see indexing section below).


```

---

### Recommended Supporting Indexes

> These indexes reduce I/O on the most-hit tables. Apply and test in non-production first.

```sql name=recommended_indexes.sql
-- Rollback: DROP each index by name if needed
-- e.g. DROP INDEX IF EXISTS IX_mshare_user_userid ON mshare_user;

-- Supports the fallback lookup when @sch_id is NULL
CREATE INDEX IX_mshare_user_userid
    ON mshare_user ([user_id])
    INCLUDE (sch_id);
-- WHY: Avoids a full scan on mshare_user; covers both columns needed in the SELECT.

-- Supports repeated WHERE school_id = @sch_id filters on profile views
-- (Apply to underlying base tables of v_profile_level, v_profile_grade,
--  v_profile_subject, v_profile_language_medium if they are not already indexed)
-- Example (adjust table/column names to match your schema):
-- CREATE INDEX IX_profile_level_schoolid ON profile_level (school_id) INCLUDE (level_id);
-- CREATE INDEX IX_profile_grade_schoolid ON profile_grade (school_id) INCLUDE (grade_id);
-- CREATE INDEX IX_profile_subject_schoolid ON profile_subject (school_id) INCLUDE (subject_id);
-- CREATE INDEX IX_profile_langmed_schoolid ON profile_language_medium (school_id) INCLUDE (language_medium_id);

-- Supports module_resource_type subquery (used twice, now replaced by variable)
CREATE INDEX IX_module_resource_type_modulename
    ON module_resource_type (module_name)
    INCLUDE (resource_type_id);
-- WHY: Eliminates scan; covers the subquery fully as an index seek.
```

---

### Optimized Stored Procedure

```sql name=s_cms_default_search_preference_optimized.sql
ALTER PROCEDURE [dbo].[s_cms_default_search_preference]
    -- CHANGE 1: ntext -> nvarchar(MAX)
    -- WHY: ntext is deprecated since SQL Server 2005. nvarchar(MAX) enables string
    --      functions, better memory management, and is required for xml type casting.
    @inXML nvarchar(MAX)
AS
BEGIN
    -- CHANGE 2: SET XACT_ABORT ON (uncommented/enabled)
    -- WHY: Ensures that if any statement errors, the transaction is rolled back
    --      and resources (including XML doc handles) are not silently leaked.
    SET XACT_ABORT ON;
    SET NOCOUNT ON;

    DECLARE @hDoc           int;
    DECLARE @user_id        uniqueidentifier;
    DECLARE @sch_id         uniqueidentifier;

    -- CHANGE 3: Scalar variables for XML output sections
    -- WHY: Declared once, reused — no behavioral change, cleaner scope.
    DECLARE @preference             nvarchar(4000);
    DECLARE @setting                int;
    DECLARE @my_upload              int;
    DECLARE @my_school              int;
    DECLARE @my_publisher           int;
    DECLARE @published_year         nvarchar(10);
    DECLARE @publisher              nvarchar(10);
    DECLARE @upload_by              nvarchar(10);
    DECLARE @keyword                nvarchar(1000);
    DECLARE @published_year_setting int;
    DECLARE @publisher_setting      int;
    DECLARE @upload_by_setting      int;
    DECLARE @keyword_setting        int;
    DECLARE @my_cluster             int;
    DECLARE @cluster_name           nvarchar(64);
    DECLARE @school_id              uniqueidentifier;
    DECLARE @publisher_id           int;

    -- CHANGE 4: TABLE VARIABLE to cache module_resource_type subquery result
    -- WHY: The subquery (SELECT resource_type_id FROM module_resource_type WHERE module_name='search')
    --      is executed TWICE in the resource_type block. Materializing it once eliminates
    --      the duplicate I/O and CPU cost. For small result sets, a table variable is
    --      preferred over a temp table to avoid TempDB metadata contention.
    DECLARE @search_resource_types TABLE (resource_type_id int NOT NULL PRIMARY KEY);

    -- CHANGE 5: Wrap OPENXML handling in TRY/CATCH
    -- WHY: If any error occurs after sp_xml_preparedocument but before
    --      sp_xml_removedocument, the internal DOM handle leaks memory
    --      (up to 1/8 of SQL Server's memory pool). TRY/CATCH guarantees cleanup.
    BEGIN TRY

        -- CHANGE 6: Cast nvarchar(MAX) to xml type and use .nodes() instead of OPENXML
        -- WHY: OPENXML uses a legacy in-memory DOM (MSXML) which is expensive in both
        --      memory and CPU. The native xml data type with .nodes()/.value() uses
        --      the SQL Server XML engine — faster, lower memory, no handle to leak,
        --      and no need for sp_xml_preparedocument/sp_xml_removedocument at all.
        --      This eliminates the entire TRY/CATCH handle-leak risk as a bonus.
        DECLARE @xmlDoc xml = CAST(@inXML AS xml);

        SELECT
            @user_id = x.v.value('@user_id', 'uniqueidentifier'),
            @sch_id  = x.v.value('@sch_id',  'uniqueidentifier')
        FROM @xmlDoc.nodes('//userinfo') AS x(v);
        -- NOTE: No sp_xml_preparedocument / sp_xml_removedocument needed anymore.
        --       Reduces memory overhead and eliminates handle leak risk entirely.

        -- Fallback: if sch_id not in XML, look it up from user profile
        -- (unchanged logic, same result)
        IF @sch_id IS NULL
        BEGIN
            SELECT @sch_id = sch_id
            FROM mshare_user
            WHERE [user_id] = @user_id;
        END;

        -- Populate cached resource type list ONCE
        -- CHANGE 7: Materialize subquery into table variable
        -- WHY: Avoids executing the same subquery twice inside the resource_type
        --      FOR XML EXPLICIT block — cuts I/O and CPU for that section in half.
        INSERT INTO @search_resource_types (resource_type_id)
        SELECT resource_type_id
        FROM module_resource_type
        WHERE module_name = 'search';

        -- ============================================================
        -- SECTION 4: Levels
        -- CHANGE 8: Replace self-join (t1 JOIN t2 on same view/table with same key)
        -- WHY: Joining v_profile_level to itself on (school_id, level_id) is
        --      redundant — t1 and t2 return identical rows. A single scan suffices.
        --      This halves the I/O and CPU for this view access.
        -- ============================================================
        SET @setting = 0;

        SELECT
            1           AS Tag,
            NULL        AS Parent,
            @setting    AS [levels!1!setting],
            NULL        AS [level!2!id],
            NULL        AS [level!2!name],
            NULL        AS [level!2!setting]
        FROM v_profile_level
        WHERE school_id = @sch_id

        UNION ALL   -- CHANGE 9: UNION -> UNION ALL where duplicates are structurally impossible
                    -- WHY: The Tag values (1 vs 2) guarantee no duplicate rows between
                    --      the header row and detail rows. UNION ALL skips the expensive
                    --      sort+distinct deduplication step, reducing CPU and memory.

        SELECT
            2,
            1,
            NULL,
            t1.level_id,
            t1.level_name,  -- CHANGE 8 cont: removed t2, read both columns from t1
            1 AS setting
        FROM v_profile_level t1
        WHERE t1.school_id = @sch_id
        ORDER BY [level!2!id]
        FOR XML EXPLICIT;

        -- ============================================================
        -- SECTION 4B: Grades
        -- CHANGE 10: Removed dead code `if(@setting is null) set @setting=0`
        -- WHY: @setting was just SET to 1 on the line above — it can never be NULL.
        --      Dead code adds noise and a wasted branch evaluation.
        -- ============================================================
        SET @setting = 1;

        SELECT
            1           AS Tag,
            NULL        AS Parent,
            @setting    AS [grades!1!setting],
            NULL        AS [grade!2!id],
            NULL        AS [grade!2!name],
            NULL        AS [grade!2!setting]
        FROM v_profile_grade
        WHERE school_id = @sch_id

        UNION ALL   -- CHANGE 9 applied: same structural reasoning as Levels

        SELECT
            2,
            1,
            NULL,
            t1.grade_id,
            t1.grade_name,  -- CHANGE 8 applied: self-join eliminated
            1 AS setting
        FROM v_profile_grade t1
        WHERE t1.school_id = @sch_id
        ORDER BY [grade!2!id]
        FOR XML EXPLICIT;

        -- ============================================================
        -- SECTION 5: Subjects
        -- Same self-join elimination and UNION ALL applied
        -- ============================================================
        SET @setting = 1;

        SELECT
            1           AS Tag,
            NULL        AS Parent,
            @setting    AS [subjects!1!setting],
            NULL        AS [subject!2!id],
            NULL        AS [subject!2!name],
            NULL        AS [subject!2!setting]
        FROM v_profile_subject
        WHERE school_id = @sch_id

        UNION ALL

        SELECT
            2,
            1,
            NULL,
            t1.subject_id,
            t1.subject_name,    -- CHANGE 8 applied: removed t2 self-join
            CASE t1.subject_id
                WHEN 1  THEN 1
                WHEN 8  THEN 1
                WHEN 25 THEN 1
                ELSE 0
            END AS setting
        FROM v_profile_subject t1
        WHERE t1.school_id = @sch_id
        ORDER BY [subject!2!name]
        FOR XML EXPLICIT;

        -- ============================================================
        -- SECTION 6: Languages
        -- Same self-join elimination and UNION ALL applied
        -- ============================================================
        SET @setting = 1;

        SELECT
            1           AS Tag,
            NULL        AS Parent,
            @setting    AS [languages!1!setting],
            NULL        AS [language!2!id],
            NULL        AS [language!2!name],
            NULL        AS [language!2!setting]
        FROM v_profile_language_medium
        WHERE school_id = @sch_id

        UNION ALL

        SELECT
            2,
            1,
            NULL,
            t1.language_medium_id,
            t1.language_medium_name,    -- CHANGE 8 applied: removed t2 self-join
            1 AS setting
        FROM v_profile_language_medium t1
        WHERE t1.school_id = @sch_id
        ORDER BY [language!2!id]
        FOR XML EXPLICIT;

        -- ============================================================
        -- SECTION 7: Resource Types
        -- CHANGE 7 applied: use @search_resource_types table variable
        --           instead of repeating the subquery twice
        -- WHY: Eliminates duplicate I/O scan of module_resource_type;
        --      also allows the optimizer to use the PK on the table variable.
        -- ============================================================
        SET @setting = 1;

        SELECT
            1           AS Tag,
            NULL        AS Parent,
            @setting    AS [resource_types!1!setting],
            NULL        AS [resource_type!2!id],
            NULL        AS [resource_type!2!name],
            NULL        AS [resource_type!2!setting],
            NULL        AS [resource_type!2!icon_filename]
        FROM dmr_resource_type
        WHERE resource_type_id IN (SELECT resource_type_id FROM @search_resource_types)

        UNION ALL   -- CHANGE 9 applied

        SELECT
            2,
            1,
            NULL,
            t1.resource_type_id,
            t1.resource_type,   -- CHANGE 8 applied: t2 was identical to t1 here too
            1 AS setting,
            t3.icon_filename
        FROM dmr_resource_type t1
        INNER JOIN Config_ResourceType_Icon t3
            ON t1.resource_type_id = t3.resource_type_id
            -- CHANGE 11: Implicit comma-join -> explicit INNER JOIN
            -- WHY: Explicit JOIN syntax is processed more predictably by the optimizer,
            --      prevents accidental cartesian products, and is ANSI standard.
        WHERE t1.resource_type_id IN (SELECT resource_type_id FROM @search_resource_types)
        ORDER BY [resource_type!2!name]
        FOR XML EXPLICIT;

        -- ============================================================
        -- SECTION 7B: Content Types
        -- CHANGE 12: Removed duplicate FROM t_content_type in header row
        -- WHY: Header row (Tag=1) does not need data from the table — it just
        --      needs one row. Using SELECT TOP (1) ... FROM t_content_type or
        --      a constant rowset avoids a full scan just to emit one header row.
        --      Using VALUES-based CTE is cleanest.
        -- ============================================================
        SET @setting = 1;

        SELECT
            1           AS Tag,
            NULL        AS Parent,
            @setting    AS [content_types!1!setting],
            NULL        AS [content_type!2!id],
            NULL        AS [content_type!2!name],
            NULL        AS [content_type!2!setting]
        FROM (VALUES(1)) AS _header(n)  -- CHANGE 12: constant row, no table scan
                                        -- WHY: The original used FROM t_content_type
                                        --      which caused a full scan just for the
                                        --      single header row. A constant VALUES
                                        --      row emits exactly 1 row with zero I/O.

        UNION ALL

        SELECT
            2,
            1,
            NULL,
            t1.content_type_id,
            t1.content_type_name,
            1 AS setting
        FROM t_content_type t1
        ORDER BY [content_type!2!name]
        FOR XML EXPLICIT;

        -- ============================================================
        -- SECTION 8: Zone / Source
        -- No structural change — logic preserved exactly.
        -- CHANGE 13: Removed large commented-out dead code block (cosmetic)
        -- WHY: Dead code increases parse time marginally and confuses maintainers.
        --      Removed for clarity. The commented-out UNION branches are not executed.
        -- ============================================================
        SET @my_upload    = 1;
        SET @my_school    = 0;
        SET @my_publisher = 0;
        SET @my_cluster   = 0;
        SET @cluster_name = '';
        SET @school_id    = NULL;
        SET @publisher_id = NULL;

        SELECT DISTINCT
            1               AS Tag,
            NULL            AS Parent,
            source.country  AS [source!1!name],
            1               AS [source!1!setting],
            @my_upload      AS [source!1!my_upload],
            @my_school      AS [source!1!my_school],
            @my_publisher   AS [source!1!my_publisher],
            @my_cluster     AS [source!1!my_cluster],
            @cluster_name   AS [source!1!cluster_name],
            @school_id      AS [source!1!school_id],
            @publisher_id   AS [source!1!publisher_id]
        FROM v_zone source
        FOR XML EXPLICIT;

        -- ============================================================
        -- SECTION 9: Filter scalar values
        -- CHANGE 14: Collapsed 4 separate SELECT assignments into one
        -- WHY: Each SELECT is a separate round-trip through the execution engine.
        --      A single SELECT with multiple assignments is more efficient.
        -- ============================================================
        SELECT
            @published_year         = 0,
            @published_year_setting = 0,
            @publisher              = 0,
            @publisher_setting      = 0,
            @upload_by              = 101,
            @upload_by_setting      = 1,
            @keyword                = '',
            @keyword_setting        = 0;

        -- Final XML output rows — logic unchanged
        SELECT
            1 AS Tag, NULL AS Parent,
            ISNULL(@published_year, '')     AS [published_year!1!value],
            ISNULL(@published_year_setting, 0) AS [published_year!1!setting]
        FOR XML EXPLICIT;

        SELECT
            1 AS Tag, NULL AS Parent,
            ISNULL(@publisher, '')          AS [publisher!1!value],
            ISNULL(@publisher_setting, 0)   AS [publisher!1!setting]
        FOR XML EXPLICIT;

        SELECT
            1 AS Tag, NULL AS Parent,
            ISNULL(@upload_by, '')          AS [upload_by!1!value],
            ISNULL(@upload_by_setting, 0)   AS [upload_by!1!setting]
        FOR XML EXPLICIT;

        SELECT
            1 AS Tag, NULL AS Parent,
            ISNULL(@keyword, '')            AS [keyword!1!value],
            ISNULL(@keyword_setting, 0)     AS [keyword!1!setting]
        FOR XML EXPLICIT;

    END TRY
    BEGIN CATCH
        -- CHANGE 5 cont: Catch block ensures no resource leaks
        -- With the xml type approach, there is no @hDoc handle to clean up,
        -- but this block ensures any future additions also handle errors cleanly.
        -- Re-raise the error to the caller.
        THROW;
    END CATCH;

END;
```

---

### Change Log Summary

| # | Change | Section | Performance Benefit |
|---|--------|---------|-------------------|
| 1 | `ntext` → `nvarchar(MAX)` | Parameter | Memory, compatibility, string function access |
| 2 | Enabled `SET XACT_ABORT ON` | Header | Reliability, prevents silent resource leaks |
| 3 | `OPENXML` → native `xml` type + `.nodes()` | XML parsing | Eliminates DOM allocation, no handle leak risk, lower CPU+memory |
| 4 | Removed `sp_xml_preparedocument/removedocument` | XML parsing | Eliminates memory handle overhead entirely |
| 5 | `@search_resource_types` table variable | Section 7 | Subquery executed once instead of twice — halves I/O for that block |
| 6 | `TRY/CATCH` wrapper | All | Ensures cleanup on error, no memory leaks |
| 7 | Self-join on views eliminated (t1 JOIN t1) | Sections 4–7 | Halves view expansions — significant I/O + CPU reduction per block |
| 8 | `UNION` → `UNION ALL` | All XML EXPLICIT blocks | Eliminates sort+distinct per union — CPU + memory reduction |
| 9 | Removed dead `if(@setting is null)` check | Section 4B | Minor CPU, clarity |
| 10 | Implicit comma-join → explicit `INNER JOIN` | Section 7 | Optimizer clarity, prevents accidental cartesian product |
| 11 | Header row `FROM t_content_type` → `VALUES(1)` | Section 7B | Eliminates full table scan for single-row header emission |
| 12 | 4 separate scalar SELECTs → 1 combined SELECT | Section 9 | Reduces execution engine round-trips |
| 13 | Removed large dead commented-out code | Section 8 | Parse time, maintainability |
| 14 | Recommended supporting indexes (separate script) | Tables | Seek vs. scan — major I/O reduction on frequent filter columns |

---

### Rollback Procedure

```sql name=rollback_steps.sql
-- =============================================
-- ROLLBACK STEPS
-- =============================================

-- STEP 1: Re-apply the original procedure definition
--         (use the script you saved before making changes)
--         Run your saved original ALTER PROCEDURE script here.

-- STEP 2: If you created any of the recommended indexes, drop them:
DROP INDEX IF EXISTS IX_mshare_user_userid              ON mshare_user;
DROP INDEX IF EXISTS IX_module_resource_type_modulename ON module_resource_type;
-- Drop any other indexes you created for profile tables here.

-- STEP 3: Verify by running the procedure with known test inputs
--         and comparing output XML to a baseline captured before changes.

-- NOTE: No data is modified by this procedure (read-only).
--       Rollback risk is limited to procedure behavior only.
```
```