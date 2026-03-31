## Overview

`s_prf_get_user_info_rk_Json` is a stored procedure designed to return basic user profile information from the [mshare_user], [mshare_school], and related metadata tables, with input and output both using JSON format. The procedure determines the user's role (admin, parent, teacher, student, or other), associates school details, determines grade boundaries, fetches contact information, and signals whether an email request prompt is required.

---

## Input

### Parameter

| Name    | Type          | Description            |
|---------|---------------|------------------------|
| @inJson | NVARCHAR(MAX) | Input parameter in JSON format containing user and school identifiers. |

### Expected JSON Format

```json
{
  "userinfo": {
    "user_id": "B9EC508D-1ABD-4297-A67C-0E627C759250",
    "sch_id": "B3851C6F-B28D-464A-920E-BA0098FBFD47"
  }
}
```
**Notes:**
- No properties in the JSON input should begin with `@`.
- Both values are required and must be valid GUIDs corresponding to entries in your database.

---

## Output

A single JSON object with a property `userinfo`, containing user profile and role information.

### Example Output

```json
{
  "userinfo": {
    "utype": "Students",
    "sch_name": "Smart School",
    "sch_fullname": "Smart School of Excellence",
    "user_name": "john",
    "user_fullname": "John Smith",
    "grade_type": 1,
    "user_email": "john@demo.org",
    "mobile_number": "1234567890",
    "request_email": 0
  }
}
```

#### Output Properties

| Property         | Type           | Description                                                            |
|------------------|----------------|------------------------------------------------------------------------|
| utype            | NVARCHAR(32)   | User type: `admin`, `parent`, `Teachers`, `Students`, or `others`      |
| sch_name         | NVARCHAR       | Short name of the school                                               |
| sch_fullname     | NVARCHAR       | Full name of the school                                                |
| user_name        | NVARCHAR       | User's login name                                                      |
| user_fullname    | NVARCHAR       | User's display name                                                    |
| grade_type       | INT            | 1 = up to grade 6, 2 = otherwise (usually > 6); see logic below        |
| user_email       | NVARCHAR(256)  | User's email address (may be blank)                                    |
| mobile_number    | NVARCHAR(20)   | User's mobile number (may be blank)                                    |
| request_email    | INT            | 1 = prompt user for an email, 0 = not necessary                        |

---

## Core Logic

- **Input Parsing:** Parses `@inJson` using `JSON_VALUE()` for `user_id` and `sch_id`.
- **Role Detection:** Joins relevant tables to determine user role in priority order: admin > parent > teacher > student > others.
- **Grade Calculation:** 
  - For non-student roles, derives max grade from assigned template (`grade_type`).
  - Students get their own class's grade.
  - If grade value is greater than 6, `grade_type` is set to 2 (upper grades); otherwise 1.
- **Contact Check:** If user is not admin or "others," email/mobile is fetched and certain conditions may result in `request_email` being set.
- **Output Assembly:** Uses SQL Server’s `FOR JSON PATH, WITHOUT_ARRAY_WRAPPER` for direct, native JSON object output (not a string).

---

## Sample Usage

```
EXEC dbo.s_prf_get_user_info_rk_Json 
    @inJson = N'{
      "userinfo": {
        "user_id": "B9EC508D-1ABD-4297-A67C-0E627C759250",
        "sch_id": "B3851C6F-B28D-464A-920E-BA0098FBFD47"
      }
    }'
```

---

## Notes for Developers

- The procedure is optimized for SQL Server 2016+ with full JSON support.
- Input/output updates: only JSON is supported now; do not use XML or attribute-style parameters.
- The output is a single JSON object with a property `userinfo`, itself an object (not a stringified JSON value).
- Use `JSON_VALUE` and `OPENJSON` to access input properties if you modify or expand this procedure.
- Do not change business logic or database joins—only alter JSON I/O if customizing.

---

## Revision History

| Version | Date       | Author      | Description                          |
|---------|------------|-------------|--------------------------------------|
| 1.0     | 2026-03-31 | mcolili     | Initial JSON version documentation   |
