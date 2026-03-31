# s_login_lms_Json

**Purpose:**  
Performs user login authentication against the LMS database using input data in JSON format. Handles user, school, parent logins and various account status checks with JSON-based input and output.

---

## Parameters

| Name      | Type             | Description                  |
|-----------|------------------|------------------------------|
| @inJson   | nvarchar(max)    | JSON input containing login data (see below for expected format). |

---

## Example Input

```sql
DECLARE @Json NVARCHAR(MAX) = N'
{
  "postdata": {
    "type": "user",
    "action": "login",
    "page": {
      "control": [
        { "name": "UID", "type": "hidden", "text": "lili" },
        { "name": "SCH", "type": "hidden", "text": "RESP" },
        { "name": "PWD", "type": "hidden", "text": "ver2_9sIgT47DOliPCgSFVspMhgBDA2tb/doRc77vRMG7AtY=" },
        { "name": "txtinputs", "type": "hidden", "text": "lili | RESP | " },
        { "name": "txtIsParent", "type": "hidden", "text": "false" },
        { "name": "txtIsSchool", "type": "hidden", "text": "False" },
        { "name": "router_ip", "type": "hidden", "text": "127.0.0.1" },
        { "name": "id", "type": "hidden", "text": "krblcgtpdu3xid5yossil2ox" },
        { "name": "server", "type": "hidden", "text": "WMCE2021N13" },
        { "name": "ClientID", "type": "hidden", "text": "213dad31-ef98-49c6-aebb-0d0007b4c7fe" },
        { "name": "NeedConfirmReplace", "type": "hidden", "text": "NeedConfirmReplaceTrue" }
      ]
    }
  }
}';
```
---
## Usage Example
```sql
   EXEC dbo.s_login_lms_Json @inJson = @Json;
```
---

## Sample Output (Success)

```json
{
  "login": {
    "status": 0,
    "user_id": "B9EC508D-1ABD-4297-A67C-0E627C759250",
    "sch_id": "B3851C6F-B28D-464A-920E-BA0098FBFD47",
    "user_passwd": "ver2_9sIgT47DOliPCgSFVspMhgBDA2tb/doRc77vRMG7AtY=",
    "login_id": "krblcgtpdu3xid5yossil2ox",
    "is_parent": "false"
  }
}
```

---

## Output Field Definitions

| Field            | Description                                                   |
|------------------|--------------------------------------------------------------|
| status           | 0 for success; error code otherwise (see "Error Codes").      |
| user_id          | Internal GUID of the user.                                   |
| sch_id           | Internal GUID of the school.                                 |
| user_passwd      | Password as received (hashed/encrypted).                     |
| login_id         | Login session identifier.                                    |
| is_parent        | "true"/"false" for parent login indicator.                   |

In error cases, other fields like `failed_count`, `user_disable`, `account_expire`, etc., may also be provided.

---

## Error Codes

| status | Description                           |
|--------|---------------------------------------|
| 0      | Success                               |
| 3      | Login not from school                 |
| 8      | Invalid user                          |
| 10     | Invalid password                      |
| 27     | Password change required (email)      |
| 28     | First login required                  |
| 29     | Confirm replacement required          |
| 31     | Account locked                        |
| 32     | Account suspended                     |
| 33     | Account soft-deleted                  |
| 99     | Unknown error                         |

Other status codes may be returned as needed.

---

## Description

This procedure authenticates a user login for the LMS system, using a JSON input with various controls such as username (`UID`), school (`SCH`), password (`PWD`), and flags for parent/school login.  
- Parses the JSON input, extracts controls, and determines user identity and login context.
- Handles first login, password expiry, account lockout, soft delete, parent login, school login, and other related logic.
- Tracks failed login attempts and can lock user after repeated failures.
- Uses supporting tables (`mshare_user`, `mshare_school`, etc.) for validation.
- Returns JSON output with a clear status code and fields indicating result of the operation.
- For failed logins, response includes error code and helpful fields for troubleshooting.

**Typical usage:** Called by the application login API to validate login requests.

---

## Related Stored Procedures

- [s_logout_lms](https://github.com/MCE-SG-Primary/RP-Database/wiki/s_logout_lms)
- [s_get_user_roles](https://github.com/MCE-SG-Primary/RP-Database/wiki/s_get_user_roles)
- [s_profile_suspend_inactive_accounts_alert_set_list](https://github.com/MCE-SG-Primary/RP-Database/wiki/s_profile_suspend_inactive_accounts_alert_set_list)

---

## Notes

- Expects `@inJson` input in the specified format; keys are case sensitive.
- All output is in JSON for easy parsing by client systems.
- Updating login history and failed attempt tracking is handled internally.