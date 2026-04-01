## Overview
The `[dbo].[s_login_modules_Json]` stored procedure retrieves a structured list of accessible modules for a given user in a school system, based on user ID and related role/permission mappings. It processes a JSON input and returns a structured JSON output listing master modules and their child modules available to the user.

---

## 1. Input Format 
Here’s an **example of valid input**:
1. The input is a **JSON string** passed as the parameter `@inJson`.
2. Example:
   ```json
   {
     "modules": {
       "user_id": "B9EC508D-1ABD-4297-A67C-0E627C759250",
       "master_module": "",
       "location": "school"
     }
   }
   ```
3. **Parameter Explanation:**
   - `"user_id"`: (string, GUID) The unique identifier of the user whose module access list must be retrieved.
   - `"master_module"`: (string, optional) Reserved for future filtering on master modules, currently unused in logic.
   - `"location"`: (string, optional) Context, e.g., `"school"`, not used directly in logic.

---

## 2. Logic Steps

1. **Parse Input JSON**: Extract `user_id`, `master_module`, and `location` from the input JSON string using `JSON_VALUE`.
2. **User/School Resolution**: Retrieve the associated `sch_id` (school ID) for the provided `user_id` from table `mshare_user`.
3. **Accessible Modules Calculation**:
   - Using CTEs, calculate modules accessible to the user via:
     - User’s roles (`dmr_user_role`, `dmr_role_module`, filtered by school’s subscription type).
     - School-linked login modules (`t_login_modules`).
   - Exclude modules explicitly blocked (flag = -1).
4. **Final Modules Set**: Subtracts blocked modules from the total accessible list, ensuring only available modules are included.
5. **Output Preparation**:
   - Join resulting module IDs with `view_module_master` to obtain module details.
   - Groups modules by `master_name` and `master_caption`.
   - Each group contains a list of modules as JSON arrays.
6. **Highlight**:
   - All joins use `WITH (NOLOCK)` hints for performance, but be aware of possible dirty reads.
   - The structure ensures only modules not blocked for the user are returned.

---

## 3. Output Format 

It returns a **JSON object** having the following structure under root element `masters`:
- Each item in `masters` represents a master module.
- **Properties:**
  - `name`: The name of the master module.
  - `caption`: Human-readable caption/title of the master module.
  - `modules`: An array of module objects, each with:
    - `id`: The module’s unique identifier.
    - `path`: The URL/path used to launch the module.
    - `page`: The page associated with the module.

Here’s an **example of possible output**:
```json
{
  "masters": [
    {
      "name": "Academic",
      "caption": "Academic Management",
      "modules": [
        { "id": "1A23-AAA", "path": "/academic/attendance", "page": "Attendance.aspx" },
        { "id": "1A23-AAB", "path": "/academic/grading",   "page": "Grading.aspx" }
      ]
    },
    {
      "name": "Admin",
      "caption": "Administration",
      "modules": [
        { "id": "2B34-BBB", "path": "/admin/fees",        "page": "Fees.aspx" }
      ]
    }
  ]
}
```

---

## 4. Key Points

1. **Input/Output Strictness**:  
   - Input must be valid JSON. No XML or other formats accepted.
   - Output is always a JSON string (not native table, not XML).
2. **Input Properties**:  
   - `user_id` is mandatory; `master_module` and `location` are currently for possible future extension.
3. **Data Consistency**:
   - Use of `NOLOCK` yields possible dirty reads; ensure eventual consistency.
4. **Roles & Blocking**:
   - Excludes modules explicitly blocked for the user, even if role grants would allow them.
5. **Usage**:
   - Ideal for API endpoints needing a master module-to-child module access structure as JSON.

---

## 5. Technical Summary

- Language: T-SQL (SQL Server)
- Input: JSON (single `NVARCHAR(MAX)` parameter)
- Processing: CTE queries, role-based and explicit module access, blocking logic
- Output: Nested JSON object (using `FOR JSON PATH`) modeling master modules and children as required by modern web APIs.
- Dependencies: `mshare_user`, `mshare_school`, `dmr_user_role`, `dmr_role_module`, `t_login_modules`, `view_module_master`.
- No DML/transactional changes; SELECT/read-only procedure.