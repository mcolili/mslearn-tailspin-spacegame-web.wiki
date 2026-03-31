## Purpose

Accepts JSON input (not XML), parses the input for user and location information, and outputs a JSON object describing accessible modules for a user, grouped by master module.

---

## **1. Example Input (JSON)**

```json
{
  "modules": {
    "user_id": "B9EC508D-1ABD-4297-A67C-0E627C759250",
    "master_module": "",
    "location": "school"
  }
}
```
- **Note**: Do NOT use property names starting with `@` in your JSON input.  
- The top-level property is `modules`, containing the expected input data.

---

## **2. Output Format (JSON)**

The output is a single JSON object with the following shape (master modules at the top, each with a list of contained modules):

```json
{
  "masters": [
    {
      "name": "Master Module Name",
      "caption": "Master Module Caption",
      "modules": [
        {
          "id": "module-guid-1",
          "path": "/module/path/1",
          "page": "HomePage1"
        },
        {
          "id": "module-guid-2",
          "path": "/module/path/2",
          "page": "HomePage2"
        }
      ]
    },
    // ... more masters
  ]
}
```

**Important**:
- The output is a single properly structured JSON object (`{ "masters": [...] }`), not a double-encoded or escaped string.
- Nested arrays and objects are native JSON.
- Only fields shown above are present in output; no raw XML or intermediate data.

---

## **3. Stored Procedure Implementation (JSON-based)**

```sql name=s_login_modules_Json.sql
CREATE OR ALTER PROCEDURE [dbo].[s_login_modules_Json]
    @inJson NVARCHAR(MAX)     -- Accepts JSON input, NOT XML
AS
/*
    Example call:
    exec dbo.s_login_modules_Json @inJson = N'{
      "modules": {
        "user_id": "B9EC508D-1ABD-4297-A67C-0E627C759250",
        "master_module": "",
        "location": "school"
      }
    }'
*/
BEGIN
    SET NOCOUNT ON;

    DECLARE 
        @UserID UNIQUEIDENTIFIER,
        @Master NVARCHAR(300),
        @Location NVARCHAR(300),
        @sch_id UNIQUEIDENTIFIER;

    -- Parse JSON input (no @ in property names)
    SELECT
        @UserID = JSON_VALUE(@inJson, '$.modules.user_id'),
        @Master = JSON_VALUE(@inJson, '$.modules.master_module'),
        @Location = JSON_VALUE(@inJson, '$.modules.location');

    -- Get associated sch_id
    SELECT @sch_id = sch_id
    FROM mshare_user WITH (NOLOCK)
    WHERE [user_id] = @UserID;

    -- CTEs from original logic
    WITH AccessibleModules AS (
        SELECT DISTINCT 
            b.module_id, 
            r.role_id
        FROM mshare_user u WITH (NOLOCK)
        INNER JOIN mshare_school s WITH (NOLOCK)
            ON u.sch_id = s.sch_id
        INNER JOIN dmr_user_role r WITH (NOLOCK)
            ON u.[user_id] = r.[user_id]
        INNER JOIN dmr_role_module b WITH (NOLOCK)
            ON r.role_id = b.role_id 
            AND b.school_subscribe_type_id = s.subscribe_type_id
        WHERE u.[user_id] = @UserID

        UNION

        SELECT 
            a.module_id, 
            b.role_id
        FROM t_login_modules a WITH (NOLOCK)
        INNER JOIN dmr_user_role b WITH (NOLOCK)
            ON a.role_id = b.role_id
            AND b.[user_id] = @UserID
        WHERE a.sch_id = @sch_id 
            AND a.flag IS NULL
    ),
    BlockedModules AS (
        SELECT DISTINCT 
            a.role_id,
            a.module_id
        FROM t_login_modules a WITH (NOLOCK)
        INNER JOIN dmr_user_role b WITH (NOLOCK)
            ON a.role_id = b.role_id
            AND b.[user_id] = @UserID
        WHERE a.sch_id = @sch_id 
            AND a.flag = -1
    ),
    FinalModules AS (
        SELECT DISTINCT module_id
        FROM AccessibleModules am
        WHERE NOT EXISTS (
            SELECT 1 
            FROM BlockedModules bm 
            WHERE bm.module_id = am.module_id 
                AND bm.role_id = am.role_id
        )
    ),
    ModuleList AS (
        SELECT 
            b.master_name,
            b.master_caption,
            b.module_id,
            b.module_path,
            b.module_page
        FROM FinalModules a
        INNER JOIN view_module_master b WITH (NOLOCK)
            ON a.module_id = b.module_id
    )
    -- Final output, nested using FOR JSON (NOT stringified!)
    SELECT 
        [master_name]      AS [name],
        [master_caption]   AS [caption],
        (
            SELECT 
                [module_id]   AS [id], 
                [module_path] AS [path], 
                [module_page] AS [page]
            FROM ModuleList m2
            WHERE m2.master_name = m1.master_name
            FOR JSON PATH
        ) AS modules
    FROM ModuleList m1
    GROUP BY [master_name], [master_caption]
    FOR JSON PATH, ROOT('masters');
END
```

---

## **4. Notes on Conversion and Usage**

- **Input**: Accepts a single `@inJson` parameter. Do not submit XML or use `@`-prefixed keys.
- **Parameter Extraction**: Uses `JSON_VALUE` to extract fields, replacing all former XML-extraction code.
- **Business Logic**: The rest of the logic—tables, queries, security—is unchanged.
- **Output**: Always a native, single JSON object, ideal for direct consumption by front-end services or client apps.

---

## **5. Example Execution**

```sql
EXEC dbo.s_login_modules_Json @inJson = N'{
  "modules": {
    "user_id": "B9EC508D-1ABD-4297-A67C-0E627C759250",
    "master_module": "",
    "location": "school"
  }
}'
```
Returns a result set with one row and one column containing the JSON object as described in Output Format.

---